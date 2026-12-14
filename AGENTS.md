# musicindex-live-relay Agent Guidelines

This repository holds `musicindex-live-relay`, a small Rust service that relays
live metadata to listener apps over Socket.IO, server-sent events, and HTTP.

Read `docs/interoperability.md` before a change to a route, a body form, or the
state model. Three other repositories depend on those choices.

## Current State

`docs/README.md` lists each ADR with its status and its artifact, each plan
and each task packet. This section tells what the relay does now and which
work is open. It does not give the status of each ADR again.

- The relay runs in production on `api.musicindex.org` in Docker Compose,
  and the operator's station uses a reserved event there. Listener apps that
  the operator does not control can read Socket.IO `remoteValue`. A change
  that breaks a client needs an ADR with a transition plan (operator choice
  of 2026-12-06).
  - `ADMIN_TOKEN` is set, and the service `live-relay` keeps the state file
    on the named volume `stophammer_live-relay-state`. The check procedure
    is in `docs/runbooks/reserved-live-items.md`, section "The Docker
    Compose Form".
  - The deploy does not use the files of ADR 0010.
- An ephemeral event lives in memory only. A restart or the idle TTL removes
  it.
- A reserved event survives a restart and the idle TTL (ADR 0001). A restart
  restores its identity and its token hash, but not its snapshot. Until
  the next publish, `remoteValue` gives `{}` and the metadata read gives
  `404 metadata_not_found`. One exception: when a grant sent the last
  block, the restart serves the end block of that grant for one lease
  period (ADR 0017 R-GRANT-6).
- The primary token of a reserved event issues, lists and revokes grants
  (ADR 0017). A grant token publishes, sends a keepalive, publishes a
  display state and uploads an image. At the end of a grant, the relay
  replaces a block of that grant with its end block. The state file keeps
  the grants, their end blocks and the last grant sender (schema version
  2).
- Only the operator makes a reserved event, with the admin token, until a
  subsequent identity decision (ADR 0001).
  - `POST /v1/liveitems/reserved` writes the identity of a reserved event
    to a SQLite state file, and the relay reads that file at startup.
    `GET /v1/liveitems/reserved` lists the reserved events, and
    `DELETE /v1/liveitems/reserved/{event_id}` deletes one permanently.
  - The relay makes the state file with the mode `0600`, and it corrects a
    wider mode at each start with one warning (ADR 0009).
  - A corrupt state file stops the relay at startup, and the unit stops
    after five failed starts.
  - `docs/runbooks/reserved-live-items.md` holds the operator procedures
    for a systemd unit and for Docker Compose.
  - `tools/relay-event` reserves, lists and deletes a reserved event
    through SSH in the Docker Compose form. The operator gives the token
    file to a broadcaster by hand (operator choice of 2026-11-21). No test
    in the gate runs the command.
- An event is a lease (ADR 0002). It goes off air when its broadcaster
  stops the keepalive.
- A reserved event has a display state and an artwork store (ADR 0003).
  - The display routes are `POST` and
    `GET /v1/liveitems/{event_id}/display`, and the SSE stream
    `/display/events`.
  - The artwork routes are `PUT` and
    `GET /v1/liveitems/{event_id}/artwork/{sha256}`.
  - A display publish gives `409 artwork_missing` for an image that the
    event does not hold.
  - An ephemeral event gets `409 event_not_reserved`.
  - A display track has `artist`, `title` and `artwork`, and can also have
    `songLine`, `value`, `album`, `playId`, `pubDate` and `funding`. ADR
    0013 owns the shape and the limit of each optional key, and its section
    "The Next Key" owns how a key is added.
- An event keeps each image that its present listener value or a pending
  listener update names, for the payload image of publisher ADR 0034 (ADR
  0011). `MAX_EVENT_IMAGES` (default 8) is the limit for each event.
- A live item has a `musicindex` live value (ADR 0015).
  `GET /v1/liveitems/{event_id}` gives a discovery document with the URLs
  of the listener routes. The create response gives its path in
  `live_item_url`.
- Socket.IO has a delayed listener timeline (ADR 0004).
  - The broadcaster sends the delay of a publish in the
    `Listener-Delay-Secs` header.
  - Socket.IO `remoteValue`, and the value it sends on connect, follow the
    delay of each publish. `GET /v1/liveitems/{event_id}/remoteValue`
    follows it too.
  - SSE, `GET /metadata`, and the display routes are instant.
  - A lease expiry joins the listener timeline with the delay of the
    event's last publish, so its `{}` never arrives before the last block.
