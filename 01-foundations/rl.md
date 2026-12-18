# RL

Reinforcement learning after pretraining: learning from preferences and rewards, the frameworks that run it, and training agents over many turns.

Papers for this topic are listed on this page. They are not copied into the repository README.

## Preference and Policy Optimization

DPO learns offline from a fixed set of preference pairs. GRPO samples new responses during training and scores them online.

| Work | Date | Venue | What it does | Links |
| --- | --- | --- | --- | --- |
| [DPO](https://arxiv.org/abs/2305.18290) | 2023.05 | Rafailov et al., NeurIPS 2023 | Offline. Rewrites the RLHF objective so the optimal policy has a closed form, then trains on chosen and rejected responses with a classification loss. No separate reward model and no sampling during training. | [Code](https://github.com/eric-mitchell/direct-preference-optimization) |
| [GRPO](https://arxiv.org/abs/2402.03300) | 2024.02 | Shao et al., arXiv 2024 | Online. Introduced in DeepSeekMath. Samples a group of responses for each prompt and uses each reward relative to the group as the advantage, so PPO's critic is not needed and memory drops. | [Code](https://github.com/deepseek-ai/DeepSeek-Math) |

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
