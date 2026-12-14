# Grants Task 001: The Grant Store And Schema Version 2

Status: Ready - 2026-12-14.

ADR 0017 governs this packet. Each criterion is mechanical. No criterion
is visual.

## Goal

The state file keeps the grants of each reserved event and the last grant
sender of each event (ADR 0017 §R-GRANT-6). This packet changes the store
only. No route and no handler uses the new store functions yet. Packets 002
and 003 use them.

## Files To Read

- `docs/adr/0017-grants-for-each-event.md`, sections R-GRANT-1 (the grant
  fields), R-GRANT-3 items 1, 2 and 4, R-GRANT-5, R-GRANT-6 with "The End
  Block At Startup", and R-GRANT-7.
- `src/store.rs`: all of it, with its tests.
- `src/lib.rs`: `RelayState::try_with_clock` (the startup), the
  `From<StoreError> for ApiError` impl, and the test
  `the_state_file_holds_the_token_hash_and_never_the_token` in
  `tests/api.rs`.

## Files To Change

- `src/store.rs`.
- `src/lib.rs`: only where the compiler needs it for a changed type or a
  new `StoreError` variant. Do not add routes or handler logic.

## Do Not Touch

- `README.md`, `docs/**`, `AGENTS.md`, `Cargo.toml`, `tests/**`.

## Base components

| Component | Status | Location | Reason |
| --- | --- | --- | --- |
| SQLite store | extend | src/store.rs | `SqliteEventStore` gets the grant table, the migration and the grant functions. |
| Store trait | extend | src/store.rs | `EventStore` gets the grant functions. `MemoryEventStore` implements them in memory. |
| Store error | extend | src/store.rs | `StoreError` gets `GrantLimitReached`. |
| Redacted Debug | reuse | src/store.rs | `StoredGrant` uses the same redaction form as `StoredEvent`. |

## Required Design

1. `SCHEMA_VERSION` becomes 2. The version 2 schema is the version 1 schema
   plus:
   - In `live_items`, a column `last_grant_sender TEXT` that can be `NULL`.
   - A table `grants` (STRICT) with the columns `grant_id TEXT NOT NULL
     PRIMARY KEY`, `event_id TEXT NOT NULL REFERENCES live_items (event_id)
     ON DELETE CASCADE`, `token_hash BLOB NOT NULL CHECK (length(token_hash)
     = 32)`, `label TEXT NOT NULL`, `issued_at INTEGER NOT NULL`,
     `expires_at INTEGER` (can be `NULL`), and `end_block TEXT NOT NULL`.
   - Turn on `PRAGMA foreign_keys = ON` for the connection at open, so that
     the cascade operates. If you use explicit deletes of the grant rows
     in each event delete as well, that is permitted.
2. A new file gets the version 2 schema. A version 1 file migrates to
   version 2 in one `IMMEDIATE` transaction at open: add the column, make
   the table, set the version to 2. Each other version gives
   `StoreError::UnsupportedSchema`, as now.
3. A new public type `StoredGrant` with the fields `grant_id: String`,
   `event_id: String`, `token_hash: [u8; 32]`, `label: String`,
   `issued_at: u64`, `expires_at: Option<u64>`, `end_block: String` (the
   compact JSON text). Its `Debug` output shows `<redacted>` for the token
   hash. It has a `token_hash_matches` function that uses
   `subtle::ConstantTimeEq`, in the form of `StoredEvent::token_hash_matches`.
4. `load` also gives the grants and the last grant sender of each event.
   Select one of these forms and document it: `load` returns a struct with
   the events, the grants and the senders, or a second function
   `load_grants` runs after `load`. A grant row with a token hash that is
   not 32 bytes, or a negative time, gives `StoreError::Corrupt`.
5. New functions on the `EventStore` trait, implemented for both stores.
   Each SQLite write is one `IMMEDIATE` transaction. A failed write changes
   neither the file nor the memory copy of the store.
   - `insert_grant(&mut self, grant: StoredGrant, max_grants: usize)`:
     gives `StoreError::GrantLimitReached` when the event has `max_grants`
     grant rows already.
   - `delete_grant(&mut self, grant_id: &str)`: deletes the row, and in the
     same transaction sets `last_grant_sender` to `NULL` where it equals
     that grant ID (ADR 0017 §The End Block At Startup, rule 3). It returns
     if a row was deleted.
   - `set_last_grant_sender(&mut self, event_id: &str, grant_id:
     Option<&str>)`.
   - `finish_startup(&mut self, now: u64)`: in one transaction, deletes
     each grant with `expires_at <= now` and sets each `last_grant_sender`
     to `NULL` (rule 5). The caller runs it after it has served each
     startup end block.
   - The memory store keeps the same data in maps. The memory store is
     used with no admin token, where no reserved event can exist.
6. `StoreError::GrantLimitReached` has a `Display` text with no token and
   no hash. The `From<StoreError> for ApiError` impl maps it to
   `409 grant_limit_reached`.

## Acceptance Criteria

All criteria are mechanical. `cargo test` proves each one with unit tests
in `src/store.rs`.

1. A new state file has schema version 2, the table `grants` and the
   column `last_grant_sender`.
2. A version 1 file made with the version 1 schema text (copy that text
   into the test) and one row opens with no error. After the open, the
   version is 2, the row is still present, and its `last_grant_sender` is
   `NULL`.
3. A file with version 3 gives `StoreError::UnsupportedSchema`.
4. `insert_grant` writes a grant, and a reopen with `load` gives the same
   grant with each field equal.
5. `insert_grant` gives `GrantLimitReached` at the limit and writes
   nothing.
6. `delete_grant` removes the row and sets `last_grant_sender` to `NULL`
   when it named that grant. It does not change a `last_grant_sender` that
   names a different grant.
7. The delete of a reserved event removes its grant rows.
8. `set_last_grant_sender` survives a reopen.
9. `finish_startup` removes only the grants with a past end time and sets
   each sender to `NULL`. A grant with no end time stays.
10. The bytes of the state file hold the token hash and never the token.
    Use the form of the test `the_state_file_holds_the_token_hash_and_never_the_token`.
11. The `Debug` output of `StoredGrant` holds no token hash.
12. A grant row with a token hash of 31 bytes gives `StoreError::Corrupt`
    at `load`.
13. `cargo test`, `cargo fmt -- --check` and `cargo clippy -- -D warnings`
    pass. Each existing test passes with no change to its assertions.

## Rules For The Delegate

- Write each comment in Simplified Technical English. The skill is
  `/home/citizen/.agents/skills/asd-ste100/SKILL.md`.
- Do not commit. Leave the change in the working tree and report it. The
  main session reads the diff, runs the checks and commits.
- Do not make an architecture decision. If the ADR does not answer a
  question, stop and report it.
- `/tmp` is a RAM disk. Put no file over 100 MB there. Use `target/` for
  build output. Delete your temporary files at the end.
