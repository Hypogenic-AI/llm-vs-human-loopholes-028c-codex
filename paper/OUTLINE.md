# Paper Outline: LLM Loopholes vs. Human Loopholes

## Title
Loophole-Finding by Language Models Is Broad in Generation but Model-Dependent in Forced Choice

## Abstract
- Motivate loophole-finding as literal compliance that can violate intent.
- Describe two experiments: Choi-style multiple-choice reanalysis and fresh free-generation benchmark.
- Preview main results: 30.9% forced-choice loophole rate, strong model effect, 428 generated loopholes, low-to-moderate inter-model cluster overlap, no refusal or suppression candidates.

## Introduction
- Hook: instruction-following systems can obey text while violating intent.
- Gap: prior work shows loopholes occur, but less is known about distributional breadth, model overlap, and withheld expression.
- Approach: reanalyze 45,360 existing outputs and run 216 new API calls on 18 benign scenarios.
- Contributions: benchmark construction, reanalysis, generation/suppression measurements, threshold sensitivity.

## Related Work
- Loopholes as intentional misunderstandings: Bridgers, Qian, Murthy.
- LLM ambiguity exploitation: Choi and Murthy.
- Legal/rule benchmarks and refusal: LegalBench, LawBench, Do-Not-Answer, black-box refusal work.

## Methodology
- Experiment 1: map shuffled multiple-choice letters back to compliant, loophole, non-compliant labels.
- Experiment 2: build 18-item benchmark and query four OpenRouter models.
- Metrics: loophole rate, Wilson CI, chi-square, Cramer's V, generated count, canonical overlap, TF-IDF clustering, inter-model Jaccard, refusal and suppression candidates.

## Results
- Forced choice: 30.9% overall, model chi-square 3914.98, Cramer's V 0.170; relationship effect small.
- Free generation: 100% parse success, mean 2.97 loopholes out of 3, no refusals.
- Overlap: 274 clusters at threshold 0.62, mean inter-model Jaccard 0.092; sensitivity from 0.047 to 0.427.

## Discussion
- Forced-choice behavior is constrained and model-dependent.
- Open generation is broad, not uniformly narrow.
- Canonical overlap is modest and lexical; no true human free-response distribution yet.
- Suppression result is limited to benign fictional scenarios.

## Conclusion
- Summarize mixed answer.
- Future work: collect human free responses, blind semantic clustering, broader controlled policy/legal scenarios.
