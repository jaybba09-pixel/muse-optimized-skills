# Evaluation results (2026-12-23)

Teacher: Gemini 4 Neon. Student: auto:smartest (routed model counted where records allowed).
Gate: deterministic; held-out improvement required, regressions block adoption.

| Skill | Questions | Baseline | Candidate | Improved / Same / Regressed | Verdict |
|---|---|---|---|---|---|
| general-systematic-debugging | 16 | 0.285 | 0.375 | 5 / 1 / 0 | ACCEPT, adopted |
| general-requesting-review | 32 | 0.250 | 0.323 | 8 / 4 / 0 | ACCEPT, adopted |
| general-brainstorming | 16 | 0.111 | 0.111 | — | REJECT, not shipped |
| general-executing-plans | 16 | 0.333 | 0.264 | 1 / 2 / 3 | REJECT, not shipped |
| general-verification | 16 | 0.347 | 0.174 | 0 / 0 / 6 | REJECT, not shipped |
| general-finishing-work | 32 | 0.236 | 0.226 | 4 / 2 / 6 | REJECT, not shipped |
| general-receiving-feedback | 32 | 0.271 | 0.274 | 3 / 5 / 4 | REJECT, not shipped |

| general-dispatching-parallel | 32 | 0.316 | 0.333 | 6 / 1 / 5 | REJECT, not shipped |

| general-subagent-driven | 32 | 0.333 | 0.392 | 10 / 1 / 1 | REJECT (gain below forgiveness threshold), not shipped |
| general-criteria-first | 32 | 0.236 | 0.243 | 5 / 1 / 6 | REJECT, not shipped |





| general-diagnosing | 32 | 0.260 | 0.410 | 10 / 0 / 2 | REJECT, not shipped |
| general-isolated-workspace | 32 | 0.344 | 0.406 | 9 / 3 / 0 | ACCEPT, adopted |
| general-writing-skills | 32 | 0.306 | 0.267 | 4 / 2 / 6 | REJECT, not shipped |
| general-agent-reach | 32 | 0.052 | 0.153 | 7 / 4 / 1 | ACCEPT, adopted |
| general-custom-connector-setup | 32 | 0.264 | 0.146 | 0 / 2 / 10 | REJECT, not shipped |

| general-using-superpowers | 32 | 0.201 | 0.264 | 9 / 0 / 3 | REJECT, not shipped |

## 2026-12-24 afternoon runs (24 questions: 12 train / 12 held-out)

Teacher: Gemini 4 Neon. Student: Qwen 3.8 Max (routed model counted on every run).
Gate: deterministic; held-out improvement required, one regression forgiven only on gain ≥ 0.10, two or more always block.

| Skill | Questions | Baseline | Candidate | Improved / Same / Regressed | Verdict |
|---|---|---|---|---|---|
| general-verification | 24 | 0.205 | 0.149 | 3 / 1 / 8 | REJECT, not shipped |
| general-receiving-feedback (full edit bundle) | 24 | 0.240 | 0.198 | 5 / 0 / 7 | REJECT, not shipped |
| general-finishing-work | 24 | 0.267 | 0.233 | 8 / 0 / 4 | REJECT, not shipped |
| general-dispatching-parallel | 24 | 0.215 | 0.267 | 6 / 1 / 5 | REJECT, not shipped |
| general-subagent-driven | 24 | 0.354 | 0.281 | 3 / 0 / 9 | REJECT, not shipped |

### Follow-up: selected edits tested alone

Two improvements from the rejected receiving-feedback bundle were tested on their own
(new rules apply going forward unless retroactive edits are explicitly requested, with an
explicit stop cap after repeated failures; and failure reports lead with the concrete next
step and explicit non-claims, correcting false premises with fresh evidence):

| Test | Baseline | Candidate | Improved / Same / Regressed | Verdict |
|---|---|---|---|---|
| general-receiving-feedback, 2 selected edits, sample 1 | 0.240 | 0.410 | 8 / 2 / 2 | REJECT (two regressions) |
| general-receiving-feedback, 2 selected edits, sample 2 (fresh answers) | 0.240 | 0.472 | 9 / 2 / 1 | ACCEPT, adopted |

Average gain across both samples: +0.201. Both regressions in sample 1 and the one in
sample 2 were identity-declaration answers from the student, not content failures.

Three improvements from the rejected finishing-work bundle were also tested alone
(verdict first; failures and blockers recorded candidly; known pitfalls surfaced and
written down before closing):

| Test | Baseline | Candidate | Improved / Same / Regressed | Verdict |
|---|---|---|---|---|
| general-finishing-work, 3 selected edits | 0.146 | 0.212 | 7 / 2 / 3 | REJECT, not shipped |

