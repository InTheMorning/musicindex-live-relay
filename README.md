# MusicIndex Live Relay

`musicindex-live-relay` is a small Rust service for relaying live metadata updates over HTTP, Socket.IO, and server-sent events.

A broadcaster creates a live item and receives a broadcaster token one time. It publishes metadata with that token. Listener apps receive `remoteValue` updates over Socket.IO. HTTP snapshot reads and SSE are fallback and debug transports.

The relay keeps all live state in memory. Only the identity of a reserved live item goes to a file on disk. See "Reserve Live Item" below.

## Quick Start

These commands start a relay on the local host, make a live item, publish one value and read that value. They use `curl` and `jq`.

```sh
cargo run
```

In a second terminal:

```sh
curl -sS -X POST http://127.0.0.1:8018/v1/liveitems > item.json
EVENT_ID="$(jq -r .event_id item.json)"
TOKEN="$(jq -r .broadcaster_token item.json)"
curl -sS -X POST "http://127.0.0.1:8018/v1/liveitems/$EVENT_ID/metadata" -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"title":"Artist - Title","value":{"model":{"type":"lightning","method":"keysend"},"destinations":[]}}'
curl -sS "http://127.0.0.1:8018/v1/liveitems/$EVENT_ID/remoteValue"
```

The last command gives the published value. A listener app gets the same value over Socket.IO. See "Subscribe With Socket.IO" below. Keep `item.json` private, because it holds the broadcaster token.

The event goes off air 90 seconds after the last publish. Send a keepalive or a new publish before that time. See "The Lease" below.

## Clients And Neighbors

| Component | Repository | Relation |
|---|---|---|
| `musicindex-live-publisher` | `musicindex-live-publisher` | The broadcaster. Sends the direct live value payload. |
| HitIt | `HitIt` | Registers live items, keeps the event registry and the tokens, and reads snapshots to show what listeners receive. Sends no payloads. |
| Listener apps | external | Read `remoteValue` over Socket.IO, or the HTTP and SSE fallbacks. |

Socket.IO `remoteValue` is the compatibility path of `musicindex-live-publisher` ADR 0009, section "Two Paths". Podcast apps that exist today use it. The next-generation path of that ADR puts the track data into the HLS stream. The tagger of that path reads the display states from `/display/events` of the relay.

Read `docs/interoperability.md` before you change a route, a body form, or the
state model. Those choices constrain three other repositories.

## Service Routes

By default the relay binds to `127.0.0.1:8018`. It serves these routes at whatever origin and path layout the host chooses to expose:

| Method | Path | Caller | Credential | Function | Section |
|---|---|---|---|---|---|
| `POST` | `/v1/liveitems` | Broadcaster | None | Creates an ephemeral live item. `/v1/liveitems/` gives the same result. | Create Live Item |
| `POST` | `/v1/liveitems/reserved` | Operator | Admin token | Reserves a live item (ADR 0001). | Reserve Live Item |
| `GET` | `/v1/liveitems/reserved` | Operator | Admin token | Lists the reserved items (ADR 0001). | List Reserved Items |
| `DELETE` | `/v1/liveitems/reserved/{event_id}` | Operator | Admin token | Deletes one reserved item (ADR 0001). | Delete Reserved Item |
| `GET` | `/v1/liveitems/{event_id}` | Listener | None | Gives the discovery document of the `musicindex` live value (ADR 0015). | The `musicindex` Live Value |
| `POST` | `/v1/liveitems/{event_id}/metadata` | Broadcaster | Broadcaster token | Publishes the live value. | Publish Metadata |
| `POST` | `/v1/liveitems/{event_id}/keepalive` | Broadcaster | Broadcaster token | Extends the lease (ADR 0002). | Keep The Event Alive |
| `POST` | `/v1/liveitems/{event_id}/grants` | Broadcaster | Primary token | Issues a grant (ADR 0017). | Grants |
| `GET` | `/v1/liveitems/{event_id}/grants` | Broadcaster | Primary token | Lists grants (ADR 0017). | Grants |
| `DELETE` | `/v1/liveitems/{event_id}/grants/{grant_id}` | Broadcaster | Primary token | Revokes a grant (ADR 0017). | Grants |
| `GET` | `/v1/liveitems/{event_id}/metadata` | Listener | None | Reads the latest live value on the instant timeline. | Read Latest Metadata |
| `GET` | `/v1/liveitems/{event_id}/remoteValue` | Listener | None | Reads the latest live value on the listener timeline (ADR 0004). | Read Latest Metadata |
| Socket.IO | `/socket.io/`, namespace `/event`, query `event_id` | Listener | None | Sends each `remoteValue` update on the listener timeline. | Subscribe With Socket.IO |
| `GET` | `/v1/liveitems/{event_id}/events` | Listener | None | Sends each `remoteValue` update as SSE on the instant timeline. | Subscribe With SSE |
| `POST` | `/v1/liveitems/{event_id}/display` | Broadcaster | Broadcaster token | Publishes the display state (ADR 0003). | Display State |
| `GET` | `/v1/liveitems/{event_id}/display` | Display app | None | Reads the display state (ADR 0003). | Display State |
| `GET` | `/v1/liveitems/{event_id}/display/events` | Display app | None | Sends each display state as SSE (ADR 0003). | Display State |
| `PUT` | `/v1/liveitems/{event_id}/artwork/{sha256}` | Broadcaster | Broadcaster token | Uploads one image (ADR 0003). | Display State |
| `GET` | `/v1/liveitems/{event_id}/artwork/{sha256}` | Display app, listener | None | Reads one image (ADR 0003, ADR 0011). | Display State |
| `GET` | `/health` | Monitor | None | Gives `ok`. | Health |
| `GET` | `/v1/liveitems/health` | Monitor | None | Gives `ok`. | Health |
| `GET` | `/v1/liveitems/info` | Monitor | None | Gives the build values (musicindex ADR 0083). | Build Info |

The column "Section" names the part of "API" below that gives the bodies and the status codes of the route.

Base the public URLs advertised in RSS on the deployment's external origin. The `api.musicindex.org` examples below show the MusicIndex deployment, not a hosting requirement.

All live state is process-local. A restart of the process removes each ephemeral live item and its broadcaster token, each latest snapshot, and each replay buffer.

A reserved live item writes its identity and grants to a SQLite state file. A restart can serve a grant end block (ADR 0017 R-GRANT-6). See "Reserve Live Item" below.

### Error Bodies

The relay gives an error as a JSON object with one key, `error`. Its value is the error code:

```json
{"error": "event_not_found"}
```

A client reads the error code, not only the status code. Two answers can have the same status code and different error codes. For example, `404 event_not_found` means that the event does not exist, and `404 metadata_not_found` means that the event is off air.

Some answers come from the HTTP layer before the relay reads the request. These answers have a plain text body and no error code:

- `413` when a body with a `Content-Length` header is larger than the body limit of the route. On a publish, a streamed body larger than 64 KiB also gets this answer.
- `415` when a publish has no `Content-Type: application/json` header.
- `400` when the body of a publish is not correct JSON.

## The Lease

Each event holds a lease in memory. A publish or a keepalive renews the
lease and sets `renewed_at` to the current time. The event stays on air
while it holds a snapshot and the time since `renewed_at` is less than
`LEASE_SECS`.

`LEASE_SECS` sets the lease duration. The default is 90 seconds. The value
must be from 10 to 86400 seconds. The relay computes the keepalive interval as
`LEASE_SECS / 3`, rounded down, and returns it to the broadcaster. The
broadcaster does not select this interval.

When a lease expires, the relay removes the event snapshot, advances
`seq`, and sends `{}` one time to each transport. The event itself stays.
A reserved event keeps its identifier and its token. The next publish
brings the event back on air.

The SSE stream and `GET /metadata` get the expiry immediately. Socket.IO and
`GET /remoteValue` get the `{}` after the delay of the last publish, so the
`{}` never arrives before the last block. Until then, they keep the last
listener value. See "The Listener Timeline" below.

When a live grant sent the snapshot, the relay first serves its end block (ADR 0017 R-GRANT-4).
The `{}` follows the end block on each timeline.

A background task checks all leases each second. After an expiry, the
replay buffer does not serve the removed snapshot.

