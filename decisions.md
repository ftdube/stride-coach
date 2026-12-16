# Decisions

## no-llm-live
Live cues are deterministic triggers playing pre-rendered clips; the LLM runs only offline (phrase generation) and post-run (planning). Why: trail runs are often offline, latency must be zero, battery matters, and a rules engine is testable. Revisit if on-device models become cheap and reliable enough to run during a run.

## upstream-first
Changes to the phone app go to RunnerUp as PRs, not a fork. This repo holds only what doesn't belong in the app: persona generation, cue-pack rendering, post-run planning. Why: a fork must be maintained forever; one cue-pack format upstream makes the persona a folder of files. Revisit if upstream rejects cue packs.

## human-approves-plan
The LLM proposes next week's plan; a human approves it. Load metrics (CTL/ATL, zones) are computed in deterministic code, not by the LLM. Why: plans affect injury risk; LLM arithmetic is unreliable.

## reuse-history
History and metrics come from an existing self-hosted tracker. Why: Strava-grade tracking is a solved problem; building it is scope creep.

## licence-split
This repo is MIT; code contributed to RunnerUp is GPL-3.0 under that project. Why: the server talks to RunnerUp only through files (cue packs, exported activities), so no GPL code is linked here.
