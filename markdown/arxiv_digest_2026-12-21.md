# arXiv Daily Digest — 2026-12-21

**Mode:** direct
**Categories:** cs.AI, cs.LG, cs.RO, cs.CV
**Keywords:** VLA, RSI, RUA, agentic robot, self-improving robot, self-evolving robot, robot harness
**Papers found:** 18

---

## 1. AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning

**Authors:** Rui Li, Zexin He, Chengkai Jin, Zhi Hou, Xingang Pan
**arXiv:** [2612.31345](https://arxiv.org/abs/2612.31345)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

While proprietary vision-language models (VLMs) have demonstrated remarkable performance in robot manipulation, the recipe for training a corresponding open-source robot-use agent remains an open question. To this end, we present AuroRUA, a robot-use agent trained with a proper harness and an effective self-training scheme. We design a harness comprising a complementary toolset, offering alternative perception and execution solutions in challenging tasks while remaining simple to learn. We further propose reflective fine-tuning (ReF$^2$T), a reflection-guided self-training method that improves the agent by learning from its own mistake-recovery trajectories. Unlike unguided self-exploration from the beginning of a task, ReF$^2$T guides the agent on both where to explore, by resuming exploration from the turn at the root of the failure, and how to explore, by leveraging reflections from an audit agent to discover more promising solutions. This enables more effective and targeted learning from failures. Trained with LIBERO assets in pure simulation with a single Franka arm, AuroRUA generalizes effectively to real-world unseen objects and tasks, using previously unseen AgileX Piper single-arm and bimanual setups. Quantitatively, AuroRUA achieves an 80.9% success rate on all four suites of LIBERO-PRO, with better generalization on ManiSkill3 than prior methods. Additionally, AuroRUA executes 5-50$\times$ faster than prior methods with extensive reasoning.

---

## 2. Executable but Not Composable: Diagnosing Compositional Generalization Failures in Vision-Language-Action Models

**Authors:** Zhaoyang Shi, Xin Zhou, Xinzhu Dong, ..., Pengbo Wang, Weiran Xu
**arXiv:** [2612.30380](https://arxiv.org/abs/2612.30380)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Computer Vision and Pattern Recognition (cs.CV); Machine Learning (cs.LG)

Vision-language-action (VLA) models have shown strong performance across a wide range of robotic manipulation tasks. As they are extended to more complex tasks, a natural requirement is compositional generalization, the ability to execute novel combinations of learned skills. However, current VLAs often fail at such recombination, and the reasons for this failure remain poorly understood. In this work, we study compositional generalization in VLAs through four progressively stricter levels, from executing low-level skills (e.g., moving the end-effector or closing the gripper) to following unseen multi-step plans composed of learned skills. We find that fine-tuned VLAs often rely on visual shortcuts rather than follow instructions, even for a single low-level skill. Skills that succeed individually remain fragile when chained, and following multi-step plans requires training on them. Most notably, even with such training, policies almost completely fail to recombine learned skills into an unseen task, although every constituent skill remains executable in isolation. Our analysis traces these failures to three factors: late termination of completed skills, early activation of upcoming skills, and limited coverage of skill combinations in pretraining. Targeting these factors, we highlight the value of compositional coverage in pretraining and show that supervision at skill boundaries and hierarchical execution substantially alleviate such failures, pointing to concrete directions for building compositional VLAs.

---

## 3. R$^2$-VLA: From Post-training to Representation Repair for Driving VLAs

**Authors:** Tian Zhang, Jiachun Shi, Hongrui Ye, ..., Rui Huang, Tao Chen
**arXiv:** [2612.30211](https://arxiv.org/abs/2612.30211)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Artificial Intelligence (cs.AI); Machine Learning (cs.LG)

Vision-Language-Action (VLA) models have emerged as a promising paradigm in trajectory planning for end-to-end autonomous driving, with post-training playing a key role in correcting planning failures. However, its effectiveness is constrained by substantial computational overhead and the high cost of collecting additional long-tail failure data. To address these challenges, we propose R$^2$-VLA, the first framework for efficient trajectory optimization through Representation Repair on intermediate VLA features. It leverages failure cases solely from existing training data while keeping the vision-language model (VLM) and action head completely frozen. Specifically, we first develop a Contrastive Repair Consolidation (CRC) module to construct a bank of repair operators that capture shared patterns across scenes. These operators are derived from feature shifts obtained by contrasting the base VLA's failed trajectory predictions with corresponding ground-truth trajectories, using solely the existing training set. We then introduce Repair-Preview Routing (RPR), a lightweight routing network that selects an appropriate repair operator based on scene observations and trajectory previews. The selected operator is applied to the VLM representation, which is subsequently fed into the action head to generate the final trajectory. Extensive experiments on NAVSIM demonstrate that R$^2$-VLA boosts PDMS from 90.48 to 92.76 and ePDMS from 86.30 to 91.04, achieving an average gain of 47.9 points across 1,251 failure scenarios without fine-tuning either the VLM or the action head.

---

## 4. EventVLA: Where Actions Meet the World

**Authors:** Dian Zhou, Yipeng Tang
**arXiv:** [2612.29910](https://arxiv.org/abs/2612.29910)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Continuous vision-language-action (VLA) policies have scaled imitation learning to large manipulation datasets, yet training them solely on short-horizon action chunks spends most supervision on repetitive free-space transit rather than physical contact. In practice, a manipulation episode is organized around a small sequence of discrete spatial interactions: reaching a 3D point and closing or opening the gripper to grasp, place, insert, or fasten, while intermediate frames simply connect one endpoint to the next. We introduce EventVLA, which brings these gripper transitions directly into continuous VLA training as auxiliary spatial targets. For each arm independently, EventVLA identifies the next demonstrated gripper event and trains a lightweight head (528k parameters, 0.023% of the policy, zero added prefix tokens) to predict its world-frame 3D tool-center-point (TCP) position from the shared multimodal prefix. The flow-matching action expert is left unchanged, and the auxiliary branch is removed at inference for zero deployment overhead. Across 14 controlled configurations on 9 RoboDojo bimanual task categories (approximately 18,900 primary rollouts), EventVLA (G-next-mask) reaches 31.73 macro task score and 23.47% binary success rate (32.34 and 23.77% on an independent re-evaluation). It outperforms unmodified $\pi_{0.5}$ (29.44 / 22.52%) in 7 of 9 categories and fixed-offset $t+50$ TCP supervision (29.99 / 22.01%) in 7 of 9 categories, while an event-aligned dense DINOv2 baseline drops to 19.54 under the tested setup. Full-dataset analyses of the detected gripper events show why three target-selection choices matter: searching past the 50-step action horizon, masking post-interaction tails, and anchoring events at settling endpoints rather than motion onsets.

---

## 5. Virtual life from first principles and recursive self-improvement: eight virtual organs as case studies

**Authors:** Wei Wu
**arXiv:** [2612.29735](https://arxiv.org/abs/2612.29735)
**Categories:** Quantitative Methods (q-bio.QM); Artificial Intelligence (cs.AI)

We build eight virtual organs and tissues - cardiomyocyte, hepatocyte, tumour-immune co-culture, gut epithelium, alveolar niche, pancreatic beta-cell, oocyte spindle and neural stem cell - each from a first-principles physical law and each improved by 120 generations of verifier-gated recursive self-improvement (RSI). First principles set the hypothesis space: from charge balance, mass balance, kill/birth flux, paracellular conductance, loop gain, stimulus-secretion coupling, spindle mechanics and gene-regulatory priming we derive dimensionless groups, ratios and thresholds and hand them to the search as candidate interaction genes. RSI acts on a structured twin whose genome is a weight vector plus binary architecture genes: a 5-fold cross-validated verifier on the train+development pool scores every proposal, a verifier-guided sweep tests all inactive candidates each generation, a residual scan proposes terms from fitting residuals, and a held-out paired-bootstrap gate with permutation and leakage probes decides whether an improvement counts. Across 20,000 simulated scenarios and 811 candidate genes (218 from first principles), the eight runs accept 50 gene additions, log 18 milestones and move mean held-out R^2 from 0.726 to 0.806 (0.618-0.953); all eight organs reach Tier A (permutation false-pass rate 0.0, leakage probe clear). The sweep and residual scan add most of the gain in generations 2-7; later generations refine or swap terms while cross-validated and held-out scores track closely (r = 0.996). We read every kept gene back in the language of the law it came from, and trace how fixing a sign-projection bug and moving the verifier inside the loop took the project from two Tier-B organs to eight Tier-A organs. Simulators, logs, results and live dashboard: this https URL

---

## 6. Learning Dynamics for Feedback-Aware Recursive Self-Improvement

**Authors:** Xinrui Chen, Feihu Che, Ou Wu, Yi Du
**arXiv:** [2612.30693](https://arxiv.org/abs/2612.30693)
**Categories:** Machine Learning (cs.LG)

Language models can improve by repeatedly generating and learning from verified solutions. In this parameter-level recursive self-improvement (RSI) loop, each updated learner generates the next round's supervision. Budgeted update selection must account for feedback between learners and their material: immediate or shared material evaluation can miss it, while exhaustive evaluation duplicates training. We introduce PRELUDE, which uses learning dynamics to propagate learner and material effects along one shared reference continuation, predict future performance, and continue at most one alternative. We prove first-order ranking reversals with entirely correct solutions and derive error bounds certifying optimal selection in an explicit softmax self-training family. A cost criterion characterizes savings over exhaustive evaluation. At matched total compute budgets across seven mathematical reasoning benchmarks on Qwen3-4B-Base and OLMo-3-7B-Base, PRELUDE-RFT improves cumulative accuracy gain ($\sum\Delta$) over Iterative RFT by $28.37$ and $21.98$ percentage points, while PRELUDE-GRPO improves $\sum\Delta$ over GRPO by $34.99$ and $31.28$ percentage points.

---

## 7. One Advantage, Many Denoising Steps: Credit Assignment in Flow-VLA Reinforcement Learning

**Authors:** Lang Qin, Jingwen Li, Xiang Wang, ..., Xiaowen Dong, Qinghai Guo
**arXiv:** [2612.30083](https://arxiv.org/abs/2612.30083)
**Categories:** Machine Learning (cs.LG); Robotics (cs.RO)

Flow-based vision-language-action (VLA) policies generate each action chunk through several stochastic denoising steps, but reinforcement learning returns only one advantage per chunk. We study how to assign that advantage to the steps with Denoising-Aware Policy Credit (DAPC), in two variants. DAPC-Static applies a fixed schedule over the steps. DAPC-Learned derives credit from a critic on partially denoised actions, trained with a Bellman target along the denoising chain, an anchor and a monotone refinement term. We show that learned credit decomposes exactly into an analytic schedule plus two corrections, and that joint normalization lets even fixed weights change the sign of normalized credit. On $\pi_0$/LIBERO, Static outperforms single-step PPO with matched data arrival on Goal and Spatial, and leads it at all eight main checkpoints in each of two training runs. Learned stays at 98.2-99.0% over the last 100 updates on Object, where Static falls to 77.8%, and finishes best on LIBERO-Long (82.2% versus 74.6%). An Analytic ablation that keeps Learned's analytic schedule and drops its critic leads Learned on Goal and keeps most of its stability on Object (95.6% at update 400). Neither variant wins everywhere: a fixed schedule is already a strong baseline, and the benefit of learned corrections depends on the task and the budget.

---

## 8. SOCR: Applying CPU and Cluster Scheduling Strategies to Recursive Self-Improvement Workflow

**Authors:** Yanyu Ren, Xizheng Wang, Li Chen, ..., Zihan Yan, Rui Yan
**arXiv:** [2612.30126](https://arxiv.org/abs/2612.30126)
**Categories:** Distributed, Parallel, and Cluster Computing (cs.DC); Machine Learning (cs.LG)

Recursive self-improvement (RSI) agents improve models and harnesses through repeated rounds of serving, sampling, grading, training, and evaluation. Each round mixes CPU-bound and GPU-bound phases and reuses serving engines across iterations; on shared clusters, multiple agents compete for the same devices. We observe that many resulting scheduling problems echo classic CPU and cluster scheduling: critical-path priority, fair sharing, cache retention, and speculative execution. This report argues that these strategies apply to RSI workflows once an agent's plan is exposed to the scheduler as a graph of fine-grained steps, which we call $\mu$Tasks, without restricting how the agent plans or revises its workflow. We build a small demo, SOCR, that applies a few scheduling heuristics to this graph: it favors steps that unlock long chains, leases devices per phase, and tries to keep reusable engine state available. In a small discrete-event simulation of four training tenants on one eight-GPU node, SOCR reduces makespan by 9.7\% (1.11$\times$ speedup) and worst-tenant slowdown by 9.7\% relative to a first-ready baseline with the same phase leases and engine caching.

---

## 9. From Episodic to Continual Robot-Use Agents for Long-Horizon Mobile Manipulation

**Authors:** Chenxin Ma, Xin Liu, Hao Jing, ..., Zeyu Zhang, Ziyuan Jiao
**arXiv:** [2612.31068](https://arxiv.org/abs/2612.31068)
**Categories:** Robotics (cs.RO)

General-purpose robot-use agents (RUAs) offer a flexible way to perform mobile manipulation by composing perception and control skills through tool interfaces without task-specific pipelines. However, conventional RUAs remain episodic: turn-based, request-response interaction decouples agent reasoning from continuous perception, asynchronous execution, and persistent physical state. When sequential mobile manipulation tasks arrive online without prior knowledge of future goals, this mismatch causes excessive decision overhead, redundant physical travel, and cross-task failures. To move from episodic to continual RUAs without changing the model or robot executor, we identify complementary roles of interaction continuity and persistent experience reuse in reducing agent-side overhead and improving physical execution efficiency. We realize both through a persistent agent-robot runtime that couples shared spatial access, agent-directed proactive coordination, and evidence-backed memory over a common world state. Across three scenes with eight sequentially issued tasks each, our runtime raises completion from 91.7% to 99.2% while cutting responses by 62.3%, tokens by 77.9%, and travel by 27.5% over conventional tool use. Under fresh-session resets, our memory backend reaches 95.0% completion (vs. 85.0% and 87.5% with adapted 3D-Mem and DovSG backends) while cutting travel by 25.3%-25.8% and tokens by 27.2%-36.1%, and shows initial transfer to multi-target lifelong navigation on HabitatGS.

---

## 10. Flow-GRO: A Conditioned-Source Action Head for Flow-Matching Vision-Language-Action Models

**Authors:** Bofang Jia, Kai Tang, Yingqi Zheng, ..., Yuquan Xue, Ziwei Wang
**arXiv:** [2612.30686](https://arxiv.org/abs/2612.30686)
**Categories:** Robotics (cs.RO)

Flow-based Vision-Language-Action (VLA) policies generate robot actions through a source-to-action process under multimodal conditioning, with the source distribution determining the initial states of generation. Although conditioned-source methods replace a fixed Gaussian with a context-dependent distribution, standard imitation supervises each source-to-action path independently and does not explicitly compare candidate starts under the same generation process. We therefore introduce Flow-GRO, a conditioned-source action head that separates source prediction from action conditioning and compares candidate starts through their terminal actions. Linear path-state matching jointly trains the conditional source distribution and the source-to-action process, while Group-Relative Optimization (GRO) forms paired candidates around the predicted source mean and converts their relative terminal-action errors into group-relative weights for a source-mean update. Action Positional Embedding (APOS) and Action Self-Attention (ASA) support action modeling, while Attention Memory provides recent history only through the action condition. Candidate groups are used only during training, whereas inference follows a single deterministic source-to-action path. We evaluate our model on both simulation benchmarks and real-world scenarios, where it shows significant promise in long-horizon manipulation, training efficiency, and multi-task deployment on real robots.

---

## 11. ReCo: Reactivating and Consolidating Skill Engrams for Continual Vision-Language-Action Learning

**Authors:** Xinyuan Yuan, Yangbo Feng, Wandong Zhang, ..., Zhao Chen, Yukun Zuo
**arXiv:** [2612.30528](https://arxiv.org/abs/2612.30528)
**Categories:** Robotics (cs.RO)

A robot that learns continually should not only keep its skills but become a better learner with each one. We study this cumulative skill acquisition in continual vision-language-action (VLA) learning, with a few demonstrations per skill and no stored data. Modular learners avoid forgetting by freezing each skill in an adapter, but treat adapters as indivisible: new adapters trained from scratch ignore past knowledge, and mixing the fixed outputs of old ones neither adapts them nor bounds model size. We argue that knowledge should instead be reused at the level of hidden units, as the brain recalls a sparse engram and consolidates it with new experience. Our ReCo (Reactivation and Consolidation) realizes this with Sparse Engram Reactivation (SER), which selects a fixed budget of past and new units through gates that relax sparse subset selection and folds them exactly into a standard adapter, and Fidelity-Aware Consolidation (FAC), which trains them jointly and distills the unfolded model when folding raises the held-out loss. On LIBERO-Long, -Goal, and -Spatial, ReCo attains the highest AUC of all compared methods with near-zero forgetting, surpassing methods that replay past data (mean AUC 84.5 versus at most 71.4): a frozen skill bank can make a policy learn new skills better, not only keep old ones.

---

## 12. CrossMemVLA: Anchor-Event Memory Coupling for Vision-Language-Action Models

**Authors:** Wei Chai, Jiahao Zhu, Hongqing Liu, ..., Xuetao Xing, Huaxia Xia
**arXiv:** [2612.30283](https://arxiv.org/abs/2612.30283)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

In long-horizon manipulation, task-relevant visual cues may disappear from view, while similar observations can correspond to different execution stages, requiring robots to recover historical visual evidence and infer task progress from past events. These two processes are interdependent: task progress determines which historical visual evidence is relevant, while that visual evidence, in turn, helps resolve ambiguities in progress inference. Jointly addressing visual evidence retrieval and task progress estimation under a limited memory budget therefore poses a key challenge. To address this challenge, we introduce CrossMemVLA, a sparse predictive memory framework that augments pretrained vision-language-action (VLA) models through anchor-event memory coupling. Visual anchor memory jointly learns keyframe selection and compact visual encoding, storing local candidate features paired with summaries of their source frames. Semantic event memory represents execution history as phase-status records and combines this history with current observations to construct progress-aware queries. The coupling mechanism is bidirectional: progress-aware queries guide dynamic selection of relevant local features within stored anchors, while selected visual evidence is fused with event history for current event recognition and multi-horizon future event prediction. Shared visual evidence and event prediction distributions jointly condition VLA action generation through bounded-length prefixes. Across 17 tasks in RMBench and RoboTwin-MeM, CrossMemVLA achieves mean success rates of 83.2% and 84.0%, respectively, outperforming the corresponding EventVLA configurations by 15.4 and 8.8 percentage points. On three real-robot tasks, CrossMemVLA achieves 70.7% mean success, compared with 1.3% for $\pi_{0.5}$ and 44.0% for EventVLA on the same bimanual platform.

---

## 13. AstraBrain-Agent: Real-Time Agentic Robotics for Concurrent Human Interaction and Standing Roles

**Authors:** Wei Wang, Xinchen Yu, Junchen Zhu, ..., Qing Luan, Li Yi
**arXiv:** [2612.30173](https://arxiv.org/abs/2612.30173)
**Categories:** Robotics (cs.RO); Human-Computer Interaction (cs.HC)

Agentic robotics pairs foundation models with structured runtime harnesses to plan, invoke skills, and recover from failures without task-specific retraining. Existing systems typically target single-episode, object-centric manipulation with fixed goals and allow execution to pause during deliberation. Robots with proactive standing roles in open spaces shared with people must operate continuously as people come and go. Such roles include engaging passersby, welcoming customers at storefronts, and guiding visitors. The environment continues to change while the robot deliberates, and people may interrupt or revise their requests during execution. The robot must maintain autonomy across successive interactions. We present AstraBrain-Agent, a real-time agentic robotics architecture with a fault-isolated, dual-rate runtime harness governed by five explicit invariants. System~1 handles live spoken interaction and safety stops, while System~2 manages the role asynchronously. The runtime combines bounded event-sourced memory, causal ownership of outputs to prevent stale decisions from taking effect, and declarative skills with enforced guardrails. Its design is independent of the skill executor and supports reuse across robot embodiments. It also allows for future extensions, including manipulation policies and gated self-improvement. We hold the foundation models fixed across comparisons to isolate the effects of the architecture. In extended on-robot runs, AstraBrain-Agent operates stably, with no observed increase in foreground interaction latency during concurrent reasoning. We also conduct controlled ablations of self-action provenance and task guidance. Finally, we present a reproducible evaluation protocol that keeps the environment active during deliberation and uses a minimal-pair benchmark for proactive social interaction.

---

## 14. RelVerify: Detecting VLA Execution Failures via Task-Critical Relational State Specifications

**Authors:** Hui Li, Xiaoming Wu, Yao Fu, ..., Xin Peng, Zhen Dong
**arXiv:** [2612.30140](https://arxiv.org/abs/2612.30140)
**Categories:** Robotics (cs.RO)

VLA models typically output low-level actions without explicitly representing task progress or subtask completion. This makes it difficult for an external monitor to identify how far the task has progressed and whether the execution has deviated from the instruction. Existing failure detectors primarily produce failure signals or verdicts based on holistic video assessments or learned policy-execution signals, without maintaining an explicit task-progress state throughout execution. Our key observation is that, despite variations in their execution trajectories, successful executions of the same task often share a common task-level progress structure reflected in object-relation changes. This structure can serve as an external reference for determining whether observed state transitions are consistent with the expected task progress. Based on this observation, we propose RelVerify. Given the instruction and initial object relations, RelVerify uses an LLM to construct a specification that describes the expected evolution of object relations throughout the task. A deterministic verifier then checks observed object-relation changes against this specification, maintains the feasible task-progress interpretations, and detects semantic deviations. On LIBERO-10, RelVerify achieves a 91.0% exact-match rate for completed-step-set tracking and 93.7% episode-level failure recall with no observed false positives. Real-robot experiments further support its applicability to physical manipulation tasks.

---

## 15. TacFRS: Plug-in Flow Reversal for High-Frequency Tactile Revision of VLA Models

**Authors:** Chaoyi Liu, Kaiyue Chen, Junlai Li, ..., Rui Chen, Jing Xu
**arXiv:** [2612.30045](https://arxiv.org/abs/2612.30045)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) models offer strong behavioral priors for robotic manipulation, but contact-rich tasks demand rapid feedback that infrequent visual policy updates cannot readily provide. We introduce Tactile Flow Reversal Steering (TacFRS), a lightweight framework that equips pretrained flow-based VLAs with high-frequency tactile action correction while keeping the base policy frozen. TacFRS uses finite-step flow reversal as an action encoding mechanism, mapping predicted action chunks into observation-conditioned structured noise. This representation connects a slow VLA to a fast tactile-conditioned decoder through an asymmetric encoding--decoding architecture. Using this representation, the latest tactile observations, and proprioception, the decoder revises each action between base-policy updates without requiring the VLA to learn a new latent action space. To preserve pretrained behavior while enabling contact-dependent adaptation, we introduce tactile-gated supervision that interpolates between base-policy actions and expert demonstrations according to tactile deviation from a contact-free reference, together with conditional flow matching and endpoint reconstruction objectives. Across four real-world single-arm and bimanual manipulation tasks, TacFRS improves every evaluated task for both backbones, increasing average success from 28.75% to 41.25% for SmolVLA and from 53.75% to 67.50% for $\pi_{0.5}$. Offline analyses further show that low tactile deviations leave base-policy actions nearly unchanged, whereas high deviations induce larger corrections that reduce ground-truth action error on average.

---

## 16. DexPrism: Decoupling Demonstration Futures into Latent Anticipation and Flow Correction for Dexterous VLAs

**Authors:** Zhibo Zhang, Dongming Han, Changhong He, ..., Huaxia Xia, Xuetao Xing
**arXiv:** [2612.29869](https://arxiv.org/abs/2612.29869)
**Categories:** Robotics (cs.RO)

Dexterous manipulation requires coordinating arm transport, wrist rotation, and finger articulation through contact, where minor pre-contact errors often cause grasp misses or stalls. Standard vision-language-action (VLA) policies trained with behavior cloning supervise only current actions from current observations, giving the policy no explicit signal about how motions unfold or how contact shifts the required action velocity. We present DexPrism, a training framework that decouples demonstration futures into two complementary supervision paths over a shared dexterity-adapted V-JEPA 2 latent space. First, action-conditioned future-latent alignment supervises training-only query tokens in the vision-language model (VLM) so that its causal features anticipate arm-hand dynamics. Second, multimodal privileged flow distillation evaluates the same flow policy with and without recorded future visual latents and physical object state, and trains a lightweight causal residual adapter to predict the resulting velocity correction. At deployment, all future queries, visual predictors, and privileged inputs are removed, leaving only the residual adapter on top of OpenPI $\pi_{0.5}$ with standard RGB, proprioception, and language inputs. Across 11 DexJoCo tasks, DexPrism raises rand-obj mean success from 52.0% to 62.6% (+10.6 pp), outperforming both single-path variants on 10 of 11 tasks while also improving full scene randomization (39.4%) and multi-task training (52.8%). Trained separately on two additional hands, DexPrism transfers across embodiments and simulators, raising DexJoCoX LinkerHand L20 success to 33.9% (+3.9 pp) and VTLA-Bench LinkerHand O6 placement in IsaacSim to 87.5% (+15.0 pp).

---

## 17. RoLT: Robot Learning with Text

**Authors:** Zhipeng Cai, Shugao Ma, Xitong Yang, ..., Robert Wang, Jakob Julian Engel
**arXiv:** [2612.30082](https://arxiv.org/abs/2612.30082)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Language models achieve impressive general intelligence leveraging universal text supervisions and large scale training. However, direct robot learning with text is still considered sub-optimal. State-of-the-art (SOTA) relies on vision language action models (VLAs) with extra architectures/losses not compatible with standard vision language model (VLM) training. This work rethinks the necessity of VLAs and proposes RoLT, a surprisingly simple and strong method for robot learning with text. We reveal two bottlenecks for text-based approaches: 1) Model task-irrelevant details with text hurts performance. 2) Consume single time-step inputs is sub-optimal. RoLT solves them by: 1) Predicting sparse Ramer-Douglas-Peucker actions. 2) Using 2 time-step visual inputs. With standard VLM training, RoLT achieves 99.1%, 88.9% and 61.0% success rates on LIBERO, RoboTwin 2.0 and RoboCasa-GR1, outperforming SOTA VLAs with similar or more training budgets. Leveraging standard LLM acceleration techniques and a simple plan-while-execute strategy, RoLT fully removes robot idle time, achieving max control rates (15-20 Hz) on all three benchmarks.

---

## 18. STAGE-WAM: Hierarchical Generative Replay for Continual Robot Learning with World Action Models

**Authors:** Youssef Ghallab, Asif Hanif, Shreya Shukla, ..., Fakhri Karray, Ivan Laptev
**arXiv:** [2612.29539](https://arxiv.org/abs/2612.29539)
**Categories:** Robotics (cs.RO)

Vision-language-action models can perform diverse manipulation tasks but tend to forget previously learned skills when learning new behaviors. World-action models can rehearse these skills by generating observations and actions, but prediction errors accumulate over full-episode rollouts, degrading replay and introducing errors in task learning. We introduce STAGE-WAM, a hierarchical generative replay method that exploits the local structure of policy and world-model training. Given a task instruction and a stage description, the model synthesizes an anchor comprising multi-view images and the robot's proprioceptive state. A frozen copy of the model generates short rollouts from these anchors, allowing replay to start at any task stage without first generating the preceding trajectory. Only task instructions and stage descriptions are retained from earlier tasks. The updated model trains on these rollouts alongside new demonstrations, prioritizing stages where its action predictions diverge most from those of the frozen model. Across all four LIBERO suites, STAGE-WAM reduces forgetting relative to full-episode replay under the same training budget while achieving comparable success on new tasks. Our experiments demonstrate a significant increase in success rates for previously learned tasks, from 8.9% to 70.4% on LIBERO-Long and from 71.8% to 93.6% on LIBERO-Object. Experiments with a Franka robot arm confirm the transfer of these results to real-world tasks. Code and models are available at this https URL.

---
