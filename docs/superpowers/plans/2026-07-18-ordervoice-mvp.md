# SpeechToInvoice voice-booking implementation plan

**Status:** Delivered foundation; this retained path documents the current product direction.

## Objective

Maintain the foundation for SpeechToInvoice, a Vietnamese AI Voice Agent đặt vé xe. The public experience is a deterministic, two-sided bus-ticket workspace; it must remain useful without credentials or browser speech support.

## Delivered interfaces

| Area | Responsibility |
|---|---|
| `packages/contracts/src/index.ts` | Typed call, message, trip, booking, evidence, and confirmation contracts |
| `packages/core/src/bus-booking.ts` | Static catalog, deterministic draft progression, confirmation gate, duplicate-confirm reuse |
| `apps/web/src/components/bus-call/` | Passenger and care-desk surfaces, transcript, facts, mode switching |
| `apps/web/src/hooks/use-speech-recognition.ts` | Optional browser recognition with visible fallback |
| `apps/web/src/lib/device-speech.ts` | User-triggered device speech, replay, and stop |

## Delivery rules

1. Preserve final-message provenance; partial input cannot create a booking fact.
2. Require route, passenger count, selected evening trip, name, phone, fare, and explicit confirmation before a code.
3. Repeated confirmation must return the first deterministic code.
4. Human takeover preserves conversation state and prevents future automatic messages.
5. Text and presets remain complete controls when speech is unavailable.
6. Treat all provider integrations as pilots until a credentialed runtime check is recorded.
7. Never represent the simulated code, seat, or status label as a real inventory reservation or ticket.

## Verification

```bash
pnpm lint
pnpm -r --if-present typecheck
pnpm test
pnpm test:e2e
pnpm build
git diff --check
```

Browser verification covers the canonical passenger journey, confirmation retry, human takeover, mobile layout, keyboard/focus behavior, and no error overlay. Details belong in [`../../vedi-release-manifest.md`](../../vedi-release-manifest.md).
