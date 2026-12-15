# arXiv Daily Digest — 2026-12-14

**Mode:** direct
**Categories:** cs.AI, cs.LG, cs.RO, cs.CV
**Keywords:** VLA, RSI, RUA, agentic robot, self-improving robot, self-evolving robot, robot harness
**Papers found:** 11

---

## 1. RSI-Compass: An Extensible Framework for Evaluating Autonomous Research, Self-Improvement, and Recursive Self-Improvement

**Authors:** Lucian Gu, Hugo Liu, Phoenix Yang, ..., Orleans Ou, Kai Chen
**arXiv:** [2612.18769](https://arxiv.org/abs/2612.18769)
**Categories:** Artificial Intelligence (cs.AI); Computation and Language (cs.CL)

Whether an artificial intelligence (AI) system can learn from its own research experience to become a stronger researcher, and ultimately accelerate its own improvement, is one of the defining open problems of the field. As frontier agents begin executing long-horizon machine learning and scientific workflows, turning self-improvement (SI) and recursive self-improvement (RSI) from speculation into empirical science has become a central challenge. Yet existing evaluations leave a major blind spot: autonomous research benchmarks freeze the agent and grade only a single task outcome, whereas agent self-evolution benchmarks rely on short, simplified tasks that neither reflect real research complexity nor test whether gains transfer or compound. We introduce RSI-Compass, an open, extensible evaluation framework and benchmark suite for measuring autonomous research, self-improvement, and recursive self-improvement under leakage-free controls. Evaluating six frontier research systems and three distinct self-evolution paradigms uncovers three main findings: (i) no single frontier system dominates across AI systems and scientific discovery; (ii) outer-loop self-improvement reliably boosts long-horizon research, enabling a mid-tier agent to rival or surpass stronger static frontier systems; yet (iii) naive evolution is brittle, as aggressive updates trigger negative transfer when target models scale up and harness gains attenuate across environments. Built to be plug-and-play and algorithm-agnostic, RSI-Compass provides open tasks, verifiable containers, and a live leaderboard for researchers building and benchmarking the next generation of self-improving agents. Code: this https URL

---

## 2. Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot

**Authors:** Thinker Team, Peng Gao, Jichao Jiao, ..., Xiongwei Zhao, Yu Zheng
**arXiv:** [2612.18668](https://arxiv.org/abs/2612.18668)
**Categories:** Artificial Intelligence (cs.AI); Robotics (cs.RO)

Building autonomous humanoid robots requires not only diverse motor skills but also the ability to reason, coordinate, and improve through experience. We introduce Thinker-RSI, a self-improving agentic robot harness that unifies high-level reasoning, skill orchestration, and real-time control for tabletop manipulation and whole-body loco-manipulation.
{Thinker-RSI adopts a three-system architecture, integrating a reasoning agent (S2), a heterogeneous skill library (S1), and a real-time control system (S0). By combining vision-language-action models, world-action models, geometry-conditioned motion generation, and direct inverse kinematics, Thinker-RSI enables predictive action review, geometry-grounded motion planning, and closed-loop execution. At its core is a dual-loop recursive self-improvement mechanism: Harness RSI refines task strategies, skill orchestration, and recovery behaviors through accumulated experience, while Policy RSI improves the underlying models through learning from execution feedback.
We evaluate Thinker-RSI across multiple simulation benchmarks, including RoboDojo, RoboColiseum, and DexJoCo, as well as real-world tasks on the UBTECH humanoid robot. Our experiments demonstrate the effectiveness of the framework in skill orchestration, adaptive execution, and experience-driven improvement, paving the way toward general-purpose humanoid robots capable of continuous self-improvement.

---

## 3. RedRSI-RL: Recursive Self-Improvement of Post-Training Infrastructure via Memory-Driven Evolving Workflows and Runtime Co-Design

**Authors:** Junyi Chen, Juntong Wu, Rui Yang, ..., Liujie Zhang, Weihang Chen
**arXiv:** [2612.18215](https://arxiv.org/abs/2612.18215)
**Categories:** Artificial Intelligence (cs.AI)

Recursive self-improvement (RSI) via coding agents offers a promising paradigm for automating ML infrastructure iteration. In our production post-training and reinforcement learning (RL) stack, tightly coupling distributed training (Megatron-LM), rollout sampling (SGLang), asynchronous orchestration (Ray), and online weight synchronization, deploying coding-agent RSI exposed two practical bottlenecks: (1) static, stateless workflows stall as bottlenecks shift across tasks and stages, while serial agents leave GPUs idle and uncoordinated parallel agents collide on shared code; and (2) static launch bindings waste 34%-86% of trial time on cold restarts and prevent live adaptation as sequence lengths and rollout loads drift mid-training. We introduce RedRSI-RL, an algorithm-system co-designed RSI framework unifying: (i) memory-driven self-evolving multi-agent workflows, backed by persistent cross-run infrastructure and orchestration memory to plan stages, enforce guarded verification, and allocate parallel specialist agents across disjoint code scopes and GPU slices; and (ii) in-engine hot-tuning, testing candidate operators or configurations directly inside a running job before committing, avoiding full-job restarts via multi-tier state residency while enabling online RL rollout co-adaptation (1.12x vs. static and 1.55x vs. cold search on 3-stage SFT; 6.09x wall-clock speedup on a 320-step MoE curriculum). Evaluated across four post-training scenarios on 24 GPUs, RedRSI-RL consistently outperforms InfraRSI and Codex(/goal), reaching 1.34x (46.8% Train MFU) on production 8xH800 RL (DAPO), 1.53x on Clip-Cov, and 3.18x higher throughput on Inkling-2-Mini. Moreover, extending RedRSI-RL to autonomous data construction and filtering inside the training loop lifts Qwen3-0.6B closed-book QA accuracy to 36.92% Val F1 (6.52x).

---

## 4. RedRSI-Serve: A Trustworthy, High-Efficiency, and Self-Evolving Multi-Agent RSI System for Production LLM Serving

**Authors:** Juntong Wu, Junyi Chen, Yifei Liu, ..., Xianwei Zhao, Weihang Chen
**arXiv:** [2612.18163](https://arxiv.org/abs/2612.18163)
**Categories:** Artificial Intelligence (cs.AI)

Deploying large language models (LLMs) across heterogeneous accelerators and diverse serving workloads demands coordinated optimization across operator kernels, computation graphs, request schedulers, and collective communication. Recent coding agents have shown strong promise in isolated operator synthesis, motivating broader recursive self-improvement for AI infrastructure (Infra RSI) across full-stack serving engines. In production deployments, however, existing Infra RSI pipelines remain fragile and slow: unconstrained agents risk out-of-bounds edits or runtime crashes, static agent setups fail to adapt or accumulate knowledge as bottlenecks shift, sequential agent--accelerator loops suffer severe mutual-waiting bubbles, and black-box engine restarts incur heavy checkpoint-reload delays. To address these limitations, we propose a dual-evolving multi-agent Infra RSI workflow---maintaining concurrent domain-specialized agent streams whose active agent selection and per-agent internal workflows both adapt and meta-evolve across runs alongside hardware-scoped experience memory---together with RedRSI-Serve, a co-designed serving optimization system. RedRSI-Serve confines all agent modifications strictly inside legitimate serving-engine layers while overlapping CPU validation and compilation behind active accelerator runs under an end-to-end lossless fidelity gate, pipelines concurrent specialist agents through a verification task scheduler, and introduces an RSI-adapted serving engine backed by persistent weight and compiled-graph caches---updating policies and kernel code live without restarts while cutting per-trial verification latency by up to 90%.

---

## 5. Practice to Recover, Learn to Practice: Recursive Self-Improvement of Assembly Recovery through Real-to-Sim Practice

**Authors:** Zhiling Chen, Jingzhan Ge, Guanxiang Jing, ..., Mohsen Imani, Farhad Imani
**arXiv:** [2612.18043](https://arxiv.org/abs/2612.18043)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Precision assembly can leave parts tilted or partially seated even when visual observations suggest success. Learning to recover requires practice that captures these physical failures and adapts to the robot's changing capabilities. We present RePract, a real-to-sim-to-real framework that couples recovery skill learning with adaptive practice generation. Starting from a frozen nominal assembly program, RePract uses laser inspection to identify geometric deviations and collect deployment failure records. These records guide the selection of simulation models whose rollouts reproduce the observed failure classes. Executing the nominal program from perturbed layouts in the selected models generates recovery states, with practice prioritizing those the current recovery program cannot solve. Independent coding agents refine candidate recovery programs, and held-out simulation states select the program for the next round. RePract then updates the practice generator: recovery gains in simulation and reductions in corresponding deployment failures jointly guide simulation model sampling, while remaining failure frequencies determine practice allocation. This practice to recover, learn to practice loop connects recovery improvement with adaptation of the experience used for subsequent learning. Across six precision assembly tasks, RePract achieves 71.7% success in sim-to-sim evaluation from Isaac Sim to MuJoCo, compared with 52.3% for the strongest baseline. On physical robots, one round of recovery practice achieves 8/10 successes on Gear Mesh Insertion and 10/10 on Dual-Shaft Cover Assembly.

---

## 6. Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces

**Authors:** Yixian Zhang, Yi Nie, Zuojun Li, ..., Feng Gao, Chao Yu
**arXiv:** [2612.18627](https://arxiv.org/abs/2612.18627)
**Categories:** Robotics (cs.RO)

Robot-use agents (RUAs) built on large proprietary vision-language models (VLMs) generalize beyond specialist visuomotor policies, yet remain too slow for real-time control due to remote APIs, verbose chain-of-thought (CoT) code, and growing visual histories. Compact open-weight VLMs run far faster but lag sharply on manipulation, while direct training over unconstrained coding obscures what drives generalist control. We study the action-and-feedback layer between a VLM and robot hardware, termed the Agent-Robot Interface (ARI), and uncover a bias-variance trade-off. Missing primitives or closed-loop feedback cause approximation bias, whereas redundant APIs and unconstrained coding inflate finite-data learning variance. Balancing both reveals an inverted-U effect of ARIs favoring a Minimal-Complete ARI (Min ARI) regime near expressivity saturation. Within this regime, manipulation reduces to core primitives governed by semantic-spatial grounding, 3D relative motion, and closed-loop self-correction, enabling zero-shot transfer to unseen benchmarks and physical robots. Guided by these findings, we introduce Lento 1.0, an open-weight RUA built on Qwen3.8-27B at a concrete Min ARI via pure-simulation closed-loop SFT on 6.6k trajectories without RL or real-robot data. Lento internalizes all three capabilities without explicit CoT over compact structured inputs and outputs. At runtime, RUAInfer combines cloud and cloud-edge acceleration to cut turn-to-turn latency. Across eight simulation benchmarks spanning four seen and six unseen splits, six general multimodal benchmarks, and three physical robots covering cluttered manipulation, disturbance recovery, and unseen tasks such as Sudoku, Lento outperforms open-weight RUAs and approaches GPT-6 Astra while preserving general knowledge, achieving 0.89s network-excluded real-world end-to-end latency, over 10x faster than GPT-6 Astra.

---

## 7. Residual Velocity Steering: Adapting Frozen Flow VLAs Beyond Demonstrations

**Authors:** Xinghua Guo, Tianxiao Bao, Xinrong Zheng, Mengyuan Zhang, Shibo He
**arXiv:** [2612.18383](https://arxiv.org/abs/2612.18383)
**Categories:** Robotics (cs.RO)

A few demonstrations often cover only a small part of the workspace in which a robot must act. We study whether a frozen vision-language-action (VLA) policy can use these demonstrations to correct its actions while continuing to respond to the current scene. We introduce Residual Velocity Steering (RVS), a training-free, inversion-free adaptation method for flow-based policies. For each demonstrated action chunk, RVS constructs a straight path between the chunk and a fixed noise sample. At each denoising step, it stores the difference between the known path velocity and the velocity predicted by the frozen policy. At deployment, the current observation selects nearby demonstrations and conditions the policy as it decodes the corrected action chunk. Building the bank requires only forward passes. With three demonstrations per task, RVS achieved 52.4% mean success across nine distribution shifts on six LIBERO-90 tasks, the highest mean among the frozen methods tested. Applying a residual correction only at the action endpoint reached 49.3%, and the paired confidence interval for the difference included zero. RVS and LoRA-Dual reached 69.3% and 65.9% on tasks with stronger nominal base performance, and 35.6% and 55.6% on tasks with weaker base performance. On a Franka FR3 pick-and-place task, adding a three-demonstration residual bank to a task-trained base policy raised success from 9/30 to 22/30 trials across three placement conditions.

---

## 8. Man in the Middle of the Robot: Action-in-Transit Attacks on Chunked Remote Vision-Language-Action Inference

**Authors:** Yichiet Aun, Yu Liang Lai, Juan Meng, ..., Fan Li, Jing Jie Tan
**arXiv:** [2612.17963](https://arxiv.org/abs/2612.17963)
**Categories:** Robotics (cs.RO); Cryptography and Security (cs.CR)

Remote vision-language-action (VLA) inference transmits action chunks that robots execute before receiving further policy feedback, exposing control to interference between prediction and execution. Whereas prior VLA attacks target model inputs, weights or training data, we evaluate five action-in-transit attacks -- delay, selective holding, replay, bounded modification, and message dropping -- on SmolVLA and $\pi_0$ in LIBERO. The core evaluation comprises 1,210 retained closed-loop episodes, plus delay-budget and held-out detector experiments. We distinguish time-delay attacks available to an on-path adversary under transport layer security (TLS) from content attacks requiring an unprotected link or compromised server. A persistent bias constrained by per-coordinate training-action bounds reduced SmolVLA task success from 0.87 to 0.17. Under synchronous execution with a fixed 280-step budget and excluding server computation, a 500 ms per-chunk delay reduced $\pi_0$ success from 0.97 to 0.20; allowing 280 moving steps in addition to waiting increased success to 0.90. Within $\pi_0$, doubling the actions executed per chunk roughly doubled the tolerated delay. Robot-local checks detected replay and bounded bias in 29/30 and 24/30 held-out SmolVLA episodes but only 11/30 delayed episodes; early warning degraded, and calibration was sensitive to atypical clean runs. On $\pi_0$, the checks detected only 5/30 replay and 3/30 bias episodes, each after 5 cm of deviation. Rejecting flagged chunks and re-requesting over the same link did not improve task completion, suggesting recovery independent of the attacked link. These results distinguish deadline exhaustion from trajectory deviation and expose limitations in the timeliness, calibration robustness, and policy transferability of the evaluated robot-local checks.

---

## 9. Gesture-in-the-Loop: Continuous and Compositional Human-Robot Interaction with Vision-Language-Action Policies

**Authors:** Deng Liang, Jiayin Deng, Gongxin Yao, ..., Lei Zhao, Baoping Cheng
**arXiv:** [2612.17870](https://arxiv.org/abs/2612.17870)
**Categories:** Robotics (cs.RO)

Executing a predefined task for a human is fundamentally different from interacting continuously with one. Despite advances in vision-language-action (VLA) models, how learned behaviors can be composed and adapted as human intentions and physical conditions evolve during execution remains underexplored. We introduce Gesture-in-the-Loop (GiL), a paradigm in which natural human gestures provide ongoing visual guidance to VLA policies, enabling online interaction switching under semantic dynamics and dynamic interaction matching under physical dynamics. Through atomic-to-compositional learning, unified VLA policies fine-tuned solely on independent atomic demonstrations generalize to interaction sequences and mid-execution switches unseen during fine-tuning, without explicit gesture classifiers or symbolic skill routing. Asynchronous inference and constrained feedforward-PD action-chunk stitching support responsive and continuous execution. We establish GiL-Bench, comprising 2,608 real-robot evaluation units across four VLA backbones and three interaction suites, supported by 3,074 recorded demonstrations. Experiments reveal a competence-adaptability gap: two backbones with identical static grasp success (82.3%) differ by 28.3 percentage points in mid-reach redirection. Across backbones, mean mid-execution gesture-switching success ranges from 81.3% to 95.3%, while reset-free four-gesture composition achieves 70.8%-87.5% success across all 24 tested permutations. Further results demonstrate adaptation to moving hands, direction-dependent contact switching, and improved task completion with asynchronous execution. Together, these findings highlight continuous interactive adaptation as a distinct dimension of VLA competence beyond fixed-goal task success.

---

## 10. NetVLA: Networked Vision-Language-Action Models for Coordinated Multi-Robot Manipulation

**Authors:** Jiahe Cao, Qiang Liu
**arXiv:** [2612.17748](https://arxiv.org/abs/2612.17748)
**Categories:** Robotics (cs.RO)

Coordinated manipulation among independently controlled robots requires shared task understanding and compatible action execution, under partial observations and evolving workspace dynamics. However, independently executed VLA policies lack a shared reasoning basis for consistent team coordination, whereas centralized joint-action policies make local action updates dependent on varying robot-server communication delays. In this paper, we propose NetVLA, a new networked VLA model for temporally and spatially coordinated multi-robot manipulation. The fundamental idea is to centralize team reasoning over a common scene representation on an edge server, while retaining robot-specific action generation in individual robots. We design a persistent 3D scene that fuses partial observations across robots and time, while preserving useful spatial evidence and limiting stale information. We adopt a shared reasoning backbone to produce common coordination information and robot-specific contexts, and develop local 3D action experts to generate individual action chunks. Moreover, we design a three-stage training procedure with complementary losses to align shared reasoning with local action generation and promote task coordination through collaboration-phase supervision. We evaluate NetVLA in RoboFactory involving two to four robots, where results show that NetVLA achieves 80.9% mean success, exceeding pi0.5 by 17.7 percentage points.

---

## 11. MCL-VLA: Multiple Choice Driving with Vision-Language-Action Models

**Authors:** Amaia Cardiel, Monika Wysoczańska, Sara Meziane, ..., Elias Ramzi, Eric Gaussier
**arXiv:** [2612.17896](https://arxiv.org/abs/2612.17896)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

A driving policy must commit to one trajectory at every step, often in ambiguous scenes where several behaviors are valid (e.g., braking now or a bit later). Most driving vision-language-action models (VLAs) predict this trajectory directly, imitating one expert per frame. The alternatives then stay implicit: the model does not compare them before acting, and its choice cannot be inspected. Prior work makes them explicit only in part. Chain-of-thought models can reason about alternatives but still regress a single action. Anchor-based planners score a large vocabulary of trajectories, fixed offline and identical in every scene. Diffusion and flow-matching heads sample a learned density with no guarantee of diverse samples or of identifiable modes. We introduce MCL-VLA, a driving VLA trained with Multiple Choice Learning: a short suffix of learnable queries predicts several trajectories in the same forward pass, while a winner-takes-all loss turns them into anchors that adapt to the scene. Scoring queries, read in the same pass, choose the trajectory to execute, for only 4% more time per step than a single-trajectory model. Without supervision on their roles, the hypotheses specialize by speed (fast, medium and slow), so the model's alternatives can be named and inspected. On the closed-loop Bench2Drive benchmark, MCL-VLA reaches the highest driving score and success rate among image-only VLAs. It also generalizes best among image-only methods in Fail2Drive, and transfers zero-shot to real-world scenes reconstructed in AlpaSim, where fine-tuning on real drives improves it further. Code and checkpoints will be released.

---
