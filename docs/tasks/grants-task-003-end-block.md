# Grants Task 003: The End Block, The Sender Record And The Startup End Block

Status: Done - 2026-12-14.

ADR 0017 governs this packet. Each criterion is mechanical. No criterion
is visual.

## Goal

At the end of a grant, the relay replaces a block of that grant with its
end block. It also sets a display state of that grant to `{"track": null}`
(ADR 0017 §R-GRANT-4). The lease task ends a grant at its end time
(§R-GRANT-3 item 4). A restart serves the end block of the last grant
sender (§R-GRANT-6 §The End Block At Startup).

Task 002 is complete before this packet starts. It made the grant routes,
the grant lock, `EventGrants` and the credential function.

## Files To Read

- `docs/adr/0017-grants-for-each-event.md`: R-GRANT-3, R-GRANT-4, R-GRANT-6
  with "The End Block At Startup", Invariants and Guards.
- `docs/adr/0004-listener-timeline.md`: §The Order On The Listener Timeline
  and §The Pending Updates. Read the lock rules of `listener_order`.
- `src/lib.rs`: `try_with_clock`, `publish_metadata`, `publish_display`,
  `expire_leases`, `release_listener_updates`,
  `clear_display_after_lease`, `spawn_lease_task`, `LiveEventState`,
  `LiveEventInner`, `PendingListenerUpdate`, `apply_listener_update`,
  `DisplayInner`, `null_display_state`, and the revoke function and the
  grant types of task 002.
- `src/store.rs`: `set_last_grant_sender`, `delete_grant`,
  `finish_startup`, `load_grants`.
- `tests/api.rs`: the grant tests of task 002, and
  `a_full_pending_list_has_the_new_update_replace_the_newest_pending_update`
  and `a_lease_expiry_joins_the_listener_timeline_with_the_delay_of_the_last_publish`.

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
| Listener timeline | extend | src/lib.rs | `apply_listener_update` stays the only function that applies the publish rule. It gets the pending end block exception. |
| Lease expiry | extend | src/lib.rs | `expire_leases` serves the end block of a grant block before the `{}`. |
| Lease task | extend | src/lib.rs | `spawn_lease_task` ends the expired grants before `expire_leases`. |
| Display state | extend | src/lib.rs | `DisplayInner` records its sender. The grant end uses `null_display_state`. |
| Grant store | reuse | src/store.rs | `set_last_grant_sender`, `delete_grant` and `finish_startup` of task 001. |
| Grant routes | extend | src/lib.rs | The revoke of task 002 serves the end block and gives `end_block_served`. |
| API test harness | reuse | tests/api.rs | The clock injection and the store failure tests. |

## Required Design

### The Sender Record

1. A type `Sender` with the values `Primary`, `Grant(grant_id)` and
   `Relay`. `LiveEventInner` gets `last_sender: Option<Sender>`. It is the
   sender of the last block. The last block is the latest snapshot, or the
   snapshot that a lease expiry removed. `None` means that the event has
   had no block since startup.
2. `DisplayInner` gets `sender: Option<Sender>`, the sender of the present
   display state. `publish_display` sets it from the credential.
3. `publish_metadata` sets `last_sender` from the credential, in the same
   `inner` write that sets `latest`.

### The Last Grant Sender In The State File

4. Each write of `last_grant_sender` in this section occurs while the
   request holds `listener_order` of the event. Thus the decision, the
   write and the snapshot change of one event occur in one sequence. The
   state file then never holds `NULL` while memory holds a grant block. You
   can take the table lock while you hold `listener_order`. Never take
   `listener_order` while you hold the table lock. Use `spawn_blocking`
   with an owned table guard, in the form of `reserve_event`.
5. A grant publish whose grant ID is not in `last_sender` writes the grant
   ID with `set_last_grant_sender` before it changes the event. If the
   write fails, the publish gives `500 store_unavailable` and changes
   nothing: not the lease, not the listener delay, not the snapshot, not
   the timelines. To do this, move `touch`, `renew_lease` and
   `set_listener_delay_secs` to after the write, while the request holds
   `listener_order`. `expire_leases` checks the lease again under
   `listener_order`, so this order is safe. Report this change.
