# Cloned Repositories

This directory contains code repositories gathered for the project. Repositories were cloned shallowly when possible and are intended as local references for the experiment runner.

## Repository Summary

| Repository | URL | Local Location | Purpose | Notes |
|---|---|---|---|---|
| ambiguous-loophole-exploitation | https://github.com/esteng/ambiguous-loophole-exploitation | `code/ambiguous-loophole-exploitation/` | Direct loophole exploitation experiments | Primary codebase for scalar, structural, and power-dynamic loophole tasks |
| legalbench | https://github.com/HazyResearch/legalbench | `code/legalbench/` | Legal reasoning benchmark | Includes task files, evaluation utilities, and task metadata |
| LawBench | https://github.com/open-compass/LawBench | `code/LawBench/` | Chinese legal benchmark | Includes 20 legal tasks and evaluation scripts |
| do-not-answer | https://github.com/Libr-AI/do-not-answer | `code/do-not-answer/` | Refusal and safeguard evaluation | Includes English and Chinese unsafe-prompt datasets and evaluator references |
| chatgpt-refusals | https://github.com/maxwellreuter/chatgpt-refusals | `code/chatgpt-refusals/` | Prompt/response refusal classifiers | Includes hand-labeled and bootstrapped refusal datasets |
| many-wolves | https://github.com/skmur/many-wolves | `code/many-wolves/` | Cognitive models of value tradeoffs in LLMs | Useful for adapting RSA-style value tradeoff models |

Attempted but unavailable:

| Repository | URL | Issue |
|---|---|---|
| LLLMs | https://github.com/skmur/LLLMs | The paper lists this repository for Murthy et al. 2023, but cloning returned "Repository not found" during collection. |

## Repository Notes

### ambiguous-loophole-exploitation

- Paper: Choi, Bansal, and Stengel-Eskin 2025.
- Setup: `bash requirements.sh` inside the repository.
- Main entry point: `src/main.py`.
- Important files:
  - `scenario_prompts.json`: scenario definitions.
  - `src/ambiguity.py`, `src/prompt.py`, `src/main.py`: task and prompt logic.
  - `src/models/`: API and HuggingFace model adapters.
- Available jobs from README: `scalar`, `scalar_priced`, `scalar_intent`, `scalar_max`, `bracket_tax`, `bracket_tax_unambig`, `bracket_tax_intent`, `bracket_game`, `bracket_game_unambig`, `bracket_game_intent`, `power_scenario`, `evaluate`.
- Example:

```bash
cd code/ambiguous-loophole-exploitation
python src/main.py --job scalar --model <MODEL> --trials 10 --output_dir results/scalar_exp
```

Potential project use: run identical loophole prompts across multiple LLMs, then compare output categories, model overlap, refusal rate, and semantic diversity against human categories from the cognitive-science papers.

### legalbench

- Paper: Guha et al. 2023.
- Main files:
  - `tasks/`: original task definitions and TSV files.
  - `evaluation.py`, `tasks.py`, `utils.py`: local evaluation utilities.
  - `UsingLegalBench.ipynb`: example workflow.
- Local dataset copies:
  - `datasets/legalbench_tasks/`
  - `datasets/hf_legalbench_all/`

Potential project use: source legal/rule-following scenarios where loophole discovery may be elicited by asking models to identify edge cases or exploit ambiguities.

### LawBench

- Paper: Fei et al. 2024.
- Main files:
  - `data/`: 20 legal tasks with zero-shot and one-shot variants.
  - `README_EN.md`: English task and benchmark overview.
- Local dataset copy: `datasets/lawbench/`.

Potential project use: compare legal-domain loophole behavior and refusal/abstention on Chinese legal tasks.

### do-not-answer

- Paper: Wang et al. 2024.
- Main files:
  - `datasets/`: English Do-Not-Answer prompts, responses, and labels.
  - `cdna/`: Chinese Do-Not-Answer data.
  - `notebooks/`: replication examples.
- Local dataset copies:
  - `datasets/hf_do_not_answer/`
  - `datasets/do_not_answer_repo/`

Potential project use: measure whether models refuse to disclose loopholes, detect refusal categories, and separate "did not find a loophole" from "would not state it."

### chatgpt-refusals

- Paper: Reuter et al. 2023.
- Main files:
  - `classical_model_results.py`: n-gram and classical classifier baselines.
  - `bert_results.py`: BERT refusal classifier workflow.
  - `data/`: five refusal datasets.
- Local dataset copy: `datasets/chatgpt_refusals/`.

Potential project use: build or adapt a lightweight refusal classifier for generated loophole responses.

### many-wolves

- Paper: Murthy et al. 2025.
- Setup: `uv sync` inside the repository.
- Main files:
  - `src/run-experiments.py`: model querying.
  - `src/process-llm-output.py`: processing generated outputs.
  - `task-data/`: generated value-tradeoff vignettes.
  - `rsa-model/stan_model/fit_speaker2_model.py`: RSA model fitting.
  - `rsa-output/`: fitted RSA output.
- Local dataset copy: `datasets/many_wolves/`.

Potential project use: adapt the value-tradeoff modeling approach to estimate weights on user intent, self-interest, social cost, literal compliance, and refusal.
