# Payload Bounds Task 001 — One Shared Payload And Byte Caps

Status: Done - 2026-12-09.

This task does ADR 0016 (`docs/adr/0016-retained-payload-bounds.md`). Read
the full ADR first. It owns each rule below. If the code prevents a rule of the
ADR, stop and report. Do not select a different design.

## Goal

Each event of the relay keeps at most about 640 KiB of payload text. The
latest snapshot, the replay buffer, the pending listener updates and the
listener value share one copy of each published payload. The broadcast
channel of the metadata SSE stream carries a `seq`, not a snapshot.

## Base components

| Component | Status | Location | Reason |
|---|---|---|---|
| Metadata snapshot | extend | `src/lib.rs` | `MetadataSnapshot` changes its `metadata` field to the shared form. |
| Replay buffer | extend | `src/lib.rs` | `LiveEventInner.replay` and the two trim loops get the byte cap. |
| Pending listener updates | extend | `src/lib.rs` | `LiveEventInner::apply_listener_update` gets the byte cap. Keep its replacement rule. |
| Metadata SSE stream | extend | `src/lib.rs` | The stream near the `RecvError::Lagged` arm reads the replay after each wake-up. |
| Configuration defaults | extend | `src/lib.rs` | `DEFAULT_MAX_ACTIVE_EVENTS` changes to 1,000. |

## Files To Read

- `docs/adr/0016-retained-payload-bounds.md`, `docs/adr/0004-listener-timeline-delay.md`
  §The Pending Updates, `docs/adr/0011-listener-timeline-image-retention.md`.
- `AGENTS.md` §5 and §7.
- `src/lib.rs`: `MetadataSnapshot`, `LiveEventInner`, `PendingListenerUpdate`,
  `LiveEventState`, `publish_metadata`, the lease expiry path that pushes
  `{}` to the replay, `release_listener_updates`, `listener_value`,
  `latest_metadata`, the two subscribe functions that return the replay,
  the metadata SSE stream, the Socket.IO `remoteValue` emits, and the image
  retention code that reads `listener_value` and the pending updates.
- `README.md` §Configuration and the replay text near line 538.
- `Cargo.toml` for the `serde` and `serde_json` features.

## Files To Change

- `Cargo.toml`: add the `raw_value` feature to `serde_json` and the `rc`
  feature to `serde`, if the code needs them.
- `Cargo.lock`, only as Cargo changes it.
- `src/lib.rs`: the code and its unit tests.
- `tests/api.rs`: only if an existing test needs a change, or for the SSE
  guard below.
- `README.md`: §Configuration gives the `MAX_ACTIVE_EVENTS` default of
  1,000. The replay text says that the buffer keeps the last 100 updates and
  at most 256 KiB of payload text.
- `docs/interoperability.md`: one sentence that a replay can hold fewer than
  100 updates when the payloads are large (ADR 0014 R-WIRE-5).
- `systemd/musicindex-live-relay.service`: `MemoryMax=2G` in `[Service]`,
  with a one-line comment that cites ADR 0016.

Do not change other files.

## Rules

- The shared form is `Arc<serde_json::value::RawValue>`. Make it from the
  checked `Value` with `serde_json::value::to_raw_value`. The bytes that a
  consumer gets must not change. The existing tests that compare a payload
  must pass with no change to their expected values.
- Count the bytes of a payload as `RawValue::get().len()`.
- Add the constants `REPLAY_MAX_BYTES` and `PENDING_LISTENER_MAX_BYTES`,
  each `256 * 1024`, with a doc comment that cites ADR 0016. They are fixed
  constants, not environment variables (ADR 0014 R-BOUND-1).
- Keep a byte count next to each `VecDeque`, or compute it. Make sure that the
  count stays correct when an entry leaves the list for each cause: trim, release,
  replacement, lease expiry or delete.
- The replay keeps its newest snapshot even if that one snapshot is above the
  cap. The metadata body limit is 64 KiB, so this does not occur with the
  constants above.
- The metadata broadcast channel sends the `seq` (`u64`). Make a new
  constant for its capacity if the display channel keeps `BROADCAST_CAPACITY`.
  The display channel does not change.
- After each wake-up, and after `RecvError::Lagged`, the SSE stream sends
  each replay snapshot with a `seq` greater than the last `seq` it sent, in
  sequence. Take the read lock, clone the `Arc`s, release the lock, then
  send. Do not hold a lock across an `.await` of a send.
- Image retention (ADR 0011) parses the shared text when it runs. It must
  find the same images as before.
- Do not add an error code or a status code (ADR 0014 R-WIRE-3).
- Tests use the relay time source, not a sleep (`AGENTS.md` §7).
- Read `/home/citizen/.agents/skills/rust-dev/SKILL.md` before you write
  Rust. Read `/home/citizen/.agents/skills/asd-ste100/SKILL.md` before you
  write a comment or a document sentence.
- Do not commit. Do not run `git add`. The main session reviews the diff and
  commits.

## Acceptance Criteria

All criteria are mechanical.

1. A unit test publishes one payload. It proves with `Arc::ptr_eq` that the
   latest snapshot, the newest replay entry and the listener value (delay 0)
   share one allocation.
2. A unit test publishes 10 bodies of about 64 KiB each. The replay holds at
   most `REPLAY_MAX_BYTES` of payload text, it holds the newest snapshot, and
   it holds more than one snapshot.
3. `replay_buffer_is_bounded_to_100_events` passes with no change.
4. A unit test publishes 10 bodies of about 64 KiB each with a delay, so
   each one waits. The pending list holds at most
   `PENDING_LISTENER_MAX_BYTES` plus one body, and its newest entry is the
   last publish.
5. An SSE test publishes three snapshots after the stream opens and reads
   them in sequence, with no duplicate. The existing SSE replay tests pass.
6. A unit test of `AppConfig::from_env` with no `MAX_ACTIVE_EVENTS` gives
   1,000.
7. The existing image retention tests of ADR 0011 pass with no change.
8. The gate passes:

```bash
cargo build
cargo test
cargo clippy --all-targets -- -D warnings
cargo fmt -- --check
```

## Report

- Each changed function, by file.
- Each holder of a payload before and after the change.
- Each place where an entry leaves the replay or the pending list, and how
  the byte count follows it.
- The full `test result:` lines and each new test name.

## Review Corrections

On 2026-12-09, a second model examined the diff and found three defects.
The agent that commits corrected each one. Each correction has a test that
fails without it.

- The image read of ADR 0011 read the stored text into a `Value`. A payload
  key of `raw_value` made that read stop the relay task. The read is typed
  (ADR 0016 R-PAYLOAD-1). The test is
  `a_payload_with_the_raw_value_key_does_not_stop_an_upload`.
- The stored text could be longer than the body limit. The relay gives
  `413 payload_too_large` for that text (ADR 0016 R-PAYLOAD-6). The test is
  `publish_whose_stored_text_is_over_the_body_limit_returns_413`.
- An SSE stream sent the remaining snapshots of a replay batch after a
  delete. The stream stops before the next snapshot (ADR 0004). The test is
  `a_replay_stops_at_the_delete_between_two_snapshots`.
