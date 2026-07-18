# SpeechToInvoice architecture

SpeechToInvoice is a Vietnamese AI voice-agent bus-ticket booking workspace. A passenger and customer-care staff member use a two-sided Web Call; an Agent can collect facts and propose a trip, but final passenger-message evidence, explicit confirmation and idempotency protect booking-code issuance.

## System context and runtime profiles

The **public demo** is the shipped, credential-free profile: both sides appear in one browser, text/preset input is guaranteed, and browser STT/TTS is optional. It does not claim remote media, PSTN, real inventory, payment, Neon connectivity, or provider success. Any shown booking code, assigned seat (including `A05, A06`) and visible **Đã giữ vé** label are deterministic simulated-demo output only: they are never an inventory hold, issued ticket or ticket guarantee.

The **credentialed pilot** is the target profile: passenger and staff can use separate devices through a LiveKit room; a separate Agent worker processes realtime turns with VALSEA-first ASR and optional LLM/TTS adapters. It exists only after credentials, consent and smoke evidence are available.

```text
Browsers -> Next.js BFF -> booking application/core -> Neon
Browsers <-> LiveKit room <-> Agent worker -> VALSEA/LLM/TTS
PSTN/replay -> optional Fastify gateway -> contracts/core
```

Long-lived media does not run inside the Next.js BFF. Only final passenger messages may mutate booking state.

## Repository modules and ownership

```text
apps/web             Next.js App Router UI, passenger/staff workspace, BFF
apps/api             optional Fastify direct-media and webhook gateway
packages/contracts   Zod messages, commands, provider-event normalization
packages/core        booking state machine, evidence, confirmation, idempotency
packages/providers   LiveKit, VALSEA, LLM, TTS and telephony adapters
db                   Drizzle schema, migrations and repositories
Agent worker         pilot-only room participation and realtime turn orchestration
```

| Component | Owns | Must not own |
|---|---|---|
| Next.js BFF | UI, role checks, session presentation, booking commands, short-lived room tokens | long-lived media, provider secrets in the browser, booking rules |
| contracts | Zod validation and cross-runtime payload types | domain decisions or side effects |
| booking application/core | draft state, field evidence, confirmation validation, idempotency | transport, React, provider SDKs |
| Neon/Drizzle | pilot persistence and transaction boundary | provider orchestration or policy |
| Agent worker | LiveKit turns, ASR/TTS adapters, structured action proposals | self-confirmation or fare/inventory authority |
| Fastify gateway | optional PSTN/replay/direct-media translation | canonical booking state |

## Public-demo containers

```text
Passenger panel + staff panel (same browser)
        -> final text/preset or optional device-speech message
        -> contracts -> deterministic booking application/core
        -> shared draft, evidence and reply state in browser
```

Automatic mode permits the deterministic Agent to reply. Human mode leaves the same session and draft open, stops automatic replies, and lets staff respond. Text and presets remain available if microphone permission, STT or TTS is unavailable.

The canonical deterministic scenario is **Sài Gòn → Đà Lạt, two passengers, evening departure**. It is a repeatable interaction fixture, not evidence of seat availability. The public-demo UI must not be described as release-safe inventory behavior.

## Credentialed-pilot containers

```text
Passenger browser --WebRTC--+
                            +-- LiveKit room -- Agent worker -- VALSEA / LLM / TTS
Staff browser -----WebRTC---+         |
                                      +-- typed booking command -> Next.js BFF -> Neon
```

Next.js issues server-signed, short-lived room tokens after role checks. The worker may show provisional transcript and propose structured actions, but submits only normalized messages/commands through contracts. Fastify is a separately deployed optional gateway for a direct VALSEA stream, PSTN media, or replay; it is not a substitute for the BFF.

## Customer-message and confirmation flow

1. The passenger sends text, a preset, or a final voice transcript with session, author, channel and correlation IDs.
2. Zod validates the message. Provisional/partial speech may be displayed but cannot change the draft or become evidence.
3. The booking application/core applies a final passenger message, records field-level evidence, and proposes a trip/summary when all required facts are valid.
4. Automatic mode replies from the Agent; human mode lets staff reply or correct the conversation without inventing passenger facts.
5. A passenger submits a persisted explicit confirmation event, or an authorized staff actor submits one bound to the same session.
6. Core validates all seven facts, their final passenger-message references, the summary and the confirmation record. One transaction stores the immutable confirmed snapshot and booking code only for an accepted, scoped idempotency command.
7. An exact scoped retry returns the existing booking code; a changed request, summary or scope for the same key is rejected. Failure never produces a second code or a false confirmed state.

## Staff takeover and state transitions

Staff takeover is an audited `auto -> human` mode change. It preserves the `call_session`, ordered messages, draft and evidence; it only transfers reply authority. A staff member cannot use an Agent or their own message as passenger-field evidence.

```text
call:     idle -> connected -> ended

booking:  collecting -> trip_proposed -> awaiting_confirmation -> confirmed
               ^              |                  |
               +--------------+------------------+
                    correction or missing data
```

`confirmed` is terminal for this scope. A correction after confirmation is a future workflow and cannot silently mutate the immutable confirmed snapshot.

## Trust boundaries

| Boundary | Control |
|---|---|
| Browser to BFF | role/session checks, Zod validation, correlation ID, no service secrets |
| Browser to LiveKit | server-issued short-lived token; consent before provider audio processing |
| Worker/gateway to providers | server-only secrets, normalized events, timeout/error mapping |
| Booking command to persistence | transaction, scoped idempotency key plus request/summary-hash comparison, provenance and explicit-confirmation checks |
| Logs and evidence | redact phone numbers; no raw audio by default; retention/access/deletion policy before recording |

## Failure behavior

| Failure | Safe state and fallback |
|---|---|
| microphone denied or unsupported | keep text/preset input available |
| STT/provider timeout or malformed output | preserve final draft state; show degraded state; retry or staff takeover |
| TTS failure | retain text reply and allow replay after recovery |
| LiveKit disconnect | reconnect to the same session when permitted; never create a booking on reconnect |
| database/transaction failure | do not claim confirmation; retry with the same idempotency key |
| duplicate event or confirmation | deduplicate provider event ID; return a prior booking only for an exact scoped idempotency retry, otherwise reject the key conflict |
| unavailable trip, inventory or payment integration | stop before confirmation or mark pending; never claim a seat, payment or delivery |

## Current versus target inventory

| Capability | Public demo now | Credentialed pilot target |
|---|---|---|
| Web Call | same-browser passenger/staff panels | two browsers/devices in a LiveKit room |
| Input/output | text/preset; optional device STT/TTS | VALSEA-first ASR and worker TTS adapters, browser fallback retained |
| Agent | deterministic local booking flow | separate Agent worker with structured tool proposals |
| Persistence | browser demo state and schema boundary | Neon/Drizzle session, message, evidence, draft, booking and audit records |
| Direct media | not active | optional separately deployed Fastify gateway |
| Booking safety | deterministic local confirmation and code output only; not an inventory hold or ticket guarantee | same core rules enforced transactionally; inventory holds remain future production work |

Future production work—real inventory/seat hold, payment, delivery, automated retention and SLOs—is outside both profiles until the pilot exit criteria are met.