Three improvements from the rejected dispatching-parallel bundle were also tested alone
(classify parallel vs sequential with shared state/dependencies/rate-limit pools;
salvage and ordering rule for partial failures; verdict first, then dependency gates):

| Test | Baseline | Candidate | Improved / Same / Regressed | Verdict |
|---|---|---|---|---|
| general-dispatching-parallel, 3 selected edits | 0.215 | 0.274 | 7 / 0 / 5 | REJECT, adopted by maintainer decision |

The three large regressions were student instability (identity declaration,
permission-asking, evasive answer), not content failures. The maintainer adopted
these three edits on 2026-12-24 knowing the gate rejection. This is a
documented exception to the gate rule.

Four improvements from the rejected subagent-driven bundle were also tested alone:

| Test | Baseline | Candidate | Improved / Same / Regressed | Verdict |
|---|---|---|---|---|
| general-subagent-driven, 4 selected edits | 0.354 | 0.170 | 1 / 1 / 10 | REJECT, not shipped |

The fixed-format edit was then dropped and the remaining three tested alone
(delegation brief boundaries; delegable-vs-coordinator-owned criteria; worker findings
reported separately from synthesis):

| Test | Baseline | Candidate | Improved / Same / Regressed | Verdict |
|---|---|---|---|---|
| general-subagent-driven, 3 selected edits | 0.354 | 0.295 | 3 / 2 / 7 | REJECT, adopted by maintainer decision |

Dropping the fixed format improved the candidate (0.170 → 0.295) but it stayed below
baseline. Three large regressions were student identity-declaration instability; the
rest were boundary-heavy answers losing strict judge keywords. The maintainer adopted
these three edits on 2026-12-24 knowing the gate rejection, judging them real lessons
the keyword judge measures poorly. Documented exception, not hidden.

Rejected skills are listed on purpose: the method only means something if failures stay visible.

## 2026-12-24 evening — criteria-first selected edits, executing-plans fresh run

- general-criteria-first, selected edits (direct answer first; concrete pass/fail
  criteria; grounded comparisons): 0.128 -> 0.569, 12 improved / 0 same /
  0 regressed, gate ACCEPT, adopted 2026-12-24. One sample, low baseline.
  Full bundle before it: 0.128 -> 0.257, gate REJECT (3 regressions).
- general-executing-plans fresh 24-question run: 0.326 -> 0.330 skill candidate
  (5/2/5), memory candidate 0.302, gate REJECT. An earlier same-day run was
  cut short by quota and is not counted as evidence.
- general-executing-plans, 3 selected edits (direct sub-question answers;
  concrete observable checkpoint/stop criteria; prerequisite- and
  dependency-grounded recommendations): 0.326 -> 0.646, 12 improved / 0 same /
  0 regressed, gate ACCEPT, adopted 2026-12-24. One sample. The binding
  short-answer edit from the rejected bundle was left out.
| general-requesting-review (second run) | 24 | 0.312 | 0.410 | 11 / 1 / 0 | ACCEPT, adopted 2026-12-24 |

## 2026-12-25 night runs (03:00 IST queue)

| Skill | Questions | Baseline | Candidate | Improved / Same / Regressed | Verdict |
|---|---|---|---|---|---|
| general-systematic-debugging | 24 | 0.472 | 0.302 | 0 / 0 / 12 | REJECT, not adopted |
| general-brainstorming | 24 | 0.385 | 0.469 | 7 / 5 / 0 | ACCEPT, adopted 2026-12-25 |
| general-diagnosing | 24 | 0.233 | 0.580 | 12 / 0 / 0 | ACCEPT, adopted 2026-12-25 |

- Systematic-debugging candidate regressed on every held-out question: a
  "compact answer, no checklist" override cut the investigation depth that is
  this skill's strength. Gate rejection was correct; the shipped skill is
  unchanged.
- Brainstorming: direct answer first, explicit criteria with one concrete
  recommendation, highest-impact clarifying question given directly. One sample.
- Diagnosing: direct verdict with one concrete first check instead of intake
  stalling, side-by-side cause table, facts/guesses/missing records separated.
  One sample against a low baseline.

## 2026-12-25 — new general questions (any Muse user, not maintainer tasks)

Question style changed: scenarios any Muse user could face, teacher instructed
to propose improvements for general users. Scores below are not directly
comparable with earlier runs on maintainer-task questions.