6. A grant publish whose grant ID is already in `last_sender` does not
   write. A primary publish, an end block and a lease expiry write `NULL`
   only when `last_sender` was a grant. If that write fails, log a warning
   with the event ID and continue.
7. Only a reserved event writes. An ephemeral event has no grants and no
   row.

### The End Of A Grant

8. One function ends a grant. The revoke and the lease task call it. The
   caller holds the grant lock for write, and the grant is removed from
   `EventGrants`. The function then takes `listener_order` and `inner`:
   - If `last_sender` is `Grant` with this grant ID, serve the end block.
     It gets `seq + 1` and `updated_at` of the end time. It goes into
     `latest`, the replay buffer and the SSE send. It goes through
     `apply_listener_update` with the delay of the last publish, with the
     end block mark. Set `last_sender` to `Relay`. Do not
     renew the lease. Emit on Socket.IO when `apply_listener_update` returns
     a value. Return `true`.
   - Else change nothing on the timelines, and return `false`.
   - Then take `display`. If its `sender` is `Grant` with this grant ID,
     set the state to `null_display_state()` and set `sender` to `Relay`.
     Send the update on `/display/events` after you release the lock. Do
     not remove an image.
9. The revoke of task 002 calls `delete_grant` first (it already writes
   `NULL` in the same transaction), then the function of item 8. It gives
   `end_block_served` from the return value.
10. `RelayState` gets a function, for example `end_expired_grants`. For each
    reserved event, it takes the grant lock for write and removes each
    grant whose end time is not after `now`. For each one it calls
    `delete_grant` and then the function of item 8. If `delete_grant`
    fails, log a warning with the grant ID. Still end the grant in memory,
    and keep the grant ID in a retry list in `RelayStateInner`. Each call
    first tries each delete of the retry list again, and removes the ID
    when the delete succeeds. Copy the candidate events and release the
    table lock before the first grant lock, as `expire_leases` does.
11. `spawn_lease_task` calls `end_expired_grants`, then `expire_leases`,
    then `release_listener_updates`, at each tick.

### The Lease Expiry Of A Grant Block

12. `expire_leases` takes the grant lock of the event for read before
    `listener_order`. When it removes a snapshot whose `last_sender` is
    `Grant(g)` and `g` is in `EventGrants`, it first serves the end block
    of `g` as in item 8, with its own `seq`, and then the `{}` with the
    next `seq`. Both go through `apply_listener_update` in that sequence.
    SSE gets both `seq` values. Set `last_sender` to `Relay`, and write
    `NULL` as in item 6. A block of the primary token expires as before.
    The display clear and the image removal of the lease expiry do not
    change.

### The Pending End Block

13. `PendingListenerUpdate` gets `is_end_block: bool`.
    `apply_listener_update` gets a parameter that marks an end block. When
    a bound stops an append:
    - If the newest pending update is an end block, push the new update
      after it. The list then holds one update more than its bound.
    - Else replace the newest pending update, as now. A new end block also
      replaces the newest pending update in this case, and keeps its mark.
    Update the doc comment. Name ADR 0017 R-GRANT-4 and ADR 0016
    R-PAYLOAD-4.

### The End Block At Startup

14. In `try_with_clock`, after task 002 restores `EventGrants`: for each
    event in `load_grants().last_grant_senders` whose grant is in the loaded
    grants, set the snapshot to the end block of that grant with `seq` 1
    and `updated_at` of `now`. Put it in the replay buffer. Set the
    listener value to it at once, with no delay. Set `last_sender` to
    `Relay`. The lease starts at `now`. Do this also when the end time of
    the grant has passed.
15. Then call `finish_startup(now)`, and remove each grant with an end time
    not after `now` from `EventGrants`. If `finish_startup` fails, return
    the error, so that the relay does not start. This is a choice of this
    packet. The ADR does not name the failure. Report it.

### General

16. The lock order stays: the grant lock, then `listener_order`, then
    `inner`, then `display`. Hold no lock other than `listener_order`
    across a Socket.IO emit. Hold no lock across a `display_sender` send.
17. Doc comments name ADR 0017 and the rule. Write each comment in
    Simplified Technical English (skill
    `/home/citizen/.agents/skills/asd-ste100/SKILL.md`).

