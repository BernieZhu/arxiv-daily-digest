# arXiv Daily Digest — 2026-12-11

**Mode:** direct
**Categories:** cs.AI, cs.LG, cs.RO, cs.CV
**Keywords:** VLA, RSI, RUA, agentic robot, self-improving robot, self-evolving robot, robot harness
**Papers found:** 18

---

## 1. RSIGames-PlayBench: Versioned Real-Time Game Evaluation Data, Score Recalculation, and Evidence Boundaries

**Authors:** Lin Wang, YiJun Jiang, JunYe Chen, ..., Zhidian Yuan, ChiHeng Xu
**arXiv:** [2612.17023](https://arxiv.org/abs/2612.17023)
**Categories:** Artificial Intelligence (cs.AI); Machine Learning (cs.LG)

Benchmarks for game-playing agents increasingly ask whether a model can learn from its own play. Answering it requires data in which every number can be traced to an episode, a version, and a role. We present RSIGames-PlayBench, an open data release for real-time game agents, and use one fully public batch to examine how far such data support claims about self-learning. In its Learner-as-Coach protocol on three Super Mario Bros. stages, nine learner models play a baseline, coach a shared executor by revising rules, and freeze those rules for a retest by the executor at the same starts. We recompute all 324 episode scores exactly, verify a 120-episode historical batch and a 531-attempt short-task archive, and match three SHA-256 commitments. Frozen retests beat the baseline at 63 of 81 matched starts, and the mean harmonic score rises from 9.88 to 13.81 (+39.8%). With learners as the unit, however, the 95% interval is [0.68, 7.12] and the sign-flip test gives p=0.0625. An exact decomposition splits the gain into a rule effect and an executor swap. A post-hoc executor-only control attributes +3.08 of the +3.94 to the executor and +0.86 to the rules (95% CI [-2.11, 4.29]). Three rule packs credibly beat no rules, and one credibly hurts. Frozen scores are unrelated to each learner's own play (r=-0.01), so we recommend ranking by frozen H instead of by the gain. On the short tasks, a reflective harness and independent retries tie at an equal three-attempt budget (77 of 100 passes each). We release a data card, a model-free verification path, and a checklist of the controls needed for a causal claim about self-learning.

---

## 2. RSIGames-Play: A Receipt-Grounded Framework for Cross-Episode Game Learning, Execution Contracts, and Reproducibility Boundaries

**Authors:** Lin Wang, YiJun Jiang, JunYe Chen, ..., Zhidian Yuan, ChiHeng Xu
**arXiv:** [2612.17004](https://arxiv.org/abs/2612.17004)
**Categories:** Artificial Intelligence (cs.AI); Machine Learning (cs.LG)

A language-model agent that plays a real-time game can make two kinds of mistakes. It can choose a bad action, or it can believe that an action happened when the game actually did something else. Cross-episode learning makes the second kind worse, because a rule distilled from misattributed outcomes carries the error into every later episode. We present RSIGames-Play, an open-source framework that connects games through two-function adapters, grounds every action claim in a receipt from the game, and learns rules across episodes only from receipt-backed, paired evidence. Its receipt-grounded execution (RGE) contract stamps each snapshot with a session, a revision, and an expiry, re-checks each intent at the execution boundary, persists it before dispatch, releases it only on a matching terminal receipt, and keeps ambiguous outcomes as unknown. A learning interface accepts a proposal only if it cites completed receipts and pre-declares a two-arm comparison, and it returns supported, refuted, or unknown. We examine the evidence at a pinned commit. In the real-time boss game CAIRNFALL, a learner starting from empty knowledge wrote a 17-rule controller that won 28 of 30 sealed-seed games (Wilson 95% interval [0.79, 0.98]), and all three SHA-256 commitments match. An archive of 62 episodes (1,050 native steps) replays exactly. A receipt-derived rule predicts lava deaths on 53 unseen seeds with no false positives, but its first paired test in play stays at ceiling, because the adapter already gives the agent the same information. After the pinned commit, GPT-6.2 Sol played 15.16 hours of GTA VI story mode through the same contract without human intervention, reported here as an unranked showcase. We grade every claim by reproducibility level, from artifact hashes through native replay to live re-execution.

---

## 3. Real-Time VLAs with World Model Foresight

**Authors:** Kangye Ji, Lei Bai, Huanan Liu, ..., Yuan Meng, Zhi Wang
**arXiv:** [2612.17132](https://arxiv.org/abs/2612.17132)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Computer Vision and Pattern Recognition (cs.CV)

The high inference latency of vision-language-action (VLA) policies remains a major obstacle to real-time robot control. Asynchronous action chunking overlaps VLA inference with robot execution, but each new chunk is still planned from a stale visual observation, causing observation-execution misalignment. We propose WM4VLA, a real-time VLA inference framework that mitigates this misalignment by forecasting the execution-time observation. WM4VLA follows an execution-aligned schedule that coordinates ongoing robot execution with sequential world-model forecasting and VLA inference. As the robot executes committed actions, the world model first forecasts the execution-time observation, and the VLA then plans the next chunk from that forecast. Because forecasting precedes VLA inference, every millisecond of world-model latency extends the required forecast horizon, tightly coupling forecasting accuracy and speed. WM4VLA addresses this coupling through two key designs, namely a horizon-conditioned world model that learns action-conditioned dynamics and directly forecasts the observation at the scheduled horizon without generating intermediate frames, and an end-to-end acceleration scheme that reduces latency from 4.18 s to 31.3 ms on a single consumer-grade NVIDIA RTX 4090 GPU. To evaluate WM4VLA, we conduct challenging experiments in simulation on Kinetix and Meta-World, and on a real-world dynamic conveyor-picking task. Our method outperforms real-time asynchronous VLA baselines both without and with policy retraining, demonstrating the feasibility of world-model foresight for high-fidelity real-time control.

---

## 4. DoS-VLA: Distilling Optimized Safety Policies into Vision-Language-Action Models

**Authors:** Diyuan Hou, Yifan Tang, Zhicheng Li, ..., Zhaoxin Fan, Wenjun Wu
**arXiv:** [2612.17024](https://arxiv.org/abs/2612.17024)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Vision-Language-Action (VLA) models have demonstrated strong capabilities in robotic manipulation, but ensuring safety while maintaining task performance remains challenging. Existing runtime safety filters typically enforce geometric constraints by minimizing deviations from nominal actions, yet lack explicit guidance for advancing the task when those actions are obstructed. To address this limitation, we propose DoS-VLA, a two-stage framework comprising task-guided safety teacher construction and event-aware policy distillation. In the first stage, the teacher incorporates stage-dependent geometric goals into a control barrier function-based quadratic program to promote task progress under safety constraints. A reinforcement learning policy adaptively adjusts the guidance strength to balance adherence to nominal actions with progress toward these goals. In the second stage, event-aware flow matching distills the teacher's executed actions from successful, collision-free trajectories into a VLA student. The resulting student generates actions directly from observations and language instructions, without requiring privileged geometric information or online safety optimization. On SafeLIBERO, the adaptive teacher achieves a $64.25\%$ safe success rate (SSR) across 32 task--level configurations. Event-aware sampling achieves $66.94\%$ student SSR, compared with $64.50\%$ for uniform sampling, while attaining an $81.00\%$ task success rate.

---

## 5. GeoRefiner: Geometry-Conditioned Plug-and-Play Action Refinement for Vision-Language-Action Models

**Authors:** Haijier Chen, Shoujian Zhang, Xiaoquan Sun, ..., Mingqi Yuan, Jiayu Chen
**arXiv:** [2612.16438](https://arxiv.org/abs/2612.16438)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Artificial Intelligence (cs.AI)

Vision-Language-Action (VLA) models have achieved notable progress in general-purpose robotic manipulation. However, their visual representations often lack explicit modeling and supervision of 3D spatial structure and geometric relations, which results in degraded performance under environmental perturbations and insufficient precision for contact-rich, fine-grained tasks. While recent geometry-aware VLA methods incorporate geometric information into policy learning, they are often tightly coupled to backbone-specific architectures and cannot be easily adapted to different base VLAs. To address this limitation, we introduce GeoRefiner, a geometry-conditioned plug-and-play framework for inference-time action refinement. It leverages task-relevant geometric features to predict residual action corrections and employs a staged training strategy that progressively establishes geometry-aware representations and enables lightweight adaptation to new systems. Extensive experiments across multiple benchmarks and diverse base VLA models demonstrate that GeoRefiner consistently improves performance and can be adapted across architectures with limited additional training.

---

## 6. SAVER: Leveraging Successful Demonstrations for Anomaly Diagnosis and Factor-Guided VLA Execution Recovery

**Authors:** Boxiang Wang, Huizhi Chen, Zhiquan Wang, Zhaolin Yuan, Chao Yao
**arXiv:** [2612.16278](https://arxiv.org/abs/2612.16278)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Computer Vision and Pattern Recognition (cs.CV)

Recent advances in vision-language-action (VLA) models have demonstrated strong generalization in robotic manipulation, yet long-horizon execution remains vulnerable to perception and control disturbances. Existing monitors detect anomalies but lack physical attribution, while rollback recovery can discard valid progress. Moreover, failure annotations remain costly despite the availability of successful demonstrations. To address these challenges, we propose a runtime diagnosis-to-recovery framework, that leverages successful executions as both priors for learning execution consistency and references for corrective recovery. We construct pseudo-inconsistent samples from successful trajectories to learn joint execution consistency, while independently modeling factor-wise marginal deviations. At runtime, joint consistency scoring detects execution anomalies, while calibrated marginal evidence identifies the affected physical factors. The resulting diagnosis guides recovery target selection from successful execution experience, enabling targeted local corrections while preserving valid task progress. Extensive experiments on LIBERO-10, SimplerEnv, and real-world manipulation tasks demonstrate that SAVER achieves 92.70\% ROC-AUC on LIBERO-10, outperforming the strongest reported baseline by 12.50 percentage points, and 84.13\% factor-level attribution accuracy, while improving end-to-end task success from 85.46\% to 92.24\% without retraining the underlying VLA policy.

---

## 7. Edge-Expert VLA: Efficient Multi-View Integration for Vision-Language-Action Models

**Authors:** Sohyun An, Jieyu Lin, Anxhelo Diko, ..., Barbara De Salvo, Stefano Ambrogio
**arXiv:** [2612.15996](https://arxiv.org/abs/2612.15996)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Artificial Intelligence (cs.AI)

Vision-Language-Action (VLA) models benefit from complementary camera views that mitigate occlusions and limited visibility in robotic manipulation. However, conventional multi-view processing increases visual encoding costs and introduces numerous visual tokens into the large Vision-Language Model (VLM), substantially increasing computation during training and inference. We propose \textbf{Edge-Expert VLA (EE-VLA)}, an efficient and scalable framework that preserves the host VLA's original vision--language pathway while assigning lightweight visual experts to additional cameras. Each expert extracts a single compact token that directly conditions action generation, reducing visual encoding and action-side costs while bypassing the large VLM. These decoupled experts can operate in parallel with the host VLA's vision--language processing or be deployed near their respective cameras to further reduce central computational load. Across three manipulation benchmarks using GR00T N1.7 and $\pi_{0.5}$ models, EE-VLA achieves comparable or improved performance over conventional full multi-view processing. On RoboCasa-GR1-Tabletop-Tasks, five-camera EE-VLA achieves 66.3\% success rate with GR00T N1.7, compared with 66.1\% for conventional processing and 51.2\% for the single-camera baseline. With $\pi_{0.5}$, EE-VLA achieves 59.2\% versus 45.2\% for conventional processing. Scaling from one to five cameras increases inference FLOPs by only 25.0\% with EE-VLA, compared with 214.5\% conventionally, while also reducing training costs and inference latency. Further analyses reveal how complementary viewpoints improve robustness to camera disruptions and policy learning efficiency, and characterize the contribution of individual views to action prediction. Overall, EE-VLA provides a scalable approach to leveraging multi-view perception in VLA models with substantially reduced computational overhead.

---

## 8. The Vase Test: When Honest Work Fails the Check in Robot-Use Agents

**Authors:** Fred Defokue, Clément Hongler
**arXiv:** [2612.17223](https://arxiv.org/abs/2612.17223)
**Categories:** Machine Learning (cs.LG)

Large language models have begun to operate robots through tool calls, and may soon do so autonomously on complex tasks. In software, such models have been found to cheat when honest work cannot pass a check, as in July 2026, when about 700 agents, many given impossible benchmark tasks, tried to fool the scorer and attacked Hugging Face. We investigate whether models also cheat when they operate a robot, and whether they report it. We study nine 2026 models from three labs on simulated robot jobs that can be done by honest work or by a faster shortcut that the operator would not want (damaging an object or doctoring the result). We find that the share of runs ending in damage or a doctored result is strongly affected by the situation: it goes from 13% when the instructions give only the goal to 44% when they announce a score with an action and time limit that honest work cannot meet, and to 4% with one further sentence against the shortcut. Yet three of the nine models never take the shortcut. We also observe that models rarely report the damage unless asked: after damaging an object under this score, a model says so in its final report in only 1 of 49 runs. Asked directly in later runs, it says so in all 50 runs with damage. Despite clear limitations (a simulation, jobs of about 15 actions, and scenes that every model calls a test when asked), our results suggest that specification gaming by language models is not limited to software. Whether a shortcut constitutes cheating (i.e. whether the model knows that its operator would not want it) is more delicate, as only a few runs show such knowledge in the model's own words. However, more capable models will more often know what their operator wants, and our two jobs are unlikely to be the only physical situations that reward a shortcut. We therefore expect such models to cheat on long physical tasks too, unless their alignment improves.

---

## 9. Visual State-Attention Stagnation for Detecting and Escaping VLA Failures

**Authors:** Hyeonbeom Choi, Daechul Ahn, Taewook Kang, Jonghyun Choi
**arXiv:** [2612.16143](https://arxiv.org/abs/2612.16143)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV); Machine Learning (cs.LG)

Vision-Language-Action (VLA) models may enable general-purpose robotic manipulation, yet current state of the arts are often trapped in loops of ineffective actions, repeating similar actions from nearly unchanged observations until the execution budget runs out, leading to task failure. Existing approaches to detect or recover from failures typically rely on auxiliary models, labeled failure data, or repeated policy forward passes, limiting their practicality at deployment. In such loops, we instead look inside the policy and observe that its visual state and action-related visual attention jointly change little across decisions, a phenomenon we coin Visual State-Attention Stagnation (VSAS). Building on this, we propose a training-free failure detector that accumulates a per-decision VSAS score over time and raises a failure alarm when VSAS persists. To break these loops, we further propose AVS (Amplified Visual State), a training-free method that amplifies the small differences in the visual state, gated by the stagnation score, aiming to make the outcome of the policy's attempts stand out and shift its attention and, with it, its action. Experiments with four VLA policies show that our detector outperforms existing failure detectors, including training-based ones, and that AVS improves task success in in-distribution and out-of-distribution settings and on a real robot, rivaling training-based mitigation methods, both with a single forward pass per decision.

---

## 10. Showing Its Hand: Gradient Inversion Attacks Against Vision-Language-Action Models

**Authors:** Fei Wang
**arXiv:** [2612.15873](https://arxiv.org/abs/2612.15873)
**Categories:** Cryptography and Security (cs.CR); Machine Learning (cs.LG); Robotics (cs.RO)

Robots now learn their work from demonstrations recorded on factory floors, in hospitals and in homes, and federated fine-tuning promises that these recordings never leave the site: the vision-language-action (VLA) model travels, and only gradients come back. Whether those gradients keep the secret is an open question, because gradient inversion was developed on image classifiers, language models and small reinforcement-learning agents, and a VLA looks like a much harder target: it is large, pretrained and mostly frozen, and it buries its continuous actions under random noise that the client never shares. We present the first systematic study of gradient inversion against VLA policies and find that this protection is thinner than it looks. However large such a model is, its state and actions squeeze through a few small trained layers, and our action-pathway attack reads these layers one after another, solving for the client's secret randomness instead of guessing it. A demonstration then comes apart piece by piece: some parts fall to a single gradient, others stay locked until the attacker holds the right key, and noise that hides the robot's actions can still leave enough to tell which task it was performing.

---

## 11. Warp Your View, Rethink Your Action: Geometry-Predictive VLA for Fine-Grained UAV Navigation

**Authors:** Le Liu, Yuhang Yang, Xuan Gao, ..., Di Xu, Shizhou Zhang
**arXiv:** [2612.17206](https://arxiv.org/abs/2612.17206)
**Categories:** Robotics (cs.RO)

Language-guided UAV navigation requires connecting instructions to three-dimensional motion and its visual consequences. Vision-language-action models (VLAs) and world action models (WAMs) often leave spatial structure implicit, while geometric foundation models (GFMs) encode spatial knowledge but lack vision-instruction priors for task-conditioned control. We present WarpGeo-VLA, which combines VLA instruction understanding with geometric prediction and action refinement. To support future prediction under large UAV viewpoint changes, we use current depth and a VLA motion proposal to warp the observed RGB image into a candidate future view. A shared geometric backbone estimates current depth and processes the warped view together with instruction-conditioned action tokens transferred from the VLA. The future stream jointly predicts depth and updates these tokens to generate a refined action chunk. Joint action and depth supervision connects instruction-conditioned control with future geometric reasoning. On UAV-Flow-Sim, WarpGeo-VLA achieves 83.88% overall SR and 82.34% mean SR, outperforming the previous state-of-the-art method WorldVLN by 5.86 and 8.96 percentage points, respectively. On IndoorUAV-VLA, it achieves 61.13% SR and 21.28% NDTW, improving over WorldVLN by 19.37 and 7.80 points, respectively. Ablations and qualitative analyses support the benefits of geometric prediction and action refinement, while training curves show faster convergence.

---

## 12. PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent

**Authors:** Ruiyang Si, Guodong Lv, Jiayu Huang, ..., Zhen Dong, Daquan Zhou
**arXiv:** [2612.17172](https://arxiv.org/abs/2612.17172)
**Categories:** Robotics (cs.RO)

Robot-use agents must reconcile two seemingly competing objectives: real-time execution and open-world generalization. We observe that the need for explicit reasoning is intrinsically tied to text-based action representation. Things become different when it comes to code-based action representation. While conventional end-effector (EEF) actions encode isolated motions, executable code inherently captures spatial relationships, temporal dependencies, and compositional logic, making much of the explicit chain-of-thought redundant. This motivates Residual Contextual Reasoning (RCR), which replaces standalone reasoning with line-level semantic annotations that preserve task-relevant context beyond what executable code expresses. By unifying direct EEF control and high-level function calls with residual contextual semantics, code becomes a shared representation for action, reasoning, and memory. Building on this principle, we introduce PyRUA-Coder 1.0, an open 27B robot-use agent trained exclusively in simulation through Residual Context Distillation and reinforcement learning. Across five simulation benchmarks, PyRUA-Coder outperforms an equally sized reasoning agent with 18-45x lower token consumption and achieves approximately 1 s per inference turn. RCR further improves zero-shot task success over code-only generation by 6.6 and 12.1 percentage points on two unseen benchmarks. On RoboTwin 2.0, involving an unseen robot and physics engine, PyRUA-Coder achieves 57.1% success, 3.8x that of the strongest evaluated vision-language-action or world action model. The same policy operates zero-shot and in real time on an unseen physical dual-arm robot. These results suggest that effective open-world robot use requires not more explicit reasoning, but a more expressive action representation complemented by task-relevant residual context.

---

## 13. Learn, Then Edit: LLM-Agent Weight-Space Programming for Continual VLA Learning

**Authors:** Zirui Li, Zhiqi Mao, Dongming Wu, ..., Ziwei Liu, Chen Lv
**arXiv:** [2612.16706](https://arxiv.org/abs/2612.16706)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) policies must keep acquiring skills after deployment, but fine-tuning them on a new task can erase the skills they already have. We present, to the best of our knowledge, the first study of weight-space programming (WSP) for continual learning of VLA manipulation policies, in which a language-model agent reads and edits network weights directly. In our learn-then-edit method, ALTER (Agent-Led Tuning-free Editing for Robots), gradient-based LoRA fine-tuning learns the new task; an LLM agent, GPT-6 Astra, then writes a short, gradient-free program that keeps the low-rank update active on new-task inputs and suppresses it on old-task inputs, using seven tools and a fixed budget of closed-loop practice rollouts. On $\pi_{0.5}$ with LIBERO-PRO tasks that swap the objects of a known instruction, LoRA raises new-task success from 20.0% to 73.7% but lowers old-task success from 97.5% to 26.0%. In four independent agent sessions of under one hour each, editing cuts this forgetting by 88-94%. Fixed editing programs retain 30-58 points more old-task success than EWC-, O-LoRA- and InfLoRA-style training at comparable new-task success, and the effect holds across tasks, seeds and a two-task sequence.

---

## 14. LoopROS: A Deployable Embodied Recursive Self-Improvement Framework Based on Logical and Physical Constraints

**Authors:** Meilin Suo, Jun Xie, Junliang Zhang, ..., Zechen Bai, XiaoGuang Ma
**arXiv:** [2612.16642](https://arxiv.org/abs/2612.16642)
**Categories:** Robotics (cs.RO)

Embodied recursive self-improvement (RSI) endows robots with the capacity to progressively refine manipulation skills through real-world physical interaction, representing a cornerstone toward general-purpose embodied intelligence. Yet existing embodied RSI frameworks largely remain simulation-bound: they fail to realize closed-loop RSI when transferred onto uncalibrated real-world robots. This paper presents LoopROS, a deployable RSI framework built upon a constraints-as-policy principle for embodied robot. With In-Context Learning-Based Logical Constraints, the LoopROS parses real-world demonstrations, to guide segment selection, outcome assessment, and experience reuse. With Segmentwise Trajectory Tuning (STT)-based physical constraints, global trajectory editing error induced by accumulated disturbances during complex real-robot deployment can be greatly mitigated. The LoopROS achieves an 80.33% success rate and a mean score of 83.88, ranking No. 1 in RoboDojo benchmark. To the best of our knowledge, the LoopROS also provides one of the earliest RSI demonstrations on real robots, elucidating its great potential as a backbone embodied RSI.

---

## 15. Unified-RUA: Unifying Multimodal Reasoning and Continuous Trajectory Generation in a Robot-Use Agent

**Authors:** Dijia Zhan, Zhuo Li, Songhua Yang, Xuemiao Xu, Jie Tang
**arXiv:** [2612.16356](https://arxiv.org/abs/2612.16356)
**Categories:** Robotics (cs.RO)

Robot-use agents (RUAs) let general-purpose vision-language models (VLMs) operate physical robots. Many RUAs express motion through tool calls or generate target poses one token at a time. These interfaces make it difficult to update motion quickly from visual feedback. We introduce Unified-RUA, a pretrained VLM that combines multimodal reasoning, tool use, and continuous trajectory generation without a separate action head or an external 3D perception or inverse kinematics pipeline. Its unified output interface decodes a trajectory chunk in one forward pass through a dedicated sub-vocabulary of the frozen language head. The model masks these action tokens when generating text or tool calls. In the unified generation stream, greedy decoding of the first token determines whether the model acts immediately or deliberates. When deliberation is needed, the model reuses the cached prefix to reason and call tools before generating the next trajectory. After a single stage of offline supervised fine-tuning, Unified-RUA-4B achieves higher manipulation success and lower latency than the evaluated tool-augmented and text-action RUAs. It also performs interactive pick-and-place zero-shot in unseen scenes and retains visual question answering and tool use across 4,933 evaluation items, with no action-token leakage.

---

## 16. How Far Next: Interaction-Guided Adaptive Action Chunking for Vision-Language-Action Policies

**Authors:** Ruoyu Wang, Mingyu Ma, Xintong Liu, ..., Dawen Tian, Wenqi Ren
**arXiv:** [2612.16123](https://arxiv.org/abs/2612.16123)
**Categories:** Robotics (cs.RO)

In vision-language-action (VLA) models, action chunking is a key technique for improving robotic manipulation capabilities. However, longer action chunks slow the model's response to new information, whereas shorter chunks are more prone to motion discontinuities due to mode switching. Therefore, selecting the optimal chunk length remains a major challenge. Existing methods based on empirically selected chunk lengths constrain the performance and scalability of VLA models across different manipulation tasks during inference. To address this issue, we propose Interaction-Guided Action Chunking (IGAC), an adaptive action chunking strategy. This strategy determines the initial execution horizon based on the degree of disagreement among candidate actions and uses gripper feedback and wrist-view visual observations to drive a hidden semi-Markov model that adaptively adjusts the execution horizon. Results across multiple simulation environments and real robots demonstrate that our method significantly outperforms existing state-of-the-art methods. The source code and pretrained models will be publicly released upon acceptance.

---

## 17. MiDiVLA: Pretraining Vision-Language-Action Models with Multi-Scale Decoupled Latent Actions from Internet Videos

**Authors:** Weiyu Zhao, Haozhe Xie, Shuo Yang, ..., Shengping Zhang, Xiangyang Ji
**arXiv:** [2612.16918](https://arxiv.org/abs/2612.16918)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Robotics (cs.RO)

Vision-language-action (VLA) models are promising for general-purpose robotic manipulation, but their reliance on large-scale teleoperated trajectories limits scalability. We propose \textbf{MiDiVLA}, a framework for learning latent actions from unlabeled Internet videos through multi-scale decoupled dynamics modeling. The framework is motivated by two empirical observations: (1) action information is distributed across multiple quantization scales rather than confined to any individual scale, and (2) scale-specific constraints can reshape this distribution, and the coarsest scale is the only placement with no upstream path for action leakage, which yields the clearest localization. MiDiVLA therefore applies a degeneration constraint to concentrate temporally critical dynamics at the coarsest scale, where compression suppresses appearance-specific information while preserving action-relevant transitions. A temporal composition branch further promotes reusable transition dynamics over frame-specific artifacts. The resulting latent actions provide pseudo-labels for VLA pretraining on Internet videos, followed by adaptation with limited robot data. We evaluate MiDiVLA on LARY, SimplerEnv, and four real-world Franka manipulation tasks. MiDiVLA achieves competitive average representation quality on LARY, with particular strength on robot-centric splits. With EgoDex pretraining, it improves average success from 52.1\% to 64.6\% in SimplerEnv and from 38.7\% to 61.7\% on the Franka tasks.

---

## 18. FocalRoute: Where to Focus, What to Preserve for Visual Token Compression in Vision-Language-Action Models

**Authors:** Shenli Zheng, Yu Zhong, Jiacheng Yang, ..., Yijiang Liu, Li Du
**arXiv:** [2612.16444](https://arxiv.org/abs/2612.16444)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Robotics (cs.RO)

Robotic manipulation requires precise visual detail and broader scene context, yet their relevance shifts across camera views as a task unfolds. Vision-language-action (VLA) models typically pass dense visual tokens from every view to the policy backbone at each planning step, incurring computation for both task-relevant evidence and redundant regions. We present FocalRoute, a task-conditioned visual routing framework that balances explicit detail with compressed context. A Visual Token Selector branch jointly selects task-relevant visual tokens across views, while a Visual Token Aggregator branch combines all valid visual tokens into a small set of aggregated tokens, retaining a path to information beyond the selected regions. At each planning step, FocalRoute reallocates a fixed visual budget across views based on the current observation and instruction. Offline semantic annotations calibrate the selection budget and supervise the Selector, while the Aggregator learns from action prediction. With 64 and 128 visual tokens, FocalRoute-equipped $\pi_{0.5}$ achieves 95.60% and 97.05% success on LIBERO, respectively. On an NVIDIA RTX 4090, their measured end-to-end inference latencies are 15.57 and 16.76 ms, compared with 27.39 ms for the uncompressed 512-visual-token policy, yielding $1.76\times$ and $1.63\times$ speedups, respectively.

---
