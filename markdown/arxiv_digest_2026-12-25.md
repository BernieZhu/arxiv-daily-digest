# arXiv Daily Digest — 2026-12-25

**Mode:** direct
**Categories:** cs.AI, cs.LG, cs.RO, cs.CV
**Keywords:** VLA, RSI, RUA, agentic robot, self-improving robot, self-evolving robot, robot harness
**Papers found:** 16

---

## 1. RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents

**Authors:** Yingxin Li, Mingqiao Liu, Kaiyu Jiang, ..., Bin Wen, Tingting Gao
**arXiv:** [2612.41368](https://arxiv.org/abs/2612.41368)
**Categories:** Artificial Intelligence (cs.AI)

Reliable execution of long-horizon LLM agents in complex tool-use environments depends decisively on the surrounding agent harness - the scaffold governing prompts, planning, tools, memory, and context engineering. We address this in RSI-Galaxy (Evolve, Scale and Internalize Harness for General Agents), a recursive self-improvement framework unifying three coupled stages. First, Evolve pins invariant mechanics in a plug-and-play Fixed Main Loop and optimizes five selectively activated modules - Prompt, Plan, Tool, Memory, and Compact - per task via a bounded Generate $\to$ Analyze $\to$ Evolve loop. Second, Scale aggregates 1,000+ open-source Model Context Protocol (MCP) services into the verifiable RSI-Task Galaxy (10,000+ tasks) and grows a combinatorially diverse RSI-Harness Galaxy. Third, Internalize performs train-time harness distillation, converting diverse, high-efficiency passing traces - including hard cases unreachable by static retries - into one general agent via supervised fine-tuning. At test time on DeepSeek-V4.1-Flash-1017, plug-and-play evolution atop ReAct lifts AutomationBench (+6.33 pp), MCPMark Verified (+5.51 pp), and SkillsBench (+4.79 pp), and reproduces gains on Codex (avg. +4.48 pp), concentrated on non-Easy tasks. At collection scale, bounded evolution lifts training-pool coverage from 52.4% at $h_0$ to 79.5% (+27.1 pp across $h_1$--$h_5$, vs. 47.8% for static harness pass@4; 65.4% on 0/4 hard cases), cutting median turns 1.67$\times$ (40 $\to$ 24) and SFT length (155.9k $\to$ 126.6k). Internalized into Qwen3.6-27B, task-by-harness scaling beats Static Pass@4 across all three benchmarks - MCPMark 79.53 (vs. 73.23), AutomationBench 52.33 (vs. 47.17), and SkillsBench 62.92 (vs. 49.26; avg. 64.93 vs. 56.55) - under native harnesses.

---

## 2. Beyond target-score optimization: safety-gated recursive self-improvement of clinical AI agents

**Authors:** Suyang Xi, Songtao Hu, Shansong Wang, ..., Zhaolin Chen, Xiaofeng Yang
**arXiv:** [2612.41292](https://arxiv.org/abs/2612.41292)
**Categories:** Artificial Intelligence (cs.AI)

Recursive self-improvement lets artificial intelligence agents rewrite their own programs and the procedures that generate those rewrites. In clinical decision-making, however, an edit that corrects one decision can break others, and a rising target score cannot reveal whether the editing procedure has improved or patches have merely accumulated. Here we present ClinEvolve, in which a sandboxed meta-agent repairs executable clinical decision programs from observed failures and rewrites its own repair program, accepting each change only if it passes prespecified safety gates on held-out patients. Across 2,400 patients with acute abdominal conditions, ClinEvolve reduced treatment-guideline errors from 32.6% to 23.3%, with the proportion of patients given newly incorrect decisions (10.1%) close to the rerun variability of an unchanged agent (9.7%). Removing the safety gates and version archive yielded larger target gains but nearly doubled this proportion. After every evolved task program was deleted, the self-modified repairer still reduced treatment-guideline errors in a fresh agent by 10.5 percentage points, compared with 7.3 for the original repairer, and retained its advantage on a different model backbone. A repairer that improved itself using feedback from 64 patients also outperformed the original on diseases withheld from evolution. Lineage-guided search, which selects versions by their descendants' gains rather than their own scores, outperformed greedy search, and both repairers improved task success in an independent electronic health record environment. Clinical self-improvement should therefore be judged by what each edit breaks and whether the editing process itself improves, not by target-score gains alone.

---

## 3. Recursive Self-Improvement of Agentic Systems for Spacecraft Rendezvous Trajectory Design

**Authors:** Eleanor Brosius, Leonardo Liparulo, Daniele Gammelli, Marco Pavone
**arXiv:** [2612.40340](https://arxiv.org/abs/2612.40340)
**Categories:** Artificial Intelligence (cs.AI); Optimization and Control (math.OC)

Agentic artificial intelligence (AI) offers a promising pathway to automating complex engineering workflows by translating high-level requirements into executable computational models. Its effectiveness, however, often depends on human-curated workflows and rules that encode substantial domain expertise. This paper casts the automated acquisition of such expertise for spacecraft mission design as recursive self-improvement (RSI) of agentic AI systems. We introduce a framework that converts evaluated design experience into reusable formulation knowledge by checking generated trajectories against mission requirements and distilling failures into concise rules that guide subsequent designs. Evaluation on rendezvous requests spanning geometric, operational, and maneuver constraints shows an increase of up to 87.5% in the number of held-out requests with more elaborate requirements solved, while largely preserving performance on requests with standard requirements. Ablation studies examine the effects of model capability, rule acceptance and memory mechanisms, and training-request variation, alongside the computational cost of improvement. These results highlight the potential of RSI to automate the refinement of domain knowledge within agentic AI systems, advancing spacecraft trajectory design tools that improve through accumulated mission-design experience.

---

## 4. WAM Beats VLA on Most Tasks in a Controlled Comparison

**Authors:** Ying Wu, Boxuan Dong, Heshuai Li, ..., Zhenxiong Tan, Weihao Yu
**arXiv:** [2612.41454](https://arxiv.org/abs/2612.41454)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Computer Vision and Pattern Recognition (cs.CV)

Comparisons between vision-language-action models (VLAs) and world action models (WAMs) usually conflate differences in pretrained backbones, action experts, and training data. We present a controlled comparison built on two pretrained backbones of comparable scale: Qwen3-VL-8B, and Wan2.2-TI2V-5B with its frozen 5.7B UMT5-XXL text encoder. We pair each backbone with an independently trained 638M-parameter flow-matching action expert of identical design, and train the resulting policies, Q-VLA and W-WAM, on the same robot demonstrations and training schedules. Following Fast-WAM, W-WAM predicts future frames only during training, so both policies generate actions directly from the current observation at inference. W-WAM beats Q-VLA on most tasks: it wins 62 of 114 tasks across LIBERO, RoboTwin, and RoboCasa, with 20 ties, and achieves higher overall success on all three benchmarks. Under perturbations, it wins 29 of 40 tasks on LIBERO-Plus and 32 of 40 on LIBERO-Pro, and its lead in overall success grows from 1.05 percentage points on LIBERO to 6.43 and 9.08, respectively. Across four real-world tasks, W-WAM completes 78% of standard trials versus 72% for Q-VLA, and 40% versus 26.67% with distractors. The gap also widens with more data: on RoboCasa, doubling the demonstrations while halving the epochs raises W-WAM success from 60.25% to 64.92%, while Q-VLA declines from 57.25% to 51.50%. The advantage comes from video supervision: it raises success by 10.65-16.00 points across six benchmark and data-scale settings, and without it W-WAM trails Q-VLA in all six. Letting W-WAM's action expert also attend to future video tokens during both training and inference adds a further 0.50-4.67 points over standard W-WAM. Code repository: this https URL

---

## 5. RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents

**Authors:** Zhexuan Xu, Yuchen Yan, Zuojun Li, ..., Chao Yu, Yu Wang
**arXiv:** [2612.41437](https://arxiv.org/abs/2612.41437)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Recent advances in robot-use agents (RUAs) show that vision-language models can learn manipulation via online reinforcement learning (RL) without costly teacher demonstrations. Yet scaling tasks within a single simulator still shares one physical model; training across simulators introduces variations in appearance, dynamics, and embodiment that complicate exploration and training, but can improve generalization. We introduce RUA-R1, a generalist RUA trained from Qwen3.8-27B via online RL alone across 13,890 scenarios spanning seven simulators, five physics engines, and ten robot embodiments. To support learning at this scale, RUA-Harness enables cross-embodiment exploration through 3D geometric perception, action chunking, and a shared coordinate frame; RUA-Infra balances asynchronous rollouts despite a 20x episode-duration skew; and DAGPO (Decoupled Asynchronous Group Policy Optimization) pairs asynchronous optimization with a progressive frontier curriculum. Our central finding is that simulator diversity changes how physical generalization scales with experience. At a fixed update budget, training on more simulators improves sample efficiency and transfer. As interaction scales, uniform training in fixed domains plateaus, whereas pairing broader simulator and task coverage with frontier sampling sustains gains across unseen perturbations, simulators, and embodiments. Across LIBERO, LIBERO-PRO, RoboLab-120, and RoboTwin 2.0, RUA-R1 reaches 80.0% average success (+60.1 percentage points over Qwen3.8-27B), achieving 89.0% on LIBERO and 88.3% on zero-shot LIBERO-PRO while preserving general multimodal, math, and coding capabilities. RUA-R1 transfers zero-shot to four single- and dual-arm physical robot platforms, matching GPT-6 Astra in paired trials with up to a 3.1x end-to-end speedup.

---

## 6. Self-Evolving Agentic Verification of Driving VLAs via Action-Level Prior Corrections

**Authors:** Jiho Choi, Vijay Kumar BG, Sparsh Garg, ..., Manmohan Chandraker, Abhishek Aich
**arXiv:** [2612.41273](https://arxiv.org/abs/2612.41273)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Artificial Intelligence (cs.AI)

Evaluating driving vision-language-action (VLA) policies across diverse traffic conditions requires costly closed-loop simulation. We study budgeted agentic verification, where an agent adaptively selects experiments to answer behavioral questions and accumulates experience across sessions. Although failure rates vary across conditions, discrepancies between prior estimates and observations may recur across related maneuvers. Building on this insight, we introduce TestDrive, a self-evolving verification agent that utilizes observed driving outcomes to learn action-level corrections to priors elicited by a language model. Rather than transferring failure rates directly, TestDrive applies these corrections to each condition's own prior. Within each session, the agent selects informative experiments and integrates their outcomes with prior estimates to answer behavioral questions. Across sessions, it updates and reuses learned corrections to improve predictions for previously untested conditions. We further introduce two verification QA benchmarks, B2D-VerQA-192 and CVC-VerQA-50, covering driving failures and traffic-rule-related outcomes, with policy-specific reference answers derived from independent closed-loop simulations. In single-session verification with 144 simulation requests, TestDrive outperforms the strongest baseline by 2.6 to 6.2 percentage points across both benchmarks and two driving VLA policies, SimLingo and ORION. In continual verification, learned corrections improve initial accuracy on new conditions by 9.2 percentage points for SimLingo and 16.8 for ORION compared with a variant without correction memory.

---

## 7. When Should Robot-Use Agents Forget?

**Authors:** Yi Zhang, Linseng Zhang, Xiqiao Xiong, Xiang Fan, Hongwei Du
**arXiv:** [2612.41181](https://arxiv.org/abs/2612.41181)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Robot-use agents rely on dialogue history to track task progress, yet when the physical state changes mid-task, outdated dialogue contradicts reality and can hurt execution. Using grasp validity as a clean testbed to isolate when dialogue helps or hurts, we introduce counterfactual post-grasp branching, comparing retained versus cleared dialogue from identical states and fresh cameras when a grasp holds or slips. On a balanced mix of physics-driven slips and intact holds for our primary robot-use policy, clearing dialogue changes overall success by just 1.15 percentage points, masking a 44.3-point gain after slips and a 42.0-point loss on intact grasps. Across model scales and agent families, clearing stale dialogue improves pooled slip recovery for each evaluated policy, while its cost on intact grasps varies widely. Diagnostics reveal three mechanisms: retained dialogue keeps agents following stale plans instead of restarting from fresh views, biases visual checks toward holding despite informative frozen vision, and drains step budgets when clearing is delayed. Guided by these findings, Anchor Preemption uses frozen vision to halt motion and clear stale dialogue mid-move, raising closed-loop task success on scheduled slip episodes from 12.1% to 64.3%. Its Pure-Visual variant transfers zero-shot across larger model scales and distinct agent families without policy retraining. Auditing toolkit: this https URL.

---

## 8. WSP4VLA: Cross-Task Generalization in Weight Space Programming for Vision-Language-Action Models

**Authors:** Hankyeol Kim, Jinwoo Park, Woojun Lee, Jaeik Park, Pilsung Kang
**arXiv:** [2612.41035](https://arxiv.org/abs/2612.41035)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

In Weight Space Programming, a large language model writes a program that computes a weight update. To assess the potential of this approach for efficient and stable robot learning, we test how well edits transfer across tasks and which skills the robot retains. We study a program that edits one visual projection in a vision-language-action policy. It uses the projection's original output on a clean image as the target for a perturbed image of the same state. Our experiments with SmolVLA and X-VLA on LIBERO and Meta-World distinguish reuse of the editing rule from reuse of the update itself. Under camera rotation, SmolVLA succeeds in 59.6% of trials before editing and 58.0% with an update from other tasks. Running the same program on each task's images raises success to 77.7%. With one joint edit per visual change, success rises in seven of eight settings on tasks that supply no calibration images. In three of those seven, success falls on clean images. Under blur, however, one X-VLA edit restores 21 of 32 lost successes and retains all 32 successes on clean images. A shared update can thus reduce the need for task-specific observations, but its value depends on which skills the robot retains.

---

## 9. GroundedRUA: Local Physical Grounding for Long-Horizon Robot-Use Agents

**Authors:** Yuanshuai Li, Yuping Yan, Yunqi Zhao, ..., Bingxun Guo, Yaochu Jin
**arXiv:** [2612.41331](https://arxiv.org/abs/2612.41331)
**Categories:** Robotics (cs.RO)

Long-horizon mobile manipulation requires sustaining physical progress across coupled actions. Existing robot-use agents close the loop over vision and controller status, but these signals alone fail to expose coupled feasibility, realized physical effects, or how local repairs disturb prior progress. Rather than perfecting every motion, reliable long-horizon robot use requires grounding this closed loop in physical execution so recovery targets the missing physical effect. We introduce GroundedRUA, which equips a frozen foundation model with lightweight, deterministic physical computation derived solely from onboard observations and local robot state, without policy training, privileged state, persistent world modeling, or scripted recovery. It integrates three composable capabilities: feasibility grounding verifies coupled reachability before acting, deviation diagnosis explains stalled motions and flags uncertain grasps after acting, and progress continuity safeguards stability and prior outcomes across steps. Driven by a single frozen GPT-6.2-Sol model across 300 BEHAVIOR-1K episodes spanning all 100 tasks, GroundedRUA achieves a 70.7% success rate and a 0.809 mean progress score, reaching 78.0% Pass@2 and 0.872 mean progress with a second independent rollout, while outperforming prior generalist robot-use agents by 21.0 percentage points at matched reasoning effort. Controlled ablations at matched inference cost show that removing action-level grounding and progress continuity drops 20-task completion from 75.0% to 30.0% while tripling stalled arm motions and triggering sustained navigation stalls, and the same local framework transfers directly to physical wheeled dual-arm robots.

---

## 10. MF-OPD: On-Policy Distillation for Multi-Task Flow VLAs

**Authors:** Yifan Chang, Jiangnan Shao, Xiaofeng Wang, ..., Zheng Zhu, Xingang Wang
**arXiv:** [2612.41128](https://arxiv.org/abs/2612.41128)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) models have recently achieved remarkable progress through large-scale pretraining followed by supervised fine-tuning and reinforcement learning, particularly with the emergence of flow-based policies. However, existing post-training methods primarily optimize individual manipulation tasks and struggle to extend to multi-task settings. A promising direction is On-Policy Distillation (OPD), which enables continual policy improvement from student-generated trajectories, but adapting OPD to flow-based VLA models remains an open challenge. In this paper, we propose MF-OPD, the first On-Policy Distillation framework for flow-based VLA models, enabling effective multi-task post-training while remaining practical for real-world robotic deployment. Building on the ReinFlow formulation, we recast the deterministic flow sampling process as a stochastic one and derive a per-step on-policy distillation objective over continuous action chunks. To eliminate the need for expensive online teacher interaction, we introduce an Offline Observation Buffer, which preserves on-policy supervision by accumulating observations from student rollouts. Furthermore, we propose Teacher Confidence Weighting to mitigate unreliable supervision under out-of-distribution observations, leading to more stable and effective optimization. Extensive experiments in both simulation and real-world environments demonstrate that MF-OPD consistently outperforms existing post-training baselines on diverse multi-task manipulation benchmarks, achieving an average improvement of 19.3% in simulation and 36.7% on real-world tasks while remaining practical for deployment on physical robots.

---

## 11. EquiKey: Object-Centric SE(3)-Equivariant Keypose Guidance for One-Shot VLA Adaptation

**Authors:** Zhian Su, Wei Yu, Yicheng Ma, ..., Weijie Kong, Huixu Dong
**arXiv:** [2612.40587](https://arxiv.org/abs/2612.40587)
**Categories:** Robotics (cs.RO)

Vision-Language-Action (VLA) models acquire broad semantic and visuomotor priors from large-scale robot data, yet adapting them to novel manipulation tasks remains challenging when only a single demonstration is available. In particular, a generalist VLA may recognize task-relevant objects and reuse familiar motor skills while still failing to infer the precise three-dimensional configurations required for successful execution. We introduce a hierarchical framework for one-shot VLA adaptation that integrates EQUIKEY, an object-centric SE(3)-equivariant keypose predictor, with EQUIKEY-VLA, a pretrained keypose-conditioned VLA policy. Given a single demonstration of a novel task, EQUIKEY learns to infer a sparse sequence of task-relevant keyposes, which provide explicit geometric guidance to the frozen EQUIKEY-VLA. During execution, the predicted keypose sequence is temporally scheduled as high-level geometric targets, while EQUIKEY-VLA generates dense continuous actions conditioned on the latest observation. On 10 one-shot OOD tasks in RoboTwin 2.0, our method achieves average success rates of 77.1% and 76.9% under the Easy and Hard settings, improving the strongest VLA baseline by 42.5% and 44.6% and the strongest task-specific one-shot adaptation baseline by 26.5% and 33.6%, respectively. In real-world one-shot Task-OOD experiments, our method achieves a 73.3% success rate, substantially outperforming the strongest baseline at 18.3%. These results demonstrate that sparse SE(3)-equivariant keypose guidance provides an effective interface for combining geometric inductive biases with the semantic and visuomotor capabilities of pretrained VLA models.

---

## 12. SuTaR: Surrogate-Guided Tactile Residual Learning for Vision-Language-Action Models

**Authors:** Bo Yin, Jingyun Chang, Yifan Chen, Kaiyou Song
**arXiv:** [2612.40558](https://arxiv.org/abs/2612.40558)
**Categories:** Robotics (cs.RO)

Adapting pretrained vision-language-action (VLA) models to contact-rich manipulation with limited tactile demonstrations remains challenging. Action-level supervision provides only indirect guidance on how tactile features should modify the policy's predictions. We introduce Surrogate-Guided Tactile Residual Learning (SuTaR), a post-training method that constructs explicit supervision for tactile residuals. SuTaR reuses a frozen pretrained tactile encoder and integrates its features through lightweight adapters that add contact-conditioned residuals to intermediate action-expert features. During training, a response surrogate predicts how candidate residual modifications change the policy's flow-velocity prediction and guides a search for modifications that reduce prediction error. The current policy verifies the selected candidates, and only residuals from candidates that reduce the error become supervision targets for the adapters. The surrogate is used only during training; deployment runs the adapted policy directly. Across six UniVTAC simulation tasks, SuTaR achieves mean success rates of 72.0% with GR00T and 69.0% with SmolVLA, improving over the corresponding baselines by 24.7 and 41.8 percentage points, respectively. Across three real-robot tasks, SuTaR achieves 62.7% mean success, compared with 49.3% for tactile residual adaptation trained without surrogate guidance and 26.7% for GR00T.

---

## 13. LoopRUA: A Self-Improving Robot-Use Agent: the Winning Solution to PhyRC 2027 Phase 1

**Authors:** Jiaming Wang
**arXiv:** [2612.40549](https://arxiv.org/abs/2612.40549)
**Categories:** Robotics (cs.RO)

Robot-use agents (RUAs), which operate a robot through its sensors and actuators, have demonstrated tabletop, dexterous, and household manipulation, including folding garments on a table, yet little research has examined how they manipulate deformable objects with two coordinated robots. We present LoopRUA, a robot-use agent that improves a program through recursive self-improvement (RSI) on a long-horizon task in which two mobile manipulators dress a seated manikin in a T-shirt. In a closed loop, a coding agent with fixed weights formulates hypotheses, tests them on the simulated robots under human supervision, verifies each resulting modification, and revises the program, its tools, and its memory accordingly. The resulting system won Phase 1 of the ICRA 2027 PhyRC challenge, obtaining the full 50 points on every hidden layout at 0.39 points per second, compared to 0.16 for the only other team with full points.

---

## 14. STARS*: Staged Agentic Robotic Disassembly System with a Self-Improving Frontier Model

**Authors:** Chang Liu, Sibo Tian, Jiuzhou Lei, Xiao Liang, Minghui Zheng
**arXiv:** [2612.40330](https://arxiv.org/abs/2612.40330)
**Categories:** Robotics (cs.RO)

Robotic manipulation in industrial practice, such as disassembly of end-of-life (EoL) products, must handle product variation and perform precise, contact-rich operations. Vision-language-action (VLA) policies perform well in familiar scenes, but they generalize poorly to unseen products and configurations. While frontier models such as GPT-6.2 Astra can generalize and control robots directly, they are slow, costly, and inaccurate for high-precision tasks. Recent work uses frontier models to harness other post-trained policies or applies recursive self-improvement (RSI) to advance direct control, but mainly on daily-life tasks in simulation and with multimodal information, such as depth and force sensing. We introduce STARS*, a staged agentic system that brings this self-improvement directly to precise manipulation in an industrial task, motherboard disassembly on a real robot, without simulation. Practicing on one source board, STARS* uses GPT-6.2 Astra to progressively write and recursively revise a library of notes in words and routines in code. The library builds spatial understanding from only RGB views and the robot state, guided by measured pose errors, while the contact-rich code-based skill for each component kind is generated from one human demonstration. Claude Fable 5.2 audits the whole RSI process for information leakage before the library is frozen. A new Astra with the frozen library then brings the gripper to the start pose of the code-based skill within millimeter tolerances. STARS* reaches the start pose in 100% of approaches on the source board and in 64.6% on five unseen boards, while spending 50% fewer tokens per successful task than direct control by the same model.

---

## 15. Polarity-Aware Interactive Routing for VLA-Based Autonomous Driving

**Authors:** Xin Li, Changmook Kang
**arXiv:** [2612.40282](https://arxiv.org/abs/2612.40282)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

Vision-Language-Action (VLA) models provide a unified framework for autonomous driving, yet existing approaches often rely on implicit attention to fuse latent world states with ego-motion information, without explicitly modeling their planning-relevant interactions. We propose Polarity-Aware Interactive Routing (PAIR), an ego-conditioned interaction module that models dynamic-geometry interactions across multiple future horizons and softly routes them through Stable, Conflict, and Fade polarity branches to construct compact planner-facing interaction tokens. We integrate PAIR into a latent-reasoning VLA framework and evaluate it on nuScenes and NAVSIM V2 using paired bootstrap analysis. Relative to exposing latent world states alone, explicit dynamic-geometry interaction modeling recovers most of the trajectory and compliance degradation on nuScenes, and polarity-aware routing adds scene-dependent gains in drivable-area compliance and in Stop-and-Go and risk-sensitive groups, at the cost of reduced motion comfort. On NAVSIM V2, PAIR consistently increases ego progress under both zero-shot and fine-tuned protocols, but trades off safety, compliance, and comfort and does not improve the overall score over generic interaction modeling. Routing and occlusion analyses indicate that the learned branches do not behave as a static mixture: routing mass shifts from Stable toward Conflict as interaction and risk increase, and the branches exhibit different visual sensitivities and spatial support patterns. These results suggest that structured polarity-aware ego-scene interaction is a viable alternative to purely implicit fusion, with benefits that are scene-dependent rather than uniform.

---

## 16. Virtual Hand: Test-Time Grasp Canonicalization for Sim-Trained VLAs in Precision Insertion

**Authors:** Kai Pei, Jiaqi Shan, Boyu Yang, ..., Qiufeng Wang, Yaran Chen
**arXiv:** [2612.40013](https://arxiv.org/abs/2612.40013)
**Categories:** Robotics (cs.RO)

Simulation offers scalable demonstrations for precision insertion, but vision-language-action (VLA) policies fine-tuned on them face two sim-to-real gaps, namely an appearance gap and an in-hand offset that long parts amplify until insertion fails. An intuitive fix rotates the gripper to align the part with the socket. However, it fails even in simulation, since the rotated gripper is out-of-distribution. Grasp randomization requires new training data and retraining, and in simulation its success drops to 34% at a $45^\circ$ in-hand tilt, beyond the randomized range. We propose Virtual Hand, which requires neither. As in twin-mediated observation, a digital twin reconstructed from estimated poses replaces camera images, bypassing the appearance gap. The real gripper is rotated to align the part, while the twin re-renders the arm in the nominal grasp of the demonstrations and maps its actions back to the real arm, so that any grasp appears in-distribution to the policy. In simulation, it succeeds in 99% of episodes at $45^\circ$. On two real tasks with 2.5 mm radial clearance, it succeeds in 90.8% of 120 episodes, and with unperturbed grasps it raises $\pi_{0.5}$ from 17.5% with camera images to 95%.

---
