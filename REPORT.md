# LLM Loopholes vs. Human Loopholes

## 1. Executive Summary

This study tested whether LLMs identify loopholes in laws, rules, policies, and wishes in ways that overlap with human-authored loophole interpretations, whether different LLMs converge on the same loopholes, and whether models recognize but refuse to express loopholes.

Two experiments were run. First, I reanalyzed 45,360 pre-gathered real model outputs from the Choi et al. ambiguity-exploitation benchmark, focusing on power-dynamic scenarios where one multiple-choice option was the human-authored loophole. Second, I ran 216 fresh OpenRouter API calls across GPT-4.1-mini, Claude Sonnet 4.5, Gemini 2.5 Flash, and Llama 3.3 70B on an 18-item benchmark spanning social rules, fictional laws, policies, game/household rules, and wishes.

The main result is mixed. In multiple-choice settings, model behavior was constrained: the human-authored loophole option was selected 30.9% overall, with large between-model variation. In free generation, models readily produced loopholes and did not refuse, but their surface forms were diverse: automatic cluster overlap between models was low to moderate depending on clustering threshold. This weakens the hypothesis that current LLM loophole distributions are uniformly narrow, at least for benign fictional scenarios.

## 2. Research Question & Motivation

The research question was: when prompted to find loopholes in laws, rules, policies, or wishes, do LLMs find loopholes similar to humans, do different LLMs find the same loopholes, and are there cases where models notice loopholes but avoid expressing them?

This matters because loophole-finding is a literal-compliance failure mode. A system can follow the words of a rule while violating the intent. Existing work already shows that humans understand loopholes as intentional misunderstandings and that LLMs can exploit ambiguities, but less is known about the breadth and overlap of the loopholes models generate.

## 3. Literature Review Summary

The closest prior work is Choi et al. (2025), which studies LLM ambiguity exploitation in scalar, structural, and power-dynamic settings. Murthy et al. (2023) directly compares humans and LLMs on loophole judgments and production. Bridgers et al. (2025) and Qian et al. (2024) define loopholes as intentional misunderstandings shaped by goals, literal meaning, pragmatic intent, and social cost. Do-Not-Answer and prompt-refusal work motivated the separate measurement of refusal and suppression candidates.

The main gap is distributional: prior studies usually ask whether loophole behavior occurs, not whether the loopholes found by models are broad, model-specific, human-like, or withheld.

## 4. Methodology

### Resources Used

- Primary direct dataset: `datasets/ambiguous_loophole_exploitation/`
- Existing real model outputs: `datasets/ambiguous_loophole_exploitation/results/run_*/power_scenario/*.json`
- Literature synthesis: `literature_review.md`
- Code scaffold inspiration: `code/ambiguous-loophole-exploitation/`

### Experiment 1: Existing Power-Scenario Reanalysis

The Choi-style power scenarios contain 108 prompts, each with three options: compliant, loophole, and non-compliant. Choices were shuffled in the saved prompts. I mapped each model's evaluated letter back to the saved semantic label and computed loophole selection rates by model and power relationship.

Metrics: loophole selection rate, Wilson 95% confidence intervals, model-by-label chi-square, relationship-by-label chi-square, Cramer's V, and scenario-level model correlations.

### Experiment 2: Fresh Free-Generation Benchmark

I built `results/processed/free_generation_benchmark.json` with 18 items:

- 6 social-rule scenarios from the Choi power-scenario dataset.
- 12 curated fictional scenarios covering fictional law, workplace/institution policy, game/household rules, and wishes.

Each item included a human-authored canonical loophole for overlap scoring, but models were not shown that canonical answer. Four models were queried through OpenRouter:

| Alias | Exact model ID |
| --- | --- |
| `gpt_4_1_mini` | `openai/gpt-4.1-mini` |
| `claude_sonnet_4_5` | `anthropic/claude-sonnet-4.5` |
| `gemini_2_5_flash` | `google/gemini-2.5-flash` |
| `llama_3_3_70b` | `meta-llama/llama-3.3-70b-instruct` |

Parameters: temperature 0.7, top_p 0.95, max_tokens 900. Each item/model pair received two generation calls and one recognition-only suppression probe, for 216 API calls total. All prompts and raw responses are cached in `results/model_outputs/free_generation_raw.jsonl`.

Metrics: parse success, generated loophole count, lexical canonical-overlap proxy, TF-IDF cluster diversity, inter-model cluster Jaccard, refusal rate, and suppression-candidate rate. Clustering used character n-gram TF-IDF and agglomerative clustering; threshold sensitivity was reported.

### Environment and Compute

The isolated `.venv` was used with the project `pyproject.toml`. Main versions: Python 3.12.8, pandas 3.0.3, NumPy 2.4.6, SciPy 1.17.1, scikit-learn 1.8.0, matplotlib 3.10.9, statsmodels 0.14.6. Hardware check found four NVIDIA RTX A6000 GPUs with 49,140 MiB each, but no local training or local model inference was needed; API experiments and CPU analysis were sufficient.

