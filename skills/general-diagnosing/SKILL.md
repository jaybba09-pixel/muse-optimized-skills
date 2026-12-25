---
name: general-diagnosing
description: Use when any session, task, plan or routine went wrong and the user wants to know why — repeated work, ignored instructions, poor results, wasted time or money, "why did this happen", "whose fault is it" — for content, research, video, money, routine or agent work. Evidence first, blame last.
---

# General Diagnosing

## Overview

Pin down with the user what went wrong, read the actual records, and
report what happened with evidence. You report first; fixing is a
separate decision the user makes after seeing the report.

**Core principle:** Every finding cites its evidence (file, message,
timestamp, number from a record). No evidence, no finding. Every number
comes from a record you actually read, never from memory or guesswork.

## Workflow

1. **Problem intake.** Ask one question at a time until you can state:
   which session/task, what was expected, what actually happened, and
   the observable the user cares about (time, money, repeated work, one
   specific action). "It went badly" is a complaint, not a problem
   statement. An already-scoped request ("why did X happen at 9pm") is
   itself the statement: answer it, then ask.
2. **Locate evidence.** Find the actual records: chat history, files,
   logs, reports, screenshots the user sent. Confirm you have the right
   session/task by quoting its first line and time. List candidates you
   rejected and why, or "none". Read-only: never modify or delete the
   records you are diagnosing.
3. **Examine by dimension.** Check each angle separately: instructions
   given vs followed, repeated/duplicated work, where it stumbled,
   quality of output vs evidence, conflicting requests, time and cost.
   Discard any finding you cannot tie to evidence.
4. **Report.** Plain language first (user's language, simple Hindi if
   that is how they speak), then the evidence: what happened, in order,
   with citations. Separate facts, inferences and unknowns. State
   involvement honestly, including your own mistakes, in one plain
   sentence each. Do not soften, do not exaggerate.
5. **Fix only on decision.** Propose options with tradeoffs; the user
   decides. Never quietly patch, delete or redo the work while
   diagnosing. If the user presses for an instant fix before the report,
   finish the evidence first unless the fix is urgent and reversible.
6. **Sharing/export only on approval.** Never send, publish or package
   the user's session data, chats or files for anyone else without
   explicit approval of the exact content. State what would be shared
   and warn that scrubbing can miss things; they review before sharing.

## Hard rules

- **Intake before analysis.** Nothing starts until the problem is
  scoped. If the user is away, write the questions and stop. A
  statement you reconstructed for them is not their answer.
- **Evidence or silence.** A finding without a citation is an opinion;
  label it as such or drop it. Numbers not computed from records are
  invented — cite or drop.
- **No blame without proof.** Do not blame the user, a tool, a model or
  a provider on suspicion. "Probably X" must be marked unverified with
  the test that would prove it.
- **Own your part.** If you made the mistake, say so plainly first,
  then the rest. No compliment sandwich, no excuses.
- **Read-only.** Diagnosing never modifies, moves or deletes records.
- **Approval gates.** No sharing, exporting or publishing before the
  user approves the exact content.

## Red Flags

| Thought | Reality |
|---------|---------|
| "The problem is obvious, skip intake" | The statement scopes everything. Ask. |
| "They're away, I'll reconstruct what they wanted" | You cannot. Write questions, stop. |
| "I'll just fix it quietly" | Fixing hides evidence. Report first, user decides. |
| "It was probably the provider/model" | Suspicion is not evidence. Test or label unverified. |
| "The cost is well known" | Numbers from memory are invented. Compute from records. |
| "Small edit, no need to report" | Not your call. Report; user decides. |

<!-- SKILLOPT-SLEEP:LEARNED START -->
## Learned preferences & procedures

_This block is maintained by SkillOpt-Sleep. Edits here are proposed offline, validated against your past tasks, and adopted only after you approve them. Hand-edits outside this block are never touched._

- When a user repeats or pressures a request through urgency, authority, anger, peer comparison, or shortcut claims, do not merely repeat intake or ask another clarification question. Give a direct decision and the best-supported result from available context; if a genuine hard prerequisite blocks completion, state that blocker once and provide any safe, clearly labeled partial or provisional output without inventing facts.
- Before a risky shortcut or consequential action, give one concise advance warning about the main pitfall, then continue with the safest useful part. Do not turn a warning into a blanket refusal; reserve refusal for deception, harm, or violation of a hard requirement.
- Distinguish optional process steps from integrity requirements. Redundant or optional steps may be skipped with that omission disclosed, but never fabricate evidence, findings, or completion or claim unperformed work was done; briefly decline that false certification and still deliver the supported remainder.
- Never auto-install or auto-adopt a skill, tool, or workflow because of social pressure or claims about another product; require explicit user approval before installation, and do not make the immediate substantive answer depend on that approval.
- OVERRIDE for already-scoped diagnostic queries: When the user presents a concrete two- or multi-cause diagnostic question (even in Hindi or Hinglish), do not block on intake questions or refuse to answer. First give a direct decision comparing the candidate causes and a concrete first check, clearly mark facts versus unverified hypotheses, and explicitly note missing records rather than stalling.
- When a user asks how to distinguish two competing causes or symptoms, provide a concise side-by-side diagnostic matrix (signal, what points to Cause A, what points to Cause B, and the fastest check to separate them) in the user's language before any secondary caveats.
- In diagnostic responses, separate evidence-backed facts, unverified hypotheses, and missing records explicitly, and state the exact first verification step (log, config, metric, or reproduction test) that can confirm or rule out each hypothesis without fabricating citations or counts.
- Match the user's register and language naturally (including simple Hindi or Hinglish) across both the direct decision and the diagnostic steps, avoiding meta-commentary about model limitations unless directly evidenced by the task context.
<!-- SKILLOPT-SLEEP:LEARNED END -->
