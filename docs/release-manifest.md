# SpeechToInvoice release manifest

## Release truth

SpeechToInvoice is an AI Voice Agent đặt vé xe demo. The public surface supports text and preset input reliably, with optional device speech recognition and device speech synthesis when the browser supports them. It is not a live inventory, payment, phone-call, or provider-backed media release.

Any displayed booking code, seat assignment, or **Đã giữ vé** label is deterministic demo output. It is neither an inventory hold nor an issued or guaranteed ticket.

## Acceptance mapping

| Acceptance criterion | Source path | Verification command |
|---|---|---|
| Passenger and care-desk surfaces render in one workspace | `apps/web/src/components/bus-call/bus-call-workspace.tsx` | `pnpm test` |
| Auto mode collects a deterministic booking draft | `packages/core/src/bus-booking.ts` | `pnpm test` |
| Final messages retain booking evidence | `apps/web/src/lib/bus-demo.ts`, `packages/contracts/src/index.ts` | `pnpm test` |
| Confirmation requires complete facts and is idempotent | `packages/core/src/bus-booking.ts` | `pnpm test` |
| Human takeover prevents automatic replies | `apps/web/src/components/bus-call/bus-call-workspace.tsx` | `pnpm test` |
| Text/preset fallback works without browser speech | `apps/web/src/hooks/use-speech-recognition.ts` | `pnpm test` |
| Replay and stop controls remain user-triggered | `apps/web/src/lib/device-speech.ts` | `pnpm test` |
| Responsive, accessible shared controls are documented | `apps/web/src/app/design-system/page.tsx`, `docs/design-system.md` | `pnpm test:e2e` |

## Evidence boundaries

| Evidence class | Required evidence | Release claim it supports |
|---|---|---|
| Local | `pnpm lint`, `pnpm -r --if-present typecheck`, `pnpm test`, `pnpm build`, `git diff --check` | Source quality only |
| Browser | `pnpm test:e2e` plus a browser check of `/console` at desktop and mobile widths | Demo flow, fallback controls, and responsive layout |
| Credentialed pilot | Provider-specific credentialed smoke run with recorded date and account scope | Only that named pilot integration |
| Unavailable integration | Document missing credential, worker, account, or media entitlement | No runtime capability claim |

## Pilot boundaries

- LiveKit, VALSEA, telephony, Zalo delivery, Neon persistence, and payment are pilot seams unless a release records credentialed evidence.
- Browser speech APIs are progressive enhancements; their absence does not block text or presets.
- A production release must not imply that a simulated code has reserved a seat.

See [`vedi-release-manifest.md`](vedi-release-manifest.md) for the booking-demo release checklist.
