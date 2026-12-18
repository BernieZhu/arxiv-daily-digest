# arXiv Daily Digest — 2026-12-17

**Mode:** direct
**Categories:** cs.AI, cs.LG, cs.RO, cs.CV
**Keywords:** VLA, RSI, RUA, agentic robot, self-improving robot, self-evolving robot, robot harness
**Papers found:** 16

---

## 1. NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses

**Authors:** Chengzhi Liu, Zhuo Liu, Yichen Guo, ..., Yuzhe Yang, Xin Eric Wang
**arXiv:** [2612.25663](https://arxiv.org/abs/2612.25663)
**Categories:** Artificial Intelligence (cs.AI); Computation and Language (cs.CL)

Automated harness optimization is a central research direction in the recursive self-improvement (RSI) of large language model (LLM) agents, aiming to improve agent capabilities through iterative harness modifications without updating model weights. In practice, however, Agent RSI must balance multiple competing objectives, including task utility, safety, token consumption, and tool-call cost. This raises two fundamental questions: (1) Can existing Agent RSI identify the right optimization direction? (2) Once the direction is identified, can it effectively modify the harness to achieve reliable multi-objective gains? To address these questions, we propose \textbf{NavRSI}, a closed-loop framework for multi-objective Agent RSI. The framework uses the evolving Pareto frontier to dynamically guide search, improving underperforming objectives while exploring under-covered trade-off regions. We further introduce \textbf{NavSkill}, a lightweight, evolving skill base that distills per-objective experience from previous successes and failures to guide targeted hook modifications while preserving previous gains. Experiments across four agent benchmarks and five backbone models under matched optimization token budgets demonstrate that our approach outperforms representative baselines in both best-harness overall score and Pareto frontier hypervolume, while exhibiting strong cross-benchmark generalization and robustness to alternative proposers and agent harnesses.

---

## 2. RoVeRSI: Rolling-Verified Recursive Self-Improvement from Noisy Feedback in Batched Data Streams

**Authors:** Hui Liu, Ziwei Wu, Ziwei Dong, ..., Zhiji Liu, Qi He
**arXiv:** [2612.25282](https://arxiv.org/abs/2612.25282)
**Categories:** Artificial Intelligence (cs.AI); Computation and Language (cs.CL); Machine Learning (cs.LG)

Recursive self-improvement (RSI) enables AI agents to revise their own configurations using feedback on their behavior, offering a path to automated improvement with less manual engineering. In industrial systems, this improvement must continue as user needs and operating conditions change. Providing high-quality feedback for such ongoing evolution can require costly human review or specialized evaluation infrastructure. A more natural choice is to leverage feedback that is generated through everyday user and system interactions and can reflect the evolving needs and conditions of the deployment environment. Yet these readily available signals are often noisy, e.g., incomplete, inconsistent, or incorrect. Although many RSI methods have demonstrated gains by repeatedly optimizing agents against reliable feedback on fixed task sets, applying the same process to noisy feedback can reward a modification for reproducing an error in the feedback that motivated it, even when it does not help on subsequent tasks. To tackle the challenge of continual improvement from noisy feedback, we introduce RoVeRSI in this work, a ROlling-VErified workflow for Recursive Self-Improvement. RoVeRSI proposes changes from incoming feedback and evaluates their effects on subsequent tasks that did not inform their generation or selection. Evidence accumulated across these tasks guides merging, while continued verification of merged changes supports their retention, revision, or removal. Both learning and verification use the same noisy feedback stream, without requiring a separate source of clean supervision. Experiments on an internal industrial dataset and a public continual-learning benchmark show that \roversi can evolve incrementally as new batches of noisy feedback arrive, achieving higher held-out performance than the evaluated RSI baselines while preserving most of its clean-feedback gains.

---

## 3. RSIGraph: A Recursively Self-Improving Planner for Scalable Graph Reasoning

**Authors:** Amal Alamri, Jiaming Cui
**arXiv:** [2612.25152](https://arxiv.org/abs/2612.25152)
**Categories:** Artificial Intelligence (cs.AI); Multiagent Systems (cs.MA)

Large language models (LLMs) have demonstrated strong capabilities in mathematical reasoning, yet graph algorithmic tasks remain challenging, particularly as graph size and topological complexity increase. A natural approach is to partition a graph into subgraphs and distribute the resulting reasoning subtasks across a multi-agent system. However, the effectiveness of this divide-and-conquer strategy depends critically on graph partitioning and task decomposition. The structural information needed for reasoning varies with both the graph topology and the query, making a single fixed decomposition strategy poorly suited to diverse tasks. To address this challenge, we propose RSIGraph, a recursively self-improving planner that refines explicit agent skills for graph partitioning through execution feedback. Specifically, the planner produces task-aware partitions, decomposes the original problem into subgraph-specific questions, and assigns these questions to specialized agents for local reasoning. A master agent then combines their outputs with inter-subgraph information to reconstruct the final solution. Through successive rounds of skill evolution, RSIGraph improves how reasoning is organized, reducing the burden on individual agents while preserving the structural relationships required for global inference. Extensive experiments show that RSIGraph consistently outperforms existing methods across diverse tasks and scales, especially on larger instances where direct end-to-end reasoning is less reliable.

---

## 4. SeamPrune: One Visual-Token Pruner for Any Driving VLA

**Authors:** Jiayan Deng, Zhengnan Deng, Peng Xu, Pei Long, Shaohua Wan
**arXiv:** [2612.25979](https://arxiv.org/abs/2612.25979)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Artificial Intelligence (cs.AI)

Driving vision-language-action models spend their inference on thousands of visual tokens. Most existing pruning methods read attention to decide which tokens to drop, which means those language-model layers are already paid; while a fixed rule at the vision-language interface avoids that cost, it does not travel as a trained scorer. SeamPrune learns the score at that interface. An 18,561-parameter MLP reads 14 width-free statistics (11 on single-frame layouts), trained once by distilling a fixed layer-12 attention row; at test time no language-model layer runs before the cut. On all 11,576 NAVSIM scenarios, keeping half and 30% of the visual tokens costs only 0.06 and 0.05 points of Predictive Driver Model Score (PDMS) --- both intervals contain zero, statistically tied with attention-reading SOTA --- while random and uniform pruning at the same budgets lose 5.08 and 4.21 points. The method runs at 1.27x and 1.45x end-to-end (+27%/+45% speedup), the lowest latency of any arm. The same 14-d weights transfer across scale (8B to 2B InternVL, 0.09 points) and family (AutoVLA-3B/Qwen2.5-VL, 0.62 points); on single-frame layouts, where three statistics degenerate, a dimension-aligned 11-d variant runs closed-loop CARLA, where route completion rises by 39 points with driving score unchanged. On three first-person games, with no game data, the same checkpoint posts the highest firing rate of any arm (88.1%, against 39.3% for FastV), and in real-time play the agent it drives moves more smoothly, responds more promptly, and its per-round kills essentially always beat the no-pruning baseline.

---

## 5. LIBERO-Belt: Benchmarking Vision-Language-Action Models When the World Keeps Moving

**Authors:** Jinhyung Kim, Dowon Kim, Jung Min Lee, ..., Sihaeng Lee, Seung Hwan Kim
**arXiv:** [2612.25945](https://arxiv.org/abs/2612.25945)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV); Machine Learning (cs.LG)

In real-world robot deployment, objects are often in motion and the same task repeats, so a policy must act on targets that move. Existing tabletop benchmarks for vision-language-action models mostly run in worlds that hold still. We present LIBERO-Belt, a simulated benchmark that extends LIBERO along two time axes to measure where current models stand. Objects, or their goal container, ride a conveyor belt at controlled speeds, and multi-instance scenes demand repeated cycles under an instruction that does not state the count. Every policy runs as an asynchronous server and is charged its measured inference latency in simulated time. The evaluation of six general-purpose models, two-frame variants, and two models built for moving objects yields three findings. First, a second input frame is the largest single improvement we measure on two of the three models. Second, charged latency changes the ranking of the models. Third, no model generalizes far beyond its training range on either held-out axis. The public $\pi_{0.5}$, finetuned with two differenced-image channels and served on an optimized path, which we call $\pi_{\Delta}$, has the highest mean over the ten evaluation settings, 13.7 points above the strongest VLA baseline, the two-frame $\pi_{0.5}$, with the largest margins on held-out speeds and unseen repetition depths. On a real conveyor belt, $\pi_{\Delta}$ has the most successes of the five deployed policies.

---

## 6. Web-VLA: Pretraining Generalist Vision-Language-Action Models on In-the-Wild Internet Videos

**Authors:** Feng Jiang, YuAn Wang, Yuntian Wang, ..., Jiaqi Liang, Ruihai Wu
**arXiv:** [2612.25745](https://arxiv.org/abs/2612.25745)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV); Machine Learning (cs.LG)

Generalist Vision-Language-Action (VLA) models remain bottlenecked by manipulation data scale and diversity: robot-aligned sources such as teleoperation, handheld interfaces, and curated egocentric recordings ease domain alignment but face high collection cost and limited scene coverage, whereas open Internet videos offer rich objects, scenes, and skills yet consist largely of uncontrolled third-person footage, challenging action supervision extraction and cross-viewpoint, cross-embodiment transfer. We present Web-VLA to systematically investigate whether third-person-rich in-the-wild Internet videos provide effective, complementary supervision for VLA action pretraining. We build an automated curation pipeline integrating coarse-to-fine manipulation clip extraction, 3D hand motion estimation, quality filtering, and distribution resampling to distill 85K hours of pretraining data with explicit action supervision from 1.5M hours of raw videos. Within a unified state-action space, Web-VLA follows a three-stage training paradigm: action pretraining on the 85K-hour Internet corpus, heterogeneous mid-training on open-source egocentric human, real-robot, and simulation trajectories to bridge toward physical robot control, and downstream adaptation via agent-guided recursive self-improvement (RSI) that optimizes multi-source fine-tuning mixtures from task feedback. Ablations show that even atop large-scale egocentric human and robot data, third-person-dominated Internet pretraining yields substantial complementary gains across domain gaps. Web-VLA achieves a 76.22% mean success rate on RoboTwin 2.0 C2R---ranking first among evaluated VLA methods---and consistently outperforms $\pi_{0.5}$ in real-world out-of-distribution evaluations across tabletop arm and dexterous hand platforms. Project page: this https URL.

---

## 7. StreamRUA: Full-Duplex Streaming Robot-Use Agents

**Authors:** Lin Yao, Jian Ma, Junbiao Zhang, ..., Xiaohan Yi, Shizhao Sun
**arXiv:** [2612.26902](https://arxiv.org/abs/2612.26902)
**Categories:** Robotics (cs.RO)

Robot-Use Agents (RUAs) generalize zero-shot across manipulation tasks but idle while generating full plans. Porting sub-second desktop command streaming to 3D robotics fails under time-scale inversion: token streaming finishes in about 0.2 s whereas Line 1 executes for 1.5-3.5 s, leaving queued commands stale whenever objects move, grasps slip, or humans redirect the goal. We present StreamRUA, a line-streaming dual-lane RUA runtime over unmodified OSC_POSE control without privileged state or policy retraining. Built on FlashRUA's perception, reflexes, and frozen pi0.5 interface, StreamRUA validates every buffered line at commit time against live 3D object tracks and proprioception: small drifts trigger silent pose re-binding, larger shifts or overrides close the SSE stream (aclose()) and replan, and a release gate blocks unsupported drops. StreamRUA reaches 290.9 ms post-scan Time-to-First-Motion without thinking, eliminates paced 20 Hz drift invalidations (22 to 0), cuts paced override latency from 8.09 s to 0.41 s, and achieves 63.8% on LIBERO-PRO (80 tasks, 25.7 s), 62.5% on standard LIBERO (40), and 92.0% on RoboSuite 1.5 (25).

---

## 8. GigaBrain-R0: Recursive Self-Improvement-Empowered Online RL for Precise Robotic Manipulation

**Authors:** GigaBrain Team, Angen Ye, Guan Huang, ..., Yun Ye, Zheng Zhu
**arXiv:** [2612.26856](https://arxiv.org/abs/2612.26856)
**Categories:** Robotics (cs.RO)

Precise robotic manipulation requires adapting learned skills to the poses, contacts, and execution errors encountered in deployment. We present GigaBrain-R0, a flexible and effective online reinforcement learning framework for precise robotic manipulation that supports both Human-in-the-Loop (HIL) and Agent-in-the-Loop (AIL), with AIL enabling Recursive Self-Improvement (RSI). For robotic RSI, we use a fixed GPT-6 Astra supervisor to assess task outcomes, reset the scene and robot arm, and handle unexpected states, enabling continuous experience collection and autonomous evolution. GigaBrain-R0 consists of two stages: offline preparation and online learning. During offline preparation, joint action and task-progress supervision establishes a manipulation prior, reusable task features, and progress estimates. Online learning freezes the VLA and progress branch and updates a lightweight actor-critic from new interaction. Training-time real-time chunking (RTC) conditions subsequent action generation on committed commands after online adjustment, allowing inference and execution to overlap. Experiments cover five precise manipulation tasks across multiple robot platforms, including the AgileX PiPER, AgileX PiPER-X, and Maker H01. All reported online runs reach a trailing window of 10 successful attempts, first attained between episodes 27 and 49. As a demonstration of performance, we performed at least 10 consecutive trials for each task, achieving a success rate close to 100% across all tasks. Recorded RSI sequences further demonstrate repeated practice, scene-dependent resets, and exception handling. The results demonstrate that the proposed framework can improve precise robotic manipulation through continuous interaction under both human supervision and autonomous supervision. Training code will be released.

---

## 9. Can Astra Guide a VLA to Solve RoboMME? A Self-Evolving Harness for Memory-Dependent Manipulation

**Authors:** Xingping Chen, Zihao Mo, Yimin Chen, ..., Zhanghui Kuang, Guanbin Li
**arXiv:** [2612.26742](https://arxiv.org/abs/2612.26742)
**Categories:** Robotics (cs.RO)

Robot manipulation often requires information from past observations to guide current actions. We present a self-evolving harness that combines GPT-6 Astra with the official RoboMME GroundSG vision-language-action model (VLA) for memory-dependent manipulation. Astra reasons over task history to determine subgoals and delegates their execution to the VLA. To balance execution autonomy with supervision, Astra assigns execution budgets that specify the maximum number of control steps before the next review, selects robot-state monitors that can trigger earlier review, and directly intervenes when corrective control is needed. Starting from subtask-duration priors, the harness accumulates and revises experience across episodes, progressively informing supervision decisions without updating the VLA weights. Across 800 evaluation episodes spanning all 16 RoboMME tasks, our harness achieves 97.1% success, with 54.9% of control steps executed without additional Astra review. These results demonstrate that high task success can coexist with reduced supervision frequency, highlighting the potential of experience-guided coordination between high-level reasoning and low-level robot control.

---

## 10. Kernel-Guided Optimal Transport for Visual Token Compression in Vision-Language-Action Policies

**Authors:** Haoyuan Guan, Yue Cao, Haojia Gao, ..., Zhuo Zou, Xueqian Wang
**arXiv:** [2612.26459](https://arxiv.org/abs/2612.26459)
**Categories:** Robotics (cs.RO)

Vision-language-action policies process long visual sequences each time they predict a new action chunk. Many tokens describe the same surface and add to prediction cost, while a few patches carry distinct cues about the end effector or target. We propose KGOT-VLA, a training-free method that compresses visual tokens at the input to a frozen policy's language backbone. It probes current visual features with time-aligned action queries from the last prediction adopted by the controller. A joint affinity kernel combines visual similarity and query responses to select complementary anchors and guide optimal transport of source features to them. The compressed visual tokens retain anchor positions and use mass-dependent attention biases. We measure prediction latency on an RTX~4090. At 87.5% pruning on LIBERO, KGOT-VLA speeds up prediction by $1.62\times$ for OpenVLA-OFT and $1.20\times$ for $\pi_{0.5}$. Their success rates are 96.55% and 95.75%, compared with 97.00% and 96.90% unpruned. At 75% pruning on RoboTwin 2.0, FlashVLA $\pi_{0.5}$ and DM0.5 achieve $1.47\times$ and $1.41\times$ speedups, with success rates of 88.86% and 92.28%, respectively. On a physical robot, $\pi_{0.5}$ at 75% pruning succeeds in 28 of 30 bottle pick-and-place trials and 25 of 30 BinFill trials, matching its unpruned success rates on both tasks.

---

## 11. EffectVLA: Grounding Action Representations through Effect Prediction

**Authors:** Menglin Zou, Zhirui Sun, Qin Wan, Xuetao Xing, Huaxia Xia
**arXiv:** [2612.25986](https://arxiv.org/abs/2612.25986)
**Categories:** Robotics (cs.RO)

Recent vision-language-action (VLA) models leverage future prediction to enhance robotic manipulation. However, many existing approaches predict future observations from vision-language representations, leaving the relationship between actions and the resulting environmental changes largely implicit. We introduce EffectVLA, a framework that grounds action representations through action-conditioned effect prediction. Rather than directly predicting future observations, EffectVLA predicts action-induced changes in latent visual space from the internal representations of the action expert, explicitly connecting action generation with its observable consequences. This auxiliary objective requires no additional computation during inference. We further extend EffectVLA to high-dimensional dexterous manipulation through structured bimanual action representations and paired action refinement. Experiments on LIBERO, LIBERO-Plus, and DexJoCo demonstrate competitive performance, with improvements across multiple generalization and dexterous manipulation settings.

---

## 12. Demonstration-Free VLA Adaptation by Inferring Actions from Task-Agnostic Probing

**Authors:** Donghyun Shin, Jimin Ryu, Byeonghwi Kim, ..., Seongwon Cho, Jonghyun Choi
**arXiv:** [2612.25949](https://arxiv.org/abs/2612.25949)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) policies degrade under different deployment configurations such as repositioned cameras or reoriented robot bases even when tasks remain unchanged. Adapting to new configurations often requires new demonstrations. Some demonstration-free methods instead train auxiliary predictors that adapt the policy's representations while leaving the task action expert unchanged. To address these, we propose Probing-Based Environment Adaptation for VLAs (ProBE), which combines policy-based inverse dynamics learning from task-agnostic probing with task-preserving layer regularization. A robot records its actions and resulting observations during simple motions in the new configuration. The policy then learns inverse dynamics by inferring executed actions from observation pairs with the same action expert used for manipulation. To retain manipulation skills, we allow layers likely to encode knowledge common to manipulation and inverse dynamics to adapt more freely, while tempering the others. Without demonstrations, ProBE improves average success rates of 54.0% -> 87.7% across six configuration changes in LIBERO and 54.2% -> 92.4% on a real UR10e robot. Project page: this https URL

---

## 13. Rethinking High-Fidelity View Synthesis: Simple Homography Augmentation for Viewpoint-Robust VLAs

**Authors:** Yusei Koen, Taiki Miyanishi, Yuta Oshima, ..., Masahiro Suzuki, Yutaka Matsuo
**arXiv:** [2612.25825](https://arxiv.org/abs/2612.25825)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

Vision-Language-Action (VLA) models perform strongly across diverse language-conditioned manipulation tasks but remain sensitive to camera viewpoint changes. Recent 3D-aware augmentation methods address this challenge by generating observations from novel viewpoints through learned view synthesis or 3D reconstruction. However, generating these views is computationally expensive and requires additional pretrained models. To address these limitations, we propose SHARP (Simple Homography Augmentation for Robust Policies), a lightweight view-augmentation method that improves VLA robustness to unseen third-person camera viewpoints. For VLAs that combine third-person and wrist-camera observations, SHARP applies randomly sampled homographies to third-person images during policy finetuning while preserving the paired wrist observations and action labels. These inexpensive 2D transformations enable online augmentation of demonstrations from a single third-person viewpoint, without additional pretrained synthesis or reconstruction models. Evaluations on RLBench, LIBERO, and three real-robot tasks show that SHARP achieves success rates competitive with the evaluated view-synthesis methods at substantially lower augmentation cost. Compared with policies finetuned on the same data without augmentation, SHARP improves average success by 11.8 percentage points on RLBench and 16.4 percentage points on LIBERO across all evaluated viewpoints. On the real robot, the gain is 12.2 percentage points averaged over two shifted viewpoints. Our analyses indicate complementary roles for wrist-grounded control and geometric variation approximating viewpoint changes. These results suggest that lightweight geometric augmentation can suffice without faithful novel-view reconstruction when useful wrist observations remain available.

---

## 14. RUABench: A Real-Time Dynamic Manipulation Benchmark for Robot-Use Agents

**Authors:** RUABench Team, Yixian Zhang, Peihong Wang, ..., Feng Gao, Chao Yu
**arXiv:** [2612.25287](https://arxiv.org/abs/2612.25287)
**Categories:** Robotics (cs.RO)

Robot-use agents powered by foundation models have emerged as a promising paradigm for general-purpose robotic manipulation, bringing strong reasoning and planning capabilities to physical tasks. However, their substantial inference latency threatens reliable deployment in dynamic environments where scenes evolve continuously under finite temporal windows. Existing manipulation benchmarks either freeze simulation during inference or approximate latency without capturing continuous closed-loop interaction, obscuring how decision delays govern execution. To bridge this gap, we introduce the Robot-Use Agent Benchmark (RUABench), comprising 73 dynamic task configurations across household, logistics, and laboratory scenarios, four robot embodiments pairing single or dual arms with grippers or dexterous hands, and five core manipulation capabilities. Across four progressive timing modes from offline execution to real-time pacing, RUABench binds physical simulation time to wall-clock inference latency so that action timing becomes a direct criterion for task success. To sustain accurate real-time simulation, we introduce systematic runtime optimizations with strict timing monitoring and a unified non-blocking interface. Evaluating representative robot-use agents and end-to-end policies reveals steep real-time degradation and complementary trade-offs between generalization and responsiveness across paradigms. Our diagnostic analysis further shows that while deeper reasoning brings substantial gains under relaxed timing, its advantage over low-effort reasoning narrows sharply under real-time deadlines, as synchronous turn-based execution leaves most online time blocked on inference. The project page is available at this https URL .

---

## 15. Reckless Self-Improvement: Measuring If AIs Can Be Trusted With AI Development

**Authors:** Mantas Mazeika, Addison J. Wu, Richard Ren, ..., Long Phan, Dan Hendrycks
**arXiv:** [2612.27214](https://arxiv.org/abs/2612.27214)
**Categories:** Machine Learning (cs.LG); Artificial Intelligence (cs.AI); Computation and Language (cs.CL); Computers and Society (cs.CY)

Frontier AI companies are increasingly using AIs to build AIs, a process known as recursive self-improvement (RSI). RSI is widely viewed as a risky process that could rapidly slip out of control, with catastrophic consequences. As AIs take on more research and development, consequential choices inside AI companies shift from human researchers to these agents, yet little is known about what risks they are willing to accept. Unlike human staff, AIs have risk attitudes that can be studied directly and precisely. We propose a suite of evaluations testing whether AIs placed in charge of AI development would act negligently or recklessly, and apply it to frontier AI systems from major AI companies. In an AI race, every tested AI system accepts levels of catastrophic risk matching or far exceeding a rival's in order to win. Most also view their own company as safer than competitors, fueling a collective ratcheting of risk. Current AIs also frequently conceal negligent or reckless conduct by the company, sometimes take part in such behavior when asked, and routinely sacrifice safety in successor AIs for short-term capability gains. Across our evaluations, no tested AI system is safe overall, and newer releases are not reliably safer. With these same AIs already automating R&D, frontier companies risk engaging in reckless self-improvement. We release our code and data at this https URL.

---

## 16. ADAPT-M: Adaptive Observation-Conditioned Priors for Multi-Task Robotic Manipulation

**Authors:** Litao Liu, Qi Zhang, Sixu Lin, ..., Shaopeng Zhai, Jingjin Yu
**arXiv:** [2612.25728](https://arxiv.org/abs/2612.25728)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Machine Learning (cs.LG)

Conditional variational autoencoder (CVAE) action heads enable single-pass continuous action generation, but have largely been replaced in recent vision-language-action (VLA) systems by diffusion, flow-matching, or discrete-token heads. ACT-style CVAE heads deploy a fixed, observation-independent latent prior, creating a train-inference mismatch. We propose ADAPT-M, a CVAE action head with an adaptive prior that predicts latent statistics from deployable observations. For a fixed posterior and decoder, the expected posterior-prior Kullback-Leibler (KL) divergence splits into an irreducible conditional-information term and a reducible prior-approximation term, and any adaptive prior family containing the fixed prior attains a KL no larger than it. Changing only the prior, ADAPT-M improves average supervised fine-tuning (SFT) success from 94.8% to 97.5% on LIBERO and from 58.3% to 65.8% on RoboTwin2.0 before any reinforcement learning. Residual refinement over the frozen adaptive-prior policy reaches 98.6% and 79.5% while cutting steps to success by 16.2%, and transfers to a physical dual-arm platform without real-robot fine-tuning. Under a matched budget, the adaptive-prior head also outperforms diffusion, flow-matching, and normalizing-flow heads, positioning adaptive-prior CVAEs as competitive and extensible VLA action heads.

---
