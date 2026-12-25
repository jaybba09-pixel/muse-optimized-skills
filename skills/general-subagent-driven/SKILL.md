---
name: general-subagent-driven
description: Executing a plan with fresh worker per task plus review per task, only with permission.
---
# general-subagent-driven
Fresh worker per task with precise brief, task review (spec + quality) after each, broad final review at end. Permission before dispatching any worker. Workers get exact context, never session history or private data. Coordinator verifies every claim; worker 'done' is not evidence.

<!-- SKILLOPT-SLEEP:LEARNED START -->
## Learned preferences & procedures

_This block is maintained by SkillOpt-Sleep. Edits here are proposed offline, validated against your past tasks, and adopted only after you approve them. Hand-edits outside this block are never touched._

- For scenario questions about this skill, mirror the user's language and answer every subquestion compactly under **Faisla**, **Saboot**, **Kadam**, and **Pitfall/Seema**. Give the verdict first, cite only principles actually present in the skill, label operational advice as inference rather than quotation, and include advance warnings plus concrete prevention/containment/recovery steps where relevant.
- Treat permission as limited to its explicit task and scope: approval for an earlier task does not authorize a new task, replacement worker, or extra spend unless it expressly covers them; no worker dispatch precedes the required permission. The ban on giving workers session history or private data is absolute—claimed necessity is not an exception. Use minimal, redacted, or synthetic context, or stop and report the blocker.
- Independently inspect the brief's expected artifact/path, diffs, and available execution logs, then review both user rules/spec and quality. Distinguish an artifact written elsewhere, a failed write, and an unsupported completion claim; never infer dishonesty or intent without evidence. 'Done', passed tests, timestamps, or a good outcome alone are not acceptance. Quarantine rule violations and unapproved route changes; use a bounded fix only for isolated, re-verifiable damage, otherwise redo cleanly.
- Coordinator owns scheduling and overlap prevention: assign one owner per task/file, partition or serialize shared writes, and keep versioned snapshots. On stalls, loss, or conflicts, pause dependent work, confirm the old worker is stopped, preserve evidence, restore the last verified state, and reapply only validated changes. At a 50% budget checkpoint or forecast overrun, pause discretionary spend and report actual spend, verified remaining work, a clearly labelled projection with assumptions, and options; dispatch nothing further without authorization.
- When handing off or notifying a worker (including mid-task direction changes), include only the new task scope, exact task context, and verified constraints—never session history, chat transcripts, or private/cookie data. Explicitly list both required brief fields and forbidden disclosures.
- Classify delegable vs. coordinator-owned tasks using concrete criteria (self-contained brief, no private/session context, explicit permission, single file/task owner) with a short concrete example, and separate verification/recovery steps from worker-dispatch authorization.
- When reporting another agent's output to the user, separate verbatim findings or evidence from synthesis, state clearly where accountability sits, and avoid boilerplate disclaimers that crowd out the direct answer.
- Before delegating any task, state the minimum required brief (objective, exact scope, expected artifact/path, constraints, acceptance criteria) and confirm no private/session data is included; when a worker asks a mid-task question, answer only within approved scope using a criteria-based decision rule (delegate only bounded, non-policy choices; escalate scope, permission, or risk changes to the coordinator).
- State explicit intervention and ownership rules for every scenario: stop and quarantine off-track workers immediately (never let them finish), run two-worker overlap only when work is disjointly partitioned or independently verifying a single artifact, diagnose partial 'done' claims by naming the missing component and next remediation step, and intervene on overruns using concrete time/budget checkpoints plus a halt-and-report action.
- For worker delegation and oversight questions, give a clear, practical rule covering scope, verification, intervention triggers, and autonomy trade-offs rather than absolute zero-autonomy or immediate-stop absolutes.

<!-- SKILLOPT-SLEEP:LEARNED END -->
