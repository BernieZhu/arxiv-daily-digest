# arXiv Daily Digest — 2026-12-16

**Mode:** direct
**Categories:** cs.AI, cs.LG, cs.RO, cs.CV
**Keywords:** VLA, RSI, RUA, agentic robot, self-improving robot, self-evolving robot, robot harness
**Papers found:** 15

---

## 1. BoRSI: Brain-Oriented Recursive Self-Improvement for Agents

**Authors:** Yanjing Yang, Lyuye Zhang, Shi Yan, ..., Yang Liu, He Zhang
**arXiv:** [2612.24958](https://arxiv.org/abs/2612.24958)
**Categories:** Artificial Intelligence (cs.AI)

Self-improvement enables general-purpose agents to accumulate capabilities and adapt to new tasks. Yet task-specific learning can overfit feedback and interfere with prior knowledge, limiting memory generalization. To address this problem, we design BoRSI (Brain-oriented Recursive Self-Improvement), a cognitive agent motivated by complementary learning systems and sleep-related memory consolidation. Rapid hippocampal encoding and integration into cortical knowledge motivate preserving individual evidence while consolidating shared relations. BoRSI organizes this process through episodic, long-term, and working memory. Within long-term memory, Abstraction links diagnosed episodes into generalizable experience anchors with explicit roles, relations, and applicability boundaries. Reverse Grounding binds these roles to current entities and reconstructs task-specific Chain-of-Thought Action. Independent verification updates the evidence supporting or restricting subsequent reuse. This architecture couples experience consolidation with action reconstruction throughout self-improvement. BoRSI achieves leading performance across three standard benchmarks and one long-horizon software-engineering benchmark, resolving 83.93% of held-out DeepSWE tasks and completing 94.64% of AppWorld computer-use tasks. The results support experience reuse through this brain-inspired organization of agent memory.

---

## 2. KernelRank: Benchmarking LLM Kernel Optimization for RSI Infrastructure across GPU, PPU, and NPU

**Authors:** Yuheng Si, Jiacheng Lu, Lingyi Du, ..., Xunzhao Yin, Yu Li
**arXiv:** [2612.24105](https://arxiv.org/abs/2612.24105)
**Categories:** Artificial Intelligence (cs.AI)

As AI workloads demand more computation, accelerating operators that account for a substantial share of runtime can reduce overall latency. Large language models (LLMs) can use hardware feedback to iteratively refine kernel implementations and adapt them to different accelerators. However, existing benchmarks provide limited insight into how effectively LLMs optimize performance-critical operators across diverse hardware platforms under a common evaluation protocol. We introduce KernelRank, a comprehensive benchmark for evaluating how LLMs optimize kernels through recursive self-improvement (RSI). Hotspot-20 covers 20 kernel optimization tasks from language, image, and video workloads with 114 test cases. We evaluate eight LLMs on an NVIDIA GPU, Zhenwu 810E, and Ascend 950PR, with 80 counted candidate evaluations per search trajectory. For each search with a valid candidate, we independently retest the fastest eligible implementation against device-local PyTorch eager. Our results reveal substantial differences in optimization difficulty across platforms, with models facing the greatest challenges on Ascend. On all three platforms, operators from language models in Hotspot-20 achieve greater average latency savings than those from image and video models. Across devices, the largest gains come early in the search. On Ascend, Model A leads at both 1M and 7M reported tokens per task, while Model N leads after 80 candidate evaluations. Model N also tops the cross-platform leaderboard with 57.83 points out of 100. Model A achieves a comparable overall speedup at about 40% of Model N's estimated API cost. These findings highlight the importance of evaluating both the performance gains and the resources required to achieve them across hardware platforms.

---

## 3. FoamRSI: Dual-level Harness Evolution for Agentic CFD Simulation in OpenFOAM

**Authors:** Haobin Li, Zhichao Huang, Liang Jiang, ..., Mouxing Yang, Xi Peng
**arXiv:** [2612.23954](https://arxiv.org/abs/2612.23954)
**Categories:** Artificial Intelligence (cs.AI); Software Engineering (cs.SE)

Computational Fluid Dynamics (CFD) simulations are central to numerous industrial applications, yet involve complex workflows that demand substantial domain expertise. To lower this barrier, large language models (LLMs) equipped with general harnesses, e.g., Claude Code and Codex, have emerged as a promising paradigm. However, the lack of CFD-oriented knowledge and the complexity of CFD procedures limit the direct extension of existing general harnesses to CFD scenarios. As a remedy, we study a practical yet less-explored research problem, i.e., adapting general harnesses to CFD scenarios through recursive self-improvement (RSI), which continuously accumulates CFD-oriented knowledge from practical execution and thus facilitates resolution of CFD tasks. To this end, we reveal two core observations in CFD scenarios: i) domain and software knowledge provide complementary guidance for task success; ii) execution trajectories share recurring and error-prone operation sequences. Motivated by this, we propose a novel recursive self-improvement method, dubbed FoamRSI. Specifically, FoamRSI first distills domain and software knowledge from reference cases through hierarchical skill induction. After that, a dual-level recursive evolution mechanism exploits execution experience to simultaneously refine skills and develop reusable tools through iterative reflection and consolidation. Extensive experiments demonstrate that FoamRSI outperforms existing general-purpose and specialized harnesses across different LLMs.

---

## 4. RSI-Index: Large-Scale Evaluation Infrastructure for Recursive Self-Improvement

**Authors:** Kaizhi Xu, Xiaohan Wang, Yuliang Zhang, ..., Chad Shi, Jiabin Tang
**arXiv:** [2612.23623](https://arxiv.org/abs/2612.23623)
**Categories:** Artificial Intelligence (cs.AI); Computation and Language (cs.CL)

Foundation-model agents are increasingly evaluated on long-horizon research and engineering tasks in which they must build, measure, and revise candidate solutions over hours of execution, a core ingredient of recursive self-improvement (RSI). Existing benchmarks each cover only one part of this capability and differ in software environments, hardware, budgets, and metrics, preventing direct comparison across models. We introduce RSI-Index, a living, versioned evaluation index powered by Novix-Infra, the execution infrastructure of our autonomous research platform Novix. Novix-Infra runs heterogeneous CPU and GPU task packages concurrently via composable runtime overlays and grades frozen submissions in isolated containers separate from the research workspace. Its inaugural release, RSI-Index v1.0.0, aggregates 104 long-horizon tasks from 13 benchmarks across five categories onto a difficulty-weighted 0-100 scale. Across 728 runs evaluating seven frontier models, we find that: (1) Opus 5.5 (60.89) and Sonnet 5.5 (60.75) lead a weighting-stable ranking that still masks 30-50 point divergences across individual benchmarks; (2) larger time and reasoning-effort budgets bring limited mean gains yet alter which model leads; and (3) isolated verification eliminates observed reference-answer leakage while research trajectories reveal methodological differences hidden behind tied final scores. Together, RSI-Index and Novix-Infra provide an open, continuously maintained benchmark and execution backbone for measuring frontier RSI capabilities as models and tasks evolve.

---

## 5. RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents

**Authors:** Weiye Hu, Baijun Chen, Zhangzheng Tu, ..., Xiaokang Yang, Yao Mu
**arXiv:** [2612.25122](https://arxiv.org/abs/2612.25122)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Foundation models enable embodied agents to improve through physical interaction by iteratively refining their own code, skills, or memory -- a capability known as recursive self-improvement (RSI). However, rising success rates on a repeatedly practiced task can reflect narrow trajectory memorization rather than generalizable competence. To separate transferable capability growth from single-task overfitting, we introduce RoboRSIBench, a benchmark and evaluation framework for embodied RSI. Built on continuous simulation environments, RoboRSIBench comprises 30 dynamic, time-critical, and mobile manipulation tasks across kitchen, biological laboratory, and supermarket domains, organized into a three-tier skill-dependency directed acyclic graph (DAG) with fine-grained physical verification. Under a two-stage Playground-Exam protocol, agents allocate a 6,000-control-step practice budget with graded reset feedback, freeze updated experience as versioned snapshots, and undergo isolated single-attempt evaluation. By contrasting Zero-Shot, Direct Practice, and DAG Transfer across two representative RSI agents -- EmbodiedEvo and RPent -- RoboRSIBench reveals when autonomous practice produces reusable skills versus brittle specialization. Project page: this https URL.

---

## 6. Smoke Before Fire: Sequential VLA Failure Detection for Timely Robot-Use Agent Intervention

**Authors:** Guiyi Wu, Zhuzi Cheng, Siyuan Xu
**arXiv:** [2612.24820](https://arxiv.org/abs/2612.24820)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Early failure detection for frozen vision-language-action (VLA) policies remains a key challenge for enabling timely intervention by upper-level robot-use agents (RUAs), as existing monitors rely on monotonic accumulation or time-varying conformal bands that drift or destabilize across unseen tasks. In contrast, sequential change-point detection naturally accumulates sustained anomalies while resetting after transient false scares. Motivated by this, we propose ReSET (Resetting Sequential Evidence Testing), a lightweight causal monitor that tracks ordered action-chunk evolution using only binary episode-level supervision. ReSET trains a three-branch relative sequence model with a length-normalized terminal objective and supermartingale regularization, and deploys the self-resetting Shiryaev-Roberts recursion with a constant threshold from inner leave-one-task-out calibration. Experiments across seven cohorts spanning three VLAs and three benchmarks show that one ReSET model per fold outperforms strong monitoring baselines in timeliness and stability, while triggering timely RUA takeover that substantially improves closed-loop recovery on alarmed episodes.

---

## 7. Camera is All You Need: Teaching VLA Contact-rich Manipulation without Force Sensors

**Authors:** Wenrui Xie, Ziyu Wan, Jialong Li, ..., Lin Zhao, Volker Krueger
**arXiv:** [2612.24864](https://arxiv.org/abs/2612.24864)
**Categories:** Robotics (cs.RO)

Vision-language-action models (VLAs) have become remarkably capable at visually guided manipulation, yet they still struggle with contact-rich tasks such as insertion and pressing, which depend on how hard the robot presses as well as where it moves. The usual remedy is to add force/torque sensors or tactile skins and feed their readings to the policy, adding cost and hardware. We argue that the force is already in the demonstrations. On a compliant arm, pressing means commanding a position the arm cannot reach, so the demonstrations record a small contact offset between the commanded and the reached position. We present ExTra (External-Torque Residual Adaptation), which uses this offset to decouple motion from contact: a VLA trained on reached positions predicts where to move from images and language, and a lightweight residual predicts the contact offset from external joint torque, estimated from the robot's own joint motion and motor effort. ExTra needs no force sensors, few demonstrations, and no change to the VLA architecture. On four real-robot contact-rich tasks, it more than doubles the success rate of $\pi_{0.5}$, from 40% to 85%, improves all three VLAs we tested, and carries over to a second robot with a different compliant controller.

---

## 8. WeaveVLA: Should Long-Horizon Robot Policies Keep Their Weights Fixed?

**Authors:** Guodong Du, Wanyu Lin
**arXiv:** [2612.24678](https://arxiv.org/abs/2612.24678)
**Categories:** Robotics (cs.RO)

In long-horizon household manipulation, geometry and contact conditions change even when the skill instruction stays the same. We ask whether adapting weights to the current context improves control over shared static adapters. WeaveVLA fuses the skill instruction, camera images, and robot state before the vision-language Transformer. Two hypernetworks use this shared context to generate the LoRA parameters for the vision-language and action modules of a frozen backbone. We train the hypernetworks through action supervision. Each action query refreshes these parameters once, and all sampling steps for its action chunk reuse them. We compare shared static adapters, skill-entry generation, and per-query generation with live observations and the same action-query schedule. On 50 planner-guided BEHAVIOR-1K activities, WeaveVLA achieves the highest mean full-task success and partial goal completion on each of three VLA backbones. With QwenPI_v3, it reaches 34.5% full-task success, 3.1 percentage points above adapted NestedVLA and 4.7 points above shared LoRA. Its partial goal completion score is 56.8 out of 100, a gain of 3.0 points over the strongest baseline on this backbone.

---

## 9. Learning What Not to See: Saliency-Guided Counterfactual Recomposition for Robust Vision-Language-Action Policies

**Authors:** Lei Zhao, Yongsheng Zhao, Ji Ge, ..., Xuanzhang Wen, Baoping Cheng
**arXiv:** [2612.24176](https://arxiv.org/abs/2612.24176)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) policies are fine-tuned on demonstrations recorded in tidy workspaces, yet often fail among clutter, unfamiliar surfaces and changing light. We argue that this failure is one of \emph{underspecification}: clean demonstrations say little about which visual content the action should ignore, so nothing prevents the policy from depending on it. We introduce \emph{Saliency-Guided Counterfactual Recomposition} (\method), which imposes the missing invariance through interventions chosen by the policy itself. The gradient of the action loss, a by-product of the training backward pass, noisily indicates which image regions matter for the current action; \method resamples the content of low-attribution regions from other training scenes, jointly perturbs the illumination, and requires the action to stay unchanged, without segmentation, generative models, simulators, external data or changes at inference. Trained only on clean demonstrations, \method raises clean-to-randomized success on the 50 RoboTwin~2.0 tasks from 40.0% to 61.5% for \dmz, from 48.1% to 64.0% for \pifive and from 14.1% to 25.3% for \groot with a frozen backbone, outperforming prior saliency- and overlay-based augmentation while maintaining or improving in-distribution success. On a real robot, it raises the average closed-loop success with unseen objects on the table from 41.4% to 88.0% over five task settings, while matching or improving clean success. Analyses show that attribution-guided placement outperforms random placement, and also an encoder saliency that localizes objects more accurately, and that on \pifive the gains grow with the number of frames the content can come from.

---

## 10. Realtime-VLA TURBO: Unlocking Faster-than-Demonstration Execution Without Retraining

**Authors:** Silong Zhang, Wenyi Tan, Tiancai Wang, Yucheng Zhao
**arXiv:** [2612.24127](https://arxiv.org/abs/2612.24127)
**Categories:** Robotics (cs.RO)

Faster inference alone does not guarantee faster task completion on real robots. We present Realtime-VLA TURBO, a systems framework that accelerates the physical execution of vision-language-action (VLA) policies without speed-specific training. Specifically, TURBO stabilizes visual observations across speeds via fixed exposure and dense sampling, adapts chunk pacing from demonstration motion statistics without altering waypoint positions or order, and tracks timed references with feedforward control. On a real-world three-pen pick-and-place task, TURBO completed all 30 trials (100% success) in 10.88 s on average, achieving a $2.67\times$ speedup over human demonstrations and a $2.43\times$ speedup over nominal-rate policy execution. Videos and additional demonstrations are available at this https URL.

---

## 11. SIFT-VLA: Attention-Map-Free Relevance-Diversity Pruning for FlashAttention-Compatible Vision-Language-Action Inference

**Authors:** Woo-Jin Wang, Eun-Sol Park, Seong-Jun Kim, Su-Min Kim, Yong-Goo Shin
**arXiv:** [2612.23894](https://arxiv.org/abs/2612.23894)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) models incur substantial inference cost from repeatedly processing dense visual-token sequences during closed-loop control. Visual-token pruning reduces this burden by removing redundant tokens before subsequent processing, yet many task-aware methods rely on explicit attention maps to determine which tokens should be retained. Accessing these maps can require their materialization during inference, limiting compatibility with implementations such as FlashAttention. This tension motivates task-aware token selection that does not depend on explicit attention-map extraction. To this end, we propose SIFT-VLA, a training-free visual-token pruning framework that operates directly on hidden representations. SIFT-VLA measures instruction relevance through visual--language hidden-state similarity and complements it with subset-dependent feature diversity to preserve task-relevant and complementary visual evidence. Their relative influence is adjusted according to the current selection state, avoiding a manually tuned relevance-diversity trade-off. This attention-map-free method preserves compatibility with FlashAttention execution. Experiments across multiple VLA architectures and simulation benchmarks demonstrate that SIFT-VLA maintains strong manipulation performance under aggressive token reduction and outperforms competing pruning methods. Latency measurements accounting for Transformer computation, token-pruning overhead, and generation-loop overhead further demonstrate that combining SIFT-VLA with FlashAttention yields additional inference speedups. Code is available at this https URL.

---

## 12. A Few Minutes of Robot Motion Make Location Words Usable for a VLA

**Authors:** Zhengcheng Shen, Florian Fleckner, Volodymyr Shcherbyna, ..., Jens Lambrecht, Linh Kästner
**arXiv:** [2612.23524](https://arxiv.org/abs/2612.23524)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

Vision-language-action (VLA) policies fine-tuned on LIBERO-Object clear nearly every benchmark episode, yet each target item starts at almost the same table coordinate across its demonstrations, so a policy can memorize where to go without locating what to pick. When object positions swap, the released SimVLA and VLA-Adapter-Pro solve none of 400 test episodes, and SimVLA drives back to the target's training spot in 90.8% of trials (route replay). We address this shortcut without new human demonstrations by pairing two low-cost remedies. First, our location inputs give the policy gripper-relative direction words, which SAM 2 and depth compute from a single operator mark drawn at the beginning of the task, together with a camera crop that moves with the gripper to hide global table coordinates. Second, a scripted robot records 18 minutes of contact-free approaches and carries with no grasps. Neither remedy works alone. On SimVLA, motion data alone reach 0.4% swap success and location inputs reach 12.0%, whereas combining them reaches 67.8% (and pointing the words at a distractor redirects the hand in 81.2% of trials). When a motion planner brings the hand within 6 cm of the target, untouched SimVLA already grasps 78.2% (so the shortcut sits mainly in the reach), while our recipe further raises near-target grasping to 93.5%. Applied without new human grasps, the combined recipe lifts VLA-Adapter-Pro to 48.5% and fine-tuned $\pi_{0.5}$ to 83.2% on the swap (97.0% in domain on $\pi_{0.5}$), and location inputs lift physical hover grasping from 0.0% to 40.0% on a Franka arm.

---

## 13. STAR: Stratified Invariance and Action Refinement Empower Tiny Policies to Rival Billion-Parameter VLAs

**Authors:** Yukun Zuo, Xinyuan Yuan, Wandong Zhang, ..., Zhao Chen, Jie Fu
**arXiv:** [2612.23995](https://arxiv.org/abs/2612.23995)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Robotics (cs.RO)

Billion-parameter vision-language-action (VLA) models demand server GPUs yet degrade under visual shifts, while sub-million-parameter policies fail under appearance changes despite distillation, and augmentation leaves intra-group collapse and action drift unresolved. We present STAR (STratified invariance and Action Refinement), learning robustness from clean demonstrations alone by using each clean view to teach its online-corrupted copy. Stratified Invariance Distillation (SID) aligns clean and corrupted pre-fusion features with task-camera-stratified variance and covariance penalties to prevent collapse. Self-Distilled Action Refinement (SDAR) refines action chunks through cross-attention over unpooled spatial maps and distills stop-gradient clean actions into corrupted ones before and after refinement. Trained from scratch on LIBERO, STAR-0.5M (0.59M, 4.28 ms) reaches 96.45% clean and 65.95% LIBERO-Plus success, beating MINERVA-0.5M by 29.50 points and every unified 7B VLA on Plus, while STAR-5M (4.96M) reaches 97.80% clean and 66.88% perturbed success, surpassing four-checkpoint RL-tuned RIPT-VLA.

---

## 14. What Should a Planner Tell an Action Model? An Empirical Study of Context Conditioning in Vision-Language-Action Models

**Authors:** Shuai Liu, Jiawei Gu, Li Siyao, ..., Jingkang Yang, Ziwei Liu
**arXiv:** [2612.23105](https://arxiv.org/abs/2612.23105)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Robotics (cs.RO)

In agentic robotic systems, a vision-language model (VLM) planner can call a vision-language-action (VLA) model as a tool to execute instructions. This division of labor raises a natural question: what should the VLM tell the VLA? Existing work shows that added text can help, but bundles text cues, phrasings, and training recipes together without isolating what actually matters. To uncover the properties of context conditioning in VLAs, we decompose context into four levels (perception, knowledge, memory, and prediction) and vary one factor at a time across six VLA families and three benchmarks through controlled experiments. Across the tested settings, we find that (1) visible details fail and only unobserved information helps when trained in, (2) VLAs encode useless text anyway, with layer-wise probing showing even zero-gain text carried into action prediction, (3) redundant context is not free, as longer rewrites and alternative formats add no consistent gain, yet success can still drop by up to 91 points when it is removed, and (4) in our main comparison on seven RoboMME tasks, training VLAs on full outputs from 9B and 27B planners improves success by 15 to 35 points over instruction only. When only the current subgoal is passed, VLAs trained on ground-truth subgoals also benefit from both planners. These findings suggest passing concise, action-relevant information the policy cannot see or infer and matching training to the context provided at deployment.

---

## 15. BitVLA on an Edge FPGA: Ternary Vision-Language-Action Inference End to End

**Authors:** Sangram Rout
**arXiv:** [2612.23092](https://arxiv.org/abs/2612.23092)
**Categories:** Hardware Architecture (cs.AR); Robotics (cs.RO)

Vision-language-action (VLA) models turn camera images and an instruction into robot actions, and are usually served on GPUs. Ternary (1.58-bit) weights make edge FPGAs a plausible target. We run BitVLA, a 2.82-billion-parameter ternary VLA, end to end on an AMD Kria KV260 board. Four fabric engines stream the ternary matrices from DDR, and an integer attention unit of our own serves both the language model and the vision encoder. The method rests on three rules. Every build must return its baseline's output bytes on the board. Every change of arithmetic becomes a new baseline, tied through a PC model and a GPU emulator to closed-loop task success. Every board run is preceded by a frozen prediction of its speed. One 8-action chunk takes 15.24 s and 96 J (module power), 51$\times$ faster than the board's CPU cores alone, and the deployed arithmetic solves 488 of 500 LIBERO-Spatial episodes in emulation, against the float reference's 483. To our knowledge this is the first ternary VLA run end to end on an FPGA.

---
