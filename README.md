# RubricRefine Prompts

This repository contains the full prompt templates used in RubricRefine.
Released in response to reviewer requests for reproducibility.

## Files

| File | Role | Used by |
|------|------|---------|
| `prompt_1_rubric_design_system.txt` | System prompt for the rubric-generation LLM call | Phase A (rubric generation) |
| `prompt_2_rubric_generation.txt` | User prompt template for rubric generation; `{instructions}` and `{tool_docs}` are filled per task instance | Phase A (rubric generation) |
| `prompt_3_rubric_scoring_system.txt` | System prompt for the rubric-scoring LLM call | Phase B (iterative scoring) |
| `prompt_4_evaluation.txt` | User prompt template for scoring; `{instructions}`, `{tool_docs}`, `{rubric}`, and `{code}` are filled per instance | Phase B (iterative scoring) |
| `prompt_5_generator_system.txt` | System prompt for the code-repair LLM call | Phase C (iterative repair) |

## How they fit together

RubricRefine runs three LLM phases per task turn before any execution:

1. **Phase A — Rubric generation**: the rubric-design system prompt (`prompt_1`) + rubric-generation user prompt (`prompt_2`) are sent to the verifier model. The output is a task-specific, tool-doc-conditioned checklist.

2. **Phase B — Iterative scoring**: the rubric-scoring system prompt (`prompt_3`) + evaluation user prompt (`prompt_4`, filled with the rubric from Phase A and the current candidate code) are sent to the verifier model. The output is a JSON object with per-item PASS/FAIL results and a scalar score (1–10).

3. **Phase C — Iterative repair**: if the score is below the early-stopping threshold (10), the generator system prompt (`prompt_5`) + the original conversation + a repair user message (built inline from the rubric and Phase B feedback) are sent to the generator model to produce a revised candidate. Phases B and C repeat for up to `max_rounds` iterations.

The generator and verifier can be the same model (default) or different models (cross-provider experiment).
