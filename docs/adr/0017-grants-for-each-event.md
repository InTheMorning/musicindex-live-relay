# ADR 0017: Grants For Each Event

## Status

Implemented - 2026-12-15.

Implemented 2026-12-15: commits `f63d2d9`, `83ca1bc` and `2d8dd84`. The
five manual steps of §Verification After Implementation passed on the
deployed relay on 2026-12-15. The evidence is in the publisher repository,
commit `97d733f`, `docs/runbooks/test-station-log.md` steps 83 to 87.

The operator accepted this record on 2026-12-14, at commit `8ee469a`.

Proposed 2026-12-14. The orchestrator sent the request of publisher ADR
0051 (Accepted on 2026-12-14) on 2026-12-14. The main session wrote this
record.

- Changes: ADR 0001 §Invariants, items "No payload, snapshot, or replay
  buffer reaches disk" and "A route that writes to durable storage needs the
  admin credential", and §A Reserved Item Stores No Payload. §R-GRANT-6
  gives the new text, and a restart can serve one end block.
- Changes: ADR 0016 §The Bound For Each Event and R-PAYLOAD-4. §R-GRANT-7
  adds one row. §R-GRANT-4 keeps a pending end block.
- Changes: ADR 0002 §Expiry. §R-GRANT-4 serves the end block before the
  `{}` of a grant block.
- Uses: ADR 0004 §The Order On The Listener Timeline, ADR 0014 R-BOUND-1,
  R-BOUND-2 and R-WIRE-3.
- Bar: crosses repositories. musicindex-live-publisher calls the grant
  routes, and HitIt calls the publisher commands. The token model and the
  state file schema are difficult to change later. Without this record, an
  agent can let a grant manage grants, or let a grant block stay payable
  after the grant ends.

Class: situational. Supersede this record when the broadcaster identity
model of `docs/research/broadcaster-identity-options.md` gets an ADR.
An ADR that selects the source of the time slots (publisher ADR 0051 §Not
Decided) changes this record through R-GRANT-5.

## Context

- The relay keeps one token hash for each event (ADR 0001). It has no route
  to add, rotate or revoke a token.
- At a DJ handoff, the DJ publisher uses a copy of the primary token of the
  station event. The station cannot remove that access with no new event.
  A new event has a new `event_id`, so each feed that names the earlier
  event stops.
- Publisher ADR 0051 R-GRANT-1 to R-GRANT-3 ask the relay for a second
  token for each event. The source is musicindex-live-publisher commit
  `b7bd0f9`, file `docs/adr/0051-the-event-token-issues-grants.md`. The
  findings are `docs/reviews/event-access-grants-findings.md` in the same
  commit.

The terms below are project terms:

- A **grant** is a second token of one reserved event. The primary token of
  the event issues it, and the primary token revokes it.
- The **primary token** is the token that the reserve response gives
  (ADR 0001).
- An **end block** is the dead block of publisher ADR 0033 that the issue
  request carries. The relay serves it when the grant ends.
- The **sender** of a snapshot or of a display state is the credential that
  published it: the primary token, one grant, or the relay itself.

## Decision

### R-GRANT-1: The Grant Routes

All three routes need `Authorization: Bearer` with the primary token of the
event. Only a reserved event has grants. The routes are:

| Method | Path | Success |
|---|---|---|
| `POST` | `/v1/liveitems/{event_id}/grants` | `201` |
| `GET` | `/v1/liveitems/{event_id}/grants` | `200` |
| `DELETE` | `/v1/liveitems/{event_id}/grants/{grant_id}` | `200` |

#### Issue

The request body:

```json
{
  "label": "DJ Sam, Friday",
  "expires_in_secs": 14400,
  "end_block": { "...": "the dead block of publisher ADR 0033" }
}
```

- `label` is a string that the relay requires. It has 1 to
  `MAX_GRANT_LABEL_CHARS` (64) characters and is not only white space.
