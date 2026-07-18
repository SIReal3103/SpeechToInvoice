# SpeechToInvoice provider feasibility

**Review date:** 2026-07-18. A documented adapter or anonymous endpoint is not live-provider evidence. The public demo remains credential-free, browser-local, and usable through text/presets.

| Integration | Role | Credential owner and runtime | Readiness | Fallback | Required verification evidence |
|---|---|---|---|---|---|
| LiveKit | Two-device room transport | Server-only project credentials: BFF signs short-lived participant tokens; separate Agent worker joins room | Pilot seam; no project credential/runtime proof recorded | Same-browser/text-preset public demo; staff takeover | Authorized token route, two devices join, worker reconnect, room/latency/deployment evidence |
| VALSEA | Pilot-first ASR/TTS adapter | `VALSEA_API_KEY` only in Agent worker or approved gateway secret store | Fixture/protocol boundary only; sandbox smoke not recorded | Browser device speech/text/preset; text Agent reply | Consented Vietnamese audio smoke, final-message behavior, latency/error evidence |
| LLM/TTS adapters | Conversation proposal and rendered reply; never booking authority | Worker-only approved keys | Optional pilot seam; do not claim a production realtime service | Deterministic/local text reply, browser TTS, human takeover | Provider credential smoke, tool-boundary test, failure/fallback evidence |
| Telephony: Twilio/Stringee | Future PSTN media ingress only | Independently deployed Fastify gateway holds media/webhook credentials | Not active; no PSTN or SMS claim. Twilio protocol shape is known; Stringee raw server-media entitlement requires commercial confirmation | Browser/LiveKit or consented replay where allowed | Provisioned number/account, verified signed webhook, public WSS, consent, Vietnamese call, media/latency/cost evidence |
| Neon | Pilot persistence for final transcript, draft, evidence, confirmation, booking, audit records | `DATABASE_URL` server/migration runtime only | Schema boundary; no connected runtime claim | Public demo browser state; stop confirmation if persistence unavailable | Reviewed migration, health check, transaction/idempotency and retention/deletion evidence |

## Boundary rules

- The BFF issues a LiveKit token only after role/session checks. It signs a short-lived room/identity-bound token server-side; no browser receives API secret or signing material.
- The Agent worker is a separate long-lived deployment. It may submit normalized final messages/proposals through contracts, but cannot confirm a booking or write a confirmed snapshot directly.
- Fastify is separately deployed when direct media, webhook, replay, or PSTN work is authorized. It validates signed ingress and cannot replace booking-core controls.
- Providers may produce provisional speech, but only a final passenger message can support booking evidence. Explicit persisted confirmation and scoped idempotency remain mandatory.
- Browser text/preset input and staff takeover remain the fallback for every pilot provider failure.

## Verification sequence before a provider label changes

1. Store credentials in the named server/worker/gateway secret owner; scan source/logs to confirm redaction.
2. Run a consented smoke in the intended runtime, then record date, deployment ID, account mode, region where relevant, correlation ID, latency, success and failure behavior.
3. Exercise malformed/duplicate/replay input and provider disconnect; verify fallback and that no extra booking is created.
4. For Neon, run reviewed migration and confirmation transaction tests. For telephony, verify a real authorized media call before claiming PSTN capability.
5. Keep the integration labelled pilot seam or unavailable until this evidence exists; do not infer live inventory, payment, SMS, PSTN, or production realtime from an adapter.