## The Listener Timeline

A broadcaster can send the delay of a publish with the
`Listener-Delay-Secs` header (ADR 0004). See "Publish Metadata" below.

Each route reads one of two timelines of the same updates:

| Route | Timeline |
|---|---|
| Socket.IO `/socket.io/`, namespace `/event`, query `event_id`: the `remoteValue` message, and the value it sends on connect | Listener |
| `GET /v1/liveitems/{event_id}/remoteValue` | Listener |
| `GET /v1/liveitems/{event_id}/events` (SSE) | Instant |
| `GET /v1/liveitems/{event_id}/metadata` | Instant |
| `GET /v1/liveitems/{event_id}/display` and `/display/events` | Instant |

The instant timeline gets an update at the time of its publish. The
listener timeline gets the same update at that time plus the delay.

The listener timeline keeps the order of the instant timeline. A publish
with no header and no waiting update changes the listener value at once.
This is the same behavior as before ADR 0004.

ADR 0017 R-GRANT-4 protects a pending end block from replacement.
A full list can hold one more update after each end block.
Each end block can thus increase the count limit by one, and the byte limit
by one end block.

A client that pays from SSE pays before the listener hears the track.
Only a client that waits for an in-band key can pay from SSE.

## API

### Create Live Item

```http
POST /v1/liveitems
```

Creates a new live metadata event. This endpoint is public. `POST /v1/liveitems/` is also accepted for trailing-slash tolerant clients and proxies.

Response:

```json
{
  "event_id": "<random opaque id>",
  "broadcaster_token": "<random secret token>",
  "metadata_url": "/v1/liveitems/<event_id>/metadata",
  "remote_value_url": "/v1/liveitems/<event_id>/remoteValue",
  "events_url": "/v1/liveitems/<event_id>/events",
  "socket_io_url": "/event?event_id=<event_id>",
  "live_item_url": "/v1/liveitems/<event_id>"
}
```

`live_item_url` is the path of the `musicindex` live value (ADR 0015). See "The `musicindex` Live Value" below.

The relay returns the broadcaster token one time only. It stores only a SHA-256 hash of the token, and it compares a token in constant time.

Status codes:

- `200` with the new live item.
- `429` with error code `create_rate_limited` when the relay got `MAX_CREATES_PER_SEC` create requests in the present second of its clock. This limit is for all clients together.
- `503` with error code `max_active_events_reached` when the relay holds `MAX_ACTIVE_EVENTS` live items.

### Reserve Live Item

```http
POST /v1/liveitems/reserved
Authorization: Bearer <admin_token>
Content-Type: application/json
```

Reserves a live item with a durable identity (ADR 0001). Only the operator
can reserve an item. The request needs the admin token that `ADMIN_TOKEN`
sets. The relay compares the admin token in constant time.

Request body, optional:

```json
{
  "label": "weekly show"
}
```

`label` is an operator name. It is optional. It must not be empty, and it can
hold at most 200 characters. Two reserved items cannot have the same label.
An empty body reserves an item with no label. The body limit is 4 KiB.

Response, with status `201 Created`:

```json
{
  "event_id": "<random opaque id>",
  "broadcaster_token": "<random secret token>",
  "metadata_url": "/v1/liveitems/<event_id>/metadata",
  "remote_value_url": "/v1/liveitems/<event_id>/remoteValue",
  "events_url": "/v1/liveitems/<event_id>/events",
  "socket_io_url": "/event?event_id=<event_id>",
  "live_item_url": "/v1/liveitems/<event_id>",
  "label": "weekly show"
}
```

The response has the same fields as `POST /v1/liveitems`, and `label`. When
the request has no label, the response has no `label` field.

The relay returns the broadcaster token one time only. The state file holds
the event identifier, the SHA-256 hash of the token, the label, the creation
time, and the item class. It also holds grants and their end blocks
(ADR 0017 R-GRANT-6). It never holds a token, snapshot, sequence number,
or replay buffer.

A reserved item uses the same publish, keepalive, read, SSE, and Socket.IO
routes as an ephemeral item. The lease applies to it in the same way.

Status codes:

- `201` when the relay reserved the item. The body holds the token.
- `400` with error code `invalid_body` or `invalid_label` when the body is not valid.
- `401` when the admin token is missing or malformed.
- `403` with error code `invalid_admin_token` when the admin token is wrong.
- `404` with error code `reserved_items_disabled` when no admin token is configured. The feature is off.
- `408` with error code `request_body_timeout` when the body does not complete in `BODY_READ_TIMEOUT_SECS` seconds (ADR 0008). See "Deployment" below.
- `409` with error code `label_already_reserved` when a reserved item has the label.
- `413` when the request body is larger than 4 KiB.
- `500` with error code `store_unavailable` when the state file write failed. The body holds no other detail.
- `503` with error code `max_reserved_items_reached` when the state file holds `MAX_RESERVED_ITEMS` items.

#### Restart And Idle TTL

At startup, the relay reads each reserved item from the state file. The
stored broadcaster token stays valid after a restart. The relay logs the
state file path and the count of restored items. It logs no identifier and no
hash.

ADR 0017 R-GRANT-6 keeps grants through a restart. The relay does not
restore the earlier snapshot. If a grant sent the last block, the relay
serves that grant's end block at startup, even if the grant expired while
stopped. The end block starts at `seq` 1 and reaches the listener timeline
at once. It stays for one lease period unless a publish replaces it. A
keepalive does not renew it.

If no grant sent the last block, the restored item has no snapshot. Until
the next publish, `remoteValue` and Socket.IO give `{}`, the metadata read
gives `404 metadata_not_found`, and a keepalive gives `409 lease_expired`.
The sequence number starts at zero.

The earlier replay buffer does not survive. An SSE client with an old
`Last-Event-ID` can get no replay, and a new `id` can be lower.

The idle TTL does not remove a reserved item. The lease applies to it. A
lease expiry removes the snapshot, and the item and its identifier stay.

If the state file is corrupt or the relay cannot read it, the relay stops at
startup with a non-zero exit code. The log line `relay stopped with an error`
names the path and the cause. The relay does not delete the file or make it
again.

### List Reserved Items

```http
GET /v1/liveitems/reserved
Authorization: Bearer <admin_token>
```

Returns the reserved items, oldest first (ADR 0001). The request needs the
admin token. The list never holds an ephemeral item. A client that needs a
list of its ephemeral items must keep its own registry.

Response, with status `200 OK`:

```json
{
  "reserved": [
    {
      "event_id": "<random opaque id>",
      "label": "weekly show",
      "created_at": "2026-09-09T18:00:00Z",
      "last_publish_at": "2026-09-09T19:30:00Z"
    }
  ]
}
```

The body is an object that holds the `reserved` array. It is not a bare
array. With no reserved item, the body is `{"reserved": []}`.

- `label` is absent when the item has no label.
- `created_at` is the reserve time. A restart keeps it.
- `last_publish_at` is the time of the last accepted publish. A keepalive
  does not change it. It is absent when the item has not published since the
  relay started, because the relay keeps it in memory only.

The list never holds a broadcaster token or a token hash.

Status codes:

- `200` with the list.
- `401` when the admin token is missing or malformed.
- `403` with error code `invalid_admin_token` when the admin token is wrong.
- `404` with error code `reserved_items_disabled` when no admin token is configured. The feature is off.

### Delete Reserved Item

```http
DELETE /v1/liveitems/reserved/{event_id}
Authorization: Bearer <admin_token>
```

Deletes one reserved item (ADR 0001). The request needs the admin token.

**A delete is permanent.** The relay removes the row from
the state file first, then removes the item from memory. A restart does not
restore the item. The broadcaster token of the item becomes invalid.

After a delete:

- Each route of that identifier answers `404` with error code
  `event_not_found`. This includes `metadata`, `remoteValue`, `events`, a
  publish and a keepalive.
- Each SSE stream of the item ends. A reconnect gets `404`.
- Each Socket.IO client of the item gets `{}` and is disconnected. A
  reconnect gets `{}` and is disconnected, as for each unknown event.

The route never deletes an ephemeral item. An ephemeral identifier gets the
same `404` as an identifier that does not exist, and the item stays.