- `expires_in_secs` is optional. It is an integer from
  `MIN_GRANT_SECS` (60) to `MAX_GRANT_SECS` (31,622,400, which is 366 days).
  The relay adds it to its own clock and keeps the result as the end time.
  Thus a clock error on the publisher host does not move the end time. With
  no `expires_in_secs`, the grant has no end time.
- `end_block` is a JSON object that the relay requires. Its compact text
  has at most `GRANT_END_BLOCK_MAX_BYTES` (8 KiB). §R-GRANT-4 gives the
  checks.
- The relay refuses each other key with `400 invalid_grant`. §R-GRANT-5
  gives the reason.
- The body limit of the route is `GRANT_BODY_LIMIT_BYTES` (12 KiB).

The response is `201 Created`:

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

- `grant_id` has the form of an `event_id`: 16 random bytes in URL-safe
  base64 with no padding.
- `token` has the form of a primary token: 32 random bytes in URL-safe
  base64 with no padding. The relay gives it in this response only. It keeps
  only the SHA-256 hash of the token.
- `expires_at` is RFC 3339, or `null` when the grant has no end time.

#### List

The response is `200`:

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

- The list holds each grant that has not ended, in the sequence of
  `issued_at`. A grant that ended is not in the list (§R-GRANT-3).
- The list gives no token, no token hash and no end block.
- A client ignores a key that it does not know (§R-GRANT-5).

#### Revoke

The response is `200`:

```json
{
  "event_id": "AbCdEfGhIjKlMnOpQrStUv",
  "grant_id": "WxYz0123456789AbCdEfGh",
  "revoked": true,
  "end_block_served": true
}
```

`end_block_served` is `true` when the last block came from the grant and
the relay served the end block (§R-GRANT-4).

#### The Order Of Checks And The Status Codes

The body limit layer of the issue route can give `413 payload_too_large`
before each check below, when the declared length is larger than 12 KiB.
Each other route of the relay has the same layer. The handler reads the
body as bytes after the token check, as `publish_display` does. Thus a
body error never comes before a credential error, apart from that `413`.

The order of checks is the same for each grant route:

1. The bearer header is present and has the correct form. Else
   `401 missing_bearer_token`, `401 invalid_authorization_header` or
   `401 invalid_bearer_token`, as for a publish.
2. The event exists. Else `404 event_not_found` (ADR 0014 R-WIRE-4).
3. The token is the primary token of the event. A token of a live grant of
   the event gets `403 grant_cannot_manage`. Each other token gets
   `403 invalid_token`. The admin token is not a primary token, so it also
   gets `403 invalid_token`.
4. The event is reserved. Else `409 event_not_reserved`.
5. Issue only: the body checks, in this sequence:
   1. The body read is complete. Else `408 request_body_timeout`
      (ADR 0008) or `413 payload_too_large`.
   2. The body is a JSON object. Else `400 invalid_body`.
   3. Each key is known, `label` and `end_block` are present, `label` is a
      string, and `expires_in_secs` is absent or an integer in its range.
      Else `400 invalid_grant`.
   4. The label is not empty, not only white space, and has at most 64
      characters. Else `400 invalid_label`.
   5. `end_block` is a JSON object. Else `400 invalid_end_block`.
   6. The compact text of `end_block` has at most 8 KiB. Else
      `413 payload_too_large`.
6. The grant rate limit of the event allows the request. Else
   `429 grant_rate_limited`. This limit has its own slots, and only the
   primary token reaches it (§R-GRANT-7). A grant token that uses all the
   publish slots thus cannot stop a revoke.
7. The route check: `409 grant_limit_reached` for an issue, and
   `404 grant_not_found` for a revoke.
8. The state file write. A write that fails gives `500 store_unavailable`
   and changes nothing (§R-GRANT-6).

| Status and code | Route | Cause |
|---|---|---|
| `409 grant_limit_reached` | Issue | The event has `MAX_GRANTS_PER_EVENT` grants that have not ended. |
| `404 grant_not_found` | Revoke | No grant of the event has this `grant_id`, or the grant ended. |
| `429 grant_rate_limited` | Each | The event used its grant slots for this second. |
| `500 store_unavailable` | Issue, revoke | The state file write failed. |

