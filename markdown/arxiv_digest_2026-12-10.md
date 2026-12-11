# arXiv Daily Digest — 2026-12-10

**Mode:** direct
**Categories:** cs.AI, cs.LG, cs.RO, cs.CV
**Keywords:** VLA, RSI, RUA, agentic robot, self-improving robot, self-evolving robot, robot harness
**Papers found:** 22

---

## 1. HarnessWorld: Learning to Look Ahead for Efficient Recursive Self-Improvement of Agent Harnesses

**Authors:** Jiakang Yu, Yun Chen, Jian Yang, Pinyan Lu, Guanhua Chen
**arXiv:** [2612.15249](https://arxiv.org/abs/2612.15249)
**Categories:** Artificial Intelligence (cs.AI); Computation and Language (cs.CL); Machine Learning (cs.LG)

Recursive self-improvement allows agents to automate part of harness design by revising the software that governs how they act. Testing candidate edits across tasks requires repeated model calls and environment interactions. A world model could reduce this cost by predicting edit effects before execution. Yet one-step scores can undervalue edits that enable later gains, and a fixed model may lose accuracy as state and edit distributions shift. We introduce HarnessWorld, which models harness edits as state transitions and jointly predicts agent behavior and task performance. During multi-step lookahead, HarnessWorld proposes follow-up edits from predicted successor states and ranks paths by a weighted average of predicted task scores. It evaluates only the first edit of the highest-scoring path on real tasks and updates its World Model online using observed transitions from accepted and rejected edits. Compared with exhaustive evaluation, HarnessWorld achieves higher overall Task Goal Completion on AppWorld and a higher overall Mean Final Score on ScienceWorld. It reduces scored task executions by over 60% on each benchmark and end-to-end GPU hours by 44.2% on AppWorld and 42.9% on ScienceWorld.

---

## 2. Rethinking Search Agents Beyond Weights: Harness Evolution via Recursive Self-Improvement

**Authors:** Xikai Liu, Chunyang Li, Yingxin Li, ..., Bin Wen, Tingting Gao
**arXiv:** [2612.15230](https://arxiv.org/abs/2612.15230)
**Categories:** Artificial Intelligence (cs.AI)

A search agent's open-web capabilities depend not only on model weights but also on its harness, motivating test-time Harness Recursive Self-Improvement (Harness RSI). However, applying existing methods to open-web search presents challenges in verification, attribution, and editing: silent retrieval failures and noisy judge scores undermine verification, coupled layers without a causal ordering complicate failure attribution, and long, noisy execution trajectories make edit effects difficult to predict. We introduce SearchEvo, comprising two components: (1) a seven-layer decomposition that separates three Locked Evaluation Layers (sandbox, zero-cache gateway, and judge) from four causally ordered Evolvable Execution Layers (retrieval tools, evidence memory, loop control, and research planning); and (2) an evolution loop restricted to practice tasks that performs bottom-up diagnosis from judge-independent execution signals, applies ledger-guided single-layer edits, and filters candidates via a three-state acceptance gate. We evaluate SearchEvo on DRACO, ResearchRubrics, BrowseComp, and WideSearch using frozen DeepSeek-V4.1-Flash-1017, Qwen3.8-27B, and Qwen3.5-9B backbones. SearchEvo outperforms six external harnesses across model scales, improving DRACO scores by up to 10.1 points over the strongest external baseline, reducing tool calls by a factor of up to 6.9, and lowering end-to-end cost by up to 57%. Under uncapped evolution, DeepSeek-V4.1-Flash-1017 reaches 82.4 on ResearchRubrics and 88.3% accuracy on the full BrowseComp benchmark. These gains also generalize to unseen tasks. Harnesses evolved solely on the DRACO practice set transfer unchanged to ResearchRubrics, yielding zero-shot gains of up to 15.9 points.

---

## 3. Recursive Self-Improvement of Large Language Models: A Meta-Analysis

**Authors:** Eduardo C. Garrido-Merchan
**arXiv:** [2612.14864](https://arxiv.org/abs/2612.14864)
**Categories:** Artificial Intelligence (cs.AI)

Large language models are increasingly trained on their own outputs: a model samples solutions, a scoring rule selects among them, and the model is trained on the selection, often over several rounds. Studies of such loops report gains on their own models, benchmarks and numbers of rounds, so the size, variability and correlates of the change remain unknown. We present a systematic review and meta-analysis of weight-updating recursive self-improvement on verifiable mathematical and programming benchmarks. We define recursion as a composition of rounds and show, in an idealised model, that one round of filtering shifts the log odds of a correct answer by a constant, which yields reference shapes for trajectories across rounds. Each change is measured as a log odds ratio between the model before and after the loop on the same items, with an asymptotic variance derived under item-level pairing. From 3,452 unique search records, a frame of 134 records whose abstracts name a verifiable benchmark was screened in duplicate (k = 0.81). Full-text extraction with a blind duplicate check yielded 720 outcome series from 55 studies. Multi-round loops raise the log odds of a correct answer by 0.35 (95% CI 0.24 to 0.45), single rounds by 0.18 and online reinforcement-learning loops by 0.63, and every prediction interval includes losses. Only the type of loop survives correction for multiple testing, as an exploratory moderator. At equal round count single-round and multi-round loops do not differ, so the difference reflects additional rounds. On series reporting three rounds the increments shrink, consistent with recursion limited by the coverage of the base model, and the mean trajectory shows no acceleration. Few studies report compute-matched controls, so how much of the measured gain is new capability remains open.

---

## 4. RoboEscape: A Physical Escape-Room Benchmark for Diagnosing Dual-System VLAs

**Authors:** Sungwoong Kim, Donghoon Kang, Jaemin Lee, ..., Taeheon Kim, Youngjae Yu
**arXiv:** [2612.14646](https://arxiv.org/abs/2612.14646)
**Categories:** Artificial Intelligence (cs.AI); Robotics (cs.RO)

A dual-system robot can fail because its planner chose the wrong subgoal or because its policy could not execute the right one, and end-to-end success does not tell the two apart. We present RoboEscape, a benchmark of chained escape-room puzzles in Isaac Sim in which a mobile manipulator must discover clues and prerequisites and then physically act on them. RoboEscape diagnoses failures in two ways: it replaces the planner (System 2) or the executor (System 1) with a privileged reference at the subgoal handoff, and it reports success along six difficulty axes rated by humans rather than derived from model success. With execution supplied by the reference, the best of eight VLM planners escape one scenario, but none solves more than one of five puzzles in another; learned VLA executors succeed on 43% to 73% of puzzle trials. RoboEscape Dojo (RED), the accompanying platform, drives the simulated and real FFW-SG2 through one LeRobot and ROS 2 interface.

---

## 5. RayWrist: Geometry-Guided Wrist-Token Completion for Frozen Vision-Language-Action Models

**Authors:** Seunghun Baek, Minjae Lee, Won Hwa Kim
**arXiv:** [2612.14342](https://arxiv.org/abs/2612.14342)
**Categories:** Artificial Intelligence (cs.AI); Robotics (cs.RO)

Pretrained vision-language-action models (VLAs) heavily rely on wrist views that may be unavailable at deployment. We introduce RayWrist, a learned adapter that completes missing wrist features while keeping the pretrained visual encoder and policy frozen. Robot-camera geometry selects a tool-centered crop to expose local interaction cues and organizes its features in a tool-frame grid. A learned readout aggregates spatial evidence along wrist-camera rays to complete the policy's native wrist tokens. Deployment uses retained RGB observations, robot state, and camera calibration, without depth sensing or additional cameras. Since pretrained weights stay unchanged, the same policy can handle both full-view and missing-wrist settings by enabling adapters only as needed. With full-view conditioning alignment during adapter training, RayWrist exceeds native fine-tuning on LIBERO without wrist RGB by 7.7pp and 5.15pp for $\pi_{0.5}$ and GR00T N1.7, respectively. Experiments on RoboTwin 2.0 and a bimanual real robot further demonstrate effective adaptation to wrist-view loss. Beyond adaptation, jointly training RayWrist with the policy also improves head-camera-only learning on RoboCasa.

---

## 6. Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents in Daily Work

**Authors:** Jiaji Deng, Hao Chen, Yue Wu, Zhaoyang Liu, Bolin Ding
**arXiv:** [2612.15352](https://arxiv.org/abs/2612.15352)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Large language models (LLMs) are increasingly deployed as robot-use agents that directly control physical robots. However, most existing embodied benchmarks evaluate only isolated tasks, neglecting continual human interaction, persistent physical state, and cross-day self-improvement.
To address this gap, we introduce Robot Daily Exam (RDE), a benchmark in which an agent works 10 consecutive workdays in each of six realistic workplaces: Home, Office, Hospital, Library, Restaurant, and Supermarket. Each workplace includes a stateful user simulator that models daily routines and human-robot collaboration. Agents must operate continuously across workdays and distill interactive feedback into reusable workspace notes and control code, which tests their ability to self-improve in physical environments.
We evaluate frontier multimodal large language models (MLLMs) using the same Codex harness. Our main findings are threefold: (1) In the low-level motor-only (motors) mode, GPT-6.2 Astra (31.7%) and GPT-6.2 Sol (31.5%) substantially outperform all other models (0.3%-6.6%), and the top five models all achieve positive cross-day gains (+1.9%-6.1%). (2) Cross-day memory yields consistent improvements across model tiers (+13.2%); keeping workplace constraints as hidden context lowers Day 1 scores relative to upfront disclosure, but interactive feedback drives richer workspace accumulation, and hidden context overtakes disclosed context on Days 6-10. (3) Using the user simulator as a verifier closely tracks physical verification in overall model rankings, yet systematically overestimates subtask completion, underscoring the need to decouple dialogue feedback from physical verification.

---

## 7. GeoAuto: Output-Level Geometry Supervision for Driving VLAs

**Authors:** Feng Qiao, Wei Liu, Mingdian Liu, ..., Xianming Liu, Hang Zhang
**arXiv:** [2612.15210](https://arxiv.org/abs/2612.15210)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Artificial Intelligence (cs.AI); Robotics (cs.RO)

Vision-Language-Action (VLA) models bring the world knowledge of vision-language models (VLMs) to end-to-end autonomous driving, but they are pre-trained on 2D image-text alignment and encode little metric 3D structure. Existing methods provide geometry to the VLM either at the input level, as LiDAR or estimated depth, or at the feature level, as the features of a frozen 3D foundation model. However, they share two drawbacks: the VLM receives geometry instead of learning it, and the external geometry source remains in the inference loop. GeoAuto instead supervises geometry at the output level: the VLM predicts a metric point map from its own visual tokens, and an occupancy expert predicts class-agnostic occupancy and its scene flow. The targets are built offline from LiDAR and 3D boxes, and all geometry heads are removed after training, so GeoAuto remains a camera-only VLA with the inputs and latency of its base model. In our ablation studies, output-level supervision improves planning at no inference cost, whereas input- and feature-level injection fail to improve planning despite adding 37-62% latency and nearly doubling memory usage. Moreover, output-level supervision is effective only when the target is class-agnostic and its gradients reach a fully trained vision encoder. GeoAuto achieves the best planning results among compared methods on nuScenes without ego status, the highest driving score on Bench2Drive, and the highest PDMS on NAVSIM.

---

## 8. Hybrid Episodic-Recurrent Memory-Augmented Vision-Language-Action Models for Long-Horizon Manipulation

**Authors:** Jiacong Zhou, Jiaxu Miao, Yourun Lin, ..., Xiaoxing You, Jun Yu
**arXiv:** [2612.14495](https://arxiv.org/abs/2612.14495)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Artificial Intelligence (cs.AI)

Vision-Language-Action (VLA) models have emerged as a powerful paradigm for closed-loop robot control, yet their limited memory remains a critical bottleneck for long-horizon embodied manipulation. Existing memory-augmented VLAs typically rely on short temporal windows, recurrent memory, or keyframe-based visual memories. These approaches either emphasize recent context, compress away long-range information, or commit to keyframes before later decisions reveal what is needed, making it difficult to jointly maintain temporal continuity and preserve task-relevant evidence over long horizons. To address these limitations, we propose \textbf{HERM-VLA}, a Hybrid Episodic-Recurrent Memory Vision-Language-Action model that pairs a compact working state with fine-grained episodic memory accessed through query-dependent retrieval. The \textbf{Recurrent Working Memory} summarizes task progress in a small latent state updated at every decision, while the \textbf{Episodic Evidence Memory} stores backbone visual representations of past camera views. The backbone accesses this memory through hybrid memory attention in several layers, where each attention query attends to the current context together with a fixed number of the most relevant stored views. This hybrid design allows HERM-VLA to maintain temporal continuity and retrieve task-relevant evidence on demand, while keeping the token-level attention cost constant as the history grows. Extensive experiments on RMBench show that HERM-VLA surpasses the strongest prior method by 15.8 points in average success rate, demonstrating its effectiveness.

---

## 9. RoboMemo: Semantic-Guided Online Memory for Long-Horizon Vision-Language-Action Policies

**Authors:** Shulin Tian, Shoukang Hu, Heecheol Kim, ..., Yasuyuki Matsushita, Ziwei Liu
**arXiv:** [2612.14388](https://arxiv.org/abs/2612.14388)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Computer Vision and Pattern Recognition (cs.CV)

Long-horizon manipulation is inherently non-Markovian, as successful execution depends on task-relevant events that are no longer observable in the current input. While memory-augmented policies retain past experience, most actions merely move the robot, and only the few that cause a task-relevant change warrant a memory update. Effectively maintaining and utilizing semantic-guided online memory raises two coupled challenges: identifying when the observation stream provides sufficient evidence to record such a change, and how the retained history can be turned into actionable context for subsequent execution. We introduce RoboMemo, a semantic-guided online memory framework that couples memory maintenance with policy execution. For memory maintenance, a lightweight Status Head uses the current and preceding action chunks to anticipate when evidence of a task-relevant change is likely to emerge, while an execution controller localizes the corresponding evidence window as execution unfolds. A frozen multimodal writer then determines what semantic change is supported by the collected evidence and adds, revises, or removes memory terms accordingly. For memory utilization, the retained memory and localized visual evidence are jointly reasoned over to derive a short-horizon subgoal and a task-relevant visual keyframe that condition the vision-language-action (VLA) policy for subsequent execution. RoboMemo achieves 60.13% average success over the 16 RoboMME tasks and 42.5% over four real-robot tasks, outperforming the strongest baselines at 56.83% and 35.0%. With the same architecture and memory pipeline, it also surpasses the methods proposed with RMBench and RoboMemArena, reaching 76.2% and 43.5% task success.

---

## 10. Bind-and-Reconstruct Post-Training for VLA In-Context Learning

**Authors:** Taewook Kang, Minjae Lee, Minjae Lee, Jonghyun Choi
**arXiv:** [2612.14355](https://arxiv.org/abs/2612.14355)
**Categories:** Robotics (cs.RO); Machine Learning (cs.LG)

Vision-Language-Action (VLA) policies are fine-tuned to perform new tasks. However, fine-tuning for each newly encountered task incurs cumulative computational costs and task execution delays. Recent approaches thus enable In-Context Learning (ICL) in VLA policies through post-training, since pretrained VLA policies do not readily support ICL. Yet these approaches do not fully utilize demonstration information given as context, limiting task adaptation. To address this, we propose BRIDGE (Binding and Reconstruction for In-context Demonstration-Guided Execution), a post-training recipe that enhances the use of multimodal information in demonstrations by (1) binding action tokens to observation and instruction tokens within each demonstration to better capture their mappings and (2) reconstructing demonstration actions to encourage the use of demonstration information when predicting actions for the query. Experiments on multiple VLA backbones and benchmarks show that BRIDGE enables effective adaptation to new tasks, making use of multimodal information and outperforming state-of-the-art VLA ICL methods.

---

## 11. SpecRUA: Speculative Robot-Use Agents

**Authors:** Yu-Yang Qian, Xinghao Xie, Yuanbo Yang, ..., Hao Zhang, Peng Zhao
**arXiv:** [2612.14929](https://arxiv.org/abs/2612.14929)
**Categories:** Robotics (cs.RO)

Robot-use agents (RUAs) have emerged as a promising paradigm for robotic manipulation, where a large language model (LLM) operates a robot through a multi-turn loop of reasoning, tool calls, and actions. However, a critical issue of RUAs is the high end-to-end latency, since each action requires multiple rounds of reasoning and tool calls. Speculation is a natural way to reduce such latency and improve efficiency, but it is challenging to extend existing speculation from digital agents to the physical world, where actions are irreversible, slow, and state-changing. In this work, we propose SpecRUA (Speculative Robot-Use Agents), a parallel speculation framework tailored to physical embodied agents. SpecRUA uses a fast local drafter to overlap speculative work with both LLM reasoning and robot execution. Specifically, we view an RUA episode as a sequence of stages separated by actions, and introduce two components: (i) read-only speculation, which, within a stage, predicts the tool calls needed by the LLM and executes them in parallel with its reasoning, thereby reducing the query rounds of the LLM; and (ii) action speculation, which, between stages, prepares the follow-up tool calls during robot execution, and completes them on the actual new observation. Experiments on LIBERO-Pro and RoboTwin demonstrate that SpecRUA reduces the end-to-end latency by up to 19.0% and the output tokens of the LLM by up to 20.3%, with comparable task success rates.

---

## 12. FairACT: Evaluating Demographic Fairness in Vision-Language-Action Models

**Authors:** Andrey Moskalenko, Nazarii Karpov, Roman Tarasov, ..., Alexey K. Kovalev, Vlad Shakhuro
**arXiv:** [2612.14847](https://arxiv.org/abs/2612.14847)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

Vision-Language-Action (VLA) models are commonly built on pretrained vision-language models (VLMs). However, the impact of robotics-specific adaptation on demographic fairness remains poorly understood. As robots move toward general-purpose operation in the real world, their alignment must be assessed not only through what they say, but also through what they do. Evaluating a VLM backbone through textual responses alone is insufficient to characterize the behavior of a VLA model, whose robotics-specific adaptation modules and action-generation components determine its interactions with the physical world. Thus, we introduce FairACT, a benchmarking protocol for evaluating demographic fairness directly in VLA-generated actions. Using our framework, we probe gender and ethnic associations through 200 attribute questions spanning 7 thematic categories. We evaluate VLMs on simulator environment frames by predicting an answer from the observation, while VLAs are additionally executed in the environment, with their resulting actions interpreted as the model's answer. Using FairACT, we identify large demographic disparities in both state-of-the-art VLA actions and their corresponding VLM backbones. Overall, this work establishes a practical protocol for studying embodied alignment and supports the development of fairer general-purpose robots for real-world deployment. All code and data are made publicly available at this https URL.

---

## 13. FlashVLA: Wiener-Gated Asynchronous Event-VLA for High-Speed, Extreme Low-Light, and 3D Dynamic Manipulation

**Authors:** Zizhe Wang, Yi Huang, Jia Deng, Jianing Li
**arXiv:** [2612.14717](https://arxiv.org/abs/2612.14717)
**Categories:** Robotics (cs.RO)

Vision-Language-Action (VLA) models built on 10-30 Hz RGB cameras suffer severe motion blur, sensing-and-inference lag, and low-light signal-to-noise ratio (SNR) collapse during dynamic robotic manipulation. Conversely, synchronous event-frame VLA adapters lack physical reliability gating, causing dark-scene RGB noise contamination and global flicker flooding under illumination shocks. We present FlashVLA, an asynchronous Event-VLA that anchors a pretrained Vision-Language backbone onto a 50 Hz 5-bin event voxel stream via Event-Anchored Residual Fusion. We derive a scene-threshold-free, linear-radiance Wiener reliability estimator that self-calibrates a spatial-global RGB gate $g_{\mathrm{rgb}} \in [0,1]$ without privileged labels or scene-dependent thresholds, eliminate proprioceptive causal confusion in flow-matching action experts, enable 10 Hz-VLM / 50 Hz-Event asynchronous control, and introduce 3-line Action-Chunk Glide common-mode rejection (TG-CMR) against lighting strobes. Across four 500 Hz-subframe manipulation benchmarks, FlashVLA achieves 92.4 +/- 7.3% 3-seed grasp success on high-speed/dark interception (77.8 +/- 7.7% at 0.70 m/s vs. 4.4 +/- 3.8% for PUMA), 93.3% catching (100.0% semantic accuracy) on identical moving objects, 92.0% zero-shot 6.25 Hz strobe catching (100.0% dark-to-flash), and 66.7 +/- 9.9% on 3D gravity-accelerated ramps (6.4x PUMA).

---

## 14. GeoAct: Explicit Geometric Action Decoding for Vision-Language-Action Models

**Authors:** Jiahui Zhang, Dingran Dong, Yanfang Li, ..., Chao Yang, Pan Li
**arXiv:** [2612.14599](https://arxiv.org/abs/2612.14599)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) models provide an important foundation for generalist robot manipulation. Existing methods typically predict control commands conditioned on visual and language features. Although visual features retain information about changes in target position, the action expert must implicitly learn to translate this information into robot motion. Generated actions can therefore depend on demonstration layouts and struggle to adjust to target position changes during execution. We propose GeoAct, an Explicit Geometric Action Decoding framework that changes the action expert's output representation and decoding to generate motion relative to the interaction target. It consists of two connected modules. Task-related target selection (TTS) selects interaction targets from instructions and observations, providing a reference position for action generation. Geometric action decoding (GAD) defines image-plane motion directions relative to the target, uses the action expert's predictions to determine movement magnitudes, and converts the resulting image displacement and depth change into three-dimensional control commands using camera intrinsics and extrinsics. Thus, the action expert learns motion relative to the target, allowing actions to adjust as its position changes. Extensive experiments across multiple simulation benchmarks and real-world robot tasks demonstrate the superiority of our proposed method, particularly in adapting to changes in object layouts and perturbations to the robot's initial state, while maintaining a lightweight model.

---

## 15. ViewLA: Recovering Frozen VLA Performance through Active Camera Control

**Authors:** Woojin Jang, Seojin Ji, Junseo Park, Seungchan Kim, Hyung-Sin Kim
**arXiv:** [2612.14488](https://arxiv.org/abs/2612.14488)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) policies can fail familiar manipulation tasks when camera orientation or focal length changes. We propose ViewLA, a camera control framework that recovers task performance by aligning observations with the training camera geometry while keeping the VLA policy frozen. Assuming known training camera parameters and a fixed camera center, ViewLA uses the robot as a geometric reference. A lightweight prediction module reuses frozen VLA features to estimate image keypoint locations and a focal length correction factor, while proprioception provides the corresponding 3D keypoint positions. These measurements guide pan, tilt, and zoom control through PreAlign before manipulation and ChunkAlign during execution. Experiments with VLA policies across LIBERO suites show the highest average success for each policy under combined rotation and focal length perturbations, reaching 92.6-96.2% compared with 21.7-88.1% without correction. Through physical recapture, ViewLA also recovers task performance when both the gripper and target object are initially outside the external camera's field of view. These results show that active camera control can improve the robustness of frozen VLA policies.

---

## 16. Physical-Action Distillation: Learning VLA Policies from Heterogeneous Black-Box Teachers

**Authors:** Linglin Jing, Junpan Wu, Yuki Huang, bin Hu, Jun Yang
**arXiv:** [2612.14407](https://arxiv.org/abs/2612.14407)
**Categories:** Robotics (cs.RO)

Specialist robot policies often outperform generalist vision-language-action (VLA) models on hard tasks, which makes distilling them back into the generalist attractive. A common approach is on-policy distillation, and recent methods for VLAs supervise the student with the teacher's internal outputs, such as action-token distributions or flow-matching velocities. This requires white-box access to a teacher whose outputs have the same form as the student's, which excludes teachers from other model families or without a velocity field. It also requires both policies to share one action normalization, which does not hold even for two public pi0.5 checkpoints fine-tuned on the same benchmark. To remove both constraints, we propose Physical-Action Distillation (PAD), which treats the teacher purely as a black-box source of physical actions. PAD queries the teacher only for the actions it would execute at states visited by mixed teacher-student rollouts, normalizes these actions with the student's own statistics, and uses them as targets for the student's native flow-matching loss, so the training target is independent of the teacher's normalization, architecture and action chunking. Training jointly on general-skill demonstrations preserves the student's existing capabilities. On LIBERO-Long, PAD raises a pi0.5 student that has never seen a LIBERO-Long demonstration from 0.2% to 91.9%, close to its 93.8% teacher, and loses only 4 points under mismatched normalization, whereas velocity distillation loses 11 even with a static affine adapter. The same recipe distills pi0, GR00T N1.5, RL-refined and OpenVLA-OFT teachers without modifying the teachers.

---

## 17. MobileRUA: An Agent Framework for Household Mobile Manipulation

**Authors:** Zetian Song, Yijin Wang, Qize Yu, ..., Siwei Ma, Wen Gao
**arXiv:** [2612.14377](https://arxiv.org/abs/2612.14377)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

Household mobile manipulation alternates between cross-room search and bimanual manipulation. Driving this loop with one multimodal large language model (M-LLM) faces three obstacles: constrained workspaces obscure reachability in egocentric views, slow inference precludes high-frequency control, and local views lose room context. We present MobileRUA, a generalist robot-use agent (RUA) framework coupling spatial prompts, offline language priors, and two-tier primitives. MobileRUA projects single-arm reachability masks onto the head view for stance and arm choice, builds a truncated signed distance field (TSDF) map online via simultaneous localization and mapping (SLAM), and pairs goal-level and motion-level primitives to reduce queries while preserving low-level control. Without per-task training or routing, MobileRUA (GPT-6.2-sol) achieves a 0.5485 Q-score and 42.00% success rate on 100 BEHAVIOR-1K tasks, exceeding RoboHarness V2 (0.4572, 26.00%), and reaches a 70.5 five-dimension average on 37 RobotAgentBench tasks, surpassing Codex / Astra 6.2 (62.3).

---

## 18. Gaia-VLA: A Geometric Spatial-Adaptive Vision-Language-Action Model

**Authors:** Xin Liu, Qichen Tan, Ziyi Liu, Pingfu Chao, Zhijun Li
**arXiv:** [2612.14139](https://arxiv.org/abs/2612.14139)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) models have shown strong performance in robotic manipulation, but their performance can degrade when camera viewpoints and object poses differ from those encountered during training. Existing VLAs enhance spatial perception through multi-view fusion or explicit geometric representations, yet often cannot effectively model the relative geometry between visual observations and the robot's end-effector or integrate this geometry into action generation. To address this limitation, we propose Gaia-VLA, a hierarchical VLA framework with Visual-Action Spatial Guidance. Gaia-VLA transforms spatial geometric embeddings corresponding to external-view image regions into the end-effector coordinate frame, with global task semantics extracted by a vision-language model (VLM). With a task-guided geometry-aware attention mechanism, the model jointly fuses global task semantics, explicit visual-action geometric representations, and local observations for low-level action generation. This builds an explicit spatial bridge between high-level task understanding and local action execution. We evaluate Gaia-VLA on robosuite, ManiSkill, LIBERO-Spatial, and a real robotic platform. Across three simulation benchmarks, Gaia-VLA achieves the highest average success rates among the compared baselines under all three out-of-distribution settings. Under jointly unseen object and camera poses, Gaia-VLA achieves an average success rate of 59.3%, outperforming the representative geometry-aware VLA baseline and a large-scale VLA model by 7.3% and 14.3%, respectively.

---

## 19. GPS-VLA: Grounded Perceptual and Symbolic Memory for Vision-Language-Action Models

**Authors:** Kumar Manas, Sanjay Haresh, Pankhuri Vanjani, ..., Rudolf Lioutikov, Georgia Chalvatzaki
**arXiv:** [2612.14078](https://arxiv.org/abs/2612.14078)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

Vision-Language-Action (VLA) models have recently made significant progress in manipulation tasks; however, they still struggle with multi-stage, long-horizon, and non-Markovian tasks. These tasks require memory beyond current observations, often requiring the retention of both fine-grained visual information from past observations and task-specific knowledge accumulated across events. Existing approaches use keyframes, context-window scaling, textual memory, or explicit records, and some combine multiple representations. However, combining these representations does not guarantee that both effectively contribute to action generation: task-level descriptions may lack the spatial grounding needed for precise actions, while naive integration of textual history can degrade performance. We argue that these complementary requirements are best addressed through memory pathways that serve different functional roles. In this work, we introduce GPS-VLA, a dual-memory design that equips pretrained VLA policies with complementary perceptual and symbolic memory. Perceptual memory provides a compressed visual history of the entire episode and directly modulates action execution. In contrast, symbolic memory provides a structured task-state representation and semantic relationships to capture past events and track progress that perceptual memory may not explicitly represent. A training-only goal-cell loss makes the policy act on the symbolic records rather than merely receive them. Extensive real-world, simulation, and OoD experiments validate GPS-VLA's effectiveness in long-horizon, memory-dependent manipulation tasks. Project page: this https URL

---

## 20. Asking Only When Necessary: Selective Human Intervention for Lab-Protocol-Aware VLA Adaptation

**Authors:** Yu Zhou, Guoyue Xu, Zhiyuan Li, ..., Tengfei Luo, Mengxue Hou
**arXiv:** [2612.14004](https://arxiv.org/abs/2612.14004)
**Categories:** Robotics (cs.RO)

Self-driving laboratories (SDLs) aim to reduce human effort through robotic automation, yet laboratory operation often involves site-specific safety protocols that require contextual human judgment unknown to a pretrained vision-language-action (VLA) policy. Continuous human supervision provides safeguards, but limits the autonomy and scalability that SDLs seek to achieve. We introduce ProtoAsk, a protocol-aware human-intervention framework that learns when a pretrained VLA-generated action chunk should request human review, therefore reducing the human effort in providing corrective demonstrations. ProtoAsk maintains a context-action graph representing relational patterns of candidate motion, objects, scene changes, interaction history, and implicitly captures information of protocols from online human intervention data. When intervention is requested, the corrective human demonstration is further used to finetune the underlying VLA, enabling progressive adaptation to meet the unknown protocols. We validate performance of ProtoAsk through experiments in chemical lab setups. Across three laboratory protocols, our algorithm achieves 0.921 +/- 0.009 ASK/EXECUTE AUROC and reduces human queries by 41.5% relative to random querying at the same 10% missed-intervention tolerance. The learned ASK decision also generalizes to unseen objects and scene configurations, achieving 0.915 +/- 0.013 AUROC. Project website this https URL

---

## 21. Steering Frozen Vision-Language-Action Policies via Training-Free Instruction Write-Back

**Authors:** Yu-Fan Lin, Chih-Chung Hsu, Xin Li, Ming-Ching Chang
**arXiv:** [2612.14234](https://arxiv.org/abs/2612.14234)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Robotics (cs.RO)

Vision-language-action (VLA) policies follow instructions reliably on training scenes. However, given a new instruction in a familiar scene, a frozen policy often starts toward the named object and drifts back to the side its training prior prefers in closed loop. On two mugs differing only in color, $\pi_{0.5}$ aims its first action at the named mug on every start, yet picks it in only half of episodes, failing on the same side as visual feedback overwhelms the language cue. Probing nine VLA families, we find two regimes: instruction-infused (Type A) models carry language features into the image keys and values read by the action expert, while text-confined (Type B) models do not. In Type A models like $\pi_{0.5}$, this visual cue is too weak to resist the prior. Leveraging this property, instruction write-back amplifies the differential signal in image keys and values attended by the action expert without retraining, masks, or action-space guidance. At every call, it writes the frozen model's own difference between the instruction and a neutral prompt back at a fixed norm, needing no competing prompt. On fresh held-out starts, it lifts named-mug picks from 50.8% to 94.2% (a same-size random direction does nothing), outperforms tuned action guidance and Pathway-Separated Guidance in paired runs, and doubles LIBERO-CF success (11.4% to 22.8%) at a 4.05-point cost on original LIBERO.

---

## 22. InteractVLA: Self-Improving Autonomous Driving through Imagined Interaction

**Authors:** Pin Tang, Guoqing Wang, Xiangxuan Ren, ..., Liping Hou, Chao Ma
**arXiv:** [2612.14504](https://arxiv.org/abs/2612.14504)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Vision-Language-Action (VLA) models have shown strong potential for autonomous driving, yet their learning remains largely confined to fixed offline demonstrations. Such offline training provides little supervision from the states and consequences induced by the policy's own decisions, limiting continual self-improvement. We present InteractVLA, a framework for self-improving autonomous driving through imagined interaction. Rather than using predicted futures only for reasoning or action evaluation, InteractVLA converts action-conditioned future transitions into multi-step policy-induced experience for policy optimization. To enable efficient imagined interaction, we introduce an Asymmetric Action-Transition Dual Transformer that jointly performs action generation and transition modeling within a single forward pass, while compact transition tokens capture action-induced changes without reconstructing complete future observations. We further propose interaction-aware feedback to maintain reliable supervision as imagined states deviate from logged traffic, together with an interaction-specific return-to-go objective for temporal credit assignment under GRPO. On NAVSIM v1, NAVHARD, and Bench2Drive, InteractVLA achieves 93.2 PDMS, 41.2 EPDMS, and a Driving Score of 91.13, respectively. Under 5-second continued planning on NAVSIM, it achieves 88.3 PDMS, outperforming DynVLA by 8.4 points. These results demonstrate the effectiveness of learning from imagined interactions for self-improving autonomous driving.

---