Status codes:

- `204` when the relay deleted the item. The body is empty.
- `401` when the admin token is missing or malformed.
- `403` with error code `invalid_admin_token` when the admin token is wrong.
- `404` with error code `reserved_items_disabled` when no admin token is configured. The feature is off.
- `404` with error code `event_not_found` when no reserved item has the identifier. An ephemeral identifier gets this answer.
- `500` with error code `store_unavailable` when the state file write failed. The item stays. The body holds no other detail.

The two `404` answers differ in the error code. A client can also tell them
apart from the credential: `reserved_items_disabled` comes before the relay
examines the credential.

### Publish Metadata

```http
POST /v1/liveitems/{event_id}/metadata
Authorization: Bearer <broadcaster_token>
Content-Type: application/json
Listener-Delay-Secs: <optional, a whole number of seconds>
```

Request body:

```json
{
  "event_id": "<same event_id>",
  "metadata": {}
}
```

The path `event_id` and body `event_id` must match.

The relay removes the wrapper and keeps only the `metadata` value. Listeners get that value. The wrapped form is a debug and inspection shape. `musicindex-live-publisher` sends the direct form below. See `docs/interoperability.md`.

For compatibility with the widely used Socket.IO live value implementation, the relay also accepts the live value payload directly. "`remoteValue` Payload" below gives the recommended shape:

```json
{
  "title": "This is the title for this block.",
  "image": "https://example.com/art.png",
  "line": ["this is line 1", "this is line 2"],
  "link": {
    "text": "This is the text for the link",
    "url": "https://podcastindex.social"
  },
  "description": "this would be an area for something like show notes",
  "value": {
    "model": {
      "type": "lightning",
      "method": "keysend"
    },
    "destinations": []
  },
  "type": "person",
  "feedGuid": "optional-feed-guid",
  "itemGuid": "optional-item-guid"
}
```

A broadcaster can send the optional request header `Listener-Delay-Secs` with a publish (ADR 0004). The value is a whole number of seconds from 0 to `MAX_LISTENER_DELAY_SECS`. With no header, the delay is 0. The relay keeps the delay of the last accepted publish. A restart clears it, the same as the snapshot.

The delay sets the listener timeline. See "The Listener Timeline" above.

On success, the relay increments the live item's sequence number. It stores the latest snapshot and appends the update to the replay buffer. It sends the same raw payload over SSE for fallback clients. It also updates the listener timeline, and sends the Socket.IO `remoteValue` event when the update reaches that timeline. See "The Listener Timeline" above.

The publish also renews the event lease. See "The Lease" above.

Response:

```json
{
  "event_id": "<event_id>",
  "accepted": true,
  "seq": 1,
  "lease_secs": 90,
  "keepalive_interval_secs": 30
}
```

`lease_secs` is the current `LEASE_SECS` value. `keepalive_interval_secs` is the maximum time between a publish and the next keepalive.

Status codes:

- `200` when the relay accepts the publish.
- `400` with error code `event_id_mismatch` when the path and body event IDs differ. The error code is `invalid_event_id` when the body `event_id` is not a string.
- `400` with a plain text body when the body is not correct JSON. See "Error Bodies" above.
- `400` with error code `invalid_payload` when the live value is not a JSON object. This applies to a direct payload, and to the `metadata` value of a wrapped body.
- `400` with error code `invalid_listener_delay` when the `Listener-Delay-Secs` value is not a whole number from 0 to `MAX_LISTENER_DELAY_SECS`.
- `400` with the same error code when the request sends `Listener-Delay-Secs` more than one time.
- `401` with error code `missing_bearer_token`, `invalid_bearer_token` or `invalid_authorization_header` when the bearer token is missing or malformed.
- `403` with error code `invalid_token` when the bearer token is wrong.
- `404` with error code `event_not_found` when the event does not exist.
- `408` with error code `request_body_timeout` when the body does not complete in `BODY_READ_TIMEOUT_SECS` seconds (ADR 0008). See "Deployment" below.
- `413` with a plain text body when the request body is larger than 64 KiB. See "Error Bodies" above.
- `413` with error code `payload_too_large` when the compact JSON text of the payload is larger than 64 KiB (ADR 0016 R-PAYLOAD-6). This can occur with a smaller request body. For example, a number such as `1e15` has more characters in its compact form.
- `415` with a plain text body when the request has no `Content-Type: application/json` header.
- `429` with error code `publish_rate_limited` when the per-event publish rate limit is exceeded. A bad `Listener-Delay-Secs` header does not use a slot of this limit.

The relay matches the `Bearer` scheme without regard to case, such as `bearer` and `BEARER`.

The relay distinguishes the wrapped form from the direct form by exact key match. The relay treats a request body as wrapped only when the JSON object has exactly the two keys `event_id` and `metadata`. The relay treats an object with additional or different keys as a direct live value payload. The live value is always a JSON object.

The relay keeps the JSON value of a payload, not its text. It sends the payload as compact JSON, and the keys of an object can come in a different order.

### Keep The Event Alive

```http
POST /v1/liveitems/{event_id}/keepalive
Authorization: Bearer <broadcaster_token>
```

A broadcaster sends a keepalive between publishes to keep the event lease
alive. The relay ignores the request body. Send the request with no body.

Response:

```json
{
  "event_id": "<event_id>",
  "lease_expires_at": "2026-09-27T18:00:00Z",
  "keepalive_interval_secs": 30
}
```

Status codes:

- `401` when the bearer token is missing or malformed.
- `403` when the bearer token is wrong.
- `404` when the event does not exist.
- `409` with error code `lease_expired` when the event holds no snapshot, or when the snapshot is a grant end block (ADR 0017 R-GRANT-4). Publish to bring the event back on air.
- `429` when the per-event publish rate limit is exceeded. A keepalive shares this limit with a publish.

The relay matches the `Bearer` scheme without regard to case, such as `bearer` and `BEARER`, as for a publish. The `401`, `403` and `404` answers have the error codes of a publish.

A keepalive never restores a removed snapshot. Only a publish brings an event back on air.

### Grants

ADR 0017 R-GRANT-1 defines grants for reserved events. Each route needs
`Authorization: Bearer <primary_token>`. The primary token is the
broadcaster token from the reserve response.

#### Issue A Grant

```http
POST /v1/liveitems/{event_id}/grants
Authorization: Bearer <primary_token>
Content-Type: application/json
```

Request:

```json
{
  "label": "DJ Sam, Friday",
  "expires_in_secs": 14400,
  "end_block": { "...": "the dead block of publisher ADR 0033" }
}
```

The label has 1 to 64 characters and cannot contain only white space.
`expires_in_secs` is optional and has a range of 60 to 31,622,400 seconds.
Without it, the grant has no end time. The relay uses its own clock.
The required `end_block` is an object with compact JSON of at most 8 KiB.
The issue body limit is 12 KiB. Unknown keys are not permitted.

Response `201`:

```json
{
  "event_id": "AbCdEfGhIjKlMnOpQrStUv",
  "grant_id": "WxYz0123456789AbCdEfGh",
  "token": "the grant token",
  "label": "DJ Sam, Friday",
  "issued_at": "2026-12-14T18:00:00Z",
  "expires_at": "2026-12-14T22:00:00Z"
}
```

The relay returns the token only at issue and stores its SHA-256 hash.
`expires_at` is RFC 3339 or `null` when the grant has no end time.

#### List Grants

```http
GET /v1/liveitems/{event_id}/grants
Authorization: Bearer <primary_token>
```

Send no request body. Response `200`:

```json
{
  "event_id": "AbCdEfGhIjKlMnOpQrStUv",
  "grants": [
    {
      "grant_id": "WxYz0123456789AbCdEfGh",
      "label": "DJ Sam, Friday",
      "issued_at": "2026-12-14T18:00:00Z",
      "expires_at": "2026-12-14T22:00:00Z"
    }
  ]
}
```

The list holds grants that have not ended, in issue time order.
It gives no token, token hash or end block. Ignore unknown response keys.

#### Revoke A Grant

```http
DELETE /v1/liveitems/{event_id}/grants/{grant_id}
Authorization: Bearer <primary_token>
```

