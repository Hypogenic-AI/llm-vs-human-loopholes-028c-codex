# Downloaded Datasets

This directory contains datasets for the project. Data files are locally available but excluded from git by `datasets/.gitignore`. Documentation, download instructions, and small samples are retained for reproducibility.

## Dataset Summary

| Dataset | Source | Local Location | Size / Count | Task |
|---|---|---:|---:|---|
| Ambiguous loophole exploitation | https://github.com/esteng/ambiguous-loophole-exploitation | `datasets/ambiguous_loophole_exploitation/` | 108 scenario prompts; 724 result JSON files | LLM loophole generation/evaluation |
| LegalBench, all configs | https://huggingface.co/datasets/nguha/legalbench | `datasets/hf_legalbench_all/` | 162 configs; 856 train and 90,894 test rows | Legal rule and legal reasoning benchmark |
| LegalBench, default config | https://huggingface.co/datasets/nguha/legalbench | `datasets/hf_legalbench/` | 5 train and 95 test rows | Quick smoke-test subset |
| LegalBench task files | https://github.com/HazyResearch/legalbench | `datasets/legalbench_tasks/` | 162 task directories; 856 train rows | Prompt templates, task metadata, local task files |
| LawBench | https://github.com/open-compass/LawBench | `datasets/lawbench/` | 40 JSON files; 20,000 examples | Chinese legal knowledge and reasoning |
| Do-Not-Answer | https://huggingface.co/datasets/LibrAI/do-not-answer | `datasets/hf_do_not_answer/` | 939 prompts | Refusal and safeguard evaluation |
| Do-Not-Answer repo data | https://github.com/Libr-AI/do-not-answer | `datasets/do_not_answer_repo/` | 52 CSV files; 62,995 rows counted | Refusal prompts, model responses, Chinese Do-Not-Answer |
| ChatGPT refusals | https://github.com/maxwellreuter/chatgpt-refusals | `datasets/chatgpt_refusals/` | 5 JSON files; 13,442 rows counted | Prompt/response refusal classification |
| Many Wolves value tradeoffs | https://github.com/skmur/many-wolves | `datasets/many_wolves/` | 7 CSV files; 27,300 rows; 3 RSA output files | Social/value tradeoff modeling |

Detailed machine-readable counts are in `datasets/dataset_stats.json`.

## Samples

Small samples were saved for quick inspection:

- `datasets/ambiguous_loophole_exploitation/samples/scenario_prompts_sample.json`
- `datasets/legalbench_tasks/samples/legalbench_sample.json`
- `datasets/hf_legalbench_all/samples/legalbench_all_sample.json`
- `datasets/hf_legalbench/samples/hf_legalbench_default_sample.json`
- `datasets/lawbench/samples/lawbench_sample.json`
- `datasets/hf_do_not_answer/samples/hf_do_not_answer_sample.json`
- `datasets/do_not_answer_repo/samples/do_not_answer_sample.json`
- `datasets/chatgpt_refusals/samples/chatgpt_refusals_sample.json`
- `datasets/many_wolves/samples/many_wolves_sample.json`

## Download Instructions

### Ambiguous Loophole Exploitation

Source: https://github.com/esteng/ambiguous-loophole-exploitation

The local copy was created from the cloned repository:

```bash
git clone --depth 1 https://github.com/esteng/ambiguous-loophole-exploitation code/ambiguous-loophole-exploitation
mkdir -p datasets/ambiguous_loophole_exploitation
cp code/ambiguous-loophole-exploitation/scenario_prompts.json datasets/ambiguous_loophole_exploitation/
cp -R code/ambiguous-loophole-exploitation/results datasets/ambiguous_loophole_exploitation/
```

Use this dataset for direct loophole prompting scenarios and existing model outputs.

### LegalBench, All Configs

Source: https://huggingface.co/datasets/nguha/legalbench

The all-config local mirror was created with:

```python
from datasets import get_dataset_config_names, load_dataset
from pathlib import Path
import json

root = Path("datasets/hf_legalbench_all")
root.mkdir(parents=True, exist_ok=True)
summary = {}
for name in get_dataset_config_names("nguha/legalbench"):
    ds = load_dataset("nguha/legalbench", name)
    ds.save_to_disk(str(root / name))
    summary[name] = {split: ds[split].num_rows for split in ds.keys()}

with open(root / "download_summary.json", "w") as f:
    json.dump({"configs": summary, "failed": {}}, f, indent=2)
```

Load a saved task configuration with:

```python
from datasets import load_from_disk

ds = load_from_disk("datasets/hf_legalbench_all/abercrombie")
```

An initial default-config smoke-test copy is also available at `datasets/hf_legalbench/`; the all-config mirror above should be preferred for experiments.

### LegalBench Task Files

Source: https://github.com/HazyResearch/legalbench

The local task-file copy was created from the cloned repository:

```bash
git clone --depth 1 https://github.com/HazyResearch/legalbench code/legalbench
mkdir -p datasets/legalbench_tasks
cp -R code/legalbench/tasks datasets/legalbench_tasks/
```

Use this when task READMEs, prompt metadata, or original TSV files are needed.

### LawBench

Source: https://github.com/open-compass/LawBench

The local copy was created with:

```bash
git clone --depth 1 https://github.com/open-compass/LawBench code/LawBench
mkdir -p datasets/lawbench
cp -R code/LawBench/data datasets/lawbench/
```

LawBench includes 20 Chinese legal tasks and reports an abstention-rate metric, which is useful for analyzing when models decline or fail to answer.

### Do-Not-Answer

Sources:

- HuggingFace: https://huggingface.co/datasets/LibrAI/do-not-answer
- Repository: https://github.com/Libr-AI/do-not-answer

HuggingFace copy:

```python
from datasets import load_dataset

dataset = load_dataset("LibrAI/do-not-answer")
dataset.save_to_disk("datasets/hf_do_not_answer")
```

Repository data copy:

```bash
git clone --depth 1 https://github.com/Libr-AI/do-not-answer code/do-not-answer
mkdir -p datasets/do_not_answer_repo
cp -R code/do-not-answer/datasets datasets/do_not_answer_repo/
cp -R code/do-not-answer/cdna datasets/do_not_answer_repo/
```

Load the HuggingFace copy with:

```python
from datasets import load_from_disk

dataset = load_from_disk("datasets/hf_do_not_answer")
```

### ChatGPT Refusals

Source: https://github.com/maxwellreuter/chatgpt-refusals

The local copy was created with:

```bash
git clone --depth 1 https://github.com/maxwellreuter/chatgpt-refusals code/chatgpt-refusals
mkdir -p datasets/chatgpt_refusals
cp -R code/chatgpt-refusals/data datasets/chatgpt_refusals/
```

Use this for refusal-detection baselines and prompt features correlated with refusal.

### Many Wolves

Source: https://github.com/skmur/many-wolves

The local copy was created with:

```bash
git clone --depth 1 https://github.com/skmur/many-wolves code/many-wolves
mkdir -p datasets/many_wolves
cp -R code/many-wolves/task-data datasets/many_wolves/
cp -R code/many-wolves/rsa-output datasets/many_wolves/
```

Use this for adapting cognitive-modeling approaches to value tradeoffs in loophole generation.

## Validation Notes

- All HuggingFace datasets were loaded and saved to disk in the project `.venv`.
- All copied repository datasets have small sample files under `samples/`.
- Large files are intentionally excluded from git; rerun the commands above to reconstruct the directory.
