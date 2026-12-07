# Docs Review Task 001: Archive The Completed Plans And Task Packets

> Archived on 2026-12-06. The work of the documentation review is complete. Read this file for research only.

Status: Implemented - 2026-12-06.

Every criterion is mechanical.

## Goal

Move each completed plan and task packet to `docs/archive/`, so the index
`docs/README.md` lists only the current work. Correct each reference to a
moved file.

Operator choice of 2026-12-06: archive the completed plans and task packets.
A plan or a task packet is complete when its ADR has the status
`Implemented` or `Superseded`.

## Base components

| Component | Status | Location | Reason |
|---|---|---|---|
| The archive folder | extend | `docs/archive/adr` | The archived ADRs use `docs/archive/`. Plans and tasks get sibling folders. |
| The documentation index | extend | `docs/README.md` | The index already has the section "Archived ADRs". |
| The link guard | reuse | `tests/adr_links.rs` | Its check `doclinks` finds each relative Markdown link that names no file. |

## Files To Move

Move each file with `git mv`.

To `docs/archive/plans/`:

- `docs/plans/adr-0001-reserved-live-items-phase-plan.md`
- `docs/plans/adr-0002-live-lease-phase-plan.md`
- `docs/plans/adr-0003-display-state-phase-plan.md`
- `docs/plans/adr-0005-display-pairing-phase-plan.md`
- `docs/plans/adr-0006-display-album-phase-plan.md`
- `docs/plans/adr-0007-listener-limits-phase-plan.md`
- `docs/plans/adr-0008-read-timeouts-phase-plan.md`
- `docs/plans/adr-0009-state-file-mode-phase-plan.md`
- `docs/plans/live-lease-heartbeat-proposal.md`

To `docs/archive/tasks/`: each file in `docs/tasks/` except these files.

- `docs/tasks/listener-timeline-task-001-delay-header.md`
- `docs/tasks/listener-timeline-task-002-listener-timeline.md`
- `docs/tasks/listener-timeline-task-003-expiry-delete-and-docs.md`
- each file whose name starts with `docs-review-task-`

Do not move `docs/plans/adr-0004-listener-timeline-phase-plan.md`. ADR 0004
has the status `Accepted`.

## Steps

1. Move the files in the lists above.
2. In each moved file, add this line after the first heading, followed by an
   empty line. Replace `NNNN` with the number of the ADR of the file. For
   `live-lease-heartbeat-proposal.md`, the ADR is 0002.

   ```markdown
   > Archived on 2026-12-06. The work of ADR NNNN is complete. Read this file for research only.
   ```

3. Find each reference to a moved file in the repository. Use
   `git grep -n -F` with the file name. Change the path to the new path. This
   includes paths in code spans, paths in Markdown links and paths in the
   moved files. A relative link must stay correct from the folder of the
   file that has it.
4. In `docs/README.md`, remove the entries of the moved files from the
   sections "Plans" and "Tasks". Add one section "Archived Plans And Tasks"
   after "Archived ADRs", with this text:

   ```markdown
   ## Archived Plans And Tasks

   The completed plans are in `archive/plans/`, and the completed task
   packets are in `archive/tasks/`. Read them for research only.
   ```

5. Do not change any other text.

## Acceptance Criteria

Mechanical:

1. `git grep -n -E 'docs/plans/(adr-000[1235-9]|live-lease-heartbeat)'`
   gives no result.
2. For each file in `docs/archive/tasks/`, `git grep -n -F 'docs/tasks/'`
   followed by its file name gives no result.
3. `docs/plans/` holds only `adr-0004-listener-timeline-phase-plan.md`.
   `docs/tasks/` holds only the three `listener-timeline-task-` files and
   the `docs-review-task-` files.
4. Each moved file has the archive line after its first heading.
5. `cargo test --test adr_links` passes.
6. `git status --short` shows only renames and changes in `docs/` and
   `AGENTS.md`.

## Rules For The Delegate

- Write prose in Simplified Technical English. The skill is
  `/home/citizen/.agents/skills/asd-ste100/SKILL.md`.
- Do not commit. Leave the change in the working tree and report it.
- Do not change a file outside `docs/` and `AGENTS.md`.
- If a reference is not clear, do not guess. Report it.