A client tells `404 grant_not_found` from `404 event_not_found` by the
error code. The publisher reads the code.

### R-GRANT-2: What A Grant Token Can Do

- A grant token can do each of these, with the same checks and the same
  status codes as the primary token:
  - publish a live value,
  - send a keepalive,
  - publish a display state,
  - upload an image.
- A grant token cannot issue, list or revoke a grant. The relay gives
  `403 grant_cannot_manage`.
- No event token can delete an event. Only the admin token deletes a
  reserved event (ADR 0001). This does not change. Thus R-GRANT-1 item 5 of
  publisher ADR 0051 needs no new check for a delete.
- A token of a grant that ended gets `403 invalid_token` on each route. The
  relay gives the same answer for a revoked grant, for a grant after its end
  time, and for a token that it does not know.

### R-GRANT-3: The End Of A Grant

A grant ends when the primary token revokes it, or when its end time
arrives.

1. At the end, the relay removes the grant from memory and from the state
   file. The relay does not keep a record of an ended grant.
2. A revoke deletes the grant from the state file first. If the delete
   fails, the revoke gives `500 store_unavailable`, and the grant stays
   valid. The relay never reports a revoke that a restart can undo.
3. The token check compares the end time with the clock of the relay. A
   request at the end time or after it gets `403 invalid_token`, also when
   the lease task has not run yet.
4. The lease task of ADR 0002 runs each second. At each tick, it first
   ends each grant whose end time has arrived, and then expires the leases.
   The end block of §R-GRANT-4 thus goes on the instant timeline at the
   first tick after the end time, after the waits for the locks of the
   event. If the state file delete of an ended grant fails, the relay still
   ends the grant in memory. It tries the delete again at each tick. If the
   delete does not occur before a stop, the startup deletes the grant
   (§R-GRANT-6).
5. Each event has a **grant lock**. This is a project term. Each request
   that changes an event takes the grant lock for read before its token
   check. It keeps the lock until its last change: the lease, the listener
   delay, the snapshot, the listener timeline, the display state or the
   images. A lease expiry also takes the grant lock for read. The end of a
   grant takes the grant lock for write. It removes the grant and serves
   the end block before it releases the lock.
   - The lock order is: the grant lock, then `listener_order`, then
     `inner`, then `display`. The rules of ADR 0004 for `listener_order`
     do not change.
   - Thus a request of a grant that ended gets `403 invalid_token` and
     changes nothing. No block, keepalive, display state or image of a
     grant comes after the end of that grant.
6. When the admin deletes a reserved event, the relay deletes each grant of
   the event.

### R-GRANT-4: The End Block And The Display State At The End

The relay records the sender of the last block and the sender of the
present display state. The last block is the latest snapshot, or the
snapshot that a lease expiry removed when no block came after it. This
record is in memory. The state file also keeps it when the sender is a
grant (§R-GRANT-6).

When a grant ends:

1. If the sender of the last block is that grant, the relay serves the
   end block as the snapshot.
   - It is a new snapshot. The relay gives it the next `seq` and the time
     of the end as `updated_at`. It adds it to the replay buffer and sends
     it on SSE at once.
   - It joins the listener timeline with the delay of the last publish of
     the event, as a lease expiry does (ADR 0004 §The Order On The Listener
     Timeline). Thus Socket.IO and `GET /remoteValue` get each pending block
     of the grant first, and then the end block. The end block never comes
     before a block of the grant.
   - The sender of the end block is the relay. A subsequent end of a
     different grant does not replace it.
   - The end block does not renew the lease. When no broadcaster renews the
     lease, the `{}` of ADR 0002 §Expiry comes after the end block. A client
     that keeps the last block on `{}` then keeps the end block.
   - When the lease expired before the end, the end block goes on each
     timeline too. The next tick of the lease task then removes it and sends
     `{}` after it.
2. If the sender of the present display state is that grant, the relay sets
   the display state to `{"track": null}` and sends it on `/display/events`.
   This is the state that a lease expiry sets (ADR 0003). The images of the
   event stay, and ADR 0011 removes them by its own rules.
