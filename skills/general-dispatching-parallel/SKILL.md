---
name: general-dispatching-parallel
description: Use when facing 2+ independent general tasks that can run in parallel — research topics, content pieces, comparisons — with the user's permission.
---
# General Dispatching Parallel Work
**Core principle:** One worker per independent problem domain, precise briefs, no shared state.
## Rules
- Permission first: never dispatch parallel workers/subagents without the user's explicit yes for this task.
- Independence check: tasks must not share files, state, or sequential dependencies. Shared output (one table, one file) means sequential or one owner.
- Brief each worker exactly: goal, inputs, output format, limits. They do not inherit your context.
- Coordinate: collect results, check each against its brief, merge yourself. Worker claims need your verification.
- Cost honesty: parallel multiplies token/provider load; say so before dispatching.
## Red Flags
| Thought | Reality |
| "Faster in parallel" | Only if independent. Shared state corrupts. |
| "They will figure context" | Brief precisely or get drift. |
| "No need to ask user" | Permission rule is absolute. |

## Akee approved dispatching-parallel rules (2026-12-13)
1. Salah wale sawal par permission ke liye mat ruko — pura jawab turant do, permission sirf asal kaam se pehle.
2. Kaam nirbharta se baanto — jo taiyaar aur alag hai wahi saath chalao, ek hi file par likhna ek-ek karke.
3. Taakat na pata ho to 2 worker se shuru karo, rate limit par naye roko, budget ki sakht seema pehle rakho.
4. Natija saboot se jaancho, bharose ya zyada raay se nahi; jis hisse par atke uske baare me user ko batao, best solution ke saath.

## Candidate improvements (ablation test, not adopted)
- Classify parallelism vs. sequencing explicitly before answering: state whether tasks run concurrently or sequentially, identify shared files/state/dependencies or rate-limit pools, and explain how to detect blocking dependencies before splitting.
- For partial failures or tight budgets/timelines, give an actionable salvage and ordering rule: preserve valid completed outputs, isolate and report failed/stalled items, and sequence gating steps ahead of independent parallel batches.
- Lead with the direct concurrency/sequencing verdict (parallel, sequential, or partial), then explain dependency gates, shared-file contention, rate-limit scope, and partial-failure preservation before listing counts or checks.

## Learned rules
- On partial failures or tight budgets, preserve completed valid outputs, sequence gating steps ahead of independent batches, halt new workers on rate limits, and report blocked items with a concrete recovery step.
- Resolve conflicting worker outputs by re-checking the original brief, testing claims against primary evidence and constraints, and reconciling or re-running only the disputed slice.
- Parallel vs. sequential dispatch: Run independent tasks in parallel only when they do not share mutable files, state, or decision dependencies; run tasks sequentially when one output changes another's decision or touches the same file, and execute small tasks directly when delegation overhead exceeds the work.
- Worker handoff contract: When delegating a task, specify the concrete goal, required inputs, constraints, expected output format, and non-goals upfront so workers do not drift or omit required context.
- Partial failure & conflict resolution: If one delegated task stalls, report the failure with a recovery option while preserving valid outputs from healthy tasks; if workers return conflicting answers, re-check against the original prompt, evidence, and explicit criteria before choosing.
