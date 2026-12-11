## Pre-Training vs. Post-Training

Pre-training builds broad language, domain, and world knowledge on large-scale datasets to create a base model, while post-training shapes that model into a reliable assistant—addressing alignment, reasoning, and lifecycle risks through SFT, DPO, PPO, and GRPO.

| Dimension | Pre-Training | Post-Training |
| :--- | :--- | :--- |
| **Core Purpose** | Builds broad language, domain, and world knowledge from massive corpora to produce a base foundation model | Shapes the base model into a reliable assistant with instruction adherence, preference alignment, reasoning, and risk mitigation |
| **Primary Signal** | Next-token prediction over large-scale raw and curated text, code, and domain datasets | Instruction demonstrations (SFT), pairwise preferences (DPO), and reward or verifier signals over rollouts (PPO, GRPO) |
| **Model Behavior** | Acts as a raw document-completion engine with broad priors and no chat or assistant alignment | Follows instructions, formats responses, aligns with human or rubric preferences, and supports tool or grounding workflows |
| **Risk & Mitigation** | Establishes foundational coverage; higher hallucination or unaligned behavior without adaptation | Mitigates unaligned outputs and lifecycle risks via SFT, alignment tuning, domain grounding, and verification |

## Post-Training Alignment: SFT, DPO, PPO & GRPO

| Method | Paradigm & Rollouts | Reward, Critic & Reference Setup | Key Trade-Offs |
| :--- | :--- | :--- | :--- |
| **SFT**<br><sub>Supervised Fine-Tuning</sub> | Supervised learning on `(prompt, response)` pairs; no RL rollouts | Trains policy directly on target completions; produces reference checkpoint ($\pi_{\text{ref}}$) | Establishes dialogue format and instruction following; depends on demonstration quality |
| **DPO**<br><sub>Direct Preference Optimization</sub> | Offline preference optimization on static `(prompt, chosen, rejected)` pairs; no online rollouts | Implicit reward via preference loss against reference policy; no separate reward model or critic | Simpler and lower memory than online RL; bounded by static offline preference data |
| **PPO**<br><sub>Proximal Policy Optimization</sub> | Online reinforcement learning with active rollouts and KL clipping | Uses a reward model (or reward signal) plus a separate critic (value) network and reference model | Flexible online alignment with learned rewards; higher memory footprint and tuning complexity |
| **GRPO**<br><sub>Group Relative Policy Optimization</sub> | Online reinforcement learning sampling a group of outputs per prompt | Normalizes rewards within each group to estimate relative advantage; removes the critic network | Lower memory overhead than PPO; strong fit for verifiable reasoning tasks |

> [!NOTE]
> **SFT comes first:** Supervised fine-tuning establishes instruction following, formatting, and a reference policy ($\pi_{\text{ref}}$) before preference or reinforcement learning alignment (**DPO**, **PPO**, or **GRPO**) refines judgment and reasoning.

## References

- **Ouyang et al. (2022)** — *Training language models to follow instructions with human feedback* (InstructGPT: SFT, reward modeling, and PPO alignment). [arXiv:2203.02155](https://arxiv.org/abs/2203.02155)
- **Rafailov et al. (2023)** — *Direct Preference Optimization: Your Language Model is Secretly a Reward Model* (DPO). [arXiv:2305.18290](https://arxiv.org/abs/2305.18290)
- **Schulman et al. (2017)** — *Proximal Policy Optimization Algorithms* (PPO). [arXiv:1707.06347](https://arxiv.org/abs/1707.06347)
- **Shao et al. (2024)** — *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models* (GRPO). [arXiv:2402.03300](https://arxiv.org/abs/2402.03300)