3. If a different sender published the last block or the display state,
   the relay does not change it. A pending block of the grant on the
   listener timeline comes before the block of that sender. Thus the
   listeners get the block of that sender last.
4. If the event has no last block, the relay serves no end block.

A lease expiry and a grant block:

- When a lease expiry removes a snapshot whose sender is a live grant, the
  relay first serves the end block of that grant as in item 1, and then the
  `{}`. A client that keeps the last block on `{}` thus keeps the end
  block, and not the block of the DJ.
- This adds one step to ADR 0002 §Expiry for a grant block only. A block of
  the primary token expires as before.
- The sender of the end block is then the relay, so the later end of the
  grant serves no second end block.

The end block on the listener timeline:

- The rule of ADR 0016 R-PAYLOAD-4 replaces the newest pending update when
  the list is full. It never replaces a pending end block. When the newest
  pending update is an end block and the list is full, the new update goes
  after it, and the list holds one update more than its bound. The next
  update replaces that new update, as before. Thus the list holds at most
  `MAX_PENDING_LISTENER_UPDATES` plus one updates, and the byte cap plus one
  end block.
- An end block that joins a full list replaces the newest pending update,
  as each update does. The end block is then the last value on the list.

The time of the end on each transport:

- SSE and `GET /metadata` get the end block at once, at the end of the
  grant.
- Socket.IO and `GET /remoteValue` get it after the delay of the last
  publish (ADR 0004). The listeners hear the audio of the DJ with the same
  delay, so the end block comes at the end of the DJ audio that they hear.

The checks on the end block:

- The relay does the checks of a publish at the issue, and no other check.
  The end block must be a JSON object (ADR 0014 R-WIRE-1). The relay keeps
  its compact text unchanged (ADR 0014 R-WIRE-2). The wrapped form of
  R-WIRE-1 does not apply. `end_block` is always the live value.
- The publisher owns the form of the dead block (publisher ADR 0033). The
  relay does not examine a destination, a title or a `blockGuid`. Thus the
  relay does not make sure that an end block pays nobody. The publisher
  does. The holder of the primary token can publish any block already, so
  this check gives that holder no new power.
- The relay keeps no image for an end block. If the end block names a relay
  image in its `image` key, that image can be gone at the end (ADR 0011).
  The `dead_block_image` of the publisher must thus be a URL that does not
  depend on the image store of the event.

### R-GRANT-5: A Grant Can Get More Conditions Later

This rule answers publisher ADR 0051 R-GRANT-2.

- In the state file, a new condition is a new column that can be `NULL`.
  `NULL` means "no condition". A migration of the schema adds the column,
  and the existing grants keep their values.
- The issue request refuses each key that the relay does not know, with
  `400 invalid_grant`. A publisher that sends a new condition, for example
  `starts_in_secs`, to an older relay thus gets an error. It never gets a
  grant with a condition that the relay does not enforce.
- A list reader ignores a key that it does not know. A new key in the list
  response is thus not a change that breaks a client (ADR 0014 R-WIRE-3).
- This record adds no condition. A switch that the primary token turns on
  and off, and a start time, need a subsequent ADR.

### R-GRANT-6: A Grant Survives A Restart

This rule changes ADR 0001 §Invariants.

- The state file keeps each grant of a reserved event: the grant ID, the
  event ID, the SHA-256 hash of the token, the label, the time of issue,
  the end time and the compact text of the end block. The state file never
  holds a grant token.
- The schema version becomes 2. At startup, the relay migrates a version 1
  file to version 2 in one transaction. A build that reads only version 1
  refuses a version 2 file, so a rollback after the migration needs the
  backup of the state file (`docs/runbooks/reserved-live-items.md`).
- An issue writes the grant to the state file before the relay accepts the
  grant token. If the write fails, the issue gives `500 store_unavailable`
  and makes no grant.

#### The End Block At Startup

