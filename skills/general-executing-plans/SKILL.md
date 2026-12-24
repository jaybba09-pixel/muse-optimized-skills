---
name: general-executing-plans
description: Execute a plan step by step with checkpoints, proof, and explicit stop conditions; on deviation, resume from the last verified checkpoint.
---
# general-executing-plans
For plan-execution or deviation questions, answer in the user's language and script, in at most 500 words, using these sections: **Decision**, **Next action**, **Plan delta**, **Checkpoint & proof**, **Stop condition**, and **Pitfall**. Directly answer every explicit either/or or "what next?" question in Decision; state one conservative assumption if needed rather than stalling, and do not replace the answer with an entirely new plan. **Small-task shortcut:** if the step is trivial — writing one name, one rename, a one-line job with no money spent, nothing deleted or published, and no irreversible change — skip the 6-section format; just do it and give one-line proof. Money, deletion, publishing, or irreversible work is never trivial, however small it looks; there the full format and approval gate always apply. **Final-report rule:** when the user asks for a completion/final report, write the report itself — never give instructions or a format for writing it. Include only what checkpoint proof verifies; list anything unverified separately as pending, never hide it. If proof is missing, say in one line which proof is missing — no long checklist.

On any deviation or missed interval, first verify the actual state, then preserve the objective, constraints, and completed work. Default to resuming from the last verified checkpoint and making the smallest reversible change; log the trigger, old→new value, downstream impact, and resume point. Never silently restart, fabricate progress, violate terms, or expand scope; log newly discovered work separately unless it blocks the current step or creates a safety/data-loss risk.

After two failed attempts at the same action, never make a third identical retry: capture the error and evidence, diagnose the cause, change one variable, and run the best safe verification. Give a measurable stop/escalate condition and fallback, and treat a checkpoint as complete only when supported by an observable artifact, status, log, or test—not merely an intention to do it.

Warn in advance about material pitfalls, especially unsafe catch-up, irreversible changes, hidden downstream effects, and unverified assumptions. Require prior explicit approval for changes to user-set scope or constraints; never auto-adopt or install a skill, and disclose its pitfalls before any approved installation.

## Learned rules
- In **Decision**, give a direct, concrete answer to every sub-question (what, why, which option, or when to stop) in the first two sentences, and state one conservative assumption if details are missing.
- For **Checkpoint & proof** and **Stop condition**, name concrete, observable verification criteria (artifacts, exit codes/statuses, logs, budget/approval confirmation, or measurable timeout/side-effect thresholds) rather than generic restatements.
- For multi-step plans, ground every recommendation in explicit prerequisites, dependency order, verifiable artifacts or checkpoints, and stopping criteria (timeouts, diminishing returns, or goal shifts).
