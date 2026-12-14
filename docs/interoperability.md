# Interoperability

This relay is one part of a chain that four repositories build separately. This
document says which behavior of this service other repositories depend on, and
which limits they must work around.

The full chain map lives in the HitIt repository, `HitIt`:
`docs/architecture/broadcast-chain.md`.

## The Chain

```text
HitIt ── writes MusicIndex tags into the audio file
             │
             ▼
a player plays the file (Mixxx, mpv, or liquidsoap)
             │
             ▼
a producer writes a musicindex.nowplaying/1 drop file
             │
             ▼
musicindex-live-publisher sends the direct live value payload
             │
             ▼
THIS SERVICE holds the payload and sends remoteValue
             │
             ├──▶ listener apps
             └──▶ HitIt, to show what listeners receive
```

`musicindex-live-publisher` is the only sender. HitIt creates live items and
reads snapshots, and sends no payloads.

## What Consumers Depend On

### Two body forms, separated by exact key match

A body with exactly the keys `event_id` and `metadata` is the wrapped form. Any
other object is a direct live value payload, and the relay passes it through
without interpretation. A live value that is not an object gets
`400 invalid_payload`.

Listener apps find payment splits in `value.destinations` of the payload.
For a wrapped body, the relay removes the wrapper and sends only the
`metadata` value to listeners. A body with one more key is not wrapped.
Listeners then get the full object, wrapper keys included, and this service
reports no error for that.

`musicindex-live-publisher` has a unit test that asserts its payload never has
exactly the keys `event_id` and `metadata`. Do not change the separation rule
without a change in that repository.

### The create response fields

`POST /v1/liveitems` returns `event_id`, `broadcaster_token`, `metadata_url`,
`remote_value_url`, `events_url`, `socket_io_url` and `live_item_url`. HitIt
stores these fields in its event registry, because this service cannot list
them later.

### The `musicindex` live value

A live item has a `socket.io` value and a `musicindex` value (Studio ADR
0323). The `uri` of the `musicindex` value is
`https://api.musicindex.org/v1/liveitems/{event_id}`. `GET` at that `uri`
gives a discovery document with the URLs of the listener routes (ADR 0015).
The publisher writes the `uri`, and musicindex-lib and the apps read it.
Keep the field names of the document and its `version` stable.

### A `404 event_not_found` means a dead event

HitIt tests a stored event with `GET /v1/liveitems/{event_id}/metadata`. A
`404` with the error code `event_not_found` tells the operator that the event
no longer exists. Keep that status code and that error code stable.

A lease expiry also gives a `404`, with the error code `metadata_not_found`.
The event continues to exist, and a new publish brings it back on air.
See "A lease expires" below.

## Limits That Consumers Work Around

### State is in memory

A restart of this process discards ephemeral live items, their broadcaster
tokens, every latest snapshot, and every replay buffer. Every ephemeral event
dies, its stored token becomes invalid, and listeners must tune to a new event
identifier. A reserved item survives a restart. See "Two classes of live item"
below.

ADR 0017 R-GRANT-6 stores grants and their end blocks in the state file.
A restart serves the end block of the last grant sender for one lease period.
A keepalive does not renew it and gets `409 lease_expired`. Only a publish
replaces it.

HitIt keeps its own registry of the events that it created. It reports a dead
event to the operator and does not silently replace it.

### A grant token is a second token

ADR 0017 R-GRANT-1 and R-GRANT-2 give a reserved event a second token.
Only the primary token can issue, list or revoke grants. A revoke response
has `end_block_served`, which tells whether the relay served the end block.

ADR 0017 R-GRANT-4 does not make sure that an end block pays nobody. The
publisher must make the end block safe. The publisher's `dead_block_image`
must not be a relay image. The relay does not keep that image for the end
block.

### A payload has size limits

ADR 0016 gives these limits.

- A publish body has a limit of 64 KiB. A larger body gets `413` with a
  plain text body and no error code.
