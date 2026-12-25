# stride-coach: requirements

Related: [`decisions.md`](decisions.md), [`RISKS.md`](RISKS.md), [`next-steps.md`](next-steps.md).

Requirement IDs are stable: never reused or renumbered; one no longer wanted is withdrawn in place. Each states its acceptance criterion and what enforces it: a check, CI job, rehearsal, review, or an upstream RunnerUp change. Priority is Must, Should or Could. This document holds no status: progress is in GitHub issues, the code and its checks.

## 1. Summary

A self-hosted running coach built around [RunnerUp](https://github.com/jonasoreland/runnerup), the free Android run tracker. After each run it updates a training load model and proposes the next week's plan for a human to approve. During runs, RunnerUp speaks timely, varied cues in a recognisable coach's voice, from a cue pack this project generates. No proprietary service is required, and no network is needed on the trail.

## 2. Context and need

LifeBEAM Vi (heart-rate earbuds with a voice coach, now defunct) showed what a coach in the ear can be. Two things made it work: **live nudges** that reacted to the runner's body in the moment, and a **personality** that made them fun to hear. Its weakness was **adaptability**: it did not plan or adjust training for a runner with a serious goal, such as a trail marathon.

Today the pieces are split across closed apps: structured audio workouts (Nike Run Club), adaptive plans (Runna), tracking and history (Strava). No free or self-hosted app covers them together.

RunnerUp already has the live half's foundation: a trigger → feedback pipeline that speaks metrics, events, and "speed up / slow down" when heart rate or pace leaves a target range (`app/src/main/org/runnerup/workout/`; cue grammar in `Documentation/workout.txt`). What it lacks: timely target feedback, one-off and trend cues, and any variety or voice beyond fixed text-to-speech strings. Its open issues ask for the same things ([#941](https://github.com/jonasoreland/runnerup/issues/941), [#1110](https://github.com/jonasoreland/runnerup/issues/1110), [#1116](https://github.com/jonasoreland/runnerup/issues/1116), [#1252](https://github.com/jonasoreland/runnerup/issues/1252), [#1001](https://github.com/jonasoreland/runnerup/issues/1001)).

**Desired outcome:** a runner training for a goal race follows a weekly plan that adapts to what they actually ran, and hears coaching during the run that is timely, varied and in a voice they like, all on software they run themselves.

**Measured by:** plan adherence per training block, and the goal race completed; the adherence level that gates Phase 2 is in [`next-steps.md`](next-steps.md). A block is four consecutive approved weeks. Adherence counting: each session of the latest approved version of each week counts once in the denominator. A mid-week revision replaces only sessions whose day has not yet passed, so it never erases a past miss; a session the runner removes before its day does not count. A session is run when a synced activity on its day reaches at least 75% of its planned duration; a shorter one counts as half. Rest days count in neither. The goal race counts as completed when a synced activity on the goal's race date covers at least 90% of its distance (GPS under-reads on trails), or when the runner marks it completed for an activity that never synced.

**Where each part lives** (why: [decisions.md](decisions.md#upstream-first--decided-2026-12-16)):

| Part | Home |
|---|---|
| Live cues, triggers, cue-pack playback | RunnerUp, through upstream pull requests |
| Cue-pack generation, load model, plan proposal | This repository, a service on a self-hosted server |
| Activity history and metrics display | An existing self-hosted tracker (OQ-1) |

**Phases** (gates: [`next-steps.md`](next-steps.md)):

- **Phase 0:** run with RunnerUp as it is, to establish the habit before building (RISK-1), and settle the heart-rate source (OQ-7) by test.
- **Phase 1:** post-run coach: §3.1 and §3.2.
- **Phase 2:** live coach: §3.3 and §3.4.

**Not in scope:** a phone app or a fork of RunnerUp; an LLM in the live path; nutrition, sleep or injury diagnosis; social features, challenges and gamification; multi-user accounts; iOS.

## 3. Requirements

### 3.1 History and load (`LOAD`, phase 1)

| ID | Requirement | Priority | Acceptance criterion | Enforced by |
|---|---|---|---|---|
| FR-LOAD-01 | Completed activities shall reach the coach from RunnerUp without manual export, through the history tracker or RunnerUp's own sync. | Must | An activity recorded in RunnerUp appears in the coach's input within one hour of the phone syncing. | Acceptance by hand |
| FR-LOAD-02 | The coach shall read activities from the history tracker and keep no second activity store of its own beyond a derived cache it can rebuild. | Must | Deleting the coach's data and rerunning rebuilds identical load figures. | Test |
| FR-LOAD-03 | Training load shall be computed by deterministic code from heart rate. Per-activity load is Banister TRIMP: the sum over each minute of minutes × HRr × 0.64 × e^(1.92 × HRr), where HRr = (HR − rest HR) ÷ (max HR − rest HR), from the runner's configured resting and maximum heart rate. Daily load is the sum of that day's activities, a day with none counts 0. CTL and ATL are exponentially weighted averages of daily load with time constants of 42 and 7 days, both starting at 0 on the first day of history; TSB for a day is the previous day's CTL − ATL. Time in each heart-rate zone is also reported. Missing heart rate: FR-LOAD-06. | Must | Given a fixture set of activities, the figures match hand-computed values. | Unit tests |
| FR-LOAD-04 | Load shall not depend on GPS pace, which is unreliable on trails and under tree cover. | Must | An activity with no GPS track but a heart-rate stream yields a load. | Unit test |
| FR-LOAD-05 | Heart-rate zones shall come from the runner's configured thresholds, not age formulas. | Should | Changing the threshold changes zone times on recompute. | Unit test |
| FR-LOAD-06 | An activity with no heart-rate stream shall still yield a load, from its duration and the runner's perceived effort on the 0–10 CR-10 scale, marked lower confidence. The rating stands in for heart-rate reserve: HRr = rating ÷ 10, held for the whole duration, in FR-LOAD-03's TRIMP formula, so both loads share one unit. | Must | An activity of 60 min with no heart rate and a rating of 5 yields 60 × 0.5 × 0.64 × e^(0.96) ≈ 50.1, flagged low confidence. | Unit test |
| FR-LOAD-07 | Weekly elevation gain and loss shall be computed alongside load, from barometric altitude where recorded and GPS otherwise. Heart-rate load under-counts descents, which drive muscle damage on trails. | Must | A fixture week with known climbs yields the hand-computed gain and loss. | Unit tests |
| FR-LOAD-08 | The coach shall prompt the runner to refresh their heart-rate thresholds by a field test 8 weeks after they were last set, or at once when an activity records heart rate above the configured maximum for at least 60 consecutive seconds, which shows the maximum, and the zones derived from it, are out of date. | Should | With thresholds unchanged for 8 weeks, the next proposal carries the prompt; a fixture activity 60 s above the configured maximum triggers it early; one with a 30 s spike does not. | Tests |

### 3.2 Planning (`PLAN`, phase 1)

| ID | Requirement | Priority | Acceptance criterion | Enforced by |
|---|---|---|---|---|
| FR-PLAN-01 | The runner shall declare a goal: race date, distance, elevation gain, and the weekdays available to run. | Must | A goal file is read and validated; an invalid one is refused with the field named. | Test |
| FR-PLAN-02 | Weekly, an LLM shall propose the next seven days of sessions, given the goal, the load figures and the last weeks' plan against what was run. Mid-week, a revision is proposed only when a session is missed or an FR-PLAN-03 limit would be breached, so approval does not become a formality. | Must | One proposal per week; a missed long run triggers a revision within one hour of sync. | Acceptance by hand |
| FR-PLAN-03 | Every proposal shall pass deterministic safety limits before a human sees it. A proposal that fails is regenerated or rejected, never shown as valid, and the rejection names the limit. Defaults, configurable in one limits file: weekly volume (planned duration) rises at most 10% over the highest of the last three weeks; the long run is at most 35% of the week's duration; at most 2 hard sessions (any time planned above the aerobic threshold zone) per week, never on consecutive days; at least 1 rest day per week; the last 2 weeks before the goal cut volume by at least 25% and then 50% from the peak week. | Must | Fixture proposals breaking each limit are rejected with the limit named. | Unit tests |
| FR-PLAN-04 | No plan shall take effect until the runner approves it; the runner may edit it first. | Must | An unapproved proposal never reaches the phone. | Test; review |
| FR-PLAN-05 | Each proposal shall state, in plain language, why it differs from the previous week (missed sessions, rising fatigue, phase of the build). | Should | A proposal after a missed long run mentions it. | Acceptance by hand |
| FR-PLAN-06 | An approved week shall reach RunnerUp as workouts it can run with its own targets and cues (OQ-5). | Should | The approved sessions appear in RunnerUp's workout list. | Acceptance by hand |
| FR-PLAN-07 | Plans shall progress weekly vertical gain (FR-LOAD-07) toward the goal's elevation. Default limit, in FR-PLAN-03's limits file: weekly planned gain rises at most 10% over the highest of the last three weeks. The limits file is validated on load: each limit a non-negative number, or the file is refused with the field named. | Should | A fixture proposal raising vertical beyond the limit is rejected with the limit named; a limits file with a negative value is refused. | Unit tests |
| FR-PLAN-08 | Each synced run shall get a debrief of one paragraph, at most 80 words: what was planned, what was run, and one thing that stood out (a limit approached, heart-rate drift within the run, duration or vertical against plan; never GPS pace). Figures come from code (FR-LOAD-03); the LLM only writes the paragraph, through the configured endpoint (NFR-PLAN-01). All debriefs since the previous proposal are shown above the next one, oldest first. | Could | Two synced runs in a week produce two paragraphs of 80 words or fewer, each naming its planned and actual session and one observation, displayed above the next proposal. | Test (length, fields, order); acceptance by hand |
| NFR-PLAN-01 | Activity and health data shall leave the self-hosted server only to the configured LLM endpoint, and the endpoint may be a local model (OQ-2). | Must | With a local endpoint configured, the service makes no outbound connection during planning. | Test; review |

### 3.3 Live coaching (`LIVE`, phase 2, delivered in RunnerUp)

| ID | Requirement | Priority | Acceptance criterion | Enforced by |
|---|---|---|---|---|
| FR-LIVE-01 | Leaving the target heart-rate range shall be cued within the grace period the runner sets, in every workout type. | Must | With grace set to 10 s, a cue follows within 10 s of leaving the range, in each of a basic, an interval and an advanced workout. | Upstream PR for #941, #1110; acceptance by hand |
| FR-LIVE-02 | The runner shall be able to set one-off cues at chosen times or distances, including halfway. | Should | A cue set at halfway fires once, at halfway. | Upstream PR for #1116, #1252; acceptance by hand |
| FR-LIVE-03 | Trend cues shall fire on heart-rate drift at steady effort and on a change of heart-rate zone. | Should | Replaying a recorded run with drift produces the drift cue. | Upstream PR for #1001; acceptance by hand |
| FR-LIVE-04 | A cadence cue shall fire when cadence leaves a target range, where the phone or a sensor reports cadence. | Could | With a target set, a low-cadence stretch is cued. | Upstream PR; acceptance by hand |
| FR-LIVE-05 | Grade-aware cues shall fire when heart rate is high on a sustained climb, where barometric altitude is available. | Could | Replaying a recorded climb with high heart rate produces the climb cue. | Upstream PR; acceptance by hand |
| FR-LIVE-06 | The runner shall be able to ask for a status cue on demand, with the screen locked, speaking distance, time, heart rate, and position against the workout target. The trigger is one that music playback does not use, such as a headset button long press, so it never takes volume control away from music (NFR-LIVE-03). | Could | With the screen locked and music playing, one long press plays a cue naming all four, and the music volume keys still change the volume. | Upstream PR (related: #1026); acceptance by hand |
| NFR-LIVE-01 | Live cues shall need no network and no LLM during the run. | Must | A full workout in airplane mode plays every cue. | Acceptance by hand; [decision](decisions.md#no-llm-live--decided-2026-12-16) |
| NFR-LIVE-02 | Cues shall not nag: the same cue shall not repeat sooner than its configured interval, and higher-priority cues pre-empt lower ones. | Must | Holding out of range for 5 minutes yields cues at the set interval, not continuously. | Upstream RunnerUp behaviour; acceptance by hand |
| NFR-LIVE-03 | Cues, spoken or clips, shall duck music while they play and restore it after, and stay audible at the runner's usual music volume. | Must | With music playing, for one spoken cue and one clip cue: the music volume drops while the cue plays and returns to its level within 1 s after; every cue in a full workout is heard. | Upstream PR (related: #1208); acceptance by hand |

### 3.4 Voice (`VOICE`, phase 2)

| ID | Requirement | Priority | Acceptance criterion | Enforced by |
|---|---|---|---|---|
| FR-VOICE-01 | Each cue shall have several phrase variants, and the same variant shall not play twice in a row. | Must | Ten consecutive triggers of one cue never repeat a variant back to back. | Upstream PR (cue packs); acceptance by hand |
| FR-VOICE-02 | RunnerUp shall load a cue pack, a folder of phrase text or audio clips per cue, and fall back to its built-in speech for any cue the pack lacks. Variants may be keyed by session type (easy, long, intervals, recovery) and run phase, in the pack format rather than new settings. Session type comes from metadata in the workout file (FR-PLAN-06); a workout without it matches phase and generic variants only. Phases: start (first 5 min), end (the last km of a distance target or the last 5 min of a time target; none on an open run), first interval, interval, final interval; where they overlap on a short run, an interval phase wins over start or end. Matching order: session type and phase, then phase only, then session type only, then the cue's generic variants, then built-in speech. | Must | Removing one cue's clips from a pack plays the built-in phrase for that cue only. With session+phase, phase-only, session-only and generic variants present, each is chosen in that order as the more specific ones are removed; a workout with no session type never plays a session-keyed variant. | Upstream PR (cue packs); acceptance by hand |
| FR-VOICE-03 | This project shall generate a cue pack from a persona description: an LLM writes the variants per cue, offline, and a local text-to-speech engine renders them (OQ-3). | Must | A run of the generator yields a pack RunnerUp loads. | Test (pack format); acceptance by hand |
| FR-VOICE-04 | Generated phrases shall be checked before a pack is published: a rendered clip at most 5 s long (measured on the rendered audio file), the cue's meaning kept (a "slow down" variant never urges speed), and no medical claims. | Must | Fixture phrases breaking each rule are rejected. | Unit tests; review of each new persona |
| FR-VOICE-05 | A new pack shall reach the phone without copying files by hand (OQ-4). | Should | A regenerated pack is in use on the next run. | Acceptance by hand |
| FR-VOICE-06 | Structured sessions shall be narrated: warmup and cooldown starts, and each interval announced as n of m. Numbers are composed from number clips in the pack (1 to 20, same voice), so narration never switches voice; past 20, or with no number clips, the whole announcement uses built-in speech. | Should | An interval workout of 6 intervals announces the warmup start, "1 of 6" through "6 of 6", and the cooldown start, all in the pack's voice. | Upstream PR; acceptance by hand |
| NFR-VOICE-01 | A cue pack shall carry a manifest with a schema version and locale, the format published upstream with the loader. RunnerUp shall use built-in speech for every cue of a pack whose major version it does not know. | Must | A pack with an unknown major version plays built-in speech for every cue. | Upstream PR (cue packs); test (pack format) |

### 3.5 Repository and operation (`OPS`)

| ID | Requirement | Priority | Acceptance criterion | Enforced by |
|---|---|---|---|---|
| NFR-OPS-01 | The service shall run unattended on a self-hosted server and report a failed or missed run. | Must | A forced failure raises an alert; so does a skipped scheduled run. | Rehearsal |
| NFR-OPS-02 | Deployment specifics (hosts, endpoints, credentials) shall arrive through configuration, never from the repository. | Must | The repository names no host or credential. | Review; CI secret scan |
| NFR-OPS-03 | The derived cache and all runner-entered state shall live on the self-hosted server. Backups include all runner-entered state: the goal, approved plans, resting and maximum heart rate, thresholds with the date each was set, the limits file, effort ratings (FR-LOAD-06) and manual race-completion marks. The cache is rebuilt, not backed up (FR-LOAD-02); activities are backed up by the history tracker. | Should | The backup holds every item listed and no cache files; after restoring from it, load figures rebuild identical to before and FR-LOAD-08's 8-week clock is unchanged. | Rehearsal |
| NFR-SEC-01 | No secret shall be committed. | Must | The secret scan passes on every pushed commit. | CI; pre-push hook |
| NFR-LIC-01 | No RunnerUp (GPL-3.0) code shall be copied into this MIT repository; the two meet only through files: activities, workouts and cue packs. | Must | No RunnerUp source under this tree. | Review; [decision](decisions.md#licence-split--decided-2026-12-16) |

## 4. Open questions

| ID | Resolution |
|---|---|
| OQ-1 | Open: history tracker. Endurain (self-hosted server; RunnerUp has a built-in sync to it, which cannot log in to Endurain v0.21 or later until RunnerUp supports its PKCE login), FitTrackee (self-hosted server with an API; no RunnerUp sync, so activities need RunnerUp's file or WebDAV export and an import step), or GoldenCheetah (desktop, richer models, no server). Decides FR-LOAD-01 and FR-LOAD-02. |
| OQ-2 | Open: LLM endpoint for FR-PLAN-02 and FR-VOICE-03, local or hosted, given NFR-PLAN-01. |
| OQ-3 | Open: text-to-speech engine for rendering clips (local, licence compatible with distributing packs). |
| OQ-4 | Open: how packs and plans reach the phone (a synced folder, or RunnerUp's sync). |
| OQ-5 | Open: whether RunnerUp can import workouts from a file, or FR-PLAN-06 needs an upstream change. |
| OQ-6 | Open: whether RunnerUp's maintainers accept cue packs (FR-VOICE-01, FR-VOICE-02). If not, see RISK-2. |
| OQ-7 | Open: heart-rate source during runs: a smartwatch streaming to RunnerUp, a chest strap, or both. Decides whether FR-LOAD-03 and FR-LIVE-01 need hardware the runner does not yet use. Settled by one test run: does heart rate appear in the recorded activity? |