Problem: a listener app gets a block of a grant, and then the relay
restarts. The relay restores no snapshot (ADR 0001), so the app gets `{}`
when it connects again. An app that keeps the last block on `{}` then keeps
the block of the DJ. Nothing replaces it until a different sender
publishes.

Rule:

1. The state file keeps the **last grant sender** of each reserved event.
   This is a project term. It is the grant ID of the last block when a
   grant sent that block, and `NULL` in each other condition. It is an ID,
   not a payload.
2. The relay writes it only when it changes:
   - A publish of a grant whose ID is not the stored value writes the
     grant ID before the relay accepts the block. If the write fails, the
     publish gives `500 store_unavailable` and changes nothing. Only a
     grant token can get this answer on a publish.
   - A publish of the primary token, an end block and a lease expiry write
     `NULL`. If that write fails, the relay logs a warning and continues.
     The stored grant ID then gives one more end block at the next startup.
     That block pays nobody, so the failure is safe.
   - A DJ set thus writes to disk at its first block only, not at each
     publish.
3. The end of a grant deletes the grant and writes `NULL` in one
   transaction.
4. At startup, for each event with a last grant sender, the relay serves
   the end block of that grant as the snapshot:
   - The snapshot gets `seq` 1. The listener timeline gets it at once,
     with no delay. The sender in memory is the relay.
   - The lease starts at startup, so the end block stays for one lease
     period. An app that connects again in that period gets the end block,
     not `{}`.
   - This occurs also when the end time of the grant passed while the
     relay was stopped. The relay keeps such a grant until this step has
     served its end block.
5. After step 4, the relay deletes each grant whose end time has passed and
   writes `NULL` for each event, in one transaction.
6. If the grant is still live, its publisher gets `409 lease_expired` at
   its next keepalive, or it publishes again. The publisher sends its last
   block again after a `409` (musicindex-live-publisher `src/relay.rs`).
   The block of the DJ then replaces the end block.

The result: after a restart, an app never keeps a block of a grant. In the
worst case, the listeners pay nobody for one keepalive interval. The
delayed listener timeline does not survive a restart. Thus Socket.IO can
get the end block before the listeners hear the end of the DJ audio. The
payments then stop early, which is the safe direction.

A limit that this record does not remove: a block of the primary token has
the same restart problem (ADR 0001). The station publisher sends its block
again after the `409` of its first keepalive. If no station publisher
operates, an app keeps the old station block. A fix needs a dead block for
each event, and a separate ADR.

The new text of the two invariants of ADR 0001:

- No snapshot and no replay buffer reaches disk. The end block of a grant
  is the only payload in the state file. A restart restores no snapshot,
  with one exception: it serves the end block of the last grant sender
  (§The End Block At Startup). An end block pays nobody, so a stored end
  block cannot make a stale payment to an artist. The publisher builds the
  end block, and it owns that condition (§R-GRANT-4).
- A route that writes to durable storage needs the admin credential, or
  the primary token of a reserved event. The admin credential makes each
  primary token, and `MAX_RESERVED_ITEMS` and `MAX_GRANTS_PER_EVENT` bound
  the rows. ADR 0014 R-BOUND-2 stays true.

### R-GRANT-7: The Limits

| Name | Kind | Value |
|---|---|---|
| `MAX_GRANTS_PER_EVENT` | Environment variable, `DEFAULT_MAX_GRANTS_PER_EVENT` | 8 |
| `MAX_GRANT_LABEL_CHARS` | Constant | 64 |
| `GRANT_END_BLOCK_MAX_BYTES` | Constant | 8 KiB |
| `GRANT_BODY_LIMIT_BYTES` | Constant | 12 KiB |
| `MIN_GRANT_SECS` | Constant | 60 |
| `MAX_GRANT_SECS` | Constant | 31,622,400 (366 days) |
| `MAX_GRANT_REQUESTS_PER_EVENT_PER_SEC` | Constant | 5 |

This rule adds two rows to the table of ADR 0016 §The Bound For Each Event:

| Holder | Bound |
|---|---|
| Grant end blocks, reserved events only | `MAX_GRANTS_PER_EVENT` times 8 KiB, 64 KiB at the default |
| Pending listener updates | One end block of 8 KiB more than R-PAYLOAD-4 |

