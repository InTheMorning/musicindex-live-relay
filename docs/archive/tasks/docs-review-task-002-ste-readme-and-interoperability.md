# Docs Review Task 002: STE In `README.md` And `docs/interoperability.md`

> Archived on 2026-12-06. The work of the documentation review is complete. Read this file for research only.

Status: Implemented - 2026-12-06.

Every criterion is mechanical, except the one visual criterion at the end.

## Goal

Correct the prose of `README.md` and `docs/interoperability.md` to
Simplified Technical English. Keep each fact. Client authors and three
other repositories read these two files, so a change of meaning is a
defect in a different repository (`AGENTS.md` §3).

Operator choice of 2026-12-06: rewrite the prose of these two files in STE.

## Base components

| Component | Status | Location | Reason |
|---|---|---|---|
| The STE checker | reuse | `/home/citizen/.agents/skills/asd-ste100/scripts/ste_lint.py` | The shared checker of the STE skill |
| The STE skill | reuse | `/home/citizen/.agents/skills/asd-ste100/SKILL.md` | The writing rules |

## Files To Read

- `/home/citizen/.agents/skills/asd-ste100/SKILL.md`
- `README.md`
- `docs/interoperability.md`

## Files To Change

- `README.md`
- `docs/interoperability.md`

## What To Correct

Correct these defects in the prose. The prose is the text outside code
spans and code blocks.

- `should`, `may`, `might` and `can` used for a rule. Write the rule as a
  statement of what the relay does, or as an instruction.
- The passive voice where the actor is known. Name the actor.
- A descriptive sentence of more than 25 words, and an instruction of more
  than 20 words.
- A semicolon, a contraction, or a Latin abbreviation such as "e.g.".
- A phrasal verb or an `-ing` form where a simple verb gives the same
  meaning.
- A word that the STE dictionary does not approve, where an approved word
  gives the same technical meaning.

Do not change these items:

- A technical name, such as `event`, `state file`, `lease`, `snapshot`,
  `token`, `payload`, `publish` or `listener`. The checker reports many of
  them under rule 1.6. That result is not a defect.
- A heading. Other documents cite the headings of `README.md` as sections.
- A table structure.
- A fact, a number, a status code, an error code, a route, a field name or
  an example.

## Acceptance Criteria

Mechanical:

1. Each fenced code block of each file is the same before and after the
   change, in the same order.
2. Each inline code span of the old file is also in the new file.
3. Each heading line is the same before and after the change.
4. `python3 /home/citizen/.agents/skills/asd-ste100/scripts/ste_lint.py --check --no-heuristics --max-findings 2000 FILE`
   reports no finding of rule 6.3, 6.6, 3.4, 9.3 or 8.1 for each file. If a
   finding stays because a correction changes a fact, report the line and
   the reason.
5. `git status --short` shows a change only in the two files.

Visual (the main session does this check):

1. Each changed sentence has the same technical meaning as before.

## Rules For The Delegate

- Write in Simplified Technical English with the skill above.
- Do not commit. Leave the change in the working tree and report it.
- Do not change a file other than the two files above.
- If a sentence is not clear to you, do not guess its meaning. Keep it and
  report it.
