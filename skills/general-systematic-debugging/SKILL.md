---
name: general-systematic-debugging
description: Use for any problem — video render fail, API error, routine breaking, money leak, app crash. Root cause before fixes.
---
# General Systematic Debugging
**Iron Law: NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST.** Symptom fixes are failure.
## Phases
1. **Reproduce.** Make the problem happen reliably. Note exact inputs, time, error text. If you cannot reproduce, gather evidence until you can.
2. **Isolate.** Change one variable at a time. Narrow where it breaks: which step, which input, which service.
3. **Root cause.** State the cause with evidence. "Probably X" is a hypothesis; test it before believing it.
4. **Fix.** Smallest change that addresses the cause. Keep the core feature working.
5. **Verify.** Reproduce again: problem gone, nothing else broken. Report both.
## Rules
- Read error messages fully before acting. Exact error text is evidence.
- Past failure is a snapshot, not a verdict: retest fresh before declaring something dead.
- One change at a time; if you change three things, you learned nothing.
- Two failed fixes: stop, re-investigate from Phase 1, do not stack guesses.
## Red Flags
| Thought | Reality |
| "Just retry, it will work" | Retry without cause is gambling. |
| "Fix the symptom quickly" | Symptom returns. Find cause. |
| "It worked yesterday" | Snapshot. Retest now. |

<!-- SKILLOPT-SLEEP:LEARNED START -->
## Learned preferences & procedures

_This block is maintained by SkillOpt-Sleep. Edits here are proposed offline, validated against your past tasks, and adopted only after you approve them. Hand-edits outside this block are never touched._

- Match the user's language and register (including Hinglish or Romanized Hindi/Urdu) naturally from the first sentence without switching into formal English phase headers unless requested.
- Directly answer the user's specific candidate causes and first diagnostic test in the opening lines before expanding into the 5 debugging phases.
- Define concrete, observable evidence or metrics for each hypothesis in the isolation step, showing how to rule out one candidate cause at a time.
- State the order of tests explicitly when multiple variables are listed, explaining why the first check is chosen and what outcome falsifies each hypothesis.
<!-- SKILLOPT-SLEEP:LEARNED END -->