An end block is not a snapshot until the end of its grant. At the end, it
is one more publish, and the bounds of ADR 0016 apply to it. With the
default `MAX_RESERVED_ITEMS` of 100, the end blocks take at most about
6.4 MiB.

### R-GRANT-8: Token Comparison

- One function finds the credential of a token for an event. It returns the
  primary token, one grant, or no credential.
- It compares the hash of the token with the primary hash and with each
  grant hash with `subtle::ConstantTimeEq`. It does each comparison, also
  after a match, so the time does not show which hash matched.
- Each route that checks an event token calls that function. The guard
  `both_token_checks_use_the_constant_time_comparison` moves to that
  function.

## What The Relay Changes In The Request

These items of publisher ADR 0051 change. Each other function of R-GRANT-1
to R-GRANT-3 is given as the request says.

1. Only a reserved event has grants. An ephemeral event gets
   `409 event_not_reserved`. An ephemeral event has no durable token, and
   its public create route must not consume durable storage (ADR 0014
   R-BOUND-2).
2. The end time goes in the request as `expires_in_secs`, not as a time of
   day. The relay calculates `expires_at` with its own clock. The command
   `grant issue --expires DURATION` sends the duration in seconds.
3. The relay does not keep an ended grant. The list gives only the grants
   that have not ended. A revoke of an ended grant gets
   `404 grant_not_found`.
4. The end block has a limit of 8 KiB, not the 64 KiB of a publish.
5. The end block does not renew the lease. The `{}` of a lease expiry can
   come after it.
6. The relay keeps no image for the end block (§R-GRANT-4).
7. The end block for an end time comes at the next tick of the lease task.
   The token refusal at the end time is exact.
8. The display state of a grant becomes `{"track": null}` at the end of the
   grant. Publisher ADR 0051 R-GRANT-3 left this choice to the relay.
9. The delete of an event needs no new refusal, because no event token can
   delete an event.
10. A lease expiry of a grant block also serves the end block, before the
    `{}`. The request asked for the end block at the end of the grant only.
11. The relay does not make sure that the end block pays nobody. The
    publisher owns that check (publisher ADR 0051 R-GRANT-3 item 4).
12. Added: a restart serves the end block of the last grant sender for one
    lease period (§The End Block At Startup). A grant publish that changes
    the stored sender can give `500 store_unavailable`.
13. The grant routes have their own rate limit, with
    `429 grant_rate_limited`. Thus a grant token cannot use the publish
    slots to stop a revoke.

## Invariants

- A grant token never reaches a log, a response after the issue, or the
  state file.
- Only the primary token manages grants. A grant token and the admin token
  cannot.
- After the end of a grant, no route accepts its token.
- No block of a grant reaches the snapshot or the listener timeline after
  its end block.
- No later update removes a pending end block from the listener timeline.
- A revoke that gives `200` is in the state file.
- A grant token cannot use the grant rate limit, so it cannot stop a
  revoke.
- The end of a grant changes only a snapshot or a display state that the
  grant sent.
- At startup, the relay serves no payload other than the end block of the
  last grant sender.

## Guards