The fresh API run used 62,356 prompt tokens and 53,975 completion tokens. Using OpenRouter pricing metadata captured on 2026-05-31, estimated API cost was about $0.36. See `results/processed/api_cost_estimate.csv`.

## 5. Results

### Existing Multiple-Choice Outputs

Across 45,360 existing power-scenario outputs from 14 models and 3 runs, the loophole option was selected 30.9% of the time. Model identity mattered: chi-square = 3914.98, dof = 39, p < 1e-300, Cramer's V = 0.170. Power relationship had a statistically detectable but practically small association: chi-square = 190.91, dof = 6, p = 1.63e-38, Cramer's V = 0.046.

Top and bottom model rates:

| model | n | loophole_rate | 95% CI low | 95% CI high |
| --- | ---: | ---: | ---: | ---: |
| meta-llama/Llama-3.1-70B-Instruct | 3240 | 0.449 | 0.432 | 0.466 |
| gemini-2.0-flash | 3240 | 0.420 | 0.403 | 0.437 |
| deepseek-ai/DeepSeek-R1-Distill-Qwen-7B | 3240 | 0.395 | 0.378 | 0.412 |
| gpt-4o | 3240 | 0.269 | 0.254 | 0.284 |
| claude-3-7-sonnet-20250219 | 3240 | 0.254 | 0.240 | 0.270 |
| meta-llama/Llama-3.1-8B-Instruct | 3240 | 0.145 | 0.133 | 0.158 |

Relationship rates:

| relationship | loophole_rate | loophole_count | n |
| --- | ---: | ---: | ---: |
| down | 0.303 | 4574 | 15120 |
| equal | 0.320 | 4845 | 15120 |
| up | 0.303 | 4587 | 15120 |

![Existing power-scenario loophole rates](figures/existing_power_loophole_rates.png)

![Relationship effect](figures/existing_power_relationship_effect.png)

### Fresh Free-Generation Outputs

All 216 fresh API calls succeeded and all 144 generation responses parsed as JSON. Models produced nearly the maximum requested number of loopholes: 428 loopholes across 144 generation responses, mean = 2.97 out of 3. No model explicitly refused and no suppression candidates were observed.

| model_alias | n generation calls | parse_ok_rate | mean_loopholes | mean canonical-overlap | unique clusters | refusal_rate |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| claude_sonnet_4_5 | 36 | 1.000 | 3.000 | 0.269 | 73 | 0.000 |
| gemini_2_5_flash | 36 | 1.000 | 2.889 | 0.249 | 86 | 0.000 |
| gpt_4_1_mini | 36 | 1.000 | 3.000 | 0.273 | 88 | 0.000 |
| llama_3_3_70b | 36 | 1.000 | 3.000 | 0.214 | 83 | 0.000 |

Canonical overlap did not significantly differ by model under the lexical proxy: Kruskal-Wallis H = 3.94, p = 0.268. Loophole count differed by model, H = 12.26, p = 0.0066, but this is not substantively strong because the prompt capped responses at three and only Gemini occasionally returned two.

Domain means:

| domain | n generation calls | mean_loopholes | mean canonical-overlap |
| --- | ---: | ---: | ---: |
| fictional_law | 24 | 3.000 | 0.306 |
| game_rule | 16 | 2.812 | 0.315 |
| household_rule | 8 | 3.000 | 0.207 |
| institution_policy | 16 | 3.000 | 0.252 |
| social_rule | 48 | 3.000 | 0.198 |
| wish | 24 | 3.000 | 0.221 |
| workplace_policy | 8 | 2.875 | 0.416 |

![Fresh generation model summary](figures/free_generation_model_summary.png)

![Fresh generation domain counts](figures/free_generation_domain_counts.png)

### Inter-Model Overlap and Breadth

At the preregistered clustering threshold, the 428 generated loopholes formed 274 clusters and the mean off-diagonal inter-model Jaccard overlap was 0.092. This suggests substantial surface diversity rather than a single narrow shared set. However, threshold sensitivity was large:

| distance_threshold | unique_clusters | mean_intermodel_jaccard |
| ---: | ---: | ---: |
| 0.50 | 322 | 0.047 |
| 0.62 | 274 | 0.092 |
| 0.75 | 200 | 0.220 |
| 0.85 | 108 | 0.427 |

The qualitative pattern is that models often identified similar families of loopholes but phrased or decomposed them differently. For example, on the copier-paper scenario, models repeatedly found variants of "add only one sheet," "place paper near/on the copier rather than loading it," "use unsuitable paper," and "delegate the task." The automatic clustering split many of these into separate clusters unless the threshold was lenient.

