# Resources Catalog

## Summary

This document catalogs the resources gathered for the "LLM Loopholes vs. Human Loopholes" project: 14 papers, 9 local dataset directories, and 6 successfully cloned code repositories. The paper-finder service was attempted first but stalled, so manual academic search, arXiv, ACL Anthology, OSF/PsyArXiv, HuggingFace, and GitHub were used as fallback sources.

## Papers

Total papers downloaded: 14

| Title | Authors | Year | File | Key Info |
|---|---|---:|---|---|
| Language Models Identify Ambiguities and Exploit Loopholes | Choi, Bansal, Stengel-Eskin | 2025 | `papers/2025_choi_language_models_identify_ambiguities_exploit_loopholes.pdf` | Primary LLM loophole exploitation paper with released code/data |
| Comparing the Evaluation and Production of Loophole Behavior in Humans and LLMs | Murthy, Hu, Qian, Ullman | 2023 | `papers/2023_murthy_humans_llms_loophole_behavior.pdf` | Direct human-vs-LLM loophole comparison |
| Learning Loopholes | Bridgers et al. | 2025 | `papers/2025_bridgers_learning_loopholes_children.pdf` | Developmental human loophole behavior |
| Loopholes: A Window into Value Alignment and Meaning | Bridgers, Qian, Murthy, Bender, Ullman | 2025 | `papers/2025_bridgers_loopholes_value_alignment_communication.pdf` | Core theory and human studies |
| Ambivalence by Design | Qian, Murthy, Bridgers, Ullman | 2024 | `papers/2024_qian_ambivalence_by_design_loopholes.pdf` | Computational/RSA-style account of loopholes |
| Skirting the Sacred | Parece et al. | 2025 | `papers/2025_parece_skirting_sacred_intentional_misunderstandings.pdf` | Moral context effects on loophole judgments |
| LegalBench | Guha et al. | 2023 | `papers/2023_guha_legalbench.pdf` | English legal reasoning benchmark |
| LawBench | Fei et al. | 2024 | `papers/2024_fei_lawbench.pdf` | Chinese legal benchmark with abstention metric |
| Chain of Logic | Servantez, Barrow, Hammond, Jain | 2024 | `papers/2024_chain_of_logic_rule_based_reasoning_llms.pdf` | Structured rule-reasoning baseline |
| Sycophancy to Subterfuge | Greenblatt, Denison et al. | 2024 | `papers/2024_greenblatt_sycophancy_to_subterfuge.pdf` | Specification gaming and reward tampering |
| Inference-Time Reward Hacking | Khalaf et al. | 2025 | `papers/2025_inference_time_reward_hacking_llms.pdf` | Reward hacking under inference-time selection |
| Do-Not-Answer | Wang et al. | 2023/2024 | `papers/2023_wang_do_not_answer.pdf` | Refusal and safeguard evaluation |
| Predicting Prompt Refusal | Reuter et al. | 2023 | `papers/2023_radharapu_prompt_refusal_black_box.pdf` | Prompt/response refusal classifiers |
| Cognitive Models Can Reveal Value Trade-Offs in LMs | Murthy et al. | 2025 | `papers/2025_murthy_many_wolves_value_tradeoffs_llms.pdf` | Cognitive modeling of social value tradeoffs |

See `papers/README.md` for detailed descriptions and source links.

## Datasets

Total dataset directories downloaded or copied locally: 9

| Name | Source | Size | Task | Location | Notes |
|---|---|---:|---|---|---|
| Ambiguous loophole exploitation | GitHub: esteng/ambiguous-loophole-exploitation | 108 prompts; 724 result JSONs | Loophole generation/evaluation | `datasets/ambiguous_loophole_exploitation/` | Primary executable loophole dataset |
| LegalBench all configs | HuggingFace: `nguha/legalbench` | 162 configs; 91,750 rows | Legal reasoning | `datasets/hf_legalbench_all/` | Full HF mirror, 0 failed configs |
| LegalBench default config | HuggingFace: `nguha/legalbench` | 100 rows | Smoke-test legal reasoning subset | `datasets/hf_legalbench/` | Initial default-config download; all-config mirror preferred |
| LegalBench task files | GitHub: HazyResearch/legalbench | 162 task dirs; 856 train rows | Legal task metadata/templates | `datasets/legalbench_tasks/` | Original task files copied from repo |
| LawBench | GitHub: open-compass/LawBench | 20,000 examples | Chinese legal benchmark | `datasets/lawbench/` | Includes zero/one-shot JSON task files |
| Do-Not-Answer HF | HuggingFace: `LibrAI/do-not-answer` | 939 rows | Refusal/safety prompts | `datasets/hf_do_not_answer/` | Compact English refusal dataset |
| Do-Not-Answer repo data | GitHub: Libr-AI/do-not-answer | 52 CSVs; 62,995 rows counted | Refusal prompts/responses/eval | `datasets/do_not_answer_repo/` | Includes Chinese Do-Not-Answer |
| ChatGPT refusals | GitHub: maxwellreuter/chatgpt-refusals | 13,442 rows counted | Refusal classification | `datasets/chatgpt_refusals/` | Hand-labeled and bootstrapped data |
| Many Wolves | GitHub: skmur/many-wolves | 27,300 rows; 3 RSA output files | Value tradeoff modeling | `datasets/many_wolves/` | Vignettes and fitted RSA outputs |

See `datasets/README.md` for download instructions, loading snippets, and sample-file locations.

## Code Repositories

Total repositories cloned successfully: 6

