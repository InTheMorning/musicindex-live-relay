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
  restores its identity and its token hash, but never its snapshot. Until
  the next publish, `remoteValue` gives `{}` and the metadata read gives
  `404 metadata_not_found`.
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

- Rust edition 2024. `cargo fmt` defaults. No `rustfmt.toml`.
- Types and enums use PascalCase. Functions, variables, and modules use
  snake_case. Constants use SCREAMING_SNAKE_CASE.
- Group imports by std, external, then `crate::`.
- Use `tracing` for logging, not `println!`.
- Configuration comes from environment variables through `AppConfig::from_env`.
  Add a default constant for each new value.
- Document every public type and every route handler.

## Foundational Mandates

### 1. The Wire Format Is A Public Contract

- Listener apps read `remoteValue`. The payload shape they receive is a public
  contract. Do not change a field name or a nesting level without an ADR.
- **The relay separates the wrapped body from the direct body by exact key
  match.** A body with exactly the keys `event_id` and `metadata` is wrapped.
  Any other object is a direct live value payload. A change to that rule breaks
  `musicindex-live-publisher`, which has a test that asserts against it.
- A direct payload passes through without interpretation. Do not add a field to
  it and do not reorder it.

### 2. ADR-First

- Do not implement an architectural change before an ADR in `docs/adr/` records
  it.
- A status is one of `Proposed`, `Accepted`, `Implemented`, or
  `Superseded by ADR NNNN`, each with a date.
- `Implemented` needs a named artifact: a review, a checklist with no open
  gates, or a completed task series.
- Amend an ADR in place only when the amendment does not reverse a decision,
  and add a dated sentence that says what changed.
- An ADR that changes an earlier ADR has the line
  `- Changes: ADR NNNN items ...`. The changed ADR gets the line
  `- Changed by: ADR MMMM` in the same commit. The owner is the
  project-baseline skill, section "A Binding Rule Lives In A Decision
  Record". The test `tests/adr_links.rs` runs `check_adr_links.py` in
  `cargo test` and enforces it.
- Each current ADR from number 0010 has one `- Bar:` line. An ADR with a
  `- Supersedes:` line needs no `- Bar:` line. The owner is the same section
  of the project-baseline skill. The same test gives `--bar-from 0010` to the
  script and enforces it.

### 3. Documentation Discipline

- Documentation lives under `docs/`, in `adr/`, `plans/`, `tasks/`, `reviews/`,
  `runbooks/`, `architecture/`, and `research/`. Keep the repository root
  small.
- Write documentation prose in ASD-STE100 Simplified Technical English. Short
  sentences, active voice, no semicolons, and one instruction for each
  sentence.
- Update `docs/README.md` when a document is added.
- `README.md` is the API reference for client authors. Keep every route,
  status code, and body example correct. A wrong example here becomes a defect
  in another repository.

### 4. Payment Safety

This service carries payment routing to listener apps.

- **A stale snapshot sends listener boosts to a track that is not playing.**
  Never serve a snapshot that the current broadcaster did not publish. This is
  the reason a restart must not restore a stored payload.
- A publish needs a valid broadcaster token. Compare token hashes in constant
  time with `subtle`. Never compare with `==`.
- Store a SHA-256 hash of a token. Never store the token.
- A `404` for an unknown event is load-bearing. A control surface uses it to
  detect a dead event. Do not change it to a `200` with an empty body.

### 5. Resource Limits

- Every limit is configurable and has a default: active events, SSE
  connections, event TTL, publish rate, and create rate.
- ADR 0007 adds three more: listener connections and listener connects for
  each client, and Socket.IO connections for the full relay.
- ADR 0008 adds two timeouts: one for the request head and an idle
  connection, and one deadline for the request body.
- `POST /v1/liveitems` is public. Any new route that consumes durable storage
  must need a credential, or it is an unbounded growth surface.
- The replay buffer holds a fixed number of updates for each event. Keep the
  bound.

### 6. State Model Honesty

- An ephemeral event lives in memory only, and it dies on a process restart
  or after the idle TTL. A reserved event survives both. After a restart it
  serves no snapshot until the next publish: `remoteValue` gives `{}` and the
  metadata route gives `404 metadata_not_found` (ADR 0001).
- The display state and the images of a reserved event (ADR 0003, ADR 0011)
  live in memory only. A restart gives `{"track": null}` and no image. A lease expiry
  sets the state to `{"track": null}` and removes the images.
- Consumers depend on those two death modes and work around them. A change to
  either one is an interoperability change. Record it in
  `docs/interoperability.md` in the same commit.

### 7. Test Strategy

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
