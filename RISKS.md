# Risks

Requirement IDs are defined in [`BRD.md`](BRD.md). A risk is not work: work it calls for goes in an issue or [`next-steps.md`](next-steps.md). IDs are never reused.

| ID | Risk | Likelihood | Impact | Treatment |
|---|---|---|---|---|
| RISK-1 | Building tooling replaces running: the project grows while the training habit does not. | High | High | Phase 0 gate: no building past the first upstream PR until runs are consistent ([`next-steps.md`](next-steps.md)). |
| RISK-2 | RunnerUp's maintainers decline or never review cue packs and new triggers. | Medium | High: phase 2 has no home | Smallest PR first to gauge responsiveness; frame proposals against their TODO list. If declined, fork versus an alternative tracker is a new decision then. |
| RISK-3 | A plan that passes review still overloads the runner and causes injury. | Medium | High | FR-PLAN-03 limits in code; FR-PLAN-04 human approval; heart-rate load (FR-LOAD-04). |
| RISK-4 | Activity and health data leak through a hosted LLM provider. | Medium | Medium | NFR-PLAN-01: one configured endpoint, local model supported (OQ-2). |
| RISK-5 | Generated phrases mislead mid-run (a "slow down" variant that urges speed) or give medical advice. | Medium | Medium | FR-VOICE-04 checks; review of each new persona. |
| RISK-6 | RunnerUp is maintained by very few people; it may stall. | Low | High | Keep the boundary at files (NFR-LIC-01), so another tracker could take its place. |
