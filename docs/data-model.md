# SpeechToInvoice data model

This document defines the logical pilot data model. `db/schema.ts` currently contains a mix of legacy generic tables and bus-ticket-shaped tables; it is a persistence seam, not proof of a connected Neon runtime. Tables marked **target pilot schema** require a reviewed migration before use.

## Ownership and global invariants

The booking application/core owns state transitions, provenance validation, explicit confirmation and idempotency. Repositories own transactions and storage, but cannot decide a booking is valid. Providers and the Agent worker may create normalized message candidates; they cannot write confirmed bookings directly.

- Only `role = passenger` and `final = true` messages may populate or revise booking facts.
- Every current required fact points to a final passenger message in the same call session.
- Partial/provisional transcript is never booking evidence.
- Confirmation is an explicit, persisted event. Staff confirmation additionally requires active, session-bound `booking:confirm` authorization.
- A booking idempotency key is globally unique. Concurrent successful retries return the same booking code and snapshot.
- Confirmed snapshots are immutable. A post-confirmation correction is a new future workflow.
- Raw audio is not retained by default. Any recording requires consent, a stated retention period, access controls and a deletion path.

## `call_session` — target pilot schema

The call/session aggregate owns lifecycle, participants and consent. It maps conceptually to current `busCalls` (and older `conversations`) but requires canonical fields before pilot use.

| Field | Meaning |
|---|---|
| `id` | immutable session ID and correlation anchor |
| `mode` | `auto` or `human` reply authority |
| `status` | `idle`, `connected`, or `ended` |
| `runtime_profile` | `public_demo` or `credentialed_pilot` |
| `room_ref` | nullable LiveKit room reference, never a secret |
| `passenger_ref`, `staff_ref` | participant identities/authorized staff reference |
| `audio_consent_at`, `recording_consent_at` | nullable consent timestamps |
| `started_at`, `ended_at`, `created_at` | lifecycle timestamps |

Lifecycle: create as `idle`; connect; switch mode without creating a new session; end once. Retain only the minimum session metadata required for support/audit policy; delete or anonymize it when the configured retention period expires.

## `call_message` / `transcript_segment` — target pilot schema

Messages are the ordered conversation record. A transcript segment can be represented by the same table with timing/provenance fields, or a child table when timing is high-volume. Current `busCallMessages` and `transcriptSegments` are partial mappings.

| Field | Meaning |
|---|---|
| `id`, `call_session_id` | immutable message ID and parent session |
| `sequence` | monotonically increasing order within session |
| `role`, `author_id` | passenger, staff, Agent or system; persisted author identity |
| `channel` | text, preset, voice, provider or replay source |
| `text` | normalized UTF-8 Vietnamese content |
| `final` | final/provisional boundary |
| `provider_event_id` | nullable dedupe key for provider ingress |
| `started_at_ms`, `ended_at_ms`, `confidence` | optional transcript timing/provenance |
| `created_at`, `correlation_id` | audit and cross-runtime linkage |

`(call_session_id, provider_event_id)` is unique when the provider ID exists. Provisional content is short-lived operational data and is deleted quickly or never persisted; final messages follow the session transcript retention policy. Do not store raw audio by default.

## `booking_draft` — target pilot schema

Exactly one mutable canonical draft belongs to a call session. Current `busBookings` is the closest shape but conflates draft and confirmed booking, and `orderDrafts` is legacy migration debt.

| Field | Meaning |
|---|---|
| `id`, `call_session_id` | draft identity; unique call-session relationship |
| `status` | `collecting`, `trip_proposed`, `awaiting_confirmation`, `confirmed` |
| `origin`, `destination`, `travel_date` | itinerary facts |
| `passenger_count`, `selected_trip`, `seats` | party and chosen trip facts |
| `passenger_name`, `vietnamese_phone` | passenger facts; phone is PII |
| `summary_snapshot` | canonical read-back used before confirmation |
| `updated_at`, `version` | optimistic-concurrency/audit support |

Before `awaiting_confirmation`, all required values must be valid and evidence-backed. Revisions replace the evidence reference for the changed field and can return the draft to `collecting` or `trip_proposed`.