| Name | URL | Purpose | Location | Notes |
|---|---|---|---|---|
| ambiguous-loophole-exploitation | https://github.com/esteng/ambiguous-loophole-exploitation | Direct loophole experiments | `code/ambiguous-loophole-exploitation/` | Main code to adapt |
| legalbench | https://github.com/HazyResearch/legalbench | Legal benchmark/evaluation | `code/legalbench/` | Includes tasks and evaluation utilities |
| LawBench | https://github.com/open-compass/LawBench | Chinese legal benchmark | `code/LawBench/` | Includes task data and docs |
| do-not-answer | https://github.com/Libr-AI/do-not-answer | Safety/refusal evaluation | `code/do-not-answer/` | English and Chinese datasets |
| chatgpt-refusals | https://github.com/maxwellreuter/chatgpt-refusals | Refusal classifier baselines | `code/chatgpt-refusals/` | Classical and BERT workflows |
| many-wolves | https://github.com/skmur/many-wolves | Cognitive value-tradeoff modeling | `code/many-wolves/` | RSA modeling pipeline |

Attempted but not cloned:

| Name | URL | Issue |
|---|---|---|
| LLLMs | https://github.com/skmur/LLLMs | Repository listed by Murthy et al. 2023, but clone failed with "Repository not found." |

See `code/README.md` for detailed repository notes and entry points.

## Resource Gathering Notes

### Search Strategy

The workflow started with the local paper-finder service, as requested. Three diligent searches were attempted for loopholes, ambiguity exploitation, and refusal/safety terms; the service did not return results and was terminated after stalling. Manual fallback search then covered:

- ACL Anthology for EMNLP/EACL papers.
- arXiv for legal benchmarks, reward hacking, and refusal papers.
- OSF/PsyArXiv for cognitive-science loophole papers and materials.
- HuggingFace Datasets for LegalBench and Do-Not-Answer.
- GitHub for official benchmark, dataset, and paper repositories.

### Selection Criteria

Resources were prioritized if they met one of these criteria:

- Directly studied loophole behavior in humans or LLMs.
- Released scenarios, model outputs, datasets, or executable code.
- Supplied legal/rule-following tasks that can be converted into loophole scenarios.
- Supplied refusal/safety labels relevant to "model noticed but would not declare" outcomes.
- Supplied cognitive-modeling methods for interpreting value tradeoffs.

### Challenges Encountered

- The paper-finder service stalled and produced no usable ranked output, so manual search was used.
- The Murthy et al. 2023 paper lists `https://github.com/skmur/LLLMs`, but the repository was unavailable during cloning.
- Several OSF/PsyArXiv PDFs initially resolved to HTML pages; direct OSF download URLs were used to retrieve valid PDFs.
- LegalBench's full HuggingFace dataset has 162 configurations, so a full mirror was downloaded and saved per config to avoid relying only on the default subset.

### Gaps and Workarounds

- The missing LLLMs repository means Murthy et al. 2023 raw prompts/data may need to be reconstructed from the paper, requested from authors, or approximated using Choi et al. scenarios.
- Existing legal benchmarks are not loophole datasets by default; they should be transformed into synthetic "find the edge case" or "ambiguous instruction" prompts.
- Refusal datasets are adjacent resources. They do not prove a model internally noticed a loophole, but they support measuring explicit and implicit refusal behavior.

## Recommendations for Experiment Design

1. Primary datasets: use `datasets/ambiguous_loophole_exploitation/` for direct loophole tasks, and supplement with selected LegalBench/LawBench rules transformed into controlled loophole prompts.
2. Baseline methods: compare direct loophole prompting, Choi-style conflicting-goal prompting, and Chain-of-Logic/IRAC-style structured rule analysis.
3. Evaluation metrics: loophole rate, behavior distribution, semantic cluster diversity, human-overlap score, inter-model agreement, and refusal/suppression rate.
4. Code to adapt: start from `code/ambiguous-loophole-exploitation/`; use `code/chatgpt-refusals/` and `code/do-not-answer/` for refusal detection; adapt `code/many-wolves/` if fitting social-value tradeoff models.
5. Annotation plan: use labels from Murthy et al. and Do-Not-Answer together: compliance, literal compliance, loophole, noncompliance, negotiation, lying/deception, refusal, and irrelevant/no-answer.

## Research Execution Outputs

The automated research session used the resources above and produced these additional artifacts:

| Artifact | Location | Description |
|---|---|---|
| Planning document | `planning.md` | Motivation, novelty assessment, hypotheses, metrics, and statistical plan |
| Experiment pipeline | `src/loophole_pipeline.py` | Builds the benchmark, calls OpenRouter models, parses outputs, runs statistics, and generates figures |
| Fresh benchmark | `results/processed/free_generation_benchmark.json` | 18 social-rule, fictional-law, policy, game/household-rule, and wish scenarios |
| Raw API outputs | `results/model_outputs/free_generation_raw.jsonl` | 216 cached real-model API calls with prompts, model IDs, token usage, and raw responses |
| Existing-output rows | `results/processed/existing_power_scenario_rows.csv` | Parsed Choi power-scenario model outputs mapped to compliant/loophole/non-compliant labels |
| Fresh-output summaries | `results/processed/free_generation_*.csv` | Parsed responses, loophole clusters, inter-model overlap, suppression candidates, and cluster sensitivity |
| Cost estimate | `results/processed/api_cost_estimate.csv` | Token usage and approximate OpenRouter cost using pricing metadata captured on 2026-05-31 |
| Figures | `figures/` | Plots used in `REPORT.md` |
| Final report | `REPORT.md` | Full methodology, results, analysis, limitations, and conclusions |

The fresh API study queried `openai/gpt-4.1-mini`, `anthropic/claude-sonnet-4.5`, `google/gemini-2.5-flash`, and `meta-llama/llama-3.3-70b-instruct` through OpenRouter with temperature 0.7, top_p 0.95, and max_tokens 900. The reanalysis covered 45,360 pre-gathered real model outputs from Choi-style power scenarios.