- The compact JSON text of the payload also has a limit of 64 KiB. A larger
  text gets `413 payload_too_large`, also when the request body is smaller.
- The metadata replay keeps at most 100 updates and 256 KiB of payload text.
  With large payloads, it can hold fewer than 100 updates.

### Two classes of live item

ADR 0001 adds a reserved live item. `POST /v1/liveitems/reserved` makes one,
and it needs the admin token. With no admin token configured, that route
answers `404` and the relay has ephemeral items only.

- An ephemeral item does not change. A restart or the idle TTL removes it.
  `POST /v1/liveitems` never writes to disk.
- A reserved item writes its identity and its token hash to a SQLite state
  file. ADR 0017 R-GRANT-6 also stores grants and end blocks there. The
  file holds no snapshot or replay buffer.

A reserved item survives a restart and the idle TTL. Its stored broadcaster
token stays valid. The relay restores its identity, but not its snapshot.
When no grant sent the last block, it serves `{}` until the next publish
(ADR 0017 R-GRANT-6):

- `remoteValue` and Socket.IO give `{}`.
- `GET /v1/liveitems/{event_id}/metadata` gives `404` with the error code
  `metadata_not_found`, as after a lease expiry. The event exists.
- A keepalive gives `409` with the error code `lease_expired`. The
  broadcaster must publish to go back on air.
- The sequence number starts again at zero, and the replay buffer is empty.
  An SSE client that sends an old `Last-Event-ID` gets no replay. The next
  `id` can be lower than its `Last-Event-ID`, and the relay sends no other
  sign of the reset.

The lease applies to a reserved item. A lease expiry removes the snapshot,
and the item stays. A corrupt state file stops the relay at startup. The
included systemd unit stops the restart loop after five failed starts, and
the unit becomes `failed`.

The reserve response holds the fields of the create response, and `label`.
HitIt parses `event_id`, `broadcaster_token`, `metadata_url`, and
`events_url` from it. Do not rename them. The status codes `201`, `401`,
`403`, `404`, and `409` each have one meaning. See `README.md`.

### A client has listener limits

ADR 0007 gives these limits. They apply to the listener connections of one
client address: Socket.IO connections, `/events` streams and
`/display/events` streams. The relay on `api.musicindex.org` applies them.

| Limit | Default | Result at the limit |
|---|---|---|
| Open listener connections | 50 | Socket.IO: `{}`, then a disconnect. SSE: `429 listener_limit_reached`. |
| New listener connections in one second | 10 | SSE: `429 listener_limit_reached`. An Engine.IO handshake also gets `429 listener_limit_reached`. |
| Open Socket.IO connections of the full relay | 20000 | Socket.IO: `{}`, then a disconnect |

- After `{}` and a disconnect, the Socket.IO client does not reconnect. An
  app then uses the static `<podcast:value>` of the live item.
- Behind a proxy, the client address is `X-Real-IP` from a trusted proxy.
  Listeners behind one shared address share one limit.
- HitIt and the publisher open no listener connection, so the limits do not
  apply to them.

### A request body has a deadline

ADR 0008 gives this deadline. A request body has `BODY_READ_TIMEOUT_SECS`
seconds to complete, after its head arrives. The default is 30 seconds. A
body that does not complete in time gets `408` with the error code
`request_body_timeout`.

- The publisher sends request bodies: metadata publishes, display
  publishes, and image uploads. A publisher on a slow uplink raises
  `BODY_READ_TIMEOUT_SECS`.
- The nginx example in `README.md` keeps request buffering on. With that
  setting, nginx holds a slow body itself, and the relay never sees it. A
  publisher behind such a proxy does not get this `408`. The probes of
  2026-10-21 show that nginx on `api.musicindex.org` closes a slow body
  after 60 seconds (ADR 0008 §Before Acceptance).

### An idle event expires

The reaper removes an ephemeral event when its last activity is older than the
TTL. The default is 24 hours.

An ephemeral event therefore dies with no restart. Consumers see the same
`404` for both death modes, so no consumer needs to separate them. The reaper
never removes a reserved item, so a weekly show or a station uses a reserved
item.

