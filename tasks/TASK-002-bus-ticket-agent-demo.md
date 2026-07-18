# TASK-002 — SpeechToInvoice two-sided bus-ticket voice demo

**Owner:** Codex + product owner  
**Status:** Done  
**Source:** `feature/TASK-002-bus-ticket-agent`

## Goal

Deliver a Vietnamese AI Voice Agent đặt vé xe demo with passenger and customer-care surfaces, human/automatic reply modes, a deterministic speaking agent, and evidence-backed booking confirmation.

## Acceptance criteria

- [x] Product copy, landing, console, design-system examples, specs, ADR, and docs describe bus-ticket booking.
- [x] Console visibly presents customer and customer-care sides in one responsive Web Call workspace.
- [x] `Nhân viên` mode never sends an automatic reply; staff can send and speak a response.
- [x] `Agent tự động` mode advances a deterministic booking conversation and speaks replies.
- [x] Demo completes Sài Gòn → Đà Lạt, two-seat trip selection, passenger details, explicit confirmation, and stable booking code.
- [x] Optional browser speech recognition degrades to guaranteed preset/text controls.
- [x] Confirmation is blocked until required booking fields exist and is idempotent.
- [x] LiveKit/project-4 research and the no-LiveKit demo decision are documented honestly.
- [x] Unit, component, E2E, lint, typecheck, build, browser smoke, credential scan, and production smoke pass.
- [x] Release evidence records any verified deployment separately from local and browser evidence.

## Definition of done

All criteria map to source/tests/docs in [`vedi-release-manifest.md`](../docs/vedi-release-manifest.md). Local, browser, and credentialed-pilot evidence remain separate; external LiveKit/provider blockers are explicit.
