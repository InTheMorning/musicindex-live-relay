# Grants Task 002: The Grant Routes, The Grant Lock And The Credential Check

Status: Ready - 2026-12-14.

ADR 0017 governs this packet. Each criterion is mechanical. No criterion
is visual.

## Goal

The primary token of a reserved event issues, lists and revokes grants. A
grant token publishes, sends a keepalive, publishes a display state and
uploads an image (ADR 0017 §R-GRANT-1, §R-GRANT-2, §R-GRANT-3 items 1, 2, 3,
5 and 6, §R-GRANT-7, §R-GRANT-8).

This packet does not serve an end block. It does not record the sender of
a block, and the lease task does not end a grant. Task 003 adds those
functions. In this packet, a revoke gives `"end_block_served": false`.

## Files To Read

- `docs/adr/0017-grants-for-each-event.md`: R-GRANT-1, R-GRANT-2,
  R-GRANT-3, R-GRANT-5, R-GRANT-7, R-GRANT-8, Invariants and Guards.
- `src/store.rs`: the grant functions and the load form that task 001 made.
- `src/lib.rs`: `AppConfig` and `parse_max_pending_listener_updates`,
  `RelayState::try_with_clock`, `reserve_event`, `delete_reserved`,
  `get_entry`, `publish_metadata`, `keepalive`, `publish_display`,
  `upload_artwork`, their HTTP handlers, the router, `bearer_token`,
  `random_urlsafe`, `try_acquire_window_slot`, `LiveEventState`, and the
  guard tests near `both_token_checks_use_the_constant_time_comparison`.
- `tests/api.rs`: `test_app_with`,
  `delete_store_failure_returns_500_and_changes_nothing`,
  `restored_item_serves_no_previous_payload`. The unit test
  `a_publish_waits_for_a_held_listener_order_lock` in `src/lib.rs`.

## Files To Change

- `src/lib.rs`.
- `tests/api.rs`.
- `src/store.rs`: only when a defect in a function of task 001 stops this
  packet. Report each such change.

## Do Not Touch

- `README.md`, `docs/**`, `AGENTS.md`, `Cargo.toml`.

## Base components

| Component | Status | Location | Reason |
| --- | --- | --- | --- |
| Grant store | reuse | src/store.rs | Task 001 made `StoredGrant`, `insert_grant`, `delete_grant` and the load of grants. |
| Configuration | extend | src/lib.rs | `AppConfig` gets `max_grants_per_event`, parsed in the form of `parse_max_pending_listener_updates`. |
| Rate window | reuse | src/lib.rs | `try_acquire_window_slot` with a new `grant_window` in `LiveEventState`. |
| Live event state | extend | src/lib.rs | `LiveEventState` gets the grant lock and the grant window. |
| Token and ID generation | reuse | src/lib.rs | `random_urlsafe` with `TOKEN_BYTES` and `EVENT_ID_BYTES`, and `hash_token`. |
| Bearer parse | reuse | src/lib.rs | `bearer_token` gives the same `401` codes as a publish. |
| Body read | reuse | src/lib.rs | The issue handler reads `Result<Bytes, BytesRejection>`, as `publish_display` does. |
| Store write off the async thread | reuse | src/lib.rs | The `spawn_blocking` form of `reserve_event` and `delete_reserved`. |
| API test harness | reuse | tests/api.rs | `test_app_with` and the store failure tests. |

## Required Design

1. Constants, with a doc comment that names ADR 0017 R-GRANT-7:
   `DEFAULT_MAX_GRANTS_PER_EVENT = 8`, `MAX_GRANT_LABEL_CHARS = 64`,
   `GRANT_END_BLOCK_MAX_BYTES = 8 * 1024`, `GRANT_BODY_LIMIT_BYTES = 12 *
   1024`, `MIN_GRANT_SECS = 60`, `MAX_GRANT_SECS = 31_622_400`,
   `MAX_GRANT_REQUESTS_PER_EVENT_PER_SEC = 5`.
2. `AppConfig` gets `max_grants_per_event: usize`. `from_env` reads
   `MAX_GRANTS_PER_EVENT`. A value less than 1 gives a `ConfigError`. Each
   other config constructor, for example the test config, uses the default.
3. `LiveEventState` gets these fields:
   - `grants: tokio::sync::RwLock<EventGrants>`. This is the grant lock of
     ADR 0017 R-GRANT-3 item 5. Its doc comment gives the lock order: the
     grant lock, then `listener_order`, then `inner`, then `display`. Never
     take the grant lock while you hold the table lock
     (`RelayStateInner::events`). You can take the table lock while you
     hold the grant lock.
   - `grant_window: AtomicU64`, the grant rate window.