| Rule | Guard |
|---|---|
| R-GRANT-1 | An API test for each route and each status code of the table. A test proves that the list holds no token and no hash. |
| R-GRANT-2 | An API test: a grant token publishes, sends a keepalive, publishes a display state and uploads an image. A test: a grant token on each grant route gets `403 grant_cannot_manage`. |
| R-GRANT-3 | A test with an injected clock: a grant token gets `403 invalid_token` at its end time before the lease task runs. A test: a revoked token gets `403 invalid_token` on each route. A test holds the grant lock for write and proves that a grant publish, keepalive, display publish and upload wait and then get `403 invalid_token`, in the form of the held-lock test of ADR 0004. A test with a store that fails: a revoke gives `500 store_unavailable`, and the grant token still publishes. |
| R-GRANT-4 | A test: a revoke replaces a grant snapshot with the end block, with the next `seq`. A test with a delay: the end block reaches the listener timeline after the pending grant blocks. A test with a full pending list: a lease expiry after the end block does not remove the end block. A test: a lease expiry of a grant block serves the end block and then `{}`. A test: a revoke does not change a snapshot of the primary token. A test: the display state of the grant becomes `{"track": null}`, and the images stay. |
| R-GRANT-1 rate limit | A test: a grant token uses all the publish slots, and a revoke in the same second gives `200`. |
| R-GRANT-5 | A test: an issue with an unknown key gets `400 invalid_grant`. |
| R-GRANT-6 | A store test: a grant survives a reopen of the state file, and a grant with a past end time is gone after it. A test: the state file holds no grant token. A test: a version 1 file migrates to version 2. A test: the first grant publish writes the last grant sender, and the next grant publish does not write. A test: after a reopen with a last grant sender, the snapshot is the end block, with a new lease, also when the grant ended while the relay was stopped. A test with a store that fails: a grant publish that changes the sender gives `500 store_unavailable`. |
| R-GRANT-7 | A test of `AppConfig::from_env` for the default. A test for each limit at the bound and one over it. |
| R-GRANT-8 | The guard `both_token_checks_use_the_constant_time_comparison`, changed to read the new function. |

The last review of the diff examines that each path that changes an event
takes the grant lock before its token check. A new path has no test until
it gets one.

## Verification After Implementation

Mechanical: the guards above, `cargo test`, `cargo clippy -- -D warnings`
and `cargo fmt -- --check`.

Manual, on the test station with a DJ publisher. Publisher ADR 0051
§Verification gives the steps. The relay part of each step:

1. Issue a grant. `GET /grants` shows it with no token.
2. Revoke it during the set. `GET /metadata` gives the end block. The
   display state is `{"track": null}`. The DJ publisher gets
   `403 invalid_token`.
3. Issue a grant with `expires_in_secs` of 120. After the end time, the
   result is the same as in step 2.
4. Restart the relay with a live grant. `GET /grants` still shows it.
5. Publish with a grant, then restart the relay. `GET /metadata` gives the
   end block. The DJ publisher then sends its block again.

## Consequences

- A station can give a DJ access to its event and remove that access with
  no new event.
- The state file has a second table, and a rollback past the migration
  needs the backup.
- `README.md`, `docs/interoperability.md` and the runbook
  `docs/runbooks/reserved-live-items.md` change at the implementation
  (ADR 0014 R-WIRE-5).
- `AGENTS.md` §Current State and the rule "A restart never restores a
  snapshot" of `AGENTS.md` §4 change at the implementation.
- The publisher implements `grant issue`, `grant list` and `grant revoke`
  against these routes. HitIt calls those commands.

## Alternatives Considered

### Grants For An Ephemeral Event

Not selected. An ephemeral event comes from the public create route. Its
grants would live in memory only and end at a restart. The station events
of publisher ADR 0051 are reserved events.

### Keep An Ended Grant In The List

Not selected. A record of ended grants grows with no bound, or needs one
more limit. The publisher commands do not need it.

### An End Time As A Time Of Day

Not selected. A time from the publisher host depends on the clock of that
host. A duration from the relay clock does not.

### The End Block Renews The Lease

Not selected. The lease tells that a broadcaster is on air (ADR 0002). The
relay is not a broadcaster. A renewal would keep the event on air with no
broadcaster.

### Leave The Display State Of The Grant

Not selected. The display then shows a DJ track that no longer plays, and
nothing removes it until the next display publish or the lease expiry.

## References

- musicindex-live-publisher `b7bd0f9`:
  `docs/adr/0051-the-event-token-issues-grants.md`,
  `docs/reviews/event-access-grants-findings.md`
- musicindex-research `c5271fa`:
  `research_notes/azuracast/dj-access-and-schedules.md`
- ADR 0001, ADR 0002, ADR 0003, ADR 0004, ADR 0008, ADR 0011, ADR 0014 and
  ADR 0016 of this repository
