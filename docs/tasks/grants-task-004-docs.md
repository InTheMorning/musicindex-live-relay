# Grants Task 004: The User Documents For Grants

Status: Done - 2026-12-14.

ADR 0017 governs this packet. Each criterion is mechanical. No criterion
is visual.

## Goal

The user documents tell the grant routes, the grant token, the end block,
the restart rule and the new limit (ADR 0017). Tasks 001 to 003 made the
code. The documents tell what the code does now.

## Files To Read

- `docs/adr/0017-grants-for-each-event.md`: all of it.
- `src/lib.rs`: the grant routes, `issue_grant`, `list_grants`,
  `revoke_grant`, the end of a grant, `expire_leases`, `try_with_clock` and
  `AppConfig::from_env`. When the code and the ADR do not agree, report the
  difference, and write what the code does.
- `README.md`, `docs/interoperability.md`,
  `docs/runbooks/reserved-live-items.md`.
- The STE skill: `/home/citizen/.agents/skills/asd-ste100/SKILL.md`.

## Files To Change

- `README.md`:
  - `## API`: a new section `### Grants` after `### Keep The Event Alive`.
    It gives the three routes with each request body and response body.
    It gives the order of checks and the table of status codes of ADR 0017
    R-GRANT-1. It tells what a grant token can do and cannot do
    (R-GRANT-2). It tells the end of a grant (R-GRANT-3). It tells the end
    block and the display state at the end (R-GRANT-4). Use the JSON
    examples of the ADR.
  - `#### Restart And Idle TTL`: the grants survive a restart, and a
    restart serves the end block of the last grant sender for one lease
    period (R-GRANT-6).
  - `## The Lease`: a lease expiry of a grant block serves the end block
    before the `{}`.
  - `## The Listener Timeline`: the pending list never replaces a pending
    end block, and can hold one update more than its bound.
  - `## Configuration`: the row for `MAX_GRANTS_PER_EVENT` (default 8).
- `docs/interoperability.md`:
  - `### State is in memory`: the state file holds the grants and their end
    blocks. A restart serves the end block of the last grant sender.
  - A new section `### A grant token is a second token` under
    `## Limits That Consumers Work Around`. It tells a publisher these
    facts:
    - Only the primary token manages grants.
    - A revoke gives `end_block_served`.
    - The relay does not make sure that an end block pays nobody.
    - `dead_block_image` must not be a relay image.
- `docs/runbooks/reserved-live-items.md`:
  - `## What A Restart Looks Like`: the end block at startup.
  - `## Back Up The State File`: the schema version 2 migration, and that a
    rollback to an older build needs the backup from before the migration.

## Do Not Touch

- `src/**`, `tests/**`, `Cargo.toml`, `AGENTS.md`, `docs/adr/**`. The main
  session changes `AGENTS.md`.

## Base components

| Component | Status | Location | Reason |
| --- | --- | --- | --- |
| API reference | extend | README.md | The grant routes go into the existing API section, in the form of the other routes. |
| Interoperability notes | extend | docs/interoperability.md | The grant limits go into the existing list of limits. |
| Runbook | extend | docs/runbooks/reserved-live-items.md | The restart and backup procedures get the grant steps. |

## Required Design

1. Write each new or changed paragraph in Simplified Technical English.
   Keep code, routes, keys and status codes unchanged.
2. Each new section names ADR 0017 and its rule.
3. Do not change a paragraph that ADR 0017 does not change.

## Acceptance Criteria

All criteria are mechanical.

1. `README.md` has the section `### Grants`. It holds the three routes, the
   codes `grant_cannot_manage`, `event_not_reserved`, `invalid_grant`,
   `invalid_label`, `invalid_end_block`, `grant_rate_limited`,
   `grant_limit_reached`, `grant_not_found` and `store_unavailable`, and
   the key `end_block_served`. A `grep` proves each one.
2. `README.md` names `MAX_GRANTS_PER_EVENT` in `## Configuration`.
3. `docs/interoperability.md` has the section
   `### A grant token is a second token`.
4. Each changed file names ADR 0017.
5. `python3 ~/.agents/skills/asd-ste100/scripts/ste_lint.py --check
   --no-heuristics` gives no finding of rule 6.3 or of rule 3.4 in a new
   or changed paragraph. Vocabulary findings of rule 1.6 are accepted.
6. `python3 ~/.agents/skills/project-baseline/scripts/check_adr_links.py
   --bar-from 0010 .` and `cargo test --test adr_links` pass.

## Rules For The Delegate

- Do not commit. Leave the change in the working tree and report it. The
  main session reads the diff, runs the checks and commits.
- Do not make an architecture decision. If the ADR, the code and this
  packet do not give an answer, stop and report the question.
- Put a temporary file of more than 100 MB in `target/`, not in `/tmp`.
  Delete each temporary file that you made at the end.
- Report each point where the code differs from ADR 0017.