Send no request body. Response `200`:

```json
{
  "event_id": "AbCdEfGhIjKlMnOpQrStUv",
  "grant_id": "WxYz0123456789AbCdEfGh",
  "revoked": true,
  "end_block_served": true
}
```

`end_block_served` is `true` if the relay served the grant's end block.

#### Grant Checks And Status Codes

ADR 0017 R-GRANT-1 gives this check order. The relay reads the body before
the credential checks. Thus a declared body length above 12 KiB can get
`413`, and a slow body can get `408`, before a credential error.

1. Check the bearer header, then check that the event exists.
2. Check the primary token, then check that the event is reserved.
3. For issue, read and check the body, label and end block in that order.
4. Check the grant rate limit, then the grant limit or grant identifier.
5. For issue and revoke, write the state file.

| Status and code | Route | Cause |
|---|---|---|
| `401 missing_bearer_token`, `invalid_authorization_header`, `invalid_bearer_token` | Each | The bearer header is missing or malformed. |
| `404 event_not_found` | Each | The event does not exist. |
| `403 grant_cannot_manage` | Each | A live grant token cannot manage grants. |
| `403 invalid_token` | Each | The token is not the primary token or a live grant token. |
| `409 event_not_reserved` | Each | The event is ephemeral. |
| `408 request_body_timeout` | Issue | The body did not complete in time. |
| `413 payload_too_large` | Issue | The body or end block exceeds its limit. A declared length error can have a plain text body. |
| `400 invalid_body` | Issue | The body is not a JSON object. |
| `400 invalid_grant` | Issue | A key, required field, field type or expiry is invalid. |
| `400 invalid_label` | Issue | The label is empty, white space only or too long. |
| `400 invalid_end_block` | Issue | The end block is not an object. |
| `429 grant_rate_limited` | Each | The event used its grant request slots for this second. |
| `409 grant_limit_reached` | Issue | The event has `MAX_GRANTS_PER_EVENT` live grants. |
| `404 grant_not_found` | Revoke | The grant is absent or ended. |
| `500 store_unavailable` | Issue, revoke | The state file write failed. The grant does not change. |

#### Grant Access And End

ADR 0017 R-GRANT-2 permits a grant token to publish a live value, send a
keepalive, publish a display state and upload an image. The same checks
apply as for the primary token. A grant token cannot manage grants. No event
token can delete a reserved event. An ended grant token gets
`403 invalid_token`.

ADR 0017 R-GRANT-3 ends a grant at revoke or at its end time. The relay
removes it from memory and the state file. A failed revoke write leaves the
grant valid. An expiry write failure does not keep the grant valid. The relay
retries the delete and removes expired grants at startup.

ADR 0017 R-GRANT-4 serves the end block when the ended grant sent the last
block. SSE and metadata get it at once. Socket.IO and `remoteValue` get it
after the last publish delay. The end block does not renew the lease. A
keepalive on an end block gets `409 lease_expired`, so the sender must
publish again. A later lease expiry sends `{}` after it. If that grant sent
the present display state, the relay sets it to `{"track": null}` and sends
the change.
A different sender's block or display state stays. The relay does not check
payment destinations in the end block or keep its relay image.

### Read Latest Metadata

```http
GET /v1/liveitems/{event_id}/metadata
```

Returns the latest published metadata snapshot. This route always follows
the instant timeline (ADR 0004). See "The Listener Timeline" above.

Response:

```json
{
  "event_id": "<event_id>",
  "seq": 1,
  "updated_at": "2026-04-27T12:34:56Z",
  "renewed_at": "2026-04-27T12:34:56Z",
  "lease_expires_at": "2026-04-27T12:36:26Z",
  "metadata": {}
}
```

`renewed_at` is the time of the last publish or keepalive. `lease_expires_at` is `renewed_at` plus `LEASE_SECS`.

Status codes:

- `200` with the snapshot.
- `404` with error code `event_not_found` when the event does not exist.
- `404` with error code `metadata_not_found` when the event exists but holds
  no snapshot. The event has had no publish, or its lease is expired. See
  "The Lease" above. A reserved item that a restart restored has no
  snapshot until its next publish, unless startup served a grant end block
  (ADR 0017 R-GRANT-6).

The Socket.IO-compatible raw payload is also available at:

```http
GET /v1/liveitems/{event_id}/remoteValue
```

When the event exists but has no published metadata yet, this endpoint returns `200 OK` with `{}`, as Socket.IO does at connect. It returns `404` with error code `event_not_found` only when the event does not exist. This route always follows the listener timeline (ADR 0004). See "The Listener Timeline" above.

### Subscribe With Socket.IO

Socket.IO is the primary app-facing transport of the relay because it matches the existing live value implementation used by The Split Kit. In the full chain, it is the compatibility path of `musicindex-live-publisher` ADR 0009.

Connect to namespace `/event` with `event_id` in the query string. Replace the origin with the relay host's public origin:

```js
import { io } from "socket.io-client";

const socket = io("https://api.musicindex.org/event", {
  query: { event_id: "<event_id>" }
});

socket.on("remoteValue", payload => {
  applyRemoteValue(payload);
});
```

The relay immediately emits the current `remoteValue` payload after a successful connection. If the event has no published metadata yet, it emits `{}`. This is the listener timeline value, not always the newest published payload. See "The Listener Timeline" above. A publish with a delay reaches this emit after the delay. Future publishes emit the raw live value payload:

```json
{
  "title": "...",
  "image": "...",
  "line": ["..."],
  "value": {
    "model": {
      "type": "lightning",
      "method": "keysend"
    },
    "destinations": []
  },
  "type": "person"
}
```

The Socket.IO server uses namespace `/event` and the standard Engine.IO request path `/socket.io`.

A client without a Socket.IO library can use the Engine.IO polling transport. Put `event_id` in the query of the first request. The relay reads `event_id` from the request that starts the session:

```sh
curl -i 'https://api.musicindex.org/socket.io/?event_id=EVENT_ID&EIO=4&transport=polling'
curl -i -X POST 'https://api.musicindex.org/socket.io/?event_id=EVENT_ID&EIO=4&transport=polling&sid=SID' --data-binary '40/event,'
curl -i 'https://api.musicindex.org/socket.io/?event_id=EVENT_ID&EIO=4&transport=polling&sid=SID'
```

The first request gives the session identifier `sid`. The second request connects to the namespace `/event`. The third request reads the packets. Each `remoteValue` packet has this form:

```text
42/event,["remoteValue", { ...payload... }]
```

One response can hold more than one packet. The record separator `U+001E` separates the packets.

Above the listener-connection limit of one client address, the relay
refuses the connection (ADR 0007). It sends `{}` on `remoteValue`, then
disconnects the client, as for an unknown event. See "The Client Address"
below. Above `MAX_SOCKETIO_CONNECTIONS`, the global limit of open
Socket.IO connections, the relay does the same.

Each Engine.IO handshake counts against the connect rate of its client
address. A handshake is a request to `/socket.io/` with no `sid` query
parameter. Above the rate, the relay answers `429` with the error code
`listener_limit_reached` to that request.

The Socket.IO server closes a session with no namespace connect after 10
seconds.

### Subscribe With SSE

```http
GET /v1/liveitems/{event_id}/events
Accept: text/event-stream
```

The SSE stream is public and is intended as a fallback/debug transport. Each metadata update is emitted with the same event name and data shape used by the Socket.IO live value implementation:

```text
event: remoteValue
id: <seq>
data: {"title":"...","image":"...","line":["..."],"value":{...},"type":"person"}
```

When `Last-Event-ID` is present and valid, the relay replays buffered events with `seq > Last-Event-ID` before streaming live updates.
The replay buffer keeps the last 100 metadata updates and at most 256 KiB of payload text for each live item.

The replay buffer is in memory only. After a restart, a reserved item has an empty replay buffer, and its `seq` starts again at zero. See "Restart And Idle TTL" above.

The stream also sends periodic keepalive comments.

SSE always follows the instant timeline (ADR 0004). It never waits for
the delay of a publish. See "The Listener Timeline" above.

Above the listener-connection limit of one client address, the relay
answers `429` with the error code `listener_limit_reached` (ADR 0007). See
"The Client Address" below. Above the global limit, the relay answers
`503` with the error code `max_sse_connections_reached`.

