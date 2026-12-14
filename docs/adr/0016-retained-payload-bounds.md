# ADR 0016: A Byte Bound For The Payloads That An Event Keeps

## Status

Accepted - 2026-12-09.

- Changed by: ADR 0017

The operator chose on 2026-12-09 a byte cap for each event, not one budget
for the full relay. The operator also chose 1,000 as the new default of
`MAX_ACTIVE_EVENTS`. The main session selected the cap values and the
shared payload form below.

- Changes: ADR 0004 §The Pending Updates.
- Uses: ADR 0014 R-BOUND-1 for the constants and the configuration.
- Bar: crosses repositories. HitIt and the listener apps read the replay
  and the listener timeline, and musicindex-live-publisher sends the
  payloads. Without the record, an agent can increase a cap or add a copy of a
  payload, and memory has no bound again.

Class: situational. Supersede this record when the relay keeps payloads
outside the process memory, or when it changes the replay or the listener
timeline.

## Context

Security audit finding R1, 2026-12-09: `POST /v1/liveitems` is public, and
the create response gives a broadcaster token. With that token, a client
can publish a body of 64 KiB, at most 20 times each second.

Each event keeps these payloads:

- The latest snapshot.
- 100 snapshots in the replay buffer.
- A maximum of 128 snapshots in the broadcast channel of the SSE stream.
- A maximum of 64 pending listener updates, and the current listener value.

Each of these holds its own `serde_json::Value`. A measurement on
2026-12-09 showed that a 64 KiB body takes about 1 MiB as a `Value`. With
the default of 10,000 events, the relay has no useful bound on memory. A
client can fill the memory of the host, and the relay stops for each
broadcaster.

## Decision

### R-PAYLOAD-1: One Shared Copy Of Each Payload

The relay keeps each published payload one time, as its compact JSON text
in an `Arc<RawValue>`. The latest snapshot, the replay buffer, the pending
listener updates and the listener value share that copy.

- The relay parses the body as before, does each check as before, and then
  writes the compact text. `serde_json` writes the keys of an object in
  sorted sequence. A consumer gets that sequence today, so the bytes on the
  wire do not change.
- A step that must examine a payload parses the shared text at that time.
  It does not keep the result. The image retention of ADR 0011 is an
  example.
- That step reads the text into a typed structure, not into a
  `serde_json::Value`. With the `serde_json` feature `raw_value`, a `Value`
  read gives the object key `$serde_json::private::RawValue` a special
  meaning. A publisher controls each key, so a `Value` read of stored text
  can give an error.

### R-PAYLOAD-2: The Broadcast Channel Carries No Payload

The broadcast channel of the metadata SSE stream carries the `seq` of the
new snapshot, not the snapshot. A stream that gets a `seq` sends each
snapshot of the replay buffer with a `seq` that is greater than the last
`seq` it sent. When the replay buffer no longer holds a snapshot, the stream
skips it. Today, a lagged stream skips the updates that it did not get. Thus
a slow client gets the same updates as before.

The display stream of ADR 0003 does not change. Its body limit is 8 KiB,
and only a reserved event with an admin-made token has one.

### R-PAYLOAD-3: A Byte Cap On The Replay Buffer

The replay buffer holds at most 100 snapshots and at most
`REPLAY_MAX_BYTES` (256 KiB) of payload text. When a new snapshot makes the
buffer go above one of the two bounds, the relay removes the oldest snapshot
until the two bounds hold.
The newest snapshot always stays.

With payloads of 2,560 bytes or less, the replay holds 100 snapshots, as
before.

### R-PAYLOAD-4: A Byte Cap On The Pending Listener Updates

This rule changes ADR 0004 §The Pending Updates.

The pending list holds at most `MAX_PENDING_LISTENER_UPDATES` updates and
at most `PENDING_LISTENER_MAX_BYTES` (256 KiB) of payload text. When a new
update makes the list go above one of the two bounds, it replaces the newest
pending update. ADR 0004 gives this replacement for a full list. The list
can then go above the byte cap by one body or less.

### R-PAYLOAD-5: Fewer Events By Default

The default of `MAX_ACTIVE_EVENTS` is 1,000. An operator who needs more
events sets the variable.

### R-PAYLOAD-6: The Stored Text Has The Body Limit

The compact text of R-PAYLOAD-1 can be longer than the request body. For
example, the number `1e15` has 4 bytes in a body and 18 bytes in the
compact text. Thus the relay compares the length of the compact text with
the body limit of 64 KiB. When the text is longer, the publish gets
`413 payload_too_large`, the status and the code of a body that is too
large. The relay keeps nothing from that publish.

A publisher that sends ordinary text, without long number forms, does not
see a change.

### The Bound For Each Event

| Holder | Bound |
|---|---|
| Replay buffer, with the latest snapshot | 256 KiB |
| Pending listener updates | 256 KiB and one body of 64 KiB |
| Listener value | One body of 64 KiB |
| Broadcast channel | 128 numbers |

An event keeps at most about 640 KiB of payload text. At the default of
1,000 events, the payloads of all events take at most about 640 MiB.

### The Systemd Unit

`systemd/musicindex-live-relay.service` sets `MemoryMax=2G`. If a defect
removes a bound, systemd stops the relay and starts it again. The other
services on the host keep their memory.

## Consequences

- A client with a 64 KiB payload gets a replay of 4 snapshots, not 100. A
  `Last-Event-ID` that is older than the replay gets no replay, the same as
  a `Last-Event-ID` from before a restart.
- A client with large payloads and a long delay gets fewer pending updates.
  The listener timeline skips more blocks, but its last value is correct.
- An operator with more than 1,000 events at the same time must set
  `MAX_ACTIVE_EVENTS`. The production value on `api.musicindex.org` is not
  known to this record. The operator examines it before the deploy.
- A client can still fill the 1,000 event slots with the public create
  route. `README.md` gives the per-address create limit to the proxy. This
  record does not change that.

## Guards

| Rule | Guard |
|---|---|
| R-PAYLOAD-1 | A test proves that the latest snapshot, the replay and the listener value share one allocation of a publish. Manual check for a new holder of a payload: the last review of the diff. |
| R-PAYLOAD-2 | A test proves that an SSE stream sends each replay snapshot after a wake-up, and the existing SSE tests. |
| R-PAYLOAD-3 | A test publishes 64 KiB bodies and proves that the replay holds at most 256 KiB and keeps the newest snapshot. |
| R-PAYLOAD-4 | A test with a delay publishes 64 KiB bodies and proves the byte cap of the pending list. |
| R-PAYLOAD-5 | A test of `AppConfig::from_env` proves the default of 1,000. |
| R-PAYLOAD-6 | A test publishes a body under 64 KiB whose compact text is over 64 KiB, and proves `413 payload_too_large`. A unit test and an upload test prove that the key of `raw_value` does not stop the image read of R-PAYLOAD-1. |

## Alternatives Considered

### One Budget For The Full Relay

A total byte budget gives one fixed number. But one client can fill the
budget, and then each publish of each broadcaster fails. It also needs a
new error code and a change in the publisher. The operator did not select
it.

### The Shared Copy Only

The shared copy makes the memory about 16 times smaller, and it changes no
contract. But it gives no bound: 10,000 events of 165 payloads of 64 KiB
are about 100 GiB. The operator did not select it.

## References

- ADR 0004 §The Pending Updates.
- ADR 0014 R-BOUND-1.
- `.idea/security-audit/` in musicindex-live-publisher holds the audit
  notes. It is not in version control.
