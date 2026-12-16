# Decisions

## No LLM live — decided 2026-12-16

Live cues are deterministic RunnerUp triggers playing pre-rendered clips; the LLM runs only offline (phrase generation) and post-run (planning). Rejected: an LLM generating cues during the run. Trail runs are often offline, a cue must be immediate, battery matters, and a rules engine is testable. **Revisit if** an on-device model runs a whole workout offline within the phone's battery budget.

## Upstream first — decided 2026-12-16

Phone-side changes go to RunnerUp as pull requests; this repository holds only what does not belong in the app (cue-pack generation, load model, planning). Rejected: forking RunnerUp, which must then be maintained forever; writing a new tracker app, which rebuilds what RunnerUp has. With cue packs upstream, the coach's persona is just a folder of files.

Maintainer stance, read from the issue threads on 2026-12-16 (#465, #941, #1001, #1110, #1116, #1252):

- One active maintainer, who says he does not use the voice coach himself.
- Wary of option sprawl ("RunnerUp has quite a lot of options already", #465): so cue packs are a file format, not a settings screen.
- Distrusts GPS pace for coaching (#941): so live triggers and the load model lead with heart rate.
- Points requests at the wiki TODO list, which already names multiple audio schemes and an advanced audio cue editor: so proposals are framed as steps toward those.
- None of these issues has been picked up in years: a contributor has to bring working pull requests, smallest first.

**Revisit if** the maintainers decline cue packs (RISK-2).

## Heart rate over pace for live cues — decided 2026-12-16

Pace-based trend cues (pace fade in the final km) are left out. GPS pace is unreliable on trails and under tree cover, and RunnerUp's maintainer distrusts it for coaching (#941). **Revisit if** road races become a goal.

## Human approves the plan — decided 2026-12-16

The LLM proposes; deterministic limits screen the proposal; the runner approves. Load figures are computed in code. Rejected: auto-applying LLM plans. A bad plan costs an injury, and LLM arithmetic is unreliable. **Revisit if** the limits catch every bad proposal over a full training block and approval becomes a formality.

## Reuse a history tracker — decided 2026-12-16

Activity history and its display come from an existing self-hosted tracker (BRD OQ-1). Rejected: building history and charts here, a solved problem and scope creep.

## Licence split — decided 2026-12-16

This repository is MIT; code contributed to RunnerUp is GPL-3.0 under that project. They meet only through files (activities, workouts, cue packs), so no GPL code is linked here. **Revisit if** this project ever needs to ship RunnerUp code.

## Records layout — decided 2026-12-16

Requirements in `BRD.md` as an ID register, each with its acceptance criterion and what enforces it; rationale here; risks in `RISKS.md`; deferred work and phase gates in `next-steps.md`; work that could start today in GitHub issues. The BRD holds no status, dates or revision history. Rejected: a BRD carrying document control, status columns and a revision log, which drew most review findings elsewhere as it drifted from the code and git. Rejected: risks and deferred work as issues only, not yet shown to reduce drift. **Revisit if** a record keeps two homes despite this layout.
