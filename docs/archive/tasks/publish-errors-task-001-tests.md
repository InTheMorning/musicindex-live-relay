# Publish Errors Task 001: Tests For The Documented Error Answers

> Archived on 2026-12-11. The work is complete. Read this file for research only.

Status: Implemented - 2026-12-11.

Each criterion is mechanical. No criterion is visual.

## Goal

`README.md` gives status codes that no test in `tests/api.rs` covers. Add
one test for each. Also add a test for the new `400 invalid_payload`
answer.

Operator choice of 2026-12-11: a publish whose live value is not a JSON
object gets `400 invalid_payload`. This applies to a direct payload and to
the `metadata` value of a wrapped body. The change makes the code agree
with ADR 0014 R-WIRE-1. The main session already made the change in
`src/lib.rs`, function `require_object`.

## Files To Read

- `README.md`, sections "Error Bodies", "Create Live Item" and
  "Publish Metadata"
- `src/lib.rs`: `RelayState::create_event`, `PublishMetadataRequest`,
  `require_object`, `AppConfig::for_tests`
- `tests/api.rs`: the helpers `test_app`, `test_app_with`, `create_event`,
  `publish`, `read_json`, and the test `publish_body_over_limit_returns_413`

## Files To Change

- `tests/api.rs` only.

## Do Not Touch

- `src/**`, `README.md`, `docs/**`, `Cargo.toml`.

## Base components

| Component | Status | Location | Reason |
| --- | --- | --- | --- |
| Test router | reuse | tests/api.rs | `test_app` and `test_app_with` build the router. |
| Publish helper | reuse | tests/api.rs | `publish` sends a JSON body with a token. |
| JSON reader | reuse | tests/api.rs | `read_json` reads an error body. |

## Acceptance Criteria

All criteria are mechanical. `cargo test --test api` proves each one.

1. A test sets `max_creates_per_sec` to 1 in an `AppConfig::for_tests()`
   value and uses `test_app_with`. The first create gives `200`. A second
   create at the same clock value gives `429` with the body
   `{"error":"create_rate_limited"}`. Do not use a real sleep.
2. A test sets `max_active_events` to 1. The second create gives `503` with
   the error code `max_active_events_reached`.
3. A wrapped publish with a body `event_id` that differs from the path gives
   `400` with the error code `event_id_mismatch`. A wrapped publish with a
   body `event_id` that is a number gives `400` with the error code
   `invalid_event_id`.
4. A publish with no `Content-Type` header gives `415`, and its body is not
   JSON.
5. The existing test `publish_body_over_limit_returns_413` also asserts that
   the body of the answer is not JSON. Extend that test. Do not add a copy.
6. A direct publish of each of `[1]`, `"text"`, `5` and `null` gives `400`
   with the error code `invalid_payload`. A wrapped publish with
   `"metadata": [1]` gives the same answer. After these publishes,
   `GET /v1/liveitems/{event_id}/remoteValue` still gives `{}`.
7. `cargo test`, `cargo fmt -- --check` and `cargo clippy -- -D warnings`
   pass.

## Rules For The Delegate

- Write each comment in Simplified Technical English. The skill is
  `/home/citizen/.agents/skills/asd-ste100/SKILL.md`.
- Do not commit. Leave the change in the working tree and report it. The
  main session reads the diff, runs the checks and commits.
