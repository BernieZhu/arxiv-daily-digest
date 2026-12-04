# arXiv Daily Digest — 2026-12-03

**Mode:** direct
**Categories:** cs.AI, cs.LG, cs.RO, cs.CV
**Keywords:** VLA, RSI, RUA, agentic robot, self-improving robot, self-evolving robot, robot harness
**Papers found:** 21

---

## 1. Learning from Failures via Privileged Self-Distillation in VLAs for Autonomous Driving

**Authors:** Milan Ganai, Brett Barkley, Katie Luo, ..., Payam Nikdel, Kaylee Burns
**arXiv:** [2612.02720](https://arxiv.org/abs/2612.02720)
**Categories:** Artificial Intelligence (cs.AI); Computer Vision and Pattern Recognition (cs.CV); Robotics (cs.RO)

Open-source vision-language-action (VLA) models for autonomous driving can make systematic errors on challenging scenarios, and additional supervised training can exacerbate these failures. Privileged self-distillation promises to convert information available at training time into improvements in a deployment-time policy. We introduce CritiqueWheel, a critique-privileged self-distillation framework that uses critiques of a model's failures as privileged supervision for trajectory-producing VLAs. After pretraining a driving VLA, we mine poor trajectory predictions and generate textual critiques with a VLM critic that diagnose each error using the ground-truth trajectory. We use the failed trajectory and critique as privileged context for a teacher, then distill its behavior into a student that receives only deployment-time inputs. To prevent the teacher from over-relying on information unavailable to the student, we introduce a privileged information bottleneck that regularizes it toward the original unprivileged VLA. We find that the most accurate privileged teacher is not the best distillation target, revealing a trade-off between exploiting corrective feedback and preserving distillability. Compared with continued supervised training, standard self-distillation, and variants without informative feedback, our method substantially improves downstream driving metrics. On the WOD-E2E benchmark, CritiqueWheel achieves state-of-the-art rater feedback score; on NAVSIM benchmarks, it improves pseudo-closed-loop planning across multiple VLA backbones and continues to improve over repeated cycles of failure mining. Our results demonstrate that self-distilling corrective critiques can turn privileged information available only during training into improved deployment-time policies, while showing that controlling teacher reliance on this information is important for effective transfer.

---

## 2. SnapAct: Efficient Visual-Action Memory for Long-Horizon Vision-Language-Action Models

**Authors:** Lufang Chiang, Yu-Cheng Lin, Kang-Shuo Li, ..., Fu-En Yang, Yu-Chiang Frank Wang
**arXiv:** [2612.03522](https://arxiv.org/abs/2612.03522)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Artificial Intelligence (cs.AI); Machine Learning (cs.LG); Robotics (cs.RO)

Long-horizon memory-dependent manipulation requires Vision-Language-Action (VLA) models to remember past observations and executed actions. While existing methods attach a memory module to maintain visual history, adding more frames to their memory state increases computation and storage overhead without necessarily improving performance, and visual history alone does not record what the robot has done. In this paper, we propose SnapAct, an efficient VLA memory framework that achieves a lightweight and informative memory via visual-action tokens. SnapAct takes a snapshot as a visual anchor at each policy call, and trains a self-supervised action module to summarize the actions executed between these anchors into a token through reconstruction. These visual-action tokens enable memory-enhanced policy learning, turning the VLA into a history-aware policy conditioned on what it saw and did before. Extensive experiments on two long-horizon memory benchmarks demonstrate that SnapAct achieves strong performance with up to $12.8\times$ less computation and $49\times$ less storage than state-of-the-art memories. Its memory further helps the policy imitate demonstrated motions in an action-native manner, while each action token can be decoded back into robot actions, keeping every past moment retrievable.

---

## 3. AeroVLA+: A Minimalist End-to-End Vision-Language-Action Framework for UAV Navigation with Onboard Deployment

**Authors:** Peng Xu, Chengcheng Wang, Linbo Wang, Xiaoheng Deng, Shaohua Wan
**arXiv:** [2612.03001](https://arxiv.org/abs/2612.03001)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Computer Vision and Pattern Recognition (cs.CV)

Vision-language navigation for unmanned aerial vehicles requires visual interpretation and continuous control in three-dimensional environments. Existing hierarchical approaches often rely on dense oracle guidance or auxiliary object detectors, limiting navigation autonomy and potentially creating semantic gaps between multimodal perception and action. To address these limitations, we propose AeroVLA, a minimalist end-to-end vision-language-action framework. First, we introduce a dual-view perception strategy that reduces visual redundancy while preserving cues for forward navigation and precise grounding. Second, to improve navigation autonomy, we replace step-by-step oracle guidance with fuzzy hints that convey the approximate relative direction of the target. Finally, we unify continuous 3-degree-of-freedom kinematic commands and an intrinsic landing signal in a single control space, allowing the policy to decide when to stop without an external object detector. On TravelUAV, AeroVLA performs well in seen environments and shows strong generalization to unseen maps. We further examine the empirical basis of directional hint design, compare hint granularities and representations in closed loop, and probe policy attention and responses to textual edits. A Q8-quantized policy deployed on a Jetson Orin NX achieves an inference rate of 1.17 Hz, with real-world trials providing preliminary evidence of sim-to-real transfer without real-world fine-tuning.

---

## 4. ReSOAR: Towards Responsive and Self-organizing Agentic Robot Systems

**Authors:** Jan Stiefel, Arthur Alleaume, Jonathan Allen, ..., Brendan Tidd, Jiajun Liu
**arXiv:** [2612.02952](https://arxiv.org/abs/2612.02952)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Agentic robot systems, in which multimodal large language models (MLLMs) plan and act through tools, can follow open-ended instructions. When controlling a physical robot that works alongside people, however, they are slow to react and hard to extend: a capable model needs seconds per decision, so a robot told to stop keeps walking until the model finishes its turn, and every new behavior still requires new code or training data. We present ReSOAR, a transferable framework that makes agentic robots responsive and adaptive. It reaches the robot only through a tool interface, so it is not tied to particular hardware, and it keeps the LLM out of the control loop wherever possible. A planner self-organizes each task once, at run time, as a semi-formal task graph: steps in natural language, joined by formal rules for when each starts and stops, with priorities and signals. While it runs, background reflexes driven by a fast decision model and an operating-system-style interrupt hierarchy halt, resume, preempt or redirect the robot directly in code, and the planner is consulted only when something needs its judgment. The same components make the robot adaptive: from a single sentence, optionally with one demonstration, the system composes a new reflex or task graph and has it running within seconds, without collecting data or training any model. We implement ReSOAR with Razmo, an articulated sensor head with color, depth, thermal and audio sensing and onboard compute that lets the robot look around without turning its body and can be mounted on different robots. With Razmo on a Unitree G1 humanoid, ReSOAR carries out open-ended tasks that need a newly acquired reflex, a search conditioned on object relationships, or an active search for a hidden object within a confined area.

---

## 5. Scaling Gain Estimator: Learning to Allocate Test-Time Compute Dynamically for Vision-Language-Action Models

**Authors:** Yangchenchen Jin, Yuning Han, Yudong Liu, ..., Hongxu Yin, Jingwei Sun
**arXiv:** [2612.02941](https://arxiv.org/abs/2612.02941)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Computer Vision and Pattern Recognition (cs.CV)

Test-time scaling (TTS) improves the performance of vision-language-action (VLA) models by sampling multiple candidate actions and selecting the best one at each action step. However, applying TTS at every step introduces substantial computational overhead from both candidate generation and selection, significantly increasing task completion time. We observe that the effectiveness of TTS varies substantially between action steps, and applying TTS at certain steps can even reduce task success rates. Motivated by this observation, we propose the Scaling Gain Estimator (SGE), which learns "when to scale" by predicting the expected improvement in task success from applying TTS at the current step. SGE is a lightweight linear model built on the frozen VLA policy's representations. It is trained using only binary success/failure feedback from TTS rollouts, requiring neither expert demonstrations nor state resets. By selectively allocating additional computation only to steps where TTS is predicted to be beneficial, SGE improves both task success rates and execution efficiency over full-time TTS. We evaluate SGE in both simulation and real-world environments over multiple VLA policies and TTS strategies. Code and demo videos are available on our project page: this https URL

---

## 6. DuAG: Dual-Path Hopfield Attention Guidance for Flow-Based Vision-Language-Action Policies

**Authors:** Kwanjoon Park, Kwanyoung Kim
**arXiv:** [2612.03855](https://arxiv.org/abs/2612.03855)
**Categories:** Machine Learning (cs.LG); Computer Vision and Pattern Recognition (cs.CV)

Flow-based Vision-Language-Action (VLA) policies generate actions with flow matching, yet their vanilla sampling remains sensitive to variations in instructions, robot states, and observations, often yielding suboptimal actions. Image generators faced the same limitation, which inference-time guidance has addressed, and recent guidance for VLA policies brings this remedy at the cost of additional policy evaluations. In image generation, attention-space guidance avoids this cost by regulating attention as modern Hopfield retrieval, either sparsifying text cross-attention or rebalancing the symmetric and skew-symmetric components of self-attention. However, each method regulates a single attention type, and whether such guidance benefits robot policies remains elusive. Interestingly, we find that VLA policies depart from the image-generation picture: text retrieval benefits from sharpening rather than sparsification, and the asymmetry of self-attention shifts around grasp and release events. Based on these findings, we propose DuAG, a training-free dual-path attention guidance grounded in modern Hopfield retrieval, which sharpens text retrieval in cross-attention and adapts asymmetric interactions in self-attention within a single policy evaluation. In extensive simulations on LIBERO-Plus and SimplerEnv, DuAG consistently improves the success of GR00T N1.7 across language, robot-state, and visual perturbations, and also improves MolmoAct2 on LIBERO-Plus and MolmoSpaces. DuAG further extends to text-to-image generation on SDXL, suggesting that the guidance generalizes across domains.

---

## 7. Language-Guided Vision-Token Selection for Communication-Efficient Split Inference of Vision-Language-Action Models

**Authors:** Takumi Majima, Takayuki Nishio
**arXiv:** [2612.03186](https://arxiv.org/abs/2612.03186)
**Categories:** Robotics (cs.RO); Machine Learning (cs.LG); Networking and Internet Architecture (cs.NI)

Vision-Language-Action (VLA) models are too large to run continuously on a mobile robot, which makes split inference attractive: the robot keeps the vision encoder and offloads the large language model (LLM) and action head to an edge server. In this split, the vision tokens produced on the robot must be transmitted at every inference, and this traffic hinders split inference. This paper addresses this problem by selecting, before transmission, only the vision tokens relevant to the language instruction the robot already holds, without additional training of the policy. The instruction names the object to manipulate and the target location, so the vision tokens needed for action generation are mainly those of the corresponding regions. We therefore propose a relevance score defined as the cosine similarity between each vision token and the language tokens in the query/key projection space of the first LLM layer, where the LLM relates the instruction to the vision tokens. To reduce the computational overhead of this scoring, only the first-layer head whose scores correlate most strongly with the language-to-vision attention is used, which reduces the robot-side projection cost to that of a single head. On the four LIBERO suites with OpenVLA-OFT, the method retains an average success rate of 79.9\% at 90\% token removal, where random selection succeeds in at most 0.4\% of the episodes. Combined with per-token PCA compression, it reduces the feature payload on LIBERO-Object by more than two orders of magnitude while keeping the success rate close to that without reduction.

---

## 8. Denoising-Time Heterogeneity in VLA Action Generation: A Controlled Study via Step-Wise Expert Aggregation

**Authors:** Baolong Gao, Yuhan Dong, Xudong Zhang, Yikai Wang
**arXiv:** [2612.03961](https://arxiv.org/abs/2612.03961)
**Categories:** Robotics (cs.RO)

Denoising-based Vision-Language-Action (VLA) policies are often parameterized by a single denoiser shared across denoising time. This paper provides controlled evidence that denoising-time assignment can be consequential in VLA action generation. We mix two full action experts at the velocity-field level with a fixed smooth schedule, enabling fixed-schedule interventions that keep expert capacity matched while changing when each expert is emphasized. The empirical evidence is organized as a matched chain in the studied settings: semantically distinct expert pairs test denoising-phase assignment through forward versus reversed schedules, while an anchor-free isomorphic-expert control tests schedule sensitivity without manually designed expert semantics. Experiments on LIBERO and CALVIN provide evidence of directionality under these matched interventions: aligned schedules can outperform their time-reversed counterparts under matched strength, suggesting that when each expert is emphasized can matter for action denoising. We complement these findings with a squared-error risk analysis showing that phase-wise sign changes in expert advantage imply a time-dependent optimal mixture, together with a schedule-weighted objective note explaining why copied experts can still functionally differentiate under non-constant schedules. These results provide theoretical guidance for future action-expert designs that exploit denoising-time structure.

---

## 9. Beyond Static Policies: Deployment-Time Intelligence Across the Execution Timeline of Vision-Language-Action Models

**Authors:** Xuan Dong, Tianhao Niu, Zhe Han, Qingfu Zhu, Wanxiang Che
**arXiv:** [2612.03897](https://arxiv.org/abs/2612.03897)
**Categories:** Robotics (cs.RO)

Vision-Language-Action (VLA) models map visual observations and language instructions into executable robot actions. Recent progress has mainly strengthened the underlying policy through larger models, broader data, stronger pretraining, and more expressive action representations. However, reliable closed-loop deployment depends not only on the learned observation-to-action mapping, but also on how the policy is invoked, guided, evaluated, and updated as observations and feedback unfold. Existing VLA surveys largely focus on policy construction and optimization, leaving deployment-time mechanisms without a unified treatment. We introduce deployment-time intelligence as a unified perspective and organize the literature into five families: (i) thinking, which expands explicit or implicit reasoning before action generation, (ii) inference steering and decoding, which steers representations, action distributions, or generation processes, (iii) verification, which selects, filters, or commits actions before execution, (iv) adaptation, which modifies behavior through scheduling, feedback, or online improvement, and (v) deployment-state reuse, which uses internal memory and external demonstrations, skills, and knowledge across steps or episodes. We further discuss future directions toward robust VLA harnesses and self-evolving VLA agents.

---

## 10. Where Should VLA Policies Take Over? Learning Capability Regions for Handoff State Selection

**Authors:** Xu Han, Ziyi Liu, Xin Liu, ..., Qichen Tan, Zhijun Li
**arXiv:** [2612.03777](https://arxiv.org/abs/2612.03777)
**Categories:** Robotics (cs.RO)

A motion controller may reach several poses near an object, but a frozen Vision-Language-Action (VLA) policy can grasp reliably from some and fail from others. We study how to select a handoff pose suited to the downstream policy's grasp capability. Controlled rollouts support task-conditioned capability regions. Grasp success varies across positions, with favorable outcomes extending to neighboring poses and persisting under additional policy seeds at selected locations. We train a capability scorer on grasp outcomes recorded after verified arrival. A cross-attention head combines frozen visual and language features with robot state and candidate pose commands, and learns from classification and pairwise ranking losses. The scorer ranks candidates before execution. The motion controller then approaches the highest-scoring pose and transfers control to the frozen VLA after verifying arrival. Across ten fixed LIBERO-Object swap scenes, capability-guided handoff achieves full-task success rates of 86.2%, 55.0%, and 37.0% with $\pi_{0.5}$, OpenVLA-OFT, and GR00T N1.7, respectively, exceeding fixed-center handoff and pure VLA execution. Relative to historical best fixed points, it achieves higher grasp success with small differences in full-task performance, consistent with its grasp-supervised objective. The scorer also ranks and selects useful handoff positions across new scene initializations, including previously unlabeled positions.

---

## 11. Noise-Space Safety Corrector for Vision-Language-Action Models

**Authors:** Dohyun Kim, Kyungyoon Jung, Hyeongyu Kang, ..., Woocheol Shin, Jinkyoo Park
**arXiv:** [2612.03665](https://arxiv.org/abs/2612.03665)
**Categories:** Robotics (cs.RO)

Vision-Language-Action (VLA) models have demonstrated strong generalization capabilities across diverse robotic manipulation tasks. However, physical deployment of these models requires satisfying safety constraints while retaining task performance. Existing approaches enforce safety by correcting actions during sampling or projecting them after generation. Although these approaches produce safe actions, they either ignore chunk level dependencies within action sequences or push actions away from the learned behavior of the pretrained policy, thereby degrading task performance. To address these limitations, we propose Noise Safe Corrector (NSC), a test-time safety filter that corrects the noise of a pretrained VLA policy. As the transformation from the noise to the action chunk is deterministic, we can optimize the noise to enforce safety constraints while taking chunk level dependencies into account and staying close to the learned behavior of the policy. To enforce safety constraints, we use a control barrier function (CBF) formulated in noise space and iteratively solve a quadratic program (QP), which has a closed-form solution. We further prove that NSC obtains a safe action chunk within a finite number of iterations under mild assumptions. Experiments across three simulation environments and real-world robotic tasks show that NSC outperforms baselines in terms of task success rate while satisfying safety constraints.

---

## 12. LongContextVLA: Scaling Robot Memory to Hundreds of Images via Reasoning

**Authors:** Ji Woong Kim, Ke Wang, Ajay Sridhar, ..., Marcel Torne, Chelsea Finn
**arXiv:** [2612.03534](https://arxiv.org/abs/2612.03534)
**Categories:** Robotics (cs.RO)

Many robot tasks require long-horizon memory, yet most vision-language-action (VLA) models condition only on current observations or a small set of past frames. We present LongContextVLA, a VLA model that reasons over hundreds of past images while maintaining real-time inference speed. Built on Qwen3.5-4B, LongContextVLA combines dense visual history with reasoning supervision that explicitly teaches the policy to interpret past events before generating actions. To reduce inference latency, we reuse cached visual features and model states, decode reasoning in parallel, and predict action tokens in groups. In real-robot shell-game and drawer put-away tasks, LongContextVLA generalizes to unseen shuffle sequences and drawer configurations, achieving an average success rate of 74.4%, compared with 44.4% for the strongest competing baseline. Ablation experiments show a 23.3-percentage-point improvement over training with subtask supervision alone. Separate latency evaluations measure inference times of 381 ms at 258k visual tokens (3.6k images) and 824 ms at one million tokens (13.9k images) on a single H100 GPU. Finally, we show that the memory context can support visual prompting, allowing the robot to infer sorting rules directly from human demonstration videos. Together, our results show that VLAs can reason over long, dense visual histories while maintaining real-time inference speed. Our project website is here: this https URL

---

## 13. AeroChrono: A Geometry-Guided Temporal Vision-Language-Action Model for Fine-Grained UAV Flight

**Authors:** Kaibo Yang, Enze Zhu, Xuyang Li, ..., Lei Wang, Zhan Chen
**arXiv:** [2612.03337](https://arxiv.org/abs/2612.03337)
**Categories:** Robotics (cs.RO)

Language-guided fine-grained UAV flight requires translating short instructions and egocentric observations into continuous, precise low-level flight actions. Vision-language-action (VLA) models offer an end-to-end framework by jointly modeling visual observations, language instructions, and control actions. Although each instruction typically describes a compact maneuver, its execution unfolds over time and across changing viewpoints, requiring the policy to jointly model temporal evolution and the cross-view geometry linking observations to the current scene.
To this end, we propose AeroChrono, a temporal VLA model for language-guided fine-grained UAV flight. AeroChrono combines geometry-conditioned visual history with short-horizon future-motion supervision to capture temporal information during continuous flight. Specifically, it expresses historical viewing geometry in the current heading-aligned local frame and retrieves decision-relevant history under a fixed visual-token budget. It further derives multi-horizon displacement and relative-yaw targets from future poses in demonstration trajectories to learn short-term motion trends. The future-motion head is used only during training, while cached historical visual features enable efficient online control at deployment without additional manual annotations. Experimental results demonstrate that AeroChrono achieves a 7.69% higher success rate (SR) and a 7.67% higher normalized Dynamic Time Warping (nDTW) than state-of-the-art baselines. Real-world flights further demonstrate AeroChrono's capability for online closed-loop control.

---

## 14. Beyond Text Coordinates: A Dorsal Pathway for Vision-Language-Action Models

**Authors:** Xiwen Chen, Zelin Li, Zhiruo Zhou, ..., Xiaojun Zhu, Houde Liu
**arXiv:** [2612.03325](https://arxiv.org/abs/2612.03325)
**Categories:** Robotics (cs.RO)

Physical AI needs models that turn language into precise physical action. Yet embodied vision-language models and vision-language-action (VLA) models often express spatial grounding as autoregressive text coordinates, which must be generated number by number and parsed back into pixels, or as opaque action tokens, which hide the spatial rationale from inspection. We present a vision-language-action model built around a dorsal pathway that reads geometry directly from the hidden states of a frozen embodied vision-language backbone, which keeps the ventral role of recognizing and reasoning. Lightweight typed heads emit normalized points, object-functional grounding (OFG) heatmaps, and visual trace grounding (VTG) waypoints, and a flow-matching action expert conditioned on them produces robot actions. The expert receives no text, so language reaches control only as geometry, and every instruction-dependent decision must pass through an inspectable spatial interface. Removing the typed tokens at test time cuts success by 25.0-44.1 points across the three benchmarks, and an expert trained without them falls from 80.8% to 9.0% on LIBERO-Goal. Under official evaluation protocols, our model achieves SOTA performance on SimplerEnv WidowX (78.1%) among the compared systems, without reinforcement learning or test-time search, and reaches 73.9% on Google Robot and 86.3% on LIBERO; the typed readouts are 6.68-6.90$\times$ faster than text-coordinate decoding. On a physical pick-place task, our model surpasses a $\pi_{0.5}$ policy trained separately with the same method and data, 80.7% vs. 52.7%. These results establish a dorsal pathway of typed spatial tokens as an efficient, inspectable bridge from language reasoning to physical action.

---

## 15. RCVA: Reality-Consistent Visual Augmentation for Trajectory-Compatible Task Transfer and Instruction Grounding in VLA Models

**Authors:** Shijie Zhou, Zhuoxin Liu, Bin Zhu, Jingjing Chen, Yu-Gang Jiang
**arXiv:** [2612.03293](https://arxiv.org/abs/2612.03293)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) models have achieved strong performance in robotic manipulation, yet adapting them to new tasks remains constrained by costly real-world demonstrations. We introduce trajectory-compatible instruction generalization, leveraging knowledge-rich image editing foundation models to transform observations and instructions for target tasks while preserving action trajectories. However, directly applying such models suffers from physically inconsistent interactions and synthetic-to-camera appearance gaps, while VLA policies often struggle to ground instructions in unseen multi-object configurations with competing visual targets. We propose Reality-Consistent Visual Augmentation (RCVA), a unified framework that combines trajectory-preserving demonstration synthesis, physics- and domain-consistent observation refinement, and Decoupled Contrastive Instruction Grounding (DCIG) to generate realistic demonstrations and improve instruction grounding capability in cluttered scenes. Real-robot experiments show that RCVA transfers $\pi_0$, $\pi_{0.5}$, and OpenVLA-OFT from one source task to three novel object-conditioned tasks without real target-task demonstrations, achieving average single-object success rates above 70%. In cluttered triplet-object scenes, DCIG substantially improves target-object grounding and task completion for both $\pi_{0.5}$ and OpenVLA-OFT, raising success rates from 34.7%/16.7% to 87.5%/75.0% and discrimination accuracy from 50.0%/33.3% to 100%/88.9%, respectively.

---

## 16. AUC-CoT: Action-Uncertainty-Conditioned Chain-of-Thought Reasoning for Vision-Language-Action Models

**Authors:** Sehee Kweon, Wooyul Jung, Geunhee Kim, ..., Ali Pesaranghader, Alexander W. Olson
**arXiv:** [2612.03209](https://arxiv.org/abs/2612.03209)
**Categories:** Robotics (cs.RO)

Recent work has explored augmenting Vision-Language-Action (VLA) models with Chain-of-Thought (CoT) reasoning to improve robotic manipulation by generating intermediate deliberative representations prior to action prediction. While CoT can improve task performance, it also introduces significant inference overhead and may even degrade performance in simple or unambiguous situations where direct action prediction is sufficient. This raises a practical question for closed-loop robot control: When is reasoning necessary before acting? To address this, we propose Action-Uncertainty-Conditioned Chain-of-Thought (AUC-CoT), a training-free, inference-time framework for token-based VLA models that invokes CoT reasoning based on action uncertainty. A key challenge is measuring uncertainty over tokenized actions. Unlike language tokens, action tokens are discretized values of continuous motions, yet existing measures such as entropy treat them as unordered categories. We therefore propose Action-Uncertainty Metric, which incorporates distances between action bins to capture ambiguity between meaningfully different actions. CoT reasoning is triggered only when the resulting action-uncertainty score exceeds a threshold; otherwise, the model executes the action directly. Empirical results on four tasks of the LIBERO benchmark show that (i) AUC-CoT preserves or improves task success while reducing inference latency by more than 79%, and (ii) our Action-Uncertainty Metric identifies decision-critical moments more accurately than entropy.

---

## 17. InterTrojan: Interaction-Aware Backdoor Attacks on Multi-Agent Vision-Language-Action Systems

**Authors:** Haotian Zhou
**arXiv:** [2612.03110](https://arxiv.org/abs/2612.03110)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) models are moving from single-robot control to teams of embodied agents that share a workspace, observe one another, and coordinate over long horizons. This shift creates a new attack surface: a victim observes teammates whose articulated activities may serve as visual trigger conditions. Existing VLA backdoors focus on isolated agents and triggers inserted into their own observations. Extending them to teams is difficult because teammate motion is entangled with root trajectories, object state changes, and task progress. We present InterTrojan, a backdoor attack on multi-agent VLAs. We propose a family of novel and practical triggers. The peer-informed trigger uses a designated teammate behavior, while the task-conditioned trigger reveals a security risk associated with ordinary sub-tasks performed under legitimate task assignments. Our core mechanism, Articulation Binding, constructs matched counterfactual clips that control for root motion, object states, and camera motion, and selects poisoned demonstrations to promote selective activation toward designated teammate articulations. We study two payloads, Coordination Drift and Dependency Stall, which alter execution timing and delay dependent stages in collaborative tasks. Across five RoboFactory tasks with two to four agents, InterTrojan achieves a mean attack success rate of 87.6% and a mean clean task success rate of 79.4%, compared with 82.8% for the clean model. Attack success rates remain between 59.9% and 67.9% under the most effective defenses tested.

---

## 18. SageVLA-D0: A Dual-System Framework for High-Frequency Interaction-Aware Dexterous Manipulation

**Authors:** Yangkun Zhu, Yifan Zhu, Chengyu Lin, ..., Qiaojun Yu, Weinan Zhang
**arXiv:** [2612.02556](https://arxiv.org/abs/2612.02556)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

Generalist vision-language-action(VLA) policies can generate task-level plans, but dexterous manipulation requires adapting ongoing actions to changing contact conditions while preserving task intent. We present SageVLA-D0, an asynchronous dual-system framework that, to our knowledge, is the first VLA framework to couple a generalist task-level planner with a dedicated high-frequency interaction expert pretrained on paired end-effector pose-wrench data. We adopt a two-stage pretraining paradigm: System 1 learns coordinated arm-hand planning from human and robot trajectories with vision-language data, followed by pose-wrench pretraining of System 0 with System 1 frozen. System 0 learns to predict future end-effector poses from pose-wrench histories, with future wrench prediction as auxiliary supervision. Hybrid guidance, combining cached vision-language context and System 1's predicted arm trajectory, is shared across pretraining and deployment. At deployment, System 1 plans at 10Hz, while System 0 refines arm motion at 40Hz using fresh physical feedback without repeated VLM inference. We further develop a reusable agentic skill that enables GPT to profile VLA inference, optimize code, and validate numerical equivalence and GPU latency. On an NVIDIA RTX 5090, it achieves 4.29x and 5.6x single-module inference speedups for System 1 and System 0. In simulation, standalone System 1 achieves 66.18% on DexJoCo, leading evaluated policies without tactile input, 53.79% on the 19-task DexVerse benchmark, leading compared methods, and 33.6% stable success on Bench2Dex. Across 6 real-world contact-rich dexterous manipulation tasks, the complete SageVLA-D0 system achieves 85.7% mean success, exceeding System 1 alone by 40.0%, $\pi_{0.5}$ by 32.38%, and ForceVLA by 52.38%.

---

## 19. VLA-ED: View-Level Asymmetric Environmental Change Detection via Adaptive Gaussian Splatting and Probabilistic Mask Learning

**Authors:** Teng Wang, Teng Yan, Zhenchao Qi, Beibei Du, Bingzhuo Zhong
**arXiv:** [2612.03148](https://arxiv.org/abs/2612.03148)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Multi-view environmental change detection is challenging because viewpoint variation introduces severe projection ambiguity and makes direct 2D comparison unreliable. Existing methods either depend on viewpoint-sensitive image differencing or model all scene changes jointly, which often entangles deletion and addition cues in 3D. We present VLA-ED(\textbf{V}iew-\textbf{L}evel \textbf{A}symmetric \textbf{E}nvironmental \textbf{D}etection), a 3D Gaussian Splatting based framework that formulates change detection as an asymmetric decomposition problem. The method first reconstructs a reference scene from before-state views, then learns deletion masks on the anchored reference representation, and finally reconstructs residual additions from after-state observations. To enable multi-view consistent change localization, we attach learnable mask parameters to 3D Gaussians and optimize them with camera-specific objectives that separate reconstruction-preserving supervision from change-seeking supervision. We further use conservative dual-cue pruning to suppress unreliable changed primitives. Experiments on PASLCD show that VLA-ED improves average mIoU under the adopted scene-level evaluation protocol while maintaining competitive F1, with particularly clear benefits in scenes with larger viewpoint shifts. These results indicate that asymmetric 3D decomposition is a useful direction for pose-agnostic environmental change detection.

---

## 20. When Vision Falters: Vision-Language-Action Control for Indoor UAVs

**Authors:** Zhouyi Zheng, Yaoyang Xu, Hongde Shen, ..., Bi Yuanjie, Yong-Sheng Huang
**arXiv:** [2612.03092](https://arxiv.org/abs/2612.03092)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

In indoor applications such as inspection and search, unmanned aerial vehicles (UAVs) need to execute precise flight maneuvers following language instructions. However, visual degradation can weaken spatial and motion cues in observations, affecting the instruction-following accuracy and trajectory quality of vision-language-action (VLA) models. To mitigate this issue, we draw on cross-frame relationships in visual sequences and introduce the prediction of future correspondence distributions as an auxiliary task for action learning. Our method represents similarities between local features across frames as correspondence distributions, preserving relative similarity information among multiple candidate matches within each neighborhood. The auxiliary prediction objective is jointly optimized with the action prediction objective. We evaluate the method on IndoorUAV-VLA under different types and severity levels of visual degradation. The experimental results show the method's potential for improving indoor UAV control under degraded visual conditions.

---

## 21. SafeRoute-MoE: Safety-Criticality-Aware Deterministic Routing for Real-Time Driving Vision-Language-Action Models

**Authors:** Zikun Guo, Chongchong Song, Minglan Chen, Jinyou Zhai, Rongjin Zou
**arXiv:** [2612.03080](https://arxiv.org/abs/2612.03080)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Driving vision-language-action (VLA) models increasingly adopt Mixture-of-Experts (MoE) routing to balance representation capacity and computational cost across diverse driving maneuvers. However, real-world driving safety depends on rare sudden hazards near physical braking deadlines, where routine cruising logs dominate router training. Empirical diagnosis on the sudden-hazard benchmark shows that semantic MoE routers misroute 77.6% to 85.3% of sudden hazards to non-emergency experts across compute tiers. Even spatially attentive semantic routers misroute 50.2% to 60.1% of hazards. On Tier M, misrouted hazards suffer more than double the collision rate of correctly routed hazards (26.00% vs. 11.79%). This paper introduces a dual-channel deterministic routing head for real-time driving VLAs across multiple compute budgets. The method decouples a multi-query spatial-attention criticality gate from semantic skill routing and deterministically overrides the skill router to activate an isolated safety expert. Post-hoc validation temperature scaling further calibrates criticality probabilities in float64 precision across shallow and deep backbone exits. We evaluate the method over nine real-time settings (Tiers S through L) across Qwen-Drive, AutoVLA, and Impromptu-VLA. It ranks first in Col@2%FB on seven real-time settings and ranks first in hazard-versus-control AUC on 9 of 12 total tier settings. It lowers collision rates by up to 8.82 percentage points on Impromptu-VLA Tier L and 7.55 percentage points on AutoVLA Tier M. Out of 72 pairwise comparisons on Col@2%FB, 48 achieve Holm-corrected significance (p < 0.05). The routing head adds 1.44 to 1.51 ms latency on routine frames and 0.66 ms on emergency overrides. It also preserves normal-driving trajectory accuracy and generalizes under physical occlusion and fog.

---
