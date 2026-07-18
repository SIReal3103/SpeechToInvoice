# Domain Boundaries — SpeechToInvoice / VéĐi

## Call intake and assignment

Owns incoming notification, `ringing` queue, staff acceptance, exclusive session owner, reassignment and escalation. It does not own audio transport, transcript extraction or booking rules.

## Call session

Owns lifecycle, participant presence, reply authority, transcript display preference and handoff events. It preserves state across Human/Agent switches; it does not decide booking validity.

## Realtime transport

Owns local fallback channel or LiveKit room connection, short-lived role/room token, audio/data delivery and reconnect. It cannot mutate booking directly or expose provider secrets to browser code.

## Conversation and transcript

Owns ordered partial/final messages, speaker, channel, provider/source, confidence, timings, original text and translations. Partial is display-only. Only final caller message enters semantic extraction.

## Agent worker

Owns long-lived LiveKit participation, VALSEA STT/TTS adapters, guarded LLM turns and publishing normalized room events. Human mode suppresses spontaneous reply. Worker cannot confirm booking, create fare/inventory facts or bypass contracts/core.

## Trip catalog

Owns operator, branch, route, stop, schedule, vehicle/seat type, fare, capacity, effective dates, validation and publish state. Agent reads published data only. Real seat hold remains a separate inventory integration.

## Booking draft and semantic workflow

Owns structured field extraction, exact evidence, revision precedence, missing-field prompts, review items, catalog matching, summary readiness and booking state transitions. Staff/Agent messages cannot replace caller evidence.

## Customer-care workspace

Owns incoming queue UI, accept/delegate/takeover controls, live transcript, suggestions, field review/correction and authorized confirmation. It does not grant itself passenger evidence or inventory authority.

## Confirmation and idempotency

Owns actor/session authorization, accepted summary, field-evidence validation, scoped idempotency and immutable confirmed snapshot. Exact retry returns existing booking; changed scope/payload with same key is rejected.

## Persistence and audit

Owns final messages, snapshots, typed evidence, confirmation, assignment/authority events, retention and redaction. Partial/raw audio are not stored by default. Persistence failure cannot produce confirmed state.

## Enterprise operations

Owns cross-session dashboard, queue/metrics/search, roles and operator catalog administration. It consumes call/booking/audit read models and does not bypass domain commands.

