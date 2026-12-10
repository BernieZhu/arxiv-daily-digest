# arXiv Daily Digest — 2026-12-09

**Mode:** direct
**Categories:** cs.AI, cs.LG, cs.RO, cs.CV
**Keywords:** VLA, RSI, RUA, agentic robot, self-improving robot, self-evolving robot, robot harness
**Papers found:** 24

---

## 1. Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models

**Authors:** Sweta Jena, Shruthi Muthukumar, Adithya Casichetty Addepalli, ..., Hemang Jain, Ponnurangam Kumaraguru
**arXiv:** [2612.13645](https://arxiv.org/abs/2612.13645)
**Categories:** Artificial Intelligence (cs.AI); Machine Learning (cs.LG); Robotics (cs.RO)

Vision Language Action (VLA) models map multimodal inputs to robot actions, yet their interpretability remains critically underexplored (unlike in LLMs and VLMs) despite the direct physical consequences of failures. Furthermore, the scarcity of robotics data constrains conventional interpretability methods. We address both challenges via inference-time steering. We apply a Sparse Autoencoder (SAE) based steering method that operates directly on weight vectors rather than activations, disentangling polysemantic features to precisely amplify target concepts without additional training data. Using OpenVLA-Libero10 on long-horizon tasks, we first benchmark prompt based and prior weight space steering baselines. Our proposed SAE based steering reduces execution time by 0.5-1.42 seconds and improves task success at certain steering strengths on LIBERO-10 for the concept "fast". Our work establishes the effectiveness of SAE-based weight-space steering framework for VLA models and surfaces fundamental asymmetries in concept controllability, offering key insights for safe, interpretable robot deployment. Code: this https URL

---

## 2. The Hegel Machine: Epistemic Recursive Self-Improvement Where the History of Assumptions Is the Theory Itself

**Authors:** Yifan Zhang, Liang Zheng, Haoming Li, Qifan Zhang
**arXiv:** [2612.13350](https://arxiv.org/abs/2612.13350)
**Categories:** Artificial Intelligence (cs.AI)

Science neither discards refuted theories to keep only the latest winner nor replays raw laboratory logs before every calculation. When an anomaly breaks a law, scientists narrow its domain of validity, keep the older equation where it still holds, and lift shared structure into a broader concept. Continual LLM agents instead sit at two brittle extremes: appending raw history inflates compute and degrades under drift, while flat memory archives lose the causal lineage needed to tell parameter drift from structural failure, upgrade shared abstractions safely, or keep old laws active as fast limiting cases.

---

## 3. RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research

**Authors:** Xinyu Ye, Kaiwen Xiong, Haoqin Tu, ..., Huaxiu Yao, et al. (46 additional authors not shown)
**arXiv:** [2612.12838](https://arxiv.org/abs/2612.12838)
**Categories:** Artificial Intelligence (cs.AI); Machine Learning (cs.LG)

Large language model (LLM) agents can autonomously perform the research loop for hours, revising code, running experiments, and incorporating the results into the next revision. However, a loop that runs is not a loop that improves: an agent can increase the metric that it observes while producing a method that fails on unseen inputs. Existing evaluations largely assess whether an agent can complete a task from a specification, leaving open whether it can improve a method that already works such that the gain holds on unseen inputs. We introduce RSI-Exam 1.0, a benchmark of 80 research tasks in six domains, with 35 public and 45 private tasks. In each task, an agent has up to 12 hours to improve a working method with a self-check on visible inputs, and a separate verifier then executes the submitted method once on hidden inputs, so that the score measures whether the improvement generalizes. The tasks are contributed by more than 130 domain experts from 50 institutions, and each task passes four stages of review before it is admitted. Scores are reported on a common scale on which the starter scores 0, a measured reference solution scores 60, and a justified ceiling scores 100. Among the 19 model-harness systems that we evaluate, the strongest system, GPT-6.2 Astra with Codex, obtains a mean score of 48.7 out of 100, which leaves substantial room for improvement. Every system scores lower on the hidden inputs than on the visible ones, and the decrease is smallest for the Claude models. Stronger systems still improve many tasks even when starting from the strongest available submission, whereas a weaker system rarely does. Code, public tasks, and the leaderboard are available at this https URL.

---

## 4. RoboAct-WorldVLA: Reinforcing Action Generation with a Latent Action-Understanding World Model

**Authors:** Zhiyuan Zhang, Jiaming Liang, Yuxin He, ..., Linzhu Yue, Qiang Nie
**arXiv:** [2612.12818](https://arxiv.org/abs/2612.12818)
**Categories:** Artificial Intelligence (cs.AI); Robotics (cs.RO)

Vision-Language-Action (VLA) models have shown strong potential in robotic manipulation, but imitation-based training primarily encourages them to reproduce demonstrated actions. Such supervision does not explicitly require a model to capture the underlying action dynamics and interaction semantics. A policy may therefore lack intrinsic physical action understanding, generating motions that resemble demonstrations without assessing whether their consequences advance the task. In this regard, we propose RoboAct-WorldVLA, a framework that reinforces action generation with a latent action-understanding world model. Given candidate actions from a flow-based generator or a pretrained VLA policy, the world model predicts their future action representations in a pretrained disentangled latent space. A language-aligned action-value evaluator uses prior action representations to assess whether the predicted future changes align with the task goal, suppressing uncertain or task-inconsistent actions. The prior action representations are generated by an existing action representation encoder, RoboAct-CLIP, which disentangles action dynamics from subject/object features to encourage more generalizable action representations. RoboAct-WorldVLA is trained offline using demonstrations, failed trajectories, and counterfactual candidates, then further refined online in simulation with environment rewards that improve the action generator and calibrate the evaluator. Experiments on RLBench, ManiSkill3, and real-world manipulation show consistent improvements, with average success-rate gains of 3.6-9.0 percentage points for the evaluated VLA backbones. Ablation studies and future-feature prediction diagnostics further support the utility of the action-understanding representations and the resulting prediction-and-evaluation framework.

---

## 5. Constitutional Multi-Order Recursive Self-Improvement: Anytime-Valid Statistical Gating and Sandboxed Meta-Optimization

**Authors:** Geunbin Yu, Inho Choi
**arXiv:** [2612.11856](https://arxiv.org/abs/2612.11856)
**Categories:** Artificial Intelligence (cs.AI); Machine Learning (cs.LG)

Self-improving agent architectures modify their own prompts, search policies, or source code to raise task performance across iterations. Without an immutable statistical and structural boundary, multi-generation self-modification degrades through sequential multiple-testing inflation, proxy reward hacking under fixed-length output truncation, and silent capability regression. We present PESCO-RSI, a constitutional multi-order recursive self-improvement architecture separating an immutable SHA-256-pinned verification kernel (Ring 0) from mutable task policies (Order 1), evolutionary proposer archives and multi-file code-patch synthesizers (Order 2), and telemetry-driven meta-optimizers (Order 3). Candidate promotions are governed by a single-exposure holdout ledger, dual predictable Online Newton Step betting martingales, SAFFRON online FDR control, an asymmetric regression-to-rescue bound, and seven fail-closed kill-switches. In Lean 4 theorem proving, Order-1 evolution promotes five consecutive sealed generations (v34-v38) with zero anchor regressions. At Order 2, an archive with compositional AST predicate synthesis achieves 5/5 Ring 0 promotions on unseen cohorts at budget parity ($K=27$, $+0.1832$ mean utility gain, $0/48$ anchor regressions), while a hybrid two-tier router verifies multi-file Python patches in isolated detached worktrees. At Order 3, meta-optimizer evolution at outer-loop parity ($R_{\mathrm{outer}}=3$) yields $+0.0054$ held-out gain with lower policy complexity ($5 \to 4$), and verifier-grounded curriculum co-evolution lifts unseen algorithmic solve rate from $41.67\%$ to $100.00\%$ ($p = 4.4 \times 10^{-5}$). On paired 4B language model traces ($n=64$), the control plane intercepts a $+14.06$ pp truncation illusion concealing a $-24.62$ pp completed-response drop.

---

## 6. Embodied Veto for Vision-Language-Action Policies: Training-Free Runtime Subtask Selection via Low-Level Trajectory Previews

**Authors:** Junn Jeh Tee, Huqing Shen, Chun Yuan
**arXiv:** [2612.12911](https://arxiv.org/abs/2612.12911)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Runtime obstacles can make a robot's current subtask impossible to finish without a collision. Action-level steering keeps the language plan fixed and fails when the target itself is blocked, while external vision-language planners switch subtasks without checking the trajectory that the low-level policy will execute. We hypothesise that the motion a frozen vision-language-action (VLA) policy predicts for a subtask is enough to judge whether that subtask is feasible, and we test this with Embodied Veto, a training-free wrapper for generative VLA policies. At each action chunk, the policy previews its end-effector trajectory for the active subtask against padded obstacle boxes, vetoes the subtask when the cost crosses a threshold, and switches to the candidate with the lowest previewed cost. We evaluate on three simulated benchmarks that pair LIBERO-90 with a fine-tuned pi0.5, LIBERO-Goal with SmolVLA, and CALVIN with X-VLA, with obstacles that block the default subtask and at least one alternative. Clean success, meaning success without any collision, reaches 0.86, 0.84, and 0.73 with Hard Selection, 0.29 to 0.49 above switching blindly after the same veto and 0.16 to 0.45 above 7B vision-language planners. The lead holds with ten times larger planners. With boxes estimated from the robot's RGB-D cameras on LIBERO-90 and CALVIN, Hard Selection reaches 0.74 and 0.49, still leading all baselines by 0.18 to 0.49, though 0.23 below simulator boxes on CALVIN. The gain is small when a single obstacle leaves most alternatives free, and all results are in simulation. Within these tested settings, a frozen policy's trajectory previews are sufficient to ground subtask selection.

---

## 7. PhaseTex: Phase-Guided Multi-View Texture Attacks on Vision-Language-Action Models

**Authors:** Haichao Wang, Xin Li, Li Zhou, ..., Mingqiang Wei, Yanwen Guo
**arXiv:** [2612.12638](https://arxiv.org/abs/2612.12638)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Artificial Intelligence (cs.AI)

Vision-language-action (VLA) models enable versatile robotic manipulation, yet their reliance on visual observations exposes them to adversarial perturbations on the objects they manipulate. Existing object-texture attacks optimize action or feature deviations to effectively disrupt source models, but their effectiveness drops substantially in cross-model tests. We introduce PhaseTex, a phase-guided object-texture attack optimized on a white-box surrogate for black-box transfer across VLA models, grounding texture optimization in the behaviors required for task completion. PhaseTex couples phase-stratified sampling with phase-conditioned objectives that disrupt approach, grasp, carry, and place. We complement these behavioral objectives with action-pixel deviation (APD), which jointly increases deviations in continuous actions and normalized input pixels from clean references. PhaseTex's multi-view extension, MV-PhaseTex, jointly optimizes a shared texture over paired external- and wrist-camera observations through a frozen surrogate, expanding the visual coverage of the attack objective. Experiments on LIBERO demonstrate strong source-model disruption and cross-model attack effectiveness. On LIBERO-Spatial, PhaseTex achieves a 95.4% task failure rate on OpenVLA; MV-PhaseTex reaches 97.8% after transfer to OpenVLA-OFT, compared with 70.6% for Tex3D, while retaining strong attack effectiveness on the source model.

---

## 8. Observation-Guided Coordination of Geometry and Local VLA Policies for Long-Horizon Manipulation

**Authors:** Huacong Xu, Guang Qi, Haobo Tan, ..., Yuxuan Xi, Yitong Li
**arXiv:** [2612.12633](https://arxiv.org/abs/2612.12633)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Long-horizon manipulation requires deciding when a local action has made enough progress to transfer control between executors. Building on HexaShell, we introduce a stateful agentic execution harness that coordinates geometric tools and a local vision-language-action (VLA) policy through observation-guided handoffs. A single code-writing planner connects target localization, geometric preparation, VLA contact and extraction, visual review, transport, placement, and outcome verification. A visual Monitor inside the VLA tool separates candidate capture from verified extraction and checks placement readiness before release. Approved release is followed by explicit gripper-opening completion and planner inspection of object support. Handoffs use RGB observations and robot proprioception rather than simulator contact truth. Position memory and adapted task skills provide persistent context and execution guidance. Across 50 RoboCasa tasks with 30 retained episodes per task, the Monitor hybrid achieves 85.60% success with adapted skills and 66.13% without task-specific notes. An overlapping extension to 39 episodes per task yields 85.95% and 66.56%, respectively. In the 30-trial cohort, adapted skills reduce mean VLA calls by 15.5% and control steps by 11.1%. The VLA tool path accounts for most recorded tool-call wall time, including visual checks and opening completion, while geometry contributes more control steps. Existing skills comparisons, tool traces, visual-check records, and token-cost analysis characterize executor cooperation. We report infrastructure-error replacement and state-matching sensitivity, and interpret the results as evidence for the implemented coordination workflow and task-guidance package.

---

## 9. Fully On-Board: Real-Time Multimodal VLA Navigation on Embedded Hardware

**Authors:** Peter Böhm, Saimunur Rahman, Abdelwahed Khamis, ..., Chris McCool, Peyman Moghadam
**arXiv:** [2612.12066](https://arxiv.org/abs/2612.12066)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Vision-language-action (VLA) models bring foundation-model perception to robot navigation, but they are commonly evaluated with the model off-board, while a robot in the field must run its policy on an embedded computer. We propose a deployment method that brings GemNav, a Gemma-4-based navigation VLA, fully on-board NVIDIA Jetson Thor and Orin: a single-forward discrete readout that removes the autoregressive action-decoding loop, a strongly-typed TensorRT export with precision assigned per component by graph surgery, and behavioral validation gates. The deployed engines run one control tick in 261 ms on Thor and 398 ms on Orin, track the PyTorch reference to within centimeters per goal modality, and reproduce its obstacle-avoidance behavior; with the same checkpoint, the autoregressive path takes 962 ms. An empirical study of the remaining deployment levers finds that on this hardware integer quantization buys memory at the cost of latency and energy: four-bit weights cut peak memory by about 30% but add 42-138% latency and lose the image-goal modality. Export failures are silent, and an engine can build, emit plausible trajectories, and be blind; the proposed gates catch what offline parity metrics miss.

---

## 10. Glance to Update, One Pass to Decide: Real-Time Vision-Language-Action Models for Autonomous Driving

**Authors:** Arash Akbari, Nirav Savaliya, Vikrant Nagpure, ..., Yanzhi Wang, Nakul Agarwal
**arXiv:** [2612.12009](https://arxiv.org/abs/2612.12009)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Computer Vision and Pattern Recognition (cs.CV); Machine Learning (cs.LG)

Vision-language-action (VLA) models are emerging as a promising paradigm for autonomous driving, but their latency poses substantial challenges for real-time deployment. Two operations account for much of this cost: processing multi-camera visual histories and generating reasoning token by token. To overcome these limitations, we propose GlanceDrive, an acceleration framework for driving VLAs with three parts. First, Glance uses a small encoder to summarize changes since the last Look as compact delta tokens, which the VLA reads through gated attention alongside the Look's cached context. Second, a Gaze Policy dynamically selects Look (read all camera frames), Glance (read compact visual updates), or Hold (follow the current plan). Third, One-Pass Decide scores candidate decision phrases in a single forward pass and plans from the selected phrase's cached representation. We also introduce a real-time AlpaSim protocol that advances the vehicle on its previous plan during measured inference delays, revealing consequences hidden by standard evaluation that pauses for predictions. Across PhysicalAI-AV and nuReasoning, open-loop speedups in average computation per timestep reach 9.3-10.1$\times$ for Alpamayo 1.5, 2.0-2.2$\times$ for FlashDrive and 6.1-8.6$\times$ for Qwen-Drive-1.0, respectively, with comparable or lower minADE and improved nuReasoning planning scores. On standard (offline) closed-loop AlpaSim, GlanceDrive maintains comparable driving quality at 4.5$\times$ lower simulation-step latency; real-time evaluation preserves its standard-evaluation driving quality as slower baselines deteriorate.

---

## 11. PAT: A Local Physical Agent That Teaches Its Own VLA

**Authors:** Juyi Lin, Siyuan Ma, Yu Qi, ..., Geng Yuan, Yanzhi Wang
**arXiv:** [2612.04896](https://arxiv.org/abs/2612.04896)
**Categories:** Robotics (cs.RO); Computation and Language (cs.CL); Machine Learning (cs.LG)

Vision-language-action (VLA) models follow language commands across many scenes, yet struggle with vague or knowledge-intensive instructions, multi-step tasks and recovery. A vision-language orchestrator that hands a VLA one subgoal at a time can follow such instructions, but the VLA is trained without it, and naively fine-tuning the VLA often lowers overall system success. We present PAT, a local physical agent that trains its VLA inside this hierarchy. Specifically, executor self-bootstrapping teaches the VLA to carry out the orchestrator's subgoals, and orchestrator distillation trains a local vision-language model to serve as the orchestrator so that the agent needs no cloud API. Across eight benchmarks in three simulators, PAT significantly outperforms the VLA alone by up to 21.5 pp. With the same distilled orchestrator, self-bootstrapping significantly lifts the agent over its frozen VLA by 8.0-13.1 pp on newly generated tasks, and by 7.8 pp without simulator success signals. A hierarchical agent can thus improve its VLA from its own successes without new expert demonstrations. Webiste: this https URL

---

## 12. VLA-HIL: Hardware-Aware Closed-Loop Evaluation of VLA Policies on Embedded Platforms

**Authors:** Chen Wu, Amirhossein Nourian, Yubai Wei, Hashem Haghbayan
**arXiv:** [2612.13613](https://arxiv.org/abs/2612.13613)
**Categories:** Robotics (cs.RO)

Vision-Language-Action (VLA) models provide a unified interface for translating visual observations and natural-language instructions into robot manipulation. However, deploying VLA models on resource-constrained embedded platforms introduces computational and timing constraints that can affect closed-loop task performance. Evaluating inference efficiency alone is therefore insufficient to characterize their behavior during robotic execution. We propose VLA-HIL, a closed-loop Hardware-in-the-Loop (HIL) framework that integrates physical embedded computing hardware with physics-based robotic simulation. The framework enables joint evaluation of inference latency, energy consumption, task success, motion smoothness, and collision occurrence under realistic hardware constraints. We implement VLA-HIL using NVIDIA Isaac Sim and evaluate SmolVLA on grasping and pushing tasks with an NVIDIA Jetson Orin NX, including different CPU-GPU frequency configurations and a high-performance hardware baseline. Experimental results demonstrate the importance of jointly evaluating computational efficiency, hardware constraints, and robotic task outcomes when deploying VLA policies on embedded platforms. The source code is available at this https URL

---

## 13. FlashRUA: Slow-Early, Fast-Late Robot-Use Agents via Amortized Action Queues and Quick Preemption

**Authors:** Lin Yao
**arXiv:** [2612.13580](https://arxiv.org/abs/2612.13580)
**Categories:** Robotics (cs.RO)

Robot-Use Agents (RUAs) enable coding models to control robots without Vision-Language-Action (VLA) training, yet coupling motion code with visual termination forces either slow step-by-step regeneration or brittle open-loop scripts. We introduce FlashRUA, a training-free slow-early, fast-late framework built around Amortized Action Queues and Quick Preemption. Externalizing stopping to a 1-token ternary Quick Spotter (GO/PASS/ABORT) and 0 ms proprioceptive reflexes strips perception out of skills into 3-10 line blindfolded micro-actions, allowing automatic Abstract Syntax Tree (AST) Parameter Lifting to consolidate code generation into a compact Action Library. After front-loaded spatial calibration (this http URL), the Slow Planner dispatches multi-stage Action Queues in one wakeup while PASS auto-advances and ABORT triggers single-step braking with cascade repair. FlashRUA compresses physical 3-disk Tower of Hanoi from 82 to 5 wakeups (5.60x faster with visual monitoring), cuts wakeups by 2.77x and wall time by 2.13x across libero_10 and RoboSuite 1.4.1 against Step-Wise RUA, and reaches 60.0% (3.0x Step-Wise RUA) in a single-action binary-stop study on libero_spatial.

---

## 14. Knowing Where It Matters: Branching Off Demonstrations for On-Policy and Corrective Preferences in VLA Post-Training

**Authors:** Sibo Tian, Chang Liu, Minghui Zheng, Xiao Liang
**arXiv:** [2612.13296](https://arxiv.org/abs/2612.13296)
**Categories:** Robotics (cs.RO)

Vision-Language-Action (VLA) policies trained by imitation learning often exhibit brittle behavior at deployment. Failures during task execution can originate from subtle deviations in seemingly reasonable earlier actions, driving the policy beyond the coverage of its training demonstrations and into unfamiliar states. Existing post-training methods typically rely on trajectory-level correction, treating all actions in failed rollouts as negative and potentially penalizing valid actions without distinguishing them from the decisions responsible for failure. We introduce ADAPT (Action-level Demonstration-Anchored Preference Tree), a framework that provides fine-grained action-level preference supervision without human intervention. ADAPT uses a successful demonstration as the trunk of a tree, branching at decision points along the demonstration and at selected states reached when the policy deviates from it. At each branch state, the policy samples alternative actions to form sibling branches. For each sampled action, ADAPT also generates a corrective branch by interpolating the action toward the reference action at the corresponding trunk state, or the nearest demonstration state when the policy has deviated from the trunk. This provides a path back toward the validated demonstration. Each candidate is evaluated using policy rollouts initialized from the same state, with the observed success rate serving as a clear reward for action-level preference comparisons. When no candidate achieves sufficient success, ADAPT constructs a short bridge back to the nearest demonstration state and uses it as a correction signal only if the policy can reliably complete the remaining task from that state. Experiments on benchmarks demonstrate that ADAPT outperforms state-of-the-art post-training baselines, while real-world e-waste disassembly experiments further validate its effectiveness.

---

## 15. Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents

**Authors:** Yunze Liu, Jing Wang, Jin Cao, ..., Song Han, Han Cai
**arXiv:** [2612.13193](https://arxiv.org/abs/2612.13193)
**Categories:** Robotics (cs.RO)

Robota-RSI automates recursive self-improvement of robot-use harnesses. Coding agents revise harness instructions and executable tools using execution feedback while model weights remain fixed. Pre-training learns one shared strategy and executable library across source tasks. Consolidation packages tool compositions, checks, and recovery into skills exposed as native tools, producing Robota-Harness. Post-training adapts the strategy of a separate copy to each target task, retaining the inherited skills. On 34 RoboDojo configurations, Robota-Harness raises Opus 5.5 success from 9.1% to 49.4%. On jointly successful layouts, it runs 1.49 times faster and reduces model cost by 45.5% relative to the pretrained harness. The Opus-pretrained and consolidated harnesses transfer unchanged to PEAR and GPT-6.2 Astra. Direct reuse of Robota-Harness yields 24.4% and 65.3% success, respectively. With a platform adapter, the same strategy and tools also transfer to LIBERO-Long, raising Opus 5.5 success from 56% to 80% on unseen initial states. On ten RoboWild tasks, post-training from Robota-Harness reaches mean final task progress of 0.488 versus 0.293 from scratch after 30 updates per task. Post-training in a real-to-sim reconstruction of a dual-arm YAM cell transfers to the real robot for Mahjong Kong and Logo Assembly.

---

## 16. vla-hip: Real-Time Vision-Language-Action Inference on an AMD APU with HIP Kernels and Reference-Gated Numerics

**Authors:** Alex He, Andy Luo
**arXiv:** [2612.13120](https://arxiv.org/abs/2612.13120)
**Categories:** Robotics (cs.RO); Performance (cs.PF)

Vision-language-action (VLA) policies are deployed on small computers next to the robot, where their inference latency sets the control rate. Optimized VLA inference is mature on NVIDIA GPUs and on CPUs. On an AMD Ryzen AI Max+ 395, a recent benchmark finds no fused kernels or low-bit paths for VLAs, and FlashRT's newer RDNA backend runs three policies in BF16. We present vla-hip, a single HIP inference engine that runs eleven open policies on the Radeon 8060S integrated GPU of that chip (gfx1151): SmolVLA, pi0.5, GR00T N1.7, VLA-JEPA, TurboVLA, VLA-Adapter, Xiaomi-Robotics-0 and -1, LingBot-VLA-V2, X-VLA, and the world-action model LingBot-VA. Every model is gated numerically against an independent CPU reference (action cosine at least 0.9999 for the models with a C++ reference), every release is checked bit for bit against the previous one, and every model runs in a simulated closed loop, where its task success matches the reference engine's. vla-hip is 7.9 to 22.7 times faster than the CPU reference engines, 2.4 to 8.1 times faster than this http URL's own ROCm backend, 1.7 to 3.7 times faster than the best PyTorch configuration on the same GPU, and uses 3 to 13 times less energy per inference than this http URL's engines. In a GEAR-SONIC whole-body stack on a simulated Unitree G1, the same GR00T N1.7 checkpoint runs at half the observation-to-action latency of a PyTorch ROCm path on this chip (approximately 65 ms against 123 ms at 5 Hz), holds that margin for thirty minutes, and leaves the 1 kHz bus and 50 Hz decoder their own cores. An ablation shows that the gain comes from GEMM and attention kernels shaped for the few-row matrices of a VLA call, not from launch overhead: graph capture changes latency by at most 2%. The code, the gates and every measurement script are open source.

---

## 17. Structured Experience Distillation for VLA Self-Improvement

**Authors:** Yuchen Yang, Yue Wu, Shilin Zhang, ..., Zhenhong Sun, Zhi Wang
**arXiv:** [2612.12927](https://arxiv.org/abs/2612.12927)
**Categories:** Robotics (cs.RO)

Recursive self-improvement (RSI) of vision-language-action (VLA) models requires turning limited interactions into effective supervision. Homogeneous collection and uniform imitation underuse the structure of successful experience, restricting behavioral coverage across trajectories and overlooking action-value differences among alternatives from the same state. Our diagnostic study shows that broader behavioral coverage and evaluation-guided supervision both promote subsequent policy improvement. Building on this observation, we propose StED (Structured Experience Distillation), which converts search experience into structured supervision, capturing diverse successful behaviors and their relative action values to support recursive VLA self-improvement. StED uses Monte Carlo tree search with enhanced branch exploration to efficiently acquire diverse successful behaviors and record the outcomes of alternative actions from shared states. It distills this experience through the policy's native supervised objective, using empirical action values backed up during search to give higher-value actions greater influence while retaining multiple successful alternatives. The updated policy proposes actions for the next round, while a Q-evaluator trained on search outcomes guides further search. StED improves direct-policy success by 8.1 points on RoboTwin 2.0 and 27.2 points on EB-Habitat. After three rounds, Qwen3.5-4B surpasses Qwen3.5-27B by 6.7 points on EB-Habitat. On an AgileX PiPER-X dual-arm robot, StED raises success from 38.3% to 57.8% (+19.5 points) across six real-world manipulation tasks.

---

## 18. PreFlight: Agent Review and Inference-Time Guidance for Frozen Vision-Language-Action Policies

**Authors:** Dongting Li, Zipeng Ye, Yuchen Xie
**arXiv:** [2612.12919](https://arxiv.org/abs/2612.12919)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) policies provide reusable motor skills, yet local spatial choices---specifically where to initiate an approach and when to terminate corrective motions---often govern manipulation success. We introduce PreFlight, a training-free interface that couples an agent's tool-grounded spatial reasoning with frozen VLA action sampling. PreFlight encodes target identity, task phase, and action indices into a structured reference, which a policy-specific adapter translates into spatial cost functions or waypoint constraints prior to executing a short action prefix. This architecture yields auditable execution traces that explicitly link high-level spatial selections to low-level environment commands. Evaluated across three manipulation benchmarks under a 10-pair-per-task protocol, PreFlight (instantiated with GPT-Astra-Medium) achieves 472/500 (94.4\%) on RoboTwin, 283/540 (52.4\%) on RoboDojo, and 240/320 (75.0\%) on RoboCasa365, performing competitively against standard benchmark baselines while exhibiting distinct, complementary task-level failure profiles. In paired comparisons against native VLA rollouts, repeated evaluations on RoboCasa365 confirm that single-round aggregate differences remain within baseline stochasticity. Crucially, a diagnostic evaluation on 16 native-failure states reveals that resampling the frozen policy six times recovers successful trajectories in 10 states (a 62.5\% hindsight best-of-six oracle rate, rather than an online score). Together, our interface, execution traces, and oracle diagnostic demonstrate how explicit spatial priors can steer a frozen controller without retraining, while pinpointing inference-time intervention selection as the primary bottleneck for future test-time scaling.

---

## 19. Bridging the Near-Field Blind Spot: Phase-Selective Geometric Guidance for Dexterous VLAs

**Authors:** Bihui Yin, Jiayun Li, Kai Miao, Yilin Mo
**arXiv:** [2612.12606](https://arxiv.org/abs/2612.12606)
**Categories:** Robotics (cs.RO)

Fine-grained dexterous manipulation with Vision-Language-Action (VLA) policies requires precise near-field perception, but wrist RGB is scale-ambiguous and suffers end-effector occlusion. We hypothesize that wrist-mounted direct Time-of-Flight (dToF) sensing can bridge this near-field geometric gap via metric depth, and that its control utility is not uniform but phase-dependent, contributing more during close-range interactions than free-space motion. Accordingly, we build a wrist-dToF VLA framework around a self-occlusion-aware Geometric Utility Gate for phase-selective geometric guidance, coordinating both online depth fusion and training-time future supervision. For fusion, we inject depth into the Action Expert via a gated, zero-initialized cross-attention residual, preserving the pretrained Vision-Language Model (VLM) interface. For supervision, a training-only Generation Expert predicts depth after the executed action prefix under a gate-weighted loss, grounding actions in their geometric consequences. We learn the gate in two steps: offline self-masked pretraining initializes a proximity prior, while joint policy training refines it toward phase-dependent geometric utility. In preliminary real-world three-block stacking, our method raises success from 25.0% (RGB-only $\pi_{0.5}$) to 80.0%, outperforming current-only fusion (55.0%) and uniform future supervision (65.0%). Trajectory analysis reveals higher gate activation during grasping and placement than idle and transport, consistent with our hypothesis. Stage 2 will add ungated ablations, evaluate slot insertion and container opening-retrieval, and test generalization to unseen object sizes and table heights.

---

## 20. Task-Level Compute Energy of Asynchronous VLA Execution: A Preregistered Real-Robot Study

**Authors:** Ruiyang Zhang, Tinghua Zhang, Wu Yuan
**arXiv:** [2612.12567](https://arxiv.org/abs/2612.12567)
**Categories:** Robotics (cs.RO)

Asynchronous execution lets a vision-language-action (VLA) policy compute its next action chunk while the robot keeps moving, removing the waits of blocking execution. Whether this lowers compute energy on a real robot, with failed attempts counted, is an open question. We compare blocking with fixed-grid asynchronous execution of a fine-tuned $\pi_{0.5}$ policy on a Jetson Thor driving an SO101 arm in a pick-and-place task at a 50 ms action period, measuring compute-platform input energy over whole attempts. In a preregistered study with automatic completion detection and 246 paired blocks, the Hodges-Lehmann paired difference was -144 J per attempt (95% interval -174 to -112), and mean energy was 20% lower where both attempts completed on the first pass. The total-energy ratio was 0.92 (0.82 to 1.04, including one). Timeouts made up 17% of attempts under each contract but accounted for about half the energy. A descriptive model attributes most of the first-pass saving to the removed wait and the higher cost of asynchronous timeouts to additional requests. At the measured costs, mean energy breaks even if asynchronous execution times out 3.9 percentage points more often.

---

## 21. Never Stop Learning: Test-Time Reinforcement Learning for Vision-Language-Action Models

**Authors:** Xinying Yi, Jingjing Jiang, Chao Ma
**arXiv:** [2612.12304](https://arxiv.org/abs/2612.12304)
**Categories:** Robotics (cs.RO)

Test-time compute scaling offers a promising path for improving foundation models beyond training-time data and parameters. For Vision-Language-Action (VLA) models, however, applying this paradigm through online reinforcement learning remains challenging due to two coupled limitations. Candidate chunks are often biased toward the pretrained policy's high-likelihood regions, while sparse outcome-level feedback lacks process grounding, making reward signals weakly discriminative and exploration insufficiently guided. To address these challenges, we propose EXPLORE, a simulator-based test-time reinforcement learning framework that coordinates exploitation and exploration for action-chunk generation and drives policy optimization with physics-grounded process rewards. Through this joint design, EXPLORE broadens the effective action space while preserving the pretrained prior and derives faithful process rewards from dense physical interaction feedback to guide online policy improvement. Experiments on SimplerEnv-WidowX, DexMG, and RoboCasa validate the effectiveness of EXPLORE, with consistent improvements across autoregressive and diffusion-based VLA backbones.

---

## 22. WrenchVLA: Learning Direct Wrench Control from Motion Demonstrations

**Authors:** Yannik Blei, Reihaneh Mirjalili, Seongjin Bien, ..., Lukas Rosenberger Schmid, Wolfram Burgard
**arXiv:** [2612.12116](https://arxiv.org/abs/2612.12116)
**Categories:** Robotics (cs.RO)

Many manipulation tasks require precise control of contact forces and torques. Most Vision-Language-Action (VLA) models, however, predict pose trajectories and leave contact forces to the low-level controller rather than directly commanding end-effector wrenches. As a consequence, demonstration data is recorded almost exclusively as pose trajectories, and the wrench-annotated data needed to train policies that directly command contact forces remains scarce. To overcome this gap, we present WrenchVLA, the first multi-task VLA that uses an end-effector wrench as its sole action space, together with a novel scheme to train it using only readily available motion demonstrations, without recorded wrench commands. During training, a differentiable robot model predicts the motion produced by a sequence of wrench commands, accounting for measured or reconstructed interaction wrenches. Our dynamics loss compares the poses and velocities induced by the predicted wrench against the demonstration. In preliminary experiments, we demonstrate that WrenchVLA is capable of accurately reproducing the requested wrench behavior on a pressing task in simulation, succeeds in almost all real-robot gear insertion trials, and still remains competitive in simulation benchmarks that require high positional accuracy despite using direct regression that reduces inference time by up to a factor of four

---

## 23. PhysQuant: A Study of Quantitative Physical Understanding, Control, and Planning in Vision-Language-Action Models

**Authors:** Phu Loc Nguyen, Hao Vo, Cuong Ngo, ..., Khoa Vo, Ngan Le
**arXiv:** [2612.11964](https://arxiv.org/abs/2612.11964)
**Categories:** Robotics (cs.RO)

Quantitative physical understanding refers to a model's ability to perceive and reason about measurable properties of the physical world, such as object dimensions, spatial distances, and geometric relationships, in metric units. This capability is essential for robotic manipulation, where agents must ground numerical instructions in physical environments and translate them into precise actions. However, existing Vision-Language-Action (VLA) benchmarks primarily focus on semantic and relative spatial understanding, leaving quantitative manipulation capabilities largely unexplored. We introduce PhysQuant, a large-scale dataset and benchmark comprising 50K demonstration trajectories across nine task families spanning Spatial Understanding, Spatial Control, and Long-Horizon Planning. Unlike prior benchmarks, PhysQuant employs an autonomous data collection pipeline under expert design with parametric object generation, controlled domain randomization, and collision-aware motion planning, enabling scalable and diverse quantitative manipulation tasks. Evaluating seven representative VLAs reveals substantial limitations, with the strongest model achieving only 3.6% overall success. Further analyses show that environmental diversity significantly degrades performance, while explicit 3D spatial and physical information significantly improves task success. These findings highlight the limitations of current VLAs in quantitative physical grounding and provide a foundation for developing more precise and reliable robotic agents.

---

## 24. CAMEL: Capability-Aware Motif Self-Evolution for Video LLMs

**Authors:** Yuchen Sun, Siyuan Cheng, Shi-Zhe Chen, ..., Zheng Wei, Wei Xi
**arXiv:** [2612.12962](https://arxiv.org/abs/2612.12962)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Recursive self-improvement (RSI) offers a promising paradigm for advancing video large language models (Video LLMs) through iterative task generation and self-training. However, self-generated supervision and sample-level feedback provide limited insight into the spatio-temporal reasoning structures underlying capability deficits, risking the reinforcement of familiar reasoning patterns rather than the development of underrepresented capabilities. To address this, we propose CAMEL, a capability-aware motif self-evolution framework that unifies task construction and capability diagnosis through shared spatio-temporal graph motifs. CAMEL constructs a hierarchical spatio-temporal knowledge graph and employs typed motifs to guide multi-hop task construction and fine-grained capability assessment. Motif-wise diagnosis directs supervision toward underdeveloped reasoning structures, while zero-frame blind probing filters language-prior shortcuts. Experiments across up to five recursive rounds, three model scales, and five long-video benchmarks show that CAMEL improves overall full-benchmark and shortcut-filtered Video-Oasis averages over the base models and prior self-evolution baselines. Under a matched 32-frame input budget on Qwen3-VL-8B, CAMEL outperforms Video-Zero and VisPlay across all five rounds, reaching peak gains of +0.57pp on the full-benchmark average and +1.30pp on the Video-Oasis average over the base model.

---