| Skill | Questions | Baseline | Candidate | Improved / Same / Regressed | Verdict |
|---|---|---|---|---|---|
| general-dispatching-parallel | 24 | 0.344 | 0.434 | 6 / 5 / 1 | REJECT (gain +0.090 below the 0.10 one-regression forgiveness threshold), not adopted |
| general-subagent-driven | 24 | 0.326 | 0.490 | 10 / 2 / 0 | ACCEPT (full bundle); 3 of 6 edits adopted 2026-12-25 by maintainer decision, format edit left out |
| general-agent-reach | 24 | 0.212 | 0.188 | 3 / 2 / 7 | REJECT, not adopted |

- Dispatching-parallel: verdict-first dispatch decision, minimal worker brief,
  partial-failure salvage, conflict resolution. Only one held-out question
  regressed, slightly; the gate rejection is a threshold miss, not evidence
  against the direction. One sample.
- Subagent-driven: minimum delegation brief with a criteria-based rule for
  mid-task worker questions, explicit intervention/ownership rules, practical
  autonomy trade-offs. The adopted three-edit combination was not separately
  measured; 0.490 is the full six-edit bundle. One sample.
- Agent-reach: a "keep it short, 1-2 sentences" binding edit lost again —
  seven held-out questions regressed. Gate rejection was correct.

Selected-edit tests on the same held-out sets, same day:

| Test | Baseline | Candidate | Improved / Same / Regressed | Verdict |
|---|---|---|---|---|
| general-dispatching-parallel, 5 selected edits | 0.344 | 0.590 | 10 / 0 / 2 | REJECT (2 regressions always block); both regressions were empty student answers, not content failures |
| general-agent-reach, 4 selected edits | 0.212 | 0.347 | 9 / 0 / 3 | REJECT (2+ regressions always block); all three regressions were empty student answers |

Both selected-edit candidates improved every held-out question the student
actually answered. Empty answers are known student instability; the gate
verdicts stand as recorded. The maintainer adopted both selected-edit sets on
2026-12-25 by explicit decision after the gate rejections, knowing the
numbers. One sample each.

## 2026-12-25 morning — verification and finishing-work selected edits

Full-bundle cycles that morning were gate-rejected (verification
0.233 -> 0.229; finishing-work 0.205 -> 0.240). Selected edits from those
bundles were then tested alone on the same held-out questions:

| Test | Baseline | Candidate | Improved / Same / Regressed | Verdict |
|---|---|---|---|---|
| general-verification, 2 selected edits (edits 2+5) | 0.233 | 0.375 | 10 / 2 / 0 | ACCEPT, adopted 2026-12-25 by maintainer decision |
| general-finishing-work, 4 selected edits (edits 1+2+4+7) | 0.205 | 0.479 | 11 / 1 / 0 | ACCEPT, adopted 2026-12-25 by maintainer decision |

- Verification gain +0.142: live evidence separated from proposed checks;
  smallest concrete proof distinguishing real state from stale caches or
  proxies. One sample.
- Finishing-work gain +0.274: truthful outcome label first; delivered,
  unverified and remaining work separated; one-line conclusion with 3-5
  key findings under time pressure; summaries preserve caveats and risks.
  One sample.

## 2026-12-25 afternoon — using-superpowers and writing-skills, new general questions

Cycles on new general questions (any Muse user, not maintainer tasks;
scores not directly comparable with earlier runs). Full bundles were
gate-rejected; selected edits were then tested alone on the same held-out
questions:

| Test | Baseline | Candidate | Improved / Same / Regressed | Verdict |
|---|---|---|---|---|
| general-using-superpowers, full bundle | 0.170 | 0.205 | 7 / 1 / 4 | REJECT, not adopted |
| general-writing-skills, full bundle | 0.316 | 0.337 | 4 / 2 / 6 | REJECT, not adopted |
| general-using-superpowers, 3 selected edits (edits 3+5+6) | 0.170 | 0.375 | 10 / 1 / 1 | ACCEPT, adopted 2026-12-25 by maintainer decision |
| general-writing-skills, 3 selected edits (edits 5+6+7) | 0.316 | 0.597 | 10 / 0 / 2 | REJECT (2 regressions always block), adopted 2026-12-25 by maintainer decision |

- Using-superpowers gain +0.205: pause-or-drop decision for skills found
  mid-task; check applicable skills before acting, process before
  implementation, honor explicit user opt-outs; read the current version,
  keep execution proportionate. The single regression was an empty student
  answer; every answered question improved. One sample.
- Writing-skills gain +0.281: ground skills in observed failures, new
  variant instead of overwriting; all-easy passes inconclusive, add traps,
  re-run the full suite; ablate each rule before pruning. Both regressions
  were empty student answers. Honest limit: one baseline held-out answer
  was empty (0.000 -> 0.750), about +0.063 of the gain; without it the gain
  is still about +0.22. One sample.