### Display State

ADR 0003 adds an optional display path for a private app. Only a reserved
item has a display state. The display path does not share data with the live
value. `remoteValue`, `/events`, Socket.IO and the metadata route do not send
a display state. A display route does not send a live value.

A display state is one JSON object:

```json
{
  "track": {
    "artist": "Artist",
    "title": "Title",
    "artwork": { "sha256": "<64 lowercase hex characters>", "mime": "image/jpeg" },
    "songLine": "Artist - Title",
    "value": { "eventGuid": "event123", "blockGuid": "block456" },
    "album": "Album Name",
    "playId": "ls-1795656378730-2-30665",
    "pubDate": "2026-11-12",
    "funding": [{ "url": "https://example.org/support", "label": "Support" }]
  }
}
```

- The object has only the key `track`.
- `track` is `null` when nothing plays. Send `null` explicitly.
- A `track` object has the required keys `artist`, `title` and `artwork`.
  It can also have `songLine`, `value`, `album`, `playId`, `pubDate` and
  `funding`.
  `artist` and `title` are strings.
- `songLine` is an optional string of 1 to 1,024 characters. It is the ICY
  title line that the broadcaster sends (ADR 0013).
- `value` is an optional object with only the keys `eventGuid` and
  `blockGuid`. Each is a string of 1 to 128 characters. It names the live
  value block of the track (ADR 0013).
- `album` is an optional string of 1 to 1,024 characters. It is the album of
  the track (ADR 0013).
- `playId` is an optional string of 1 to 128 characters or `null` (ADR 0013).
  The relay passes it through without a change. An empty string gives
  `400 invalid_display`.
- `pubDate` is an optional 10-character string in `YYYY-MM-DD` format
  (ADR 0013). Each digit is an ASCII digit. The date must be a calendar day.
  `null` and an invalid date give `400 invalid_display`. The relay passes it
  through without a change and does not compare it with its clock.
- `funding` is an optional array of 1 to 3 entries. Each entry has a `url`
  string of 1 to 512 characters and can have a `label` string of 1 to 128
  characters. The URL uses `http` or `https`, has a host, and has no white
  space or control character. A label has no white space at either end.

  Entries cannot repeat a URL or have other keys. `null`, an empty array and
  an array with one incorrect entry give `400 invalid_display`. The relay
  passes the array through without a change (ADR 0013).
- `artwork` has one of three forms:
  - `{"sha256": "…", "mime": "…"}`. `sha256` is 64 lowercase hexadecimal
    characters. `mime` is `image/jpeg` or `image/png`. The relay must hold
    the image for the item, and `mime` must be its stored type. Upload the
    image first. See "Upload An Image" below.
  - `{"url": "…"}`. The URL uses `http` or `https`, and it has at most 2,048
    characters. The relay does not fetch the image. A client loads it.
  - `null` when the track has no image.

The display state and the images are in memory only. A restart gives
`{"track": null}`, a display `seq` of zero, an empty display replay buffer and
no image.

When the lease of an item expires, the relay also sets its display state to
`{"track": null}` and sends that state on `/display/events`. If the display
state is `{"track": null}` at the expiry, the relay sends nothing more. The
relay also removes every image of the item, with or without a display state.
A display publish and an image upload do not renew the lease. See "The Lease"
above.

The relay examines the leases one time each second. An item that has no live
lease keeps no image. The relay removes an upload to such an item in one
second or less. To keep images, publish the live value and send keepalives.

#### Publish The Display State

```http
POST /v1/liveitems/{event_id}/display
Authorization: Bearer <broadcaster_token>
Content-Type: application/json
```

The body is a display state. The body limit is 8 KiB. A display publish uses
the per-event publish rate limit, the same limit as a publish and a
keepalive.

Response:

```json
{
  "event_id": "<event_id>",
  "accepted": true,
  "seq": 1
}
```

`seq` is the sequence number of the display stream. It is not the `seq` of
the live value.

Status codes:

- `200` when the relay accepts the display state.
- `400` with error code `invalid_display` when the body is not a display
  state. This includes a URL with a scheme that is not `http` or `https`.
  It also includes a URL longer than 2,048 characters and a `mime` that differs
  from the stored type of the image.
- `401` with error code `missing_bearer_token`, `invalid_bearer_token` or
  `invalid_authorization_header` when the bearer token is missing or
  malformed. These are the codes of a publish.
- `403` with error code `invalid_token` when the bearer token is wrong.
- `404` with error code `event_not_found` when the item does not exist.
- `409` with error code `event_not_reserved` when the item is ephemeral.
- `409` with error code `artwork_missing` when the relay does not hold the
  image of `artwork.sha256` for the item. Upload the image, then publish
  again.
- `408` with error code `request_body_timeout` when the body does not
  complete in `BODY_READ_TIMEOUT_SECS` seconds (ADR 0008). See
  "Deployment" below.
- `413` when the body is larger than 8 KiB. The error code is
  `payload_too_large`. A request with a `Content-Length` header over the
  limit gets `413` with a plain text body.
- `429` with error code `publish_rate_limited` when the per-event publish
  rate limit is exceeded.

The relay examines the credential before the body. A body error does not come
before a `401`, `403`, `404` or `409 event_not_reserved` answer. Only a
`Content-Length` header over the limit comes first. That request gets the
plain text `413` before the relay examines the credential. The relay
examines `artwork_missing` and the stored type last, after the rate limit.

#### Read The Display State

```http
GET /v1/liveitems/{event_id}/display
```

Returns the present display state, with its display sequence number:

```json
{
  "seq": 12,
  "track": {"artist": "Artist", "title": "Title", "artwork": null}
}
```

- `seq` is the `id` of the same state on `/display/events`. A client can read
  this route, and then open the stream with `Last-Event-ID` set to a lower
  value to get the states before it. The replay buffer holds the last 100
  states.
- Before the first publish, and after a restart, the body is
  `{"seq": 0, "track": null}`.
- `track` has the shape of §The Display State. Ignore an unknown top-level
  key.

Status codes:

- `200` with the display state.
- `404` with error code `event_not_found` when the item does not exist.
- `409` with error code `event_not_reserved` when the item is ephemeral.

#### Subscribe To The Display State

```http
GET /v1/liveitems/{event_id}/display/events
Accept: text/event-stream
```

Each display state comes as one SSE event:

```text
event: display
id: <display seq>
data: {"track":{"artist":"Artist","title":"Title","artwork":null}}
```

The stream has its own sequence number and its own replay buffer of the last
100 display states. When `Last-Event-ID` is present and valid, the relay
replays the display states with a display `seq` greater than that value. With
no `Last-Event-ID`, the relay first sends the present display state, with its
present display `seq` as the `id`. Before the first publish, that state is
`{"track": null}` with the `id` 0. A client thus needs no separate read before
it subscribes.

The relay never sends a state twice on one stream. The stream sends no
image bytes. A delete of the item ends the stream.

Status codes:

- `200` with the stream.
- `404` with error code `event_not_found` when the item does not exist.
- `409` with error code `event_not_reserved` when the item is ephemeral.
- `429` with error code `listener_limit_reached` above the listener-
  connection limit of one client address (ADR 0007). See "The Client
  Address" below. The display streams and the `/events` streams share
  this limit.
- `503` with error code `max_sse_connections_reached` when the relay has
  `MAX_SSE_CONNECTIONS` streams open. The display streams and the `/events`
  streams share this limit.

#### Upload An Image

```http
PUT /v1/liveitems/{event_id}/artwork/{sha256}
Authorization: Bearer <broadcaster_token>
```

The body is the image bytes. `{sha256}` is the SHA-256 of the body, as 64
lowercase hexadecimal characters. The body must start with the JPEG bytes
`FF D8 FF` or the PNG bytes `89 50 4E 47 0D 0A 1A 0A`. The relay gets the
image type from these bytes only. It ignores the `Content-Type` header of
the request.

The body limit is `ARTWORK_MAX_BYTES`, 524,288 bytes by default. An upload
uses the per-event publish rate limit, the same limit as a publish.

Response:

