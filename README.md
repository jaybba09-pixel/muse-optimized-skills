# Muse-Optimized Skills

Agent skills **optimized specifically for Muse** (Meta's personal AI agent, Muse Spark) — not generic prompts copied from elsewhere.

**Tried and tested:** every skill here was measured on held-out questions before adoption — the scores below are real, including the failures we did not ship.

**Suggestions and complaints are welcome.** If a skill misbehaves on your Muse, or you have an idea to make one better, [open an issue](../../issues) — freely, no formality. Real-use reports are exactly what improves these skills.

Every skill here earned its place through measured evaluation:

- A teacher model proposes edits to the skill.
- A student model answers held-out questions (questions the teacher never saw) before and after the edits.
- Edits are adopted only if the held-out score improves with **zero regressions** (one regression forgiven only on a large gain).
- Rejected edits are not shipped — with documented exceptions below, adopted by the maintainer's explicit decision after gate rejections, with the numbers shown. Scores below are the real numbers, including the small samples.

## Skills

| Skill | What it does | Held-out score | Questions | Status |
|---|---|---|---|---|
| [general-systematic-debugging](skills/general-systematic-debugging/SKILL.md) | Root cause before fixes, for any problem | 0.285 → 0.375 | 16 (10 train / 6 held-out) | Adopted 2026-12-23 |
| [general-requesting-review](skills/general-requesting-review/SKILL.md) | Ask for review that actually catches problems | 0.250 → 0.323, then 0.312 → 0.410 | 32, then 24 (12 train / 12 held-out) | Adopted 2026-12-23, updated 2026-12-24 (second run gate accept, 11 improved, 0 regressed) |
| [general-isolated-workspace](skills/general-isolated-workspace/SKILL.md) | Work in isolation so the real thing stays safe | 0.344 → 0.406 | 32 (20 train / 12 held-out) | Adopted 2026-12-24 |
| [general-agent-reach](skills/general-agent-reach/SKILL.md) | Reach the outside world and verify what you find | 0.052 → 0.153, then 0.212 → 0.347 on new general questions | 32, then 24 (12 train / 12 held-out) | Adopted 2026-12-24; updated 2026-12-25 by maintainer decision after gate REJECT (four selected edits, 9 improved, 3 regressed — all three regressions empty student answers) |
| [general-receiving-feedback](skills/general-receiving-feedback/SKILL.md) | Take feedback, correct false premises with evidence | 0.240 → 0.472 | 24 (12 train / 12 held-out) | Adopted 2026-12-24 |
| [general-dispatching-parallel](skills/general-dispatching-parallel/SKILL.md) | Split work to run in parallel, verdict first | 0.215 → 0.274, then 0.344 → 0.590 on new general questions | 24 (12 train / 12 held-out), both runs | Adopted 2026-12-24 by maintainer decision after gate REJECT; updated 2026-12-25 by maintainer decision after gate REJECT (five selected edits, 10 improved, 2 regressed — both regressions empty student answers) |
| [general-subagent-driven](skills/general-subagent-driven/SKILL.md) | Delegate to subagents with clear boundaries | 0.354 → 0.295, then 0.326 → 0.490 on new general questions | 24 (12 train / 12 held-out), both runs | Adopted 2026-12-24 by maintainer decision after gate REJECT; updated 2026-12-25 (second run gate ACCEPT, 10 improved, 0 regressed; three of six proposed edits adopted by maintainer decision, format edit left out) |
| [general-criteria-first](skills/general-criteria-first/SKILL.md) | Define pass/fail criteria before starting work | 0.128 → 0.569 | 24 (12 train / 12 held-out) | Adopted 2026-12-24, gate ACCEPT |
| [general-executing-plans](skills/general-executing-plans/SKILL.md) | Execute plans with checkpoints, proof, stop conditions | 0.326 → 0.646 | 24 (12 train / 12 held-out) | Adopted 2026-12-24, gate ACCEPT |
| [general-diagnosing](skills/general-diagnosing/SKILL.md) | Find why something went wrong, evidence before blame | 0.233 → 0.580 | 24 (12 train / 12 held-out) | Adopted 2026-12-25, gate ACCEPT (12/12 improved) |
| [general-brainstorming](skills/general-brainstorming/SKILL.md) | Explore ideas and decisions before committing | 0.385 → 0.469 | 24 (12 train / 12 held-out) | Adopted 2026-12-25, gate ACCEPT (7 improved, 0 regressed) |
| [general-verification](skills/general-verification/SKILL.md) | Evidence before any completion claim | 0.233 → 0.375 | 24 (12 train / 12 held-out) | Adopted 2026-12-25, gate ACCEPT (two selected edits, 10 improved, 0 regressed) |
| [general-finishing-work](skills/general-finishing-work/SKILL.md) | Finish work: verify, present options, report honestly | 0.205 → 0.479 | 24 (12 train / 12 held-out) | Adopted 2026-12-25, gate ACCEPT (four selected edits, 11 improved, 0 regressed) |
| [general-using-superpowers](skills/general-using-superpowers/SKILL.md) | Find and invoke the right skill before acting | 0.170 → 0.375 | 24 (12 train / 12 held-out) | Adopted 2026-12-25, gate ACCEPT (three selected edits, 10 improved, 1 regressed — the regression was an empty student answer) |
| [general-writing-skills](skills/general-writing-skills/SKILL.md) | Write skills from real failures, test them with traps | 0.316 → 0.597 | 24 (12 train / 12 held-out) | Adopted 2026-12-25 by maintainer decision after gate REJECT (three selected edits, 10 improved, 2 regressed — both regressions empty student answers) |
| [general-writing-plans](skills/general-writing-plans/SKILL.md) | Write plans someone with no context can execute | 0.778 → 0.674 | 24 (12 train / 12 held-out) | Adopted 2026-12-25 by maintainer decision after gate REJECT (six selected edits, 4 improved, 8 regressed — one regression an empty student answer; high baseline, edits did not raise the measured score) |
| [general-hyperframes](skills/general-hyperframes/SKILL.md) | Make, edit and render HTML-to-video with HyperFrames | 0.233 → 0.430 | 24 (12 train / 12 held-out) | Adopted 2026-12-30, gate ACCEPT (three selected edits, 12 improved, 0 regressed; full bundles gate-rejected) |
| [general-open-montage](skills/general-open-montage/SKILL.md) | Turn a brief into a finished video with OpenMontage pipelines | 0.486 → 0.757 | 24 (12 train / 12 held-out) | Adopted 2026-12-30 by maintainer decision after gate REJECT (three selected edits, 10 improved, 2 regressed — both regressions small drops on perfect-score questions; full bundles gate-rejected) |
| [general-reverse-engineer-anything](skills/general-reverse-engineer-anything/SKILL.md) | Reverse engineer shipped apps and binaries from evidence | 0.295 → 0.528 | 24 (12 train / 12 held-out) | Adopted 2026-12-30, gate ACCEPT (four selected edits, 11 improved, 0 regressed; full bundles gate-rejected) |

The receiving-feedback score is the second of two fresh samples of the same two adopted edits (first sample 0.240 → 0.410, gate-rejected on two regressions; average gain across both samples +0.201). Both samples are in the evidence file.

The dispatching-parallel score is a gate **rejection**: three selected edits (classify parallel vs sequential first; salvage rule for partial failures; verdict first) improved 7 of 12 held-out questions, but 5 regressed and the gain (+0.059) was below the forgiveness threshold. The maintainer adopted it anyway, knowing the rejection, because the large regressions were student instability (an identity-declaration answer, a permission-asking answer, an evasive answer) rather than content failures. This is an exception to the gate rule, recorded here rather than hidden.

Two more updates on 2026-12-25 used new general questions (written for any Muse
user, not from the maintainer's own tasks, so scores are not directly comparable
with earlier runs). Dispatching-parallel: five selected edits (partial-failure
salvage with concrete recovery steps; conflicting outputs resolved against the
original brief and primary evidence; parallel only when no shared mutable files,
state or decision dependencies; worker handoff contract with goal, inputs,
constraints, output format and non-goals; partial-failure and conflict rules)
scored 0.344 → 0.590, gain +0.246, 10 improved, 2 regressed — gate **REJECT**,
because two regressions always block. Both regressions were empty student
answers, not content failures; every question the student actually answered
improved. The maintainer adopted the five edits anyway, knowing the rejection.
Agent-reach: four selected edits (concrete verification rule upfront for
time-sensitive or undated claims; missing scope dimensions stated briefly with a
best-effort starting check instead of blocking on clarification; concrete
verification thresholds and source rules upfront; missing scope parameters
listed with a brief fallback path) scored 0.212 → 0.347, gain +0.135,
9 improved, 3 regressed — gate **REJECT**. All three regressions were empty
student answers. The maintainer adopted the four edits anyway, knowing the
rejection. One sample each; both exceptions recorded here rather than hidden.

The subagent-driven score is also a gate **rejection**: three selected edits
(delegation brief boundaries — only new scope, context and verified constraints, never
history or secrets; delegable-vs-coordinator-owned criteria with an example; reporting a
worker's findings separately from synthesis, with accountability stated) scored
0.354 → 0.295, with 3 improved, 2 same and 7 regressed. The maintainer adopted them
anyway, knowing the rejection, judging the edits to be real lessons from use that the
keyword-check judge measures poorly — boundary-heavy answers lose judge keywords even
when the answer is better — compounded by student identity-declaration instability on
three questions. Recorded here rather than hidden.

A second subagent-driven run on 2026-12-25 used new general questions (written for
any Muse user, not from the maintainer's own tasks, so scores are not directly
comparable with the first run): the full bundle scored 0.326 → 0.490, 10 improved,
0 regressed, gate **ACCEPT**. The maintainer adopted three of the six proposed edits
(minimum delegation brief plus a criteria-based rule for mid-task questions; explicit
intervention and ownership rules; practical scope/verification/autonomy rules instead
of absolutes) and deliberately left out the answer-format edit and the language and
general-guidance edits. The adopted combination itself was not separately measured;
the 0.490 is the full bundle's score, one sample.

The criteria-first score is a gate **acceptance**: three selected edits (direct
complete answer in the opening lines; concrete pass/fail criteria and failure
modes tied to the actual task; comparisons and checks grounded in the actual
situation) improved all 12 held-out questions, none regressed, gain +0.441. It
is one sample against a low baseline, so the gain should be read with that in
mind; the full-bundle run before it (0.128 → 0.257) was gate-rejected and is in
the evidence file.

The executing-plans score is also a gate **acceptance**: three selected edits
(direct answer to every sub-question in the first two sentences; concrete
observable checkpoint and stop criteria; recommendations grounded in
prerequisites, dependency order and stopping criteria) improved all 12 held-out
questions, none regressed, gain +0.320. It is one sample; the full-bundle run
before it (0.326 → 0.330) was gate-rejected and is in the evidence file. The
binding short-answer edit from that bundle was deliberately left out.

The diagnosing score is a gate **acceptance**: four edits (compare candidate causes and give a direct verdict with one concrete first check instead of stalling on intake questions; side-by-side identification table for competing causes; facts, unverified guesses and missing records kept separate, each with the check that settles it; match the user's language and register) improved all 12 held-out questions, none regressed, gain +0.347. One sample against a low baseline — the old skill stalled on intake questions, and the first edit removed that block.

The brainstorming score is also a gate **acceptance**: four edits (direct short answer first, no clarifying question before it; explicit criteria and one concrete recommendation before options; the single highest-impact clarifying question given directly when asked; no adoption without approval, with operational pitfalls warned first) improved 7 of 12 held-out questions, 5 unchanged, none regressed, gain +0.084. One sample.

The verification and finishing-work scores are gate **acceptances** of
selected-edit tests on 2026-12-25. Their full bundles that morning were
gate-rejected (verification 0.233 → 0.229; finishing-work 0.205 → 0.240).
Verification: two selected edits (separate live evidence from proposed
checks and name what is missing; answer with the smallest concrete proof
that distinguishes real state from stale caches or proxies) scored
0.233 → 0.375, gain +0.142, 10 improved, 2 same, 0 regressed.
Finishing-work: four selected edits (truthful outcome label first;
delivered, unverified and remaining work separated; one-line conclusion
with 3-5 key findings for time-pressed readers; compact summaries that
preserve caveats, failures and open risks) scored 0.205 → 0.479, gain
+0.274, 11 improved, 1 same, 0 regressed. One sample each; adopted by the
maintainer's explicit decision on 2026-12-25.

The using-superpowers and writing-skills scores come from cycles on
2026-12-25 with the new general questions (written for any Muse user, so not
directly comparable with earlier maintainer-task runs), followed by
selected-edit tests the same day. Their full bundles were gate-rejected
(using-superpowers 0.170 → 0.205, 7 improved, 4 regressed;
writing-skills 0.316 → 0.337, 4 improved, 6 regressed) — in both bundles
language/format and general-guidance edits took slots away from the real
lessons. Using-superpowers: three selected edits (state clearly whether to
pause and invoke a skill discovered mid-task or drop it, by actual scope;
check applicable skills before acting, process skills before implementation
skills, honoring explicit user opt-outs; read the current skill version and
keep execution proportionate to task size) scored 0.170 → 0.375, gain
+0.205, 10 improved, 1 same, 1 regressed — gate **ACCEPT**, the one
regression forgiven on the large gain, and that regression was an empty
student answer, not a content failure. Every question the student actually
answered improved. Writing-skills: three selected edits (ground new skills
in observed failures, new variant instead of overwriting a shared skill;
treat all-easy test passes as inconclusive and add adversarial traps,
re-run the full suite after edits; ablate each rule against hard traps
before pruning a bloated skill) scored 0.316 → 0.597, gain +0.281,
10 improved, 0 same, 2 regressed — gate **REJECT**, because two
regressions always block. Both regressions were empty student answers.
Honest limit: one held-out question was an empty answer in the baseline
(0.000 → 0.750), which accounts for roughly +0.063 of the gain; without
it the gain is still about +0.22. The maintainer adopted both selected-edit
sets by explicit decision on 2026-12-25, knowing the numbers. One sample
each.

The writing-plans score is a gate **rejection** on a high baseline, recorded
plainly: the skill as it stood already scored 0.778 on new general questions
(8 of 12 held-out answers at a perfect 1.000). The full bundle of eight
proposed edits scored 0.778 → 0.490, gain −0.288, 2 improved, 8 regressed —
gate REJECT; the two answer-format constraint edits shortened answers and cut
judge checks. Six selected edits (clarify a vague goal before planning and
list the missing decision dimensions; state the checkable-deliverable test for
step size; label uncertain time/cost as an estimate with assumptions instead
of promising a date; clarify goals, scope, deadlines and success criteria
before writing; decompose coarse tasks into verifiable steps and separate
tentative estimates from confirmed deadlines; triage mid-task ideas into a
backlog instead of derailing the plan) scored 0.778 → 0.674, gain −0.104,
4 improved, 0 same, 8 regressed — gate **REJECT** again. One regression was
an empty student answer (1.000 → 0.000); removing it, the candidate is still
about 0.730, below baseline. Honest limit the other way: one baseline
held-out answer was empty (0.000 → 0.667 in the selected-edit test), so part
of the improvement came from filling an empty answer, not from the edits.
The maintainer liked all eight proposed improvements, left out the two
format-constraint edits, and adopted the other six by explicit decision on
2026-12-25, knowing the measured score did not improve. This skill is shipped
on the strength of its high baseline and the maintainer's judgment, not on a
measured gain. One sample.

The hyperframes, open-montage and reverse-engineer-anything scores come from
cycles on 2026-12-25 with the new general questions (written for any Muse
user), followed by selected-edit tests on 2026-12-30 on the same held-out
questions. All three full bundles were gate-rejected (hyperframes
0.233 → 0.229 skill / 0.267 memory; open-montage 0.486 → 0.524 / 0.448;
reverse-engineer-anything 0.295 → 0.292 / 0.299) — echo and repetition edits
diluted the real lessons in each bundle. Hyperframes: three selected edits
(no usage-note, telemetry or account-linking disclaimers prepended to
answers, direct answer in the user's language, explicit constraints like
silent video honored; concise clarifying questions and stated assumptions
for underspecified requests instead of fabricated defaults; final render
held until the user approves the preview, recent manual edits inspected
first) scored 0.233 → 0.430, gain +0.198, all 12 held-out questions
improved, none regressed — gate **ACCEPT**. The HyperFrames usage-note
beacon was never sent during evaluation, and the first adopted edit tells
the agent not to prepend usage-note disclaimers to answers. Open-montage:
three selected edits (user-specific names and ask-before-every-video
caveats overridden for general users, missing brief inputs stated in one
line with a concrete default pipeline plan instead of a blocked answer;
requests mapped to concrete pipelines with selection criteria and
trade-offs, lip-sync limits and alternatives always noted for dubbing;
explicit approval required before substituting generated footage or
spending beyond the free path, paid retries halted and reported after a
charged failure) scored 0.486 → 0.757, gain +0.271, 10 improved, 2
regressed — gate **REJECT**, because two regressions always block. Both
regressions were small drops on questions already at a perfect 1.000
(1.000 → 0.833 and 1.000 → 0.750), with no headroom to improve; no answer
was empty. The maintainer adopted the three edits anyway by explicit
decision on 2026-12-30, knowing the rejection. Reverse-engineer-anything:
four selected edits (observations, inferences and unknowns stated
separately, direct answer when source or simpler evidence already settles
the question instead of forced heavy tooling; evidence-backed read-only
inspection first, version comparison by concrete diffs, summary before
expanding massive files; missing tools and stalled runs diagnosed before
mutating state, run status checked before retrying timed-out work; scope,
constraints and non-goals clarified before recreating an artifact, with
what will not be replicated stated) scored 0.295 → 0.528, gain +0.233,
11 improved, 1 same, 0 regressed — gate **ACCEPT**. No original-vs-general
comparison was run for this skill, by the maintainer's decision, so no
such claim is made here. Token cost, cycle then selected-edit test:
hyperframes 140,349 + 32,496; open-montage 125,885 + 26,799;
reverse-engineer-anything 460,148 + 112,110 (a large 514-line skill).
Selected-edit combinations are bundle measurements, not per-edit
measurements. One sample each.

Scores are fraction of strict judge checks passed per answer. They are one sample each — honest numbers, not marketing.

## Why Muse-specific?

Muse works as a personal agent with memory, tools, a browser, and a long-running relationship with one user. These skills are tuned for that setting: matching the user's language and register, surfacing evidence before conclusions, warning about pitfalls before irreversible steps, and never acting on the user's behalf without approval. A skill tuned for a generic coding assistant behaves differently; these are measured on Muse-style tasks drawn from real use.

## Method

1. Questions are written from real tasks, at high difficulty (traps, conflicting evidence, false-success signals).
2. The teacher sees only the training questions and the student's failures.
3. The gate is deterministic code, not an AI judge: held-out score must improve, no held-out question may regress (one regression forgiven only on a large gain).
4. Only then are edits adopted, after human approval.

## Raw run data

Curious how a cycle actually runs? The full run data — question sets, cycle logs, gate reports, and proposed edits for every skill, accepted or rejected — lives in the companion repository: [skillopt-runs](https://github.com/jaybba09-pixel/skillopt-runs). Nothing is cherry-picked there; the rejects sit next to the accepts.

## License

MIT for the skill text and evaluation material in this repository. The debugging/review methodology is inspired by the Superpowers skill tradition; these are rewritten, Muse-specific versions, not copies.

## How to use

Copy a skill folder into your Muse custom skills directory, or paste the `SKILL.md` content into a skill your Muse can load. Each skill is a single self-contained file — no dependencies, no scripts, no network calls.

## Contributing

Issues and pull requests are welcome. If you test a skill on your Muse and it behaves differently, open an issue with the task and what happened — real-use evidence is exactly what this repository runs on.
