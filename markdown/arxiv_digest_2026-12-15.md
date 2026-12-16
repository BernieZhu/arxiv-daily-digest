# arXiv Daily Digest — 2026-12-15

**Mode:** direct
**Categories:** cs.AI, cs.LG, cs.RO, cs.CV
**Keywords:** VLA, RSI, RUA, agentic robot, self-improving robot, self-evolving robot, robot harness
**Papers found:** 48

---

## 1. Evaluating Recursive Self-Improvement for Agent Token Efficiency

**Authors:** Junle Li, Weijian Deng, Hehe Fan
**arXiv:** [2612.22689](https://arxiv.org/abs/2612.22689)
**Categories:** Artificial Intelligence (cs.AI)

Improving agent token efficiency requires more than shortening responses, as total cost depends on how the agent executes its workflow. Can recursive self-improvement (RSI) reduce this whole-task cost while keeping quality close to baseline? We adapt five representative methods to revise agent harnesses with the model fixed and select low-cost revisions under a quality constraint. Across five representative benchmarks with independent repetitions, three of the 15 method-benchmark pairs with candidates tested in both runs used fewer tokens at equal or higher mean test quality. AFlow cut token use by 79.7% on HotpotQA by sending fewer repeated demonstrations, while RRSI cut it by 22.7% on ALFWorld by shortening checker responses. Call counts changed little in both cases. On HotpotQA, initial AFlow revisions missed the quality threshold in both runs. Subsequent revisions met it and cut token use further. The benefit of inheritance over direct edits at equal cost remains open.

---

## 2. RSI-Audit: Measuring Frontier Agents on Auditing RL Environments for Recursive Self-Improvement

**Authors:** Zhengyan Shi, Yixuan Su, Anqing Zheng, ..., Qiang Zhang, Xingdi Yuan
**arXiv:** [2612.22670](https://arxiv.org/abs/2612.22670)
**Categories:** Artificial Intelligence (cs.AI)

Automated evaluation and reinforcement learning (RL) rewards are a primary driving force of recursive self-improvement (RSI), yet as large language models (LLMs) generate benchmarks and RL environments faster than humans can validate them, ensuring their correctness has become a critical bottleneck. Left unchecked, flawed environments distort evaluation signals and corrupt RL training rewards, misdirecting self-improvement. We introduce RSI-Audit to measure autonomous auditing of benchmarks and training environments, curating 40 long-horizon software engineering environments where grader rejections can be verified by code execution and an LLM agent is tasked with outputting the exact set of unfair tests: tests that pass under one reference solution yet falsely reject other valid solutions with zero reward. Every unfair-test label is backed by a concrete valid solution that satisfies the prompt, codebase, and domain conventions yet fails the test, without relying on LLM-judge prompts or cross-model voting. Across 26 frontier LLMs paired with their agent harnesses, Claude Fable 5.2 (max) reaches 57.5% Pass@1 but costs $111 per audit (1.27M output tokens), followed by Claude Opus 5.5 (max), Gemini 4 Neon (xhigh), and Gemini 4 Carbon (high) at 45.0%, 45.0%, and 43.3% Pass@1 (60.0%, 52.5%, and 52.5% Pass@3), seven models at 23.3%--30.0%, and fifteen models at 10.8%--22.5% (vs. 15.0% for an always-empty baseline). These results show that even today's frontier coding LLMs are not yet reliable environment auditors, motivating explicit methods and training to audit benchmarks and training environments as RSI scales across domains.

---

## 3. RSI-Drift: Do Recursively Self-Improving Agents Evolve in the Right Direction When the World Changes?

**Authors:** Xianyang Liu, Shangding Gu
**arXiv:** [2612.21771](https://arxiv.org/abs/2612.21771)
**Categories:** Artificial Intelligence (cs.AI)

Agents based on large language models (LLMs) have achieved strong results on long-horizon tasks, and recursive self-improvement goes further: agents refine not only their skills and experience but also the very mechanism that produces these improvements. Existing benchmarks, however, evaluate this ability in fixed environments, leaving a key question open: when the environment changes silently, does recursive self-improvement still move the agent in the right direction? We propose RSI-Drift, a unified framework and benchmark of 165 multi-round tasks across e-commerce, software deployment, and ML pipelines, in which an agent operates a simulated Web platform through its HTTP-style API while maintaining its own skills, notes, and improvement procedure. Every change is adapted from the real change history or documented API behavior of platforms such as Saleor, GitHub, and MLflow and verified to be solvable and discoverable. Running the same agent from a shared checkpoint in a world with the change and in one without it isolates the effect of the change, and a modular design lets environments, changes, and self-improvement strategies be extended independently. Experiments with eight proprietary and open-weight models show that agents are reliable while the environment holds still, but after a silent change, accuracy on the same work falls from 91-100% to 41-60% for proprietary models. The drop stems from not noticing the change rather than from inability: agents keep running their old skills and report more than 83% of their wrong results as done. Letting agents rewrite their own improvement procedure helps only some models, and none regains its accuracy in the unchanged environment. Code, dataset, and tutorial are available at: this https URL

---

## 4. RSI-ICD: Recursive Self-Improvement of Multi-Agent Workflows for Clinical Coding

**Authors:** Aonan Su, Zhonghui Xie, Lizhang Yu, ..., Chong Xue, Wenjian Liu
**arXiv:** [2612.21618](https://arxiv.org/abs/2612.21618)
**Categories:** Artificial Intelligence (cs.AI)

Background and Objectives. Clinical coding workflows can repeatedly omit procedures or lose diagnostic evidence. RSI-ICD traces these errors and automatically revises the multi-agent program that assigns International Classification of Diseases (ICD) codes. Methods. A review agent checks disputed codes against the clinical record and ICD catalog. A teacher revises prompts and program logic. A verifier compares each frozen revision with its parent on the same records and logs when to reuse an edit. Model weights remain fixed. We evaluated RSI-ICD on MIMIC-IV ICD-9 and ICD-10 cohorts and Chinese inpatient records. We tested input compaction and transfer across models and departments. Results. On 200 test records per MIMIC-IV cohort, RSI-ICD increased the mean of diagnosis and procedure micro-F1 over the initial workflow by 6.53 percentage points for ICD-9 and 9.90 points for ICD-10. Three independent ICD-10 optimization runs each improved mean F1 on the same test cohort. The selected ICD-10 program processed diagnosis and procedure evidence separately. With matched version selection and output recovery, its mean F1 was 1.55 points higher than that of the prompt-only workflow (95% CI -0.55 to 3.76). In 20 of 24 cases sampled by coding outcome, the workflows first diverged during evidence extraction or handling. Execution traces supported 21 of the 24 explanations. Conclusions. RSI-ICD improved diagnosis and procedure coding over the initial workflow in both ICD systems. Its revision history links recurring coding errors to program changes and their measured effects on subsequent executions.

---

## 5. Knowing When to Stop: Risk-Controlled Internal Stopping for Vision-Language-Action Policies

**Authors:** Zerui Yang, Quan Xue, Weikang Guo, ..., Wei Han, Bo Bai
**arXiv:** [2612.19947](https://arxiv.org/abs/2612.19947)
**Categories:** Artificial Intelligence (cs.AI)

A robot policy can solve a task and then undo its own work. Standard manipulation benchmarks hide this failure by ending an episode as soon as the simulator detects success. We disable this automatic termination and evaluate four pretrained vision-language-action (VLA) policies across 90 tasks. On Meta-World MT50, SmolVLA reaches the goal in 52.6% of episodes but retains it in only 26.8% at the standard horizon. On LIBERO, the gap between goal attainment and retention reaches 12.0-15.1 percentage points (pp) for pi0.5, pi0, and OpenVLA-OFT at twice the standard horizon. Success lasting fewer than 10 consecutive steps accounts for only 1-6% of these regressions. We introduce risk-controlled internal stopping for frozen VLAs. A lightweight head reuses hidden states computed during action generation to predict whether the goal will remain satisfied after a 30-step physical hold. It requires no extra Transformer forward pass and runs in under 0.1 ms on CPU. We calibrate the stopping rule with Learn-then-Test at a 5% risk budget. In live closed-loop trials at the standard Meta-World horizon, conservative calibration raises post-hold success from 26.5% to 35.6%, rescuing 92 episodes at the cost of one premature-stop failure and reducing rollout time by 20.3%. Calibrating for counterfactual harm raises success to 39.8% and reduces rollout time by 32.2%. On LIBERO, stopping improves retention by 0.9-3.5 pp and cuts rollout time by 29.9-35.8% across all three policies at the standard horizon. Under conservative calibration on Meta-World, training on hold outcomes outperforms an otherwise identical instantaneous-success classifier by 2.9-4.9 pp. On unseen tasks, retention improves by 3.9-5.1 pp across all four policy-benchmark pairs. On seen LIBERO tasks, 28 paired comparisons detect no significant retention difference between frozen-policy stopping and LoRA stop fine-tuning.

---

## 6. AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots

**Authors:** Wenrui Bao, Anh Dao, Chetan Choudhary, ..., Di Wu, Yuzhang Shang
**arXiv:** [2612.22959](https://arxiv.org/abs/2612.22959)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Computation and Language (cs.CL)

Agentic robots have rapidly gained traction in robot manipulation. An LLM agent perceives the scene through tools and controls the arm with analytic primitives, often with a frozen vision-language-action model (VLA) as one more primitive. Such systems are robust where end-to-end policies are not. However, this robustness comes from calling the LLM at every step, which makes them expensive and slow. We ask whether the LLM is actually needed at every step. To answer this, we split a task into atomic actions (atoms), short motions with one checkable effect. We find that executing an atom requires precise control rather than reasoning, and that analytic primitives and the VLA have different strengths across atom types. Based on this finding, we propose AtomHarness, an agentic robot organized around atoms instead of per-step LLM calls. An LLM planner translates the instruction into a task-level plan, each atom is executed by an analytic primitive or the frozen VLA according to their strengths, and an LLM agent is invoked only to recover from failures. Without task memory or fine-tuning, AtomHarness raises the success rate of a frozen $\pi_{0.5}$ by 48.0 points on LIBERO-PRO and 15.8 points on RoboTwin 2.0, and matches Harness VLA on LIBERO-PRO with one seventh of the LLM calls and about 80 times fewer input tokens.

---

## 7. Uni-MapX: Metric Point Clouds as Shared State for Robot-Use Agents

**Authors:** Zhaolin Sun, Fengyu Yang, Sifan Zhou, ..., Hui Qian, Alex Wong
**arXiv:** [2612.22483](https://arxiv.org/abs/2612.22483)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Computer Vision and Pattern Recognition (cs.CV)

Language models can now operate robots: they look through the robot's cameras, write control code, and read back what happened. Yet manipulation is metric. A plug meets its socket within millimetres, and images do not say where things are. We present Uni-StereoX, a robot-use agent whose perception, planning and manipulation share one state: a metric 3D point cloud that the robot builds online from the ordinary motion of its RGB wrist cameras, without a depth sensor. Every point records how precisely and how recently it was measured, points contradicted by newer views are removed, and space that was never seen stays empty. The controller moves and grasps against this cloud, and the language-model planner queries the same cloud as measurements and as metric views. On the RoboDojo Agent tasks, without task-specific training, Uni-StereoX with GPT-6.3 Astra obtains a graded score of 91.02 out of 100, and 92.13 on the precision tasks, where contact, insertion and alignment depend most on local geometry.

---

## 8. CLOVER: Verifying Recursive Self-Improvement in Open-Ended Question Answering

**Authors:** Zhijian Wei, Guoyi Li, Xiaoliang Shi, ..., Shuangjia Zheng, Jing Zhou
**arXiv:** [2612.21750](https://arxiv.org/abs/2612.21750)
**Categories:** Computation and Language (cs.CL); Artificial Intelligence (cs.AI); Machine Learning (cs.LG)

Recursive self-improvement (RSI) has advanced most rapidly in settings where answers are automatically verifiable. Open-ended question answering lacks such answer keys, so evaluation cannot reliably tell whether a change genuinely repairs an error or merely redistributes it across contexts. Medical question answering makes the difficulty concrete: a model that answers correctly may abandon its answer once a user cites a senior physician, yet relayed advice is often right, so lowering deference merely trades wrongly adopted advice for wrongly rejected advice. We present CLOVER (CLOsure-VErified Recursion), a framework for making open-ended self-improvement verifiable, cumulative, and deployable without additional serving cost. In each recursive round, an autonomous research agent identifies a behavioral defect by contrasting input conditions and proposes updates from interchangeable intervention families, including weight-space edits, post-training methods, and inference-time control. Only updates that outperform the parent model are admitted, merged into the model weights, and used to seed the next round. On AuthQA, we evaluate every case under neutral, misleading, and reliable authority guidance. A single accepted edit raises held-out misleading-guidance scores by +3.79 points with zero serving overhead, while recursive composition lifts development performance from 31.57 (Guard) to 38.54 -- improving all three conditions simultaneously without sacrificing general capabilities. Beyond higher scores, these gains stem from replacing generic hedging with concrete, verifiable criteria, demonstrating clear superiority of our method.

---

## 9. Turning Actions Against Policies: Adversarial 3D Objects for Vision-Language-Action Models

**Authors:** Wenxuan Wang, Wenhao He, Congqi Cao, Xuelin Qian
**arXiv:** [2612.21649](https://arxiv.org/abs/2612.21649)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Vision-language-action (VLA) models couple visual perception with robotic control, making their actions vulnerable to adversarial changes in workspace appearance. We study adversarial 3D textures on a fixed carrier placed in the robot's workspace, where only the surface texture is optimized to disrupt closed-loop manipulation. This setting presents two challenges: maximizing action deviations does not necessarily produce opposing control decisions, while surrogate-rendered observations can introduce discrepancies in policy evaluation and native rendering lacks texture gradients. To specify explicit counteractions, we propose control-aware action reversal, which derives opposing translation, inverse rotation, and opposite gripper targets from clean-policy predictions. To optimize the 3D texture toward these targets, we develop native-forward gradient transport, which evaluates policy losses on native simulator observations while approximating the rendering Jacobian through an aligned surrogate. Experiments across four LIBERO suites demonstrate substantial disruption of OpenVLA and OpenVLA-OFT, with mean task success dropping by up to 64.4 percentage points, alongside cross-model transfer without target-policy optimization. These findings reveal the vulnerability of closed-loop VLA control to persistent adversarial 3D appearance.

---

## 10. Cross-Terrain VLA: Vision-Language-Action Learning for Coordinated Quadrupedal Mobile Manipulation across Terrains

**Authors:** Yunpeng Wang, Zhuorui Yao, Zhongze Wu, ..., Shan You, Xiu Su
**arXiv:** [2612.21441](https://arxiv.org/abs/2612.21441)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Quadrupedal mobile manipulation on stairs and ramps requires coordinated body placement and arm motion. Traversable terrain can restrict the arm workspace, while arm motion changes support demands. Terrain must therefore inform joint task-action generation as well as locomotion command tracking. We present Cross-Terrain VLA for language-conditioned retrieval, transport, and object interaction, using terrain geometry as shared context for locomotion and manipulation. Adaptive terrain-clue extraction uses depth and proprioception to select height-map regions and aggregate their features. Locomotion and manipulation experts combine these clues with semantic context through joint attention and synchronized flow prediction. Terrain-curriculum reinforcement learning supports execution under terrain and mounted-arm variation. We introduce QuadArmBench, spanning 86 simulated and physical tasks across eight quadruped-arm embodiments. Cross-Terrain VLA achieves 53.2% success on uneven terrain, compared with 18.3% for MolmoAct2. Tool-delivery success reaches 55%, versus 15% for MolmoAct2. Across three physical tasks, it achieves 48/60 successes (80.0%), compared with 33/60 (55.0%) for MolmoAct2. Ablations favor adaptive terrain extraction and cross-expert communication. Code and QuadArmBench will be released.

---

## 11. APXInf-RACE: An Efficient Robot-Use Agent System via Cloud-Edge Collaboration from Routing Policy Search to Execution

**Authors:** Jinhao Li, Xiaotian Qiu, Shan Huang, ..., Yu Wang, Guohao Dai
**arXiv:** [2612.20788](https://arxiv.org/abs/2612.20788)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Cloud-based foundation models have become a powerful reasoning backbone for robot-use agents (RUA), but repeated API calls incur substantial costs and latency. Model collaboration offers a promising alternative by delegating routine decisions to a smaller model while invoking cloud big models when needed. Existing collaboration methods follow two main strategies. (1) Generate-then-verify methods use edge models to generate candidate responses for cloud verification, incurring additional computation from sampling multiple candidates. (2) Route-then-generate methods use a dedicated router to select between edge and cloud models before generation, adding latency to each decision. These overheads introduce additional computational and latency costs under the resource constraints of edge deployment for robot-use agents. To address these issues, we present APXInf-RACE with three contributions: (1) Importance-Guided Routing Search. We organize planning, periodic invocation, and tool-error recovery into an importance-pruned configuration tree. (2) Model-Sharing Concurrent Search System. Concurrent search workers share a resident VLA instance through a request queue, overlapping inference with API and tool waits. (3) Runtime-Assisted Tool Interface Compaction. We remove redundant tool arguments and response fields through runtime binding and filtering. We evaluate RACE on Libero-Pro, RoboCasa365, and RoboTwin. Relative to cloud-only reasoning, it reduces GPT-6 Astra calls per successful episode by 4.9x, 9.7x, and 14.0$\times$, respectively, while reducing cloud API cost per successful episode by 53.8%, 62.5\%, and 89.3\%. Real-world experiments on a Franka robot with Jetson Thor further demonstrate 18.3% and 49.1% lower end-to-end latency with 6x and 7x fewer cloud calls on two tasks. The source codes are available at this https URL

---

## 12. Self-Shot In-Context Learning for Robot-Use Agents

**Authors:** Qihao Zhao, Zeyang Guan, Yangyu Huang, ..., Scarlett Li, Kim-Hui Yap
**arXiv:** [2612.20074](https://arxiv.org/abs/2612.20074)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

General-purpose foundation models can act as robot-use agents that control robots through in-context demonstrations without task-specific training. However, expert demonstrations must be collected for each task and robot, limiting their use when such data are unavailable. We propose self-shot in-context learning, in which a robot-use agent builds its own demonstration from experience during deployment. We introduce Self-Shot, which starts without a demonstration and alternates between execution and review. After each episode, it segments the trajectory into gripper interactions and uses before-and-after images to identify completed steps. It then composes these interactions with their executed actions into a demonstration, which it updates or retires based on subsequent experience. In this way, even failed episodes can provide useful examples for later attempts, without expert data, reward, environment-provided success signals, simulator state, or weight updates. We evaluate Self-Shot in a streaming setting where every episode, including those before a demonstration is available, contributes to the reported score. With GPT-6.2 Astra (medium), on all 42 RoboDojo tasks, Self-Shot raises the mean progress score of zero-shot RoboICL from 40.9 to 53.8 and improves every task category, with the largest gain on Memory tasks (44.4 to 71.8). On the 34 tasks that have expert demonstrations, it reaches 51.0 without expert data, between zero-shot RoboICL (36.0) and one-shot RoboICL (56.4). With GPT-6 Astra (xhigh), it raises zero-shot RoboICL from 73.0 to 85.4 on six tasks without expert demonstrations and approaches one-shot RoboICL on 17 tasks with demonstrations (62.8 versus 63.6). Project page is available at this https URL

---

## 13. Towards Physical Self-Augmentation in Agentic Robots: Artifact Creation for Everyday Interaction

**Authors:** Yate Ge, Yueran Qi, Weiwei Guo
**arXiv:** [2612.19868](https://arxiv.org/abs/2612.19868)
**Categories:** Human-Computer Interaction (cs.HC); Artificial Intelligence (cs.AI); Robotics (cs.RO)

Agentic robots are beginning to improve their own behaviors and even their hardware for predefined tasks, but the bodies of robots deployed in everyday settings stay as shipped, limiting how they adapt to the situations and personal needs of daily life. We introduce physical self-augmentation via artifact creation, in which a deployed agentic robot works with users to create removable external physical artifacts tailored to situated needs and its own body. Because the robot designs each artifact against its own body model, the design process itself gives it a starting point for using the artifact. We articulate three principles for this concept: situated creation, co-creation with users, and create-to-use. We walk through an envisioned scenario and present an early proof-of-concept demonstration on a domestic service robot: a Creator Mode agent skill, with artifacts printed and mounted on the robot and further examples rendered on the robot model. We close with the limitations of this early work and our plans to study how real households take part in physical co-creation and how it shapes the way they live with and relate to robots in the home.

---

## 14. Reshaping Action Flow: Behavior Correction for Flow-Matching Vision-Language-Action Policies

**Authors:** Yu-Jung Lin, Yi-Lun Lin, Chi-Pin Huang, Yu-Chiang Frank Wang
**arXiv:** [2612.19798](https://arxiv.org/abs/2612.19798)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Computer Vision and Pattern Recognition (cs.CV); Machine Learning (cs.LG)

Vision-language-action (VLA) models have shown remarkable capability across diverse manipulation tasks. After deployment, however, a pretrained policy may encounter situations unseen during training, such as an unexpected obstacle that requires a change in its usual behavior. Existing approaches either intervene at inference time, leaving the policy unchanged, or fine-tune it on new demonstrations, which can disrupt its original capabilities. In this paper, we propose a localized behavior correction framework for flow-matching VLA policies. Given correction demonstrations, our framework learns the desired correction through a guided velocity target while preserving the policy's original competence through retain-subspace gradient projection. We further adapt the preservation strength across the correction trajectory, applying stronger protection to frames that demand larger corrections and are more likely to interfere with the original capabilities. Experiments on robot manipulation demonstrate that our method corrects deployed policies while preserving their original competence, with adaptive preservation further improving retention.

---

## 15. EASE: Guiding Vision-Language-Action Model Quantization with Execution-Aware Sensitivity

**Authors:** Xingyu Liu, Xinqi Chen, Yipu Zhang, ..., Jiang Xu, Wei Zhang
**arXiv:** [2612.19715](https://arxiv.org/abs/2612.19715)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Post-training quantization (PTQ) offers a practical way to reduce the deployment cost of vision-language-action (VLA) models. When uniform low precision cannot preserve control fidelity, mixed-precision PTQ relies on sensitivity estimation to identify which layers should retain higher precision. Existing sensitivity criteria mainly measure internal numerical distortion or action-level deviation, overlooking how quantization perturbations propagate through robot execution and affect downstream task performance. Consequently, these criteria can yield precision allocations that substantially degrade performance, particularly when applied to the sensitive action generators. We identify the need for an intermediate perspective between action deviations and task outcomes that captures robot-dependent execution information. To this end, we propose Execution-Aware Sensitivity Estimation (EASE), guiding mixed-precision quantization of VLA action generators. EASE models how quantization-altered action commands translate into horizon-wide motion discrepancy and evaluates its execution significance under the robot's current configuration. Together, these components provide an execution-aware sensitivity signal for layer prioritization. Experiments across simulation benchmarks show that EASE improves average task success by \textbf{0.44}--\textbf{8.06} percentage points over the strongest evaluated external baseline. Real-robot experiments further demonstrate its effectiveness.

---

## 16. Mitigating Overfitting in Recursive Self-Improvement via Information-Theoretic and Calibrated Semantic Verification

**Authors:** Jinyuan Liu, Zhicheng Zhao
**arXiv:** [2612.19209](https://arxiv.org/abs/2612.19209)
**Categories:** Machine Learning (cs.LG); Artificial Intelligence (cs.AI)

Deploying LLM agents in evolving workflows relies on recursive self-improvement (RSI) of the agent harness---iteratively revising skill files (this http URL) and Python wrappers against a small operational suite ($D_{\mathrm{ev}}$) around frozen weights. While harness updates improve $D_{\mathrm{ev}}$, deployed agents frequently degrade under out-of-distribution traffic ($D_{\mathrm{ood}}$). Existing regularizers pair task-ID denylists with token-cost penalties, missing paraphrased entity/PII leaks while favoring verification-omitting heuristics that cut token usage. We show harness overfitting spans two regimes: (i) information-inefficient memorization (instance literals, narrow patches, branch bloat, high-churn edits), and (ii) information-compact spurious shortcuts (low-entropy edits omitting preconditions, policy confirmations, or test checks). We introduce a single-backbone two-stage verification cascade on one Qwen3-1.7B-Base model (3.52 GiB VRAM) requiring zero extra rollouts. Stage I (MDL-Gate) disables adapters for an exact Shannon prior ($\mathrm{NetMDL} > 0$) with parameter-free $O(1/\sqrt{N})$ capacity and Bernoulli non-regression bounds. Stage II (RSI-Verifier) activates a domain-disjoint calibrated LoRA head ($p_{\mathrm{gen}} \ge \tau^*$) with MDL/AST telemetry and 1-pass batched Leave-One-Hunk-Out (LOHO) pruning (~45 ms). Across 124 diagnostics and five public shift benchmarks spanning Qwen3-4B, Qwen3-14B, and Codex CLI (HotpotQA/MuSiQue, GSM-Symbolic, tau-bench, BigCodeBench/HumanEval+, and SWE-bench Verified) with zero retraining, our cascade lifts compact-shortcut rejection from 0.0% to 91.7% (AUROC = 0.972), raises TextGrad OOD accuracy from 69.45% to 75.56% (-43% bytes), lifts HumanEval+ to 77.09%--83.85%, and raises cross-repo SWE-bench OOD resolve rate from 50.00% to 62.50% while halving regression breakage.

---

## 17. Bayesian-RUA: Posterior-Guided Epistemic Control Across Robot-Use Agents

**Authors:** Xiaojun Wu, Cehao Yang, Chengjin Xu, Jia Li, Jian Guo
**arXiv:** [2612.22791](https://arxiv.org/abs/2612.22791)
**Categories:** Robotics (cs.RO); Machine Learning (cs.LG)

Robot-Use Agents (RUAs) control physical manipulators by coupling vision-language models with 3D perception APIs and executable code. Existing RUAs, however, treat RGB-D back-projections and execution feedback as exact point estimates. Under realistic depth calibration drift, sensor noise, or mask dropouts, even online-RL-trained models suffer steep drops in success rate and fall into repetitive empty-grasp loops. We introduce \textbf{Bayesian-RUA}, a posterior-guided, model-agnostic epistemic control layer that operates without simulator ground truth or episode resets. In \textbf{Phase~1} (zero training), a Bayesian controller runs four unified primitives through a thin harness adapter: Step-0 1D mixture depth calibration, five-mode discrete failure tracking, failure-gated Bayesian Experimental Design for active wrist verification, and local GP-UCB grasp search with M-open escalation. In \textbf{Phase~2} (optional post-training), we expose compact \texttt{[BayesState]} telemetry and adapt open-weight backbones with KL-anchored Bayesian Advantage-Weighted Regression (B-AWR). Across \textbf{1,992 paired simulation episodes} spanning Fast-RUA (4B, 9B, 27B-RL) on LIBERO-PRO and RoboCasa~365 plus zero-training transfer to PyRUA-Lean, Bayesian-RUA raises 27B-RL Hard-Drift success from 45.8\% to 79.2\% ($+33.3$\,pp, $p=0.0215$) with zero clean regression, enables 4B Phase~2 distillation to match 6.75$\times$ larger 27B-RL on clean tasks (70.8\%) while outperforming it by $+11.1$\,pp on degraded RGB-D, and boosts PyRUA-Lean 3D pick-and-place by $+20.4$\,pp ($p=0.0347$). Code is available at this https URL

---

## 18. Can an Optimizer Agent Replace a Learning-Rate Sweep? A Diagnostic Study of Agent-in-the-Loop Optimization for VLA Post-Training

**Authors:** Zirui Li, Ziwei Liu, Chen Lv
**arXiv:** [2612.22083](https://arxiv.org/abs/2612.22083)
**Categories:** Robotics (cs.RO); Machine Learning (cs.LG)

Agent-in-the-loop optimizers let a coding agent rewrite the optimizer while a model trains, and have been reported to match or improve on fixed recipes not tuned for the target setting when models are trained from scratch. We ask whether this carries over to vision-language-action (VLA) post-training, where runs are short, the model is pretrained, and the goal is closed-loop task success. We fine-tune $\pi_{0.5}$ with LoRA for 6,000 updates on the four LIBERO suites using the official, unmodified OPAL package, and evaluate every run on the same 500 paired episodes per suite. Started from a default recipe, OPAL ends 14.8-34.8 points below a learning rate chosen by a single offline sweep on one suite, and giving the agent four additional signals closes the gap only on a seed used to develop them. A replay locates the cause in the learning-rate magnitude, which these agents keep too small: scaling their final programs to the tuned magnitude reduces their pooled 12.1-point gap over five runs to 0.2 points. Most of the evidence an agent can act on within a run favors a smaller learning rate, including held-out loss until updates 3,100-4,120 of 6,000. When the magnitude is supplied, the agent stays close to the tuned schedule (-1.1 points in a pooled test fixed in advance) but neither exceeds it nor does better than a fixed replay of an earlier agent's program. LIBERO-10 remains inconclusive. Our results suggest that, in short post-training runs, the learning-rate magnitude is better found by an offline sweep than by an optimizer agent in the loop.

---

## 19. DriveDistill: A Unified Distillation Framework for Real-Time Autonomous Driving with Vision-Language-Action Models

**Authors:** Xiangyu Huang, Zhenlin Hua, Qiaoan Shen, ..., Shounak Sural, Ragunathan Rajkumar
**arXiv:** [2612.21380](https://arxiv.org/abs/2612.21380)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Machine Learning (cs.LG); Robotics (cs.RO)

Vision-Language-Action (VLA) models enable autonomous driving with interpretable language reasoning, yet their computational demands hinder real-time deployment. We introduce DriveDistill, a unified distillation framework that preserves driving and reasoning capabilities in lightweight student models while decoupling time-critical action prediction from optional post-hoc language generation. Validated across two structurally distinct VLAs, SimLingo and OmniDrive, DriveDistill achieves 4.5x and 8.1x faster vision-language inference, respectively, while accelerating vision-only driving by up to 60.4x and 12.3x relative to full teacher inference. On Bench2Drive benchmark, the distilled vision-only SimLingo retains a driving score of 87.08 versus 87.75 for the teacher, achieving real-time inference at 17.48 ms/frame while allowing post-hoc language explanation. Similarly, on nuScenes, the distilled OmniDrive maintains competitive planning performance while improving language commentary quality. These results establish DriveDistill as a generalizable framework for efficient autonomous driving across diverse VLA architectures while retaining comparable driving and language capabilities.

---

## 20. Stage-Wise Deterministic Inference for Vision-Language-Action Models

**Authors:** Zhenyuan Zhou, Ao Zhou, Shiju Zhao, ..., Xiaozheng Shen, Jianlei Yang
**arXiv:** [2612.20552](https://arxiv.org/abs/2612.20552)
**Categories:** Robotics (cs.RO); Distributed, Parallel, and Cluster Computing (cs.DC); Machine Learning (cs.LG)

Batched inference improves the efficiency of vision-language-action (VLA) models in shared serving, parallel evaluation, and policy-learning rollouts. However, changes in batch context can affect tensor shapes and kernel selection, altering the order of floating-point accumulation. Action outputs can therefore differ even when request inputs and sampling noise remain fixed, leading to divergent robot trajectories and changes in task outcomes. To address this reproducibility issue, we propose stage-wise deterministic inference (Stage). Stage groups and pads requests at independently selected fixed widths for vision encoding, language encoding, and action generation, allowing each stage to balance batching efficiency and padding overhead. This organization supports autoregressive decoding, parallel regression, and iterative generation, and extends to dynamic batching with fixed stage widths and per-request noise. Experiments with four VLA models show that Stage maintains byte-identical action outputs across the tested batch contexts. Stage achieves 1.32 to 2.66x LLM-42 throughput at batch size 8 and 0.99 to 1.03x the throughput of the standard batched inference implementation (Native) with stage widths selected for the target batch size, while maintaining comparable task success rates in closed-loop evaluation.

---

## 21. Robotic Reward-R1: RL-Based Reward Model Training for World-Model-Driven VLA Policy

**Authors:** Ming Liu, Liwen Wang, Yunbei Zhang, ..., Huiyuan Chen, Wensheng Zhang
**arXiv:** [2612.19314](https://arxiv.org/abs/2612.19314)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV); Machine Learning (cs.LG)

We present Robotic Reward-R1, a video-language reward model that reasons before it scores and that replaces the task-specific success classifier in world-model-based policy optimization without any in-domain reward training. Learned world models let Vision-Language-Action (VLA) policies improve by reinforcement learning in imagination, but the reward is still a classifier trained on labeled frames of each target task suite, and this classifier stops working outside the suite it was trained on. Robotic Reward-R1 is a vision-language model trained with Group Relative Policy Optimization (GRPO) to produce chain-of-thought reasoning followed by a five-level progress score, and it is paired with a clip-construction recipe that controls how many frames, and at what resolution, of an imagined rollout the model sees. On RoboRewardBench, Robotic Reward-R1 lowers mean absolute error from 0.597 to 0.499 relative to the supervised RoboReward model of the same size, with the gain concentrated on RoboArena, the subset of real policy rollouts (0.992 to 0.694). Measured against simulator ground truth on LIBERO, Robotic Reward-R1 detects success with 87.5%, 93.8%, and 71.9% accuracy on three task suites it has never seen, whereas a classifier trained on a different suite is at chance (44-51%); used as the reward inside a video world model on LIBERO-Spatial, it yields the same policy success as the in-domain classifier (60.0% vs. 60.3%). Clip construction is decisive: showing the model 8 frames at 256 px recovers 9% of true successes, and showing it 33 frames at 512 px recovers 83%.

---

## 22. Don't Retrain, Re-Frame: Kinematic Re-Anchoring as a Geometric Interface for Spatial Generalization of Frozen VLAs

**Authors:** Wenxuan Hu, Zhiguo Zeng
**arXiv:** [2612.22954](https://arxiv.org/abs/2612.22954)
**Categories:** Robotics (cs.RO)

Dual-system robot architectures pair a slow planner (System 2) that knows what to manipulate and where it is with a fast vision-language-action (VLA) policy (System 1) that knows how. VLAs fine-tuned from a few demonstrations fail when an object is moved from its demonstrated position, yet current interfaces carry no coordinate frame, require training the low-level policy, or take the skill away from it. We propose a geometric interface. Once per episode, System 2 sends the identities of the grasped object and the placement target and their offsets from the demonstrated positions. System 1 is the frozen VLA inside a test-time kinematic re-anchoring wrapper that maps the policy's state and images into the training frame, maps its actions back through the robot's kinematics, and hands the anchor from the object to the target as transport progresses. The interface is training-free and model-agnostic; with real images it adds under 1% to per-step latency. On LIBERO-PRO's pure position shifts of 7-28 cm, the state-reading pi0.5 rises from 335 to 713 of 750 scenes (95%) when a consistent view is synthesized from one fixed camera with true masks and offsets, and to 706 with deployable perception and no large language model (LLM). Under the official LIBERO-PRO position protocol, which swaps objects, true offsets raise the same policy from 269 to at least 1151 of 2000 episodes with simulator-rendered training-frame views, and a state-free pi0.5 from 692 to 1133 with real images; on a simulated 5-DoF arm, with such views, they raise a single-position SmolVLA from 26 to 235 of 256. Offset errors of 5 mm caused no measurable loss. On an agentic harness's scenes, a two-call harness on the interface solves 10 of a step-by-step planner's 17 at a twentieth of its LLM cost. Geometric messages are a training-free first tier for frozen VLAs, to try before step-by-step planning.

---

## 23. Progress-aware Visual Token Pruning for Efficient Vision-Language-Action Manipulation

**Authors:** Wentao Huang, Jie Liu, Joaquin Vanschoren
**arXiv:** [2612.22290](https://arxiv.org/abs/2612.22290)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) models have shown great promise for embodied AI, yet repeatedly processing hundreds of visual tokens during robot execution incurs substantial computational overhead. Existing pruning methods reduce this cost by retaining task-relevant visual tokens and discarding irrelevant ones. However, the retention priority of task-relevant evidence changes with execution progress, particularly in long-horizon manipulation involving multiple subtasks. To address this issue, we introduce ProgPrune, a training-free method that adapts visual-token pruning to execution progress. Specifically, ProgPrune first parses instructions into ordered subtasks and uses execution feedback to track the active subtask and its execution phase. Guided by this progress, ProgPrune dynamically prioritizes visual tokens relevant to the active subtask over those associated with completed or future subtasks. This allows task-relevant but currently unnecessary tokens to be pruned, while full-instruction guidance preserves global context. As decoder representations evolve, we introduce Fresh-QK to recompute progress-aware token relevance at successive pruning layers. This keeps later pruning decisions from relying on outdated relevance estimates, without additional forward passes. Experiments on LIBERO, SimplerEnv, and CALVIN across multiple VLA architectures show consistent 1.20--1.44$\times$ speedups improvement with competitive task success rate. Notably, ProgPrune achieves particularly strong efficiency on long-horizon tasks (e.g., LIBERO-Long and CALVIN), demonstrating its effectiveness of progress modeling in visual token pruning.

---

## 24. KA-VLA: A Kinematics-Aware Vision-Language-Action Model for Cross-Embodiment Transfer

**Authors:** Bing Huang, Xin Deng, Liulong Ma, ..., Yu Zhu, Yusheng Mu
**arXiv:** [2612.22208](https://arxiv.org/abs/2612.22208)
**Categories:** Robotics (cs.RO)

Learning from diverse robot embodiments requires VLA models to capture both shared manipulation skills and embodiment-specific kinematics, making effective representations of robot structure important for policy learning and cross-embodiment generalization. We propose KA-VLA, a kinematics-aware vision-language-action model that explicitly conditions action generation on robot morphology. At its core is a structure encoder that uses the Product-of-Exponentials (POE) formulation to encode diverse robot kinematics in a shared latent space. Pretrained on synthetic embodiments with forward and inverse kinematics objectives, the encoder learns structural representations that are combined with joint states to form joint-level kinematic tokens. These tokens provide explicit structural and state information alongside visual and language inputs, enabling the policy to incorporate the target robot's kinematics without target-policy fine-tuning. The learned representation generalizes to unseen robot morphologies. On X-RoboTwin, KA-VLA raises held-out-target success from 54.3% to 64.3%, exceeding a baseline trained with target-robot demonstrations (60.0%). Multi-embodiment mid-training further increases success to 68.6%, demonstrating the benefit of broader robot experience.

---

## 25. Emerge-ICL: A Unified Interaction Context for Robot Use Agent System

**Authors:** Ziyang Chen, Longfei Li, Fan Du, ..., Weijian Deng, Xiu Li
**arXiv:** [2612.22199](https://arxiv.org/abs/2612.22199)
**Categories:** Robotics (cs.RO)

A pretrained vision-language-action (VLA) policy may propose transporting an object even when the preceding grasp fails. A robot-use agent therefore needs to check what happened before deciding how to execute the next action. We introduce RUA-ICL, a framework that uses reference examples and the robot's execution history to guide these decisions. Its unified interaction context records what the robot observes, what action is proposed, what is executed, and what happens afterward. Reference examples show how actions unfold across a task, while online history provides evidence of progress and failures in the current episode. Before execution, the system draws the proposed robot path on the current image. A multimodal agent uses this preview and interaction records to assess the preceding outcome and proposed motion. It then chooses how much of the proposed sequence to execute, makes a local correction, or directly commands a geometric movement. Execution feedback and new observations update the context for later decisions. Both the agent and VLA policy remain frozen; adaptation occurs through context. On ten RoboDojo tasks, \method achieves a mean progress score of 69.90, compared with 62.60 for GPT-as-Policy Hybrid, and reaches 98.3\% success over 2,000 LIBERO episodes.

---

## 26. Emerge-Harness: Harnessing Skill-Specialized VLA for Robot Use Agent System

**Authors:** Peixuan Song, Qingchi Yu, Yezhen Wang, ..., Weijian Deng, Xiu Li
**arXiv:** [2612.22178](https://arxiv.org/abs/2612.22178)
**Categories:** Robotics (cs.RO)

Vision-Language-Action (VLA) models trained on task-level demonstrations must jointly capture task intentions and diverse local manipulation behaviors, making it difficult to explicitly organize, invoke, and selectively improve individual this http URL propose Skill4Harness, a Robot Use Agent (RUA) system that organizes robot capabilities into callable, skill-specific harnesses, each backed by a dedicated VLA expert. Central to our approach is restructuring task-level demonstrations into skill segments with explicit temporal boundaries and semantic labels, which serve as the training data for the corresponding skill experts. Each harness defines a clear execution scope and maps skill-level instructions to local actions. During execution, a main agent interprets the task, decomposes it into steps, and selects and invokes the appropriate skill experts through their harnesses. To further improve individual skills, we collect skill-level trajectory segments during rollouts and combine them with existing demonstrations to update the corresponding experts. This process connects skill execution with targeted policy adaptation, allowing additional interaction data to improve performance at the skill level. Simulation and real-robot experiments evaluate the performance and robustness of Skill4Harness and demonstrate the benefits of incorporating rollout-collected skill segments into subsequent training. By aligning demonstration annotation, expert training, agent invocation, and policy adaptation at the skill level, Skill4Harness provides a unified framework for agent-guided skill composition and iterative improvement.

---

## 27. Think Faster, Act Better: Scaling Down Tool-Free Robot-Use Agents

**Authors:** Dengming Zhang, Jun-Tao Tang, Kengyi Wang, ..., Yilin Yang, Mingda Chen
**arXiv:** [2612.21840](https://arxiv.org/abs/2612.21840)
**Categories:** Robotics (cs.RO)

Tool-free robot-use agents (RUAs) enable vision-language models (VLMs) to control robots directly without relying on auxiliary tools. Despite their promising generalization capabilities, achieving effective tool-free robot use with compact models remains challenging, limiting their practical deployment. We present TurboRUA, a framework for scaling down tool-free RUAs while improving both performance and efficiency. Our approach combines supervised fine-tuning on diverse teacher, expert, and student trajectories, online reinforcement learning with task progress and efficiency signals, and test-time context management for long-horizon interactions. Our 4B model requires only 344 A100 GPU-hours of training, nearly 76% less training compute than existing approaches, and achieves a state-of-the-art success rate of 74.7% on LIBERO among 4B RUAs, including both tool-free and tool-augmented approaches. It also slightly surpasses 27B PEAR (74.4%) while running 3.6x faster on a single consumer GPU. Moreover, TurboRUA outperforms both larger tool-free RUAs and similarly sized tool-augmented RUAs under unseen perturbations and instruction paraphrases. Further analysis reveals that tool-free reasoning facilitates self-correction and failure recovery, whereas external tool calls can reinforce and propagate upstream errors. Our findings demonstrate that compact tool-free RUAs can think faster and act better while requiring substantially less training compute.

---

## 28. Policy-Conditioned Agentic Teaching: LLMs as Teachers that Improve VLA Performance at the Competence Frontier

**Authors:** Shengkai Sun, Baobin Zhang, Zonghao Guo, ..., Ziming Wang, Wanjin Feng
**arXiv:** [2612.21809](https://arxiv.org/abs/2612.21809)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) policies often struggle to generalize beyond their training demonstrations, whereas large language model (LLM) agents can now solve manipulation scenes in simulation through structured tool calls. However, existing data generation pipelines ignore the learner, and policy-as-a-tool frameworks assist only at execution time without improving the policy itself. We introduce Policy-Conditioned Agentic Teaching (PCAT), an iterative paradigm in which an LLM teacher adapts demonstration collection to the student policy's rollouts and evolving capabilities. We instantiate PCAT with the Frontier Teacher Agent (FTA), which converts agentic repairs into trainable demonstrations via clean re-execution and replay verification while enriching data through constrained multi-solution collection. Across three domain-randomized bimanual tasks in RoboTwin, two rounds of PCAT raise the average success rate of {\pi}0.5 from 12.7% to 29.7%. Ablations confirm that adapting teaching to the student's shifting capabilities is essential for iterative improvement. PCAT also improves an Action Chunking with Transformers (ACT) policy, providing initial evidence of cross-architecture applicability. These results show that PCAT turns general-purpose agentic problem solving into learnable demonstrations for stronger held-out generalization.

---

## 29. GET-VLA: Grounded Execution Tokens for Compact Vision-Language-Action Policies

**Authors:** Iok Tong Lei, Ying Jie Yap, Zhidong Deng
**arXiv:** [2612.21757](https://arxiv.org/abs/2612.21757)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

A task instruction stays the same while a robot's next action changes with the scene. How should a compact policy learn an action-conditioning representation that retains the task goal and captures information relevant to subsequent observations? We introduce Grounded Execution Tokens (GET), a continuous execution interface jointly shaped by task discrimination and spatial future-feature prediction. Both objectives supervise the same observation-and-instruction-conditioned tokens used for action generation, coupling task information and predictive learning to control through a compact representation. GET updates at each policy query and requires no execution-stage annotations or generated subtask descriptions. The auxiliary prediction heads are used only during training. Built on XS-VLA, GET-VLA achieves 92.75% mean success across two training seeds on LIBERO, 2.50 percentage points above XS-VLA's reported two-seed mean, with one policy jointly trained on 40 tasks. Component ablations support jointly supervising the action-conditioning interface, while token interventions show that the policy uses GET and benefits from updating it during execution.

---

## 30. ActAlign: Action-Aware Representation Alignment for Generalizable Vision-Language-Action Models

**Authors:** Yiyuan Yang, Guodong Long, Xiangpeng Yang, ..., Qinghua Lu, Jing Jiang
**arXiv:** [2612.21677](https://arxiv.org/abs/2612.21677)
**Categories:** Robotics (cs.RO)

Inspired by the success of vision-language models (VLMs), vision-language-action models (VLAs) have been proposed to extend pretrained VLMs to embodied decision-making with action prediction heads by training on robot data. However, generalization remains a key challenge for VLAs, particularly under out-of-domain distribution shifts. Existing methods mainly exploit the inherited visual-language understanding ability of VLMs for object- or semantic-level generalization, but often struggle with action-related generalization, such as variations in robot initial states and camera views. We attribute this limitation to the representation gap between VLM pretraining and VLA requirements: VLMs learn object- and semantic-centric representations, while VLA tasks require action-aware representations that capture discriminative action-related information. To bridge this gap, we propose ActAlign, a method for learning action-aware representations without additional annotations. First, ActAlign leverages action embeddings as dense supervision to explicitly align VLM representations with action-aware structures through a decoder-based reconstruction objective. Second, it shares the action decoder between the alignment module and the diffusion action head, combining representation alignment and action generation within a unified action-aware latent space for better generation. Extensive experiments on simulation and real-robot benchmarks show that ActAlign improves VLA performance and generalization.

---

## 31. CAPE-VLA: Correntropy-Based Progressive Robust Learning for Continuous-Action VLA Models

**Authors:** Dakai Wang, Shuanghao Bai, Lei Xing, ..., Yicong He, Badong Chen
**arXiv:** [2612.21666](https://arxiv.org/abs/2612.21666)
**Categories:** Robotics (cs.RO)

Vision-Language-Action (VLA) models remain vulnerable to multi-source perturbations, including visual degradation, action disturbances, and environmental changes, which can impair closed-loop execution during deployment. Training with heterogeneous perturbations introduces two challenges: complex perturbations may interfere with nominal skill acquisition, while extreme residuals may dominate optimization under quadratic objectives. We propose CAPE-VLA, a training framework that jointly regulates perturbation exposure and residual influence. Action-Chunk Maximum Correntropy Criterion (AC-MCC) applies a position-wise correntropy penalty that preserves locally quadratic supervision while providing bounded, redescending influence in residual space. Structured Robust Curriculum Training (SRCT) progressively introduces atomic and compositional perturbations after clean behavior acquisition, followed by clean-dominant recovery. Furthermore, we theoretically establish that SRCT modulates the residual-gradient bound of AC-MCC through perturbation exposure, providing a principled basis for balancing perturbation robustness and nominal task performance. Experiments on LIBERO show that AC-MCC improves clean-task performance across Transformer-, diffusion-, and flow-matching-based policies. With a Qwen-$\pi_0$ backbone, CAPE-VLA improves average task success rates from 33.3\% to 86.0\% under ten medium-severity atomic perturbations, from 39.9\% to 94.0\% under seven low-severity compositional perturbations, and from 59.3\% to 85.2\% under six low-severity held-out perturbations, while maintaining a clean-task success rate of 96.8\%. Real-robot experiments across four manipulation tasks and four perturbations show an improvement from 26.6\% to 65.6\%. CAPE-VLA requires no modification to the inference-time architecture.

---

## 32. Beyond Force History: Coupled Force-Displacement Encoding and Active Probing for Contact-Rich VLAs

**Authors:** Xuyu Fan, Jiaqi Fan, Jiarui Zhang, Xu Li, Yili Fu
**arXiv:** [2612.21396](https://arxiv.org/abs/2612.21396)
**Categories:** Robotics (cs.RO)

Robots rely on force feedback for manipulation when contact is hard to observe. Yet policies interpreting force history in isolation overlook end-effector motion under load. Initial resistance buildup and end-travel jams can generate nearly identical short force trajectories despite requiring opposite actions. For a button-pressing robot, releasing before the click fails the press, while pushing a jammed button risks damaging the mechanism. To address this, we develop a vision-language-action (VLA) policy that relates the force a robot feels to the motion it achieves. Starting at contact onset, the policy jointly encodes wrist force and torque with measured end-effector displacement in its first temporal layer, preserving how load and motion evolve together. For contact regimes where passive observations remain ambiguous, the controller triggers a brief, task-specific probe via observable contact rules, such as unloading and reloading along the contact axis. It stores the resulting response in memory so that the policy can use it even after the probe has left the observation window. We evaluate the policy on five simulated manipulation tasks and analyze held-out trajectories from a Flexiv robot. In simulated wiping, first-layer coupling increases the fraction of time within the target force range by over 41 percentage points on both in-distribution and out-of-distribution tests compared with matched separate encoders. On the Flexiv trajectories, coupled pretraining reduces five-step displacement prediction MSE by 48.7% relative to force-only pretraining. When a simulated button is jammed beyond recovery, the policy with active probing and memory achieves a qualified safe exit in 73.3% of trials, compared with 35.6% for its passive counterpart. Code and models will be released to facilitate future work. this https URL

---

## 33. Which VLAs Learn a Grasp That Transfers to New Object Positions?

**Authors:** Zhengcheng Shen, Florian Fleckner, Jiaming Wang, ..., Jens Lambrecht, Linh Kastner
**arXiv:** [2612.21161](https://arxiv.org/abs/2612.21161)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) models are commonly evaluated end to end, where one policy must locate the target, reach it, grasp it, and complete the task. When such a policy fails under a distribution shift, the final score does not reveal which part of this chain failed. For instance, on the position swap of LIBERO-PRO, eight policies that achieve 96.8 to 100% on LIBERO-Object fall to 0 to 18%, and this collapse does not show whether their grasping ability itself fails to generalize. To isolate this ability, we introduce Sketch, a modular evaluation harness that grounds the target, moves the gripper next to it, and leaves only the grasping stage to the evaluated policy. When only the pick is delegated to the policy, final benchmark task success ranges from 21% to 87%. Moreover, six of the eight policies encode the robot's location more strongly than the target object, which suggests that position-dependent shortcuts contribute to poor transfer. Across models, stronger target-directed motion is associated with higher transfer performance in the harness. For $\pi_{0.5}$, the transferable grasp is acquired within about two epochs of fine-tuning and can be learned from about five demonstrations per object. A real-robot experiment shows the same pattern, since the policy grasps an object at unseen positions when initialized nearby, even when it fails to reach those positions from the ready pose. Thus, end-to-end failure does not imply failure of the learned grasp skill, and modular evaluation can reveal transferable abilities that conventional benchmarks hide.

---

## 34. SemAct-VLA: Causal Mask-to-Action Tuning for Online Target Rebinding

**Authors:** Haozhe Wang, Jintao Cheng, Yipu Zhang, ..., Jianyuan Ni, Xiaoyu Tang
**arXiv:** [2612.21044](https://arxiv.org/abs/2612.21044)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) policies encode the manipulation target implicitly inside a language-conditioned action process. Consequently, updating an instruction after motion has begun may change the recognized phrase without revising the object that the policy is already acting toward. We introduce SemAct-VLA, which externalizes the active target as a mutable open-vocabulary mask binding and causally tunes the VLA Action Expert to obey this binding. Training first anchors complete manipulation skill with successful trajectories, then uses exact-state post-switch trajectories that pair updated masks with object-specific or mask-referential instructions. At runtime, a refreshed mask replaces the old binding and the policy regenerates an action chunk from the current state. We also introduce SemRef-Target, a controlled RoboCasa protocol that forks one serialized event state into Hold, ReBind, and ReMask branches, separating grounding, target commitment, and downstream manipulation. On SemRef-Target, SemAct-VLA reaches 51.9% updated-target first-grasp accuracy and 31.2% strict success. All methods share the same $\pi_{0.5}$ backbone, demonstrations, event states, and action re-query rule, while mask-conditioned methods additionally share the same target proposals.

---

## 35. RTGR: Request, Teach, Ground, and Reuse for Agentic Robot Skill Learning through Kinesthetic Teaching

**Authors:** Wonjun Jo, Yohan Park, Nam Hyeon-Woo, In So Kweon, Tae-Hyun Oh
**arXiv:** [2612.20904](https://arxiv.org/abs/2612.20904)
**Categories:** Robotics (cs.RO)

LLM-based coding agents operate robots by automatically generating, executing, and reusing skill code. It discovers the useful motion skill through trial and error. However, there are challenges in real-world scenarios, where obstacles and the robot's own physical constraints require specific motions that agents struggle to discover. In this case, human's direct physical guides to the robot can be a direct supervision as Kinesthetic teaching, but demonstrating an entire task is labor-intensive and yields scene-specific trajectories, i.e., overfit. To effectively leverage Kinesthetic teaching, we present RTGR (Request, Teach, Ground, and Reuse), an agentic framework that requests teaching for failed task segments and converts measured robot motion into reusable skill code. Candidate motions undergo planning and collision checks before execution; repeated planning refusals trigger a demonstration request for the failed action. RTGR encodes demonstrated relative motion in callable skill functions, separating stored motion measurements from scene-dependent inputs. These functions generate motion targets from current observations while preserving the measured motion relations. The resulting skills are validated through autonomous execution and stored for reuse. In real-world experiments, RTGR substantially improves task success under physical constraints and enables the reuse of learned skills across novel placements and objects. Project page: this https URL

---

## 36. "Subtask Is All You Need" (and some more): A Subtask-Conditioned Control DiT for Robot Manipulation on VLABench

**Authors:** Amrit Lal Singh, Smarak Kanjilal
**arXiv:** [2612.20742](https://arxiv.org/abs/2612.20742)
**Categories:** Robotics (cs.RO)

RageVLA 2.0 succeeds in 60.1% of the 2,460 episodes of the full VLABench test, the highest average among the published systems we compare with and the highest cross-category success among them (56.3%). It does so with a controller that trains only about 0.3 B parameters on its test-time path, where comparable systems report 1.7 to 10.5 B. The idea is to keep planning and control apart and to join them through one small interface, the subtask: a step kind, a named object and a named destination. A frozen 27 B vision-language model reads the scene once per episode and writes the plan without ever writing a coordinate, and perception from three fixed cameras binds each name to a 3-D position. Control DiT then executes one subtask at a time. A perception aligner compresses the wrist and scene images into 68 query tokens, 36 of them supervised by simulator labels. An action aligner that never sees a pixel combines these tokens with the two positions and the step kind to predict the next grasp or release pose, and a flow-matching DiT turns that prediction into the motion. Rules on the robot's state, backed by a learned held-object check, decide when each step is done. The split also makes failures readable: when the plan and its binding are right the controller succeeds in 77% of episodes, and when they are wrong in 4%.

---

## 37. Nav-RUA: A Robot-Use Agent for Generalized Navigation Tasks

**Authors:** Lei Zhang
**arXiv:** [2612.20497](https://arxiv.org/abs/2612.20497)
**Categories:** Robotics (cs.RO)

A practical indoor service robot must handle diverse, sequential requests -- mapping an unfamiliar home, recalling a previously observed object, searching for a new target from scratch, or following natural-language route instructions -- without retraining per task or discarding spatial knowledge between sessions. We present Nav-RUA, a training-free Robot-Use Agent harness that unifies all four navigation behaviors on a single frozen vision-language model (DeepSeek-V4.1-Flash) over a shared Model Context Protocol (MCP) tool server and a reloadable, per-scene Persistent Scene Atlas. Unlike isolated single-task pipelines, Nav-RUA treats spatial memory as cross-task knowledge constructed in two parallel layers inside one canonical-frame SQLite database: a metric-topological layer (log-odds occupancy grid and Generalized Voronoi Diagram frontiers) and a semantic keyframe layer (4D spatially hashed RGB-D keyframes asynchronously annotated with rooms and points of interest by a non-blocking FIFO VLM worker). Evaluated zero-shot with cleared maps per episode, the exact same harness reaches 63.0% SR / 40.2 SPL (3.84 m geodesic NE) on R2R-CE OpenNav-100 and 58.0% SR / 24.8 SPL on 100 MP3D ObjectNav episodes under our custom subset protocol. In a separate sequential ObjectNav run, the agent queried a retained scene atlas in all 89 episodes with a pre-existing map and inspected stored RGB keyframes in 81 of them. We further report offline action-budget sensitivity, exact outcome diagnostics, and a balanced visual failure audit distinguishing genuine agent errors from potential benchmark mismatches.

---

## 38. VLAlign: Bridging Navigation and Manipulation through a Learned Alignment Model

**Authors:** Xinyu He, Junxi Lai, Yongxi Huang, ..., Cewu Lu, Panpan Cai
**arXiv:** [2612.20474](https://arxiv.org/abs/2612.20474)
**Categories:** Robotics (cs.RO)

Manipulation policies learned through imitation learning excel at dexterous tasks. However, in a mobile manipulation system, navigation rarely guarantees suitable initialization states for downstream manipulation. We introduce VLAlign, a model for last-mile alignment that predicts policy-compatible whole-body initialization states from multi-view RGB observations and task instructions. VLAlign learns directly from manipulation demonstrations without additional policy rollouts. It integrates pretrained geometric and semantic representations through multilevel Global Fusion with bidirectional feature interactions and auxiliary geometric supervision. Experiments in simulation and real-world environments demonstrate consistent improvements over strong baselines across seen and unseen scenes, with only 1.80 s mean inference time. Beyond improving manipulation success, VLAlign further enables novel compositions of learned skills through repeated last-mile alignment and steering the behavior of frozen manipulation policies by controlling initialization states, without policy retraining.

---

## 39. Learning Where to Look: Privileged Observation-Goal Distillation for Active VLA Manipulation

**Authors:** Jingzhou You, Cong Wan, Renbin Zhu, ..., Chenfei Xu, Yihong Gong
**arXiv:** [2612.19612](https://arxiv.org/abs/2612.19612)
**Categories:** Robotics (cs.RO)

Existing vision-language-action (VLA) policies primarily rely on passive visual observations, which may lack the evidence required for manipulation when targets are occluded or outside the field of view. We propose Privileged Observation-Goal Distillation (POGD), a framework that equips pretrained VLA policies with active wrist-camera viewpoint adjustment. During training, a teacher uses privileged RGB-D and geometric information to predict observation goals, while a student learns to infer these goals from wrist images, proprioception, and motion history through demonstration supervision and goal-level distillation. The student learns where to look rather than imitating teacher actions: predicted goals guide short-horizon viewpoint adjustments, while a separate manipulation branch learns task execution from demonstrations. By transferring privileged perception into deployable active observation, POGD acquires task-relevant visual evidence in a closed loop before manipulation, without additional cameras or privileged inputs at deployment. Across four RoboTwin scenarios, POGD improves average task success from 24.50% to 42.25% over fine-tuned {\pi}0.5. Controlled experiments show that privileged information improves goal prediction and task performance beyond non-privileged teacher supervision. Real-world experiments further validate the framework in deep-container retrieval and out-of-view grasping.

---

## 40. One Set, Every Step: Horizon-Resolved Token Pruning for Vision-Language-Action Models

**Authors:** Jing Li, Hongyu Qu, Rongxing Ding, ..., Xiangbo Shu, Jinhui Tang
**arXiv:** [2612.21026](https://arxiv.org/abs/2612.21026)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Robotics (cs.RO)

Action-chunk vision-language-action (VLA) models predict multiple future actions per inference, yet dense visual tokens remain costly during closed-loop control. Existing pruning methods typically select a shared token set based on global or aggregate relevance, overlooking individual future steps. Our analysis shows that visual relevance is highly similar across nearby steps but becomes less similar as the step gap grows, while global rankings miss some step-specific high-relevance tokens. To address this gap, we introduce HorizonPrune, a training-free, horizon-resolved visual token pruning framework combining future-step coverage selection with visual evidence maintenance. Specifically, Future-Action Coverage Selection (FAC) retains a globally important core and greedily selects complementary tokens to reduce step-wise coverage deficits under a fixed budget. To support this selection, Risk-Guided Candidate Refresh (RGCR) mitigates premature candidate loss through risk-triggered dense keyframe propagation while enabling earlier pruning during stable low-risk periods. Cross-Frame Evidence Revalidation (CFER) further matches historical compensation evidence to current-frame tokens, temporarily protecting matched candidates for FAC revalidation. On LIBERO, HorizonPrune incurs 5.44ms of pruning overhead while reducing LLM-and-control latency by 40.90ms. Across LIBERO and SimplerEnv, HorizonPrune improves average success rates with 1.47x and 1.45x inference speedups, respectively, while reducing Transformer-backbone FLOPs to 30% of the unpruned models. Real-world evaluation further shows a 1.62x policy inference speedup with comparable task success.

---

## 41. DriveRSI: Recursive Self-Improvement of World Action Models for End-to-end Autonomous Driving

**Authors:** Zhenjie Yang, Xinqi Wang, Haochen Tian, ..., Shaofeng Zhang, Xiaosong Jia
**arXiv:** [2612.22613](https://arxiv.org/abs/2612.22613)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

World action models (WAMs) generate ego trajectories together with future scene dynamics, enabling them to anticipate the consequences of driving decisions. However, existing WAMs do not use their imagination for self-improvement: it serves only action generation, and post-training in driving relies on external rewards derived from hand-designed rules or separate simulators. Inspired by recursive self-improvement (RSI) in LLM-based agents, we present DriveRSI, an RSI framework built around a single WAM with a mixture-of-transformers (MoT) architecture. The WAM uses role-specific transformer weights and a joint attention for three roles: a policy that proposes candidate trajectories, a simulator that imagines the future associated with each trajectory, and an evaluator that assesses each candidate together with its imagined future. DriveRSI improves itself iteratively through a failure-set-driven two-step process: Failure Mining and Joint Post-Training. Specifically, it first probes the model on the training scenes and collects those on which it still fails, and then post-trains the policy on these scenes with Group Relative Policy Optimization (GRPO), while the evaluator is trained jointly with the policy on the same candidates and corresponding imagined futures. Each round re-selects the failure sets, increases the exploration strength and refines the evaluator, so that the model also improves its own improvement process. With a single trajectory and no video generation at inference time, DriveRSI achieves state-of-the-art (SOTA) results on four benchmarks: NAVSIM navtest with 92.1 PDMS (v1) and 91.8 EPDMS (v2), navhard with 40.1 two-stage EPDMS, and HUGSIM with a zero-shot closed-loop HD-Score of 45.1.

---

## 42. CP-VLA: Coding Prior-Guided Visual Token Pruning for Efficient Vision-Language-Action Models

**Authors:** Lei Xiong, Zihao Ren, Jinyu Qiu, ..., Chaofan He, Shuyuan Zhu
**arXiv:** [2612.22363](https://arxiv.org/abs/2612.22363)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Robotic manipulation with vision-language-action (VLA) models requires efficient inference over multimodal inputs, yet processing dense visual tokens increases computational cost. Existing training-free pruning methods often rely on model-internal computations, such as attention statistics or feature similarity, to estimate token importance. Meanwhile, visual signals must be compressed via a video codec before being fed into VLA models. Video codecs such as High Efficiency Video Coding (HEVC) encode spatial structure through coding unit (CU) partitions, providing a potential signal for token selection without additional neural computation. Motivated by this observation, we propose CP-VLA, a training-free visual token pruning framework guided by coding priors. CP-VLA extracts CU partition depths from HEVC streams and aligns them with the visual token grid to obtain patch-level scores. It then combines depth-based ranking with a spatial coverage constraint to select tokens before they enter the VLA backbone. A fallback mechanism preserves the full visual input for keyframes and when coding priors are unavailable or unreliable. Experiments on four LIBERO suites demonstrate that CP-VLA reduces inference latency (e.g., $1.81\times$ speedup on OpenVLA-OFT) while maintaining competitive task success rates relative to existing pruning baselines.

---

## 43. Degradation-Aware HRSI-Guided DSM Super-Resolution with Bidirectional Cross-Scale Interaction and Anisotropic Diffusion

**Authors:** Zhihua Hu, Shihao Zhao, Kao Zhang, ..., Feng Jiang, Yuxuan Liu
**arXiv:** [2612.21763](https://arxiv.org/abs/2612.21763)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Digital surface models (DSMs) are widely used for urban 3D reconstruction, but low-resolution DSMs (LRDSMs) often lack fine geometric details. High-resolution remote sensing imagery (HRSI) can help recover these details. However, spatially varying blur, elevation errors, and geometric information loss make HRSI-DSM fusion, cross-scale interaction, and boundary preservation difficult. To address these problems, we propose DA-GDAD, a degradation-aware HRSI-guided DSM super-resolution framework. Specifically, the Multi-Scale Geometry-Aware Degradation Estimator (MGDE) predicts scale-specific degradation maps to guide adaptive HRSI feature injection. Bidirectional Degradation-Aware Cross-Scale Interaction (BDCSI) uses adjacent-scale feature differences and degradation estimates to exchange complementary information across scales. Finally, HRSI-Calibrated Anisotropic Diffusion (HCAD) combines learned HRSI-DSM structural guidance with calibrated HRSI feature gradients to suppress local surface fluctuations while preserving elevation boundaries. Experiments on SWISS, Potsdam, and Vaihingen show RMSE reductions of 10.1%-32.0%, 5.6%-35.4%, and 10.4%-36.8%, respectively, compared with other learning-based methods. DA-GDAD also reduces building-boundary position error by 11.0% and improves elevation-profile SSIM by 10.6%. It consistently achieves the lowest RMSE under different degradation conditions.

---

## 44. LaVLA: Learning Latent Reasoning from Evidence-Action Links in Autonomous Driving

**Authors:** Dongqian Guo, Yucheng Zhou, Xingtai Gui, ..., Jianfei Yang, Jianbing Shen
**arXiv:** [2612.21471](https://arxiv.org/abs/2612.21471)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Explicit Chain-of-Thought (CoT) reasoning can improve trajectory planning in autonomous driving, but generating reasoning text before the trajectory adds decoding overhead. Latent CoT avoids this text generation, yet uniform reconstruction of full traces does not distinguish their content by planning relevance. We propose LaVLA, a method for learning latent reasoning through supervision construction, decoder capacity control, and evidence-oriented reconstruction. By sampling reasoning traces and trajectories for the same scenes, we find that a higher proportion of evidence-action links, which connect visual evidence to ego actions or driving constraints, is associated with better planning. We construct supervision traces centered on these links. A capacity-based analysis and controlled experiments motivate a lightweight decoder, as larger decoders in this comparison reduce reconstruction loss yet worsen planning. Token-level analysis further shows that uniform reconstruction can emphasize tokens receiving little benefit from the correct latent input. We therefore weight reconstruction toward tokens that are difficult to predict with mismatched latents but recoverable with the correct scene's latents. Experiments on NAVSIM, PAI-AV, and AlpaSim evaluate autoregressive and planner-based trajectory outputs, achieving competitive results. LaVLA requires neither future-frame visual supervision during training nor explicit reasoning-text generation at inference.

---

## 45. ArtRL: Adaptively Rewriting Tasks Online for Agentic RL

**Authors:** Yichuan Wang, Zhifei Li, Fangzhou Zhao, ..., Matei Zaharia, Joseph E. Gonzalez
**arXiv:** [2612.21970](https://arxiv.org/abs/2612.21970)
**Categories:** Machine Learning (cs.LG)

Agentic reinforcement learning (RL) on long-horizon tasks is now a key stage of LLM training. As the policy improves, more fixed tasks become trivially solved, while those out of reach stay unsolved; neither provides a learning signal, and performance plateaus. We introduce ArtRL (Adaptively Rewriting Tasks Online for Agentic RL), a new paradigm in which every training task adapts its difficulty to the policy. When a task gives no signal, a coding agent reads its rollouts and rewrites the task's instruction, environment, reference solution, and verifier. Yet doing this well online is hard: each rewrite must exercise a real skill, match the policy's ability, and stay correctly graded, without stalling training. ArtRL meets this with four designs: trace-guided rewriting adds scaffolding where attempts get stuck and real domain requirements where all pass; two-level task memory, spanning each task's history and results on other tasks, calibrates difficulty; decoupled verification has a second agent write the verifier blind to the reference solution, so it checks what is asked, not how; and asynchronous task refresh runs alongside RL, adding zero wall-clock time. With RL alone (no SFT) on only 1,235 seed tasks, ArtRL lifts Qwen3.5-9B from 22.2% to 40.2% on Terminal-Bench 2.1, more than doubling the gain of fixed-task RL (31.0%) and setting open-source SOTA at this scale, with over 4x the gain of Tmax-9B, trained on 15K tasks (26.5%). On 35B-A3B and 122B-A10B, it rises from 31.7% and 42.9% to 46.1% and 56.0%, while fixed-task RL stalls at 39.6% and 50.8%. Gains transfer to held-out coding, enterprise, and other benchmarks and unseen harnesses, with the least reward hacking on a reward-hacking benchmark. ArtRL turns training data from a fixed input into a living part of the loop: AI agents rewrite the tasks that train other agents, a concrete step toward recursive self-improvement (RSI).

---

## 46. IndoorUAV-v2: Benchmarking Indoor Vision-Language UAV Navigation at Larger Scale and Higher Fidelity

**Authors:** Yu Liu, Bosijin Zhang, Hubert Lim, ..., Manni Cui, Zhouhui Lian
**arXiv:** [2612.20084](https://arxiv.org/abs/2612.20084)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

Enabling UAVs to follow natural-language instructions and navigate safely through complex indoor environments remains a challenge. Although IndoorUAV provides an initial benchmark for indoor aerial vision-language navigation (VLN), its limited scene diversity and data scale, together with the absence of collision and aerodynamic modeling, restrict realistic training and evaluation. This paper introduces IndoorUAV-v2, a large-scale benchmark that combines diverse realistic indoor environments with physics-based flight simulation. Specifically, 10,000 indoor scenes are reconstructed using 2D Gaussian Splatting and paired with metric-aligned collision geometry. These scenes are integrated into Unreal Engine 5 to support continuous six-degree-of-freedom flight dynamics and rigid-body collision detection. An automated data construction pipeline further generates 2.7 million long-horizon, cross-region VLN tasks and 3.1 million fine-grained vision-language-action (VLA) tasks, accompanied by hierarchical instruction annotations. By integrating route planning with action execution, NavMaster is proposed as a competitive baseline that couples a high-level multimodal route planner with an action-level arbitration policy. Extensive experiments evaluate and compare NavMaster with representative navigation methods on the proposed benchmark. The results reveal persistent difficulties in precise instruction following and collision-free flight under continuous dynamics. To our knowledge, IndoorUAV-v2 is the largest dataset to date for indoor vision-language UAV navigation, providing a scalable testbed with greater scene diversity and physical fidelity for training and evaluation. Our code and data will be publicly available.

---

## 47. Ego-MINT: Learning Generalist Manipulation Policies from Ego-Centric Human and Robot Data

**Authors:** Renming Huang, Junxi Lai, Panpan Cai, Cewu Lu
**arXiv:** [2612.19892](https://arxiv.org/abs/2612.19892)
**Categories:** Robotics (cs.RO)

Training a foundational vision-language-action (VLA) policy across robot demonstrations, human demonstrations, and unlabeled egocentric videos faces embodiment mismatch and asymmetric supervision. Under this heterogeneity, exact trajectories rarely transfer, whereas abstract behaviors do. To this end, we introduce Ego-MINT, trained on 11,128 h of heterogeneous robot and human data. Ego-MINT maps human hands to virtual parallel-jaw grippers, anchors actions in the initial head-camera frame, and encodes videos and actions into a shared coarse-to-fine behavior vocabulary via latent alignment and cross-modal reconstruction. The policy performs next-scale autoregressive behavior-token prediction, trained with adaptive prefixes for videos and full sequences for actions, and uses a flow-matching expert to ground the behavior tokens in continuous actions. Experiments show that Ego-MINT outperforms representative foundation policies such as $\pi_{0.5}$ and GR00T in multi-task learning across LIBERO, RoboTwin, and RoboCasa365 and achieves significantly stronger out-of-distribution performance. Real-robot experiments show that Ego-MINT learns effectively from new human-robot data mixture.

---

## 48. Reasoning, Planning, Action: Physical-structured reasoning and dynamic planning for Articulated Object Manipulation Policy Learning

**Authors:** Yixuan Han, Dan Wang, Xinrui Cui
**arXiv:** [2612.21448](https://arxiv.org/abs/2612.21448)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Robotics (cs.RO)

Manipulating articulated objects requires knowing what to manipulate, how it moves, and further, how it moves over time. Existing Vision-Language-Action (VLA) policies face challenges in articulated object manipulation due to the lack of physical articulation reasoning. In this work, we introduce ArtVLA, a VLA framework that improves the success rate and robustness of articulated-object manipulation policies. To achieve this, we first conduct Structured Articulation Reasoning to recover part-level location and semantics from 2D observations, and then estimate the articulation parameters of the movable part. Leveraging this innovation, our Articulated Dynamic Planning queries these parameters with a sequence of instruction-conditioned future signed joint-angle offsets, producing a dynamic geometric flow. Then, we encode the resulting dynamic plan together with observations, language, proprioception, and action tokens in a unified autoregressive Transformer, to learn a manipulation policy. To evaluate generalization across objects, we build PartNet-Mani, a simulation benchmark generated by an automated pipeline. On the RoboCasa365 articulated subset and PartNet-Mani, ArtVLA raises success by about 14 percentage points over the baseline and shows better training efficiency.

---
