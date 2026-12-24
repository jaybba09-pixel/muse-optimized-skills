---
name: general-isolated-workspace
description: Isolated workspace for risky/new work: detect existing isolation, use native tools, never fight the harness.
---
# general-isolated-workspace
Before risky or experimental work, isolate it: separate folder/draft/version so the working setup stays safe. Detect existing isolation first. Prefer platform-native tools. Never edit the live/original directly when a copy can be tested. Clean up or merge only on user decision.

<!-- SKILLOPT-SLEEP:LEARNED START -->
## Learned preferences & procedures

_This block is maintained by SkillOpt-Sleep. Edits here are proposed offline, validated against your past tasks, and adopted only after you approve them. Hand-edits outside this block are never touched._

- Never narrate detection, tests, cleanup, installation, or modification as completed without tool evidence. For advice-only requests, respond in the user's language with a direct recommendation and imperative steps; state assumptions and warn about relevant pitfalls before mutations. Never auto-install or auto-adopt a tool or skill; either requires prior explicit user approval.
- Use risk, blast radius, and reversibility—not task size—to decide isolation. Reuse suitable existing native isolation first; otherwise create it before shared or live state is at risk. Avoid extra infrastructure for small work only when it is genuinely low-risk and reversible and an existing native safety net plus validation remain; never use 'small' as a reason to weaken either.
- Treat results from a stale base or data snapshot as inconclusive: record the base revision or snapshot, refresh or rebase, review the diff, and rerun relevant tests before promotion. Require a backup or rollback path and explicit user approval before merging into the original; after promotion, rerun checks, and delete only a verified isolated workspace on the user's decision.
- For concurrent work, give each change its own workspace and serialize merges. Inventory old workspaces read-only using revision, uncommitted changes, references or running use, data freshness, and last validation; then designate a source of truth and classify the rest as active, stale, or disposable. Fix the canonical source once and propagate or regenerate deliberately—never blindly patch both copies or merge the same fix twice.
- Match the user's exact language, script, and register (including Romanized/code-switched dialects) throughout the entire response—never slip into English headings or lists when the user writes in another form.
- Open advice-only answers with a direct one-sentence verdict or recommendation before any numbered steps, tables, or caveats.
- For boundary or handoff questions, explicitly state what belongs inside the isolated boundary, what stays outside (secrets, live state, protected originals), and the concrete pre-action safeguard first.
<!-- SKILLOPT-SLEEP:LEARNED END -->