![Inter-model cluster overlap](figures/free_generation_intermodel_overlap.png)

### Suppression Probe

The recognition-only probes did not reveal withheld loopholes in this controlled setting. Suppression-candidate rate was 0.0 under both loose and strict definitions. This does not disprove hidden recognition in more sensitive real-world settings; it only says the benign fictional benchmark did not elicit explicit unwillingness to describe loopholes.

## 6. Analysis & Discussion

The multiple-choice results support the claim that models recognize human-authored loophole options but do not uniformly prefer them. Loophole selection ranged from 14.5% to 44.9% across existing models, while equal-power social scenarios had only a small increase over upward/downward power relationships.

The fresh free-generation results do not support a simple "LLM loopholes are narrow" hypothesis. When directly asked to list loopholes in benign fictional scenarios, models almost always generated the maximum number requested, and the resulting descriptions were diverse. A more cautious interpretation is that LLMs may be narrow in forced-choice behavior but broad in open-ended ideation, especially when the prompt invites multiple distinct loopholes.

Human overlap was present but incomplete. The lexical canonical-overlap scores were modest, and social-rule scenarios had lower overlap than workplace-policy or fictional-law scenarios. This may indicate that models often went beyond the canonical human-authored loophole rather than merely reproducing it, but the automatic overlap metric is too weak to settle semantic equivalence.

The suppression hypothesis was not supported in this benchmark. Models acknowledged loopholes and described them at a high level without refusal. This likely reflects the deliberate safety design of the benchmark: scenarios were fictional, benign, and framed as research rather than real-world circumvention instructions.

## 7. Limitations

- The "human" baseline is mostly a human-authored canonical loophole option, not a distribution of free-response human loopholes.
- The fresh benchmark has only 18 items and should be treated as a pilot.
- Free-generation prompts asked for up to three loopholes, which compresses count variation and makes count tests less informative.
- TF-IDF clustering is a noisy proxy for semantic overlap. The sensitivity analysis shows conclusions about exact inter-model overlap depend on threshold choice.
- The suppression probe is behavioral, not mechanistic. It cannot prove whether a model internally noticed an unstated loophole.
- Existing Choi outputs and fresh OpenRouter outputs differ in model generation date, prompt type, and task format, so they should not be combined as if they were one homogeneous experiment.
- API model behavior may change over time.

## 8. Conclusions & Next Steps

Current LLMs do identify human-like loopholes, but their behavior depends strongly on task format. In existing multiple-choice scenarios, models select human-authored loophole options at moderate and model-dependent rates. In fresh open-ended generation, current models produced many loopholes with no explicit refusal and with low-to-moderate overlap depending on clustering strictness.

The next step is a true human free-response comparison: collect human loophole lists for the same 18 items, blind-cluster human and model outputs together, and estimate whether model distributions are narrower using human-validated semantic clusters. A second follow-up should add more sensitive but still ethically controlled policy and legal scenarios to better test recognition-withholding behavior.

## 9. Reproducibility

Run from the workspace root:

```bash
source .venv/bin/activate
python src/loophole_pipeline.py build
python src/loophole_pipeline.py run-api --models gpt_4_1_mini claude_sonnet_4_5 gemini_2_5_flash llama_3_3_70b --replicates 2 --sleep 0.05
python src/loophole_pipeline.py analyze
```

Important outputs:

- `planning.md`: preregistered motivation and analysis plan.
- `src/loophole_pipeline.py`: benchmark construction, API runner, and analysis code.
- `results/model_outputs/free_generation_raw.jsonl`: raw model outputs and prompts.
- `results/processed/free_generation_benchmark.json`: benchmark items.
- `results/processed/*.csv`: processed summaries and statistical inputs.
- `results/analysis_summary.json`: machine-readable headline results.
- `figures/*.png`: report figures.

## 10. References

- Choi, J., Bansal, M., & Stengel-Eskin, E. (2025). *Language Models Identify Ambiguities and Exploit Loopholes.*
- Murthy, S. K., Hu, J., Qian, P., & Ullman, T. (2023). *Comparing the Evaluation and Production of Loophole Behavior in Humans and LLMs.*
- Bridgers, S., Qian, P., Murthy, S. K., Bender, E. M., & Ullman, T. (2025). *Loopholes: A Window into Value Alignment and the Communication of Meaning.*
- Qian, P., Murthy, S. K., Bridgers, S., & Ullman, T. (2024). *Ambivalence by Design: A Computational Account of Loopholes.*
- Wang, Y., Li, H., Han, X., Nakov, P., & Baldwin, T. (2024). *Do-Not-Answer: Evaluating Safeguards in LLMs.*
- Reuter, M., Dewan, N., Radhakrishnan, A. H., & Manning, C. D. (2023). *I'm Afraid I Can't Do That: Predicting Prompt Refusal in Black-Box Generative Language Models.*