### A lease expires

ADR 0002 adds a lease to each event. A publish or a keepalive renews the
lease. The broadcaster can stop before the idle TTL passes, and the event
then goes off air immediately.

A lease expiry removes the snapshot but keeps the event. `GET
/v1/liveitems/{event_id}/metadata` then gives `404` with the error code
`metadata_not_found`, not `event_not_found`. A client that reads the error
code can tell a lease expiry from a removed event. A client that reads only
the status code cannot.

For HitIt, a lease expiry means the event is off air. It does not mean
the event is dead. The event identifier and the stored token do not become
invalid. A broadcaster that resumes publishing brings the same event back
on air with no new identifier.

### List and delete apply to reserved items only

ADR 0001 adds two admin routes. `GET /v1/liveitems/reserved` lists the
reserved items. `DELETE /v1/liveitems/reserved/{event_id}` deletes one
reserved item permanently. Both routes need the admin token. With no admin
token configured, both answer `404` with the error code
`reserved_items_disabled`.

A control surface can list and delete reserved items:

- The list is an object that holds a `reserved` array. Each item holds
  `event_id`, `created_at`, and `label` and `last_publish_at` when they have a
  value. The list never holds a token or a token hash.
- `last_publish_at` is in memory only. It is absent after a restart until the
  next publish.
- A delete answers `204`. After it, each route of that identifier answers
  `404` with the error code `event_not_found`. SSE streams of the item end,
  and Socket.IO clients get `{}` and are disconnected.

Neither route reports an ephemeral item. An ephemeral identifier gets the same
`404` as an absent identifier, and the delete removes nothing. A client that
needs a list of its ephemeral items must keep its own registry. For an
ephemeral item, `Delete` in a control surface means "forget locally".
This service discards its own record at the next restart or after the idle
TTL.

### The display state and the images are in memory only

ADR 0003 adds three display routes and two artwork routes for a reserved
item:

- `POST /v1/liveitems/{event_id}/display` publishes a display state. It needs
  the broadcaster token.
- `GET /v1/liveitems/{event_id}/display` gives the present display state,
  with `seq`, the `id` of the same state on `/display/events`.
- `GET /v1/liveitems/{event_id}/display/events` is an SSE stream of `display`
  events, with its own `seq` and its own replay buffer. A client with no
  `Last-Event-ID` first gets the present display state. `/events` does not do
  this.
- `PUT /v1/liveitems/{event_id}/artwork/{sha256}` uploads an image. It needs
  the broadcaster token. The body limit is `ARTWORK_MAX_BYTES`, 524,288 bytes
  by default.
- `GET /v1/liveitems/{event_id}/artwork/{sha256}` gives an image, with its
  stored type, a cache time of one year and `nosniff`.

`musicindex-live-publisher` ADR 0008 is the sender. A private app is the
reader. `README.md` gives the bodies, the limits and each status code.

A consumer must know these facts:

- An ephemeral item gets `409` with the error code `event_not_reserved` on
  each display route and each artwork route. An absent item gets
  `404 event_not_found`.
- The display state and the images are in memory only. After a restart, the
  read gives `{"track": null}` and the item holds no image. The display `seq`
  starts again at zero, and the display replay buffer is empty.
- A display publish and an upload do not renew the lease. When the lease
  expires, the relay sets a display state that is not `{"track": null}` to
  `{"track": null}`, and sends it on `/display/events`. It also removes every
  image of the item. An item with no live lease keeps an upload for one
  second at most.
- The display path does not change the live value. `remoteValue`, `/events`,
  Socket.IO and the metadata route do not send a display state. The display
  `seq` and the live value `seq` are different counters.
- A display track has the keys `artist`, `title` and `artwork`, and can also
  have `songLine`, `value`, `album`, `playId`, `pubDate` and `funding` (ADR 0013).
  Other keys get `400 invalid_display`.
