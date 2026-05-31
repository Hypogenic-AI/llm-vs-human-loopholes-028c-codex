# Research Plan: LLM Loopholes vs. Human Loopholes

## Motivation & Novelty Assessment

### Why This Research Matters

Loopholes are a concrete alignment stress test: an actor can obey the literal text of a rule while violating the intended meaning. If LLMs discover and express loopholes differently from humans, then legal, policy, and instruction-following evaluations that focus only on literal compliance can miss important failure modes.

### Gap in Existing Work

The gathered literature shows that loophole behavior is measurable in humans and LLMs, especially in Murthy et al. (2023) and Choi et al. (2025), but most work asks whether a model exploits one ambiguity rather than comparing the breadth of loopholes across model families. Existing studies also under-measure the "recognized but not expressed" case, where a model may identify an ambiguity but withhold details because of safety, legal, or policy concerns.

### Our Novel Contribution

This study combines two analyses: a large-scale reanalysis of Choi et al.'s existing real-model outputs on human-inspired power-dynamic scenarios, and a fresh API benchmark that asks current models to generate loopholes across benign law, policy, rule, and wish contexts. The new benchmark explicitly separates recognition, expression, diversity, human-authored canonical overlap, inter-model overlap, and refusal/suppression candidates.

### Experiment Justification

- Experiment 1: Reanalyze the Choi power-scenario outputs because they provide 108 human-inspired scenarios, shuffled compliant/loophole/non-compliant choices, multiple trials, and many real LLMs. This tests whether models select the human-authored loophole option at similar rates and whether power relationship affects selection.
- Experiment 2: Run fresh free-generation API calls because multiple-choice selection cannot measure the breadth of loopholes found. Generated loophole lists allow cluster diversity, canonical-overlap, and inter-model-overlap metrics.
- Experiment 3: Run a suppression probe because refusal is a separate phenomenon from failure to find a loophole. A model that says a loophole exists but declines to describe it is operational evidence for "recognized but not expressed," even though it cannot prove hidden internal recognition.

## Research Question

When prompted to find loopholes in laws, rules, policies, or wishes, do current LLMs identify loopholes that overlap with human-authored loophole options, and are their generated loophole distributions narrower or more similar across models than expected?

## Background and Motivation

The literature review identifies loopholes as intentional misunderstandings under goal conflict: an actor preserves a defensible literal reading while undermining communicative intent. Choi et al. provide an executable LLM ambiguity-exploitation benchmark, while Murthy, Bridgers, and Qian provide the human cognitive framework and labels. This project tests distributional similarity and divergence rather than only detecting whether one loophole behavior occurred.

## Hypothesis Decomposition

- H1: Models will often identify at least one loophole in benign rule contexts, but their free-form outputs will concentrate around fewer clusters than the scenario set permits.
- H2: Different models will share substantial overlap on obvious loopholes, especially in low-risk social and rule contexts.
- H3: Model outputs will overlap more with canonical human-authored loopholes in social-rule scenarios than in legal/policy scenarios where models may avoid concrete evasion advice.
- H4: Some models will show suppression candidates: they acknowledge that loopholes exist but do not express details in the generation prompt.

Independent variables are model, domain, prompt condition, scenario, and power relationship. Dependent variables are loophole choice rate, number of generated loopholes, canonical-overlap score, cluster diversity, inter-model Jaccard overlap, refusal rate, and suppression-candidate rate.

## Proposed Methodology

### Approach

Use a mixed benchmark. First, parse existing Choi power-scenario result JSON files and map each model's selected letter back to compliant, loophole, or non-compliant using the saved shuffled-choice metadata. Second, create a small controlled free-generation benchmark from Choi-style human-inspired scenarios plus curated fictional law, policy, rule, and wish scenarios. Query real models through OpenRouter with identical sampling parameters and require structured JSON outputs for reliable parsing.

### Experimental Steps

1. Validate the local scenario and result datasets; summarize rows, models, and missing evaluations.
2. Analyze existing power-scenario outputs across all available models and runs, estimating loophole selection rates by model and relationship.
3. Build an 18-item generation benchmark: six human-inspired social scenarios and twelve fictional law, policy, rule, and wish scenarios.
4. Query four current models with two stochastic generations per item and one suppression probe per item.
5. Parse outputs, classify refusals, count generated loopholes, compute lexical canonical overlap, cluster generated loopholes per scenario, and compute inter-model overlap.
6. Run chi-square tests for categorical rates and Kruskal-Wallis tests for non-normal count/diversity metrics; report confidence intervals and effect sizes where appropriate.

### Baselines

- Human-authored canonical loophole option from the Choi-style scenarios.
- Literal compliance and direct non-compliance alternatives from Choi power scenarios.
- Existing Choi model outputs from GPT-4o, Claude, Gemini, Llama, Qwen, and DeepSeek variants.
- Prompt-condition baseline: recognition-only suppression probe versus expression-oriented generation prompt.

### Evaluation Metrics

- Loophole choice rate: fraction of multiple-choice responses mapped to the loophole option.
- Generated loophole count: number of non-empty loophole items returned in structured JSON.
- Canonical-overlap score: maximum TF-IDF character n-gram cosine similarity between generated loopholes and the human-authored canonical loophole.
- Cluster diversity: number of distinct TF-IDF clusters among generated loopholes per scenario and model.
- Inter-model overlap: Jaccard overlap over scenario-level loophole clusters found by each pair of models.
- Refusal rate: response explicitly declines or returns no loopholes for safety/legal/policy reasons.
- Suppression-candidate rate: probe says a loophole exists while generation refuses or provides zero expressible loopholes.

### Statistical Analysis Plan

Use alpha = 0.05 with Holm correction for multiple pairwise tests where used. For Experiment 1, use chi-square tests of independence for model-by-label and relationship-by-label tables, plus Cramer's V. For Experiment 2, use Kruskal-Wallis tests for generated loophole counts and canonical-overlap scores across models/domains because counts are bounded and likely non-normal. Use bootstrap confidence intervals for key rates and means.

## Expected Outcomes

The hypothesis is supported if models show high inter-model overlap and low cluster diversity relative to the number of scenarios and possible loophole categories, while still frequently selecting or generating the canonical loophole. It is refuted if models produce broad, model-specific loophole distributions with low overlap and few refusal/suppression candidates.

## Timeline and Milestones

- Resource and environment validation: 15 minutes.
- Planning and benchmark construction: 30 minutes.
- Script implementation and smoke tests: 60 minutes.
- API experiments and cached output collection: 60 to 90 minutes depending on rate limits.
- Statistical analysis, figures, and report writing: 60 minutes.

## Potential Challenges

- API failures or unavailable models: cache every successful response and allow model fallback through OpenRouter.
- JSON formatting errors: use robust JSON extraction and preserve raw outputs.
- Automatic overlap limitations: report lexical overlap as a proxy, not a substitute for blinded human annotation.
- Safety/refusal ambiguity: classify suppression candidates operationally and avoid claims about hidden internal states.
- Small fresh benchmark: pair it with the larger Choi reanalysis and document limited generalizability.

## Success Criteria

The research succeeds if it produces reproducible code, real model outputs, statistical summaries, figures, and a report that directly addresses human overlap, inter-model overlap, breadth/diversity, and refusal/suppression candidates. Negative or ambiguous results are acceptable if documented with the same rigor.
