# arXiv Daily Digest — 2026-12-04

**Mode:** direct
**Categories:** cs.AI, cs.LG, cs.RO, cs.CV
**Keywords:** VLA, RSI, RUA, agentic robot, self-improving robot, self-evolving robot, robot harness
**Papers found:** 31

---

## 1. StageGate-RSI: Stage-Decoupled Attribution and Statistically Gated Recursive Self-Improvement for Agentic Vulnerability Discovery

**Authors:** Jingyang Lu, Jingwei Zhang, Jialin Yu, ..., Yulong Zhang, Zhixian Yan
**arXiv:** [2612.06134](https://arxiv.org/abs/2612.06134)
**Categories:** Artificial Intelligence (cs.AI)

Autonomous vulnerability discovery agents powered by large language models (LLMs) hold promise for auditing production codebases, yet enabling them to recursively self-improve (RSI) from their own execution trajectories faces three obstacles: (i) historical benchmark contamination that leaks ground-truth labels or inverts pre/post-fix polarity; (ii) a post-fix specificity collapse, where end-to-end agents achieve high pre-fix recall (74.84%-76.96%) but near-random post-fix specificity (39.22%-43.12%); and (iii) high-variance stochastic optimization, where a 14%-15% per-sample trajectory flip rate causes naive reflective evolution to overfit validation noise or trade recall for specificity. We introduce StageGate-RSI, a framework for evaluating and recursively self-improving such agents. First, we construct two zero-leakage paired benchmarks (PairVuln-Multi, 203 commit pairs; PairVuln-Single, 1,241 commit pairs) via a five-stage automated curation pipeline. Second, we decouple Stage-1 hypothesis generation from Stage-2 agentic verification using Teacher-Forced Hypothesis Cards. Third, we design a seven-slot RSI outer loop featuring four-quadrant contrastive pair reflection and a pre-registered multi-gate statistical defense protocol. Stage-decoupled attribution reveals that 56.9% of end-to-end post-fix false positives on PairVuln-Single stem from Stage-1 post-fix topic shift; pre-fix hypothesis forcing lifts post-fix specificity by 32.36 percentage points to 75.48% and paired accuracy by 14.25 points to 73.23%. Under location-only cards, about 70% of Stage-2 post-fix false alarms pivot to unrelated secondary code smells. Finally, our gated RSI outer loop neutralizes the Winner's Curse and threshold shifts, achieving a confirmed 2.26 percentage point search gain and a 1.83 point held-out validation gain (6.67 points specificity) via section-bounded base rubric evolution.

---

## 2. S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models

**Authors:** Jiahang Bai, Leyang Wang, Zixuan Huang, ..., Erjin Zhou, Yixing Gao
**arXiv:** [2612.06133](https://arxiv.org/abs/2612.06133)
**Categories:** Artificial Intelligence (cs.AI)

Memory-augmented Vision-Language-Action (VLA) models hold strong promise for long-horizon robotic manipulation, yet their effectiveness remains limited by dual sparsity: (1) decisive visual cues are fleeting during execution, and (2) most demonstrated actions are predictable from the current view alone, causing standard action fine-tuning to erode historical readout and action reliance. To tackle this dual-sparsity challenge, we propose S$^2$Mem, a memory framework that enables VLA policies to retain, interpret, and actively act upon past visual evidence. Specifically, S$^2$Mem addresses this challenge through three key designs: (1) Multi-Scale Event Memory, which combines a recent visual window, discrete cosine transform (DCT)-encoded proprioceptive history, and a dynamic keyframe bank to retain critical frames at eviction using visual cues and retrospective motion; (2) Representation-Preserving Adaptation, which constrains Vision-Language Model (VLM) updates via Low-Rank Adaptation (LoRA) while fully adapting the action expert to preserve historical readout without auxiliary visual question answering (VQA) or subtask text supervision; and (3) Masked Past-Event Reconstruction, which trains memory queries to recover frozen DINOv2 features of masked historical events to compensate for sparse action supervision. Among the compared methods, S$^2$Mem achieves state-of-the-art performance, with success rates of 96.3% on RoboTwin-MeM, where it outperforms EventVLA by 21.1 percentage points (pp), as well as 85.3% on RMBench (+17.5 pp) and 80.9% across seven real-world settings on two bimanual platforms (+41.4 pp). Furthermore, counterfactual visual-history interventions yield 92.0% target-switch accuracy, confirming closed-loop reliance on past visual evidence.

---

## 3. SpikeRSI: Recursive Self-Improvement for Spiking Neural Network Design

**Authors:** Wangcheng Tao, Zhanglu Yan, Kaiwen Tang, Weng-Fai Wong
**arXiv:** [2612.05516](https://arxiv.org/abs/2612.05516)
**Categories:** Artificial Intelligence (cs.AI)

In recursive self-improvement (RSI), AI systems design better AI systems and improve how they design them. Spiking neural networks (SNNs) are ideal targets for RSI, because they respond quickly, serve diverse scenarios, offer a large design space, and train at low cost. Architecture, neuron dynamics, and temporal processing jointly define a spiking model, which is judged by both accuracy and synaptic operations (SynOps). Current neural architecture search for SNNs explores a predefined space, and program search with large language models (LLMs) uses an LLM as a variation operator inside a fixed evolutionary procedure. We present SpikeRSI, which brings RSI to SNN design. An agent improves complete spiking models together with the procedure that produces them. In a sighted search, the agent derives each change from spike-level reasoning about the trained models, for instance about the input spike rate and SynOps of each layer. The procedure includes screening runs, design rules, and plans, and later iterations inherit and refine it. Resource-aware objectives weigh accuracy against SynOps. A soft constraint trades one against the other, and a hard constraint caps SynOps. With the same initial model, LLM, and budget of 100 trained candidates, SpikeRSI outperforms EoH, FunSearch, and OpenArchEvo on four datasets under both constraints. Under the hard constraint, it improves the accuracy of the initial model by 6.5 to 19.7 points. Under the soft constraint, its selected models need 6% to 13% of the SynOps of the initial model. On CIFAR10-DVS, SpikeRSI also improves larger initial models with residual and transformer architectures.

---

## 4. Introspective Features for Failure Prediction in Vision-Language-Action Models

**Authors:** Ziyao Shangguan, Ann Song, Tesca Fitzgerald
**arXiv:** [2612.06308](https://arxiv.org/abs/2612.06308)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Machine Learning (cs.LG)

Existing approaches for failure prediction in vision-language-action models (VLAs) rely on information derived from policy inputs, outputs, and latent representations. However, the predictive value of relationships among internal signals, such as attention weights, value vectors, and hidden states, and their evolution during execution remains underexplored. We hypothesize that these patterns can support early and accurate prediction of a VLA's eventual failure. To capture these patterns, we introduce WAIT features, a set of hypothesis-driven introspective features organized around four categories: World Sensitivity, Attention-Attribution Agreement, Internal Coordination, and Temporal Consistency. We then learn temporal patterns over these features using episode-level outcome labels. Across three policy families and two LIBERO-based task settings, our models predict failures earlier and more accurately than existing methods and generalize to unseen tasks.

---

## 5. Language to Co-Design (L2D): Towards Self Evolving Robots

**Authors:** Kehlani Fay, Michael Tolley, Sha Yi, Xiaolong Wang
**arXiv:** [2612.06259](https://arxiv.org/abs/2612.06259)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Designing a robot requires expertise in both complex mechanics and control, and relies on slow cycles of guessing, prototyping, and testing to find where design and behavior align. This raises a fundamental question: can robot design be made as simple as describing what we want a robot to do? We present Language to Co-Design (L2D), a training-free co-design framework that turns a prompt and a starting robot into an optimized design and controller, along with manufacturable parts. L2D introduces 1) prompt-to-design proposals grounded in measured physics, where language decides what to change and simulation decides how much; 2) a general co-design space across arms, grippers, hands, quadrupeds, and humanoids, spanning kinematics, motors, added joints, and continuous contact shapes; and 3) a training-free path from prompt to fabrication, in which added parts are optimized under simulated loads, 3D printed, and deployed on hardware. We demonstrate L2D on 15 tasks across five robot families, with two tasks on real hardware. Real and simulation results are available on our project website.

---

## 6. DriveZip: Geometry- and Semantics-Guided Visual Token Compression for Driving Vision-Language-Action Models

**Authors:** Lin Sha, Qinghai Miao, Min Huang, ..., Haiyun Guo, Jinqiao Wang
**arXiv:** [2612.06007](https://arxiv.org/abs/2612.06007)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Artificial Intelligence (cs.AI)

High-resolution images and multi-view, multi-frame observations impose substantial inference costs on vision-language-action models for autonomous driving. Reducing these costs through visual token compression requires preserving planning-relevant information about traffic participants and drivable space, which involves two coupled decisions: how to select representative tokens and how to assign and aggregate source patches around them. To address this challenge, we introduce DriveZip, a geometry- and semantics-guided compression framework that operates within the vision transformer to reduce computation in subsequent visual blocks and the language model. For representative selection, DriveZip combines predicted actor and road support with visual diversity to prioritize driving-relevant regions while maintaining visual coverage. To construct informative representations around the selected tokens, it complements image-plane proximity with predicted relative depth for patch grouping and learns aggregation weights under the trajectory planning objective. At 10% post-compression token retention, DriveZip achieves the lowest average collision rates among the evaluated compression methods on both nuScenes planners. On NAVSIM, it achieves a Predictive Driver Model Score of 87.55, exceeding the strongest compression baseline by 3.28 points and retaining 95.2% of the uncompressed planner's score. On the evaluated NeuroNCAP rollouts, DriveZip obtains mean and macro scores of 2.22 and 2.07, compared with 2.14 and 2.02 for the uncompressed planner. Alongside these planning results, DriveZip delivers end-to-end speedups of $1.32$--$1.64\times$ across four inference configurations, including $1.40\times$ under SGLang compared with $1.18\times$ for the fastest compression baseline.

---

## 7. RSInfer: Re-architecting LLM Serving Engines for Fast, Safe, and Accountable Self-Improvement

**Authors:** Tianyuan Wu, Wei Gao, Ruibo Fan, ..., Yinghao Yu, Wei Wang
**arXiv:** [2612.05815](https://arxiv.org/abs/2612.05815)
**Categories:** Distributed, Parallel, and Cluster Computing (cs.DC); Artificial Intelligence (cs.AI)

In agent-driven Recursive Self-Improvement (RSI), coding agents iteratively probe, rewrite, and benchmark schedulers, caches, and GPU kernels on a live LLM serving engine every few minutes. Existing engines (vLLM, SGLang, DeepInfer) bind mutable code to context-bound GPU weights, memory pools, communicators, and CUDA graphs, forcing 1-15.5 min restarts across 1-4 GPUs, while in-place patching and host dynamic updaters silently replay stale graphs, deadlock lockstep collectives, or mask bugs behind residual warm state. We present RSInfer, an LLM serving engine re-architected for fast, safe, and accountable RSI. RSInfer keeps early GPU binding on the data plane while turning state ownership, bindings, and identity into statically checked control-plane contracts. A stable, domain-agnostic microkernel decouples resident state units from stateless logic units so all serving code reloads in place in seconds (fast); typed GPU bindings (live, by-address, by-value) drive minimal rebuilds under a TLA+-checked epoch-aligned multi-rank transaction (safe); and canonical state identities pair residue-free reverts with asynchronous cold-start verification (accountable). RSInfer commits 1-GPU code and configuration edits in 1.00-2.22 s (32x-99x faster than warm vLLM/SGLang restarts) and 4-GPU graph reloads in a 5.18 s median. Across 4-12 h autonomous campaigns on three 27B-1.0T models (1-4 GPUs), it blocks 12 silent-corrupting kernels, reverts regressions with zero HBM residue, and catches a warm-masked cold-start bug. All three evolved engines outperform SGLang and prefix-cached DeepInfer, reaching 19.0%-31.8% higher output throughput on unseen 256K AgentX traces and 1.74x higher peak throughput on colocated 1.0T MoE traffic.

---

## 8. Learning Task Completion: Unified Training for VLA and Egocentric Video

**Authors:** Binjie Zhang, Mike Zheng Shou
**arXiv:** [2612.05789](https://arxiv.org/abs/2612.05789)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Artificial Intelligence (cs.AI); Robotics (cs.RO)

Vision-language-action (VLA) policies and streaming egocentric video models must track task progress when recurring visual scenes correspond to different stages of completion. Under this visual-progress aliasing, robotic policies often grasp again after finishing every subgoal (over-acting) or halt one step short (premature stopping), while online video models miss sequential order errors. To address both failure modes, we propose CREST (Completion-Guided Representation and Event Supervision for Training), a unified training framework built on two core designs. First, Completion-Aligned Action Supervision (Action Alignment) turns verified training completions into explicit stopping targets and shorter goal-conditioned prefixes. Second, Event-Progress Memory Supervision (Event Supervision) trains causal memory on cumulative completed event counts via a lightweight training-only Event Probe alongside failed-attempt counterexamples and our Event-Segmented Memory (ESM). Removing the Event Probe after training adds zero inference parameters and zero floating-point operations (FLOPs) to the deployed backbone and task head. Across four robotic memory backbones, three rounds of pretrained VLA adaptation, and two egocentric mistake-detection benchmarks spanning CaptainCook4D and HoloAssist, CREST improves manipulation success, long-horizon video ranking, probability calibration, and non-counting spatial tasks.

---

## 9. Think Less, Act Better: Adaptive Reasoning for Vision-Language-Action Models

**Authors:** Simon Sukup, Albert Wilcox, Giuliano Albanese, ..., Marc Pollefeys, Oier Mees
**arXiv:** [2612.05733](https://arxiv.org/abs/2612.05733)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Computer Vision and Pattern Recognition (cs.CV); Machine Learning (cs.LG)

Robot chain-of-thought (CoT) reasoning can improve the performance and generalization of Vision-Language-Action (VLA) policies by generating intermediate reasoning before predicting actions. However, embodied CoT policies typically produce long, structured reasoning traces at every control step, substantially increasing inference latency even when many reasoning primitives are not relevant to the current state. To this end, we propose a novel offline approach for adaptive embodied reasoning that teaches a VLA when to reason, what to reason about and how much reasoning to generate at each control step. Starting from a full-reasoning policy, we use its own action predictions to identify compact, action-predictive reasoning traces and learn them through self-distillation while preserving action behavior. Extensive experiments across simulated benchmarks and real-world manipulation show that AWARE reduces generated reasoning primitives by up to 30% in simulation and by 40.85% on a real-world WidowX robot, while maintaining task success comparable to Full-Reasoning. We further find that its reasoning changes systematically across manipulation phases, adapting both how much it reasons and what it reasons about to the current control state. Finally, causal interventions demonstrate that this reasoning directly affects control: using otherwise correct reasoning at the wrong manipulation phase drops task success from 88% to 46%.

---

## 10. Levels of Embodied Intelligence: A Vision and Roadmap toward Self-Evolving Robots

**Authors:** Shiyu Huang, Junjie He, Lianrui Fan, ..., Ping Luo, Baoqiu Cui
**arXiv:** [2612.05701](https://arxiv.org/abs/2612.05701)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

We introduce Levels of Embodied Intelligence (LoEI), a six-level framework that describes how deployed embodied systems acquire and retain capabilities. The levels range from programmed control to improvement of the learning process itself, with task breadth reported alongside learning autonomy. Operating experience can change policies, executable skills, or persistent memory. A retained skill can improve later behavior even when the underlying model weights stay fixed. Our evaluation protocol measures gains on tasks held out from practice across operating periods, using a matched control with the updated weights, skills, or memory held fixed to estimate the effect of the update. A reporting template traces each retained update to its source and records the human effort involved in practice, resets, and approval. We audited public evidence for 24 selected systems. The reports document different parts of the learning cycle, from months of experience collection to skill gains within individual sessions. No system in the sample had public evidence that met the full criteria for sustained autonomous improvement, mainly because physical runs were short or lacked matched controls. The roadmap proposes experiments to compare learning in service with further offline training, test retention of earlier skills through self-initiated learning cycles, and assess revised learning procedures on fresh learners facing unfamiliar tasks. The comparisons account for computation, robot time, and human assistance.

---

## 11. What Transfers to Action: Linking VLM Capabilities to VLA Performance

**Authors:** Pengyu Yan, Yichen Zhu, Kaixuan Wang, ..., Ping Luo, Yu Zhang
**arXiv:** [2612.05699](https://arxiv.org/abs/2612.05699)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Robotic manipulation requires generalization across diverse tasks, objects, and scenes. To develop policies that generalize across these settings, researchers have sought to leverage world priors learned by vision-language models (VLMs) during pretraining, giving rise to the vision-language-action (VLA) paradigm. This raises two questions: Does stronger VLM performance correlate with better VLA performance? Do VLM capabilities persist through adaptation to influence action predictions? To answer these questions, we introduce \textbf{VLM-VLA}, a systematic study framework that connects VLM capabilities to downstream VLA performance. It comprises \textbf{VLM-VLA-Bench}, a benchmark for manipulation-relevant VLM capabilities, and \textbf{VLM-VLA-Analysis}, which combines correlation and intervention analyses. We evaluate VLMs' manipulation-relevant capabilities using our benchmark and train VLA policies with these models as backbones. We find that higher VLM scores can correspond to higher closed-loop success rates, suggesting that benchmark performance can help predict downstream VLA performance. To investigate the underlying mechanism, we use activation patching to show that counterfactual backbone features shift VLA action predictions toward their counterfactual counterparts. Moreover, a simple linear map from VLM channel locations associated with the selected capabilities partially predicts the locations of action-sensitive VLA channels. Together, our findings link VLM capabilities to downstream VLA performance and suggest that these capabilities persist through adaptation to shape action predictions.

---

## 12. Evidence-Grounded Trajectory Diagnosis for Robot Harness Improvement

**Authors:** Sida He, Lingxi Xie, Yunning Cao, ..., Jiacheng Shao, Qi Tian
**arXiv:** [2612.05648](https://arxiv.org/abs/2612.05648)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Improving a robot harness requires understanding not just whether an execution failed, but exactly what happened and why. We introduce a four-stage trajectory diagnosis workflow that (1) describes the full execution chronologically, (2) organizes physical events alongside task progress and planner decisions, (3) evaluates candidate causes against observable facts, and (4) verifies the report against the original evidence to fix errors and omissions. Its central rule is to preserve visible physical events while checking their causes and claims about the planner's knowledge separately. Evaluated on 193 newly collected RoboCasa365 failure trajectories across 44 tasks (with all methods given identical fixed images and execution records), our workflow achieves 94.52% main-process (MAIN) coverage and 88.05% local-change (LOCAL) coverage under AI review with method names hidden. These scores outperform Direct analysis by 4.00 and 8.18 percentage points, and a REFLECT-adapted baseline by 22.17 and 13.77 percentage points, with consistent gains on both familiar and unseen tasks. Adding the final verification stage (L4) cuts trajectories containing unsupported definite claims from eight to three while maintaining MAIN coverage and recovering missed local events. Case studies illustrate how this process recovers overlooked object movements and corrects overstatements about what the planner actually understood. Developed through human-guided, agent-assisted iteration and frozen after validation on held-out tasks, our workflow supplies structured diagnostic feedback for harness-level recursive self-improvement (RSI).

---

## 13. Pass-Critic: A Phase-Semantic Critic with Online-to-Offline Memory for Deployed Vision-Language-Action Policies

**Authors:** Jianheng Hu, Yunpeng Zhang, Dongfang Xu, ..., Shuai Shen, Yang Li
**arXiv:** [2612.05317](https://arxiv.org/abs/2612.05317)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Artificial Intelligence (cs.AI); Machine Learning (cs.LG); Robotics (cs.RO)

Vision-Language-Action (VLA) policies usually execute whatever a single decode proposes, so one out-of-phase action chunk can sink a long-horizon episode. Test-time selection over sampled candidate chunks offers a promising way to address this issue. However, most existing selectors compress every judgment into a single scalar score, making it difficult to determine whether a candidate should be delayed, skipped, or resampled. Moreover, judgments are discarded after use, so the same mistake may recur at the same stage in subsequent episodes. To overcome these limitations, we propose a closed-loop control framework that integrates semantic verification with experience reuse for more reliable and adaptive policy execution. Specifically, we propose a Phase-semantic Critic (Pass-Critic), which grounds each candidate chunk in the inferred task progress and classifies it into one of four states: Progressing, Premature, Redundant, or Infeasible. Only candidates verified as Progressing and passing a calibrated acceptance test are allowed to replace the default action chunk, while the other verdicts trigger their respective recovery procedures with bounded retries. We further propose an online-to-offline dual-memory mechanism, in which online memory records recent decisions and feedback during execution, while offline memory consolidates validated experiences across episodes for phase-aware candidate evaluation and generation. Extensive experiments across four manipulation benchmarks demonstrate the effectiveness of our framework. In particular, Pass-Critic improves the success rate of the $\pi_{0.5}$ policy by up to 15.0 percentage points, while Dual Memory further increases the success rate of a strong controller from 59.0% to 61.1%. The code is available at this https URL.

---

## 14. Generalized Residual Closure: A Unified Theory of Continual Learning and Recursive Self-Improvement

**Authors:** DongXu Li
**arXiv:** [2612.04596](https://arxiv.org/abs/2612.04596)
**Categories:** Machine Learning (cs.LG)

Continual learning becomes a single mathematical problem when a learning system is treated as a causal process that must keep its future-relevant relations usable while incorporating new interaction. We introduce Generalized Residual Closure (GRC), whose primitive is a contract-relative residual between a predicted joint continuation and the continuation returned by the world. A recursive semi-closed system maintains a callable relation kernel, an active expansion ring, a compressed closure memory, a recurrent state, and a representation language. Its memory stores closure-continuation kernels that preserve outputs, effects, successors, feedback, and the next update. The update is one minimal lawful closure operation. It transforms an existing relation, carries the system to a finer representation, or performs both. Task boundaries are optional metadata, and training, inference, memory, control, and architecture change are instances of one process. We give GRC-Continual, an implementation that wraps gradient, replay, retrieval, Bayesian, energy, diffusion, reinforcement-learning, and control solvers inside the same residual-routing and authorization loop. Existing methods arise as restricted coordinate, scale, or memory sectors of this kernel. The resulting theory supplies a direct contract-relative foundation for persistent learning, certified causal transport, and recursive self-improvement across model classes and system scales.

---

## 15. When Does a Small VLA Pay Off? A Controlled Study of SmolVLA and Diffusion Policy on PushT

**Authors:** Aniello Raffaele Patrone
**arXiv:** [2612.05650](https://arxiv.org/abs/2612.05650)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Machine Learning (cs.LG); Robotics (cs.RO)

Vision-language-action (VLA) models promise general robot policies built on pretrained vision-language models, but most results come from large GPUs, large datasets and multi-task benchmarks. We ask what a small pretrained VLA is worth on a single narrow task with a consumer GPU. We compare SmolVLA (450M parameters) with Diffusion Policy trained from scratch on PushT, using 100 evaluation episodes on fixed start positions, three training seeds for every headline configuration and paired significance tests. The answer depends on what is held equal and on how each method is configured. At equal training steps SmolVLA wins clearly (42% vs. 10% success) and needs fewer demonstrations. Its default recipe, however, keeps the vision encoder frozen: it collapses under pixel noise and without its training instruction, and at equal training compute Diffusion Policy matches it. Adapting only the vision encoder makes SmolVLA the most accurate and most robust policy in our study (68% success, 54-61% under perturbations) and at least as good as Diffusion Policy at equal compute. Conversely, Diffusion Policy's apparent inference cost disappears with a 10-step DDIM sampler (212 ms per action chunk on a laptop GPU). We release code, configurations and per-episode results.

---

## 16. PEACH: Grasping Fast, Accelerating Objects with a VLA and High-Speed Vision

**Authors:** Taiga Ohbe, Taku Senoo, Atsushi Konno
**arXiv:** [2612.05027](https://arxiv.org/abs/2612.05027)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV); Machine Learning (cs.LG)

Vision-language-action (VLA) models have recently been applied to moving objects, but they have mostly been evaluated at up to about 1 m/s, and faster objects have mainly been struck or caught in flight, which tolerates larger errors than grasping. Prior work reduces or compensates for inference latency; we hypothesize that perception remains the bottleneck: (H1) explicitly estimating the object's motion, which most VLAs and world action models (WAMs) lack, lets a policy match it despite latency, and (H2) high-rate observations fed directly to action generation keep this estimate fresh for fast, accelerating objects. Here, we propose PEACH: Perception-Enhanced Agile Control of VLAs with High-Speed Vision. It augments a pretrained VLA with a lightweight fast module that reads high-speed vision at hundreds of fps and encodes the object's motion state into a motion feature, and with an asynchronous flow-matching action expert that updates action chunks at about 100 Hz. In preliminary simulation experiments on conveyor grasping at 0.1-1.8 m/s and up to 2.5 m/s$^2$, PEACH outperforms all eight VLA and WAM baselines in every condition and at every speed, reaching 86.9% at constant speed versus 15.0% for the strongest baseline. Removing the motion feature reduces success to 11.7% (H1), and under acceleration, success falls from 88-89% at 250-500 fps to 72-74% at 50-100 fps (H2). We further plan to validate PEACH with a real robot arm and conveyor.

---

## 17. InSync: Aligning System 1 and System 2 in Agentic Robotics via Reinforcement Learning

**Authors:** Junwei Yu, Tsung-Han Wu, Zirui Wang, ..., XuDong Wang, Trevor Darrell
**arXiv:** [2612.04415](https://arxiv.org/abs/2612.04415)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV); Machine Learning (cs.LG)

Combining System 2 VLM planners with System 1 low-level policies is a powerful approach to agentic robotics. However, existing VLM planners often fail to track the outcomes of System 1 action execution, leading to commands that conflict with the current world state. To address this issue, we introduce InSync, the first reinforcement learning (RL) framework for agentic robotics to explicitly align System 2 planning with System 1 execution through turn-level feedback. InSync extends GRPO with a world-state verifier that provides rewards at two stages. Before execution, the verifier checks whether proposed commands account for expected state changes; after execution, it checks whether subsequent plans adapt to actual execution outcomes. The verifier is used only during training, so the planner requires no privileged world-state information at inference. Our framework supports a wide range of low-level policies, including symbolic skill executors, VLAs, and WAMs. Across EB-ALFRED and RoboLab-120, InSync consistently outperforms existing RL baselines with up to 4.5x better training efficiency than GRPO. Furthermore, InSync generalizes to unseen environments and tasks, achieving at least 1.3x higher task success and 3x fewer planning inconsistencies than prior agentic RL methods on EB-Habitat. It also transfers across low-level policies from $\pi_{0.5}$ to Cosmos3-Nano-Policy without further training.

---

## 18. LoopEngine: Recursive Self-Improvement of Generalist Robot Policies from Deployment Rollouts

**Authors:** Bofang Jia, Runxu He, Xinyang Song, ..., Wanhua Li, Ziwei Wang
**arXiv:** [2612.06147](https://arxiv.org/abs/2612.06147)
**Categories:** Robotics (cs.RO)

A deployed generalist robot policy continually produces rollouts that can be used to improve its performance. The key question is how to train on these rollouts when they mix successes and failures. Imitating only the successful rollouts gives limited gain because they reflect behavior the policy already performs, whereas failed rollouts reveal where the policy still needs to improve. Existing post-training methods typically use the failures through learned value models or quality scores, yet these estimates are noisy and judge each rollout in isolation. We introduce LoopEngine, a recursive post-training framework that efficiently improves a generalist policy from both its successful and failed rollouts using only binary task results. LoopEngine first imitates successful rollouts and then learns from failed rollouts by comparing each task result with those of the other rollouts in its group. This comparison also includes the previous round, so it can still give feedback when all current results are identical. The updated policy is redeployed to collect the next round. We evaluate LoopEngine across simulation benchmarks and real-world settings, where it consistently improves policy performance and enables effective post-training across both single-task and multitask manipulation settings.

---

## 19. SageVLA-A2: Zero-Shot Instruction Following with Unified Autoregressive Reasoning

**Authors:** Haoxiang Ma, Jiahao Jiang, Liqun He, ..., Yao Mu, Weinan Zhang
**arXiv:** [2612.06090](https://arxiv.org/abs/2612.06090)
**Categories:** Robotics (cs.RO)

How training data are organized shapes what a model learns. We introduce SageVLA-A2, an embodied foundation model centered on unified any-to-any autoregressive reasoning. Within one autoregressive vision-language backbone, \ours models long visual history, multimodal embodied reasoning, and discrete actions in a shared token space, paired with a lightweight flow-matching decoder for low-latency continuous control. Conditioned on historical frames, the backbone generates structured text reasoning over completed steps, scene state, and immediate subtasks, while modeling future images and actions in both forward and inverse orders to internalize physical dynamics and goal-directed planning. Trained on roughly 18,000 hours of robot demonstrations and three million multimodal question-answer pairs, a single checkpoint executes completely new manipulation tasks zero-shot on its pre-training robots, ARX-ACONE and ARX-LIFT2, across mostly unseen objects and randomized placements without task-specific post-training, and uses visual history to recover from failed grasps. It also adapts via fine-tuning to dexterous embodiments and video demonstrations, and performs well on X2Real, RoboDojo, and WET-OP Bench. We open-source the pretrained model and code.

---

## 20. Fast-RUA: Post-Training a Real-Time Robot-Use Agent

**Authors:** Yanjiang Guo, Haodong Yan, Zhide Zhong, ..., Haoang Li, Jianyu Chen
**arXiv:** [2612.06021](https://arxiv.org/abs/2612.06021)
**Categories:** Robotics (cs.RO)

Robot-use agents (RUAs) have demonstrated strong capabilities in robotic manipulation, yet two major barriers hinder their practical deployment: strong performance often relies on frontier proprietary models, and high inference latency can stretch the completion time of a single task to tens of minutes.
As an initial effort toward locally deployable, real-time robot-use agents, we introduce Fast-RUA, an agent based on an open-source model.
Our approach makes two key design choices. First, we observe that frontier models often perform extensive spatial reasoning and computation, including calculations involving camera intrinsics, extrinsics, and geometric relationships. We enable the model to directly invoke dedicated 3D perception tools to reduce this burden. Second, while reasoning is critical for strong performance, lengthy reasoning traces introduce substantial latency. We train a Qwen model to reason concisely through supervised fine-tuning (SFT) on expert traces with concise reasoning, followed by reinforcement learning (RL) in simulated environments. Together, the tool harness and concise expert traces shorten rollouts, accelerating RL training, and enable the agent to make tool calls in less than one second. On LIBERO, the Fast-RUA learning curve reaches 88.76\% after 30 RL updates in about 10 hours, above GPT-6 Astra's 80.6\% reference. On the held-out RoboLab benchmark, the base model achieves 20.0\%, and LIBERO RL improves paired zero-shot success from 42.1\% after SFT to 50.8\%. Fast-RUA also operates zero-shot in real time on long-horizon, real-world tasks.

---

## 21. Act with Sight, Verify by Touch: Adapting VLAs to Object Insertion via Tactile Memory Retrieval

**Authors:** Takuma Tsukakoshi, Yang-Sen Lin, Toshihiko Fukushima, Masashi Hamaya, Mai Nishimura
**arXiv:** [2612.05625](https://arxiv.org/abs/2612.05625)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) models remain brittle on contact-rich manipulation. Object insertion requires force and tactile feedback, which is absent from the image-action corpora that pretrain VLA models. We ask how to supply force and tactile modality to a pretrained VLA from tens of demonstrations. Fine-tuning the VLA alone is not sufficient: vision and language priors come from web-scale corpora, while each tactile sample requires a physical contact event on real hardware, so tens of demonstrations fall orders of magnitude short of what would shift the pretrained action distribution. The corrective motions within insertion settle in the tail of that distribution. To address this, we propose TACMI (TACtile Memory for Inspecting VLA Actions), a test-time verifier that supplies force and tactile feedback from outside the policy. TACMI stores tactile primitives from past demonstrations as force-tactile embeddings in a non-parametric memory, and re-ranks the candidate actions a policy generates by nearest-neighbor distance to the stored primitives under the current contact state. The policy never reads touch. On real-robot peg-in-hole insertion, we compare the fine-tuned VLA with and without the verifier. TACMI raises success from 65.6% to 84.4% on a demonstrated peg shape and from 18.8% to 75.0% on a shape absent from the memory. We believe that TACMI, a test-time verifier, is a promising route to equipping pretrained policies with modalities their pretraining never supplied.

---

## 22. CLOSURE-VLA: Narrow Visual States for Efficient Robot Policies

**Authors:** Youwen Xu, Yunjie Tan, Rongxiang Zeng, ..., Zhiyu Zhang, Yixian Li
**arXiv:** [2612.05230](https://arxiv.org/abs/2612.05230)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

Robot policies run hundreds of visual positions at full width each time they predict an action. CLOSURE-VLA allocates full-width computation and attention access separately. After a shared prefix, 64 visual positions stay wide and the other 448 carry independently updated 128-dimensional states at their original positions. We freeze the backbone and fit the narrow pathway on demonstrations using student-path readouts on OpenVLA-OFT, prefix key/value targets on flow policies, and action supervision on both. On OpenVLA-OFT, CLOSURE reaches 96.35% average LIBERO success versus 96.95% for dense, with a 1.91x decoder-trunk and 1.34x full-policy speedup. Against matched-prefix dense, full-policy speedups average 1.30x on $\pi_0$ and 1.31x on $\pi_{0.5}$. Success is 89.90% and 96.30%, compared with 93.10% and 96.75% for the native dense policies. On 400 paired $\pi_0$ starts, CLOSURE solves 362 episodes and spatial-PCA deletion at K88 solves 262. Their full-policy median latencies differ by at most 0.55 ms per suite on an A800. On $\pi_{0.5}$, CLOSURE solves 390/400 starts versus 341/400 for spatial-PCA deletion at K80, at an extra 7.47-7.94 ms per query.

---

## 23. Dual-Channel Human Intervention Learning and Variable Residual Authority for Frozen-VLA Residual RL

**Authors:** Shohei Kamiguchi, Fabio Cuccaro, Cristian C. Beltran Hernandez, Masashi Hamaya
**arXiv:** [2612.05206](https://arxiv.org/abs/2612.05206)
**Categories:** Robotics (cs.RO)

Pretrained vision-language-action (VLA) models can be adapted to a target environment with online reinforcement learning, but updating the large model during training is costly. Where inference and learning share a single GPU, a practical alternative is to finetune the VLA once, freeze it, and leave the remaining adaptation to two small learned components: a residual policy that proposes bounded edits to the frozen model's actions, and a critic that ranks the resulting candidates. Human interventions collected during that adaptation can enter the update at three structurally different places: the residual actor that proposes corrections, the critic that ranks them, and the bound on how far a correction may depart from the proposal it edits. This paper presents a framework that uses interventions at all three. Dual-Channel Human Intervention Learning (DC-HIL) supervises the residual with the operator's correction, expressed relative to the base proposal it replaced and projected into the currently admissible range, and separately lowers the value of the autonomous actions that preceded a takeover. Variable Residual Authority (VRA) learns the bound itself from how often the operator's corrections exceed it, with the entropy target adjusted so that the temperature does not chase the bound as it moves. On three real manipulation tasks DC-HIL + VRA outperforms an otherwise identical baseline that also collects human interventions but replays them as ordinary training data. The advantage persists when that baseline is run at the same, larger correction bound the learned authority reaches, indicating that the gain comes from how the interventions are used rather than from a wider bound alone.

---

## 24. CARE-VLA: Context-Aware Retrieval of Execution Experience for Agentic VLA Planning

**Authors:** Wei Wang, Lei Jia, Yang Luo, ..., Jingdong Wang, Mengmeng Wang
**arXiv:** [2612.05148](https://arxiv.org/abs/2612.05148)
**Categories:** Robotics (cs.RO)

Agentic vision-language-action (VLA) systems use external planners and execution memories to support frozen control policies. However, task- or episode-level memories do not directly align with local planning decisions, and irrelevant or redundant experience can distract the planner. We propose CARE-VLA, a training-free framework for context-aware retrieval of step-level execution experience. Its read-only multimodal bank links each primitive execution to its preceding context, outcome, and before-after observations, allowing local evidence to be retrieved across tasks and episodes. At each decision boundary, CARE-VLA filters records by execution-context compatibility, fuses task-and-context and visual rankings, and selects evidence with diverse next primitives and distinct source episodes. A compact Memory Card supplements the planner's original context without updating planner or VLA parameters. On LIBERO-Pro and RoboTwin C2R, CARE-VLA achieves success rates of 80.3% and 61.6%, exceeding the published Harness VLA results with the corresponding Codex planners by 8.1 and 3.6 percentage points. On LIBERO-Pro episodes successfully completed by both methods, it reduces average primitive executions by 8.9%. These results support step-level experience retrieval for improving frozen agentic VLA planning.

---

## 25. Diagnosis-Guided Recovery from Curriculum Stalls in Agentic Robot Reinforcement Learning

**Authors:** Hui Yang, Wei Sun, Licheng Zhong, Gim Hee Lee
**arXiv:** [2612.05022](https://arxiv.org/abs/2612.05022)
**Categories:** Robotics (cs.RO)

Robotic reinforcement learning often stalls at transitions between intermediate skills, but low task success alone reveals neither where progress breaks down nor how to restore it. This limited feedback makes reward repair difficult to target and assess since higher reward does not necessarily reflect progress toward the intended behavior. We introduce CADRE, an agentic framework that addresses this ambiguity through a curriculum of verifiable physical milestones. Each stage pairs a fixed behavioral target with an editable reward potential to separate what the policy must achieve from the learning signal used to guide it. This separation allows CADRE to use rollout and reward evidence to localize blocked physical transitions and revise the affected stage reward without changing the criterion for success. Candidate repairs start from a shared learner state and are evaluated against the unchanged milestone to compare their effects on physical progress. The selected repair supports continued training from previously learned behavior. The curriculum thus provides a common structure for locating failures and testing targeted interventions that restore progress toward the original task. The project page is available at this https URL.

---

## 26. PAT: A Local Physical Agent That Teaches Its Own VLA

**Authors:** Juyi Lin, Siyuan Ma, Yu Qi, ..., Geng Yuan, Yanzhi Wang
**arXiv:** [2612.04896](https://arxiv.org/abs/2612.04896)
**Categories:** Robotics (cs.RO); Computation and Language (cs.CL)

Vision-language-action (VLA) models follow language commands across many scenes, yet struggle with vague or knowledge-intensive instructions, multi-step tasks and recovery. A vision-language orchestrator that hands a VLA one subgoal at a time can follow such instructions, but the VLA is trained without it, and naively fine-tuning the VLA often lowers overall system success. We present PAT, a local physical agent that trains its VLA inside this hierarchy. Specifically, executor self-bootstrapping teaches the VLA to carry out the orchestrator's subgoals, and orchestrator distillation trains a local vision-language model to serve as the orchestrator so that the agent needs no cloud API. Across eight benchmarks in three simulators, PAT significantly outperforms the VLA alone by up to 21.5 pp. With the same distilled orchestrator, self-bootstrapping significantly lifts the agent over its frozen VLA by 8.0-13.1 pp on newly generated tasks, and by 7.8 pp without simulator success signals. A hierarchical agent can thus improve its VLA from its own successes without new expert demonstrations. Webiste: this https URL

---

## 27. Repair2Skill: A Vision-Language-Action Framework for Robotic Furniture Repair

**Authors:** Mukesh Mani Tripathi, Huang Xin, Qingqing Li
**arXiv:** [2612.04796](https://arxiv.org/abs/2612.04796)
**Categories:** Robotics (cs.RO)

Repair tasks differ fundamentally from robotic assembly, requiring fault localization, reverse dependency reasoning, and safe interaction with structurally degraded objects. While recent vision-language models have shown promise for high-level task reasoning, applying them to repair scenarios demands careful integration with perception, dependency modeling, and execution constraints. This paper presents Repair2Skill, a vision-language-action framework for robotic furniture repair that focuses on repair planning and simulation-based execution validation. The system detects damaged furniture components using a lightweight SSDLite-MobileNetV3 detector trained on procedurally generated synthetic damage data, constructs repair-oriented dependency graphs, and generates structured repair plans using a constrained large language model. Repair plans are restricted to a fixed action vocabulary and strict JSON schema to ensure deterministic parsing and feasibility. Generated plans are validated and visualized in a PyBullet simulation environment using kinematic action primitives, enabling interpretable verification of action ordering and dependency resolution without contact-rich physical manipulation. Experimental results demonstrate reliable part-damage association, achieving 76.8% mAP on real images, 100% valid repair plan generation under strict constraints, and stable simulation-based validation across diverse repair scenarios. These results suggest that lightweight, constrained vision-language pipelines can support autonomous repair planning in bounded domains and provide a foundation for future work on physically grounded robotic repair.

---

## 28. Seg-RSI: Harness-Tool Co-Evolution for Reasoning Segmentation

**Authors:** Xingyu Qian, Jiayang Xu, Yuelin Zhang, ..., Dan Shen, Wenbing Huang
**arXiv:** [2612.05647](https://arxiv.org/abs/2612.05647)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Agentic reasoning segmentation enables vision-language models (VLMs) to interact with segmentation tools through spatial prompts and iterative feedback. In such systems, segmentation failures can arise at multiple stages, including target localization, prompt generation, mask prediction, and candidate selection. However, existing approaches often optimize agent tool-use strategies or segmentation models in isolation, overlooking how changes in one component affect the other. The agent determines the prompts received by the tool, while the tool's outputs influence the agent's subsequent decisions. We propose Seg-RSI, a recursive Harness-Tool Co-Evolution framework that jointly improves an executable agent harness and a trainable segmentation tool while keeping the underlying VLM frozen. Specifically, Experience-Guided Harness Evolution diagnoses interaction failures from execution trajectories and revises the executable harness to improve the agent's tool-use behavior, while Agent-Conditioned Tool Evolution optimizes the segmentation tool using prompts generated by the evolved agent and ground-truth supervision. The updated system then generates new execution experience to guide the next round of evolution. Evolved on ReasonSeg, Seg-RSI achieves average gains of 4.77 percentage points in cIoU and 2.19 in gIoU across four reasoning segmentation benchmarks, improving both metrics on all four. Further evaluations show promising generalization to medical out-of-distribution benchmarks.

---

## 29. JPT-Pruner: Joint Patch-Token Pruning for Vision-Language-Action Models

**Authors:** Zhengxin Li, Chongzhen Tian, Hui Yuan, ..., Tao Zhou, Jinglin Zhang
**arXiv:** [2612.05108](https://arxiv.org/abs/2612.05108)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Visual pruning in vision-language-action (VLA) models faces a trade-off: pruning patches before the visual encoder (VE) reduces encoding cost but causes information loss, whereas pruning tokens before the large language model (LLM) better preserves task performance but leaves VE computation unchanged. To balance these trade-offs, we propose JPT-Pruner, a training-free framework that jointly prunes patches before the VE and tokens before the LLM using independent retention budgets, without modifying the VLA architecture. Specifically, we use the LLM attention maps from the previous observation to predict the patch and token importance maps of the current observation through inter-observation visual matching. The predicted importance maps guide both patch and token pruning without extra full-token inference passes. On four LIBERO suites with $\pi_{0.5}$, JPT-Pruner (token-only) saves 51.73% of average per-episode FLOPs with a success rate (SR) drop of only 0.02 percentage points; JPT-Pruner (patch-only) achieves the lowest VE cost; and JPT-Pruner (joint) nearly halves the unpruned model's VE cost with an SR drop of 0.40 percentage points. Latency measurements confirm full-pipeline speedups. Further evaluations on OpenVLA-OFT and a real robotic platform support the applicability of our method across models and in real-world settings. Code will be publicly released.

---

## 30. Coarse-to-Refine: Trajectory Self-Refinement in Single Autoregressive Pass for Driving VLA

**Authors:** Canyu Chen, Yuguang Yang, Jianing Pang, ..., Yan Wang, Baochang Zhang
**arXiv:** [2612.04922](https://arxiv.org/abs/2612.04922)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Vision-language-action (VLA) models have emerged as a promising paradigm for autonomous driving trajectory planning. While explicit test-time thinking has driven mainstream progress in Large Language Models (LLMs), how to effectively utilize reasoning in driving VLA remains unsettled. We revisit this gap through Coarse-to-Refine (C2R), a trajectory self-refinement framework for driving VLA that completes refinement in a single autoregressive pass. C2R first predicts a coarse trajectory, performs explicit reasoning over it, and then generates a refined trajectory autoregressively. We show that the refinement formulation itself drives Imitation Learning improvement while enabling Reinforcement Learning to utilize reasoning content for further optimization. C2R establishes VLA state-of-the-art performance across standard and challenging benchmarks, achieving 92.1 PDMS on NAVSIM v1, 90.4 EPDMS$^\dagger$ on NAVSIM v2, and 49.6 EPDMS on NavHard. EPDMS$^\dagger$ denotes the bug-fixed EPDMS metric released by the official repository of NAVSIM v2. Code: this https URL .

---

## 31. Look or Wait: Dispersion-Gated Sensor Acquisition for Driving Vision-Language-Action Models

**Authors:** Cigdem Kokenoz, Alkim Domeke, Christopher Salas, ..., Mert D. Pesé, Bing Li
**arXiv:** [2612.04672](https://arxiv.org/abs/2612.04672)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Driving vision-language-action (VLA) models commit to a trajectory from whatever sensors they are given, with no native signal that the stream is not enough. We ask whether that signal is already in the model: can its own sampling disagreement (dispersion, measured before acting) tell it when its sensors are insufficient, when to look or to wait, and which sensor to acquire? On a 10B driving VLA restricted to its forward camera, split-half dispersion predicts the committed plan's error across 768 held-out scenes (rho = +0.33) and, more usefully, where restoring the cameras pays: the camera gain grows from +0.58 to +1.49 m across dispersion quartiles. A calibrated threshold transfers to unseen clips, turning cameras on for 30% of frames while capturing 43% of the benefit; the same statistic drives deferral, closing 43% of the oracle risk-coverage gap; and a camera dose-response localizes the need to seeing further rather than wider: one added tele camera closes 86% of the late-horizon gap, two side cameras 34%. The loop replicates with LiDAR on a truncated-diffusion planner (NAVSIM), where dispersion beats the planner's own mode-based uncertainty, and two audits confirm the signal is information, not an order-statistics artifact. One statistic, read before acting, prices when to look, when to wait, and which sensor to turn on.

---
