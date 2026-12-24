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

Rejected skills are listed on purpose: the method only means something if failures stay visible.
