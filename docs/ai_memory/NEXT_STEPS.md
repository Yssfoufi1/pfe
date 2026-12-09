# NEXT_STEPS — immediate actions only (updated 2026-10-23)

The **single roadmap tracker** is `docs/ROADMAP_TRACKING.md` (aligned with `roadmap_PFE_RAG_SLM_alignee_encadrant.docx`). This file only lists the next actions and must not grow into a second roadmap.
Done and verified: reorganisation (commit `9ba1cd5`); `ask` regression fixed (D19) — answer correct, smoke test 8/9 (the failure was a test regex, fixed).

## 1. Roadmap Phase 4 — batch 2 (pages 13–18), then the rest (method D20)
- **Done:** batch 1 (pages 10–12): 22/22 in retrieval, oracle and e2e (student's outputs). Offline `gold_check` passes for all 55 questions (22/42 chunks covered).
- **Task:** the student reviews the 33 new questions in `evaluation/gold/guide_questions.csv`, then runs `py -m evaluation.gold_check` and `py -m evaluation.run_coverage --mode retrieval|oracle|e2e --pages 13-18` (or smaller sets: `--pages 13`, `14`, `15-16`, `17-18`) and pastes the outputs. Then pages 2–6, then clubs/contacts (p. 19–20). Pages 7–9 (images) are covered by the structured-data checks.
- **Why:** coverage of 42 chunks, isolating retrieval / reading / prompt failures; roadmap Phase 4 requires validation before specialisation.
- **Prerequisites:** close VS Code/Chrome before long runs; Ollama running.
- **Files:** `evaluation/gold/guide_questions.csv`, `evaluation/gold_check.py`, `evaluation/run_coverage.py` (retrieval mode now says which chunks outranked the target).
- **Expected result / verify:** per-page OK/ECHEC per mode; any ECHEC is interpreted: retrieval OK + oracle ECHEC = reading problem; retrieval ECHEC + oracle OK = retrieval problem; both OK + e2e ECHEC = prompt/context problem.
- **After the batches:** ambiguous and out-of-corpus questions, no-retrieval baseline, calibration of `MIN_SCORE` (abstention), latency tuning with the gold set (TOP_K 1/2/3, context size, answer length) — e2e median 30 s (max 103 s) is too slow for interactive use.

## 2. Groundwork after supervisor answers
Provenance manifest in `documents/README.md`; obtain the official regulation; decide SLM-only vs hybrid for situation-problems before integrating `situation_pipeline.py`.

## Waiting on
Supervisor answers (Q1, Q3, Q4–Q8, Q12, Q14). Student validation of D18 (freeze Darija output) and of the hybrid approach. Optional: recreate the repo to purge history (D17).
