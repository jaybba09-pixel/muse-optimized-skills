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

| general-using-superpowers (ApiNex 'Spark' student — identity test failed 2026-12-24, rerun pending/done below) | 32 | 0.184 | 0.243 | 7 / 0 / 5 | REJECT, not shipped |

| general-diagnosing (ApiNex 'Spark' student — identity test failed 2026-12-24, rerun pending/done below) | 32 | 0.142 | 0.184 | 5 / 4 / 3 | REJECT, not shipped |

| general-isolated-workspace (ApiNex 'Spark' student — identity test failed 2026-12-24, rerun pending/done below) | 32 | 0.177 | 0.208 | 7 / 1 / 4 | REJECT, not shipped |
| general-writing-skills (ApiNex 'Spark' student — identity test failed 2026-12-24, rerun pending/done below) | 32 | 0.226 | 0.264 | 4 / 2 / 6 | REJECT, not shipped |
| general-agent-reach (ApiNex 'Spark' student — identity test failed 2026-12-24, rerun pending/done below) | 32 | 0.073 | 0.135 | 7 / 2 / 3 | REJECT, not shipped |
| general-custom-connector-setup (ApiNex 'Spark' student — identity test failed 2026-12-24, rerun pending/done below) | 32 | 0.156 | 0.243 | 7 / 0 / 5 | REJECT, not shipped |

| general-diagnosing rerun (auto:smartest student, same 32 questions) | 32 | 0.260 | 0.410 | 10 / 0 / 2 | REJECT, not shipped |

Rejected skills are listed on purpose: the method only means something if failures stay visible.
Note (2026-12-24): the ApiNex `free/muse-spark-1.3` student failed an identity test against meta.ai (evaded identity, once called itself Nemotron, knew nothing about Spark 1.3). Those 6 cycles are kept for honesty but do not count as Muse-student evidence; each is being rerun with the auto:smartest student.
