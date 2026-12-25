# stride-coach

Self-hosted running coach around [RunnerUp](https://github.com/jonasoreland/runnerup): load model and weekly plans after the run, cue packs for during it. [`BRD.md`](BRD.md) defines every `FR-*`/`NFR-*`/`OQ-*` ID below. Rebuild: [`REBUILD.md`](REBUILD.md).

## Hard rules

- **No LLM in the live path**; live cues are RunnerUp triggers and pre-rendered clips (NFR-LIVE-01). Why: [decisions.md](decisions.md#no-llm-live--decided-2026-12-16)
- **Phone-side changes are RunnerUp pull requests, never a fork here.** Why: [decisions.md](decisions.md#upstream-first--decided-2026-12-16)
- **Load figures come from code, not the LLM; no plan takes effect without approval** (FR-LOAD-03, FR-PLAN-03, FR-PLAN-04). Why: [decisions.md](decisions.md#human-approves-the-plan--decided-2026-12-16)
- **Never copy RunnerUp (GPL-3.0) code into this MIT repository** (NFR-LIC-01).
- **`BRD.md` holds requirements, never status, dates or revision history.** Progress is issues and git.

## Gotchas

- An approval counts only if someone else made the last push that changed files: an empty commit is not a reviewable push, so it does not hand the last push to its pusher.

## Contributing

What an outside contributor must follow that CI does not enforce:

- Branch from `main` as `feature/<name>`, `fix/<name>` or `docs/<name>`, then open a pull request.
- Never commit secrets. A pushed secret is public: rotate it, since rewriting history does not take it back.
- No personal identifiers (domains, hostnames, usernames, emails, IPs) or personal infrastructure in any file except the repository's ownership metadata (`.github/CODEOWNERS`, `LICENSE`, and the preset `renovate.json` extends); deployment specifics arrive through configuration (NFR-OPS-02).
- Requirements go in [`BRD.md`](BRD.md), rationale in [`decisions.md`](decisions.md), risks in [`RISKS.md`](RISKS.md), deferred work in [`next-steps.md`](next-steps.md) with its trigger, and work that could start today in GitHub Issues.
- One-time setup goes in [`REBUILD.md`](REBUILD.md). This file holds only hard rules and non-obvious gotchas, under 1,600 tokens (words × 1.33).
- Each fact lives in one file; link to it rather than copying it.
- Code comments only when the why is non-obvious; no multi-line docstrings.
