# ADR 0014: The Wire Contract And The Resource Bounds Of The Relay

## Status

Accepted - 2026-12-06.

Accepted 2026-12-06. The operator accepted this record as written.

Proposed 2026-12-06. The operator chose on 2026-12-06 that one ADR owns the wire and resource
rules of `AGENTS.md` that had no owner. The operator also chose on
2026-12-06 that the relay runs in production. A change that breaks a
client needs an ADR with a transition plan.

- Bar: crosses repositories. `musicindex-live-publisher` sends the body
  forms, HitIt stores the create response and tests for `404`, and listener
  apps read `remoteValue`. Without the record, an agent can change a field,
  a status code or a limit for one repository and break a different one.

Class: durable. The rules describe how the relay talks to other programs
and how it bounds its resources. They stay correct for each feature design.
This record adds them to the durable set.

## Context

`AGENTS.md` §1, §5 and §6 stated these rules before this record, with no
owning decision. By the global `CLAUDE.md` §Authority Lives In Decision
Records, a rule with no owner is only advisory. Some of the rules have a
test. The others have no test and no record.

ADR 0001, ADR 0002, ADR 0003 and ADR 0011 own the payment and state rules.
Examples are that a restart restores no snapshot and that the relay stores
only token hashes. This record does not restate them.

## Decision

### R-WIRE-1: Two Body Forms, Separated By Exact Key Match

A publish body with exactly the keys `event_id` and `metadata` is the
wrapped form. Each other JSON object is a direct live value payload.

`musicindex-live-publisher` has a test that asserts that its payload never
has exactly those two keys.

### R-WIRE-2: A Direct Payload Passes Through Unchanged

The relay does not add a field to a direct payload, remove a field from it,
or change the order of its fields. A listener reads the same object that the
broadcaster sent.

### R-WIRE-3: A Relay Response Is A Public Contract

These items are a public contract:

- The fields of the create response: `event_id`, `broadcaster_token`,
  `metadata_url`, `remote_value_url`, `events_url` and `socket_io_url`.
- The status code and the error code of each route in `README.md`.
- The Socket.IO namespace `/event`, the query key `event_id` and the event
  name `remoteValue`.

A change to a field name, a nesting level, a status code or an error code
needs an ADR. When the change breaks a client, the ADR gives a transition
plan.

### R-WIRE-4: An Unknown Event Gives `404`

A read of an unknown event gives `404`. HitIt uses this status to find a
dead event. The relay does not change it to `200` with an empty body.

### R-WIRE-5: A Consumer-Visible Change Is Recorded In The Same Commit

These changes also change `docs/interoperability.md` in the same commit:

- A change to how an event stops.
- A change to the state model.
- A change to a limit that a consumer must work around.

### R-BOUND-1: Each Resource Has A Bound

Each store, queue, map and buffer of the relay has a bound.

- A count, a rate or a time that an operator can need to change is an
  environment variable. `AppConfig::from_env` reads it, and a `DEFAULT_`
  constant gives its default. `README.md` §Configuration lists it.
- A fixed bound of the protocol is a named constant. Examples are a body
  size, a key length and the replay capacity `REPLAY_CAPACITY`.

### R-BOUND-2: Durable Storage Needs A Credential

`POST /v1/liveitems` is public. A route that consumes durable storage needs
a credential. ADR 0001 owns this rule for the reserved routes. This record
makes it apply to each subsequent route.

## Guards

| Rule | Guard |
|---|---|
| R-WIRE-1 | `tests/api.rs` `direct_payload_with_event_id_and_metadata_keys_is_not_misparsed_as_wrapped` and `non_object_publish_payload_returns_400_without_changing_remote_value`, `src/lib.rs` `direct_payload_with_event_id_and_metadata_keys_is_treated_as_direct` |
| R-WIRE-2 | `tests/api.rs` `direct_remote_value_publish_is_accepted_and_returned_raw` |
| R-WIRE-3 | `tests/api.rs` `create_event` reads each create response field. The route tests assert the status codes. Manual check for a new route or field: the last review of the diff. |
| R-WIRE-4 | `tests/api.rs` `unknown_event_id_returns_404` |
| R-WIRE-5 | Manual check: the last review of the diff. A test cannot find out if a diff changes what a consumer sees. |
| R-BOUND-1 | `src/lib.rs` `replay_buffer_is_bounded_to_100_events` and the limit tests of ADR 0007 and ADR 0008. Manual check for a new store: the last review of the diff. |
| R-BOUND-2 | The admin token tests of ADR 0001. Manual check for a new route: the last review of the diff. |

No rule of this record has an incident that a test failed to catch. By the
global `CLAUDE.md` §Prefer Guards To Prose, the manual checks stay manual
until an incident occurs.

## Non-Goals

- This record does not own the shape of the direct payload. The publisher
  and the podcast namespace own that shape. `README.md` §`remoteValue`
  Payload shows the recommended shape.
- This record does not own the test strategy or the code conventions of
  `AGENTS.md`. They stay advisory.

## Consequences

- `AGENTS.md` §1, §5 and §6 cite this record for each rule.
- `docs/README.md` lists this record.
- A new limit, store or route has a rule to cite in its review.

## References

- `AGENTS.md` §Foundational Mandates
- `docs/interoperability.md` §What Consumers Depend On
- ADR 0001, ADR 0002, ADR 0003, ADR 0007, ADR 0008 and ADR 0011