## Acceptance Criteria

All criteria are mechanical. `cargo test` proves each one. Put the route
tests in `tests/api.rs`. Put the unit tests of `apply_listener_update` in
`src/lib.rs`.

1. A revoke after a grant publish gives `"end_block_served": true`. The
   snapshot is the end block with the next `seq`. SSE gets it, and the
   replay buffer holds it.
2. A revoke after a primary publish gives `"end_block_served": false`, and
   the snapshot, the `seq` and the listener value do not change.
3. A revoke of a grant that published no block gives
   `"end_block_served": false`.
4. With a listener delay of 10 s, a grant publishes two blocks and is then
   revoked. `GET /remoteValue` gives the two blocks and then the end block,
   in that sequence, as the clock and the release sweep advance.
5. With a full pending list whose newest update is the end block, a lease
   expiry `{}` goes after the end block. The list then holds the bound plus
   one. The end block is released before the `{}`.
6. A lease expiry of a grant block serves the end block and then `{}`. SSE
   gets both, with consecutive `seq` values. A later revoke of that grant
   gives `"end_block_served": false`.
7. A lease expiry of a primary block gives `{}` only, as before.
8. A display state that the grant published becomes `{"track": null}` at
   the revoke. `/display/events` gets it. An uploaded image of the event
   is still readable after the revoke.
9. A display state of the primary token does not change at a revoke of a
   grant.
10. With an injected clock, a grant with `expires_in_secs` of 60 that
    published a block: one call of `end_expired_grants` at `issued_at +
    60` serves the end block, and the list no longer holds the grant.
11. The first grant publish writes `last_grant_sender` to the state file.
    A second publish of the same grant does not write: a test proves it
    with a store that fails after the first write, and the second publish
    gives `200`.
12. With a store that fails at write, the first publish of a grant gives
    `500 store_unavailable`. The snapshot, the `seq`, the lease time and
    the listener value do not change.
13. A primary publish after a grant publish writes `NULL` to the state
    file.
14. After a grant publish and a reopen of the state file, the snapshot is
    the end block with `seq` 1. `GET /remoteValue` gives the end block at
    once. The lease is new: no lease expiry occurs before one lease period.
15. Criterion 14 also passes when the end time of the grant passed while
    the relay was stopped. After the startup, the state file holds no row
    for that grant, and each `last_grant_sender` is `NULL`.
16. After a primary publish and a reopen, the snapshot is empty, as before
    ADR 0017.
17. A failed `delete_grant` in `end_expired_grants` still ends the grant:
    its token gets `403 invalid_token`. A later call deletes the row when
    the store works again.
18. Each test of task 002 passes. Change only the assertion of
    `end_block_served` where a test now serves an end block.
19. `cargo test`, `cargo fmt -- --check` and
    `cargo clippy --all-targets -- -D warnings` pass. Each existing test
    passes with no change to its assertions.

## Rules For The Delegate

- Do not commit. Leave the change in the working tree and report it. The
  main session reads the diff, runs the checks and commits.
- Do not make an architecture decision. If the ADR and this packet do not
  give an answer, stop and report the question.
- Put a temporary file of more than 100 MB in `target/`, not in `/tmp`.
  Delete each temporary file that you made at the end.
- Report each point where the code differs from this packet or from
  ADR 0017.

## Review Findings

The main session applied these corrections after the review on 2026-12-14.

- Operator choice: a keepalive gives `409 lease_expired` when the snapshot
  is an end block. The end block does not renew the lease (R-GRANT-4 item
  1), so the sender must publish again (R-GRANT-6 item 6).
- Operator choice: the handlers of a publish, a grant issue and a grant
  revoke run their work in a separate task. A client that closes the
  connection cannot stop a write between the state file and memory. No
  test covers this. The fault has no incident, and a test of it depends on
  the time of the cancel.
- Operator choice: a Socket.IO connect holds `listener_order` across the
  read, the join and the first emit. Thus a room emit cannot come between
  them. A connect to a deleted event gets the refusal.
- Open: a grant issue reads the body before the credential checks, the
  same as a display publish. A slow body can get `408` before `401`, `403`
  or `404`. The body limit is 12 KiB.
