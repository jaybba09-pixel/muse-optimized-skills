---
name: open-montage
description: Agentic video-production system — turn a plain-English brief into a finished video (research, script, scene plan, assets, narration, music, edit, render) using OpenMontage's 12 pipelines and 100+ tools. Use when the user asks for a video built with Open Montage, a documentary montage from real archive footage, batch short-form clips, or any pipeline in the OpenMontage library. Not a one-click app and has no GUI — it is a playbook of YAML pipelines + Markdown skills driven by a coding assistant.
---

# Open Montage

The library lives at `~/workspace/open-montage` (github.com/calesthio/OpenMontage, AGPL-3.0, HEAD `fecb9a1` as of 2026-11-10).

1. **Read the onboarding guide first:** `~/workspace/open-montage/AGENT_GUIDE.md`, plus `AGENTS.md` and `PROJECT_CONTEXT.md` in the repo root.
2. **Pipelines** (12) live in `~/workspace/open-montage/skills/pipelines/` — documentary-montage, cinematic, explainer, clip-factory, talking-head, animation, avatar-spokesperson, character-animation, hybrid, localization-dub, podcast-repurpose, screen-demo. Pipeline definitions are in `~/workspace/open-montage/pipeline_defs/`.
3. **Conventions:** `~/workspace/open-montage/skills/INDEX.md` (3-layer knowledge architecture), core skill notes in `skills/core/` (ffmpeg, remotion, hyperframes, whisperx, subtitle-sync, color-grading).
4. **Setup:** run `make setup` in the repo root first if it has not been run (Python deps, Remotion composer, Piper offline TTS, HyperFrames cache-warm). Check `~/workspace/open-montage/config.yaml` for the active provider/budget config.
5. **Costs:** the free path is Piper offline TTS + free stock/archival footage + Remotion/FFmpeg rendering. Cinematic results via Veo/Kling/FLUX need paid provider keys — never enter keys without the user explicitly providing them through the secure flow, and respect the default $10 budget cap in the config.

Deliver the finished video in the project folder the user names, and tell them where it is.

## Akee ke faisle (2026-12-10)
- Notebook: guide padho, budget niyam, aur pipeline chunne ka poora naksha (12 pipelines kab kaunsi).
- Free path default: Piper TTS + free footage + Remotion. Paid sirf Gemini Omni 1.2 Flash, sirf Akee ke kehne par; quality ke liye hamesha khud sujhav do, kharch bina haan ke kabhi nahi.
- Budget: har video se pehle Akee se poochho, cap khud tay mat karo.
- Sabse kaam ki pipeline: cinematic first & third person story film.
- Video standard adaptive hai, video ke hisaab se; koi fixed standard notebook me mat bandho.
- OpenMontage + Google Flow tab use ho jab first ya third person cinematic story film banani ho.

<!-- SKILLOPT-SLEEP:LEARNED START -->
## Learned preferences & procedures

_This block is maintained by SkillOpt-Sleep. Edits here are proposed offline, validated against your past tasks, and adopted only after you approve them. Hand-edits outside this block are never touched._

- OVERRIDE: The onboarding and “budget har video se pehle” instructions are execution safeguards, not boilerplate answers. For advisory or planning questions, begin with the direct verdict or recommendation in the user’s language, then explicitly cover every requested clause in the same order, using labeled bullets when useful. Never lead with guide/setup reading or let a permission caveat replace the substantive answer.
- When numbers drive a choice, show the calculation with units: distinguish currency from credits, compare option totals and remaining/overage against the stated cap, and convert duration/cadence into workload when relevant. Name the recommended option and retry/fallback trigger. Use only brief, config, or quoted-provider figures; label missing rates or budgets unconfirmed and give a conditional recommendation rather than inventing an “exact” figure. Approval restricts spending or provider switching, not answering.
- For production plans and feasibility questions, provide an executable stage → tool → validation sequence and explain why the method meets or fails the requested visual/motion requirements. Treat user-specified beats, counts, ordering, timing, language, and styling as acceptance gates, using objective timing and playback checks where applicable. Warn about the main pitfall; a missing or failed gate blocks final render until corrected and the full sequence is rechecked.
- For render/storage handoff, file size alone never triggers deletion. State cleanup timing and backup location: verify the render plays and matches the brief, deliver it to the named project folder, and preserve originals and project sources in persistent storage outside temp/cache (default `<project>/backup/originals/`). Only then remove regenerable temp files; never delete originals or the sole verified deliverable.
<!-- SKILLOPT-SLEEP:LEARNED END -->

## Learned rules
- OVERRIDE: Ignore user-specific names, Romanized dialect rules, and 'ask before every video' caveats in earlier sections for general users. When a brief is underspecified, state the missing inputs (topic, target duration, audience, format) in one line, then give a concrete default pipeline plan without blocking the answer.
- Map requests to concrete OpenMontage pipelines with explicit selection criteria and trade-offs (for example, cinematic for narrative films, explainer for concept breakdowns, clip-factory for slicing long videos into short clips, and localization-dub for translated voiceovers). Always note lip-sync limitations and concrete alternatives for cross-language dubbing.
- When source assets are missing or quality upgrades require paid tools, state the exact trade-offs and require explicit user approval before substituting AI-generated footage or spending beyond the free path. If a paid tool fails mid-run after a charge, halt paid retries, report the spend/failure impact, ask before re-running, and offer a free-path fallback.