- The relay limits the listener connections of each client address, and the
  open Socket.IO connections of the full relay (ADR 0007).
  - The relay trusts `X-Real-IP` only from `TRUSTED_PROXIES`. An entry can
    be a CIDR range. On `api.musicindex.org`, `TRUSTED_PROXIES` includes
    the bridge gateway of Docker Compose.
  - The relay logs one warning after each start when it ignores
    `X-Real-IP`.
- Each connection has read timeouts (ADR 0008).
  - `src/server.rs` replaces `axum::serve`. The relay serves HTTP/1.1 only.
  - `HEADER_READ_TIMEOUT_SECS` (default 10) closes a connection with no full
    request head, and an idle keep-alive connection.
  - `BODY_READ_TIMEOUT_SECS` (default 30) gives `408 request_body_timeout`
    to a body that is not complete in time.
- Each event keeps at most about 640 KiB of payload text (ADR 0016). The holders share one copy of each payload, and the replay
  and the pending listener updates have a byte cap of 256 KiB each.
  `MAX_ACTIVE_EVENTS` has a default of 1,000.
- The relay shows its build values in the form of musicindex ADR 0083, which
  owns the rules. `GET /v1/liveitems/info` gives `version`, `git_revision`
  and `built_at`, and `--version` prints one line. `build.rs` calls the crate
  `musicindex-build-info` with the prefix `RELAY`, so the input variables are
  `RELAY_GIT_REVISION` and `RELAY_BUILT_AT`. The version in `Cargo.toml` is
  `0.1.0`. The operator selects the first release version and makes the tag
  (R-VERSION-7).
- The relay has three Linux packages (ADR 0010). musicindex ADR 0084 owns
  the set of packages.
  - The files are `packaging/arch/PKGBUILD`, `[package.metadata.deb]` in
    `Cargo.toml` with `packaging/debian/`, and `Dockerfile`.
    `packaging/README.md` gives the command for each package.
  - The unit runs `/usr/bin/musicindex-live-relay` as the system user
    `musicindex-live-relay`.
  - A package does not enable, start or restart the unit.
  - `.github/workflows/ci.yml` runs the gate on each push and each pull
    request. `.github/workflows/release.yml` makes the three packages at a
    tag `v*` and attaches the `.deb` and the Arch package to a draft
    release. The operator makes each tag and publishes the release.
  - On a GitHub runner, `tests/adr_links.rs` does not run the ADR guard.

### Open Work

- ADR 0004 waits for the visual gate of
  `docs/reviews/adr-0004-implementation-review.md`: a Socket.IO app check.
- The release workflow of ADR 0010 has not run. The Docker build and the
  Arch job are open checks until the first tag.
- HitIt has no packet yet to reserve an event from the app.
- ADR 0017 §Verification After Implementation needs the deployed relay.
  The operator deploys. The publisher then does the check on the test
  station.
- The broadcaster identity model is open. The options are in
  `docs/research/broadcaster-identity-options.md`. It needs an ADR before the
  relay accepts other broadcasters.

## Build / Lint / Test Commands

```bash
cargo build --release
cargo build
cargo test                       # All tests
cargo test --test api            # The HTTP integration tests
cargo fmt -- --check
cargo fmt
cargo clippy -- -D warnings
```

## Conventions

Advisory. No decision owns these conventions.

- Rust edition 2024. `cargo fmt` defaults. No `rustfmt.toml`.
- Types and enums use PascalCase. Functions, variables, and modules use
  snake_case. Constants use SCREAMING_SNAKE_CASE.
- Group imports by std, external, then `crate::`.
- Use `tracing` for logging, not `println!`.
- Configuration comes from environment variables through `AppConfig::from_env`.
  Add a default constant for each new value.
- Document every public type and every route handler.

## Foundational Mandates

Each rule names its owner. A rule marked "Advisory" has no owning decision.

### 1. The Wire Format Is A Public Contract

- A body with exactly the keys `event_id` and `metadata` is wrapped. Each
  other object is a direct payload. A live value that is not an object gets
  `400 invalid_payload` (ADR 0014 R-WIRE-1, guards `tests/api.rs`
  `direct_payload_with_event_id_and_metadata_keys_is_not_misparsed_as_wrapped`
  and `non_object_publish_payload_returns_400_without_changing_remote_value`).
  `musicindex-live-publisher` has a test that depends on this rule.
