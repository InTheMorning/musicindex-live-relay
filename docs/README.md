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
  — Proposed. The body forms, the pass-through, the response contract, the
  `404` for an unknown event, the interoperability record and a bound for
  each resource

## Archived ADRs

These records are superseded. Read them for research only.

- [ADR 0005: The display state carries the song line and the value identity](archive/adr/0005-display-song-line-and-value.md)
  — Superseded by ADR 0013
- [ADR 0006: The display track carries the album](archive/adr/0006-display-album.md)
  — Superseded by ADR 0013
- [ADR 0012: The display track carries the play identifier](archive/adr/0012-display-play-id.md)
  — Superseded by ADR 0013

## Plans

- [Reserved live items phase plan](plans/adr-0001-reserved-live-items-phase-plan.md) — Implemented
- [Live lease proposal](plans/live-lease-heartbeat-proposal.md) — the proposal
  that ADR 0002 answers
- [Live lease phase plan](plans/adr-0002-live-lease-phase-plan.md)
- [Display state phase plan](plans/adr-0003-display-state-phase-plan.md)
- [Listener timeline phase plan](plans/adr-0004-listener-timeline-phase-plan.md)
  — Ready. Three packets
- [Display pairing phase plan](plans/adr-0005-display-pairing-phase-plan.md)
  — Ready. One packet
- [Display album phase plan](plans/adr-0006-display-album-phase-plan.md)
  — Ready. One packet
- [Listener limits phase plan](plans/adr-0007-listener-limits-phase-plan.md)
  — Packets done. Deployment checks open
- [Read timeouts phase plan](plans/adr-0008-read-timeouts-phase-plan.md)
  — Done
- [State file mode phase plan](plans/adr-0009-state-file-mode-phase-plan.md)
  — Done

## Tasks

Packets for the reserved live items plan. Strictly sequential. All five are
done, and ADR 0001 is Implemented.

- [001 — Event store boundary](tasks/reserved-live-items-task-001-event-store-boundary.md)
- [002 — Reserved class and admin credential](tasks/reserved-live-items-task-002-reserved-class-and-admin-credential.md)
- [003 — Restore on startup and TTL exemption](tasks/reserved-live-items-task-003-restore-and-ttl-exemption.md)
- [004 — List and delete reserved items](tasks/reserved-live-items-task-004-list-and-delete.md)
- [005 — Guards, runbook, and review](tasks/reserved-live-items-task-005-guards-and-review.md)

Packets for the display state plan. ADR 0003 governs them. They need the
reserved live items packets first. Task 002 needs task 001.

- [001 — The display state and its routes](tasks/display-state-task-001-state-and-routes.md)
  — Implemented - 2026-10-04
- [002 — The artwork store](tasks/display-state-task-002-artwork-store.md)
  — Implemented - 2026-10-04

Packets for the live lease plan. Strictly sequential. They can go before or
after the reserved live items packets.

- [001 — Lease state and expiry](tasks/live-lease-task-001-lease-state-and-expiry.md)
- [002 — Keepalive route and documents](tasks/live-lease-task-002-keepalive-route-and-docs.md)

Packets for the listener timeline plan. ADR 0004 governs them. Strictly
sequential. Ready - 2026-10-06.

- [001 — The delay header](tasks/listener-timeline-task-001-delay-header.md)
- [002 — The listener timeline](tasks/listener-timeline-task-002-listener-timeline.md)
- [003 — Expiry, delete and documents](tasks/listener-timeline-task-003-expiry-delete-and-docs.md)

Packet for the display pairing plan. ADR 0005 governed it, and ADR 0013 owns its rules. Ready -
2026-10-06.

- [001 — The song line and the value identity](tasks/display-pairing-task-001-song-line-and-value.md)
  — Implemented - 2026-10-06

Packet for the display album plan. ADR 0006 governed it, and ADR 0013 owns its rules. Ready - 2026-10-06.

- [001 — The album key](tasks/display-album-task-001-album-key.md)
  — Implemented - 2026-10-06

Packets for the listener limits plan. ADR 0007 governs them. Ready - 2026-10-18.

- [001 — The client address and the SSE limits](tasks/listener-limits-task-001-client-address-and-sse.md)
  — Implemented - 2026-10-18
- [002 — The Socket.IO limits](tasks/listener-limits-task-002-socket-io.md)
  — Implemented - 2026-10-18
- [003 — Trusted ranges and the ignored-header warning](tasks/listener-limits-task-003-trusted-ranges-and-warning.md)
  — Implemented - 2026-10-18. The amendment of ADR 0007 on 2026-10-18

Packets for the read timeouts plan. ADR 0008 governs them. Task 002 needs
task 001. Ready - 2026-10-21.

- [001 — The server loop and the header timeout](tasks/read-timeouts-task-001-server-loop-and-header-timeout.md)
  — Implemented - 2026-10-21
- [002 — The body deadline](tasks/read-timeouts-task-002-body-deadline.md)
  — Implemented - 2026-10-21

Packet for the state file mode plan. ADR 0009 governs it. Ready -
2026-10-21.

- [001 — The private state file](tasks/state-file-mode-task-001-private-state-file.md)
  — Implemented - 2026-10-21

Packet for ADR 0011, the listener images.

- [001 — The listener images](tasks/image-retention-task-001-listener-images.md)
  — Implemented - 2026-11-25

Packets for ADR 0013, the publication date and the funding links.

- [001 — The `pubDate` key](tasks/display-pub-date-task-001-pub-date-key.md)
  — Implemented - 2026-11-26
- [001 — The `funding` key](tasks/display-funding-task-001-funding-key.md)
  — Implemented - 2026-11-26

Packet for ADR 0012, the play identifier. ADR 0013 owns its rules.

- [001 — The `playId` key](tasks/display-play-id-task-001-play-id-key.md)
  — Implemented - 2026-11-26

## Runbooks

- [Reserved live items](runbooks/reserved-live-items.md) — reserve, back up,
  rotate the admin token, restart, delete, and recover a corrupt state file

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
  seven viable credential models with evidence from the cloned prior art, and
  the availability defect that makes a decision necessary
- [Curiohoster liveValue Socket.IO examples](research/curiohoster-livevalue-socketio-examples.md)
  — the client sequence, three examples from 2026-05-15, and a capture of the
  model server on 2026-10-06
