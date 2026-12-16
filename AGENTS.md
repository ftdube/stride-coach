# stride-coach

Self-hosted companion to [RunnerUp](https://github.com/jonasoreland/runnerup): post-run training plans and audio cue packs. Scope and gaps: [docs/need-delta.md](docs/need-delta.md). Setup: [REBUILD.md](REBUILD.md).

## Rules

- No LLM in the live (during-run) path; live cues are deterministic. Why: decisions.md#no-llm-live
- App changes go upstream to RunnerUp as PRs, never into a fork here. Why: decisions.md#upstream-first
- Load metrics are computed in code; the LLM only proposes plans and a human approves. Why: decisions.md#human-approves-plan
- Do not copy GPL RunnerUp code into this MIT repo. Why: decisions.md#licence-split
- Public repo: no personal identifiers, hostnames, or personal infrastructure in any file.
