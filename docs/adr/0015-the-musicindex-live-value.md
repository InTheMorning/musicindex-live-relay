# ADR 0015: The `musicindex` Live Value

## Status

Accepted - 2026-12-07.

Accepted 2026-12-07 by the operator. The orchestrator session relayed the
decision. The operator selected the second tag, not one Socket.IO tag that
the apps examine to find a Music Index relay. The reason is that the second
tag works for a relay on each host.

Proposed 2026-12-07. The orchestrator session sent item 1 of Studio ADR
0323 §Other Repositories to this repository: give the endpoint and the
payload of `protocol="musicindex"`. Studio ADR 0323 item 5 makes the
repository that serves the endpoint the owner of what it sends. The relay
serves it.

The main session of this repository selected the form below. The operator
did not receive it as a question. The code of this record is in the same
commit, so that the other repositories can use the form. The operator
then accepted the record.

- Uses: ADR 0014 R-WIRE-3 and R-WIRE-4 for the fields and the `404`.
  ADR 0004 for the two timelines.
- Bar: crosses repositories, because musicindex-live-publisher writes the `uri`.
  Studio, HitIt and Stophammer keep it. musicindex-lib and the apps read
  it. Without the record, an agent can put a different URL in the `uri`,
  such as the SSE URL. Then each reader expects a different response.

Class: situational. The record follows Studio ADR 0323. Supersede it when a
live item no longer has a `musicindex` value, or when the value names a
different endpoint.

## Context

Studio ADR 0323 gives a live item two `podcast:liveValue` tags: the
`socket.io` value first, then the `musicindex` value. A Podcasting 2.0 app
reads the first value. An app that knows `musicindex` selects that value.

The relay gives a live item four listener endpoints: Socket.IO, SSE, the
current `remoteValue` and the latest snapshot. A reserved item also has the
display routes of ADR 0003. Before this record, the relay had no route at
`/v1/liveitems/{event_id}` with no suffix. Each client had to build each
path from the event id.

## Decision

### R-MI-1: The `uri` Is The Live Item URL

The `musicindex` value of a live item is:

```xml
<podcast:liveValue
    uri="https://api.musicindex.org/v1/liveitems/{event_id}"
    protocol="musicindex" />
```

- The origin is the public origin of the relay. `api.musicindex.org` is the
  origin of the Music Index deployment.
- `{event_id}` is the same event id as in the `socket.io` value
  `https://api.musicindex.org/event?event_id={event_id}`.
- The `uri` has no query and no trailing `/`.

### R-MI-2: The `uri` Gives A Discovery Document

`GET` at the `uri` gives `200` and one JSON object:

| Field | Value | Present |
|---|---|---|
| `protocol` | `"musicindex"` | Always |
| `version` | `1` | Always |
| `event_id` | The event id | Always |
| `metadata_url` | `/v1/liveitems/{event_id}/metadata` | Always |
| `remote_value_url` | `/v1/liveitems/{event_id}/remoteValue` | Always |
| `events_url` | `/v1/liveitems/{event_id}/events` | Always |
| `socket_io_url` | `/event?event_id={event_id}` | Always |
| `display_url` | `/v1/liveitems/{event_id}/display` | Reserved event only |
| `display_events_url` | `/v1/liveitems/{event_id}/display/events` | Reserved event only |

- Each URL is a relative reference. The client resolves it against the URL
  of the document (RFC 3986 §5). The field names of the create response are
  the same.
- An unknown event gives `404` with the error code `event_not_found`
  (ADR 0014 R-WIRE-4). The client then uses the static `podcast:value` of the
  live item, the same as for a dead Socket.IO event.
- The route needs no credential. It reads the store only, and it writes
  nothing (ADR 0014 R-BOUND-2).
- The document holds no live value. The client reads the live value from the
  routes that the document names. Each route sends the same payload as before
  (ADR 0014 R-WIRE-2).

### R-MI-3: The Version Changes Only For A Break

- A new field keeps `version` at `1`. A client ignores a field that it does
  not know.
- A change that removes a field, renames it, or changes its meaning sets
  `version` to `2`. It needs an ADR with a transition plan (ADR 0014
  R-WIRE-3).

### R-MI-4: The Create Response Gives The `uri`

The response of `POST /v1/liveitems` and of `POST /v1/liveitems/reserved`
has the field `live_item_url` with the value `/v1/liveitems/{event_id}`. The
publisher adds the public origin to it to make the `uri` of R-MI-1. The
field is additive (ADR 0014 R-WIRE-3).

### What A Client Does With The Document

This part is advisory. ADR 0004 owns the two timelines.

1. Read the document at the `uri`.
2. For the value block that the listener hears now, use `socket_io_url` or
   `remote_value_url`. They follow the listener timeline, which waits for
   the delay that the broadcaster sends.
3. `events_url` and `metadata_url` follow the instant timeline. A client
   that pays from them pays before the listener hears the track.
4. For the track, the artwork and the funding links of a reserved event, use
   `display_url` or `display_events_url` (ADR 0003, ADR 0013).

## Guards

| Rule | Guard |
|---|---|
| R-MI-1 | Manual check: the last review of the publisher diff that writes the `uri`. The relay cannot see the feed. |
| R-MI-2 | `tests/api.rs` `live_item_discovery::live_item_gives_the_discovery_document`, `live_item_discovery::live_item_of_an_unknown_event_gives_404`, `reserved::live_item_of_a_reserved_event_names_the_display_routes` |
| R-MI-2 | `tests/api.rs` `live_item_discovery::static_routes_keep_priority_over_the_discovery_route`: `/v1/liveitems/info` stays the build info route. |
| R-MI-3 | Manual check: the last review of the diff. |
| R-MI-4 | `tests/api.rs` the helper `create_event` and the reserve field lists. |

## Consequences

- The relay has the route `GET /v1/liveitems/{event_id}`. The static
  segments `reserved`, `health` and `info` keep their routes. An event id has
  22 characters, so it never equals one of them.
- `README.md` and `docs/interoperability.md` show the route and the field
  (ADR 0014 R-WIRE-5).
- The Socket.IO path does not change. A Podcasting 2.0 app sees no change.

## Alternatives

- The SSE URL `/v1/liveitems/{event_id}/events` as the `uri`. Not chosen:
  SSE follows the instant timeline, and the client then has no URL for the
  listener timeline, the display state or a later transport.
- A new HLS or WebSocket transport. Not chosen: no client needs it now. A
  later transport is a new field of the document (R-MI-3).
- Absolute URLs in the document. Not chosen: the relay does not know its
  public origin behind a proxy. The create response uses relative paths for
  the same reason.

## References

- Studio ADR 0323 (musicindex-studio commit `1558ee5`)
- ADR 0003, ADR 0004, ADR 0013 and ADR 0014
- `README.md` §RSS `podcast:liveValue`
