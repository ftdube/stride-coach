# Need and delta vs RunnerUp

Status: alignment. Nothing here is a commitment from RunnerUp maintainers. Upstream state checked 2026-12-16.

## Need

A running coach in the spirit of LifeBEAM Vi (2016 HR earbuds + voice coach, now defunct), on free software:

| # | Requirement | Vi | Target |
|---|---|---|---|
| R1 | Live nudges on HR / pace / cadence, timely enough to act on | Good | Keep |
| R2 | Cues at meaningful points (halfway, final km, custom marks) | Partial | Add |
| R3 | Trend cues: HR drift, pace fade, zone change | Weak | Add |
| R4 | Personality: varied phrasing, a recognisable voice | Good | Keep |
| R5 | Adaptive plan for serious goals (e.g. a marathon block) | Weak | Improve |
| R6 | History, load and zone metrics | — | Reuse existing tools |

## Architecture (draft)

- **Live, on the phone:** RunnerUp's deterministic triggers fire cues; audio comes from a pre-rendered cue pack. No LLM in the loop: works offline, no latency, no battery cost.
- **Offline, on a self-hosted server:** an LLM writes phrase variants per situation; they are rendered to audio and published as a cue pack.
- **Post-run, on the same server:** a deterministic load model (CTL/ATL, zones) feeds an LLM that proposes next week's plan; a human approves it.
- **History:** an existing self-hosted tracker, not this project.

Rationale: [decisions.md](../decisions.md).

## RunnerUp today

Cues are a trigger → feedback pipeline (`app/src/main/org/runnerup/workout/`). The cue grammar is documented in `Documentation/workout.txt`.

- `TargetTrigger` + `feedback/CoachFeedback`: target coaching, says "speed up" / "slow down" when HR or pace is outside a range. Grace period is hard-coded (`graceCount = 30`, `initialGrace = 20`).
- `IntervalTrigger`: periodic cues by time or distance.
- `ListTrigger`: fires at a list of remaining time/distance values (used internally, not exposed as a user cue).
- `feedback/AudioFeedback`, `RUTextToSpeech`, `UtterancePrio`: fixed, localised TTS strings with priorities.

## Delta

| Req | Gap in RunnerUp | Upstream issue | Candidate |
|---|---|---|---|
| R1 | Grace/frequency settings ignored in basic workouts; feedback every 30–40 s | [#941](https://github.com/jonasoreland/runnerup/issues/941), [#1110](https://github.com/jonasoreland/runnerup/issues/1110) | PR: honour `Target_pace_grace_seconds` in `TargetTrigger` |
| R2 | Only periodic cues; no one-off marks | [#1116](https://github.com/jonasoreland/runnerup/issues/1116), [#1252](https://github.com/jonasoreland/runnerup/issues/1252) | PR: expose `ListTrigger` as a user cue (halfway, custom marks) |
| R3 | No trend triggers; zone change only via target coaching | [#1001](https://github.com/jonasoreland/runnerup/issues/1001) | PR: HR-drift / zone-change trigger (HR first; GPS pace is noisy) |
| R4 | One fixed string per cue; TTS only | none | Proposal: phrase variants + cue packs (text or audio from a folder) |
| R5 | Out of scope for the app | — | This repo: post-run planner |
| R6 | Out of scope for the app | — | Reuse a self-hosted tracker |

Goal: near-zero fork. If cue packs merge upstream, the coach's persona is just a folder of clips this project regenerates.

## Maintainer stance

From the threads above (all open, most for years):

- Active maintainer is gerhardol (commits through 2026-12); says he does not use the voice coach himself (#465, #1001).
- Wary of option sprawl: "RunnerUp has quite a lot of options already" (#465). Prefer a file format (cue pack) over new settings screens.
- Distrusts GPS pace for coaching (#941, #465): lead with HR and cadence triggers, smooth pace.
- Points requests at the wiki [TODO list](https://github.com/jonasoreland/runnerup/wiki/TODO-list), which already lists *multiple audio schemes*, *notification/vibrate outputs* and an *advanced audio cue editor*. Frame proposals as steps toward those.
- No maintainer has picked these up: a contributor has to bring working PRs.

Implication: start with the smallest bug-shaped PR (#941/#1110 grace setting), then open one proposal issue for cue packs + new triggers, framed against the TODO list. Order and triggers: [next-steps.md](../next-steps.md).
