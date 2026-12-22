# Documentation

## Order Of Work

The packets here belong to a system that spans three repositories. The
cross-repository order lives in the HitIt repository, `HitIt`:
`docs/plans/broadcast-chain-delivery-order.md`.

This repository blocks nothing and is blocked by nothing. Its urgency is a
product question: reserved live items matter as soon as a show repeats or a
station runs continuously.

## Architecture

- [Interoperability](interoperability.md) — what consumers depend on, the limits
  they work around, and the requested work

## ADRs

- [ADR 0001: Reserved live items](adr/0001-reserved-live-items.md) —
  Implemented. A durable event class for stations and repeating shows
- [ADR 0002: A live event is a lease](adr/0002-live-lease.md) — Implemented. An
  event goes off air when its broadcaster stops the keepalive
- [ADR 0003: Display state and artwork](adr/0003-display-state-and-artwork.md)
  — Implemented. Optional display routes and an image store for reserved
  events
- [ADR 0004: A delayed listener timeline for Socket.IO](adr/0004-listener-timeline-delay.md)
  — Accepted. The broadcaster sends the delay with each publish. Socket.IO and
  `GET /remoteValue` wait for it. SSE and the other reads are instant
- [ADR 0007: Listener connection limits for each client](adr/0007-listener-connection-limits.md)
  — Implemented. A limit for each client address on open listener connections
  and on new connects, a global Socket.IO limit, and trust of `X-Real-IP`
  from a proxy
- [ADR 0008: Read timeouts for each connection](adr/0008-connection-read-timeouts.md)
  — Implemented. A timeout for the request headers and an idle connection, and
  one deadline for the request body
- [ADR 0009: The state file is private to the relay user](adr/0009-state-file-mode.md)
  — Implemented. The relay makes the state file with the mode `0600` and
  corrects a mode that is too wide at each start
- [ADR 0010: The Linux packages of the relay](adr/0010-linux-packages.md)
  — Accepted. An Arch PKGBUILD, a `.deb` from cargo-deb and a Docker image,
  for musicindex ADR 0084. The unit runs as a system user. A tag `v*` starts
  the release workflow
- [ADR 0011: The relay keeps each image that the listener timeline names](adr/0011-listener-timeline-image-retention.md)
  — Implemented. An event keeps each image that a pending listener update
  or the present listener value names, in the limit `MAX_EVENT_IMAGES`, for
  publisher ADR 0034
- [ADR 0013: The optional keys of the display track](adr/0013-display-track-optional-keys.md)
  — Implemented. One record for the optional track keys `songLine`,
  `value`, `album`, `playId`, `pubDate` and `funding`
- [ADR 0014: The wire contract and the resource bounds of the relay](adr/0014-wire-contract-and-resource-bounds.md)
  — Accepted. The body forms, the pass-through, the response contract, the
  `404` for an unknown event, the interoperability record and a bound for
  each resource
- [ADR 0015: The `musicindex` live value](adr/0015-the-musicindex-live-value.md)
  — Accepted. The `uri` `/v1/liveitems/{event_id}` gives a discovery
  document with the URLs of the listener routes, for Studio ADR 0323
- [ADR 0016: A byte bound for the payloads that an event keeps](adr/0016-retained-payload-bounds.md)
  — Accepted. One shared copy of each payload, and a byte cap on the replay
  and on the pending listener updates
- [ADR 0017: Grants for each event](adr/0017-grants-for-each-event.md)
  — Implemented. A second token for a reserved event, for publisher ADR 0051.
  The primary token issues, lists and revokes it, and an end block replaces
  the snapshot of a grant at its end

## Archived ADRs

These records are superseded. Read them for research only.

- [ADR 0005: The display state carries the song line and the value identity](archive/adr/0005-display-song-line-and-value.md)
  — Superseded by ADR 0013
- [ADR 0006: The display track carries the album](archive/adr/0006-display-album.md)
  — Superseded by ADR 0013
- [ADR 0012: The display track carries the play identifier](archive/adr/0012-display-play-id.md)
  — Superseded by ADR 0013

## Archived Plans And Tasks

The completed plans are in `archive/plans/`, and the completed task
packets are in `archive/tasks/`. Read them for research only.

## Plans

- [Listener timeline phase plan](plans/adr-0004-listener-timeline-phase-plan.md)
  — Implemented - 2026-10-06. Three packets. The visual gate of ADR 0004
  is open

## Tasks

Packets for the listener timeline plan. ADR 0004 governs them. Strictly
sequential. Implemented - 2026-10-06.

- [001 — The delay header](tasks/listener-timeline-task-001-delay-header.md)
- [002 — The listener timeline](tasks/listener-timeline-task-002-listener-timeline.md)
- [003 — Expiry, delete and documents](tasks/listener-timeline-task-003-expiry-delete-and-docs.md)

Packets for the grants of ADR 0017. ADR 0017 governs them. Done -
2026-12-14. The check on the test station passed on 2026-12-15.

- [001 — The grant store](tasks/grants-task-001-store.md)
- [002 — The grant routes](tasks/grants-task-002-routes.md)
- [003 — The end block](tasks/grants-task-003-end-block.md)
- [004 — The user documents](tasks/grants-task-004-docs.md)

## Runbooks

- [Reserved live items](runbooks/reserved-live-items.md) — reserve, give and
  revoke a grant, back up, rotate the admin token, restart, delete, and
  recover a corrupt state file

## Reviews

- [ADR 0001 implementation review](reviews/adr-0001-implementation-review.md)
  — the named artifact for the `Implemented` status of ADR 0001
- [ADR 0003 implementation review](reviews/adr-0003-implementation-review.md)
  — the named artifact for the `Implemented` status of ADR 0003
- [Live lease review checklist](reviews/live-lease-review-checklist.md)
- [ADR 0004 implementation review](reviews/adr-0004-implementation-review.md)
  — pass for the mechanical items and the deployment. The visual gate is
  open
- [ADR 0004 review checklist](reviews/adr-0004-review-checklist.md) — open.
  The visual item remains
- [ADR 0005 review checklist](reviews/adr-0005-review-checklist.md) — the
  named artifact for the `Implemented` status of ADR 0005
- [ADR 0006 review checklist](reviews/adr-0006-review-checklist.md) — the
  named artifact for the `Implemented` status of ADR 0006
- [ADR 0007 review checklist](reviews/adr-0007-review-checklist.md) — the
  named artifact for the `Implemented` status of ADR 0007
- [ADR 0008 review checklist](reviews/adr-0008-review-checklist.md) — the
  named artifact for the `Implemented` status of ADR 0008
- [ADR 0009 review checklist](reviews/adr-0009-review-checklist.md) — the
  named artifact for the `Implemented` status of ADR 0009

- [ADR 0011 review checklist](reviews/adr-0011-review-checklist.md) — the
  named artifact for the `Implemented` status of ADR 0011

- [ADR 0012 review checklist](reviews/adr-0012-review-checklist.md) — the
  named artifact for the `Implemented` status of ADR 0012

- [ADR 0013 review checklist](reviews/adr-0013-review-checklist.md) — the
  named artifact for the `Implemented` status of ADR 0013

## Research

- [Broadcaster identity options](research/broadcaster-identity-options.md) —
  seven viable credential models, and the availability defect that makes a
  decision necessary