4. `EventGrants` holds the grants of the event in the sequence of issue.
   Each grant has the grant ID, the token hash, the label, `issued_at`,
   `expires_at: Option<u64>` and the end block as `Arc<RawValue>`. Its
   `Debug` output holds no token hash. A grant is ended when `expires_at`
   is `Some(t)` and `t <= now`.
5. The credential function (R-GRANT-8): it takes the stored event, the
   grants, the token hash and `now`. It returns `Credential::Primary`,
   `Credential::Grant` with the grant ID, or `Credential::None`. It compares
   the hash with the primary hash and with each grant hash through
   `subtle::ConstantTimeEq`, and it does each comparison also after a
   match. An ended grant never matches. Use a non-short-circuit
   form, for example `Choice` values combined with `|`, or a loop with no
   early return.
6. `publish_metadata`, `keepalive`, `publish_display` and `upload_artwork`:
   - Take the grant lock for read after the event lookup and before the
     token check. Keep the guard until after the last change of the
     function (the lease, the listener delay, the snapshot, the listener
     timeline, the display state or an image). Drop it only at the end.
   - Replace `stored.token_hash_matches(...)` with the credential function.
     `Credential::None` gives `403 invalid_token`. `Primary` and `Grant`
     both continue with the existing checks and status codes.
   - Keep each other check and its order. A primary token request gives
     the same result as before this packet.
7. Routes:
   - `POST` and `GET` on `/v1/liveitems/{event_id}/grants`, with
     `RequestBodyLimitLayer::new(GRANT_BODY_LIMIT_BYTES)`.
   - `DELETE` on `/v1/liveitems/{event_id}/grants/{grant_id}`.
8. Each grant route keeps the order of checks of R-GRANT-1 §The Order Of
   Checks And The Status Codes:
   1. `bearer_token` (the `401` codes).
   2. The event exists, else `404 event_not_found`.
   3. The credential function. `Primary` continues. `Grant` gives
      `403 grant_cannot_manage`. `None` gives `403 invalid_token`.
   4. The event class is reserved, else `409 event_not_reserved`.
   5. Issue only: the body checks of R-GRANT-1 step 5, in that sequence. Map
      a body rejection with status `413` to `413 payload_too_large`. Map
      each other body rejection to `400 invalid_body`. The body is not a
      JSON object: `400 invalid_body`. An unknown key, a missing `label` or
      `end_block`, a `label` that is not a string, or an `expires_in_secs`
      that is not an integer in `MIN_GRANT_SECS..=MAX_GRANT_SECS`:
      `400 invalid_grant`. A JSON `null` for `expires_in_secs` is
      `400 invalid_grant`. A label that is empty, only white space, or more
      than 64 characters (`chars().count()`): `400 invalid_label`. An
      `end_block` that is not an object: `400 invalid_end_block`. The
      compact text of `end_block` (`serde_json::to_string`) is more than
      `GRANT_END_BLOCK_MAX_BYTES`: `413 payload_too_large`.
   6. `try_acquire_window_slot(&event.grant_window, now,
      MAX_GRANT_REQUESTS_PER_EVENT_PER_SEC)`, else `429 grant_rate_limited`.
      Only a primary token request reaches this step.
   7. Issue: the event has `max_grants_per_event` grants that have not
      ended, else `409 grant_limit_reached`. Revoke: no grant of the event
      that has not ended has this ID, else `404 grant_not_found`.
   8. Issue and revoke: the state file write, else `500 store_unavailable`.
      The memory state changes only after the write succeeds.
9. Issue: take the grant lock for write before the token check. Make the
   grant ID with `random_urlsafe(EVENT_ID_BYTES)` and the token with
   `random_urlsafe(TOKEN_BYTES)`. Keep only `hash_token(token)`. Set
   `issued_at` to `now` and `expires_at` to `now + expires_in_secs`. Write
   with `insert_grant(grant, max_grants_per_event)` in `spawn_blocking`,
   with the table lock, in the form of `reserve_event`. Then add the grant
   to `EventGrants`. Give `201 Created` with the body of R-GRANT-1 §Issue.
   `expires_at` is `format_timestamp` of the end time, or `null`.
10. List: take the grant lock for read before the token check. Give `200`
    with the body of R-GRANT-1 §List. Leave out each grant that has ended.
    The body has no token, no token hash and no end block.
11. Revoke: take the grant lock for write before the token check. Delete
    with `delete_grant` in `spawn_blocking`, with the table lock. If the
    write fails, give `500 store_unavailable` and keep the grant in
    memory. Then remove the grant from `EventGrants`. Give `200` with
    `{"event_id", "grant_id", "revoked": true, "end_block_served": false}`.
