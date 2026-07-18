# SpeechToInvoice booking-demo release checklist

**Product:** SpeechToInvoice — AI Voice Agent đặt vé xe  
**Scope:** browser-only, two-sided deterministic demo

## Public capability

The public demo always supports typed and preset passenger input. Browser speech recognition and device TTS are optional enhancements. A successful flow may display one deterministic booking code and seats, but those values are simulated: they do not reserve inventory, issue a ticket, or promise availability.

## Acceptance mapping

| Criterion | Source | Command |
|---|---|---|
| Customer and staff surfaces | `apps/web/src/components/bus-call/customer-call-card.tsx`, `care-desk-card.tsx` | `pnpm test` |
| Automatic and human-mode boundary | `apps/web/src/components/bus-call/bus-call-workspace.tsx` | `pnpm test` |
| Deterministic itinerary, passenger facts, evidence, and code | `packages/core/src/bus-booking.ts` | `pnpm test` |
| Explicit confirmation and duplicate-confirm reuse | `packages/core/src/bus-booking.ts` | `pnpm test` |
| Speech fallback, replay, and stop | `apps/web/src/hooks/use-speech-recognition.ts`, `apps/web/src/lib/device-speech.ts` | `pnpm test` |
| Responsive and accessible UI | `apps/web/src/app/globals.css`, `docs/design-system.md` | `pnpm test:e2e` |

## Release checks

```text
pnpm lint
pnpm -r --if-present typecheck
pnpm test
pnpm test:e2e
pnpm build
git diff --check
```

Browser verification must complete `Sài Gòn → Đà Lạt`, two passengers, an evening trip, name and phone capture, summary review, explicit `Tôi xác nhận`, one code, duplicate confirmation, and a switch to human mode. Verify desktop and mobile layouts, no framework error overlay, and no page errors.

## Evidence and exclusions

- Record local command output separately from browser observations.
- Record credentialed-pilot results only when the account, runtime, and date are known.
- Without credentials and a durable worker, LiveKit and provider media are unavailable integrations, not public functionality.
- Without a configured database, persistence is not claimed.
- Payment, inventory locking, phone/SIP, remote multi-device audio, and message delivery are out of scope.