## `booking_evidence` — target pilot schema

This table records the field-to-message provenance that prevents stale or non-passenger content from becoming booking facts. Current `busBookings.evidenceMessageIds` is an untyped aggregate field; `orderEvidence` is legacy and line-oriented.

| Field | Meaning |
|---|---|
| `id`, `booking_draft_id` | evidence identity and mutable-draft parent |
| `field_name` | one required booking field |
| `call_message_id` | final passenger message supporting current value |
| `value_snapshot` | normalized value observed in that message |
| `quote` | minimal supporting excerpt, redacted where needed |
| `created_at`, `superseded_at` | provenance lifecycle |

The active uniqueness rule is one unsuperseded evidence record per `(booking_draft_id, field_name)`. The referenced message must be final, passenger-authored and in the same session. Preserve immutable evidence needed by the confirmed snapshot; purge transient/superseded evidence according to policy after audit needs expire.

## `booking` — target pilot schema

`booking` is created only by the confirmation transaction. It maps only partially to current `busBookings`, which needs separation from the mutable draft.

| Field | Meaning |
|---|---|
| `id`, `booking_code` | immutable booking identity and human-facing code |
| `booking_draft_id`, `call_session_id` | source links |
| `idempotency_key` | unique command identity |
| `confirmed_snapshot` | immutable itinerary, passenger, trip, summary and evidence-reference snapshot |
| `confirmation_event_id` | explicit confirmation provenance |
| `confirmed_by_role`, `confirmed_by_id`, `confirmed_at` | actor and time |
| `correlation_id` | end-to-end trace key |

Both `booking_code` and `idempotency_key` are unique. The transaction validates the draft, all active evidence and the persisted confirmation event before inserting `booking`; a duplicate key reads the existing record. No update may alter `confirmed_snapshot`.

## `audit_event` — target pilot schema

Append-only audit records explain control-plane changes and failures. Current `bookingAuditEvents` is a partial mapping because it attaches only to `busBookings`; target events may attach to a call session, draft or booking.

| Field | Meaning |
|---|---|
| `id`, `call_session_id` | event identity and primary scope |
| `booking_draft_id`, `booking_id` | nullable related aggregates |
| `event_type` | takeover, correction, confirmation accepted/rejected, provider failure, retention action |
| `actor_role`, `actor_id` | passenger, staff, Agent, system or service identity |
| `payload` | redacted structured detail, never raw audio/full phone |
| `correlation_id`, `created_at` | traceability and ordering |

Audit events are append-only. Retain confirmation and authorization evidence according to legal/support policy; redact PII from payloads and enforce restricted access.

## Relations and confirmation lifecycle

```text
call_session 1--* call_message/transcript_segment
call_session 1--1 booking_draft 1--* booking_evidence --1 call_message
call_session 1--* audit_event
booking_draft 1--0..1 booking (immutable confirmed snapshot)
booking 1--* audit_event
```

1. A final passenger message is validated and appended.
2. Core revises the mutable draft and the active field evidence references.
3. Once all facts and summary are valid, the draft reaches `awaiting_confirmation`.
4. A persisted explicit confirmation event is validated, including staff authorization when applicable.
5. One transaction writes the immutable `booking`, its idempotency key and audit event, then returns the booking code on every retry.

## Mapping to `db/schema.ts`

| Logical record | Current schema mapping | Pilot action |
|---|---|---|
| `call_session` | `busCalls`; older `conversations` | migrate to canonical session/participant/consent fields |
| `call_message` / `transcript_segment` | `busCallMessages`, `transcriptSegments` | add sequence, author, correlation and retention metadata |
| `booking_draft` | `busBookings`; legacy `orderDrafts` | separate mutable draft from confirmed booking |
| `booking_evidence` | `busBookings.evidenceMessageIds`; legacy `orderEvidence` | create typed field-to-final-message target table |
| `booking` | `busBookings` | create immutable snapshot plus unique idempotency key |
| `audit_event` | `bookingAuditEvents` | allow session/draft scope and redacted correlation payload |

All target pilot schema changes require Drizzle migrations, backfill/compatibility review and transaction-level tests before a credentialed pilot writes them.