12. Startup: in `try_with_clock`, read `store.load_grants()` after `load`.
    Put the grants of each reserved event into the `EventGrants` of its
    `LiveEventState`. `StoredGrants.grants` is a `HashMap`, so sort the
    grants of an event by `issued_at` and then by `grant_id`. Parse each
    `end_block` text into an `Arc<RawValue>`. A text that does not parse
    gives a startup error, in the form of the other corrupt-file errors.

    Keep a grant with a past end time. The credential function refuses it, and the list
    leaves it out. Task 003 adds the startup end block and
    `finish_startup`. Do not call `finish_startup` in this packet.
13. No log line, no `Debug` output and no response other than the issue
    response holds a grant token. A log line can hold a grant ID.
14. Doc comments name ADR 0017 and the rule. Write each comment in
    Simplified Technical English (skill
    `/home/citizen/.agents/skills/asd-ste100/SKILL.md`).
15. Guards:
    - Change `both_token_checks_use_the_constant_time_comparison` so that
      it reads the credential function. It proves that the function uses
      `ct_eq` and that `publish_metadata` and `keepalive` call it. Its
      failure message names ADR 0017 R-GRANT-8 and the fix.
    - Change `the_display_token_check_uses_the_constant_time_comparison`
      and `the_artwork_token_check_uses_the_constant_time_comparison` in
      the same way.
    - Keep the scan for a direct comparison of a token or a hash.

## Acceptance Criteria

All criteria are mechanical. `cargo test` proves each one. Put the route
tests in `tests/api.rs`. Put the lock test and the guards in `src/lib.rs`.

1. `AppConfig::from_env` gives `max_grants_per_event == 8` with no
   environment variable, and gives a `ConfigError` for `0`.
2. An issue with the primary token gives `201` and each key of R-GRANT-1
   §Issue. `grant_id` has 22 characters. `expires_at` is `null` with no
   `expires_in_secs`.
3. The list gives each grant that has not ended, in the sequence of issue.
   A test proves that the list body has no `token` key and does not hold
   the token text.
4. A test for each status code of the order of checks on the issue route:
   `401 missing_bearer_token`, `404 event_not_found`,
   `403 grant_cannot_manage` (grant token), `403 invalid_token` (unknown
   token and admin token), `409 event_not_reserved` (ephemeral event with
   its own token), `400 invalid_body`, `400 invalid_grant` (unknown key
   `starts_in_secs`, missing `end_block`, `expires_in_secs` of 59 and of
   31,622,401, `expires_in_secs` of `60.5`), `400 invalid_label` (empty,
   only spaces, 65 characters), `400 invalid_end_block` (an array),
   `413 payload_too_large` (an end block of 8,193 compact bytes),
   `429 grant_rate_limited`, `409 grant_limit_reached`.
5. The bounds pass: a label of 64 characters, `expires_in_secs` of 60 and
   of 31,622,400, an end block of exactly 8,192 compact bytes, the eighth
   grant, and the fifth grant request in one second.
6. A grant token on the list route and on the revoke route gives
   `403 grant_cannot_manage`.
7. A grant token publishes a live value, sends a keepalive, publishes a
   display state and uploads an image, each with the success status of the
   primary token.
8. After a revoke that gives `200`, the grant token gets `403 invalid_token`
   on publish, keepalive, display and upload. A second revoke of the same
   ID gives `404 grant_not_found`.
9. With an injected clock, a grant token with `expires_in_secs` of 60 gets
   `403 invalid_token` at `issued_at + 60`, with no lease task tick. The
   list leaves the grant out, and a revoke of it gives
   `404 grant_not_found`.
10. A grant token uses each publish slot of one second. A revoke in the same
    second gives `200`.
11. With a store that fails at write, an issue gives `500 store_unavailable`
    and the list has no new grant. A revoke gives `500 store_unavailable`,
    and the grant token still publishes with success.
12. After a reopen of the state file, an issued grant token still publishes
    with success, and the list holds the grant.
13. The state file holds no grant token: a test reads the file bytes after
    an issue and does not find the token text.
14. A unit test holds the grant lock of an event for write. A grant
    publish, keepalive, display publish and upload each wait. The test
    then removes the grant from `EventGrants` and drops the guard. Each
    request then gives `403 invalid_token`. Use the form of
    `a_publish_waits_for_a_held_listener_order_lock`.
15. The admin delete of a reserved event with a grant gives `204` as now.
    After a reopen, the grant is not in the state file.
16. The changed guards of design item 15 pass.
17. `cargo test`, `cargo fmt -- --check` and
    `cargo clippy --all-targets -- -D warnings` pass. Each existing test
    passes with no change to its assertions, apart from the guards of
    design item 15.

## Rules For The Delegate

- Do not commit. Leave the change in the working tree and report it. The
  main session reads the diff, runs the checks and commits.
- Do not make an architecture decision. If the ADR and this packet do not
  give an answer, stop and report the question.
- Put a temporary file of more than 100 MB in `target/`, not in `/tmp`.
  Delete each temporary file that you made at the end.
- Report each point where the code differs from this packet or from
  ADR 0017.