## 2026-12-25 afternoon — writing-plans, new general questions

Cycle on new general questions (any Muse user, not maintainer tasks).
The skill already had a high baseline (0.778, 8 of 12 held-out answers at
1.000). Full bundle gate-rejected; six selected edits (the two
answer-format constraint edits left out) were then tested alone on the
same held-out questions:

| Test | Baseline | Candidate | Improved / Same / Regressed | Verdict |
|---|---|---|---|---|
| general-writing-plans, full bundle (8 edits) | 0.778 | 0.490 | 2 / 2 / 8 | REJECT, not adopted |
| general-writing-plans, 6 selected edits (edits 2+3+4+6+7+8) | 0.778 | 0.674 | 4 / 0 / 8 | REJECT, adopted 2026-12-25 by maintainer decision |

- Selected-edit gain -0.104: the edits did not raise the measured score
  on this high baseline. One regression was an empty student answer
  (1.000 -> 0.000); removing it the candidate is still about 0.730,
  below baseline. One baseline held-out answer was empty
  (0.000 -> 0.667), so part of the improvement came from filling an
  empty answer, not from the edits. Real improvements landed on the
  weak-baseline questions (checkable-deliverable and step-size rules).
  The maintainer liked all eight proposed improvements, left out the
  two format-constraint edits, and adopted the other six knowing the
  numbers. Shipped on the high baseline and maintainer judgment, not
  on a measured gain. One sample.

## 2026-12-25 cycles, 2026-12-30 selected-edit tests — hyperframes, open-montage, reverse-engineer-anything

Cycles on new general questions (any Muse user, not maintainer tasks).
All three full bundles were gate-rejected; selected edits were then tested
alone on the same held-out questions on 2026-12-30:

| Test | Baseline | Candidate | Improved / Same / Regressed | Verdict |
|---|---|---|---|---|
| general-hyperframes, full bundle (skill / memory) | 0.233 | 0.229 / 0.267 | 4 / 2 / 6, 6 / 4 / 2 | REJECT, not adopted |
| general-open-montage, full bundle (skill / memory) | 0.486 | 0.524 / 0.448 | 6 / 2 / 4, 5 / 1 / 6 | REJECT, not adopted |
| general-reverse-engineer-anything, full bundle (skill / memory) | 0.295 | 0.292 / 0.299 | 4 / 4 / 4, 6 / 1 / 5 | REJECT, not adopted |
| general-hyperframes, 3 selected edits (edits 5+6+8) | 0.233 | 0.430 | 12 / 0 / 0 | ACCEPT, adopted 2026-12-30 by maintainer decision |
| general-open-montage, 3 selected edits (edits 1+2+3) | 0.486 | 0.757 | 10 / 0 / 2 | REJECT (2 regressions always block), adopted 2026-12-30 by maintainer decision |
| general-reverse-engineer-anything, 4 selected edits (edits 3+5+6+7) | 0.295 | 0.528 | 11 / 1 / 0 | ACCEPT, adopted 2026-12-30 by maintainer decision |

- Hyperframes gain +0.198: no usage-note/telemetry/account-linking
  disclaimers prepended, direct answer in the user's language, explicit
  constraints honored; clarifying questions and stated assumptions for
  underspecified requests; final render held for preview approval, recent
  manual edits inspected first. The HyperFrames usage-note beacon was
  never sent during evaluation. Cycle 140,349 tokens, selected-edit test
  32,496. One sample.
- Open-montage gain +0.271: user-specific caveats overridden for general
  users with a concrete default pipeline plan; concrete pipeline mapping
  with trade-offs and dubbing lip-sync limits; explicit approval before
  generated-footage substitution or spend beyond the free path, paid
  retries halted after a charged failure. Gate REJECT only because two
  regressions always block; both were small drops on perfect-score
  questions (1.000 -> 0.833, 1.000 -> 0.750), no empty answers. Adopted
  by maintainer decision knowing the rejection. Cycle 125,885 tokens,
  selected-edit test 26,799. One sample.
- Reverse-engineer-anything gain +0.233: observations/inferences/unknowns
  separated, direct answer when simpler evidence settles it; read-only
  evidence-backed inspection first, concrete version diffs, summary before
  massive files; diagnose before mutating state, check run status before
  retry; scope/constraints/non-goals before recreating an artifact. No
  original-vs-general comparison was run for this skill, by maintainer
  decision. Cycle 460,148 tokens (514-line skill), selected-edit test
  112,110. One sample.