```json
{
  "event_id": "<event_id>",
  "sha256": "<64 lowercase hex characters>",
  "mime": "image/jpeg",
  "stored": true
}
```

`mime` is the type that the relay read from the first bytes. `stored` is
`false` when the item held the image already. The relay then changes nothing.

Status codes:

- `200` when the relay holds the image after the request.
- `400` with error code `sha256_mismatch` when `{sha256}` is not the SHA-256
  of the body. This includes a `{sha256}` that is not 64 lowercase
  hexadecimal characters.
- `400` with error code `unsupported_image` when the body does not start
  with the JPEG bytes or the PNG bytes.
- `401` with error code `missing_bearer_token`, `invalid_bearer_token` or
  `invalid_authorization_header` when the bearer token is missing or
  malformed.
- `403` with error code `invalid_token` when the bearer token is wrong.
- `404` with error code `event_not_found` when the item does not exist.
- `409` with error code `event_not_reserved` when the item is ephemeral.
- `408` with error code `request_body_timeout` when the body does not
  complete in `BODY_READ_TIMEOUT_SECS` seconds (ADR 0008). See
  "Deployment" below.
- `413` when the body is larger than `ARTWORK_MAX_BYTES`. The error code is
  `payload_too_large`. A request with a `Content-Length` header over the
  limit gets `413` with a plain text body.
- `429` with error code `publish_rate_limited` when the per-event publish
  rate limit is exceeded.

The relay examines the credential before the body, as for a display publish.

#### Read An Image

```http
GET /v1/liveitems/{event_id}/artwork/{sha256}
```

Returns the image bytes with these headers:

```text
Content-Type: image/jpeg
Cache-Control: public, max-age=31536000, immutable
X-Content-Type-Options: nosniff
```

`Content-Type` is the stored type, `image/jpeg` or `image/png`. The bytes of
a path never change, so a client can keep an image in its cache.

Status codes:

- `200` with the image.
- `404` with error code `artwork_not_found` when the relay does not hold the
  image for the item.
- `404` with error code `event_not_found` when the item does not exist.
- `409` with error code `event_not_reserved` when the item is ephemeral.

#### Image Retention

An item holds at most `MAX_EVENT_IMAGES` images. The relay holds at most
`MAX_RESERVED_ITEMS` multiplied by `MAX_EVENT_IMAGES` images of
`ARTWORK_MAX_BYTES`.

- A display image is the image of the present display state, or the image
  of the most recent earlier state with a relay image. A state with no relay
  image, such as `null` or a URL, does not remove that image.
- A listener image is an image that the listener timeline names (ADR 0011).
  The present listener value can name it, or a pending listener update. A
  payload names an image when its top-level `image` string ends with
  `/v1/liveitems/{event_id}/artwork/{sha256}`, with the identifier of the
  same item. The hash has 64 lowercase hexadecimal characters. The relay
  does not compare the start of the URL.
- A display publish keeps each display image and each listener image. It
  removes each other image.
- An upload does not make the item hold more than `MAX_EVENT_IMAGES` images.
  At the limit, the relay first removes one image, the earliest upload of
  the first group that has an image:
  1. an image that is not a display image and not a listener image,
  2. a listener image that is not a display image,
  3. the image of the earlier display state.
- An upload does not remove the image of the present display state.
- A lease expiry removes each image of the item, also each listener image.
- The relay accepts a payload that names an image that it does not hold.

An image can go before a display state names it. A broadcaster that gets
`409 artwork_missing` uploads the image again and publishes again.

## RSS `podcast:liveValue`

The relay is for use with a Podcasting 2.0 live item and an
experimental `podcast:liveValue` tag. This follows the same idea as The Split
Kit's live value work. The RSS feed tells podcast apps which live metadata
transport to use and where to connect. The live server then sends the current
chapter/value block while the stream plays.

For this relay, the recommended RSS shape is:

```xml
<podcast:liveItem
    status="live"
    start="2026-04-28T00:00:00Z"
    end="2026-04-28T03:00:00Z">

  <title>My Live Music Show</title>
  <guid isPermaLink="false">my-show-live-2026-04-28</guid>

  <enclosure
      url="https://stream.example.com/live.mp3"
      type="audio/mpeg"
      length="1" />

  <podcast:contentLink href="https://example.com/live">
    Listen live
  </podcast:contentLink>

  <podcast:value type="lightning" method="keysend" suggested="0.00000015000">
    <podcast:valueRecipient
        name="Default show split"
        type="node"
        address="030000000000000000000000000000000000000000000000000000000000000000"
        split="100" />
  </podcast:value>

  <podcast:liveValue
      uri="https://api.musicindex.org/event?event_id=GCeSvW8qLdzSdXO9rrlKGg"
      protocol="socket.io" />
</podcast:liveItem>
```

Only the public event URI belongs in RSS. The broadcaster token returned by
`POST /v1/liveitems` is a write credential and must remain private. The relay
uses Socket.IO as the compatibility transport and emits the current
`remoteValue` payload on the `/event` namespace.

### Event URI Convention

Use the Socket.IO namespace URI from the create response in the tag:

```xml
<podcast:liveValue
    uri="https://api.musicindex.org/event?event_id=<event_id>"
    protocol="socket.io" />
```

Apps connect with the standard Socket.IO client:

```js
const socket = io("https://api.musicindex.org/event", {
  query: { event_id: "<event_id>" }
});

socket.on("remoteValue", applyRemoteValue);
```

The HTTP fallback/debug endpoints are:

```text
GET /v1/liveitems/<event_id>/metadata     wrapped current snapshot
GET /v1/liveitems/<event_id>/remoteValue  raw current remoteValue payload
GET /v1/liveitems/<event_id>/events       SSE stream of remoteValue events
```

The relay sends the current payload immediately on Socket.IO connect. The HTTP
snapshot endpoints are useful for debugging and startup checks. They are also
useful in a mobile background mode, where an app can poll and close the live
connection. Apps can also poll `/remoteValue` or `/metadata` as a
conservative fallback.

A Socket.IO disconnect has two causes. The app must do a different thing for
each cause:

- **The connection stops**, for example during a relay restart. The
  Socket.IO client reconnects automatically. On the reconnect, the relay sends
  the current payload again.
- **The relay disconnects the client.** This occurs when the event is unknown
  or was deleted. It also occurs above a listener-connection limit (ADR
  0007). The relay sends `{}` first. The disconnect reason is
  `io server disconnect`. The Socket.IO client does not reconnect
  automatically.

  The app must use the static `<podcast:value>` of the live item. To find
  out if the event is dead, read `GET /v1/liveitems/<event_id>`. A `404`
  with the error code `event_not_found` means that the event is dead.

Do not use `socket.connect()` in a loop after `io server disconnect`. The
relay answers each new connect for a dead event with `{}` and a disconnect.

The direct SSE URL form is also possible:

```xml
<podcast:liveValue
    uri="https://api.musicindex.org/v1/liveitems/<event_id>/events"
    protocol="sse" />
```

The Socket.IO form is preferred for app compatibility. The SSE form remains
available for clients that deliberately choose the simpler one-way transport.

### The `musicindex` Live Value

Studio ADR 0323 gives a live item two `podcast:liveValue` tags. The
`socket.io` tag is first, and the `musicindex` tag is second. ADR 0015 owns
the `musicindex` value:

```xml
<podcast:liveValue
    uri="https://api.musicindex.org/event?event_id=<event_id>"
    protocol="socket.io" />
<podcast:liveValue
    uri="https://api.musicindex.org/v1/liveitems/<event_id>"
    protocol="musicindex" />
```

The two tags use the same event id. A Podcasting 2.0 app reads the first tag
and gets Socket.IO. An app that knows `musicindex` reads the second tag.

```http
GET /v1/liveitems/{event_id}
```

Gives `200` and the discovery document of the event. The route needs no
credential.

```json
{
  "protocol": "musicindex",
  "version": 1,
  "event_id": "<event_id>",
  "metadata_url": "/v1/liveitems/<event_id>/metadata",
  "remote_value_url": "/v1/liveitems/<event_id>/remoteValue",
  "events_url": "/v1/liveitems/<event_id>/events",
  "socket_io_url": "/event?event_id=<event_id>",
  "display_url": "/v1/liveitems/<event_id>/display",
  "display_events_url": "/v1/liveitems/<event_id>/display/events"
}
```