- A direct payload passes through unchanged (ADR 0014 R-WIRE-2, guard
  `tests/api.rs` `direct_remote_value_publish_is_accepted_and_returned_raw`).
- The create response fields, the status codes, the error codes and the
  Socket.IO names are a public contract. A change that breaks a client needs
  an ADR with a transition plan (ADR 0014 R-WIRE-3).
- An unknown event gives `404`. HitIt uses it to find a dead event (ADR 0014
  R-WIRE-4, guard `tests/api.rs` `unknown_event_id_returns_404`).

### 2. ADR-First

- The `- Changes:`, `- Changed by:` and `- Bar:` lines follow the
  project-baseline skill, section "A Binding Rule Lives In A Decision
  Record". `tests/adr_links.rs` runs `check_adr_links.py` with
  `--bar-from 0010` in `cargo test` and enforces them.
- Advisory: do not implement an architectural change before an ADR in
  `docs/adr/` records it.
- Advisory: a status is one of `Proposed`, `Accepted`, `Implemented`, or
  `Superseded by ADR NNNN`, each with a date. `Implemented` needs a named
  artifact: a review, a checklist with no open gates, or a completed task
  series.
- Advisory: amend an ADR in place only when the amendment does not reverse a
  decision, and add a dated sentence that says what changed.

### 3. Documentation Discipline

- Documentation lives under `docs/` in the folders of the
  repo-docs-organizer skill, and `docs/README.md` is the index.
- Prose is in ASD-STE100 Simplified Technical English (global `CLAUDE.md`
  §Prose Is Written In Simplified Technical English).
- Advisory: `README.md` is the API reference for client authors. Keep every
  route, status code, and body example correct. A wrong example becomes a
  defect in a different repository.

### 4. Payment Safety

This service carries payment routing to listener apps. A stale snapshot
sends listener boosts to a track that is not playing.

- A restart restores no snapshot (ADR 0001, ADR 0002). The one exception is
  the end block of the last grant sender, which pays nobody (ADR 0017
  R-GRANT-6).
- No block of a grant reaches a timeline after the end block of that grant
  (ADR 0017 R-GRANT-3, R-GRANT-4).
- Token comparison is constant time with `subtle`. One function compares
  the primary token and each grant token (ADR 0017 R-GRANT-8, guard
  `src/lib.rs` `both_token_checks_use_the_constant_time_comparison`).
- The relay stores a SHA-256 hash of a token and never the token (ADR 0001
  §Invariants, guard `tests/api.rs`
  `the_state_file_holds_the_token_hash_and_never_the_token`).

### 5. Resource Limits

- Each store, queue, map and buffer has a bound. A count, a rate or a time
  that an operator can need to change is an environment variable with a
  `DEFAULT_` constant. A fixed protocol bound is a named constant (ADR 0014
  R-BOUND-1).
- A route that consumes durable storage needs a credential, because
  `POST /v1/liveitems` is public (ADR 0001, ADR 0014 R-BOUND-2).

### 6. State Model Honesty

- An ephemeral event and a reserved event stop in different ways (ADR 0001,
  ADR 0002). "Current State" above gives each way.
- The display state and the images of a reserved event live in memory only
  (ADR 0003, ADR 0011).
- A change to how an event stops, to the state model, or to a limit that a
  consumer works around also changes `docs/interoperability.md` in the same
  commit (ADR 0014 R-WIRE-5).

### 7. Test Strategy

Advisory. No decision owns these rules.

- `tests/api.rs` holds the HTTP integration tests. Every route has one.
- Every status code named in `README.md` has a test.
- Rate limits, the TTL reaper, and token comparison each have a test.
- Do not depend on wall-clock sleep for a TTL test. Inject the time source or a
  short TTL, as the existing tests do.

## Neighbors

| Repository | Relation |
|---|---|
| `musicindex-live-publisher` | The broadcaster. Sends the direct live value payload. |
| `HitIt` | Creates live items, keeps the event registry and the tokens, reads snapshots. Sends no payloads. |

In ADRs, plans, task packets, reviews and research notes of this
repository, `v4vmm` means HitIt (HitIt ADR 0096).

This service has no dependency on either one and must keep none.
