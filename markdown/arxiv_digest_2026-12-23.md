# arXiv Daily Digest — 2026-12-23

**Mode:** direct
**Categories:** cs.AI, cs.LG, cs.RO, cs.CV
**Keywords:** VLA, RSI, RUA, agentic robot, self-improving robot, self-evolving robot, robot harness
**Papers found:** 18

---

## 1. InfoGainVLA: Maximizing Visual Information Gain through Action Guided Multi-View Sparsification

**Authors:** Wei Yao, Jing Xia, Ziwei Wang, Chuyao Wang, Shiyan Hu
**arXiv:** [2612.37219](https://arxiv.org/abs/2612.37219)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Artificial Intelligence (cs.AI)

Vision-language-action (VLA) models have been widely adopted for robotic manipulation, yet processing large numbers of visual tokens incurs substantial computational overhead. Visual token pruning offers a promising approach to improving inference efficiency. \rev{Beyond reducing token count, efficient VLA inference requires maximizing information gain for action prediction under constrained visual token budgets.} In this paper, we introduce InfoGainVLA, an action guided multi-view sparsification framework that adaptively exploits visual information across camera views. With the VLA backbone frozen, a lightweight Action Guided Token Prioritizer (AGTP) with only 0.725M trainable parameters jointly prioritizes action relevant tokens across views to exploit complementary visual information under a shared budget. \rev{To effectively learn and exploit token information utility,} AGTP is trained through differentiable attention gating for soft-to-hard alignment and optimized with ground-truth priority to prioritize accurate action prediction while preserving complementary teacher guidance. On LIBERO, InfoGainVLA slightly outperforms the dense OpenVLA-OFT baseline with only 25\% of the original visual tokens. It maintains a 95.9\% average success rate at 87.5\% pruning while achieving a 1.89$\times$ inference speedup. InfoGainVLA further achieves the highest average success rates and inference speedups among the evaluated pruning methods on StarVLA-$\alpha$ and $\pi_{0.5}$. Real-world experiments on the Franka FR3 demonstrate a 1.87$\times$ inference speedup on NVIDIA Jetson Thor with comparable manipulation performance.

---

## 2. PIVOT: Reference-Calibrated Progress from Vision-Language-Action Representations

**Authors:** Anda He, Haojian Huang
**arXiv:** [2612.36440](https://arxiv.org/abs/2612.36440)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Machine Learning (cs.LG)

Fine-grained task-progress estimation is central to process reward modeling for robot manipulation: feedback must recognize milestones such as securing a grasp and distinguish continued holding from an object slipping. Existing progress estimators often track the broad temporal arc of an execution yet struggle to separate visually similar states with markedly different task progress. We introduce PIVOT, which constructs fine-grained progress feedback from frozen vision-language-action (VLA) representations using a single successful demonstration. Its core mechanism combines the task stage inferred from these representations with their overall strength of agreement with the reference trajectory. The demonstration provides both the progress coordinate and the calibration targets, combining both signals into a single progress function without training a separate reward model. Evaluated on local manipulation state gains in official LIBERO demonstrations and trajectory-level temporal ordering on real-robot Open X-Embodiment demonstrations, PIVOT tracks execution order closely and identifies local progress gains more accurately than compared estimators. The same feedback improves task success when selecting among short action previews and supplies effective weights for offline reward-weighted behavior cloning.

---

## 3. Vision-Language-Action Models are Inherent Verifiers: Test-Time-Scaling via Likelihood-Based Visual Prompting

**Authors:** Donghwan Kim, Taewook Kang, Hyeonbeom Choi, Jonghyun Choi, Tae-Kyun Kim
**arXiv:** [2612.36153](https://arxiv.org/abs/2612.36153)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Artificial Intelligence (cs.AI); Machine Learning (cs.LG); Robotics (cs.RO)

Test-time scaling (TTS) has recently emerged as a powerful paradigm for improving Vision-Language-Action (VLA) models without requiring expensive fine-tuning. However, existing TTS approaches typically rely on training external verifiers or are strictly limited to autoregressive action decoders. To address these limitations, we introduce Likelihood-Based Visual Prompting (LVP), a training-free, verifier-free test-time scaling framework and reveal that generalist VLA policies can serve as their own inherent verifiers. LVP first projects action candidates directly into the 2D image space via perspective-aware action projection, overlaying future trajectory and gripper poses as structured visual prompts. We then reframe action verification as an evaluative Visual Question Answering (VQA) task. By prompting the VLA to evaluate the quality of the visually prompted action via a multiple-choice question (e.g., grading the action from "Poor" to "Excellent"), we leverage the model's internal conditional token likelihoods to compute an expected action quality score for candidate ranking. Furthermore, we introduce an attention-guided token pruning mechanism to alleviate the computational overhead of processing multi-sample visual prompts. By leveraging the visual attention maps generated during the action proposal stage, LVP dynamically discards task-irrelevant visual tokens during the verification phase. In the experiments, LVP improves autoregressive and diffusion/flow-matching based VLA models across diverse simulation and real-world benchmarks.

---

## 4. Where Low-Bit VLA Policies Fail: Layer Isolation and Conditional Recovery on LIBERO-Spatial

**Authors:** Khagendra Khatri, Moayed Daniel Daneshyari
**arXiv:** [2612.35884](https://arxiv.org/abs/2612.35884)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Machine Learning (cs.LG)

Which weights cause a robot policy to fail after quantization, and when does restoring them recover task success? We test vision-language-action policies in paired closed-loop episodes on LIBERO-Spatial using simulated weight-only quantization. In Cosmos Policy, symmetric per-channel four-bit rounding of the timestep embedder alone reduced success from 97/100 to 0/100 across two disjoint panels. On one 50-episode panel, quantizing only the first timestep projection yielded 0/50 successes, while quantizing only the second yielded 50/50. Keeping the first projection at reference precision while quantizing the other 453 eligible linear weight tensors recovered 48/50, compared with 49/50 at reference precision. Grouped four-bit rounding of all 454 tensors also reached 49/50. In OpenVLA-OFT, protecting the action-output projection raised four-bit success from 8/50 to 49/50 but left per-channel three-bit success at 0/50. In Octo-Small, quantizing the output projection alone eliminated success, while restoring it in the four-bit head recovered 23/50 against 35/50 at reference precision. These results show why testing a layer in isolation and measuring the benefit of protecting it answer different questions. The experiments assess sensitivity in simulation. Deployment speed and memory use remain unmeasured.

---

## 5. PlanSpan: Learning Adaptive Execution Horizons for Vision-Language-Action Models

**Authors:** Aleksandar Krnjaic, Guodong Long, Dinh Dang Khoa Le, Dikai Liu
**arXiv:** [2612.36206](https://arxiv.org/abs/2612.36206)
**Categories:** Robotics (cs.RO); Machine Learning (cs.LG)

Vision-language-action (VLA) models have demonstrated strong performance in robotic manipulation, yet the conditions under which a given execution horizon maximises task success are an open research question. The execution horizon sets how many actions the robot takes before incorporating a new observation, resulting in a trade-off between timely corrections at short horizons and coordinated motion with less frequent inference at long horizons. State-of-the-art methods for adapting VLA execution horizons often use visual or motion cue heuristics derived from demonstrations to predict a horizon or trigger replanning during execution. We introduce PlanSpan, a horizon policy trained with reinforcement learning to select how many actions to execute from each sequence proposed by a frozen VLA. We formulate horizon selection as a Semi-Markov decision process in which each decision spans the execution of a selected action prefix. We train a lightweight horizon policy conditioned on the proposed action sequence, visual features and proprioceptive information to select an optimal execution horizon, using a single undiscounted terminal reward. We introduce the Horizon Wager, an analytically solvable task, and prove that a policy optimised for success alone outperforms the best fixed baseline while making fewer queries. Across two VLA backbones on 50 MetaWorld tasks, PlanSpan achieves a 7.9-10.5% higher success rate with 71.4-74.1% fewer VLA calls per episode than the most successful baseline for each backbone. Project page: this https URL

---

## 6. RUA-Arena: Benchmarking Recursive Self-Improvement for Robot-Use Agents

**Authors:** Xingwu Zhang, Jingyi Zhang, Yuxi Wei, ..., Jiangning Zhang, Jiaxing Huang
**arXiv:** [2612.37516](https://arxiv.org/abs/2612.37516)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

Robot-Use Agents (RUAs) pair a foundation model with a software harness of code, skills, and memory, enabling iterative self-improvement through physical trial and error. Existing robotics benchmarks mainly compare models under one fixed harness or examine self-improvement within a single system, leaving open how competing harnesses transfer beyond their practice environments. We introduce RUA-Arena, a harness-centric benchmark for embodied recursive self-improvement that compares seven harnesses on three base models across four robots and eight indoor scenes, totaling 4,410 evaluation episodes drawn from 539 verified instances. Under a Practice $\rightarrow$ Freeze $\rightarrow$ Transfer protocol, six adaptive harnesses and a zero-shot baseline are evaluated across five targeted shifts in scene, object, task rule, instruction, and embodiment, plus a compositional split, under RGB-only observation and isolated verification. Our evaluations show that self-improvement transfers strongly on capable base models, where the best adaptive harness reaches 68.9% held-out success, but stalls on weaker ones. The leading harness also shifts across base models and under wall-clock time constraints. The project page and leaderboard are available at this https URL.

---

## 7. StreamingRUA: Physical Choices Are All You Need for Streaming Robot-Use Agents

**Authors:** Ruotong Wang
**arXiv:** [2612.37232](https://arxiv.org/abs/2612.37232)
**Categories:** Robotics (cs.RO)

A streaming robot-use agent moves while its large language model (LLM) is still deciding what to do. Because of model latency, the motion comes before the answer and uses up the robot's ability to carry the answer out. We ask which future requests stay within its power. Under a fixed reporting protocol, the sets of requests that one policy can keep achievable, the robot's physical choices, determine the best guaranteed success for every prior over requests. They shrink in two ways. Each command shared before a report makes more pairs of requests incompatible, whatever the motion. The motion itself takes single requests out of reach. For independently bounded axes, one separation law gives the exact condition for both. On seven simulated arms, one motion serves two requests in 92.5% of cases on one side of the predicted boundary and in 2.4% on the other. Once a request is named, the outcome follows its margin, the reach left to spare when the report arrives. The sign of the margin classifies 98.9% of outcomes across five controllers on a Panda arm, and a rule that maximizes margin closes the gap between two planners that predict the same success. The law also forecasts when preserving choices begins to pay on an actuator with hidden lag and backlash. With a full-duplex model that hears a correction while it speaks, the resulting controller keeps the final request reachable 0.78 s longer than following the latest command. Finally, hearing a correction early differs from having to act on it early. In a catching task, turning 10 ms later raises success by 12.34 points, mostly because the arm then clears a falling parcel. An instruction is worth what the robot's motion has left it able to change.

---

## 8. Learning to Generalize across Visual Domains for Vision-Language-Action Models

**Authors:** Haoyu Zhang, Yiyang Chen, Yuwei Wu, ..., Yunde Jia, Lifeng Fan
**arXiv:** [2612.37227](https://arxiv.org/abs/2612.37227)
**Categories:** Robotics (cs.RO)

While Vision-Language-Action (VLA) models excel at mapping multimodal inputs to complex robotic actions within their training distributions, their success drops sharply under novel visual shifts (e.g., altered lighting or shifted camera poses), where fine-tuning requires costly target-domain data or gradient updates that hinder rapid deployment. To address this, we present COMET, a COndition-aware METa-learning framework that adapts VLA models to out-of-distribution visual domains. Specifically, we optimize a hypernetwork end-to-end across diverse visual domains using the action objective of the base VLA model. By encoding semantic and geometric representations, the hypernetwork directly outputs condition-specific LoRA weights. This single forward pass instantly adapts the frozen model to unseen environments, bypassing test-time fine-tuning or gradient updates. The framework remains model-agnostic, supporting VLA models with a differentiable action objective. To evaluate adaptation under various visual domains, we introduce the Ladder benchmark, a severity-graded evaluation protocol built upon LIBERO and RoboTwin, each grading several visual perturbation axes at three severity levels with compound conditions combining up to four simultaneous shifts. Extensive evaluations across simulations and real-world deployments demonstrate that COMET achieves robust out-of-domain adaptation across visual perturbation axes without compromising in-domain performance. The project page is at here.

---

## 9. Agentic Robotic Ultrasound with an LLM Coding Agent

**Authors:** Joonho Seo, Seongbo Shim, Deokgi Jeong
**arXiv:** [2612.37225](https://arxiv.org/abs/2612.37225)
**Categories:** Robotics (cs.RO)

Autonomous robotic ultrasound has relied on organ-specific imitation-learning policies or predesigned scan procedures, so data collection and training, or procedure design, must be repeated whenever the target organ or examination purpose changes. This paper proposes agentic robotic ultrasound, in which a large language model (LLM) coding agent writes the control code itself, instead of calling prepared tools, and scans autonomously from natural-language instructions. A general-purpose coding agent without task-specific training or fine-tuning was given only shell access, together with a device description, safety rules, and task instructions in natural language. The agent mapped the anatomical terms in the instructions to positions and directions on the scan target, wrote perception, calibration, and force-control code to bring the probe into contact, and interpreted the ultrasound images to decide the next probe motion. Three tasks were evaluated on an upper-abdominal phantom: a caudal scan from the epigastrium, acquisition of the short- and long-axis views of the kidney, and the search for and revisit of a liver lesion. In 15 runs with the phantom repositioned before each run, the agent completed the tasks without user guidance and met the success criteria in 12 (80%). Because the agent states the reason for each scanning motion in natural language, a human can review and correct it verbally, and the resulting procedures and code are accumulated, after human approval, in a skill plugin for reuse in later tasks. This study shows that LLM-based robot control can extend beyond object manipulation to medical robotic tasks requiring both anatomical knowledge and contact control.

---

## 10. ForceSteer: Force-Guided Noise and Compliance Steering for Real-World VLA Reinforcement Learning

**Authors:** Yuxuan Xiao, Changtong Chen, Yao Li, ..., Jianmin Ji, Yanyong Zhang
**arXiv:** [2612.37085](https://arxiv.org/abs/2612.37085)
**Categories:** Robotics (cs.RO)

Recent work leverages effective reinforcement learning (RL) strategies to further improve pretrained Vision-Language-Action (VLA) models by steering action noise. However, applying such approaches to contact-rich manipulation faces three practical challenges. First, vision-only noise steering lacks explicit force/torque feedback to capture fine-grained contact dynamics that are important for action noise initialization. Second, directly steering action noise across high-dimensional action spaces and temporal horizons leads to inefficient exploration. Third, low-frequency action chunk generation limits timely responses to high-frequency contact variations during execution. To address these challenges, we propose ForceSteer, a force-aware real-world RL framework that enhances pretrained VLA models through force-guided action noise steering and adaptive compliance control. Specifically, to determine how to steer VLA actions under varying contact conditions, ForceSteer incorporates recent force/torque history alongside visual and proprioceptive observations into the noise initialization. Moreover, to improve exploration efficiency, we introduce an autoregressive noise generation mechanism that decomposes high-dimensional latent noise into consecutive low-dimensional blocks. During execution, to enable timely responses to contact variations, we develop a force-adaptive compliance control strategy that dynamically adjusts action execution using high-frequency force feedback. Additionally, we design force-aware rewards that penalize excessive interaction forces, force fluctuations, and abrupt motions to encourage safe and stable contact behavior. Extensive real-robot experiments on diverse contact-rich manipulation tasks demonstrate that ForceSteer outperforms competing methods in task success rates while reducing peak interaction forces in assembly tasks.

---

## 11. Alignment-Keyed Replay: Retrieving by Execution Phase to Specialize Vision-Language-Action Models

**Authors:** Mateo Andrés Valcárcel Ríos, Eleni Dimitra Papadopoulou, Gabriel Esteban Quiñones Morales, ..., Mariana Isabel Cifuentes Robledo, Jason Scott
**arXiv:** [2612.36454](https://arxiv.org/abs/2612.36454)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

When a robot specializes a pretrained policy by replaying past experience, the replayed samples should match what the robot is doing, not merely what it sees. A recent experience-replay method for vision-language-action (VLA) models retrieves stored samples by cosine similarity between frozen visual embeddings, so frames from different stages of a manipulation that look alike, such as approaching an object and retreating from it, can retrieve each other. We propose phase-aware replay, which changes only the key that ranks replay candidates. To separate the stage of execution from appearance, a causal temporal encoder maps a short window of past visual embeddings to a temporal key, and we train this encoder with an existing self-supervised video-alignment objective on successful trajectories. Retrieval then ranks stored samples by a weighted sum of visual and temporal-key similarity, and the policy, adaptation objective, replay capacity, and inference procedure stay unchanged. We adapt OpenVLA to 10 held-out LIBERO-Long and LIBERO-Spatial tasks under appearance and layout shifts and compare phase-aware replay with seven baselines, including matched cosine retrieval and keys built from elapsed time or pooled frame history, and two reference conditions. In our experiments, 34% of the five nearest cosine neighbors come from an incompatible phase. Phase-aware replay raises the fraction of phase-compatible neighbors by 16 points and raises macro target-domain success with 12 target demonstrations by 6.4 percentage points relative to matched cosine replay (paired 95% confidence interval [2.3, 10.5]), with a 0.9-point drop in prior-domain success. The results suggest that retrieving by execution phase rather than appearance aids low-data specialization when visually similar frames recur across stages of a task.

---

## 12. MemSeek: Learning Whole-Body Search and Spatial-Memory Recall for Humanoid VLAs

**Authors:** Daesol Cho, Wontaek Kim, Donghoon Baek, ..., Joonho Lee, Sehoon Ha
**arXiv:** [2612.36166](https://arxiv.org/abs/2612.36166)
**Categories:** Robotics (cs.RO)

Everyday tasks are often partially observable, and people handle them by finding unobserved objects through active perception and returning to observed ones through spatial memory. However, prior robot policies focus on only one of the two. We hypothesize that coordinating visual search and memory-guided return within one vision-language-action (VLA) policy improves task performance over either ability alone. Coordinating the two is challenging because the same body and gaze motions draw on different information: the current image during search and the memory of an object outside the image during return. We present MemSeek, a whole-body VLA that selects its current target from a map-anchored object memory. A vision path learns to search from the current image through demonstrations with a head-following neck camera, and a gated memory path learns to return to the selected out-of-view target from the memory. To train both paths, we collected 60 hours of teleoperated demonstrations with whole-body, dexterous-hand and neck actions. Given language instructions, MemSeek enables a real Unitree G1 to carry a frying pan, push a laundry basket and kick a ball in scenes where the required objects are not all in view. In preliminary trials, its learned search reached an unobserved object in 39.8% less time than a scripted scan, and its memory found a hidden target in 64.2% less time than $\pi_{0.5}$. Project page: this https URL

---

## 13. LongRua-Mech: Agency Above, Accountability Below for Compositional Robot-Use Agents

**Authors:** Dongping Liu, Wei Xiong, Chao Hua, Fei Huang
**arXiv:** [2612.36158](https://arxiv.org/abs/2612.36158)
**Categories:** Robotics (cs.RO)

We present LongRua-Mech, a training-free, contract-governed robot-use agent runtime built on an explicit architectural separation: policy agency above, deterministic physical accountability below. Unconstrained code-as-policy agents can transport after an empty grasp, act on stale viewpoints, or place slow model turns inside contact loops, whereas mandatory templates restrict multi-axis manipulation. Backed by frozen SAM 3 perception, LongRua-Mech's layered runtime (L0--L5) pairs episode-local Python composition with (i) a dual-ingress recursive observation allowlist satisfying conditional metadata noninterference and byte-identical static prompts; (ii) a motion-versioned HostCustodyLedger and strong-Kleene three-valued evidence algebra (F < U < T) decoupled from configurable release admission rules A(s) (strict, selective, advisory) across four generic support geometries (planar, container, hanging, seated insertion); and (iii) geometry-preconditioned transfer routing alongside read-only multi-view wrist triangulation and a native-rate (25 Hz) residual-monitored contact servo. On the four-dimension RoboDojo-Sim Agent Track (1,700 episodes, 46 ledgers, single seed; Open not evaluated on this track), GPT-6.3 Astra high achieves 90.43 Score / 88.27% equal-dimension SR (87.18% pooled) locally (default guards off; fail-safe refinement, 0/815 accepted; pending official verification in XPolicyLab#292). Across 10,610 scored episodes, matched ablations show +30.54 pp (GPT-6.2 Sol) and +19.25 pp (Astra) over minimal stepwise control, +25.83 pp from optional over mandatory routing and +12.50 pp over bundled no_servo on Sol, and +12.55 pp (Sol) / +11.30 pp (Astra) recovery from selective over strict admission. Clean-room fixtures verify 200/200 blind-release refusal and <=0.165 mm refinement accuracy, and a supplementary audit notes evaluator port-closure effects on finish declarations.

---

## 14. RT-Glance: Context-Aware Adaptive Reasoning for Driving VLAs

**Authors:** Bimal Thapa Magar, Dawei Chen, Yingcong Li, Qingzhao Zhang, Liangkai Liu
**arXiv:** [2612.35707](https://arxiv.org/abs/2612.35707)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Robotics (cs.RO)

Vision-language-action (VLA) models offer a promising paradigm for autonomous driving, but their high inference latency hinders real-time deployment on edge devices. A 10 Hz planner allows 100 ms per step, yet Alpamayo-R1 takes 172 ms on an H100 GPU even with FlashDrive, a state-of-the-art acceleration pipeline. Existing driving VLAs perform context-agnostic computation, processing all camera views at every step regardless of relevance. Our key insight is that the amount and spatial distribution of visual information needed for accurate planning vary across driving contexts, creating an opportunity for inference optimization.
We present RT-Glance, a lightweight framework that adapts VLA reasoning computation to driving context. Unlike existing acceleration techniques, RT-Glance determines where computation is needed before processing new frames. It projects a corridor along the model's previous trajectory into each camera, encodes only cameras that see it, and refreshes tokens ranked highest by a learned scorer. Other tokens retain their previous representations, allowing the model to maintain a view of the whole scene. To prevent incorrect plans from persisting without correction, RT-Glance bounds every token's age and refreshes the whole scene at low speed. We evaluate RT-Glance on three Alpamayo models (2B to 10B parameters) across server and edge GPUs. On an H100, it runs Alpamayo-R1 and Alpamayo 1.5 in about 81 ms per step, meeting the 100 ms deadline in 99% of steps. This is a 2.1x speedup over FlashDrive without accuracy degradation on either model. On a Jetson AGX Thor, it accelerates Alpamayo 2 Edge by 2.7x with no accuracy loss. These results show that driving context provides a new, complementary dimension for VLA inference optimization, improving the latency-accuracy trade-off for real-time deployment on resource-constrained edge devices.

---

## 15. Knowing Is Not Doing: Reducing the Knowing-Doing Gap of Driving VLAs with Attention-Guided Distillation

**Authors:** Shamoun Gergi, Truls Nyberg, Yunus Emre Sahin, Olov Andersson
**arXiv:** [2612.36909](https://arxiv.org/abs/2612.36909)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Recent driving vision-language-action models (VLAs) are trained to predict explicit spatiotemporal information about their surroundings. However, our analysis reveals that this knowledge does not always translate into safe actions. For example, in roughly one-third of Qwen-Drive's NAVSIM navtest collisions, its planned trajectory intersects its own forecasts of surrounding vehicles. This suggests that the VLA's scene representation contains collision-relevant information that its action expert does not reliably act on. We demonstrate this knowing-doing gap for two recent VLAs with different types of spatiotemporal knowledge, namely Qwen-Drive and DriveVLA-W0. To address the gap, we introduce RAWD (Reweighted Attention With self-Distillation). During training, a teacher network increases the action expert's attention to hazard tokens identified by the model itself. A student learns to reproduce this behavior, so that the model can be deployed without additional inference cost. On NAVSIM navtest, RAWD reduces collisions by 29% for Qwen-Drive and 27% for DriveVLA-W0, while reducing time-to-collision violations by 25% and 19% respectively. In contrast, plain trajectory-imitation fine-tuning on the same data reduces neither. The gains transfer zero-shot to nuReasoning, reducing agent collisions by 13% and 8%, and to closed-loop evaluation on held-out AlpaSim PAI-AV scenes, reducing time-to-collision infractions by 7% and 10%. Additionally, supervision based on ground-truth perception yields smaller collision reductions than supervision guided by the model's explicit spatiotemporal knowledge. Project page: this https URL

---

## 16. ForceDuplex: Full-Duplex Force-Aware Robot Agents that Listen, Feel and Revise While Acting

**Authors:** Wangyu Sun, Shuai Li, Yuhua Zheng, ..., Suoquan Wu, Yihong Zhao
**arXiv:** [2612.36391](https://arxiv.org/abs/2612.36391)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Many robot agents process new instructions only after the current action or inference step ends. We introduce ForceDuplex, a full-duplex robot-use agent that integrates language, vision and force feedback while moving and in contact. A semantic-physical contract lets a vision-language model (VLM) steer a fast local controller through versioned, time-limited and revocable commands. In-generation interleaving allows new instructions and contact evidence to enter the same VLM context during decoding. The agent revises its goal through scoped updates that can refer to an object's force history. A warm-up pass compiles the scene into a variable-size set of action embeddings. A 2.6 MB force-gated pointer head selects among these actions without a fixed action vocabulary. A hybrid contact solver reports stalls and infeasibility to the agent, triggering retreat, re-observation and re-entry. Across 432 paired MuJoCo tasks, full ForceDuplex achieves 90.0% completion, compared with 38.9% for a half-duplex agent and 49.3% for an admittance baseline. It recovers 48/48 jammed insertions and handles 96/96 mid-motion edits. Median simulated command revocation time is 4 ms, compared with 2.4 s for the half-duplex agent. In an offline evaluation, the pointer head achieves 97.8% zero-shot action-selection accuracy on held-out object names and phrasings, with a 95th-percentile latency of 58 ms on a single RTX 4090. In a supervised hardware trial, a UR5 with wrist force sensing and a 125 Hz control loop picks up an unseen object and places it on an unseen platform in response to an open-vocabulary instruction.

---

## 17. HomeBody: A Humanoid That Explores, Remembers, and Acts on Its Own

**Authors:** Gio Huh, Cayden Gu, Takara E. Truong, ..., C. Karen Liu, Guy Tevet
**arXiv:** [2612.36163](https://arxiv.org/abs/2612.36163)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

We introduce HomeBody, a platform that enables humanoids to perform open-ended tasks in unfamiliar environments. Our method combines off-the-shelf frontier vision-language models (VLMs), self-collected scene context, and reusable robot skills to support generalization across tasks and environments without task-specific training or human intervention. HomeBody acquires spatial and semantic context through autonomous exploration and reconstruction. It draws on this understanding across tasks, composing robot skills for each goal and adapting its plan through execution feedback. We demonstrate this approach on a Unitree G1 through real-world tasks ranging from retrieving medicine for a person to continuously tidying a kitchen. Our experiments show that combining spatial and semantic context improves task completion and that our method generalizes more effectively to diverse, multi-step tasks than a vision-language-action baseline. Evaluating various VLMs also reveals a trade-off between task performance and inference cost. We open-source HomeBody so others can build on this platform to develop humanoids that explore unfamiliar environments and carry out open-ended tasks.

---

## 18. CausalCache: Aligning Computation with Action in Diffusion Policies

**Authors:** Qiang Zhou, Han-Yi Lin, Jianing Deng, ..., Qi Zhu, Jingtong Hu
**arXiv:** [2612.36088](https://arxiv.org/abs/2612.36088)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Computer Vision and Pattern Recognition (cs.CV); Machine Learning (cs.LG)

Accelerating diffusion robot policies requires identifying computation that can be reused without compromising control. Feature similarity offers a convenient signal, but overlooks how approximation errors are transformed before they reach the robot: the remaining denoising network can absorb or amplify a local perturbation, while robot kinematics can turn similar joint-command errors into different end-effector displacements and rotations. We therefore view cache allocation as preserving task-space fidelity rather than matching intermediate features. We introduce CausalCache, a training-free framework that compiles cache policies from these propagated task-space consequences. Single-block interventions recompute the full network suffix, and an end-effector pose (EE-Pose) objective measures the resulting position and orientation errors. A fixed-budget compiler minimizes the tail risk of intervention costs, while conditional pair refinement evaluates interacting changes in the context of the compiled policy. Calibration requires neither policy retraining nor task-success labels; deployment executes a frozen step-layer matrix with no online selection overhead. On RoboTwin2, CausalCache retains near-full task success with 76.7% block reuse, delivering 3.94x action-denoising and 2.83x complete-policy inference speedups. Eight calibration episodes perform comparably to forty, while SmolVLA experiments on a physical SO-101 demonstrate the advantage of task-space scoring across three manipulation tasks. These results establish propagated action consequences as a practical basis for allocating computation in diffusion robot policies.

---
