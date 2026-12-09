# arXiv Daily Digest — 2026-12-08

**Mode:** direct
**Categories:** cs.AI, cs.LG, cs.RO, cs.CV
**Keywords:** VLA, RSI, RUA, agentic robot, self-improving robot, self-evolving robot, robot harness
**Papers found:** 37

---

## 1. Armil: Verifiable Recursive Self-Improvement of AI Infrastructure

**Authors:** Xingyu Yi, Chen Zhao, Yunshen Zhou, Xin Guo
**arXiv:** [2612.11567](https://arxiv.org/abs/2612.11567)
**Categories:** Artificial Intelligence (cs.AI); Distributed, Parallel, and Cluster Computing (cs.DC); Machine Learning (cs.LG)

Large language models can now optimize the kernels and runtimes that execute them, enabling an optimizer to accelerate its own infrastructure across rounds. Yet when a model runs on and inherits its own modifications, gating promotions solely by aggregate metrics admits silent numerical errors that corrupt the baseline and lock out later repairs. We introduce Armil, a system for verifiable recursive self-improvement (VRSI). In Armil, a self-hosted optimizer improves its own execution stack and continues on each promoted version only after independent operator verification by Aritheia and promotion by Armil's automated controller. In serving, DeepSeek V4.1 Flash ran on and autonomously improved its own eight-GPU stack across 11 promoted versions while preserving a 1M-token context. Throughput rose 10.17x under adaptive trial lengths (75.40 to 766.51 correct answers per minute at concurrency 128), and replay time across 128 of the optimizer's own tasks fell by 88.5% (493.3 to 56.7 s, 8.70x). In training, Claude Fable 5.1 accelerated two of four TPU workloads by 1.61x to 1.64x while passing gradient and validation-loss checks. On VRSI-Bench, four controlled faulty candidates passed replay or output tolerances but failed Aritheia, while both accepted the valid fusion. Across three generations, replay screening promoted a faulty backward kernel and its compiled form, then rejected the correct repair at 0.96x speed, raising final validation loss by 9.1-9.5%, whereas Aritheia rejected the fault in generation 1 and matched baseline loss. Together, these results show that pairing closed-loop self-hosted optimization with independent verification and automated promotion enables an optimizer to safely compound its own execution speed across generations.

---

## 2. RSI4S-Bench: Benchmarking Recursive Self-Improvement for Science

**Authors:** Munan Ning, Yuwei Niu, Hao Li, ..., Yonghong Tian, Li Yuan
**arXiv:** [2612.10785](https://arxiv.org/abs/2612.10785)
**Categories:** Artificial Intelligence (cs.AI); Machine Learning (cs.LG)

Long-horizon scientific research requires AI agents that collect data, run experiments, and refine their methods. Recursive self-improvement (RSI) extends this capability from improving scientific solutions to improving the programs that produce them, including the self-improver itself. However, how well current models can do this in science remains unclear: existing benchmarks either fix the agent design or study RSI in machine learning and robotics. We introduce RSI4S-Bench, a benchmark for evaluating RSI across 48 research projects in five scientific domains. Agents start with limited data, request more labels or experiments along the way, and revise their research programs under a shared budget. We evaluate three levels, with a Meta Agent as the self-improver: improving the research program under a fixed Meta Agent (L3), letting the Meta Agent modify itself (L4), and transferring evolved agents to new tasks (L5). Across seven LLMs (three proprietary and four open-weight), frontier proprietary models lead overall: Gemini-4-Argon tops L3 and L4 (86% L3 win share versus at most 52% for open-weight models), while Qwen4-Max leads in medicine and at L5. Trajectory analysis shows that Gemini-4-Argon acquires labels in stages and builds new scientific representations, whereas Deepseek-4.1-Flash keeps refining its current method. Yet no model reliably improves how it does research: self-modification (L4) brings no net gain over L3 for strong or weak models, and transfer (L5) improves only 22 of 42 downstream comparisons, one of six for Gemini-4-Argon. Performing research well and improving how one performs research are thus distinct capabilities, and RSI4S-Bench measures both. Code and benchmark are available at this https URL.

---

## 3. Anydev-Auto: A Self-Improving System, from Human-in-the-Loop to Fully Automatic. Recursive Self-Improvement for AI Inference Infrastructure

**Authors:** Liang Su, David Chen, Jason Li, Kevin Guo, Teresa Lv
**arXiv:** [2612.10445](https://arxiv.org/abs/2612.10445)
**Categories:** Artificial Intelligence (cs.AI); Robotics (cs.RO)

Recursive self-improvement (RSI) for AI infrastructure asks whether AI agents can improve the software that AI models run on. We present Anydev-Auto, a self-improving system for Physical AI inference infrastructure built from a coding worker agent, a Verified Harness and an RSI loop. Within each optimization run, the worker searches and measures runtime changes on the open-source FlashRT engine. A stateful Verifier checks evidence, restores experimental context after compaction and controls task exit. Across runs, a cognitive RSI agent diagnoses guidance gaps, writes general Verifier rules and tests revisions in offline paired replay before human approval. On LingBot-VA and NVIDIA Jetson AGX Thor, the worker alone reaches a 3.37x speedup over BF16, adding the Verified Harness reaches 4.86x, and the full system with RSI reaches 10.1x (920.9 ms) with 100% native CUDA Graph execution. In controlled tests from a fixed runtime snapshot, the RSI-evolved Verifier yields an engine 1.97x faster than an early Verifier and 2.27x faster than the same frontier agent without guidance. Other deployments achieve 5.29x over BF16 on FLUX 3 Action (RTX 5090), 6.49x over PyTorch and 2.45x over TensorRT on pi_0.5 (Thor), and 26.07x over OpenPI on pi_0.5 (RTX 5090). Reusing RSI experience on Deformable DETR reduces input tokens by 94.5%; one optimization run costs roughly $110-$125 in API fees. The cognitive RSI agent's adopted revision corrects two previously missed checks while preserving six earlier decisions. Human approval remains before deployment of harness revisions. These results demonstrate RSI across inference optimization and the harness that guides it.

---

## 4. Bridge-WAM: Bridging Predictive World Modeling and One-Step Vision-Language-Action Control

**Authors:** Yan Zhang, Zhiqiang Dong, Rongjian Xu, Kun Li, Guoqiang Wu
**arXiv:** [2612.10340](https://arxiv.org/abs/2612.10340)
**Categories:** Artificial Intelligence (cs.AI); Robotics (cs.RO)

Reducing action-generation steps is useful only if a robot policy retains high task success. We present Bridge-WAM, a framework for one-step vision-language-action control that combines predictive visual training with interval-based action generation. During adaptation, an auxiliary image expert predicts visual latents at multiple future horizons alongside an action expert. The experts share current-observation context, while a structured attention mask keeps future visual tokens outside the action path. To reduce iterative sampling cost, both branches learn MeanFlow interval velocities. Motivated by the evolution of future observations from the current scene, we center their Gaussian sources on current visual latents and available action context, respectively. Visual supervision shapes the shared representation during training. At deployment, the policy uses only the context and action expert. Using LoRA adaptation of pretrained weights and training of added modules, Bridge-WAM achieves 98.5% average success across four LIBERO suites with one action-expert call and 174.471 ms median full-pipeline latency on an RTX 3090. Our ten-step LoRA-adapted pi0.5 reference records 86.75% success and 526.721 ms latency. The one-step operating point thus combines 11.75 percentage points higher recorded success with 66.9% lower median latency. Flow-matching comparisons assess performance across sampling budgets. RoboTwin and a real-robot paper-cup task further characterize deployment scope.

---

## 5. GameRecon: Benchmarking and Advancing Interactive World Reconstruction through Recursive Self-Improvement

**Authors:** Hongmin Zhan, Fanrui Zhang, Guoxin Wang, ..., Zheng-Jun Zha, Kaipeng Zhang
**arXiv:** [2612.08539](https://arxiv.org/abs/2612.08539)
**Categories:** Artificial Intelligence (cs.AI); Computer Vision and Pattern Recognition (cs.CV)

Games provide controllable microcosms of the real world, where reconstruction requires recovering visual appearance and the complex dynamics governing action-driven evolution. We introduce GameRecon-Bench, a benchmark comprising 32 games implemented using browser-based technologies, this http URL, and Godot, where multimodal agents use a unified action-observation interface to explore reference games without source-code access and reconstruct offline-runnable replicas within a fixed time budget. To assess reconstruction fidelity, we develop a function-aware evaluation framework based on game-specific semantic trees that organize runtime, visual, and source-code evidence into hierarchical functional criteria. The framework systematically evaluates reconstruction quality along two complementary dimensions, Intrinsic Logic and External Rendering, while providing fine-grained, function-level feedback. Evaluations across ten model-harness configurations reveal that reconstructing game progression and outcomes remains more challenging than session control and recovery, with mean scores of 47.50 and 60.03, respectively. To address these limitations, we propose ReconEvolve-rsi, a recursive self-improvement framework that operates without updating model weights. Through dual-loop optimization, it jointly evolves exploration and construction strategies and the mechanism that generates them. On eight held-out games, ReconEvolve-rsi improves Intrinsic Logic and External Rendering scores by 17.62 and 31.45 points, respectively, over the initial agent, outperforming a time-matched control. Together, GameRecon-Bench and ReconEvolve-rsi provide a systematic framework for evaluating and improving interactive world reconstruction, demonstrating that function-level feedback can drive improvements that generalize to unseen games.

---

## 6. RUAcc-3D: Toward Practical Robot-Use Agents via Chip and Harness Co-Design

**Authors:** Dongzhan Zhou, Xinchi Zhou, Ming Yang, ..., Wanli Ouyang, Weinan Zhang
**arXiv:** [2612.11103](https://arxiv.org/abs/2612.11103)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Robot-use agents (RUAs) built on large language models solve diverse manipulation tasks without task-specific training, but remain too slow for practical deployment: a single episode often takes tens of minutes, with roughly 80% of total time spent in single-stream token decoding. Optimizing the agent harness alone cannot deliver deployable speed without dedicated low-latency serving. We therefore co-design both the accelerator and the agent harness around this memory-bandwidth bottleneck. On the chip side, we design RUAcc-3D, a realizable 3D-stacked accelerator placing DRAM directly above 128 cores (64 TB/s), paired with co-designed kernels that sustain over 96% of 3D DRAM bandwidth in decode and up to 67.8% whole-chip Tensor MFU in prefill; in architectural simulation, it decodes one stream at about 3,300 tokens per second across contexts up to 640K tokens and retains 85% of its decode speed at one third of its compute-clock frequency. Because decode still dominates on RUAcc-3D, we pair it with a general, stateless tool layer that computes geometry from public observations, refuses unsafe or unreachable actions before execution, and stabilizes low-level motion inside the executor. Evaluated on open-weight DeepSeek-V4.1-Flash, the tool layer raises RoboDojo leaderboard success rate from 11.1% to 29.4% while cutting decode tokens per success by 65%. Combined with RUAcc-3D, inference time per successful task drops on RoboDojo from about 160 minutes on the official API to about 8 minutes on RUAcc-3D and under 3 minutes with the tool layer (56.4x total speedup), and on LIBERO-Pro from about 11 minutes to under half a minute (22.2x total speedup).

---

## 7. Making Self-Play Generalize for LLM Recursive Self-Improvement

**Authors:** Xiaoxian Duan
**arXiv:** [2612.09570](https://arxiv.org/abs/2612.09570)
**Categories:** Machine Learning (cs.LG); Artificial Intelligence (cs.AI); Machine Learning (stat.ML)

Autonomous self-play offers a scalable path beyond human-curated data for LLM recursive self-improvement (RSI), yet existing methods reward proposers solely for matching an intermediate solver pass rate (~50%). We show that this difficulty-only objective suffers from directional blindness: under binary policy-gradient updates, pass rate controls only the reward-variance prefactor $\sqrt{p(1-p)}$ (which cancels under GRPO advantage normalization) while imposing zero constraint on alignment with out-of-distribution (OOD) target gradients. We introduce Generalization-Rewarded Self-Play (GRSP), a domain-agnostic RSI paradigm that rewards a direct cross-task generalization signal $R_{\mathrm{gen}}$: the Top-$k$ tail log-probability gain induced on unseen hard frontier probes via a shared-prefix KV-cache. Theoretically, $R_{\mathrm{gen}}$ acts as a forward meta-gradient proxy (validated against depth-spanning attention fast-weight gradients across 12 evenly spaced layers of all 36 blocks at ~100x lower cost: $r=+0.407, p=1.8\times 10^{-4}$), and our Sparse-Transfer Dilution Law shows why full-panel averaging collapses as $s/\sqrt{M} \to 0$ while Top-$k$ truncation preserves $\Omega(\sqrt{M/s})$ SNR. Evaluated on mathematical and coding testbeds over 5 rounds, GRSP lifts 5-benchmark math OOD average on Qwen3-8B from 45.83% to 62.80% (+7.14% over R-Zero, surpassing 10-round R-Zero in half the rounds), transfers to GLM-4-9B-0414 (+6.56% over R-Zero), code self-play (+3.80% over AZR), zero-human self-bootstrapped probes (65.40%), and code-guided math (60.38%), while scaling collapse-free over 23 rounds to 66.00% math, 67.98% zero-shot code, and 80.0%/66.7% AIME 24/25 Pass@32.

---

## 8. EvoTac-VLA: Unifying Interaction Foresight and Contact Dynamics Awareness for Visuotactile Manipulation

**Authors:** Leyang Wang, Yi Wang, Jiahang Bai, ..., Erjin Zhou, Jikai Wang
**arXiv:** [2612.09116](https://arxiv.org/abs/2612.09116)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Contact-rich manipulation entails the co-evolution of visual scene changes, local contact evolution, and continuous action execution within a high-dimensional Interaction Evolution Space (IES). However, existing Vision-Tactile-Language-Action (VTLA) policies rely on reactive action prediction from instantaneous observations, suffering from two critical limitations during rapid contact transitions: (1) lack of future contact anticipation to prevent trajectory drift before reactive feedback arrives, (2) absence of historical contact dynamics to disambiguate ongoing force trends from a single static tactile frame. Inspired by human sensorimotor integration, we propose EvoTac-VLA to model action generation within a unified IES. Specifically, we design the Predictive Action Expert, which embeds learnable tactile and visual foresight tokens inside the Action Expert, allowing denoising action tokens to unidirectionally read out future interaction representations under an asymmetric attention mask. To further ground action generation in historical contact dynamics, we introduce a dedicated Tac-Dynamics Understanding Expert that encodes short-term tactile history under 3D force and force-variation supervision to capture contact evolution trends. Extensive simulation and real-world evaluations demonstrate the superiority of EvoTac-VLA, which achieves average success rates of 83.50% on UniVTAC, 70.16% on OpenViTac, and 77.3% across five real-world manipulation tasks, outperforming FTP-1 by 16.83, 9.50, and 25.3 percentage points.

---

## 9. SteeringRSI: Self-Improving Steering for Persistent Deployment of Generalist Robot Policies

**Authors:** Zhuo Li, Zheng Sun, Dijia Zhan, ..., Zhipeng Dong, Fei Chen
**arXiv:** [2612.08756](https://arxiv.org/abs/2612.08756)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Inference-time steering adapts pretrained generalist robot policies to deployment tasks by evaluating and refining candidate actions before execution. However, existing methods typically adapt independently to each deployment and incur the adaptation cost again when similar deployment conditions arise. We introduce SteeringRSI, an agentic self-improving system that turns independent adaptation experience into steering skills that robots can reuse for subsequent deployments. SteeringRSI adapts a frozen generalist policy through three levels of evolution. It first steers the policy toward the task objective through action evolution, then uses execution feedback to improve the current steering strategy, and finally distills the resulting steering knowledge into reusable skills. Our evaluation spans two simulation benchmarks (LIBERO-Pro and RoboDojo) and two physical platforms. In simulation, SteeringRSI achieved the highest average task success among the evaluated methods for each of the three frozen policies. With inherited steering skills, it completed held-out tasks before any target-task strategy update. On physical robots, zero-shot success was higher with simulation-derived skills than with an empty library for both tasks on both platforms. Overall, SteeringRSI enables steering across deployments and takes a step toward the long-term use of generalist robot policies.

---

## 10. Reading the Flow: Likelihood-Guided Action Sampling for Vision-Language-Action Models

**Authors:** Lingfeng Li, Zhongjian Qiao, Yang Zhang, ..., Chenjia Bai, Shuang Qiu
**arXiv:** [2612.08129](https://arxiv.org/abs/2612.08129)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Artificial Intelligence (cs.AI); Machine Learning (cs.LG)

State-of-the-art vision-language-action (VLA) models increasingly adopt a mixture-of-transformers (MoT) architecture, combining a large vision-language backbone with a lightweight flow-based action expert. By reusing cached observation features, the action expert can efficiently generate multiple candidate action chunks, enabling test-time scaling through candidate selection. However, accurately ranking these candidates with minimal additional overhead remains a key challenge for practical deployment. We introduce a likelihood-guided action sampling framework that derives two scoring criteria directly from the velocity field of a frozen action expert. Likelihood scoring ranks candidate actions according to their policy likelihood, while likelihood-ratio scoring compares the same candidates with direct visual attention enabled and blocked. The blocked condition induces an implicit negative distribution without requiring negative action generation. Across the evaluated benchmarks and VLA policies, our framework achieves the highest task success rates among the compared methods at matched candidate budgets, without auxiliary verifier training or external perception models. Beyond test-time scaling, we further leverage likelihood-guided sampling to improve initial data collection for online reinforcement learning. On the evaluated task, experiments show that this strategy accelerates subsequent online RL training.

---

## 11. What Carries Forward After Failure? Budgeted Recursive Self-Improvement in Embodied Agents

**Authors:** Hanbo Ma, Xuanlu Zhao, Zezhi Tang, Zhongguo Li, Zhengtao Ding
**arXiv:** [2612.08379](https://arxiv.org/abs/2612.08379)
**Categories:** Machine Learning (cs.LG)

An embodied agent can repair its current plan, revise how it acts, or revise how it proposes future repairs. We introduce EmbRSI-Bench, a paired benchmark for transfer and skill retention in recursive self-improvement (RSI), and a process evaluation that traces the cost, timing, and use of revisions. We develop shared Precondition-and-Goal Repair (PGR) and PRISM-RSI, which combines current-task repair with selective diagnosis and persistent updates. Four adapters disagree on 2,064 of 15,750 checkpoint-task pairs on EmbRSI-Bench. On 5,400 matched held-out plans across 15 checkpoints, PGR improves strict success by 15.02 percentage points without additional model calls. Matched model continuations expose both a cost of paid diagnosis under tight budgets and a bottleneck in obtaining distinct late improvers. In a scripted workcell with cached verification and immediate proposals, prioritizing feasible executor edits completes 29 more tasks and saves 316 environment steps under the same acquisition gate.

---

## 12. DRAFT: Recursive Self-Improvement in Sequential Recommendation via Distribution-Aware Score Adjustment and Rademacher-Sampled Fidelity Testing

**Authors:** Yunje Kang, Zae Myung Kim, Hyunji Jeong, Kwanghee Lee
**arXiv:** [2612.11029](https://arxiv.org/abs/2612.11029)
**Categories:** Information Retrieval (cs.IR); Machine Learning (cs.LG)

Sequential recommenders can improve recursively by generating synthetic sequences and retraining on them. To prevent errors from accumulating, Recursive Self-Improving Recommendation (RSIR) checks whether each generated sequence still predicts the user's real interactions. Even when individual sequences pass this test, popular items can account for a growing share of the synthetic data over successive iterations, eventually reducing recommendation accuracy. We introduce DRAFT (Distribution-Aware Score Adjustment and Rademacher-Sampled Fidelity Testing), which curbs this concentration by penalizing items generated more frequently than their share in the current training data. To reduce generation cost, DRAFT tests sequences in batches and estimates item ranks from a uniform sample of items, using a Rademacher error bound to determine the sample size. We also evaluate DRAFT-exact, which computes ranks over the full item catalog. Neither variant requires an additional model. Across three datasets and three backbone models, DRAFT-exact outperforms RSIR in all 18 comparisons, improving NDCG@20 by up to 4.3%. DRAFT also improves NDCG@20 over RSIR while achieving up to a 7.8x speedup in generation.

---

## 13. End-Edge-Cloud Split Computing for LLMs, VLMs, VLAs, and Agentic AI: Systems, Orchestration, Challenges, and Emerging Directions

**Authors:** Rajat Bhattacharjya, Mike Heddes, Sing-Yao Wu, ..., Marco Levorato, Nikil Dutt
**arXiv:** [2612.10434](https://arxiv.org/abs/2612.10434)
**Categories:** Distributed, Parallel, and Cluster Computing (cs.DC); Machine Learning (cs.LG); Multiagent Systems (cs.MA); Networking and Internet Architecture (cs.NI); Robotics (cs.RO)

The emergence of large language models (LLMs), vision-language models (VLMs), vision-language-action models (VLAs), and agentic AI is reshaping the design of intelligent systems across the end-edge-cloud continuum. While conventional split computing primarily distributes neural network computation across heterogeneous resources, foundation model-based systems expand this design space to encompass perception, reasoning, memory, planning, verification, and action execution. This expansion introduces new interdependencies among model architectures, computational resources, communication conditions, and application requirements, requiring joint decisions about model partitioning, functional decomposition, and runtime orchestration. In this survey, we develop a unified taxonomy of end-edge-cloud split computing and examine the architectural and runtime mechanisms underlying collaborative LLM, VLM, VLA, and agentic systems. We analyze their trade-offs across computational placement, information representation, state management, communication, and execution coordination, highlighting how these trade-offs evolve from language generation and multimodal understanding to agentic reasoning and closed-loop embodied execution. Building on this analysis, we identify fundamental systems challenges and emerging research opportunities in adaptive decomposition and reasoning, semantic communication and distributed state, temporally consistent embodied execution, cross-layer co-design and resilient orchestration, and application-centric evaluation. This survey provides a systems perspective on the transition from distributed model inference toward adaptive hierarchical intelligence.

---

## 14. Credit Where Credit Is Due: Milestone-Guided Reinforcement Learning for Vision-Language-Action Models

**Authors:** Changhua Xu, En Yu, Junyu Xuan, Guangquan Zhang, Jie Lu
**arXiv:** [2612.09598](https://arxiv.org/abs/2612.09598)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV); Machine Learning (cs.LG)

Reinforcement learning (RL) has emerged as an effective approach to post-training vision-language-action (VLA) models. However, coarse-grained task-outcome rewards leave intermediate achievements unrewarded in failed rollouts and provide delayed feedback in successful ones, limiting sample efficiency and complicating credit assignment. Therefore, we propose Every Step Counts (ESC), a milestone-guided framework for VLA post-training that rewards verified intermediate achievements at their completion times to enable learning from partial successes and reduce feedback delays. Specifically, ESC defines milestones as verifiable intermediate achievements and adapts a milestone verifier to identify completed milestones and their completion times from multimodal rollout evidence. ESC assigns rewards at these times and adaptively shifts the learning emphasis toward milestones the policy completes less reliably. The resulting advantage estimates provide timely reinforcement for intermediate progress even in failed rollouts, enabling more effective use of partial successes and alleviating delayed credit assignment. Extensive experiments across three VLA policies on LIBERO and RoboTwin 2.0 show that ESC achieves consistently strong success rates, surpassing the strongest baseline on LIBERO-Long with $\pi_{0.5}$ (+6.8%) and RoboTwin 2.0 (+6.0% on average). Learning-curve analysis further indicates improved sample efficiency and training stability. Project page: this https URL.

---

## 15. What Matters in sEMG-to-Pose Decoding? An empirical Study via a Human-governed Recursive Self-Improvement Harness

**Authors:** Zhaorong Wang, Yifeng Zhang, Xiaoyu Liu, Yiyuan Han
**arXiv:** [2612.08903](https://arxiv.org/abs/2612.08903)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Machine Learning (cs.LG); Signal Processing (eess.SP)

Decoding 3D hand pose from wrist surface electromyography (sEMG) complements vision- and glove-based tracking in unconstrained environments for dexterous robotics and mixed reality, yet stateless regression over independent 5-second windows without initial pose anchors remains challenging across unseen users and gestures. To map this design space, we ran 2278 controlled experiments ($\approx 6038$ GPU-hours) on Track 4 of the NeurIPS 2026 EEG/EMG Foundation Challenge using a human-governed recursive self-improvement (RSI) harness. We identify five accuracy drivers: (1) prioritizing unique user breadth, multi-source diversity, and small ($\pm 1$) circular electrode rolls over window repetition; (2) pretraining on discrete local spectral prototypes over continuous envelopes or cross-modal foundation models; (3) scaling backbone width proportionally while integrating circular electrode topology and spatial covariance as active main-path or post-projection features ($>5\%$ RMS); (4) combining user-excluded out-of-fold distillation for single-model generalization with ground-truth-only diversity for ensembles; and (5) aggregating heterogeneous models via per-coordinate trimmed averaging under pooled, per-user, and per-stage guardrails. Combining these recipes yields ENS12, a 12-network, 732.12M-parameter ensemble reaching $9.098^\circ$ pooled Val-User$^*$ MAE and $14.42^\circ$ subject-averaged MAE (30/162) on the private Sealed test set. Orthogonal error decomposition shows window-level pose offsets account for 65.01% of MSE, while a 14/15 user overlap in Val-User$^*$ explains the $+5.32^\circ$ local-to-sealed gap---pointing to two priorities for future sEMG decoding: overcoming the stateless offset ceiling via lightweight calibration or stateful context, and enforcing strictly user- and stage-disjoint holdouts under automated exploration.

---

## 16. System 0.5: Learning to Restore Nominal VLA Execution Under Unknown Low-Level Changes

**Authors:** Sangho Yun, Minsoo Kim, Hwanjo Yu
**arXiv:** [2612.08624](https://arxiv.org/abs/2612.08624)
**Categories:** Robotics (cs.RO); Machine Learning (cs.LG)

Vision-language-action (VLA) policies output action chunks that a controller and the robot body, jointly termed System 0, convert into motion. During deployment, System 0 departs from the nominal System 0 under which the demonstrations were recorded, so a chunk no longer produces its nominal execution, the motion that the nominal System 0 produces from the same state. We hypothesize that this difference, the tracking error, is one cause of the loss of task success, and that reducing it within each chunk recovers success. We propose System 0.5, a layer between a frozen VLA and System 0 that corrects each command toward the nominal execution of its chunk. System 0.5 estimates the dynamics of System 0 from its own recent commands and the measured motion during the task, without a separate identification phase, and is trained in simulation through a learned forward model, without reinforcement learning. Under eight changes of System 0 whose form is absent from training, System 0.5 raises the LIBERO success of $\pi_{0.5}$ from 76.9% to 84.7% and outperforms four baselines. The same layer trained toward the command instead lowers success to 25.6%, which supports the nominal execution as the reference. Trained only on rollouts of $\pi_{0.5}$, the layer also raises the success of OpenVLA-OFT and GR00T N1.7 under the same changes without retraining. On a real UR5e, a layer retrained in a simulator fitted to that robot lowers the tracking error in free motion by 87% and cuts the median task time by more than half.

---

## 17. DETOX: Runtime Defense for Vision-Language-Action Models under Attack

**Authors:** Sangho Yun, Minsoo Kim, Hwanjo Yu
**arXiv:** [2612.08621](https://arxiv.org/abs/2612.08621)
**Categories:** Robotics (cs.RO); Cryptography and Security (cs.CR); Machine Learning (cs.LG)

An attacker who alters the weights, the instruction, or the camera images of a vision-language-action (VLA) policy can make the robot drop an object, push with excessive force, or move at excessive speed. The owner cannot certify these components before deployment and must stop the harms at run time. Existing runtime defenses monitor the policy's inputs, internal states, or outputs, all of which such an attacker also influences. We ask whether the robot's own telemetry, which the attacker can change only by moving the robot, suffices to detect these harms in time to prevent them. We propose DETOX, which reads only this telemetry, scores each step against clean steps of the same physical context, and holds the robot when it raises an alarm. We fit it on clean runs and simulated physical faults and calibrate it on clean runs, without attack data. Under a backdoor and an instruction attack in simulation, DETOX alarmed before the onset of 99% of 391 abrupt releases, forceful contacts, and overspeeds, and its hold prevented 93%. Physical context raised the prevented backdoor-triggered releases from 10 to 37 of 63. DETOX alarmed in 0.56% of valid harm-free clean episodes and in 19.8% of all clean episodes, mostly in scenes where an object moved at initialization. On a UR5e arm with a capped opening speed, the online hold kept the grasp in 9 of 10 backdoor-triggered opening commands.

---

## 18. GrowMoE: A Growing Mixture of Experts for Lifelong Reinforcement Learning of Vision-Language-Action Policies

**Authors:** Mehmet Turan Yardımcı
**arXiv:** [2612.08445](https://arxiv.org/abs/2612.08445)
**Categories:** Robotics (cs.RO); Machine Learning (cs.LG)

A robot that learns for years with a fixed-size network runs out of room, or saturates: learning a new task then lowers its success on old tasks. GrowMoE turns each feed-forward layer in the action head of a vision-language-action (VLA) policy into a mixture of experts, where a router selects two experts per call, so capacity can grow without running every expert. Experts start as copies of the original layer, and router and experts are trained by online reinforcement learning (RL) without task labels. The policy adds an expert when three signals about itself, the novelty of its internal features, its competence (its estimated return) and the entropy of sampled actions, all mark it as unsure on an unusually large share of calls; the new expert starts unselected and with zero output, so growth leaves the output of GR00T N1.7 unchanged, bit for bit in 32-bit floating point. Eight experts per block raise the time of a call on one observation from 151 to 214 ms and memory from 6.0 to 13.8 GiB. We specify a two-step evaluation on the household suites LocoManiLab and RobotAgentBench: parity with the policy without experts on 40 tasks, then saturation produced on purpose.

---

## 19. SpaVLA: From Explicit 3D Spatial Understanding to Robotic Manipulation

**Authors:** Bin Wang, Xinyi Chen, Mengchen Ma, ..., Kailin Li, Weinan Zhang
**arXiv:** [2612.11628](https://arxiv.org/abs/2612.11628)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) models inherit rich semantic knowledge from pretrained vision-language models (VLMs), yet developing 3D spatial understanding and using it to guide action generation remain challenging. We propose SpaVLA, a spatially enhanced VLA model that connects geometric perception to action generation through explicit, manipulation-relevant 3D spatial understanding. To provide manipulation-relevant spatial supervision, we construct ManiSpatial-565K, a trajectory-aligned 3D spatial question-answering (QA) dataset covering scene-level geometry and target-disambiguating manipulation instructions. Complementing this supervision, a 3D-aware module fuses geometric representations into SpaVLA's VLM backbone, while a progressive training strategy aligns the resulting spatial understanding with robotic control. At execution time, the VLM resolves spatial instructions into explicit target- or destination-level answers that directly condition the action expert. To evaluate how well this spatial understanding supports manipulation, we further introduce SimplerEnv-Spatial, a 20-task benchmark for spatial referring and reasoning. SpaVLA achieves 48.6% on MMSI-Bench and 95.1% on MindCube, with manipulation success rates of 83.1% on Google Robot under SimplerEnv's Visual Matching and 65.6% on SimplerEnv-Spatial. Real-world experiments further demonstrate spatial instruction following under object rearrangement, destination relocation, and illumination changes. SpaVLA also serves as an effective System 1 executor for large-model planners in multi-step manipulation.

---

## 20. AnyWM: One World Model Reads Any VLA's Trajectory to Anticipate Hidden Motion

**Authors:** Chongkei Chang, Zhidong Deng
**arXiv:** [2612.11135](https://arxiv.org/abs/2612.11135)
**Categories:** Robotics (cs.RO)

When a ball rolls into a tunnel, a person does not wait for it to come out, but reaches for the exit. Vision-language-action (VLA) models, despite rapid progress in general-purpose manipulation, still struggle with such objects that keep moving while temporarily out of sight. The robot must infer the object's motion before it disappears, move in advance to where it will reappear, and grasp it the moment it does. We present AnyWM, a standalone world model that enables any VLA to manipulate such objects without modifying the VLA. VLAs differ widely inside, yet the action trajectory they output is a language they all share. AnyWM takes only this trajectory from the VLA, observes how the scene is evolving, and regenerates actions that account for where the object will be. At its core is our Trajectory Intent Decomposer, which reads from a trajectory what the VLA intends to do. Rather than learning a separate representation for each VLA, it breaks every trajectory into short motion segments and processes each with experts selected by the motion it contains, so that all VLAs share the same experts. A trajectory from an unseen VLA is then a new combination of familiar segments and can be understood without further training. For evaluation we design Peekaboo, a benchmark of 33 tasks in which every target must pass through an occluder before it can be grasped. At each tuning extent, a single set of AnyWM weights improves all six VLAs we evaluate. Average success rises from 52.9% to 78.2% for fully fine-tuned VLAs, and from 11.8% to 72.0% for VLAs that have barely been fine-tuned. AnyWM also generalizes zero-shot to GR00T N1.7, a VLA absent from its training, raising its success rate from 69.8% to 78.0%. With AnyWM, a real robot sorts parcels on a conveyor with an average success rate of 76.7%.

---

## 21. ToaSt: Touch as a State for Agentic Robot Manipulation

**Authors:** Jaewon Youm, Jimin Lee, Jinwoo Shin
**arXiv:** [2612.10533](https://arxiv.org/abs/2612.10533)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

Frontier vision-language models (VLMs) such as GPT-6 Astra have recently emerged as capable robotic agents, but it remains unclear how best to provide them with tactile sensing, which is essential for contact-rich manipulation. While recent work shows that providing raw tactile images directly to the VLM improves performance, doing so increases the cost of every decision. More fundamentally, raw tactile images are poorly suited for code-generating robotic agents as programs cannot directly evaluate or branch on raw images. To address these limitations, we introduce ToaSt (Touch as a State), where a trained tactile interpreter maps each tactile image into a compact physical state that the VLM can read as text and that its code can use directly. We integrate ToaSt into a direct-action agent, in which the VLM outputs robot actions itself, and a Code-as-Policies (CaP) agent, in which the VLM writes code that composes robot primitives. Across 16 simulated tasks on the UniVTAC and OpenViTac benchmarks, ToaSt improves the success rate of CaP agents over raw tactile images from 73.6% to 85.3% with GPT-6 Astra and from 78.9% to 96.7% with Claude Fable 5.2, while reducing the cost per episode by 15% and 31%, respectively. Beyond these benchmarks, we introduce two reactive tasks in which the simulation continues running while the VLM is queried. The CaP agent with ToaSt reacts to tactile feedback in closed loop during execution, raising the success rate over raw tactile images from 60% to 95% and from 0% to 85%, with 3.0x and 2.4x fewer VLM calls, respectively.

---

## 22. e2RUA: Evaluating and Evolving Vision-Language Robot-Use Agents

**Authors:** Bohua Zhang, Weimin Ouyang, Yi Zhang, ..., Jian Tang, Shanghang Zhang
**arXiv:** [2612.10501](https://arxiv.org/abs/2612.10501)
**Categories:** Robotics (cs.RO)

Vision-language models (VLMs) increasingly serve as the decision-making core of robot agents, yet current evaluations often assess visual question answering in isolation or summarize perception, reasoning, and control through end-to-end task success. We introduce e2RUA, a benchmark and agentic evaluation framework for measuring and improving VLM-driven robot control. e2RUA covers 24 bimanual manipulation tasks under in-distribution, visual, semantic, and behavioral shifts, and failure recovery. A unified protocol interleaves task-aligned visual questions with online execution and combines capability scores with environment-grounded task progress. This assesses perception, task understanding, planning, state tracking, and action execution within the same episodes. Evaluations of five VLMs show that models understand far more than they execute: episodes with fully correct basic-perception, understanding, and planning answers still fail, and accurate 2D pointing does not yield grasp-usable 3D localization. An agentic evaluator then closes the loop by revising the execution harness from capability profiles and execution traces, with the executors and protocol fixed. Five rounds raise three executors' task progress by 13.8-18.9 points and success rates from 0% to 11-19%. The final harness improves progress and success rates on tasks excluded from refinement.

---

## 23. KPE-AC: Kinetic Path Energy for Adaptive Chunking in Vision-Language-Action Models

**Authors:** Junhyuk Lee, Mangyu Kong, Sekwon Oh, Euntai Kim
**arXiv:** [2612.10401](https://arxiv.org/abs/2612.10401)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

Action chunking enables a vision-language-action (VLA) policy to predict multiple future actions in a single inference, improving efficiency while maintaining temporal coherence. A main challenge is selecting the execution horizon---that is, how many actions from the generated chunk to execute before querying the policy again. Short horizons allow frequent observation updates and more precise control but require more computation, whereas long horizons reduce inference frequency but delay responses to changes in the environment. Recent works have proposed adaptive execution-horizon selection methods, but this problem is still underexplored. In this work, we look inside the generation process of a single action chunk to guide adaptive action chunking. Inspired by Kinetic Path Energy analysis in image generation, we introduce Kinetic Path Energy-guided Adaptive Chunking (KPE-AC). We adapt KPE to action generation by measuring deviations from constant-velocity transport, yielding correction KPE. We analyze how this energy reflects uncertainty in future actions and leverage it to determine how many actions to execute. Beyond looking inside a single action chunk, we assess Cross-Chunk Consistency (CCC) by comparing actions predicted for the same future time steps in the previous and current action chunks. CCC adjusts the execution horizon while leaving the predicted actions unchanged. Experiments in simulation and real-world manipulation demonstrate the effectiveness of KPE-AC across multiple flow-based VLA backbones. See this https URL for videos and source code.

---

## 24. VM-VLA: Viewpoint-Robust Monocular Vision-Language-Action Model via Multi-View Representation Learning

**Authors:** Hoonhee Cho, Jae-Young Kang, Youngho Kim, ..., Minjun Kang, Kuk-Jin Yoon
**arXiv:** [2612.10381](https://arxiv.org/abs/2612.10381)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

Monocular Vision-Language-Action (VLA) policies offer a simple and deployable interface for robot manipulation, requiring only a single RGB image at inference time. However, they remain highly sensitive to camera viewpoint changes. Even when the scene and language instruction remain unchanged, shifts in camera pose can substantially degrade task performance. This sensitivity arises because fixed-view demonstrations can encourage policies to rely on view-specific appearance cues. We propose VM-VLA, a viewpoint-robust monocular VLA framework that leverages multi-view information during training while preserving the standard single-image inference interface. VM-VLA increases viewpoint diversity through novel-view observations generated by a pretrained 3D foundation model, encourages geometry-aware representations with cross-view reconstruction, and conditions action prediction on coarse relative viewpoint changes. Together, these training signals enable a monocular policy to benefit from multi-view geometric cues without requiring additional cameras at test time. Across two simulation benchmarks and real-world robot experiments, VM-VLA consistently improves performance under the original camera viewpoint, as well as robustness to unseen viewpoints, outperforming existing VLA baselines while retaining the simplicity of standard monocular VLA inference.

---

## 25. WorldBind: Binding Intent and Consequence for Vision-Language-Action Policies

**Authors:** Lurui Wang, Yongkang Cheng, Can Xu
**arXiv:** [2612.10297](https://arxiv.org/abs/2612.10297)
**Categories:** Robotics (cs.RO)

Robots increasingly understand what to do, yet they often fail to realize what their actions should physically change. Existing Vision-Language-Action (VLA) models extract strong semantic intent from visual observations and language instructions, enabling goal recognition, instruction following, and task-level planning. However, directly translating intent into actions can compress local geometry, contact evolution, and long-horizon execution details into a single control output. We present WorldBind, a VLA control framework that binds intent and consequence inside the action generation process. WorldBind follows a simple principle: Action = Intent + Consequence. A VLM planner produces semantic plan tokens, while a coupled generator forms action tokens together with latent world-transition tokens supervised by real future observations. Thus, the policy does not render an explicit future image or goal and then chase it; instead, action generation is trained with a consequence branch that predicts the latent transition the action should realize, without exposing future targets to the Action stream. We further introduce RAMP, a reliability-aware motion prior that initializes generation from a filtered mixture of action-state memory and Gaussian noise, preserving motion continuity while retaining freedom to correct stale history. Experiments validate these design choices: WorldBind achieves competitive performance on the LIBERO benchmark with a compact VLA backbone and is successfully deployed on UR5e real-robot drawing tasks. The results show that consequence-aware action generation improves not only task execution, but also the physical traces left by the robot.

---

## 26. Between Policy and Controller: Post-Training Position Correction for a Frozen VLA

**Authors:** Hujie Wang
**arXiv:** [2612.09961](https://arxiv.org/abs/2612.09961)
**Categories:** Robotics (cs.RO)

A vision-language-action (VLA) policy proposes robot actions. A low-level controller turns them into robot motion. We ask whether this interface can be improved after training without changing the policy itself. We freeze SmolVLA and insert a position corrector before the controller. SmolVLA outputs seven values: requested changes in end-effector position and orientation, plus a gripper command. The corrector changes only the three position values. It uses a calibrated one-step model to compare the motion expected from the previous command with the motion that occurred, then makes a smooth, bounded adjustment to the next command. We evaluate the corrector on three simulated bowl-placement tasks from LIBERO Spatial. Both conditions use the same frozen policy, low-gain controller, and 300 matched episodes. Success rises from 195/300 (65.0%) without correction to 215/300 (71.7%) with correction. The paired gain is 6.67 percentage points (95% bootstrap interval, 4.33 to 9.33), and all ten matched groups favor the corrector. In this setting, adapting the action-controller interface improves task completion without updating the VLA weights.

---

## 27. BO-VLA: Behavior Routing and Object Grounding for Compositional Generalization in Vision-Language-Action Models

**Authors:** Lingxiang Fan, Yi Wang, Yuying Tian, ..., Yunhao Liu, Shuo Feng
**arXiv:** [2612.09814](https://arxiv.org/abs/2612.09814)
**Categories:** Robotics (cs.RO)

Robotic manipulation is inherently compositional, where reusable behaviors are instantiated across diverse objects and spatial relations. A central challenge for vision-language-action (VLA) models is to learn behavioral knowledge that transfers beyond observed behavior--object combinations while retaining the spatial specificity required for execution. To address this challenge, we present BO-VLA, a behavior-centric framework that jointly learns to share behavior parameters and ground execution in the scene. Behavior-guided expert composition uses behavior-pattern prompts and visual--language context to select and combine low-rank experts, with contrastive router supervision promoting parameter sharing across related interactions. Object-Grounded FiLM (OG-FiLM) uses grounded object locations to modulate action queries, shaping both policy learning and execution. A memory-aware coordinator synchronizes behavioral and spatial conditions across multistage tasks. Compared with state-of-the-art methods, BO-VLA achieves 66.22% success on LIBERO-Skill and 63.18% on MESA, exceeding SkillNet and $\pi_{0.5}$ by 15.11 and 11.18 percentage points, and reaches 98.55% on LIBERO-40. These results demonstrate that jointly learning reusable behavior parameters and object-grounded execution improves compositional generalization in robotic manipulation.

---

## 28. Robo3DSG: Benchmarking Spatial Understanding in Vision-Language-Action Models

**Authors:** Huy Hoang Nguyen, Truong Thanh Nguyen, Doanh Le Thien, ..., Vien Anh Ngo, Ngan Le
**arXiv:** [2612.09378](https://arxiv.org/abs/2612.09378)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

A vision-language-action model (VLA) that succeeds 99% of the time on LIBERO-Spatial can still fail to tell the correct object when visually identical objects are rearranged. Current benchmarks cannot expose this, because they score whether a task finished, and cannot distinguish between errors in selecting the intended object based on its spatial relation and errors in achieving the requested relation. We introduce Robo3DSG (Robot 3D Scene Graph), a dataset and benchmark that measures spatial understanding at the level of the relation. The dataset contains 38k demonstrations over 400 relation cells, of which 132 are held out, and spans a single arm and a bimanual humanoid. Four evaluation levels compose changes along four dimensions: visual, semantic, object-anchor distance, and spatial configuration. Every layout, demonstration step, and evaluated rollout carries a hierarchical 3D scene graph whose layers run from the task to the objects and the end effector, and whose edges store the measured value of every relation. We define spatial understanding as relational binding, metric acuity, and relational production, and measure each with its robustness under composition. Our experiments suggest that current VLAs remain limited in grounding spatial instructions in metric geometry and updating object selection when relations change.

---

## 29. RoboMOPD: Interaction-Efficient Multi-Teacher On-Policy Distillation for Flow-Based Vision-Language-Action Models

**Authors:** Xinyu Zhou, Jie Peng, Yifan Li, ..., Xiaobo Tan, Tianlong Chen
**arXiv:** [2612.09185](https://arxiv.org/abs/2612.09185)
**Categories:** Robotics (cs.RO)

Task-specific post-training yields specialized vision-language-action (VLA) models whose capabilities remain fragmented across separate checkpoints. We formulate consolidating them into one shared policy as multi-teacher on-policy distillation (MOPD) under a tight, shared environment interaction budget, querying specialists along closed-loop student rollouts while jointly targeting average success and worst-case specialist shortfalls. However, costly robot rollouts limit trajectories -- and thus supervision -- per round, while uneven task progress leaves lagging groups behind under uniform budgets. We propose RoboMOPD, an interaction-efficient framework for flow-based VLAs that pairs task-routed analytic-KL flow distillation with two complementary mechanisms. Exploiting the decoupling between environment interaction and conditional flow generation, rollout reuse performs multiple student updates per round on retained observations while refreshing flow states and teacher targets. Rollout allocation calibrates progress against each specialist, redirecting rollout quotas and synchronized training query shares toward lagging groups at a fixed budget. On RoboTwin 2.0 and LIBERO -- consolidating $\pi_{0.5}$ SFT and GR00T RL specialists -- at matched trajectory budgets, RoboMOPD improves interval-averaged success over standard MOPD by 15.8 and 6.2 percentage points, respectively, while reducing the average maximum teacher-student gap by roughly 40%, with component analyses isolating each mechanism's role. Project page: this https URL

---

## 30. PowerVLA: A Progress-Guided and Execution-Aware Vision-Language-Action Framework for Power Distribution Operations

**Authors:** Guowei Wang, Congjia Su, Ran Zhao, ..., Jingyang Sun, Guozheng Peng
**arXiv:** [2612.09076](https://arxiv.org/abs/2612.09076)
**Categories:** Robotics (cs.RO)

Live working and switching operations in power distribution networks require precise manipulation and reliable execution under strict grid safety codes and procedural constraints. Existing Vision-Language-Action (VLA) models lack explicit modeling of arm-hand coordination and task progress in complex electrical maintenance scenarios. Moreover, conventional imitation learning underutilizes historical trajectories of varying quality, while high-voltage safety risks limit further policy improvement through online reinforcement learning (RL). To address these limitations, this work proposes PowerVLA, an execution-aware dexterous VLA framework for autonomous power distribution operations. PowerVLA employs Dexterous VLA to achieve coordinated control of the robotic arm and dexterous hand, uses a progress execution expert together with an execution state machine to monitor critical operation steps, and further exploits progress signals for offline trajectory relabeling and value-based policy optimization. Experiments on real wheeled humanoid robot and bipedal humanoid robot show that PowerVLA achieves an average success rate of 90% across typical distribution tasks (e.g., knob switching, plug insertion), long-horizon tasks, and tool-based inspection tasks, outperforming the strongest external baseline by 31 percentage points and the variant without offline RL by 12 percentage points. The results demonstrate that using task progress as a unified signal can effectively connect execution monitoring with offline policy optimization, thereby improving the operational reliability of intelligent inspection and maintenance robots in power distribution scenarios without requiring risky online RL interactions.

---

## 31. LoopVLN: A Dual-Brain Harness Coupling Reasoning and VLA Execution Loops for Agentic Vision-and-Language Navigation

**Authors:** Ning Yang, Ziheng He, Jianhua Yang, ..., Nianfeng Liu, Yan Huang
**arXiv:** [2612.08956](https://arxiv.org/abs/2612.08956)
**Categories:** Robotics (cs.RO)

Recent agentic vision-and-language navigation (VLN) methods improve the flexibility of conventional VLN by invoking general-purpose foundation models to interpret observations, select actions, and revise routes. However, relying on the same high-level reasoner for primitive-action control requires frequent, expensive model invocations even for routine local movements. Even when a local subgoal such as passing through a doorway remains fixed, physical execution requires continuous visual adjustments, creating a severe bottleneck in inference latency and computational cost. To bridge this gap, we introduce LoopVLN, a dual-brain agentic VLN harness that couples an outer high-level reasoning loop with an inner vision-language-action (VLA) execution loop. In the inner loop, once delegated a local subgoal, a compact VLA policy autonomously predicts short action chunks from ongoing observations to adapt movements in a closed loop. For robustness to deviations, we train it on subgoal segments augmented with perturbed rollouts, expert-relabeled policy states, and explicit completion supervision. To close the outer loop, our harness monitors step-level execution and returns an execution report upon local completion, interruption, or budget exhaustion for route-level replanning and backtracking. On OpenNav-100, LoopVLN achieves a 77.7% success rate (SR), outperforming our strongest baseline by 6.0 percentage points while reducing high-level VLM calls by 69.2% (3.2x) and median episode time by 8.9x. It further achieves a state-of-the-art 74.3% SR on full R2R-CE val-unseen and 72.1% zero-shot SR on RxR-CE. On a Unitree G1 humanoid, it completes all 30 trials across three real-world scenes without real-world fine-tuning. Project Page: this https URL

---

## 32. TopoDex: Topology-Structured Action Generation for Dexterous Vision-Language-Action Models

**Authors:** Mengzhe Wang, Jiayi Li, Yibo Bai, ..., Haoqian Wang, Yihang Li
**arXiv:** [2612.08770](https://arxiv.org/abs/2612.08770)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) models for dexterous manipulation must translate visual and linguistic intent into coordinated palm and multi-finger motion. However, many dexterous VLAs predict robot-native action vectors without explicitly incorporating hand topology. Differences between human and robot action interfaces further complicate the reuse of human motion supervision. We present TopoDex, a topology-structured action framework for dexterous-hand VLAs. TopoDex uses TopoHand-21 as a shared geometric interface for human and robot hands. The Global Expert predicts palm trajectories, while the Local Topology Expert conditions finger articulation on these trajectories using skeletal connectivity, temporal context, and finger interactions. Bone-chain forward kinematics reconstructs desired hand trajectories from both motions and observed hand morphology. An embodiment-specific Command Adapter maps the reconstructed trajectories and execution state to native commands. TopoDex adopts a modular design that supports different VLA backbones and action heads, with shared human pretraining and robot post-training. With robot-only training, TopoDex reaches 68.08% and 72.33% success rates on RoboCasa and DexMimicGen, improving over StarVLA by 12.00 and 4.33 percentage points (pp), respectively. TopoDex averages a 69.5% category-macro success rate across three robot platforms, improving over StarVLA by 10.7 pp. Human pretraining further improves performance in both simulation and real-world experiments. These results support hand topology as a reusable structural prior for dexterous VLA action generation across the evaluated robot embodiments.

---

## 33. SG2Dex: Transferring Gripper VLAs to Dexterous Hands via Selective Adaptation

**Authors:** Muhe Cai, Yi Wei, Xiaoqi Li, ..., Ran Cheng, Hao Dong
**arXiv:** [2612.08689](https://arxiv.org/abs/2612.08689)
**Categories:** Robotics (cs.RO)

Dexterous manipulation with multi-finger robotic hands remains challenging due to the scarcity of large-scale dexterous data compared with the abundant parallel-gripper demonstrations. This data imbalance naturally motivates transferring knowledge from data-rich parallel-gripper policies to dexterous hands, yet we find that such cross-embodiment transfer is inherently asymmetric: arm motions are largely reusable across end-effectors, whereas dexterous hand control requires substantially greater embodiment-specific adaptation. Moreover, replacing the end-effector alters the policy observations through changes in robot morphology, self-occlusion, and hand-object interaction patterns, requiring adaptation to these embodiment-specific cues while preserving broadly useful knowledge acquired during pretraining. Based on this observation, we propose SG2Dex (Selective Gripper-to-Dexterous Transfer), a transfer-aware post-training framework for adapting pretrained parallel-gripper policies to dexterous manipulation. SG2Dex introduces Decoupled Action Modeling (DAM), which separates arm and hand action representations, allowing hand prediction to condition on transferable arm context while preventing newly adapted hand actions from influencing the arm. We further propose Selective Representation Distillation (SRD), which softly anchors selected multimodal representations to a frozen pretrained policy, balancing the preservation of reusable knowledge with the representation updates required for dexterous adaptation. Experiments on two real-world robot embodiments across seven manipulation tasks show that SG2Dex consistently outperforms all evaluated baselines, with particularly strong gains on tasks requiring multi-stage execution. The code, dataset, and additional information are available on our project page: this https URL.

---

## 34. ESM-VLA: Event-Linked Spatial Memory for Hierarchical Robot Manipulation in Simulation

**Authors:** Huan Liu, Yuxiao Li, Xueer Wang
**arXiv:** [2612.08651](https://arxiv.org/abs/2612.08651)
**Categories:** Robotics (cs.RO)

Instructions such as "return the object to where it was before its second move" require a robot to identify a particular past state and make it an executable target. We present ESM-VLA, a hierarchical vision-language-action framework that connects event-linked spatial memory to manipulation. Its memory associates persistent object tracks with spatial versions before and after observed interactions. A constrained query resolver selects the designated version, a subtask binding preserves its interpretation as new events arrive, and a geometric compiler converts the reference into absolute or translation-relative action conditions. We evaluate this mechanism in object-identity-assisted single-arm simulation, separating scripted execution from an exploratory learned-policy study. On event-specific restoration, the event-linked variant achieves planar endpoint compliance in 40/40 trials, compared with 16/40 for an unindexed-snapshot variant. After a perturbation creates a new matching event, retained binding achieves 10/12 compliant endpoints, compared with 0/12 for re-resolution of the same parsed query. These results support explicit historical target grounding within the tested simulation setting; reliable learned execution remains an open component.

---

## 35. RoVLA: Hierarchical Ground-and-Align Post-Training for Video-Pretrained VLAs

**Authors:** Shuaiyang Xie, He Guan, Gaoteng Liu, Yuxi Wang, Junyu Dong
**arXiv:** [2612.08606](https://arxiv.org/abs/2612.08606)
**Categories:** Robotics (cs.RO)

Vision-Language-Action (VLA) models have achieved impressive manipulation performance, yet they rely heavily on costly action-labeled robot trajectories. In contrast, large-scale human and robot videos provide abundant semantic, motion, and interaction knowledge, offering a scalable alternative for policy learning. However, adapting a video-pretrained foundation to a target robot remains challenging, as its broad semantic, motion, and interaction priors must be effectively transferred to robot control while being grounded in the target embodiment-specific perception and continuous action space using only limited demonstrations, and the resulting policy must remain consistent during closed-loop execution. In this paper, we present RoVLA, a hierarchical Ground-and-Align post-training framework that organizes target-robot adaptation into two functionally dependent stages. Specifically, Embodied Grounding bridges the foundation-to-control gap by jointly optimizing broad robot trajectories and limited target demonstrations under domain-randomized observations, grounding the video priors in the target action space while retaining broad robot-action supervision. Flow Preference Alignment subsequently refines the grounded policy to address the closed-loop consistency gap through offline preference optimization in continuous flow space, selecting expert-consistent stochastic flow hypotheses under identical expert supervision and constraining policy updates with a grounded reference policy. The entire procedure is fully offline and requires no external task rewards, learned critics, human preferences, or additional robot interaction. RoVLA achieves 93.8% success on LIBERO-10 and demonstrates strong performance across four real-world tasks using 50 demonstrations per task.

---

## 36. From a Few Demos to the Whole Table: Active Noise Maps for Spatial Generalization of VLA Policies

**Authors:** Jiurun Song, Chang Liu, Davood Soleymanzadeh, Minghui Zheng, Xiao Liang
**arXiv:** [2612.08215](https://arxiv.org/abs/2612.08215)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) policies exhibit broad manipulation capabilities, yet even simple changes in object placement can sharply degrade their performance. A key observation is that spatial shifts can disrupt the policy's early actions, preventing the robot from reaching states where its learned manipulation skills can succeed. For flow-based VLAs such as $\pi_{0.5}$, actions are generated from sampled noise, and different noise initializations can lead to markedly different behaviors. This inspires the central idea behind our work: can we identify effective noise interventions from just a few demonstrations and reuse them across unseen object locations? We introduce AIMS-VLA, a framework that transforms a few human demonstrations into reusable noise tickets and learns their spatial effectiveness through Bayesian active exploration. Each demonstration is distilled into a compact, two-phase noise intervention that steers the frozen policy toward a favorable interaction state before standard Gaussian noise sampling resumes. Short exploratory rollouts measure each option's approach error, informing a shared Gaussian-process posterior over spatial approach reachability. Guided by this posterior, a knowledge-gradient strategy selects placements with the highest expected coverage gain, tests available options, and requests demonstrations only when none reaches the target. Exploration stops when further placements no longer justify their cost. At deployment, the maps select the base policy or a ticket for the target location without exploratory trials. We evaluate AIMS-VLA on dense grids of feasible placements across LIBERO and on real-world disassembly with varying part positions. Our method improves the full-task success rate of $\pi_{0.5}$ by 56.00 and 52.22 percentage points in simulation and on a real robot, respectively, with fewer than six new demonstrations per task on average.

---

## 37. Behavior-Aligned Embodied Visual Restoration for Vision-Language-Action Models in Smoke-Obscured Environments

**Authors:** Qianfeng Yang, Xiang Chen, Jinhui Tang, ..., Jinshan Pan, Jiangxin Dong
**arXiv:** [2612.10315](https://arxiv.org/abs/2612.10315)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Dynamic smoke obscures action-relevant visual cues and can disrupt the closed-loop execution of vision-language-action (VLA) policies. Although visual restoration improves visibility, image fidelity alone does not determine whether restored observations support successful robotic manipulation. We propose SmokeVLA, a behavior-aligned embodied visual restoration framework that combines observation-dependent policy feedback with clean-reference supervision. Starting from an initial restoration, policy-driven evidence restoration measures the VLA's directional sensitivity to restoration-induced image changes and spatially attributes the resulting representation response. These signals condition a lightweight refinement branch. During training, discrepancy-aware representation learning derives global discrepancy and spatial attribution targets from the initial restoration and its clean reference, supervising shared refinement features through auxiliary prediction tasks. An action-consistency objective separately supervises the policy outputs induced by refined observations. We also build SmokeVLABench, comprising 80K paired clean and smoke-obscured observations with associated robot states, actions, and instructions. Experiments with six frozen VLA policies across 12 simulated manipulation tasks show improved task success over the evaluated visual restoration baselines.

---
