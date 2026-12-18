# RL

Reinforcement learning after pretraining: learning from preferences, rewards, and teachers, the frameworks that run it, and training agents over many turns.

Papers for this topic are listed on this page. They are not copied into the repository README.

## Preference and Policy Optimization

DPO learns offline from a fixed set of preference pairs. GRPO samples new responses during training and scores them online. DeepSeek-R1 is GRPO applied to reasoning with rule-checked rewards.

| Work | Date | Venue | What it does | Links |
| --- | --- | --- | --- | --- |
| [DPO](https://arxiv.org/abs/2305.18290) | 2023.05 | Rafailov et al., NeurIPS 2023 | Offline. Rewrites the RLHF objective so the optimal policy has a closed form, then trains on chosen and rejected responses with a classification loss. No separate reward model and no sampling during training. | [Code](https://github.com/eric-mitchell/direct-preference-optimization) |
| [GRPO](https://arxiv.org/abs/2402.03300) | 2024.02 | Shao et al., arXiv 2024 | Online. Introduced in DeepSeekMath. Samples a group of responses for each prompt and uses each reward relative to the group as the advantage, so PPO's critic is not needed and memory drops. | [Code](https://github.com/deepseek-ai/DeepSeek-Math) |
| [DeepSeek-R1](https://arxiv.org/abs/2501.12948) | 2025.01 | DeepSeek-AI, arXiv 2025 | GRPO applied to reasoning. A base model is trained with RL alone, with rewards checked by rule, such as whether a math answer is correct or code passes its tests, and no human-written reasoning traces. Self-reflection, verification, and changing strategy emerge during training. The final R1 adds a small cold-start SFT set and rejection-sampling SFT around the RL stages to make outputs readable, and its reasoning is distilled into smaller models. | [Code](https://github.com/deepseek-ai/DeepSeek-R1) |

## On-Policy Distillation

The student samples its own responses, as in GRPO, but a teacher scores every token instead of a reward scoring the whole answer. The per-token signal is the reverse KL between student and teacher.

| Work | Date | Venue | What it does | Links |
| --- | --- | --- | --- | --- |
| [GKD](https://arxiv.org/abs/2306.13649) | 2023.06 | Agarwal et al., ICLR 2024 | Generalized Knowledge Distillation. The student is trained on its own generated sequences with the teacher's feedback on them, which removes the mismatch between the fixed outputs seen in training and the student's own outputs at inference. The loss between student and teacher can be chosen, and distillation can be combined with RLHF. | |
| [OPD](https://thinkingmachines.ai/blog/on-policy-distillation/) | 2025.10 | Kevin Lu, Thinking Machines 2025 | On-policy distillation with a per-token reverse KL, used as a per-token reward. Qwen3-8B-Base learns math reasoning from Qwen3-32B and reaches 70% on AIME'24, against 68% for RL. Compute is 9 to 30 times lower than continuing SFT. Announced October 27, 2025. | [Code](https://github.com/thinking-machines-lab/tinker-cookbook) |
| [MOPD](https://arxiv.org/abs/2601.02780) | 2026.01 | Xiaomi LLM-Core, arXiv 2026 | Multi-Teacher On-Policy Distillation in the MiMo-V2-Flash report. After SFT, separate teachers are trained with RL or SFT for domains such as math, code, search, and tool use. The student then samples its own responses, the teacher for the prompt's domain gives a token-level advantage from the log ratio, and that advantage is added to an outcome-reward advantage such as GRPO's. The student matches or passes the best teacher on most benchmarks, for example 94.1 on AIME 2025 against 93.9. | [Code](https://github.com/XiaomiMiMo/MiMo-V2-Flash) |

## Training Frameworks

Open-source stacks for running RL and fine-tuning on large models.

| Work | Date | Venue | What it does | Links |
| --- | --- | --- | --- | --- |
| [verl](https://arxiv.org/abs/2409.19256) | 2024.09 | Sheng et al., EuroSys 2025 | Open-source release of HybridFlow. A single controller describes the RL dataflow, and multiple controllers run distributed training and generation inside each model. Supports PPO, GRPO, and related algorithms. | [Code](https://github.com/verl-project/verl) |
| [ms-swift](https://arxiv.org/abs/2408.05517) | 2024.08 | Zhao et al., AAAI 2025 | ModelScope's one-stop framework for training and fine-tuning LLMs and multimodal models, covering pretraining, SFT, DPO, GRPO, evaluation, quantization, and deployment. | [Code](https://github.com/modelscope/ms-swift) |

## Agentic RL

Training an agent over many turns when the reward arrives at the end, and working out which step earned it.

| Work | Date | Venue | What it does | Links |
| --- | --- | --- | --- | --- |
| [ArCHer](https://arxiv.org/abs/2402.19446) | 2024.02 | Zhou et al., ICML 2024 | Hierarchical multi-turn RL. A high-level off-policy critic estimates the long-term value of each turn, and a low-level policy uses that value to update token generation within the turn. Reports about 100 times the sample efficiency of earlier methods. | [Code](https://github.com/YifeiZhou02/ArCHer) |
| [Search-R1](https://arxiv.org/abs/2503.09516) | 2025.03 | Jin et al., COLM 2025 | The model learns when to search and what to search for while it reasons. The reward is only whether the final answer is correct, and retrieved tokens are masked out of the loss. Beats RAG baselines by 41% on Qwen2.5-7B and 20% on Qwen2.5-3B across seven QA datasets. | [Code](https://github.com/PeterGriffinJin/Search-R1) |
| [GiGPO](https://arxiv.org/abs/2505.10978) | 2025.05 | Feng et al., NeurIPS 2025 | Critic-free credit assignment at two levels. Whole trajectories are compared as in GRPO. Actions taken from the same environment state in different trajectories are grouped and compared step by step. Beats GRPO by more than 12% on ALFWorld and 9% on WebShop at the same memory cost. | [Code](https://github.com/langfengQ/verl-agent) |