- Each URL is relative. Resolve it against the URL of the document.
- `display_url` and `display_events_url` are present only for a reserved
  event.
- The document holds no live value. Read the live value from the routes
  that it names. `socket_io_url` and `remote_value_url` follow the listener
  timeline. `events_url` and `metadata_url` follow the instant timeline. See
  "The Listener Timeline" above.
- A new field keeps `version` at `1`. Ignore a field that you do not know.
- An unknown event gives `404` with the error code `event_not_found`. Then
  use the static `podcast:value` of the live item.

### `remoteValue` Payload

Use the same shape for published metadata and the Socket.IO `remoteValue`
payload. It acts as a live chapter and a replacement value block. It is similar
to a `podcast:valueTimeSplit` in a recorded show. The active block changes in
real time and is not known in advance.

Recommended payload shape:

```json
{
  "title": "This is the title for this block.",
  "image": "https://example.com/art.png",
  "line": [
    "this is line 1",
    "this is line 2",
    "this is line 3",
    "this is line 4"
  ],
  "link": {
    "text": "This is the text for the link",
    "url": "https://podcastindex.social"
  },
  "description": "this would be an area for something like show notes",
  "value": {
    "model": {
      "type": "lightning",
      "method": "keysend"
    },
    "destinations": [
      {
        "name": "The Split Kit",
        "address": "030a58b8653d32b99200a2334cfe913e51dc7d155aa0116c176657a4f1722677a3",
        "customKey": "696969",
        "customValue": "boPNspwDdt7axih5DfKs",
        "split": "5",
        "fee": "false"
      }
    ]
  },
  "type": "person",
  "feedGuid": "optional-feed-guid",
  "itemGuid": "optional-item-guid"
}
```

When this payload is active, the recommended payment split for apps that support it
is `value`. The static `<podcast:value>` inside the live item remains
the fallback/default split for apps that do not support `podcast:liveValue`.
It also applies before the first live update and for reconnect failures.

### Health

```http
GET /health
```

Returns:

```text
ok
```

`GET /v1/liveitems/health` returns the same response and is useful for checking that nginx is reaching the live relay specifically. On `api.musicindex.org`, the top-level `/health` route may belong to another API service.

### Build Info

```http
GET /v1/liveitems/info
```

Returns the build values of the relay as one JSON object. The owner of this form is musicindex ADR 0083, rule R-VERSION-3.

```json
{
  "version": "0.1.0",
  "git_revision": "a1b2c3d",
  "built_at": "2026-11-18T12:00:00Z"
}
```

- `version` is the version of `Cargo.toml`.
- `git_revision` is the short hash of the commit of the build. It has the suffix `-dirty` when uncommitted changes were in the build.
- `built_at` is the build time in UTC.

An unknown value is `null`. The route needs no credential.

## Configuration

The relay reads configuration from environment variables.

| Variable | Default | Description |
| --- | --- | --- |
| `BIND` | `127.0.0.1:8018` | Socket address to listen on. |
| `MAX_ACTIVE_EVENTS` | `1000` | Maximum number of live items kept in memory. |
| `MAX_SSE_CONNECTIONS` | `1000` | Maximum concurrent SSE streams. |
| `EVENT_TTL_SECS` | `86400` | Time before inactive events expire. A reserved item does not expire. |
| `MAX_CREATES_PER_SEC` | `50` | Global cap on `POST /v1/liveitems` per second. Returns 429 when exceeded. A value of 0 turns this limit off. |
| `MAX_PUBLISHES_PER_EVENT_PER_SEC` | `20` | Per-event cap on metadata publishes per second. Keepalives, display publishes and image uploads use the same cap. Returns 429 when exceeded. A value of 0 turns this limit off. |
| `LEASE_SECS` | `90` | Lease duration for an event. Must be from 10 to 86400. See "The Lease" above. |
| `ADMIN_TOKEN` | not set | The operator credential for the reserve, list and delete routes of reserved items. Its minimum length is 16 bytes. When the operator does not set it, these routes answer `404` and the relay opens no state file. |
| `STATE_FILE` | `/var/lib/musicindex-live-relay/reserved-items.sqlite3` | The SQLite file for reserved items. The relay opens it and restores the reserved items only when the operator sets `ADMIN_TOKEN`. The parent directory must exist and be writable. |
| `MAX_RESERVED_ITEMS` | `100` | Maximum number of reserved items in the state file. |
| `MAX_GRANTS_PER_EVENT` | `8` | Maximum number of live grants for each event (ADR 0017 R-GRANT-7). Must be 1 or more. |
| `ARTWORK_MAX_BYTES` | `524288` | The body limit of an image upload, in bytes. See "Image Retention" above. |
| `MAX_EVENT_IMAGES` | `8` | The highest count of images that one reserved item holds (ADR 0011). Must be 2 or more. See "Image Retention" above. |
| `MAX_LISTENER_DELAY_SECS` | `300` | The highest value of the `Listener-Delay-Secs` header that a publish can send (ADR 0004). See "Publish Metadata" above. |
| `MAX_PENDING_LISTENER_UPDATES` | `64` | The count limit for pending listener updates of each event (ADR 0004). ADR 0017 permits one more update after an end block. Must be 1 or more. See "The Listener Timeline" above. |
| `TRUSTED_PROXIES` | `127.0.0.1,::1` | A comma-separated list of addresses and CIDR ranges that the relay trusts to set `X-Real-IP` (ADR 0007). See "The Client Address" below. |
| `MAX_LISTENER_CONNECTIONS_PER_CLIENT` | `50` | The highest count of open `/events` and `/display/events` streams, and open Socket.IO connections, of one client address (ADR 0007). A value of 0 turns this limit off. See "The Client Address" below. |
| `MAX_LISTENER_CONNECTS_PER_CLIENT_PER_SEC` | `10` | The highest count of new listener connections of one client address in one second (ADR 0007). These connections are `/events` streams, `/display/events` streams and Socket.IO connections. A value of 0 turns this limit off. See "The Client Address" below. |
| `MAX_SOCKETIO_CONNECTIONS` | `20000` | The highest count of open Socket.IO connections of the full relay (ADR 0007). See "Subscribe With Socket.IO" above. |
| `HEADER_READ_TIMEOUT_SECS` | `10` | The time the relay waits for the full header of a request, and for an idle keep-alive connection, before it closes the connection (ADR 0008). Must be 1 or more. See "Deployment" below. |
| `BODY_READ_TIMEOUT_SECS` | `30` | The time a request body has to complete after its head arrives (ADR 0008). Must be 1 or more. See "Deployment" below. |

The included systemd unit sets `ProtectSystem=strict`,
`StateDirectory=musicindex-live-relay` and `StateDirectoryMode=0700`. systemd
makes `/var/lib/musicindex-live-relay/` with the correct owner and mode 0700,
and the relay can write the state file there. If the relay cannot open or read
the state file, it stops at startup and the error names the path.

The relay makes the state file with the mode `0600`. At each start, it also
corrects an existing state file to the mode `0600` (ADR 0009).

Metadata request bodies are limited to 64 KiB. Reserve request bodies are limited to 4 KiB. Display request bodies are limited to 8 KiB. Image uploads are limited to `ARTWORK_MAX_BYTES`. Other routes are unconstrained.

ADR 0007 gives the listener-connection limits of one client address. See "The Client Address" below. The front-end proxy (for example, nginx) keeps the responsibility for the per-IP rate limits of publish and create requests. The relay's `MAX_CREATES_PER_SEC` is a global safety bound, not a per-client limit.

### The Client Address

The relay finds the client address of a request this way (ADR 0007, amended
2026-10-18):

- The relay changes the TCP peer address to its canonical form. An
  IPv4-mapped IPv6 peer, for example `::ffff:127.0.0.1`, becomes the IPv4
  address `127.0.0.1`.
- The canonical peer address can be in `TRUSTED_PROXIES`. The request can
  also have one `X-Real-IP` header with one correct IP address. Then the
  client address is that address.
- In every other condition, the client address is the canonical peer
  address.
