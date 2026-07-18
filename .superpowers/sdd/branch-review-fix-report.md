# Whole-branch review documentation fix report

**Date:** 2026-07-18  
**Scope:** Documentation-only fixes for review package `c5e41c3..2e17885`.

## Files changed

- `README.md`
- `docs/release-manifest.md`
- `specs/api-contracts.md`
- `tasks/TASK-002-bus-ticket-agent-demo.md`
- `docs/superpowers/specs/2026-07-18-ordervoice-design.md`
- `docs/superpowers/specs/2026-07-18-vedi-bus-ticket-voice-demo-design.md`
- `docs/superpowers/specs/2026-07-18-speechtoinvoice-architecture-design.md`
- `docs/superpowers/specs/2026-07-18-speechtoinvoice-documentation-rewrite-design.md`
- `docs/superpowers/plans/2026-07-18-ordervoice-mvp.md`
- `docs/superpowers/plans/2026-07-18-speechtoinvoice-documentation-rewrite.md`

## Result

- Public-demo documentation now describes the actual deterministic browser state: `auto`/`human`, `customer`, `travelDateLabel`, `phone`, and flat `evidenceMessageIds`.
- It explicitly excludes public-demo claims of field-level evidence, persisted explicit-confirmation events, staff authorization, and scoped request idempotency.
- The named target credentialed-pilot contract keeps the stronger `agent`/`passenger`, `travelDate`, `vietnamesePhone`, and `fieldEvidenceMessageIds` model. Its confirm input requires an idempotency key; the server derives scope and records request and accepted-summary hashes. Exact retries return the accepted code, while changed payloads and cross-scope reuse are rejected.
- Historical plans/specs now use the canonical seven readiness fields: origin, destination, travel date, passenger count, selected trip, passenger name, and Vietnamese phone. Fare, time window, and seats are derived summary data.
- TASK-002 now requests dated validation evidence instead of asserting unlinked checks passed.

## Commands and results

| Command | Result |
|---|---|
| `rtk git diff --check` | Passed; no whitespace errors. |
| `rtk rg -n -i "(required|needs|must|before confirmation).{0,140}(fare|time window|seats)|(fare|time window|seats).{0,140}(required|needs|must|before confirmation)" docs/superpowers --glob '*.md'` | Passed; no historical readiness rule makes fare, time window, or seats a prerequisite. |
| `rtk rg -n -i "public (demo|browser).{0,180}(fieldEvidenceMessageIds|explicit confirmation|staff authorization|scoped idempotency)|current (demo|public).{0,180}(fieldEvidenceMessageIds|explicit confirmation|staff authorization|scoped idempotency)" README.md docs/release-manifest.md specs/api-contracts.md` | Expected matches only: explicit public-demo exclusions and the separately labelled target-pilot contract. |
| `rtk rg -n "type CallMode = 'human' \\| 'auto'|type CallRole = 'customer'|travelDateLabel|evidenceMessageIds|type PilotCallMode = 'agent'|type PilotCallRole = 'passenger'|vietnamesePhone|fieldEvidenceMessageIds" specs/api-contracts.md` | Passed; both namespaces and all required source-compatible/target names found. |
| `rtk rg -n '^[-*] \\[x\\]|^\\*\\*Status:\\*\\* Done' tasks/TASK-002-bus-ticket-agent-demo.md` | Passed; no completed checkbox or `Done` status remains. |

No application source or tests were changed. Runtime test suites were not rerun for this documentation-only correction.
