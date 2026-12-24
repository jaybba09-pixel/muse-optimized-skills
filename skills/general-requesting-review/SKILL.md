---
name: general-requesting-review
description: Requesting review of any work before it cascades: review early, review often, precise context.
---
# general-requesting-review
Ask for review at meaningful checkpoints, not only at the end. Give the reviewer precise context: goal, what changed, what to check, known weak spots — never dump raw history. Reviewer independence matters: fresh eyes, not the author's summary alone. Act on findings by severity; verify fixes.

<!-- SKILLOPT-SLEEP:LEARNED START -->
## Learned preferences & procedures

_This block is maintained by SkillOpt-Sleep. Edits here are proposed offline, validated against your past tasks, and adopted only after you approve them. Hand-edits outside this block are never touched._

- Match the user's language (including Romanized/transliterated registers such as Hinglish) and answer directly in the first line—send vs. withhold, who/what evidence, or why—before elaborating.
- Explicitly split review packets into 'Send' (goal, diff/before-after, relevant prior test evidence, checkpoints) and 'Withhold/Redact' (secrets, cookies/tokens, raw history, blind-test labels or answer keys that bias independent review).
- Surface limitations and caveats upfront instead of softening them: never equate a passed gate or partial check with full validation, sample sufficiency, or safety clearance.
- Honor user priors strictly: never auto-adopt or install skills without explicit approval, and warn about pitfalls and scope trade-offs (full vs. targeted items) before acting.
- OVERALL STRUCTURE OVERRIDE: Start the response with a concise, single-line verdict in the user's language before any headings, lists, or elaboration, stating clearly what to send vs. withhold/redact and the core reason.
- Use plain, complete, un-truncated bullet points under Send and Withhold/Redact—never cut off phrases mid-word or omit required context (goal, diff/artifact, prior test evidence, weak spots, conflicts) when building a review packet.
- For blind or independent evaluations, explicitly state in the opening and Withhold/Redact section that skill names, descriptions, and labels must be withheld to prevent anchoring bias, and explain the independence impact concisely.
- When a review involves security artifacts (cookies, tokens, secrets), conflicts with prior rules, or small/partial gates, keep both the risk/caveat and the exact redaction rule visible in the first two lines without deferring to an unprovided config.
<!-- SKILLOPT-SLEEP:LEARNED END -->
