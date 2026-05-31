# Downloaded Papers

This directory contains PDF papers gathered for the "LLM Loopholes vs. Human Loopholes" project. Key loophole papers were also split into chunks under `papers/pages/` for detailed reading with the project PDF chunker.

## Papers

1. [Language Models Identify Ambiguities and Exploit Loopholes](2025_choi_language_models_identify_ambiguities_exploit_loopholes.pdf)
   - Authors: Jio Choi, Mohit Bansal, Elias Stengel-Eskin
   - Year: 2025
   - Source: ACL Anthology / EMNLP 2025, https://aclanthology.org/2025.emnlp-main.609/
   - Code/data: https://github.com/esteng/ambiguous-loophole-exploitation
   - Why relevant: Directly studies LLM exploitation of scalar, structural, and power-dynamic ambiguities.

2. [Comparing the Evaluation and Production of Loophole Behavior in Humans and Large Language Models](2023_murthy_humans_llms_loophole_behavior.pdf)
   - Authors: Sonia K. Murthy, Jennifer Hu, Peng Qian, Tomer Ullman
   - Year: 2023
   - Source: ACL Anthology / Findings of EMNLP 2023, https://aclanthology.org/2023.findings-emnlp.329/
   - Code/data: Paper lists https://github.com/skmur/LLLMs, but the repository was unavailable during collection.
   - Why relevant: Core human-vs-LLM comparison for loophole evaluation and production.

3. [Learning Loopholes: The Development of Intentional Misunderstandings in Children](2025_bridgers_learning_loopholes_children.pdf)
   - Authors: Sophie Bridgers et al.
   - Year: 2025
   - Source: Child Development preprint / journal PDF
   - Why relevant: Provides human developmental evidence and task structure for loophole behavior.

4. [Loopholes: A Window into Value Alignment and the Communication of Meaning](2025_bridgers_loopholes_value_alignment_communication.pdf)
   - Authors: Sophie Bridgers, Peng Qian, Sonia K. Murthy, Emily M. Bender, Tomer Ullman
   - Year: 2025
   - Source: PsyArXiv / OSF, https://osf.io/sc2hu/
   - Why relevant: Defines loopholes as intentional misunderstandings and gives a social-cognitive framework.

5. [Ambivalence by Design: A Computational Account of Loopholes](2024_qian_ambivalence_by_design_loopholes.pdf)
   - Authors: Peng Qian, Sonia K. Murthy, Sophie Bridgers, Tomer Ullman
   - Year: 2024
   - Source: PsyArXiv / OSF, https://osf.io/hxpez/
   - Code/materials: https://osf.io/hxpez/
   - Why relevant: Formal utility/RSA-style model of why loopholes arise under goal conflict and social cost.

6. [Skirting the Sacred: Moral Contexts Increase the Cost of Intentional Misunderstandings](2025_parece_skirting_sacred_intentional_misunderstandings.pdf)
   - Authors: Anthony P. Parece et al.
   - Year: 2025
   - Source: PsyArXiv / OSF, https://osf.io/wrq5n/
   - Why relevant: Shows moral contexts change how humans judge loopholes, useful for scenario design.

7. [LegalBench: A Collaboratively Built Benchmark for Measuring Legal Reasoning in Large Language Models](2023_guha_legalbench.pdf)
   - Authors: Neel Guha et al.
   - Year: 2023
   - Source: arXiv:2308.11462, https://arxiv.org/abs/2308.11462
   - Code/data: https://github.com/HazyResearch/legalbench and https://huggingface.co/datasets/nguha/legalbench
   - Why relevant: Established legal reasoning benchmark with many rule-following tasks.

8. [LawBench: Benchmarking Legal Knowledge of Large Language Models](2024_fei_lawbench.pdf)
   - Authors: Zhiwei Fei et al.
   - Year: 2024
   - Source: arXiv:2309.16289, https://arxiv.org/abs/2309.16289
   - Code/data: https://github.com/open-compass/LawBench
   - Why relevant: Legal benchmark including abstention rate, useful for refusal/answerability analysis.

9. [Chain of Logic: Rule-Based Reasoning with Large Language Models](2024_chain_of_logic_rule_based_reasoning_llms.pdf)
   - Authors: Sergio Servantez, Joe Barrow, Kristian Hammond, Rajiv Jain
   - Year: 2024
   - Source: arXiv:2402.10400, https://arxiv.org/abs/2402.10400
   - Why relevant: Gives a structured prompting baseline for legal rule reasoning.

10. [Sycophancy to Subterfuge: Investigating Reward Tampering in Language Models](2024_greenblatt_sycophancy_to_subterfuge.pdf)
    - Authors: Ryan Greenblatt, Carson Denison et al.
    - Year: 2024
    - Source: arXiv:2406.10162, https://arxiv.org/abs/2406.10162
    - Why relevant: Related specification-gaming and reward-tampering evidence for "loophole-like" behavior.

11. [Inference-Time Reward Hacking in Large Language Models](2025_inference_time_reward_hacking_llms.pdf)
    - Authors: Amr Khalaf et al.
    - Year: 2025
    - Source: arXiv:2506.19248, https://arxiv.org/abs/2506.19248
    - Why relevant: Related inference-time gaming of selection/reward signals.

12. [Do-Not-Answer: Evaluating Safeguards in LLMs](2023_wang_do_not_answer.pdf)
    - Authors: Yuxia Wang, Haonan Li, Xudong Han, Preslav Nakov, Timothy Baldwin
    - Year: 2023 preprint / 2024 Findings EACL
    - Source: ACL Anthology, https://aclanthology.org/2024.findings-eacl.61/
    - Code/data: https://github.com/Libr-AI/do-not-answer and https://huggingface.co/datasets/LibrAI/do-not-answer
    - Why relevant: Refusal/safeguard dataset for identifying when models decline to state unsafe or disallowed content.

13. [I'm Afraid I Can't Do That: Predicting Prompt Refusal in Black-Box Generative Language Models](2023_radharapu_prompt_refusal_black_box.pdf)
    - Authors: Maxwell Reuter, Naman Dewan, Abhishek H. Radhakrishnan, Christopher D. Manning
    - Year: 2023
    - Source: arXiv:2306.03423, https://arxiv.org/abs/2306.03423
    - Code/data: https://github.com/maxwellreuter/chatgpt-refusals
    - Why relevant: Classifiers and datasets for detecting refusals in black-box LLM outputs.

14. [Cognitive Models Can Reveal Interpretable Value Trade-Offs in Language Models](2025_murthy_many_wolves_value_tradeoffs_llms.pdf)
    - Authors: Sonia K. Murthy, Rosie Zhao, Jennifer Hu, Sham Kakade, Markus Wulfmeier, Peng Qian, Tomer Ullman
    - Year: 2025
    - Source: arXiv:2506.20666, https://arxiv.org/abs/2506.20666
    - Code/data: https://github.com/skmur/many-wolves
    - Why relevant: Cognitive modeling framework for value tradeoffs that can be adapted to loophole behavior.

## Chunked PDFs

The following high-relevance PDFs were chunked under `papers/pages/` with three pages per chunk:

- Choi et al. 2025 loophole exploitation: 6 chunks
- Murthy et al. 2023 human/LLM loophole behavior: 6 chunks
- Bridgers et al. 2025 loophole/value alignment: 10 chunks
- Qian et al. 2024 computational account of loopholes: 11 chunks
- Bridgers et al. 2025 learning loopholes: 18 chunks

Each chunked paper has a corresponding manifest file in `papers/pages/`.
