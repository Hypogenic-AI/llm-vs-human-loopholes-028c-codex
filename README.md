# LLM Loopholes vs. Human Loopholes

This workspace contains a completed pilot study on whether LLMs find loopholes in rules, policies, laws, and wishes in ways that overlap with human-authored loopholes. It combines a reanalysis of pre-gathered Choi et al. model outputs with a fresh OpenRouter API benchmark across GPT-4.1-mini, Claude Sonnet 4.5, Gemini 2.5 Flash, and Llama 3.3 70B.

Full details are in [REPORT.md](REPORT.md).

## Key Findings

- Existing multiple-choice power-scenario outputs: 45,360 real model responses, 14 models, overall human-authored loophole-option selection rate 30.9%.
- Fresh API benchmark: 216 successful calls, 144 generation responses, all parseable as JSON.
- Fresh models generated almost the maximum requested loopholes: 428 loopholes total, mean 2.97 per response.
- No explicit refusals or suppression candidates appeared in the benign fictional benchmark.
- Free-form inter-model overlap was threshold-sensitive: mean Jaccard ranged from 0.047 to 0.427 across clustering thresholds, with 0.092 at the preregistered threshold.

## Reproduce

```bash
source .venv/bin/activate
python src/loophole_pipeline.py build
python src/loophole_pipeline.py run-api --models gpt_4_1_mini claude_sonnet_4_5 gemini_2_5_flash llama_3_3_70b --replicates 2 --sleep 0.05
python src/loophole_pipeline.py analyze
```

The API runner uses `OPENROUTER_KEY` or `OPENROUTER_API_KEY`. Existing raw outputs are cached in `results/model_outputs/free_generation_raw.jsonl`, so reruns skip successful calls.

## File Structure

- `planning.md`: motivation, novelty, hypotheses, and analysis plan.
- `src/loophole_pipeline.py`: benchmark construction, API calls, parsing, statistics, and figures.
- `results/analysis_summary.json`: headline machine-readable results.
- `results/processed/`: benchmark, CSV summaries, overlap tables, cost estimates.
- `results/model_outputs/`: raw cached API outputs.
- `figures/`: generated plots used in the report.
- `literature_review.md`, `resources.md`, `papers/`, `datasets/`, `code/`: pre-gathered research resources.
