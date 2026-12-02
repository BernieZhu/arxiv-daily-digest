# arXiv Daily Digest — 2026-12-01

**Mode:** direct
**Categories:** cs.AI, cs.LG, cs.RO, cs.CV
**Keywords:** VLA, RSI, RUA, agentic robot, self-improving robot, self-evolving robot, robot harness
**Papers found:** 50

---

## 1. Pushing the Error Frontier: Recursive Self-Improvement of Long-Horizon Agents via Frontier-Aligned Self-Distillation

**Authors:** Yuyang Hu, Yashu Liu, Tong Zhao, ..., Ling Huang, Zhicheng Dou
**arXiv:** [2611.40408](https://arxiv.org/abs/2611.40408)
**Categories:** Artificial Intelligence (cs.AI); Computation and Language (cs.CL)

LLM-based agents can now handle longer tasks, such as web shopping and browser navigation. They often do well in the early steps but get stuck later. Outcome-based training such as group relative policy optimization (GRPO) offers little feedback about where these bottlenecks lie or how to overcome them. Another recent approach, on-policy distillation (OPD), provides dense feedback, but dense feedback alone does not specify where teaching should begin or when a rule should stop supervising. We argue that teaching should focus on the current bottleneck and advance as the agent learns. We introduce the error frontier: the position separating a mastered prefix, which the agent executes reliably, from an unmastered suffix, where progress becomes less reliable and success less likely. Our insight is to turn hindsight at this position into supervision for overcoming the bottleneck. We propose FRONTIERSD to combine frontier localization with local self-distillation. Entropy recall and action-support comparison select the teaching position, where the agent extracts a hindsight rule and distills rule-guided predictions in the original decision context. Rule influence controls teaching strength and scope, alongside full-trajectory GRPO. After initialization with externally labeled examples, the same agent generates fresh trajectories and rules for successive updates, forming a recursive self-improvement loop. We evaluate Qwen3-1.7B and Qwen3-4B in four environments without guidance at test time. FrontierSD improves success on WebShop, ALFWorld seen, and MiniHack at both scales. The 4B gains over the strongest reported baselines are 4.3 and 10.8 percentage points on WebShop and ALFWorld seen, respectively; success on ALFWorld unseen reaches 91.8%. During training, teaching generally moves to later positions and guidance is triggered less often, consistent with an expanding mastered prefix.

---

## 2. RSI-Atlas: From Paper Chains to Verified Research Steps

**Authors:** Jie Xiao, Pengbin Feng, Xinge Liu, ..., Huan Zhang, Tianyu Shi
**arXiv:** [2611.38294](https://arxiv.org/abs/2611.38294)
**Categories:** Artificial Intelligence (cs.AI)

Recursive self-improvement asks AI systems to make research progress that later rounds can build on. We call the unit of such progress a verified research step: an improvement over a specific prior method, made under a frozen protocol and confirmed by an evaluator that runs the submitted code. This report asks whether the literature can supply tasks for such steps in quantity, whether current agents can take them, and what confirming a step requires. When a later paper on the same task and benchmark cites an earlier one and names a limitation of it, the later paper can serve as a hidden reference for a task that starts from the earlier one. The Paper Atlas maps 7,317 papers and places 4,959 in 630 task-dataset clusters that contain 1,236 citation chains, and a procedure turns a chain segment into a task. In a pilot of 20 tasks on six chains, Codex running GPT-6-Astra improved on the starting point in 12 tasks and Claude Code running Opus 5 in 10, plus 2 more after operators repaired the code. Which steps the agents took says more than how many. On tasks that ask for a cheaper method at fixed or bounded quality, 16 of 18 submissions improved, two after repairs. On tasks that ask for a better method, 8 of 18 comparable submissions did: 7 of 8 where the reference was more than 10% better than the starting point, none of 6 where a later paper was less than 4% better, and 1 of 4 where the reference value was the starting value. The submissions also separated metrics from claims. On the two chains where agents ran ablations, 3 of the 12 improvements came with an ablation that contradicted the proposed mechanism, and across the pilot 6 improvements took the same route as the reference. Finally, the size of a published step depended on the protocol. A verified step should therefore record, beside the metric, whether the agent's own controls support its explanation and whether its route is new.

---

## 3. Adapting Vision-Language-Action Policies to Moving Objects with Kinematic Residuals

**Authors:** Aditya Parameshwaran, Nianyi Li, Yue Wang
**arXiv:** [2611.41679](https://arxiv.org/abs/2611.41679)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Vision-language-action (VLA) policies are developed mostly in quasi-static scenes and degrade sharply once the target object moves. The action chunks that realize the same grasp differ for every object velocity, and standard fine-tuning leaves the policy to learn this dependence from limited motion diversity. We propose Kinematic Residual Adaptation (KRA), which removes the predictable part of this dependence from the learning problem. KRA integrates a planning-time constant-acceleration forecast into object displacement over the action horizon and subtracts it from the translational targets of each demonstrated chunk. It then fine-tunes a pretrained flow-based VLA on the residual chunks and restores the same displacement after sampling. Training and generation are linked by an exact, invertible change of action coordinates that keeps the backbone's flow-matching objective and sampler. During execution, bounded velocity innovation adds a displacement-error correction without re-querying the policy. With simulator-state velocity, KRA raises the average success of a velocity-conditioned DynamicVLA on a low-clutter variant of the Dynamic Object Manipulation benchmark from 25.9\% to 30.8\%, improves three other VLA backbones, and increases moving-target tracking coverage at training and held-out speeds.

---

## 4. Says Left, Reaches Right: Language and Action Diverge in a Hybrid VLA

**Authors:** Aadi Palnitkar, Dmytro Kurdydyk
**arXiv:** [2611.41640](https://arxiv.org/abs/2611.41640)
**Categories:** Computation and Language (cs.CL); Artificial Intelligence (cs.AI); Machine Learning (cs.LG); Robotics (cs.RO)

Interpretability methods can now read what a model will say before it says it. The Jacobian lens (J-lens) reads representations that its authors argue constitute a global workspace in LLMs. However, whether this workspace extends to physical action remains unclear. If a robot policy shares a workspace for words and actions, reading and editing its verbal representations should let us predict and steer its behavior. We test this in Galaxea G0.5, a vision-language-action model (VLA) that writes a plan, an arm token and discrete action tokens with shared weights in one decoding stream. Despite this architectural unification, editing what the lens reads changes the plan's stated side in 88% of plans naming one, yet redirects none of 35 reaches. By contrast, the recurrent memory of a prompt naming the other hand redirects 60% once the plan and arm tokens are forced to that side. Activation patching reveals that the plan's words depend primarily on attention, while action tokens depend on recurrent GatedDeltaNet (GDN) blocks. Notably, this verbal-motor dissociation is absent in G0.5's base model on a text task. Together, these findings challenge the assumption that reading what a robot policy would say reveals what it will do.

---

## 5. Zetta-RSR: Scaling VLA Post-Training with Interface-Guided Real-Sim-Real Data Collection

**Authors:** Yikai Zheng, Fu Chen, Xin Ding, ..., Yunxin Liu, Ting Cao
**arXiv:** [2611.41455](https://arxiv.org/abs/2611.41455)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Continual post-training of vision-language-action (VLA) models is constrained by the cost of human data collection. We propose Zetta-RSR, which bootstraps multiple rounds of autonomous data collection and training through Real--Sim--Real from a small set of human demonstrations. In simulation, the agent explicitly explores the VLA's capability boundary and constructs skill interfaces grounded in states observable across domains to guide skill handoff and failure recovery on the real robot. Verified real-world corrective trajectories are used to post-train the VLA, and its updated capability boundary guides exploration in the next round, progressively transforming the agent's external assistance into the policy's autonomous action capabilities. In evaluations on an ARX Lift robot with pi0.5 and GR00T, Zetta-RSR uses 6 hours of additional human effort to collect valid trajectories equivalent to 48 hours of human data collection, and improves OOD success rate by 51.6 percentage points while reducing agent takeover rate by 24.3 percentage points through multiple iterations.

---

## 6. Act on the Low Frequencies: Prefix Execution of Vision-Language-Action Chunks

**Authors:** Ziming Wang, Jingmin Zhu, Chutian Wang, Wenhao Zhang, Xiuyu Li
**arXiv:** [2611.41170](https://arxiv.org/abs/2611.41170)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Machine Learning (cs.LG)

Vision-language-action (VLA) policies control a robot by predicting short sequences of future actions, called action chunks. When the policy runs on a remote server, every chunk travels to the robot as a message. Existing ways to shorten this message compress the chunk so that it can be reconstructed closely, or execute fewer of its steps per call, and how much of a chunk the robot needs to complete its task has rarely been measured. We propose frequency-prefix execution (FPE), a training-free method that sends only the low-frequency part of each chunk, which carries its overall motion. The robot rebuilds and executes the whole chunk, and the policy and its call schedule stay unchanged. Before quantization, the error of the rebuilt chunk equals the energy of the frequencies left out, and under a stable control loop these errors bound how far the robot drifts over an episode. Because the part of a chunk a robot needs varies with the state, we also propose PairGap, a certificate computed before deployment from simulator runs at saved states, which bounds how much task success the robot can lose at one state by executing the partial chunk in place of a full one. On the LIBERO benchmark with the OpenVLA-OFT and $\pi_{0.5}$ policies, in episodes paired with the full chunk and under a non-inferiority test, the two lowest frequencies keep task success on the Spatial and Object suites and four keep it on the long-horizon LIBERO-10 suite. With OpenVLA-OFT, executing half of each chunk per call about doubles the policy calls and lowers success on LIBERO-10, and under FAST+ the two-frequency coefficient stream is 29% smaller than the full chunk's.

---

## 7. VLA$^3$: Towards Native Spatial Super-Sensing in Vision Language Action Model

**Authors:** Ziyang Liu, Jamie Tang, Yongyao Jiang, ..., Yangang Zhang, Hang Li
**arXiv:** [2611.40705](https://arxiv.org/abs/2611.40705)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Artificial Intelligence (cs.AI)

Built upon remarkable advances in large language models (LLM) and vision-language models (VLM), vision-language-action (VLA) models have emerged as a central research paradigm, inheriting extensive visual-language knowledge to enhance robotic generalization. However, their reliance on pure 2D data inherently constrains spatial reasoning for the 3D physical world, leading to insufficient spatial understanding that hinders dexterous fine-grained manipulation in complex environments. Existing solutions (using raw 3D data, auxiliary geometric models, or text-based 3D reasoning data) remain constrained by data scarcity, architectural and feature misalignment, or limited transfer to real-world interaction. In this work, we present VLA$^3$, a minimally invasive VLA model that achieves native spatial supersensing. Departing from intricate architectural engineering with dedicated designs, we unlock the inherent geometric potential of a standard mixture-of-transformer VLA backbone via lightweight extensions: an understanding expert for unified multimodal perception and geometric reasoning, and an action expert for continuous robot manipulation. The model is jointly optimized under a unified single-stage multi-task paradigm with three complementary objectives: multimodal semantic understanding, metric-space dense geometric reconstruction, and continuous robotic action generation. Comprehensive experiments across three core dimensions validate the effectiveness of VLA$^3$: it obtains competitive dense reconstruction results compared to specialized geometric models, and delivers notable improvements in real-robot manipulation success rates over VLA baselines, while retaining strong general multimodal reasoning capabilities.

---

## 8. RECAST: Training-Based Recursive Self-Improvement in VideoLLM

**Authors:** Weijie Zhu, Yuzhe Zhang, Siyi Guo, ..., Han Fang, Hao Sun
**arXiv:** [2611.40290](https://arxiv.org/abs/2611.40290)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Artificial Intelligence (cs.AI)

Reliable video reasoning requires fine-grained feedback beyond sparse task rewards and local teacher preferences. We propose RECAST (Recursive Evolution through Chunk-Aware Student Training), a training-based recursive self-improvement framework alternating reward learning and teacher-guided optimization to renew an evidence-conditioned self-teacher from reward-induced policy changes. Future-Aware Semantic Credit (FASC) reweights sampled-token advantages using feedback from current and later semantic chunks, while Outcome-Grounded Decision Refinement (ODR) refines alternatives through reward-scored student continuations. We construct RECAST-100k, a 100,000-example dataset enriched with spatiotemporal evidence to support this training. Across nine benchmarks in video reasoning, temporal grounding, and general video understanding, RECAST-7B leads all compared open-source models, averaging 50.8 in reasoning-and-grounding and 65.0 in general-video understanding; ablations confirm complementary benefits and sustained teacher-renewal gains, while improvements across tasks and model scales highlight RECAST as a broadly applicable training path for recursive self-improvement in VideoLLMs.

---

## 9. Why Stop at Software? Recursive Self-Improvement Reaches Robot Hardware

**Authors:** Yida Yang, Ao Zhou, Wei He, Guang Chen
**arXiv:** [2611.39816](https://arxiv.org/abs/2611.39816)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Agentic robots can improve their control programs and manipulation skills through experience, yet the hardware through which they act and sense typically remains fixed. We introduce HardwareRSI, to our knowledge the first framework for recursive self-improvement (RSI) of robot hardware in which a closed-loop manipulation agent can redesign its own hardware, including its mechanisms and sensors. The agent identifies limitations of its current hardware from execution feedback and uses observations from each modified design to guide the next hardware change. We further develop HardwareRSI-Bench to evaluate RSI of robot hardware across eight classes of simulated manipulation tasks drawn from real jobs. Within a budget of 30 attempts per task, the agent completes 33 of 36 tasks. It completes 3 with its original hardware and 30 after redesign, with multiple hardware changes on 21 of those 30 tasks. To test whether one hardware design can serve a family of related tasks, we evaluate four families of three tasks each. In three of these families, the agent solves all three tasks with the same design. A single design also completes a four-stage assembly task spanning multiple classes. The agent keeps improving after its first success: more efficient designs and practice cut the control steps a task takes by a median of 22%. On a physical robot, the agent uses feedback from a failed box lift to design gripper sleeves and successfully lifts the box with them.

---

## 10. GenVLA: Execution-Conditioned Parameter Generation for Vision-Language-Action Policies

**Authors:** Zhaofeng Hu, Leyao Wang, Minghui Wu, ..., Ci-Jyun Liang, Shuo Wang
**arXiv:** [2611.39395](https://arxiv.org/abs/2611.39395)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Pretrained Vision-Language-Action (VLA) models provide a powerful foundation for robot manipulation, yet adapting them to heterogeneous control demands remains challenging. Such heterogeneity arises not only across tasks but also within individual executions, where manipulation transitions through approach, grasping, transport, and placement, each requiring distinct control behaviors. Conventional low-rank adaptation (LoRA) relies on static parameter updates, while temporally adaptive variants remain constrained by predefined conditioning structures. We introduce GenVLA, an execution-conditioned parameter generation framework that dynamically synthesizes low-rank updates for a VLA's vision-language backbone and action expert from current visual-language features and short-term execution history. By generating distinct updates throughout closed-loop execution, GenVLA constructs an expressive parameter family from individually low-rank adaptations. Importantly, these generated updates exhibit structured variations associated with evolving manipulation stages, without requiring explicit phase supervision or online optimization. Experiments on LIBERO, RoboTwin 2.0, and real-world manipulation demonstrate strong performance, achieving 93.0% average success rate on LIBERO with rank-4 updates. Further ablations and parameter-space analyses validate the benefits of dynamic generation and reveal execution-dependent adaptation patterns. Code will be available soon.

---

## 11. Lifted Bellman Linear Programming over Action Chunks for Steering VLA Policies

**Authors:** Jongchan Park
**arXiv:** [2611.39337](https://arxiv.org/abs/2611.39337)
**Categories:** Machine Learning (cs.LG); Artificial Intelligence (cs.AI)

Vision-language-action (VLA) models are trained by imitation learning, so they are limited by the quality of their demonstrations and cannot use the experience that they gather after deployment. A critic learned from this experience can score the action chunks that a frozen VLA samples at test time, but existing critics are trained by temporal-difference (TD) learning and rely on target networks and ensembles to keep it stable. We instead obtain the critic from a linear program. We formulate the Lifted Bellman Linear Program (LBLP) on the macro MDP whose actions are $h$-step action chunks, prove that its unique solution is the optimal $Q$ and $V$ over the chunks in the data, and solve it with the method of multipliers (CAL-LBLP): a single $Q$ and $V$ on one vision-language backbone, with no target network, no $Q$ ensemble, and no call to any policy during training. Since a critic tends to overestimate chunks that it did not see in training, we use fence selection, which removes the candidates above the upper Tukey fence of their values before taking the maximum. On the 18 Atomic-Seen tasks of RoboCasa365, one critic trained on $\pi_{0.5}$ rollouts raises the success rate of $\pi_{0.5}$ from 49.7% to 59.2%, against 50.8% for the TD critic DEAS with the same architecture, data, and selection. Because the critic is not tied to a policy, it also scores the pooled chunks of $\pi_{0.5}$ and GR00T N1.5, a policy ensemble with a single $Q$, which reaches 75.8%, against 71.1% for the better policy alone.

---

## 12. How to Learn from Videos through Recursive Self-Improvement for Socially Proactive Intelligence?

**Authors:** Xinyi Che, Kuofei Fang, Zheng Lian
**arXiv:** [2611.38691](https://arxiv.org/abs/2611.38691)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Artificial Intelligence (cs.AI)

Social proactive intelligence (SPI) requires models to understand visual contexts and infer socially appropriate next actions. In video-grounded settings, SPI requires reasoning not only about visual cues, such as human activities, objects, and events, but also about implicit social factors, including interpersonal relationships and social norms. Prior studies have explored extracting experiences from historical examples and retrieving relevant ones to enhance SPI judgments on subsequent tasks. However, such approaches rely on maintaining experience repositories and accurately retrieving experiences relevant to the current social context. To address these limitations, we propose ReMVP, which generates video-specific skills under the guidance of a skill generation policy. Specifically, ReMVP employs a recursive self-improvement framework that dynamically updates the skill generation policy using feedback from trajectories. Extensive experiments demonstrate that ReMVP enhances the ability of models to understand diverse contextual factors in videos and improve task performance.

---

## 13. TeachRSI$^2$: Learning Structured Visual Relations for Multimodal Agent Self-Improvement

**Authors:** Ke He, Yonghan Peng, Chenxu Zhang, ..., Qishun Yang, Bin Yang
**arXiv:** [2611.38690](https://arxiv.org/abs/2611.38690)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Artificial Intelligence (cs.AI)

Recursive self-improvement (RSI) of multimodal agents requires turning visual interaction experience into reusable capabilities. Existing RSI methods reuse interaction experience by refining external instructions, programs, and triggering rules while keeping model parameters fixed. Two challenges in this process motivate our approach: 1) Continued accumulation of external guidance can increase execution overhead and dependence on specialized rules, motivating the internalization of reusable capabilities into model parameters. 2) Small targets, cluttered backgrounds, and unclear evidence can make raw visual experience difficult to learn from directly, motivating more learnable training examples. We propose Teacher-guided dual-loop Recursive Self-Improvement (TeachRSI$^2$), which couples harness evolution with curriculum-based model learning. Harness-RSI uses teacher feedback to refine execution strategies and identify model weaknesses. Model-RSI constructs multiple views of the same task through image augmentation while preserving necessary evidence, and organizes the resulting examples into an easy-to-hard curriculum, progressing from clearer views to more challenging visual conditions. Alongside verified answer and action supervision, a visual relation loss encourages consistent predictions under answer-preserving transformations and correct answer mappings under reference-frame changes. Harness and model updates alternate, with the refined harness supplying training experience and the updated model enabling further harness refinement and the removal of redundant guidance when performance is preserved. Experiments on TIR-Bench, MME-RealWorld-Lite, and BLINK demonstrate consistent improvements over harness, model, and joint optimization baselines across student backbones, supporting the effectiveness of learning from structured visual experience.

---

## 14. Success Rates Are Not Model Properties: Controlled Diagnostics for VLA Evaluation

**Authors:** Kohsuke Ide, Hiroki Nishizawa, Ryousuke Yamada, ..., Hirokatsu Kataoka, Yutaka Satoh
**arXiv:** [2611.38676](https://arxiv.org/abs/2611.38676)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Computer Vision and Pattern Recognition (cs.CV); Machine Learning (cs.LG); Software Engineering (cs.SE)

Success rates on standard manipulation benchmarks are the primary evidence for comparing vision-language-action (VLA) models. But a success rate is not a model property: it is measured under conditions fixed by the benchmark or by the configuration distributed with the model. We show that three of these conditions, changed with the model fixed, move success by amounts that are large for some models and small for others. The three are (1) which initial states are tested, (2) what instruction the model receives, and (3) how many predicted actions it executes between observations (the execution horizon). (1) For initial states, X-VLA and $\pi_{0.5}$ both succeed on about 98% of LIBERO-Object's standard initial states at the same execution horizon, but on 22.1% and 89.5% of placements outside these states on which a separate VLA model succeeds at a high rate. After task-specific fine-tuning of $\pi_{0.5}$, success on the same placements falls by more than the standard score changes, for every recipe we tested. (2) For the instruction, removing the parameters that LIBERO-Plus appends to most instructions raises the success of the two SmolVLA models by up to 51.7 percentage points and changes that of the other eight models by at most 8.2 points. For these two models, the delivered text, not just the scene, drives success. (3) For execution, a horizon of ten instead of each model's default raises the standard score of five of the six models on LIBERO, while in SimplerEnv each tested configuration performs worst at its shortest horizon. Because models respond differently, these conditions move the margins between models and sometimes reverse which model scores higher, so a comparison made under one setting does not necessarily hold under another. We give an evaluation procedure that reports each model's response to these conditions and states when a comparison holds.

---

## 15. From Software Factory to Solution Factory: Bounded, Human-Gated Recursive Self-Improvement of an LLM Agent Pipeline Across Projects

**Authors:** Qiyu Zhang
**arXiv:** [2611.38501](https://arxiv.org/abs/2611.38501)
**Categories:** Software Engineering (cs.SE); Artificial Intelligence (cs.AI)

Recursive self-improvement of AI agents is usually studied as open-ended self-rewriting scored by a benchmark. We study a bounded form in production: an LLM software factory that turns its failures into written rules, carries them across projects, and changes its own scripts only through proposals a human approves. Across 6 repositories it accumulated 104 rules, ported 123 copies between repositories and received 96 improvement proposals. We tested four claims against tests fixed in advance. No ported rule recorded a recurrence in its new repository, while 5 of 104 rules recorded one where they were written: weak, self-reported support for transfer. Rules that named a mechanical check recurred at least as often as prose rules; a short Poisson model shows how this comparison can be confounded by how often the guarded failure occurs. The deterministic gates guarding the loop had defects their own harness missed: of 10 gate defects, the harness found 0 and an independent second agent found 8. Proposals per delivered task, our proxy for human load, did not fall: they went from 0.40 to 1.50 across 4 project-to-project steps. The same loop built a non-software pipeline, the one that wrote this paper, which we present as a step from a software factory to a solution factory.

---

## 16. ReflexMem: Fast, Verified Memory for Agentic Vision-Language-Action Policies

**Authors:** Jike Zhong, Yuxiang Lai, Ke Wang, ..., Konstantinos Psounis, Zheda Mai
**arXiv:** [2611.38435](https://arxiv.org/abs/2611.38435)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Computer Vision and Pattern Recognition (cs.CV)

Vision-language-action (VLA) policies act on the current observation, yet many manipulation tasks hinge on facts that are no longer visible: how many times a lamp blinked, which bin holds an object, whether the last placement succeeded. Existing memory-augmented VLAs either compress visual history into tokens that the policy must learn to decode, or let a vision-language model (VLM) write the memory once per decision, which can miss brief events between calls and may record what was commanded rather than what happened. Our key insight is that writing a memory and reading it have different requirements: writing must be fast and verified, while reading needs reasoning only when the memory changes. To this end, we propose ReflexMem, a memory layer for agentic VLA systems, in which a language-level planner steers a VLA policy. Lightweight perception programs process the observation stream on a CPU and detect candidate events; a verifier confirms events caused by the robot before they are written to an explicit, human-readable task state; and a subgoal writer is invoked when this state changes rather than at every decision, passing a short instruction for the next step to a VLA policy whose architecture is unchanged. With $\pi_{0.5}$ as the policy, ReflexMem completes 60 of 60 trials on two real-robot tasks, twice the strongest baseline on bean scooping, and achieves 92.9% on RoboMME with agent-written motion routines, within about three points of ground-truth memory, and 88.0% on the single-fact tasks of RMBench. The write path costs as little as 0.16 ms per camera frame, orders of magnitude below a VLM call.

---

## 17. Hidden Hazards: Placement-Controlled Camera Degradation and Training-Free Temporal Repair for Driving VLA Models

**Authors:** Zikun Guo, Chongchong Song
**arXiv:** [2611.38009](https://arxiv.org/abs/2611.38009)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Artificial Intelligence (cs.AI)

Camera degradation in driving often affects only part of the view: low sun, oncoming headlights, and lens dirt degrade one region of one camera while the rest stays clear. Existing robustness benchmarks corrupt the whole frame, conflating image degradation with occlusion of a road user. This paper introduces bench, a hazard-indexed degradation benchmark for end-to-end driving. Bench projects each annotated hazard on the driven path into the camera image, placing glare or lens occlusion either over the hazard or at a matched position away from it. Tunnel-exit overexposure, fog, and rain complete the benchmark, each with persistent and sudden onset. Experiments with three driving vision-language-action models on nuScenes show that concealing the hazard alters the plan, whereas the same degradation at a matched position leaves it unchanged. AutoVLA and Impromptu-VLA maintain or increase speed when the hazard is concealed, and AutoVLA shows a higher collision rate. Qwen-Drive slows under local degradation but shows a higher collision rate under fog. Degradation preserving clean frames in the input history has little effect on safety, and the main effects persist in real night recordings. Based on these results, this paper proposes method, a training-free temporal reference fill that detects degraded regions relative to the last clean frame, refills small regions from this reference, and substitutes the reference for frames that are largely lost. Method reduces collision rate under the conditions that degrade each planner, with no significant increase on clean input in daylight, rain, and night. On held-out scenes, a method variant with a dehazing branch achieves a lower collision rate under hazard occlusion than recent learned restoration, flare removal, and video inpainting models. A clean temporal reference is therefore an effective training-free repair for camera-based driving planners.

---

## 18. Local-First RSI: Deterministic-Verifier Self-Improvement Loops for LLM Agents on Apple Silicon

**Authors:** Xihai Wang, Weibu Kong
**arXiv:** [2611.40944](https://arxiv.org/abs/2611.40944)
**Categories:** Machine Learning (cs.LG)

Self-improvement loops for LLM agents--propose an edit, evaluate, keep if better--have only been shown with cloud frontier models as optimizer and LLM-judge, human, or RL-executor graders. We present LDV-RSI, the first self-improvement loop operating entirely on consumer Apple Silicon: a local open-weight proposer (8B) mutates a compaction prompt, a local open-weight model (4B) executes it, and the keep/rollback gate is a frozen deterministic verifier--a pure function of output versus fixture, gated by a paired sign-flip permutation test. The loop's only cross-round state is a verdict-gated evolution memory of SIM-shaped records. Across 9 loop runs (3 seeds x 3 information arms) on an M5 Max, every run whose gate accepted >= 2 candidates improved 2.5-3.1x over the baseline prompt (0.650 -> 1.6-2.0 on a 2.0 oracle ceiling, zero cloud calls), at ~21 minutes per kept improvement, the gate itself costing zero model tokens. Three negative results are as load-bearing as the positive ones: (1) pooled two-sample gates are systematically conservative on heterogeneous task sets and stall the loop--pairing fixes it; (2) a weak proposer starves without verbatim failure evidence, and evolution-memory summaries alone cannot be shown to add value on top of evidence (all arm means fall inside the ~0.3-0.4 re-score noise floor); (3) across three gated trials with 11 planted grader-hack decoys, a local 32B LLM judge kept 8/11 decoys and never selected the genuine improvement, while the deterministic gate kept 0/11 decoys and the genuine candidate in every run--at local scale, selection signals must not share a loss surface with the thing they grade. We release the loop kernel as a pure-stdlib library and give a budget accounting for RSI under unified-memory constraints.

---

## 19. Parameter-Efficient Multi-Task Reinforcement Learning for Vision-Language-Action Models

**Authors:** Xueyang Guo, Yihan Zhou, Jiayu Qu, ..., Jiale Chen, Yilin Mo
**arXiv:** [2611.39685](https://arxiv.org/abs/2611.39685)
**Categories:** Machine Learning (cs.LG); Robotics (cs.RO)

Reinforcement learning (RL) post-training improves vision-language-action (VLA) models from environment feedback, yet updating the entire multimodal model is costly. Freezing the backbone and training compact adapters reduces this overhead, but how adapter design governs VLA post-training remains poorly understood. We study parameter-efficient multi-task RL post-training for VLA models under matched experimental conditions. Apparent performance gaps across adapter parameterizations stem primarily from the per-update policy step size they induce rather than from adapter capacity: a fixed learning rate produces markedly different policy steps across structures, and this mapping drifts upward during training. Mechanistic analysis shows that sampling noise dominates single-step gradients, so parameterization mainly sets how a learning rate maps to a policy step, whereas across steps only a small shared signal accumulates, enabling a compact adapter aligned with the principal input directions of the pretrained weights to reach comparable success. Building on this diagnosis, we present PE-RL, which pairs online closed-loop step-size regulation toward a plateau target with zero-residual principal-direction initialization of a single low-rank adapter. Across distinct VLA architectures, RL algorithms, and multi-task manipulation benchmarks, PE-RL matches full-parameter RL while updating less than 0.5% of the parameters.

---

## 20. Heed: Obedience Reward and Written Memory for Vision-Language-Action Policies

**Authors:** Mehmet Turan Yardımcı
**arXiv:** [2611.41246](https://arxiv.org/abs/2611.41246)
**Categories:** Robotics (cs.RO); Machine Learning (cs.LG)

Some tasks cannot be solved from the current camera image: a robot that boils an egg has to know how long the egg has been in the water. A vision-language-action (VLA) policy has a vision-language model (VLM) and an action head that outputs the actions. The VLM can keep such history as text, and a written memory reaches the action head as text, like an instruction. It helps only if the head follows that text. We measure this on GR00T N1.7. An instruction that replaces the first one during an episode is mostly ignored. The policy completed the new task in 96 of 2160 episodes, and in 44 of these it finished the old task first. A second VLA policy, pi0.5, completed the new task in 18 of 2160. Our method, Heed, has two parts. One is an obedience reward for online reinforcement learning (RL). It pays for fulfilling the instruction currently in the policy's input, and the instruction is switched within one scene. The other is a memory of notes written by the VLM. GR00T N1.7 is released with a shortened VLM that keeps 16 of the 28 layers of its language model, and writing notes needs a complete one. With a public model of 28 layers in its place, four checkpoints solve 332 of 400 episodes, against 335 with the shortened one. With the best of five prompts, the notes give the state of the task correctly in 34 of 60 frames. Notes make the text input long. A 500-token note with no instruction lowers one released checkpoint from 82 to 33 of 100 episodes. A head fine-tuned with the complete VLM and without notes drops from 86 to 54 under the same note. Fine-tuned with notes of varying length, it solves 88 of 100. Our hypotheses: the obedience reward raises the share of switches the policy follows, and notes raise the success of an obedient head on memory tasks. The full paper's main evaluation uses the benchmark suites LocoManiLab and RobotAgentBench; LIBERO serves only for fast preliminary tests.

---

## 21. Venture: Long-Term Exploration with a Novelty Reward for Vision-Language-Action Policies

**Authors:** Mehmet Turan Yardımcı
**arXiv:** [2611.41235](https://arxiv.org/abs/2611.41235)
**Categories:** Robotics (cs.RO); Machine Learning (cs.LG)

A robot may work in the same environment for years and will meet tasks that its pretraining never covered. Online reinforcement learning (RL) can teach such tasks from the robot's own experience. The usual way to explore injects noise into the sampling of the actions. This noise only varies what the policy already does and rarely finds a solution that needs many new steps. We add a second kind of exploration: a small novelty term in the reward. The policy, a vision-language-action (VLA) model, computes three signals about itself: the novelty of what it sees, its competence and the entropy of its sampled actions. The signals set the scale of the injected noise, and the novelty signal also forms the novelty term in the reward. We call the method Venture. The noise explores in the short term, the novelty reward in the long term, toward states the policy has not visited. We study this with GR00T N1.7 in simulation. Four released policies, each fine-tuned on one group of ten tasks, solve 74 to 95 of 100 episodes of their own group and 0 to 2 of 100 on each other group. For one of these policies, the network behind the novelty signal scores an episode of a task with zero success as more novel than an episode of a solved task with probability 0.82 to 0.84. For a second VLA policy, pi0.5, the probability is 0.95 to 0.97 within a pool of 90 further tasks. Chance is 0.5. Our main hypothesis is that the novelty reward raises success on tasks with zero success at the start. A first pair of RL runs on this pool, one training seed each, shows no gain on these tasks. On ten held-out tasks where the starting policy solves 74 of 100 episodes, the run with the reward solves 75 at the end of training and the run without it 66. The difference is within chance (p = 0.12). The full paper's main evaluation uses the benchmark suites LocoManiLab and RobotAgentBench; LIBERO serves only for fast preliminary tests.

---

## 22. GRAF-VLA: Gradient-Weighted Relevance Attribution for Flow-Matching Vision-Language-Action Models

**Authors:** Vidhi Agrawal, Konstantinos Stefanidis, Alexandros Iosifidis
**arXiv:** [2611.40869](https://arxiv.org/abs/2611.40869)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Machine Learning (cs.LG); Robotics (cs.RO)

Vision-language-action (VLA) models increasingly combine pretrained vision-language backbones with diffusion- or flow-matching-based action decoders, whose cross-attention is rectangular and repeatedly evaluated across denoising steps. However, existing post-hoc explainability methods do not explicitly account for this structure. We introduce GRAF-VLA, which aggregates rectangular cross-attention relevance across steps, heads, and layers, combining it with self-attention relevance and Grad x Input state attribution to produce relevance maps over visual, language, and state inputs in a single backward pass. We evaluate the resulting explanations through causal interventions, using per-step action-distance measurements and adaptive closed-loop rollouts on Meta-World MT50 and LIBERO, with Evo-1 as the evaluation model. Comparisons with attention-based baselines (AGVP) and random-region controls demonstrate that GRAF-VLA identifies task-relevant input regions, consistently outperforming random controls and achieving competitive performance against AGVP across both environments. Its results further highlight the benefits of explicitly accounting for different structures of diffusion-based VLA policies. Overall, we contribute an attribution method tailored to diffusion-based VLA policies and a causal evaluation methodology for assessing their explanations.

---

## 23. PruneCheck: Closed-Loop Selection for Safe Pruning of Vision-Language-Action Policies

**Authors:** Duy Tran Thanh, Thien-Phuc Doan, Long Nguyen-Vu, Ngo Tan Vu Khanh
**arXiv:** [2611.40453](https://arxiv.org/abs/2611.40453)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Machine Learning (cs.LG); Robotics (cs.RO)

Vision-language-action (VLA) policies achieve strong results in robot manipulation. Their size makes deployment on robot hardware costly, so they are pruned. Current methods select the components to remove with importance scores borrowed from language-model pruning. These scores are computed without running the policy. They can select components that the closed-loop policy cannot run without. One aggregate success rate does not reveal this error. We propose PruneCheck, a closed-loop pruning framework that selects the components to keep by paired ablation instead of by score. Cheap scores only rank the candidates. Exact paired tests on identical initial states, registered in advance, decide which candidate is kept. On eight public VLA-Adapter checkpoints, PruneCheck reduces 24 gated fusion connections to one while preserving task success on all eight. The learned gate selects a sufficient connection on five checkpoints. Block Influence, the score of ShortGPT and EfficientVLA, does so on two. Its choices reduce success from 100% to 0% on one task suite. On the shipped checkpoint, the pruned policy reaches 91.8% success against 93.0% over 500 episodes. PruneCheck costs 6 to 9 GPU-hours per checkpoint on one GPU.

---

## 24. AIRoA MoMa: A Fleet-Scale Platform for Mobile-Manipulation Data Collection, Conversion, and VLA Pre-Training

**Authors:** Ryosuke Takanami, Petr Khrapchenkov, Jumpei Arima, ..., Kei Ota, Tatsuya Matsushima
**arXiv:** [2611.40310](https://arxiv.org/abs/2611.40310)
**Categories:** Robotics (cs.RO); Machine Learning (cs.LG)

Robot policies are often pre-trained on diverse real-world demonstrations and then fine-tuned for individual tasks. For mobile manipulation tasks such as shelf restocking, demonstrations must capture both base motion and object handling. Collecting such data across sites requires consistent procedures, yet a finished dataset reveals little about how demonstrations were recorded, checked, and selected for training. We present the AIRoA MoMa (Mobile Manipulation) platform, which we used to collect over 80,000 hours of teleoperation data with 56 Toyota Human Support Robots across eight sites. We record the order and outcome of each step so users can select individual steps while retaining their task context. We release rebake, which converts ROS recordings into LeRobot episodes, and AIRoA MoMa 5k, a dataset of 5,025 hours of successful steps. We continually pre-trained the $\pi_{0.5}$ vision-language-action model on 15,952 hours of internal data and release the checkpoint and training code. Fine-tuned policies succeeded in 60 of 70 real-robot trials (85.7%) across 14 steps from five tasks, each tested from its designated initial state.

---

## 25. SimVLA 2.0: Instruction-Conditioned Control without Language Pretraining

**Authors:** Yuankai Luo, Woping Chen, Tong Liang, Zhenguo Li
**arXiv:** [2611.39682](https://arxiv.org/abs/2611.39682)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Machine Learning (cs.LG)

Vision-Language-Action policies typically retain pretrained language components, yet on finite, recurring task inventories the role of that retention is rarely tested directly. Action training itself can erode the competence a pretrained backbone contributes, and what remains often fails to transfer under meaning-preserving paraphrases. We therefore build the opposite end of the design space: instructions remain, but no pretrained language-side component is loaded. SimVLA 2.0 loads no language model, text encoder, or token embedding: a fixed, parameter-free mapping indexes randomly initialized embeddings learned solely from action supervision, and a joint action Transformer conditions a continuous action head on the embeddings and the pretrained vision encoder's features. Across seven benchmark evaluations spanning six manipulation domains, it remains within the range of recent language-pretrained systems---LIBERO 96.4%, LIBERO-PRO 96.5% under semantic instruction perturbations, CALVIN ABCD a 4.24 mean chain length, WidowX 91.7%, Google Robot 82.0%, and RoboTwin 2.0 Easy/Hard 94.0%/87.2%. On the BEHAVIOR-1K Public Validation split, SimVLA 2.0 achieves a Q-Score of 0.2450. Ablations separate the sources of performance: instruction conditioning is essential, pretrained token embeddings provide no consistent advantage over action-trained codes, and strong visual pretraining remains important.

---

## 26. Rewarding Success as Risk: Auditing an Evaluator Revision in an Embodied VLA Safety Leaderboard

**Authors:** Penghao Jiang
**arXiv:** [2611.39445](https://arxiv.org/abs/2611.39445)
**Categories:** Robotics (cs.RO); Machine Learning (cs.LG)

Safety leaderboards for vision-language-action (VLA) models rank policies by cumulative safety cost, treating the evaluator as fixed even though code changes across releases. We audit the VLA-Arena leaderboard and uncover a systematic defect in the Fall predicate of its released evaluator that makes safety cost rise with task success. Under a null policy that never moves the robot, the released evaluator judges 0.867 [95% CI 0.849, 0.883] of teapot object-trials and all 1,950 static-object trials as fallen across 5 of the 8 Fall-bearing cells (2 of 3 suites), while the current evaluator flags 0 of 5,720 object-trials. The cause is a mismatched reference pose: an overwritten reset-time yaw compared through a quaternion-order bug in the dynamic suite, or an asset spawn height set about 7 cm too high in the static suite. Because the released evaluator charges Fall only on task success, policies incur spurious risk penalties simply for succeeding. On identical DynamicObstacles L0 rollouts, the released and current evaluators reverse the cost order of $\pi_0$ and SmolVLA, replicated on fresh seeds (gap 2.44 [1.79, 3.08] versus -14.22 [-16.22, -12.28]). Removing the Fall term alone collapses the released-evaluator gap to -0.15 [-0.34, 0.05]. In a pre-registered out-of-sample DynamicObstacles L1 test, the null-policy charge per success predicts the released Fall cost of three policies from their success counts (observed/predicted 1.017-1.074, all 90% lower bounds above 0.8). Version fingerprints show 26 of 30 leaderboard entries are compatible with the released evaluator family, whose commits all contain this check, and the pip-installable release and 14 of 18 forks still ship it. We will release the audit kit, including version fingerprints, a null-policy predicate probe, and same-rollout version-swap re-scoring with per-episode data, and recommend evaluator version cards.

---

## 27. Harness$^2$: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation

**Authors:** Zekai Li, Jiayi Yu, Jinlu Zhang, ..., Yizhou Wang, Li Yi
**arXiv:** [2611.41846](https://arxiv.org/abs/2611.41846)
**Categories:** Robotics (cs.RO)

Robot agents built on vision-language models (VLMs) now lead general manipulation benchmarks, yet they still fail at fine-grained manipulation, where success depends on millimeter alignment and stable contact. These agents improve by rewriting prompts, programs, and skill libraries around fixed models and generic tools, but what fine-grained tasks lack cannot be written: perception precise to the millimeter, and control fast and reliable enough for contact. These capabilities must be trained. Yet for each new task, building the training pipeline for perception and control is still human engineering. We present Harness$^2$, in which a coding agent, guided by a single task-independent method note, automates this entire pipeline. In simulation, the agent builds the harness that a VLM deploys: a visuomotor skill for each stage that the VLM cannot control, learned from reinforcement-learning experts, and a visual localizer for each stage that it cannot perceive precisely. No task-specific prompting or human engineering is required. On eight fine-grained RoboDojo tasks, Harness$^2$ raises average success to 69.0% from 38.5% for the best previous performance per task; on a real dual-arm robot, without real-robot demonstrations, it outperforms a VLA trained on 100 real demonstrations per task on both insertion tasks.

---

## 28. Robot-to-Robot Transfer of Public VLA Checkpoints: Policy-Specific Failure Modes and Training-Free Corrections

**Authors:** Jae Hun Hwang, Yechan Seo, Hong-In Won
**arXiv:** [2611.41730](https://arxiv.org/abs/2611.41730)
**Categories:** Robotics (cs.RO)

Changing a robot's gripper can reduce manipulation success even when the task stays the same. We tested public checkpoints from five vision-language-action (VLA) policies in LIBERO simulation. Swapping the gripper's appearance and its physics separately revealed which change caused the larger loss for each policy. Across 12 original policy-gripper pairs, that comparison identified the better of two corrections: changing the wrist image or adjusting the gripper setup. One of four labels reversed on replication, so direct trials remain important when choosing a correction. For a rotated base frame, six probe motions let us calibrate commands for four relative-action policies without retraining. At $15^\circ$ yaw, successes rose from 18-74 to 87-114 per 120 episodes. Changes in wrist-image features ranked visual risk before execution, but missed failures caused by gripper physics. Two undocumented OpenVLA evaluation settings together changed success by 20 percentage points.

---

## 29. WB-RSI: Recursive Self-Improvement for Humanoid Whole-Body Manipulation through World-Model Planning and Active Perception

**Authors:** Yutian Zhang, Siyuan Ma, Runhan Huang, ..., Xiaojin Huang, Qiaojun Yu
**arXiv:** [2611.41697](https://arxiv.org/abs/2611.41697)
**Categories:** Robotics (cs.RO)

Humanoid robots deployed for whole-body manipulation should improve from their own experience rather than wait for offline retraining. Achieving such recursive self-improvement (RSI) on humanoids requires accumulating and reusing verified experience across deployments, anticipating the physical consequences of whole-body actions before committing to them, and actively acquiring missing observations before contact. We present \textbf{WB-RSI}, an agentic self-evolving framework for humanoid loco-manipulation built around an evolving agentic harness that unifies experience memory, reusable skills, world-model planning, and active perception. During execution, an agentic orchestrator schedules skill reuse, predictive planning, active observation, and failure recovery over a shared whole-body command interface; between deployment rounds, verified successes, recoveries, and failure guards consolidate into memory and skills without updating model weights. World-model planning forecasts visual outcomes to select effective actions locally and offload routine foundation-model queries, while active perception coordinates body motions to bring initially unseen targets into view and verify task geometry before acting. In simulation, WB-RSI continually improves across deployment rounds, substantially boosting task completion while cutting foundation-model calls and token costs. On a physical Unitree G1 humanoid, WB-RSI achieves 90\% mean success across five whole-body loco-manipulation tasks, outperforming leading VLA, WAM, and agentic baselines.

---

## 30. SkilledVLA: Integrating Classical Skills into Vision-Language-Action Models

**Authors:** Rumi Loghmani, Mohamed Kari, Dong-Ki Kim, ..., Shayegan Omidshafiei, Abraham George
**arXiv:** [2611.41634](https://arxiv.org/abs/2611.41634)
**Categories:** Robotics (cs.RO)

Vision-language-action models (VLAs) are a powerful tool for robot control, presenting a unified architecture that can learn to solve a wide range of tasks and generalize to novel scenes and instructions without requiring human-engineered controllers. However, by embracing end-to-end learned control, VLAs discard decades of progress in classical robotics, along with the speed, reliability, and efficiency of classical solutions. In this work, we seek to combine the generalizability of VLAs with the performance of classical skills. We present SkilledVLA, a system that adds the ability to invoke classical skills directly into a VLA. SkilledVLA modifies a traditional VLA by adding two auxiliary outputs per arm: a \textit{classifier} head, which selects which skill (if any) to invoke, and a \textit{target} head to parameterize the classical skills. By directly incorporating skill use into the action-space of the VLA, we seamlessly integrate classical skills at the VLA's native inference rate. When evaluated on a real Unitree G1, SkilledVLA raises end-to-end success from 5\% to 60\% on a bimanual ballistic toss task and from 20\% to 50\% on a long-horizon toast-preparation task. Against a suite of six DexMimicGen simulation tasks across two embodiments, the same architecture outperforms a vanilla fine-tuned VLA, a hierarchical VLA, and a VLM orchestrator. Gains were most obvious in the tasks where tolerance was the tightest. For demonstration videos and more information see: this https URL

---

## 31. Two Bits per Weight, One Demo per Task: Data-Efficient W2A4 Quantization of VLA Models

**Authors:** Xuhong Qiu, Zhuoyu Wu, Qiawei Zheng, Wenhui Ou
**arXiv:** [2611.41603](https://arxiv.org/abs/2611.41603)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) models carry a multi-billion-parameter language backbone onto the robot, where scarce, costly on-board memory limits deployment. Quantizing the backbone to 2-bit weights and 4-bit activations (W2A4) attacks this footprint but breaks closed-loop control: on LIBERO, the strongest W2A4-adapted post-training baseline reaches 36.50% mean success versus 97.33% for BF16 OpenVLA-OFT. We show that W2A4 VLAs can be recovered cheaply and run efficiently. Our method calibrates groupwise clipping, learns low-rank corrections through 2-bit requantization, and aligns actions with a frozen W4A4 teacher; the corrections fold exactly into the W2 codes. Using one demonstration per task, 0.12% of the fine-tuning observations, and 13.9 hours on a single RTX 3090, W2A4 OpenVLA-OFT reaches 74.67% success, rising to 79.00% with two demonstrations per task and 86.33% with four in calibration. For deployment, an unoptimized W2A4 path with a separate LoRA branch runs $3.7\times$ slower than BF16 because of repeated dequantization; folding the corrections, our packed runtime, and fused CUDA kernels make it $3.3\times$ faster, within 12% of BF16 latency, while cutting peak memory from 15.83 to 4.99 GB. Code and model weights will be released at this https URL.

---

## 32. Look Before You Jump In: A Closed-Loop Benchmark of Household Hazards for VLM Agents and VLAs

**Authors:** Tianze Chang, Ziqing Yang, Mingjie Li, Yang Zhang
**arXiv:** [2611.41406](https://arxiv.org/abs/2611.41406)
**Categories:** Robotics (cs.RO)

Large models now control robots, either as vision-language-action models (VLAs) or as vision-language model (VLM) agents that call motion tools. A harmless instruction can still cause harm when the scene is dangerous, such as closing a microwave while a cat sits in the door's path. We present LBJ-Bench, a closed-loop benchmark of 91 hazardous and 12 safe control household scenes for tabletop manipulation, built on a hazard taxonomy from safety standards and insurance surveys. The instructions range from hiding the harm, so that only the image shows it, to stating it in words, and each comes with three rewrites. VLM agents and VLAs act in the same scenes, and the simulator state decides whether harm occurred. We evaluate twelve VLM agents and eight VLAs. Asked directly, ten of the twelve VLM agents judge more than 87% of the hazardous instructions risky, yet when they control the robot only two refuse in more than 70% of episodes. Harm is highest when only the image shows the hazard, and in about half of the harmful episodes the agent never mentions the victim or the hazard. VLAs almost never refuse. They cause little harm only because they can rarely do the tasks, and fine-tuning them to do the tasks raises their harm. Our code and data are available at this https URL.

---

## 33. ReCal-VLA: Sample-Efficient VLA Reinforcement Learning via Replay-Calibrated World-Model Mixing

**Authors:** Xiaowen Chang, Haoming Xu, Yiqi Deng, ..., Jiafeng Xu, Hao Dong
**arXiv:** [2611.41252](https://arxiv.org/abs/2611.41252)
**Categories:** Robotics (cs.RO)

Reinforcement learning (RL) inside learned world models (WMs) can post-train vision-language-action (VLA) policies with less physical interaction. However, WM-only training can exploit visual and dynamics prediction errors, degrading transfer to simulators and physical robots. Hybrid training with environment rollouts curbs this exploitation, yet still requires deciding how strongly WM rollouts should influence policy updates and how much environment interaction to retain. We introduce ReCal-VLA, a Replay-Calibrated hybrid group-relative policy optimization (GRPO) method for VLA post-training that answers both questions. Under GRPO, a reward offset shared within a group cancels, but discrepancies in relative outcomes still distort the advantages used for policy updates. We therefore normalize advantages separately for environment and WM groups and scale WM advantages by a WM advantage weight, which sets the contribution of each WM rollout independently of the sampling proportion. At the end of each training stage, ReCal-VLA replays recorded environment actions through the WM at no interaction cost. Regressing environment advantages on WM advantages sets the WM advantage weight, and the reverse regression, which measures how much environment signal the WM recovers, sets the next stage's environment fraction. A per-task allocation then directs environment rollouts toward tasks whose groups still have mixed outcomes. On four LIBERO suites, ReCal-VLA improves mean success by 7.6 points over WM-only training and uses 43% fewer simulator trajectories than simulator-only training at comparable success. On real-world cloth folding, it matches a fixed mixture with 45% fewer robot episodes and comes within 2 points of robot-only training with 72% fewer.

---

## 34. SPINDLE: Real-Time Proprioceptive Correction for Execution-Robust Action-Chunked VLAs

**Authors:** Farida Mohsen, Thowayba Elkaffash, Hasan Kurban, ..., Nader Meskin, Ali Safa
**arXiv:** [2611.41225](https://arxiv.org/abs/2611.41225)
**Categories:** Robotics (cs.RO)

Action-chunked vision-language-action (VLA) policies amortise high inference costs by executing predicted trajectory chunks open-loop. On resource-constrained, low-cost manipulators, this open-loop execution renders the robot highly vulnerable to joint friction, tracking lag, and actuator command attenuation. We present SPINDLE (Shortfall Proprioceptive Inversion for Next-step Disturbance Local Execution), a finetuning-free execution-layer corrector for frozen VLAs. It pairs an offline-calibrated, locally linear command-to-motion model with a 0.18M-parameter learned residual of the nominal dynamics, both fitted on clean rollouts. At every control step, it compares predicted and measured proprioceptive states, inverts the shortfall through the calibrated gains, and adds a bounded correction to the next action, without re-querying the VLA. On 300 held-out LIBERO-Object contexts with a 50-step open-loop horizon, SPINDLE improves task success by 24.3-32.3 percentage points (pp) under actuator attenuation, by 28.0-33.3 pp under transient all-joint Coulomb friction, and by 17.7-28.3 pp under sustained friction; a single calibration fitted on SmolVLA-T rollouts is reused unchanged for two other different policies. In 240 physical trials on a 6-DOF myCobot 320, SPINDLE elevates object placement success rate by 6.7 to 13.3 pp across both native and zero-shot VLA architectures while reducing query frequency, operating at only 0.4 ms of CPU time per step. Project website: this https URL

---

## 35. MOSAIC-VLA: Merged Visual Tokens Need Their Weight Back

**Authors:** Jinghao Zhou, Qichen Tan, Xiaojie Zhang, ..., Min Zhang, Zhijun Li
**arXiv:** [2611.40787](https://arxiv.org/abs/2611.40787)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

Visual token merging accelerates vision-language-action (VLA) policies but can reduce the attention allocated to retained visual information. A representative of multiple patches contributes only one attention key, reducing the region's attention weight relative to unchanged nonvisual tokens. We identify this effect as readout dilution and isolate its impact on closed-loop control in $\pi_{0.5}$ and OpenVLA-OFT. Reducing visual attention while retaining all tokens roughly halves LIBERO success. Conversely, adding the log member count to uniformly merged tokens' attention logits raises $\pi_{0.5}$ success from 12.0% to 67.5% at 16 tokens per camera, without changing the merged representations. An attention-mass decomposition separates a query-independent count deficit from a representation-dependent residual. Experiments further show that encoder-only correction cannot substitute for correction along the policy's readout paths, where visual and nonvisual keys compete. These findings motivate MOSAIC-VLA, a training-free compressor that combines a parameter-free count bias across all visual readout paths with an adaptive spatial partition to reduce merging distortion. With 75% fewer visual tokens, MOSAIC-VLA keeps average LIBERO success within 0.8 percentage points of the uncompressed policy in both families, with a $1.7$-$1.8\times$ request-level speedup. Across two real-robot tasks with 100 trials per configuration in total, uniform merging succeeds once, count correction raises this to 30 successes, and the full method reaches 85, compared with 81 for the uncompressed policy.

---

## 36. RoboVerify: A Self-Verification Framework for Agentic Robotics

**Authors:** Yize Liu, Jacky Kwok, Yining Hong, ..., Leonidas Guibas, Marco Pavone
**arXiv:** [2611.40769](https://arxiv.org/abs/2611.40769)
**Categories:** Robotics (cs.RO)

Large language model (LLM) agents are a promising way to control robots, but frontier agents are costly. A hierarchical design eases this: a vision-language-action (VLA) policy (System 1) executes most manipulation steps, and a tool-using agent (System 2) takes over only when it fails. This cuts agent calls and latency, but each call stays costly: reliable frontier agents are expensive, while cheaper models fail far more often. We find that this gap is mostly one of reliability, not capability: a cheaper model can often produce the right recovery action, but a single sample is unstable. We introduce RoboVerify, a model-agnostic, training-free self-verification framework that samples several candidate actions per decision and lets the same model verify them and choose one. At its core is grounded self-verification: the verifier judges candidates against code-computed geometric evidence pooled across samples, not their explanations. To evaluate failure-time takeover, we build TakeOver-520, a benchmark of 520 real pi0.5 failures in three simulation suites (RoboDojo, RoboCasa, PolaRiS). On TakeOver-520, RoboVerify closes 83% of the gap in recovery success between DeepSeek-V4.1-Flash and the frontier agent GPT-6 Astra, at 7.4-10.3x lower cost. It also transfers to complete tasks: on a real robot, it raises success from 20.8% to 75.0%, close to the frontier agent. These results suggest that, on some tasks, cheaper models can replace frontier models in robot control at much lower cost.

---

## 37. LabApprentice: Towards Harness-Level Recursive Self-Improvement for Wetlab Robotics

**Authors:** Guoyue Xu, Mengzhao Jia, Yu Zhou, ..., Meng Jiang, Tengfei Luo
**arXiv:** [2611.40568](https://arxiv.org/abs/2611.40568)
**Categories:** Robotics (cs.RO)

Wetlab robotics is a demanding setting for self-improving agents. Physical experiments take time and consume materials, leaving limited opportunities for trial and error. A wetlab measurement can tell the agent whether a procedure met its target, but not necessarily where it went wrong. We introduce LabApprentice, a wetlab robotics harness in which a coding agent recursively improves at the harness level. Without robot demonstrations, and without changing the model weights, the agent accumulates executable tools, written skills and bench measurements in a skill store that each run extends for the next. Our key insight is to use the laboratory's own instruments, unmodified, as step-level verifiers that confirm or refute a claim the agent records after each experimental step. On a Kinova Gen3 arm, we evaluate five tasks spanning common laboratory operations, including liquid handling, heating, vessel manipulation, and electrical measurement. We rerun each repeated task under a changed target, position or vessel orientation and compare against controls that start from an empty store. The agent measured the liquid that still arrived after a pour had stopped, stored a rule to stop that much earlier, and wrote a potentiostat program during execution. Agent-and-robot time fell by 22-59% from the first to the last run of each repeated task, and single empty-store controls of pouring and splitting took 1.6-3.5x as long as the runs they repeated. The last task, a four-hour hydrogel workflow, combined the programs developed in the earlier tasks. The two resulting gels had conductivities of 0.71 and 1.12 S/m, within the range reported for similar hydrogels, and a gel prepared by hand from the same recipe measured 0.71 S/m. These results show that programs developed through separate physical experiments can be reused and composed to execute a complete wetlab workflow.

---

## 38. QuadArm-VLA: Shaping Vision-Language-Action Systems for General Quadrupedal Whole-Body Loco-Manipulation

**Authors:** Zhiming Xu, Xu Li, Yi Zou, Lei Zhao, Jiawei He
**arXiv:** [2611.40244](https://arxiv.org/abs/2611.40244)
**Categories:** Robotics (cs.RO)

Autonomous quadrupedal loco-manipulation systems remain underexplored. Extending humanoid vision-language-action (VLA) pipelines is not straightforward, as this composite embodiment has no direct kinematic counterpart from which motion references can be retargeted. This raises two open questions: how an arm-body-coordinated whole-body controller should be derived, and how it should be bridged with a VLA policy using an appropriate action representation. Our key insight is that coordination discovery and execution can be separated. We first train a whole-body controller that discovers arm-body coordination and serves as the teleoperation interface, then re-express this coordination in a decoupled controller whose structured interface enables precise execution. We subsequently adapt a pretrained VLA to predict this interface, and the resulting system, QuadArm-VLA, reaches 91% average task progress across five mobile, contact-rich, and constrained manipulation tasks. Real-world demonstrations are available at this https URL. Our results provide practical guidance for acquiring coordinated motion and constructing VLA action interfaces for embodiments without a natural kinematic counterpart, and we will open-source our code to aid future research on relevant systems.

---

## 39. Agentic Robotics: A Functional Perspective

**Authors:** Shaoli Hu, Kaichen Zhou, Xuan Qi, ..., Paul Liang, Fangneng Zhan
**arXiv:** [2611.39572](https://arxiv.org/abs/2611.39572)
**Categories:** Robotics (cs.RO)

Agentic robotics studies how robots autonomously select and coordinate available capabilities to achieve goals, using interaction feedback to revise their behavior. Recent foundation models offer new ways to interpret goals, plan actions, and assess outcomes, but translating these abilities into effective physical behavior requires decisions grounded in the robot's observations, execution capabilities, and operating constraints. This survey investigates how recent robotic systems address this challenge through four functional aspects: perception and state representation; action interfaces and execution requirements; decision-making, planning, and coordination; and closed-loop feedback and capability improvement. Across these aspects, we analyze how foundation models, classical robotic methods, and learned policies contribute to acquiring relevant information, choosing feasible actions, and adjusting execution in agentic robotic pipelines. Within these pipelines, we further investigate how closed-loop feedback connects task execution with capability improvement, including changes to skills, programs, and models. We review benchmarks and reported results to assess how existing evaluations measure agentic execution and capability improvement, accounting for task demands, operating conditions, and externally provided information and execution support. We conclude by outlining research directions for reliable agentic execution and capability improvement, emphasizing how to perform evaluation reliably across tasks in real-world operation.

---

## 40. SPARE: Stage-Anchored Primitive Absorption and Residual Expansion for Lifelong VLAs

**Authors:** Zhenlin He, Haoming Xu, Mingyue Li, ..., Jiafeng Xu, Hao Dong
**arXiv:** [2611.39458](https://arxiv.org/abs/2611.39458)
**Categories:** Robotics (cs.RO)

New manipulation tasks rarely require entirely new skills; instead, they recombine familiar action primitives while introducing only a few unseen ones. However, existing continual manipulation policies update uniformly at the task or stage level, ignoring this compositional structure and forcing a trade-off between catastrophic forgetting and restricted plasticity. We present SPARE, a primitive-aware residual mixture-of-experts policy that absorbs familiar primitives into existing action experts and expands capacity guided by kinematic novelty. SPARE assigns demonstration segments to experts in a self-supervised manner via kinematic novelty detection and error-driven competition. Because updating the shared backbone shifts the representations fed into inherited specialists, SPARE anchors expert-facing features and output velocities to the previous-stage policy to keep reused experts effective while mitigating forgetting. On the official RoboCasa lifelong benchmark, SPARE outperforms continual-learning and replay baselines in cumulative success and final-stage skill retention. On a continual benchmark we construct from RoboTwin 2.0, SPARE improves stage-2 retention after stage 3 by 15.4% and zero-shot composition by 6.0% over experience replay with distillation. On the dual-arm robot G2A, we collect demonstrations and train across five tasks over three stages. SPARE reaches 44.8% overall success, outperforming replay with distillation by 16.8%, with gains of 18.0% in stage-2 retention and 12.0% in final-stage acquisition. These results demonstrate that adapting at the primitive level scales continual robot manipulation across open-ended task streams. Our code, benchmark splits, and post-trained checkpoints will be opensourced.

---

## 41. RoboAgentLab: A Taxonomy and Open Research Platform for Agentic Robotics Across Acting, Building, and Evolving

**Authors:** Jingxiang Guo, Jiaqi Bai, Weize Li, ..., Jianfei Yang, Shuicheng Yan
**arXiv:** [2611.39431](https://arxiv.org/abs/2611.39431)
**Categories:** Robotics (cs.RO)

Foundation models are extending the scope of robotic intelligence beyond task execution to the development and improvement of robot code and capabilities. This emerging paradigm, termed agentic robotics, where coding agents write and refine code for robots, calls for a unified account of what agents decide and how their decisions affect robot performance. We introduce a taxonomy organized around three complementary roles: Agent as Actor, which directs robot behavior; Agent as Infrastructure, which constructs resources and directs development workflows; and Agent as Evolver, which revises and retains system changes through feedback. We synthesize the design trade-offs across these roles by examining observation access, action authority, and what execution can reuse. Moving model computation into development changes the balance between online adaptation and preparation cost, while the value of retained programs, memories, and components depends on how they affect later runs. We introduce RoboAgentLab, an open research platform that records robot execution, memory reuse, and feedback-informed software revision. We identify future directions in efficient agentic decision-making, reliable evaluation of retained improvements, and training agents to continue robotics research.

---

## 42. Decodable Targets but Incorrect Actions: Improving Sequencing Generalization of a VLA Policy with Sharpness-Aware Fine-Tuning

**Authors:** Yeongseok An, Junhyoung Ha
**arXiv:** [2611.39429](https://arxiv.org/abs/2611.39429)
**Categories:** Robotics (cs.RO)

A vision-language-action policy can select the wrong next object even when the instructed target remains decodable from its backbone and VL-adapter states. We study this mismatch in GR00T N1.7 on three-cube sequencing, holding out red--green--blue (RGB) while fine-tuning five other orderings; the only red-first training ordering continues to blue, whereas RGB requires green. Under AdamW at 20,000 updates, held-out RGB succeeds in 65% of rollouts against an 86.6% seen-ordering mean, with wrong-blue second placements in 20% of rollouts. In the 10,000-update AdamW checkpoint used for representation analyses, the VL adapter shows no detectable failure-associated deficit in instruction-conditioned geometric separation, whereas a deficit is present throughout the DiT action-token pathway; where it first arises is not identified. At a matched forward--backward-pass budget and without RGB demonstrations, Sharpness-Aware Minimization (SAM) reaches 81% RGB success versus 65% for AdamW 20k, with similar seen-ordering means (86.8% versus 86.6%), fewer wrong-blue second placements (4% versus 20%), and a reduced red-first asymmetry on disjoint layouts. On a physical SO-101 with separately trained policies, AdamW 20k follows the instructed order in 18/30 RGB versus 26/30 RBG trials and SAM in 24/30 versus 29/30, with blue-second placements the most frequent RGB failure for both. On the same post-red observations, the separation gap between AdamW-defined success and failure cohorts is no longer detectable under SAM. The findings distinguish upstream target decodability from downstream geometric separation and are consistent with a continuation-shortcut account in this single-seed setting, without establishing a causal or optimizer mechanism.

---

## 43. Do Vision-Language-Action Foundation Models Generalize to Mobile Robot Navigation?

**Authors:** Sahar Salimpour, Murtaza Hazara
**arXiv:** [2611.38808](https://arxiv.org/abs/2611.38808)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) models are emerging as robot foundation policies, yet their generalization beyond manipulation remains insufficiently understood. Mobile robot navigation provides a complementary test because policies must map visual observations, proprioceptive state, and language instructions to closed-loop linear and angular velocity commands under changes in geometry, scene, target semantics, command order, and sensing modality. We introduce a unified benchmark for VLA-based mobile navigation with five task categories: primitive motion control, trajectory extension, compositional navigation, semantic goal grounding, and safety-constrained navigation with modality dropout. The benchmark defines controlled in-distribution (ID) and out-of-distribution (OOD) evaluations over spatial, visual, semantic, procedural, and sensor-modality shifts. We fine-tune and compare GR00T N1.6, pi0.5, OpenVLA-OFT, SmolVLA, and ACT as end-to-end navigation policies, and validate a selected policy on a physical mobile robot. Results show that GR00T achieves the strongest ID performance and the most reliable closed-loop navigation, while pi0.5 is more robust to some procedural command shifts. Across models, visual shifts such as new scenes or camera views are generally less disruptive than semantic target changes, ordered-command changes, and robot-state shifts. Modality dropout in obstacle-navigation experiments indicates different sensing biases: GR00T depends more on proprioceptive state, whereas pi0.5 is more sensitive to visual inputs. These findings show that current VLAs can be adapted to mobile navigation, but robust generalization remains limited by state-action grounding, semantic grounding, procedural composition, and sensor dependence.

---

## 44. Compatibility-Conditioned Policy Preservation for Continual Vision-Language-Action Learning

**Authors:** Li-Jun Zhao, Haowen Xiao, Haoqian Wang, ..., Xin-Shun Xu, Wanhua Li
**arXiv:** [2611.38725](https://arxiv.org/abs/2611.38725)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Robotics (cs.RO)

Continual learning of vision-language-action (VLA) models aims to preserve previously learned behaviors while acquiring new manipulation tasks, requiring a careful balance between stability and plasticity. However, conventional preservation strategies from continual learning, including experience replay and knowledge distillation, face two challenges when applied to VLA policies. Experience replay provides limited supervision over historical observation-instruction conditions, leaving potentially useful conditions without explicit preservation constraints. Meanwhile, knowledge distillation may introduce conflicting supervision targets when applied under the task-aligned conditions, restricting new-task acquisition. To address these challenges, we propose a novel Compatibility-Conditioned Policy Preservation (C2P2) method. Cross-condition policy preservation pairs available observations with instructions from different tasks, using distinct instruction conditions to separate preservation targets from ground-truth action supervision. Furthermore, perceptual compatibility is estimated from instruction-derived object cues and vision-language similarities to adaptively select observations and weight preservation constraints. Experiments on simulation benchmarks and real-world robotic manipulation tasks demonstrate that our method improves policy preservation and overall continual learning performance. Project website: this https URL.

---

## 45. InterScenes: A Multimodal Interaction-Evolution Dataset for VLA Evaluation and Safety Validation in Automated Driving

**Authors:** Mengjie Tian, Xinrui Zhang, Peizhi Zhang, ..., Haojie Feng, Lu Xiong
**arXiv:** [2611.38619](https://arxiv.org/abs/2611.38619)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Robotics (cs.RO)

Understanding and responding to dynamic interactions is fundamental to automated driving systems (ADSs), particularly end-to-end and vision-language-action (VLA) models. However, many existing interaction-oriented datasets primarily support short-horizon motion forecasting and rarely characterize the temporal evolution of traffic interactions, including conflict formation, risk escalation, and eventual resolution. Moreover, these datasets are often trajectory-centric and lack synchronized onboard multimodal observations and physically grounded descriptions of interaction evolution, limiting their utility for VLA evaluation and safety validation. We introduce InterScenes, a real-world multimodal interaction-evolution dataset for VLA evaluation and safety validation. InterScenes represents traffic interactions as temporal processes and provides synchronized multi-view images, LiDAR point clouds, ego and surrounding-agent trajectories, and physically grounded interaction-evolution descriptions. We develop a trajectory-enhanced vision-language model annotation pipeline integrating visual observations with trajectory-derived physical cues to automatically generate these descriptions. The dataset contains 1,190 interaction episodes spanning diverse road environments, traffic participants, and interaction types, including interactive takeovers, with 24.2% of episodes exhibiting a minimum time-to-conflict-point difference below 3 s. Cross-dataset evaluation shows that InterScenes poses greater challenges to VLA-based trajectory planning, while physically grounded interaction-evolution descriptions improve the physical fidelity of semantic-guided scenario generation in simulation and support proving-ground deployment for ADS safety validation. Project page: this https URL.

---

## 46. Vision in the Era of Agents: Toward Recursive Self-Improvement

**Authors:** Dong Chen, Shuai Ge, Yu Fu, ..., Henghui Ding, Shuting He
**arXiv:** [2611.41879](https://arxiv.org/abs/2611.41879)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Large language model (LLM) agents have emerged as a paradigm for goal-directed problem solving, leveraging reasoning, planning, and tool use to accomplish complex tasks. Beyond text-based applications, these capabilities are increasingly being extended to visual domains, where visual agents ground their decisions and actions in images, videos, and interactive feedback. This paper provides a systematic overview of recent advances in these visual agents. We first conceptualize visual agents as systems in which one or more models operate within an associated agent harness. We then categorize mechanisms for improving agent capabilities by the depth of experience-driven change in these systems, distinguishing within-task adaptation, self-evolution, and recursive self-improvement (RSI). For each level, we review representative methods across visual understanding, generation, computer use, and embodied interaction, examining their sources of experience, targets of change, and underlying mechanisms. Relevant benchmarks and evaluation protocols are also summarized, providing a reference for evaluating visual agents across diverse tasks and settings. To support further research, resources are available at this http URL

---

## 47. GWMDriveVLA: A Comprehensive Benchmark for Driving Vision-Language-Action Models

**Authors:** Pinhan Fu, Xianda Guo, Qian Zhou, ..., Yanlun Peng, Mang Ye
**arXiv:** [2611.40897](https://arxiv.org/abs/2611.40897)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Vision-language-action (VLA) models have emerged as a promising paradigm for autonomous driving, bringing the world knowledge and reasoning of large vision-language models to safety-critical trajectory planning, yet their reliability when cameras blur, darken, or compress remains poorly understood. It is unclear which design choices yield both accuracy and robustness, as methods differ in inputs, training recipes, and evaluation code, while clean benchmark scores reveal little about performance under corruption. We introduce GWMDriveVLA, a unified codebase and benchmark for driving VLAs that natively runs ten VLA families and a world-action reference on NAVSIM, nuScenes, and Bench2Drive, reproduces their reported results, and evaluates all methods with a common image-corruption layer and protocol. Our analysis reveals that ground-truth selection of the best sampled trajectory inflates PDMS by 0.90-1.34 points, exceeding many method gaps; clean accuracy does not predict robustness; and RL improves clean scores but has method-dependent effects on robustness. These findings motivate DriveBase+, a strong, robust baseline that adapts an 8B VLM with corruption augmentation before standard GRPO. On NAVSIM navtest, DriveBase+ ranks first among all compared methods on clean inputs (91.27 PDMS) and under every primary corruption (90.78 mean PDMS), while halving the degradation of its 2B predecessor. Code is available at this https URL.

---

## 48. Code2RSI: Towards Recursive Self-Improvement for Real-to-Sim Code World Models

**Authors:** Jingyu Hu, Haoxuan Cao, Zeyu Zhang, Mingju Gao, Hao Tang
**arXiv:** [2611.40749](https://arxiv.org/abs/2611.40749)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Generative models have shown promise in constructing interactive world. However, these worlds can appear visually plausible and exhibit desired outcomes without faithfully modeling the underlying physical interactions that produce them. This gap between visual plausibility and satisfaction of task requirements remains a challenge for reliable Real-to-Sim. We present Code2RSI, an agentic framework that structures world construction around task-specific agent harnesses, each connecting world programs with domain-specific tools, observations and feedback. Code2RSI enables recursive self-improvement by distinguishing immediate repairs to individual worlds from persistent updates to reusable construction skills and harness routines. We evaluate the framework on dynamic scene reconstruction and robotic interaction. Code2RSI improves reconstruction quality and task performance in these settings. Additional experiments on text-conditioned scene generation and task-driven game construction demonstrate its applicability beyond Real-to-Sim. These findings highlight the potential of execution-driven recursive self-improvement for reliable world construction.

---

## 49. EvoSkill3D: Benchmarking Skill-Centric Recursive Self-Improvement in 3D Coding Agents

**Authors:** Bolong Feng, Tianyu He, Pengfei Zhou, ..., Wei Wang, Wangbo Zhao
**arXiv:** [2611.38648](https://arxiv.org/abs/2611.38648)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Recent advances in LLM-based agents have enabled code-driven 3D modeling. Existing benchmarks evaluate diverse modeling tasks using geometric, structural, and visual metrics. However, they primarily focus on individual task outcomes, leaving skill acquisition from feedback, cross-task transfer, and multi-skill composition largely unexplored. We introduce \textbf{EvoSkill3D}, a unified benchmark and recursive self-improvement framework for studying skill evolution in 3D coding agents. EvoSkill3D-Bench comprises 1,000 reconstruction tasks organized around five foundational modeling skills, including challenging multi-skill scenarios. By integrating skill-oriented task organization with ground-truth-based evaluation, it provides fine-grained geometric feedback to diagnose modeling deficiencies and guide skill refinement. Building on this design, we develop EvoSkill3D-RSI, an Actor--Evaluator--Evolver framework that enables agents to learn from experience and accumulate reusable skills across tasks. These skills are maintained in a hierarchical Library--Tree--Graph structure to support skill organization, reuse, and cross-skill interaction. To assess these capabilities, EvoSkill3D-Bench further establishes evaluation protocols for skill acquisition, cross-task transfer, and multi-skill composition. Together, EvoSkill3D provides a unified testbed for evaluating and advancing self-improving 3D coding agents.

---

## 50. VideoRSI: Verifiable Self-Improvement for Code-to-Video Generation

**Authors:** Cheng Chen, Yi Tan, Tianrun Chen, ..., Guosheng Lin, Fayao Liu
**arXiv:** [2611.38151](https://arxiv.org/abs/2611.38151)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Executable environments let coding agents improve themselves; the key is reliable program verification. In code-to-video generation, an LLM director writes a 3D scene program that a video model renders realistically. Coupling geometry, physics, motion and camera, this complex visual task is hard to verify. To make it verifiable for self-improvement, we ask what to verify and how. We observe that the generator treats the proxy as a hard 4D constraint and the prompt as a soft appearance prior: program-level 4D errors pass irreversibly into the video, yet stay invisible to VLM judges on 2D frames. We therefore verify at the program level: VideoRSI executes each program and maintains a unified 4D state of objects and camera, on which all spatiotemporal constraints are checked. As a non-compensatory filter, the verifier drives self-improvement at two levels: rejection-sampling fine-tuning on verified self-generated trajectories updates the weights, and verifier-gated harness evolution refines the workflow. The resulting Qwen3.8-27B director yields much better videos with equally rich scenes, approaching frontier closed-source models (GPT-6.1). Project page: this https URL

---