- The relay never reads `X-Forwarded-For`. A client can set it to any
  value, so it carries no trust.

Each entry of `TRUSTED_PROXIES` is an address, or a CIDR range such as
`172.16.0.0/12`. An entry with no prefix length is an address: `/32` for
IPv4, `/128` for IPv6. A prefix length above these values is a
configuration error. A range with a bit set after its prefix length, for
example `172.18.0.1/16`, is also a configuration error.

A request can have `X-Real-IP` from a peer that `TRUSTED_PROXIES` does not
trust. The relay then uses the peer address, and ignores the header. The
first such request after a start writes one warning line to the log. The
line names the peer address and `TRUSTED_PROXIES`. It does not give the
value of `X-Real-IP`.

The default `TRUSTED_PROXIES` trusts loopback only, because the default
`BIND` sits behind a local proxy. On `api.musicindex.org`, nginx sets
`X-Real-IP $remote_addr` on every request, so a client cannot set it itself.

A relay in a container sees a different TCP peer. With a Docker bridge
network and a published port, the peer is the gateway of that network. An example gateway is `172.18.0.1`, not `127.0.0.1`. Add that gateway to
`TRUSTED_PROXIES`, or add a CIDR range that holds it.

If you do not, the
relay uses the gateway as the client address of each listener. The limit for
each client then becomes a limit for the full relay. Show the gateway
with this command:

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.Gateway}}{{end}}' CONTAINER
```

The gateway belongs to the network. If the network is made again, Docker
can assign a new subnet, and the gateway changes with it. Use a range that
holds the address pool of the Docker daemon. The default pool of a bridge
network is `172.17.0.0/16` to `172.31.0.0/16`, and `172.16.0.0/12` holds
it. When that pool is full, Docker uses `192.168.0.0/16`. Each container in
the trusted range can set `X-Real-IP`.

`MAX_LISTENER_CONNECTIONS_PER_CLIENT` and
`MAX_LISTENER_CONNECTS_PER_CLIENT_PER_SEC` apply to the client address of
`/events`, `/display/events`, and a Socket.IO connection to `/event`,
together. These three share one open-connection count and one connect-rate
count for each client address.

Above the open-connection limit, or above the connect-rate limit, the
relay answers `429` with the error code `listener_limit_reached` for SSE.
For Socket.IO, it sends `{}` on `remoteValue` and disconnects the client.
A connection meets this check before the global `503
max_sse_connections_reached` check, or the global `MAX_SOCKETIO_CONNECTIONS`
check. See "Subscribe With SSE", "Subscribe With Socket.IO", and "Subscribe
To The Display State" above.

An Engine.IO handshake counts against `MAX_LISTENER_CONNECTS_PER_CLIENT_PER_SEC`
by itself. The namespace connect, after the handshake, does not count
again. See "Subscribe With Socket.IO" above.

CORS is enabled with a permissive policy (any origin, method, and header) so browser-side podcast apps can consume the SSE and HTTP fallback endpoints directly. Lock this down at the proxy if you need stricter origin policy.

## Run

```sh
cargo run
```

With explicit configuration:

```sh
BIND=127.0.0.1:8018 MAX_ACTIVE_EVENTS=10000 cargo run
```

`--version` prints the build values in one line and starts no server (musicindex ADR 0083, rule R-VERSION-2):

```sh
cargo run -- --version
```

```text
musicindex-live-relay 0.1.0 (a1b2c3d, 2026-11-18)
```

The build script reads the git revision from Git and the build time from the clock. The build time is the time of the last run of the build script. A release build sets `RELAY_BUILT_AT`, and a build with no `.git` folder also sets `RELAY_GIT_REVISION`:

```sh
RELAY_GIT_REVISION="$(git rev-parse --short HEAD)" RELAY_BUILT_AT="$(date -u +%Y-%m-%dT%H:%M:%SZ)" cargo build --release
```

## Test

```sh
cargo fmt -- --check
cargo check
cargo test
cargo clippy -- -D warnings
```

## Deployment

The relay has three Linux packages: an Arch package, a Debian package and a Docker image (ADR 0010). `packaging/README.md` gives the command that makes each package. The Arch package and the Debian package install the systemd unit and the system user `musicindex-live-relay`. They do not enable, start or restart the unit.

The systemd unit is:

```text
systemd/musicindex-live-relay.service
```

The unit runs `/usr/bin/musicindex-live-relay` as the user `musicindex-live-relay`, sets `BIND=127.0.0.1:8018`, gives the relay the state directory `/var/lib/musicindex-live-relay/`, and restarts on failure.

For an install with no package, copy the binary to `/usr/bin/` and the unit to `/etc/systemd/system/`. Copy `packaging/sysusers.d/musicindex-live-relay.conf` to `/etc/sysusers.d/` and run `sudo systemd-sysusers` to make the user. Five failed starts in 300 seconds stop the restart loop, and systemd marks the unit `failed`. A corrupt state file causes this. `docs/runbooks/reserved-live-items.md` gives the recovery.

### Behind A Reverse Proxy

The operator can expose the relay directly or behind a reverse proxy that preserves the service routes. On `api.musicindex.org`, the relay is the service `live-relay` of a Docker Compose stack, behind nginx. `docs/runbooks/reserved-live-items.md`, section "The Docker Compose Form", gives the operator procedures of that form. Mount a volume at `/var/lib/musicindex-live-relay` to keep the reserved items, and set `TRUSTED_PROXIES` as "The Client Address" above tells.

The nginx example below sends the relay routes to `127.0.0.1:8018`. That address is correct for the systemd unit, and for a container port that the host publishes on its loopback address. The routes are:

- `/v1/liveitems` proxies to `127.0.0.1:8018`.
- `/v1/liveitems/` proxies to `127.0.0.1:8018`.
- `/socket.io/` proxies to `127.0.0.1:8018`.
- Other API routes continue to the existing Stophammer service.

Example nginx locations for that split deployment:

```nginx
location = /v1/liveitems {
    proxy_pass http://127.0.0.1:8018;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}

location ^~ /socket.io/ {
    proxy_pass http://127.0.0.1:8018;
    proxy_http_version 1.1;
    proxy_buffering off;
    proxy_cache off;
    proxy_read_timeout 1h;

    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}

location ^~ /v1/liveitems/ {
    proxy_pass http://127.0.0.1:8018;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    proxy_buffering off;
    proxy_cache off;
    proxy_read_timeout 1h;

    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}
```

The `proxy_pass` target intentionally has no trailing slash so nginx preserves the relay paths when forwarding to the service.

If nginx returns `502 Bad Gateway` for `/v1/liveitems`, nginx is matching the route but cannot reach the relay on `127.0.0.1:8018`. For the systemd unit, check the service on the host:

```sh
sudo systemctl status musicindex-live-relay --no-pager
sudo journalctl -u musicindex-live-relay -n 100 --no-pager
ss -ltnp | grep 8018
curl -i http://127.0.0.1:8018/health
curl -i -X POST http://127.0.0.1:8018/v1/liveitems
curl -i 'http://127.0.0.1:8018/socket.io/?EIO=4&transport=polling'
```

After the relay is listening locally, reload nginx and verify the proxied health route:

```sh
sudo nginx -t
sudo systemctl reload nginx
curl -i https://api.musicindex.org/v1/liveitems/health
curl -i -X POST https://api.musicindex.org/v1/liveitems
```

### Timeouts

The relay serves HTTP/1.1 only (ADR 0008). It closes a connection that does not send a full set of request headers in `HEADER_READ_TIMEOUT_SECS` seconds. The same timeout closes an idle keep-alive connection, one that waits with no new request after a response.

A route that reads a request body can answer `408` with the error code `request_body_timeout` (ADR 0008). The relay sends it when the body does not complete in `BODY_READ_TIMEOUT_SECS` seconds after its head. The relay then closes the connection. A slow flow of bytes does not extend this deadline. A route that reads no body is not affected. A broadcaster on a slow uplink raises `BODY_READ_TIMEOUT_SECS`.

Behind nginx with request buffering on, as in the example of "Behind A Reverse Proxy" above, nginx holds a slow body. The relay then never sees it, so the broadcaster does not get this `408`.