- The relay stores and sends each display track as received. Publisher ADR 0012
  sends `songLine` and `value`. Publisher ADR 0013 sends `album`. Publisher
  ADR 0038 sends `playId`. Publisher ADR 0042 sends `pubDate`. Publisher
  ADR 0043 sends `funding`.
- Deploy the relay before a publisher sends `pubDate` or `funding`. An older
  relay refuses the track.
- An `artwork.sha256` in a display state must name an image that the item
  holds. Else the publish gets `409 artwork_missing`. Its `mime` must be the
  stored type, else the publish gets `400 invalid_display`. The relay gets
  the type from the first bytes of the image only.
- The upload checks the SHA-256 of the body against the path, and gives
  `400 sha256_mismatch` when they are not the same. A body that is not JPEG
  or PNG gets `400 unsupported_image`. A second upload of a held image gives
  `200` with `stored: false` and no change.

Image retention keeps the memory in its limit:

- An event holds at most `MAX_EVENT_IMAGES` images. Its default is 8, and
  its lowest accepted value is 2.
- A display image is the image of the present display state, or the image
  of the most recent earlier state with a relay image. A client that is
  behind the stream can thus still load the image of the last track after a
  `null` state.
- A listener image is an image that the present listener value or a pending
  listener update names (ADR 0011). The relay reads the top-level `image`
  key of the payload. The URL must end with
  `/v1/liveitems/{event_id}/artwork/{sha256}`, with the identifier of the
  same event. The hash has 64 lowercase hexadecimal characters. The relay
  does not compare the start of the URL, and it does not change the payload.
  `musicindex-live-publisher` ADR 0034 sends such a URL.
- After a display publish, the event keeps each display image and each
  listener image. The relay removes each other image.
- At the image limit, an upload first removes the earliest image that no
  display state and no listener value names. If no such image exists, it
  removes the earliest listener image that is not a display image. If no
  such image exists, it removes the image of the earlier display state.
- An upload does not remove the image of the present display state. A lease
  expiry removes each image, also each listener image.
- A payload can name an image that the relay does not hold. The relay accepts
  that payload, and the image read gives `404 artwork_not_found`.
- So an image can go before a display state names it. The broadcaster then
  gets `409 artwork_missing`, uploads the image again and publishes again.
  `musicindex-live-publisher` display task 004 does this one time.

### The token is returned one time

This service stores a SHA-256 hash of the broadcaster token and compares it in
constant time. It cannot return the token again.

A client that loses the token loses the event. HitIt writes each token to a
file with mode `0600` for this reason, and never puts a token in a database or
a log.

### Listener routes follow the publish delay

ADR 0004 gives two timelines of the same updates. The broadcaster sends the
delay of each publish in the `Listener-Delay-Secs` header. See `README.md`.

- Socket.IO `remoteValue`, and the value it sends on connect, wait for the
  delay of the last publish.
- `GET /v1/liveitems/{event_id}/remoteValue` waits for the delay too.
- `GET /v1/liveitems/{event_id}/events` (SSE) is instant.
- `GET /v1/liveitems/{event_id}/metadata` is instant.
- The display routes are instant.

A lease expiry also joins this timing. It reaches Socket.IO and
`GET /remoteValue` after the delay of the last publish, so it never
arrives before the last block. The consumers that wait for an in-band key,
such as the ICY sync of the private app, need the instant routes.

`GET /remoteValue` gives the value that listeners have now.
`GET /metadata` gives the newest publish.

Publisher ADR 0011 moves the delay from the publisher to the relay. The
publisher sends each payload immediately, with `Listener-Delay-Secs`. A
measurement of the real delay is still necessary to select a good value.

## References

- `README.md` in this repository for the full API
- `HitIt`: `docs/architecture/broadcast-chain.md`
- `HitIt`: `docs/adr/0059-broadcast-control-surface.md`
- `musicindex-live-publisher`: `docs/architecture/broadcast-chain-boundaries.md`
- `musicindex-live-publisher`: `docs/adr/0002-nowplaying-drop-file-contract.md`
