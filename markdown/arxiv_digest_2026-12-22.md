# arXiv Daily Digest — 2026-12-22

**Mode:** direct
**Categories:** cs.AI, cs.LG, cs.RO, cs.CV
**Keywords:** VLA, RSI, RUA, agentic robot, self-improving robot, self-evolving robot, robot harness
**Papers found:** 43

---

## 1. $R^3$ = RSI Freedom? One Model, Three Roles, and the Ability to Improve the Improver

**Authors:** Shenxi Wu, Zihe Ji, Xuansheng Wu, ..., Bowen Zhou, Zhecan Wang
**arXiv:** [2612.35479](https://arxiv.org/abs/2612.35479)
**Categories:** Artificial Intelligence (cs.AI)

The Darwin Gödel Machine lets agents rewrite their own code. HyperAgents lets them rewrite how they improve themselves. Weight-space programming lets language models rewrite neural network weights. Can a model rewrite its own weights to become better at rewriting weights? We introduce $R^3$, a framework for recursive self-improvement (RSI) in which one model plays three nested roles -- it solves a task, improves the solver, and improves the improver. $R^3$ turns weight-space programming on itself, making the ability to improve models an explicit target of evolution. The editor that best repairs the solver rewrites its own weights to produce the next generation. We instantiate all three roles with Qwen3.8-27B. Over three generations, mean repair scores on MATH-Hard and BBH rise by 56.8% on the selection panel and by 8.3% with fresh sampling seeds, while the editor's own thinking-mode accuracy changes by at most 0.5 percentage points. An editor evolved solely on small control networks transfers to an unseen control environment and, more surprisingly, to mathematics. Its edit raises a 9B solver's accuracy on 490 held-out math problems by 2.24 percentage points, compared with 0.82 for a math specialist that scores higher when solving them directly. Given identical 27B weights to edit, a math-evolved model also produces a better editor than its ancestor does in a one-step test on the math development panel. These results point toward RSI freedom -- the possibility of turning any reliably scored task into an environment for recursive self-improvement. The task defines what counts as progress. The model evolves the ability to keep making it.

---

## 2. The Winner's Curse in Recursive Self-Improvement

**Authors:** Erfan Darzi, Buse Demir
**arXiv:** [2612.35155](https://arxiv.org/abs/2612.35155)
**Categories:** Artificial Intelligence (cs.AI)

Self-improving code agents choose among $K$ edits evaluated on $m$ tasks. Using the largest observed gain as evidence for an edit can overstate its value. Double-Checked Acceptance selects a winner on each half of a validation batch and evaluates it on the other half. For a fixed candidate pool and fresh i.i.d. tasks, the average score is unbiased for the average true gain of the two winners before acceptance. Its mean-squared error (MSE) around that target cannot exceed single-split MSE around the single winner's gain. Conditioning on acceptance can reintroduce bias. In an independent Gaussian score model, we derive the exact MSE and show how requiring agreement trades fewer harmful commits for more abstentions. Across 12 independent 15-step runs on HumanEval+ and Polyglot with Claude Sonnet 4 and GPT-4o, Double-Checked Acceptance reduces per-step confirmation bias from +3.90--4.37 percentage points to within [-0.54, +0.23] percentage points of zero and improves held-out solve rate by +6.58 to +8.80 percentage points (Consensus, $p \le 0.0195$) and +6.88 to +8.33 percentage points (Argmax, $p \le 0.0044$) over pooled greedy acceptance. Compared directly against single-split holdout, cross-fitting cuts confirmation MSE by 28--51% at $K = 8$ (mean empirical ratio 0.62 across all $K \in \{2, 4, 8, 16\}$), raises keep-precision from 45.7--58.0% to 64.3--84.4%, and improves held-out solve rate by +4.30 to +5.92 percentage points (Consensus) and +3.05 to +6.50 percentage points (Argmax) at $K = 8$ (+4.83 pp pooled for Consensus, $t = 4.52$; +4.43 pp pooled for Argmax, $t = 5.38$ across all 48 paired runs) and +1.50 to +6.31 percentage points at $K = 16$ across all four settings.

---

## 3. CLS-RSI: Complementary Learning Systems for Recursive Self-Improving Agents

**Authors:** Ziyang Zhou, Fangzhou Xie, Ziqi Liu, ..., Kun Wang, Yang Liu
**arXiv:** [2612.35114](https://arxiv.org/abs/2612.35114)
**Categories:** Artificial Intelligence (cs.AI)

Recursive self-improving (RSI) agents learn from their own experience by updating either their model weights or, with the model frozen, the prompts, skills and code of their harness. Most harness-level methods keep an edit whenever it raises the benchmark mean, yet an edit learned from a few failures acts on every later input, so it can break answers the agent already got right and fail to transfer to unseen tasks. We introduce CLS-RSI, which follows complementary learning systems (CLS) theory and separates two update speeds: a fast wake stage admits scoped skills and code only if they fix more than they break on paired probes of recent failures and solved tasks, and a slow sleep stage moves a skill into the always-on core only if held-out tasks lose no more than re-evaluation noise. Judged by the criteria of model editing, the fast stage checks efficacy and locality, measured by negative flips from correct to incorrect, while only the slow stage can test generality. Across nine QA, coding and deep-search benchmarks, CLS-RSI outperforms twelve self-improvement methods, including GEPA, ACE, ADAS and MetaHarness, with the best score on six and an average of 77.11 against 68.35 for the strongest. It passes 83.33% of Terminal-Bench 2.0 tasks against 76.67%, leads on DeepSearchQA by 16 points, and is the only method above its initial harness on every transfer benchmark.

---

## 4. med-e1: Towards Building Action Infrastructure for Medical Agents by Recursive Self-Improvement

**Authors:** Huihui Xu, Lei Chen, Pengcheng Chen, ..., Junjun He, Yizhou Yu
**arXiv:** [2612.35112](https://arxiv.org/abs/2612.35112)
**Categories:** Artificial Intelligence (cs.AI)

Tackling a clinical task often requires a medical agent to consult reference sources and to judge whether their recommendations apply to the patient at hand. The sources, the tools that reach them and the clinical skills that guide their use form the agent's action infrastructure. However, building and maintaining such infrastructure by hand becomes impractical as an agent covers more specialties and tasks. To address this, we present med-e1, a plugin library that pairs stepwise clinical skills with 15 tools for consulting 75 reference sources, and the evolution engine that built it through plugin-level recursive self-improvement. Specifically, a step proposer reads a task agent's sessions and edits the plugins, using sources that human supply on request, and validation tasks periodically decide whether the edited library is kept or rolled back. An outer proposer further revises the strategy that guides later step proposers, which lets the evolution mechanism evolve itself. The engine also guards against fitting plugins to individual tasks and isolates roles and services. Evolved with Qwen3.8-27B, med-e1 consistently improves the agent on MedXpertQA, HealthBench Professional, and MentalHealthBench over the same agent without plugins. The evolved plugins also transfer to base models from several other model families. These results show that integrating generalizable medical plugins is an effective way to improve the performance of medical agents. We release the engine and the plugin library, and hope to build an open ecosystem of action infrastructure for medical agents together with the community.

---

## 5. MUSEA: Towards Sample-Efficient Recursive Self-Improvement in Algorithm Synthesis

**Authors:** Rui Zhang, Chengzhe Feng, Jiaqi Cui, ..., Junshao Zhang, Hong Zhu
**arXiv:** [2612.32345](https://arxiv.org/abs/2612.32345)
**Categories:** Artificial Intelligence (cs.AI)

AI for AI (AI4AI) enables AI systems to participate directly in building and improving AI itself, with algorithm synthesis emerging as a prominent application where large language model (LLM) agents write, test, and iteratively evolve executable algorithms. Yet existing frameworks remain highly sample-inefficient, generally lacking explicit task planning and candidate assessment prior to implementation as well as effective mechanisms for self-improvement during search. We propose MUSEA (Multi-Agent Self-Evolution for Algorithm Synthesis), a framework toward sample-efficient recursive self-improvement (RSI) in algorithm synthesis. MUSEA coordinates specialized agents for proposal generation, assessment, and implementation within a tree-search loop. To support self-improvement during search, Branch-Global Memory (BGM) distills past expansions into compact local and global experience while maintaining a calibrated review rubric, progressively refining both proposal generation and assessment. Evaluations across mathematical discovery, combinatorial optimization, and machine learning demonstrate promising results with strong sample efficiency.

---

## 6. Cell-RSI: Recursive Self-Improvement Agents for Cell State Evolution in Embryo Development

**Authors:** Yang Liu, He Wang, Qianqian Xu, ..., Siran Dai, Qingming Huang
**arXiv:** [2612.32220](https://arxiv.org/abs/2612.32220)
**Categories:** Artificial Intelligence (cs.AI)

Virtual embryo modeling aims to predict how embryonic cells modulate gene expression, organize into 3D tissues, and respond to genetic perturbations. Because single-cell and spatial transcriptomic profiles capture only static snapshots of embryos, uncovering the biological principles that govern cellular evolution across unobserved stages and knockouts remains difficult. Recent autonomous agents can iteratively discover and test such developmental rules from data, yet optimizing a scalar validation score alone can erode cellular heterogeneity or deplete major lineages. To this end, we present Cell-RSI, a recursive self-improvement framework that models each developmental task as constrained cell-state evolution with explicit verification and decision control. Under a fixed policy, toolset, and evaluator, one agent alternates among three roles. The Executor proposes model edits, the Verifier runs matched-seed validation and post-refit biological checks, and the Monitor accepts or rejects updates and logs failures for the next round. Across T1, T2 Embryo, T2 Heart, and T3, Cell-RSI improved local accuracy over baselines while rejecting biologically invalid updates and recovering developmental patterns. On the Phase 3 Agent Track test-set leaderboard of the NeurIPS 2026 Virtual Embryo Challenge, our team, MR-CAS, ranked first with a weighted composite score of 238.34.

---

## 7. Observing and Steering Affordance in VLA Hidden States for Spatial Robustness

**Authors:** Shen Lyu, Zijian Wang, Yunke Wang
**arXiv:** [2612.35018](https://arxiv.org/abs/2612.35018)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Artificial Intelligence (cs.AI)

Vision-language-action (VLA) policies achieve strong performance on manipulation benchmarks, but their success rate degrades sharply once object positions drift outside the training distribution, limiting real-world deployment. We ask whether a VLA's internal representations already encode a high-level semantic feature that reflects task progress, and whether this feature can be observed and controlled at inference time, without retraining the policy. We show that a linear probe trained on VLA hidden states reliably decodes an affordance cost derived from a 3D affordance cost field, and that this cost can be driven toward a target value at inference time through probe-derived activation perturbations. A layer-wise causal analysis identifies where perturbations both lower the predicted cost and change the resulting action, guiding the intervention layers evaluated in the OOD benchmark. We evaluate this observe-and-control approach on two recent open-source VLA backbones, OpenVLA and $\pi_{0.5}$, under a simulated closed-loop out-of-distribution benchmark built on LIBERO-Pro, in which the target object is displaced by an increasing radius from its training position. Without modifying any policy weights, steering raises out-of-distribution task success from 16.6% to 29.5% on OpenVLA and from 34.5% to 41.1% on $\pi_{0.5}$, an average absolute improvement of nearly 10 percentage points across both backbones.

---

## 8. LiveRUA: Towards Real-Time, Physically Interactive Robot-Use Agents

**Authors:** Yixiang Zhu, Chenxi Xu, Jiangtao Xu, Yusong Hu, Xinyu Chen
**arXiv:** [2612.34811](https://arxiv.org/abs/2612.34811)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Robot-use agents (RUAs) use vision-language models (VLMs) to write manipulation code, but run open-loop once motion starts, leaving robots blind to disturbances and deaf to speech. Existing work leaves this gap open: faster planners stay open-loop, prior monitors emit bare stops or couple to VLAs, and reactive policies need end-to-end retraining instead of wrapping modular planners. Making unmodified RUAs live is hard: VLMs up to 32B miss over half of stops, unified 7B-27B models hit a capacity-latency-precision trade-off while tested 7B-9B checkpoints fail at goal switching without replanning data, and decoupled monitors face ego-motion, rate shift, overfitting, and slow braking. We present LiveRUA, an asynchronous three-loop framework pairing any frozen planner with a 0.99% frozen-vision LoRA telemetry monitor and a 20-30 Hz first-trigger soft-settle harness with variable-preserving unwind. On 40 LIBERO-Live tasks across 3 seeds, LiveRUA holds 0.0% false-positive rate (FPR) and scales zero-retraining from 9B to 27B to 54.2% shift and 55.8% 3D goal-switch success, +17.5 pp over transcript-forwarding binary stopping. Trained on simulation alone, it transfers zero-shot to 42 RoboDojo tasks at 0.70% FPR and 90 trials across three 6-DoF real-robot tasks at 100% interrupt success, 0.0% false stops, and 156.8-229 ms preemption triggers before ~200 ms soft-settle braking, while an offline 16 kHz audio branch hits 98.11% accuracy (77.7% stop recall).

---

## 9. AutoRSI: Recursive Self-Improvement for End-to-End Autonomous Driving

**Authors:** Jiwei Yang, Zhengxian Chen, Pengyi Xiao, Chaosheng Huang, Jun Li
**arXiv:** [2612.34776](https://arxiv.org/abs/2612.34776)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Computer Vision and Pattern Recognition (cs.CV)

End-to-end driving models rely heavily on large datasets but make limited use of their own planning experience. Can they continue to improve without collecting new driving data? AutoRSI is a framework for recursive selfimprovement in end-to-end autonomous driving. Its Future Motion Encoder (FME) maps current observations to a representation of future motion, enabling the planner to retrieve past driving experiences relevant to the current scene. Simulation-verified trajectories from these experiences guide the search for new plans, while a Recursive Score Corrector (RSC) learns to reduce bias in candidate scores. In each round, the updated planner revisits the same training scenes and adds better trajectories to memory. Its selection errors guide the training of the next corrector. Experiments on the NAVSIM benchmark show that after four recursive updates, all three planners achieve a mean PDMS above 96 on NAVTEST, with the highest mean 96.3 PDMS and 92.4 EPDMS.

---

## 10. StateVLA: Persistent 3D State Learning for Geometry-Grounded Vision-Language-Action Models

**Authors:** Wenhao Li, Changfeng Sun, Yuhao Wei, ..., Yilong Yin, Liqiang Nie
**arXiv:** [2612.34336](https://arxiv.org/abs/2612.34336)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Computer Vision and Pattern Recognition (cs.CV)

Recent advances in Vision-Language-Action (VLA) models have enabled robotic agents to integrate multimodal understanding with precise action execution. However, existing 3D VLA models rarely preserve metric geometry throughout policy inference. Point clouds serve mainly to render multi-view images, after which reasoning proceeds over RGB tokens, leaving a geometry bottleneck between 3D perception and action prediction. We propose StateVLA, a geometry-grounded VLA model that bridges this gap with a persistent 3D state interface. From calibrated multi-view RGB-D observations, StateVLA lifts vision-language features onto a fused point cloud and enriches them with hierarchical geometric structure. Semantics therefore remain attached to their metric supports. Since task identity and scene geometry transform differently under camera and object motion, this state is factorized into camera-invariant task tokens and an SE(3)-equivariant geometric field, enabling robust task identification and transformation-consistent action grounding. A coarse-to-fine point-action decoder then grounds the target in the global metric workspace and refines the end-effector pose from waypoint-centered geometry. As a result, where to act and how to act follow from a single geometric representation rather than from image-plane projection. StateVLA establishes new state-of-the-art success rates across three benchmarks and real-robot deployment, improving robustness to viewpoint changes and generalization to unseen tasks. Code is available at this https URL.

---

## 11. Understanding the "Recursive" in Recursive Self-Improvement: Lessons from Automated Kernel Optimization

**Authors:** Chenxu Zhang, Jianchao Tan, Jiayu Qin, ..., Yuchen Xie, Xunliang Cai
**arXiv:** [2612.33075](https://arxiv.org/abs/2612.33075)
**Categories:** Machine Learning (cs.LG); Artificial Intelligence (cs.AI)

Coding agents plateau in local optima during kernel optimization because successive edits tune around an unchanged hardware bottleneck. Recursive self-improvement asks whether execution experience can improve not only the target kernel, but also the optimizer guiding future searches -- and help construct stronger successor optimizers. We introduce RSI-Kernel, a two-loop AI accelerator kernel optimization framework decoupling the accepted kernel, structured mechanism evidence, and conditional search policy: its inner loop runs evidence-guided refinement, while its outer loop distills reusable rules and initializes successor updates from learned parent policies. Charging policy learning upfront ($\approx 16$M tokens), RSI-Kernel beats strong coding agents on QuantMatmul (+3.01 benchmark points over persistent Codex CLI, +4.07 over native /goal) and lifts a held-out fused add-norm-quant operator by +4.27 points over an unlearned policy. Scaling search to 500 versions on blockwise 4-bit weight matmul uncovers 15 late promotions beyond v64 (+10.19 points; $2.42$-$2.60\times$ geometric-mean speedup), while explicit rules cut plateau-escape cost by $6\times$. In a fully measured DepthwiseConv2D run, inheriting a learned parent beats rewriting from scratch under identical feedback (+0.60 pts, 10% fewer tokens); on Kimi Delta Attention (KDA) kernels under real serving workloads, segment-parallel recurrence, block-solve decomposition, and on-chip reuse accelerate the standalone operator by $1.53\times$ and full-model KDA core by $1.41$-$1.51\times$.

---

## 12. Free-RUA: Training-Free Robotic Manipulation via Action-Conditioned 3D Grounding

**Authors:** Yansong Lin, Zheng Zhou, Jielei Wang, Guoming Lu
**arXiv:** [2612.32974](https://arxiv.org/abs/2612.32974)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Vision-language models (VLMs) excel at 2D visual grounding, yet locating an object in an image does not tell a robot where to position its gripper in 3D. Existing approaches often incur substantial post-training costs or inference latency from repeated visual queries. We propose Free-RUA, a training-free robot-use agent for action-conditioned 3D grounding. A frozen VLM predicts the action, target, and geometry class. Based on these predictions, a controller decides whether to inspect the target, refine an image point, or use the available depth. The controller offsets measured surface points to compute 3D waypoints and adjusts them using execution feedback. On LIBERO, Free-RUA with Qwen3.8-27B achieves a success rate comparable to that of a strong post-trained agent while reducing mean episode time by 31.7%. On LIBERO-PRO Object, Free-RUA achieves at least 80% success with both Qwen and InternVL without further adaptation.

---

## 13. Counterfactual Recoverability of Frozen Vision-Language-Action Policies under Delayed Language Instructions

**Authors:** Dhruv S. Kushwaha, Zoleikha A. Biron
**arXiv:** [2612.32650](https://arxiv.org/abs/2612.32650)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Machine Learning (cs.LG)

Lifting a bowl before the operator specifies the destination may clear the path to a cabinet but leave too little time to lower the bowl onto a plate. We study how the choice of motion depends on the frozen vision-language-action (VLA) policy that completes the task. For a given motion and instruction we define counterfactual recoverability as the probability that the policy completes the task by the deadline. To estimate this probability we restore the simulator state after each motion and run the policy separately under each instruction. The robot minimizes the largest loss in success probability relative to the best available motion for each goal. Choosing motions from these rollouts met three prespecified margins for regret, success and completion time on 24 pairs of LIBERO-Goal layouts. On 60 new starts the success rate of two OpenVLA-OFT checkpoints increased by +2.9 [+1.0, +5.1] percentage points on average when each used its own choices instead of the other's. On 48 new bowl scenes a learned predictor reduced regret by +0.174 [+0.094, +0.257] relative to a height lookup at the prespecified deadline of 40 ticks. With both action chunks decoded in advance, the difference was significant only at that deadline. In a separate study, we found no significant gain over a height lookup restricted to holding or lifting when decoding took 7 of the 8 available ticks.

---

## 14. Datum: A Simple yet Surprisingly Strong Baseline for Native Robot-Use Agents

**Authors:** Chubin Zhang, Zhibin Wang, He Zhu, ..., Bo An, Lingkai Kong
**arXiv:** [2612.35146](https://arxiv.org/abs/2612.35146)
**Categories:** Robotics (cs.RO); Machine Learning (cs.LG)

We study how to post-train open-weight vision-language models as native robot-use agents (RUAs) that generate text commands directly from images, robot state, and instructions. PEAR trained a 27B vision-language model using online reinforcement learning (RL) in simulation and demonstrated zero-shot transfer to real robots. However, when we applied the same approach to Qwen3.5-4B on LIBERO, the model succeeded in only 4 of 1,952 attempts, too few for a single policy update. To address this cold-start problem, we introduce Datum, a simple approach to supervised fine-tuning (SFT) that requires neither human demonstrations nor a stronger teacher model. Datum uses simulator state to generate scripted demonstrations that provide supervision for both reasoning and actions. We augment these demonstrations to help the agent generalize across action representations and recover from execution errors. Surprisingly, SFT alone enabled Datum-4B to match PEAR-27B on LIBERO (74.3% vs. 74.4% success) using about 1/880 of PEAR's estimated training compute on this benchmark. Datum-4B also transferred zero-shot to a real robot while largely retaining its general capabilities. Further online RL raised LIBERO success to 80.6%, with the largest gains on multi-stage tasks that combined familiar skills. Our findings suggest that online RL can improve the reliability of skills learned from demonstrations, while acquiring new skills from task rewards alone remains challenging.

---

## 15. Action Error Is Not Consequence: Closed-Loop Memory Allocation for Vision-Language-Action Policies

**Authors:** Chongyi Wang, Jianing Liang, Jiacheng Qv, ..., Yipeng Yu, Jian Huang
**arXiv:** [2612.35054](https://arxiv.org/abs/2612.35054)
**Categories:** Robotics (cs.RO); Machine Learning (cs.LG)

Which details should a robot remember most precisely? Minimizing action error can lead a vision-language-action policy to preserve the wrong information. On RoboMME's RouteStick task, the public LTM-$\pi$ policy completed 53 of 128 episodes with one compressed memory and 17 with another. The more successful memory had higher mean action error but lower error when the robot chose its next target at each segment start. We derive closed-loop reverse water-filling by comparing the deviation that survives feedback with the physical margin available at the critical moment. The rule weights squared cue error by $(GJ/\tau)^2$, combining action sensitivity $J$, closed-loop gain $G$ and effective tolerance $\tau$. When $G/\tau$ is constant, the rule recovers action-consistent allocation. With two bytes of memory in a simulated cabinet, favoring route over wrist precision raised contact-free placement by 52.1 percentage points with narrow rails but lowered it by 10.4 points with wider rails and a larger pin. Calibration predicted the highest-scoring split on each fixture before evaluation, while action error favored the wrist on both. When we weighted both codebook learning and encoding by consequence, the ranking also reversed for numerical cues and, on 16 new layouts, for cues read from video. The resulting design rule is to give the next bit to the cue whose error consumes the largest share of the available margin after feedback.

---

## 16. RoboNemesis: Active Testing of Agentic Robotics

**Authors:** Cunjun Yu, Yuyao Liu, Anxing Xiao, Yiqing Xu, David Hsu
**arXiv:** [2612.35259](https://arxiv.org/abs/2612.35259)
**Categories:** Robotics (cs.RO)

Robotic benchmarks evaluate policies by their success rate on fixed test instances, yet coding agents writing robot programs are rapidly saturating these benchmarks. Once saturated, a benchmark can neither rank programs nor provide useful feedback for improvement. Reaching a 100% success rate, however, does not mean a task is solved, because no fixed test set can cover every valid instance of the task. Instead, different coding agents may overfit to the sampled instances by exploiting different hidden physical assumptions. We therefore hypothesize that harder passive benchmarks of the same task quickly re-saturate, whereas an active benchmark adapting to each program more effectively overcomes saturation. To test this, we present RoboNemesis, an active testing system with two components. First, to expose hidden assumptions, a coding agent inspects a fixed program and its rollouts, builds valid instances where the program fails, and explains each failure (the nemesis). Second, to ensure every failing instance is solvable, an independent solver checks that a solution exists (the validator). A validated failure breaks the program, allowing RoboNemesis to compare programs by how often and how quickly they break and to test whether failures transfer across programs. In preliminary experiments on LIBERO-Plus and KinDER, RoboNemesis breaks most programs with a 100% success rate, showing that failures rarely transfer across programs and stem from recurring physical assumptions of the coding agent. For more details, see our project page at this https URL

---

## 17. When Visual Signals Fade: Detecting Failures in Vision-Language-Action Models

**Authors:** Xutao Wen, Qianyu Ye, Jingxi Lin, ..., Kunyang Lin, Ping Luo
**arXiv:** [2612.35168](https://arxiv.org/abs/2612.35168)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

Vision-language-action (VLA) models demonstrate promising capabilities in robotic manipulation, but their actions can still lead to failures that are difficult to recover from. Timely failure detection in VLAs is therefore crucial for supporting prompt intervention and recovery. In this paper, we observe that failed executions tend to exhibit weaker visual signals and reduced directional alignment between visual-token updates and the architecture-specific overall attention update. Motivated by these observations, we propose a training-free diagnostic framework that detects failures by quantifying reductions in action-aligned visual signals. Specifically, we propose Visual Projection (VP), which jointly captures visual signal strength and the directional alignment of visual-token updates with the overall update at action-query positions. We then introduce Visual Signal Deficit (VSD), which measures standardized shortfalls in VP relative to successful references pooled across tasks for each policy-benchmark pair and aggregates them across execution steps into an episode-level failure score. Extensive experiments across multiple robotic benchmarks and VLA architectures demonstrate the effectiveness of our framework.

---

## 18. DyFlow: Learning Motion-aware Representations for Vision-Language-Action Flow Policies

**Authors:** Qiyu Sun, Zhewen Zhang, Xun Liu, ..., JingXu, Yang Tang
**arXiv:** [2612.35065](https://arxiv.org/abs/2612.35065)
**Categories:** Robotics (cs.RO)

Vision-Language-Action (VLA) models have recently achieved remarkable success in robotic manipulation. However, most existing methods either ignore explicit manipulation dynamics or require adjacent observations to learn motion representations during training, which are unavailable at inference time, resulting in a train--inference mismatch and suboptimal policy learning. To address this issue, we propose DyFlow, a Dynamics-aware Flow policy that explicitly models manipulation dynamics while preserving train--inference consistency. DyFlow first pretrains a semantic--motion disentangled representation learner to extract motion-centric representations from adjacent observations. The learned motion knowledge is then distilled into the VLA policy through a set of learnable motion latent queries, enabling motion-aware representation learning from a single observation at inference. Finally, we introduce a dual flow-head architecture for robust action prediction. Extensive experiments on CALVIN, LIBERO, and SIMPLER demonstrate that DyFlow consistently outperforms state-of-the-art VLA baselines. Furthermore, qualitative analyses show that the learned motion representations effectively capture manipulation dynamics, leading to more reliable robotic manipulation.

---

## 19. QH Align: Pre-Adaptation Selection of Vision Language Action Models via First-Step Noise-Representation Alignment

**Authors:** Zheyu Lin, Tianle Shi, Xiaolong Wu, ..., Xin Geng, Zhiheng Ma
**arXiv:** [2612.34418](https://arxiv.org/abs/2612.34418)
**Categories:** Robotics (cs.RO)

Selecting a pretrained vision-language-action (VLA) base for a new deployment typically requires costly adaptation and closed-loop evaluation. Public rankings provide useful but incomplete evidence, as model ordering may change across settings and some candidates lack external scores. We introduce QH Align, an offline, deployment-conditioned score that compares heterogeneous frozen action generators using partial target demonstration observations. By reusing each model's native initial noise across observations, QH Align measures the alignment of noise-sample relationships with first-call action-head input representations using linear centered kernel alignment. Scoring requires no target action labels, parameter updates, or closed-loop rollouts. Across four simulation benchmarks, QH Align reduces mean direct-selection regret to 1.43 percentage points (pp), versus over 23 pp for $S^2$ and random selection. In cross-simulation comparisons, its top-two shortlists retain the target winner in all 20 cases, versus 14 for transferred source leaderboards. When external scores cover only six of 22 candidates, QH-guided shortlist completion reduces verified regret from 10.83 to 2.81 pp relative to random filling. Real-robot evaluations further assess deployment-specific selection and distinguish models with different action-pretraining recipes under a shared architecture. These results support early noise-representation alignment as complementary evidence for budgeted pre-adaptation selection.

---

## 20. TreeHarness: Verified Task-Decomposed Search Trees for Experience Retrieval and a Causal Data Engine toward Recursive Self-Improvement

**Authors:** Jinfan Liu, Pei Liu, Shikun Huang, ..., Zehan Zhang, Bingbing Ni
**arXiv:** [2612.34417](https://arxiv.org/abs/2612.34417)
**Categories:** Robotics (cs.RO)

World action models (WAMs) succeed on most atomic manipulation tasks but fail on long-horizon composite tasks, as they tend to forget the task state across interdependent subtasks. Unaware of the causal effects of their actions, they are also unable to determine where to backtrack after a failure. We cast long-horizon execution in simulation as a search problem and present TreeHarness, a harness that decomposes each task into Task, Subtask, Manipulation, and Step and attributes every failure to the layer where it occurs. Action candidates come from the WAM prompted at multiple task layers and from analytic actions, which improves the exploration of the capability space of the model. The resulting search trees serve as experience for similar situations and as a causal data engine that reveals the capability deficits of the WAM. Fine-tuning the WAM with this engine strengthens its ability to follow instructions at every task layer, which fundamentally improves long-horizon success and points toward recursive self-improvement. On RoboCasa365, TreeHarness with a frozen WAM reaches 78.7% on the official protocol and 75.6% in unseen kitchens without restoring any state, above the policy alone and agent harnesses on the same policy, and 90.6% and 89.6% with checkpoint restore.

---

## 21. AfterImage: Object-Grounded Attention for Vision-Language-Action Policies

**Authors:** Kai Cheng, Yiyi Liao
**arXiv:** [2612.34384](https://arxiv.org/abs/2612.34384)
**Categories:** Robotics (cs.RO)

Vision-language-action policies rely on positional encoding both to construct visual representations and to retrieve visual evidence for control. We uncover a cross-modal positional asymmetry in these two processes. Removing rotary position embeddings from image queries and keys can severely impair manipulation, even when removing them exclusively from action-to-image attention has little effect. This finding suggests that action queries can retrieve spatial cues already encoded in visual features. Across tabletop and dexterous manipulation, we further identify a low-frequency rotary subspace in which disabling positional rotations has little effect on aggregate success. Motivated by these observations, we introduce AfterImage, which adapts how action queries retrieve visual information through this subspace. Our Conditional Object-Region Attention (CORA) mechanism uses object-region supervision to redistribute attention toward task-relevant objects while preserving each query's total visual attention budget. Across two policy backbones, AfterImage improves manipulation robustness under visual perturbations without requiring object masks or external perception models at inference.

---

## 22. PLATO: A Unified World-State Representation for VLA Perception and Prediction

**Authors:** Yuyin Yang, Zherui Qiu, Junhao Cai, ..., Ruyi Gan, Hao Wang
**arXiv:** [2612.34276](https://arxiv.org/abs/2612.34276)
**Categories:** Robotics (cs.RO)

As in Plato's allegory of the cave, vision-language-action (VLA) models learn from 2D visual projections, while the underlying physical world state remains implicit. We introduce PLATO (Physical Language for Action through Tokenized Observations), a unified world-state representation for VLA perception and prediction. Learned from multi-view observations with geometric, semantic, and forward-inverse dynamics supervision, PLATO preserves 3D structure, semantics, and interaction-relevant information in a compact form. Continuous features or embeddings of discrete codes provide current-state context, and 128 discrete state tokens serve as autoregressive future-state targets alongside action supervision. Both roles leverage the VLM's native conditioning and next-token prediction paradigm, without specialized dense prediction branches. Across VLA pretraining and post-training on three simulation benchmarks and four real-world tasks, PLATO improves manipulation success and robustness. Future-state supervision raises average real-world success by 11.7 and 25.4% under nominal and randomized conditions, respectively, and current-state context further improves viewpoint robustness, with a 40% gain over supervision alone in flower insertion. Beyond performance, our analyses show that PLATO reshapes VLA representations: geometry becomes more linearly accessible and RGB embeddings more consistent across viewpoints, revealing that explicit world-state inputs and targets substantially alter the physical structure learned by the VLA from robot data.

---

## 23. HATSUNE: Human-Reset-Aware Temporally Local Residual Policy for Online VLA Adaptation

**Authors:** Kaneyoshi Hiratsuka, Satoshi Yamamori, Jun Morimoto
**arXiv:** [2612.34118](https://arxiv.org/abs/2612.34118)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) models provide a promising foundation for generalist robotic manipulation, yet their adaptation through online reinforcement learning remains costly in robot interactions and human resets. Existing approaches typically optimize policies at the episode level, although failures of pretrained policies often arise within short, temporally localized segments of otherwise successful behaviors. We hypothesize that exploiting this temporal locality can improve the sample efficiency of online adaptation, while repeatedly practicing these segments can reduce reliance on human resets. To test this hypothesis, we present HATSUNE, a temporally localized residual policy learning framework that concentrates learning on grasp segments identified through the VLA's own action predictions. The key idea is to leverage temporal localization to enable dense geometric feedback and autonomous retries through reverse replay, while preserving pretrained behaviors outside the targeted segments. This enables informative experience collection without repeatedly executing entire tasks or requiring task-specific reset procedures. Experiments on six LIBERO-Plus tasks show that HATSUNE raises success within four human resets and outperforms DSRL and EXPO-FT by 14-63 points on five tasks. Ablation studies confirm that temporal localization is most effective when coupled with dense geometric feedback, while segment repetition consistently improves sample efficiency per human reset. These results demonstrate that exploiting temporal locality enables both informative feedback and autonomous practice, substantially reducing the human effort required for online VLA adaptation.

---

## 24. Boosting Compositional Generalization in VLAs with World Understanding from JEPA

**Authors:** Miao Jin, Xin Zhou, Zhaoyang Shi, ..., Pengbo Wang, Weiran Xu
**arXiv:** [2612.33834](https://arxiv.org/abs/2612.33834)
**Categories:** Robotics (cs.RO)

Vision--language--action (VLA) models often rely on the current observation to generate actions. Yet generalizing learned skills to new compositions depends on what that observation alone may not reveal: how earlier actions have changed the task state and the condition of the next interaction. What can supply this missing information, and how should a policy use it? In this paper, we study this question with the Joint Embedding Predictive Architecture (JEPA), which brings world knowledge from video pretraining and captures the current task state from recent observations. We supply JEPA representations to the action expert of a frozen $\pi_{0.5}$ policy and compare them with video-reconstruction and latent-action alternatives on atomic skills and their compositions in RoboCasa365. A clear pattern emerges: gains on atomic skills do not necessarily translate into gains on compositions. While latent-action representations nearly match JEPA on atomic skills, only JEPA substantially improves pooled composition success, achieving roughly four times the baseline success rate. Nor does added history alone explain these gains: longer observation windows bring no consistent benefit, randomly sampled past frame pairs underperform recent inputs, and action-history and conventional visual-memory controls fall short on atomic tasks. Furthermore, injecting JEPA as a vision--language model prefix preserves most atomic-task gains but yields weaker compositional generalization than direct action-expert conditioning. These findings suggest that compositional generalization benefits not merely from observation history, but from representations that combine pretrained world knowledge with the current task state and directly inform action generation.

---

## 25. Embodied Studio: Benchmarking Robot-Use Agents with Agent-Driven Task Generation

**Authors:** Shuai Yang, Tianyu Wang, Jiuxiang Gu, ..., Tong Wu, Chongjian Ge
**arXiv:** [2612.33569](https://arxiv.org/abs/2612.33569)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

Frontier multimodal large language models (MLLMs) are increasingly used as robot-use agents (RUAs), and their rapid progress quickly saturates fixed evaluation suites. Keeping evaluation ahead of these policies requires a steady supply of new tasks, but existing simulation benchmarks are confined to what their asset and component libraries support. We present Embodied Studio, an agent-driven platform that turns task descriptions, written as text, images, and scoring rules, into executable simulated tasks. For each task, the agent implements the required scene, physics, and scoring code, refines it with feedback from independent critics, and can later edit it into harder variants. Using Embodied Studio, we construct RoboCha-40, a benchmark of 40 tasks at three difficulty levels that tests reasoning and precision as well as dynamic manipulation and heterogeneous multi-robot cooperation, two capabilities seldom found in prior benchmarks. We evaluate 10 configurations from five MLLM families on a public leaderboard, where the strongest succeeds in only 55.0% of episodes overall and 30.0% on cooperation tasks. Together, Embodied Studio and RoboCha-40 provide a benchmark that can grow alongside the policies it evaluates.

---

## 26. No Single Recipe: Agentic Configuration Selection for Post-Training Vision-Language-Action Policies

**Authors:** Zirui Li, Yujie Yan, Haoran Xu, ..., Ziwei Liu, Chen Lv
**arXiv:** [2612.33472](https://arxiv.org/abs/2612.33472)
**Categories:** Robotics (cs.RO)

Supervised post-training can teach a generalist vision-language-action (VLA) policy a new task at the cost of prior skills. We present CHEF, to our knowledge the first agentic method to select post-training configurations for generalist VLA policies by estimating forgetting without rollouts. For each task, a large language model (LLM) agent proposes how to combine and tune remedies for forgetting. A fixed rule keeps candidates that match or exceed the best fixed remedy's success on development layouts. It then selects the one with the smallest rise in flow-matching loss on stored demonstrations of prior tasks. Our preregistered tests used $\pi_{0.5}$ fine-tuned on LIBERO and data from repair programs written by a coding agent. Fixed remedies ranked differently across the three object-swap tasks. On average, CHEF learned more and forgot less than naive fine-tuning. Against the best fixed remedy and random search, CHEF achieved non-inferior learning and higher retention at about a third of random search's probe compute. CHEF's per-task settings also improved sequential learning over naive fine-tuning, whereas a single recipe distilled from them yielded little learning on three new tasks.

---

## 27. WeavePace: Multiscale Wavelet Flow for Adaptive Action Pacing in Vision-Language-Action Models

**Authors:** Weiqi Li, Dianye Huang, Hao Liu, ..., Guangrun Wang, Zhongliang Jiang
**arXiv:** [2612.33332](https://arxiv.org/abs/2612.33332)
**Categories:** Robotics (cs.RO)

Vision-language-action models trained on human demonstrations inevitably inherit human execution timing, creating a timing gap between demonstrated trajectories and robot capabilities. Existing methods either decouple timing adaptation from policy learning or restrict every action within a chunk to a fixed time interval, hindering the balance between execution efficiency and interaction precision. We introduce WeavePace, a flow-matching VLA framework that jointly predicts robot actions and their individual pace, defined as the execution interval between consecutive generated actions. Conditioned on a speed scaling factor, a single policy supports both demonstrated and accelerated execution, speeding up transit phases while preserving or refining temporal resolution during interaction phases without explicit phase classifiers or routers. Because joint action and pace generation entangles broad trajectory progression with fine-grained local adjustments, we integrate a pace-guided multiscale wavelet refinement branch into the pretrained action expert. Decomposing pace and actions into complementary coarse and fine subspaces via Haar wavelets and Alpert multiwavelets, this branch refines the pace estimate first to guide coarse- and fine-scale action corrections at each denoising step. Built upon $\pi_{0.5}$, WeavePace improves both task success and execution efficiency across LIBERO, Planar and 3D Push-T, MuJoCo fluid pouring, and two real-world manipulation tasks.

---

## 28. MatVLA: Material Knowledge to Action in Vision-Language-Action Models

**Authors:** Minjoo Kim, Chaewon Park, Seongbeen Lee, ..., Joo Yong Sim, Kibeom Hong
**arXiv:** [2612.33271](https://arxiv.org/abs/2612.33271)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

When people pick up an object, the material they see shapes where the hand goes and how firmly it closes, without conscious thought. Vision-language-action (VLA) models inherit knowledge of materials from their vision-language model (VLM), yet every object is gripped with the same default force. The knowledge stays in words about whole objects, whereas a grasp needs it for each part and as a force. We present MatVLA, which delivers material knowledge to action without retraining the policy. We build a dataset of 2,742 objects with 5,772 automatically labeled parts and train adapters and heads on the VLM inside the VLA to predict the material and fragility of every part and the mass of the object. The predictions give each part a window of safe grip forces. This force map guides the flow-matching sampler toward the part with the widest window and keeps the grip force within it, while a short lift measures the load from joint torques alone and updates the window. On our benchmark of 160 RoboCasa scenes with fragile, slippery, narrow-window, and look-alike objects, MatVLA raises the damage-free success of a frozen $\pi_{0.5}$ from 18.1% to 61.9%, against 32.5% for the strongest of eight baselines, and ranks first on all four sets.

---

## 29. EndoNav-RSI: Decision-Level Attribution of Autonomy in Self-Improving Robotic Endoscopy

**Authors:** Chi Kit Ng, Tianchun Wu, Siu Hing Lui, ..., Xiang Ji, Hongliang Ren
**arXiv:** [2612.33033](https://arxiv.org/abs/2612.33033)
**Categories:** Robotics (cs.RO)

A robotic endoscope can return control to the operator when learned scores meet the stopping criteria or when a timer expires. Both handovers can earn the same task score. We present EndoNav-RSI, a framework for human-supervised recursive self-improvement (RSI) in robotic endoscopy. The Decision Attribution Harness (DAH) aligns images, commands, policy scores, and execution events with operator assessments. We scored 252 physical phantom trials and analyzed individual decisions in 63 synchronized recordings from three deployment batches. At impassable narrowings in the final feedback-revised batch, the operator judged six handovers appropriate. In those six trials, the learned disengagement score triggered all 60 disengagements, and the 75-s timeout triggered all six handovers. The only handover triggered by learned scores in that batch occurred in a trial with operator-reported passage. We classified the appropriateness of that handover as indeterminate. In fixed-weight replay, all eight handover candidates from the preceding batch remained eligible under the revised rule. In separate, non-randomized final batches, the feedback-revised controller succeeded in 19 of 21 trials and the success-only imitation learning controller in 8 of 21. Task success alone cannot establish whether the policy learned when to yield control.

---

## 30. Intent-Aware Selective Correction for Frozen Vision-Language-Action Policies

**Authors:** Long Ai, Huo Cao, Zhiyuan Qi
**arXiv:** [2612.32977](https://arxiv.org/abs/2612.32977)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) policies fine-tuned to near-perfect success on LIBERO fail when the target object is moved or the instruction names a different object. In MolmoAct2, counterfactual patching recovers a median of 93% of the scene-induced endpoint change through a narrow text-token channel, yet at the place stage the action-chunk endpoint follows a median 7.5% of the target displacement: the target information reaches the action expert but has weak control over the generated action. Correcting every action toward the target, however, disrupts skills that were working. We propose intent-aware selective correction. A teacher specifies an ordered plan of interaction points, and at each chunk we modify the frozen policy's action only when the interaction point it is heading for differs from the planned one. Intent is estimated from two complementary signals--a linear probe on the action expert, which reveals motion toward a memorized location, and the chunk heading, which reveals motion toward the wrong object--fused by a fixed rule. Our main validation is single pick-and-place on two VLAs. On LIBERO-PRO (three seeds, 200 episodes per condition per seed), fusion raises MolmoAct2 from 22.2% to 51.0% under position and from 47.2% to 69.8% under task perturbation, at a cost of 1.2 percentage points on unperturbed scenes, and raises $\pi_{0.5}$ from 48.7% to 67.7% and from 12.8% to 49.8% at a cost of 3.4 points. Beyond pick-and-place, oracle-supervised correction improves position-perturbed success at the suite level on libero_goal and libero_10, while the learned long-horizon system remains limited by progress estimation and spatial interaction representations.

---

## 31. InfiniRUA: Asynchronous Context Compaction for Continuous Robot Use

**Authors:** Yihan Xia, Lele Geng, Zibin Lin, ..., Fang Liu, Taotao Wang
**arXiv:** [2612.32891](https://arxiv.org/abs/2612.32891)
**Categories:** Robotics (cs.RO)

As a robot-use agent (RUA) moves between tasks, new observations and earlier instructions compete for space in its context window. Waiting for a summary can delay the next action. We present InfiniRUA, a runtime that separates active working memory from completed-task history. It summarizes older records in the background as the agent works on the next task. A joint local-global controller forecasts token growth in the history and full prompt to schedule compaction and bound summary length. Each of four layout and scheduling configurations ran one ten-hour LIBERO session with auxiliary recall prompts and limits of 32,768 input tokens and 16 images per request. Both hierarchical configurations solved 56 of the first 80 matched instances, compared with 49 for both flat configurations. On these instances, elapsed time under adaptive scheduling was 6.2% shorter with hierarchical history and 24.8% longer with flat history than under fixed scheduling. Across full sessions, InfiniRUA used 13.4% fewer logical tokens per success than Flat APEC but completed fewer tasks per hour (7.40 vs. 8.30). In a four-block test with explicit instruction retention, InfiniRUA placed a bowl correctly but cited an outdated instruction.

---

## 32. A2-VLA: Ambiguity-Awareness for Vision-Language-Action Policies

**Authors:** Matthew Lisondra, Beno Benhabib, Goldie Nejat
**arXiv:** [2612.32655](https://arxiv.org/abs/2612.32655)
**Categories:** Robotics (cs.RO)

Vision-Language-Action (VLA) policies allow for robot manipulation using natural-language instructions and visual observations. However, ambiguous instructions may not provide the needed task information, making multiple objects plausible as manipulation targets. In this paper, we introduce Ambiguity-Aware Vision-Language-Action (A2-VLA), a zero-shot architecture for ambiguity-aware robot manipulation using frozen VLA policies. A2-VLA is the first architecture to jointly address ambiguity in both the natural-language instruction and visual observation. The intended manipulation task and corresponding target object are first inferred and verified using Vision-Language-Model (VLM) scene understanding and open-vocabulary object detection. Visually competing object regions are then inpainted with local background estimates to provide a target-conditioned visual observation. For ambiguous multi-object instructions, sequential object-level subtasks are separated by detecting completion of the current subtask and re-evaluating the updated scene before selecting the next target object. Unlike most existing frameworks, A2-VLA does not require task-specific VLA fine-tuning or additional user clarifications. Experiments in simulated single-arm robot and real-world bimanual robot-manipulation environments validate the higher Success Rates and Normalized Task Scores of A2-VLA compared to state-of-the-art methods. An ablation study confirms the contributions of the main A2-VLA architecture components. Our project page can be found at this https URL.

---

## 33. Which Embodied Reasoning Fields Matter? An Intervention-Guided Compact Textual Interface for VLAs

**Authors:** Junyi Zhao, Xingbo Hui, Yihao Qin, ..., Qi Cao, Changsheng Ma
**arXiv:** [2612.32213](https://arxiv.org/abs/2612.32213)
**Categories:** Robotics (cs.RO)

Explicit reasoning in vision-language-action models lets us inspect and edit decisions before a robot acts. Which parts of an embodied chain of thought are worth retaining, and what does it cost to keep them editable? We intervene on seven reasoning fields in a 1B model. Near gripper state transitions, coordinate fields that are expensive to generate have little direct influence on gripper predictions. Perturbing the motion command and its rationale together reduces accuracy by more than twice the sum of the individual drops. We introduce SparseSpec, which retains the current subtask and an editable motion command while accelerating generation through parameter-free suffix-based speculative decoding. The model generates a short spatial premise when needed. It reuses phrases from earlier decisions and verifies their tokens in parallel against the current observation. SparseSpec achieves 91.0% success across 3,330 LIBERO-90 episodes. With inputs and speculative decoding matched, it runs 3.12x as fast as the full reasoning model. In closed-loop simulations with matched fine-tuning, SparseSpec responds more reliably than the full model to edits requesting motion reversal or grasp interruption.

---

## 34. Same Objective, Different Moments: Residual-Guided Temporal Resampling for VLA Continuation

**Authors:** Yu Liu, Chengyu Miao, Tianlv Huang, ..., Jingbo Zhang, Zipei Fan
**arXiv:** [2612.32184](https://arxiv.org/abs/2612.32184)
**Categories:** Robotics (cs.RO)

Continued adaptation of task-adapted vision-language-action (VLA) policies aims to improve performance under limited training budgets. Temporal resampling reallocates training effort across trajectory moments, but uncorrected non-uniform sampling also shifts the baseline continuation objective, with uncertain effects on adaptation. We introduce Residual-Guided Temporal Resampling (ReTime), which uses Flow-Matching residuals from a frozen starting policy to prioritize high-error moments while applying importance correction to preserve the baseline continuation objective and its expected raw gradient. Across six simulation and real-world settings with Florence and Qwen backbones, ReTime achieves the highest average performance among the evaluated methods. On SimplerEnv with the Florence backbone, 500 additional updates improve success by 24.91 percentage points over the starting policy and 12.76 points over the strongest continuation baseline. In a separate ablation, adding importance correction under the same temporal proposal increases strict success by 4.69 percentage points. During extended training on the phone packing task with Florence, ReTime continues to improve after Uniform begins to decline. At epoch 60, ReTime reaches 86.7% task progress, 30.0 percentage points above Uniform. These findings highlight the complementary benefits of targeted temporal allocation and importance correction for efficient continued VLA adaptation.

---

## 35. Can NVIDIA Alpamayo2-Edge-Robotics Replace Nav2? Lessons from Testing a Vision-Language-Action Model for Indoor Navigation

**Authors:** Pablo Valle, Paola Roggero, Julio Sebastian Zevallos, ..., Shaukat Ali, Aitor Arrieta
**arXiv:** [2612.31680](https://arxiv.org/abs/2612.31680)
**Categories:** Robotics (cs.RO); Software Engineering (cs.SE)

Vision-Language-Action (VLA) models aim to guide autonomous robots directly from RGB observations and natural-language instructions without requiring prebuilt maps. NVIDIA recently introduced Alpamayo 2 Edge for Robotics and reported strong results on indoor route-following and object-goal navigation benchmarks. However, independent closed-loop evaluations comparing foundation VLA navigation against conventional modular stacks in realistic robotic setups remain limited. To this end, this paper presents an empirical comparison of zero-shot Alpamayo, Alpamayo wrapped with a reactive LiDAR safety shield (Alpamayo + shield), and a modular ROS 2 Nav2 baseline across two legged robots (the Unitree G1 humanoid and the Unitree Go2 quadruped), two simulators (MuJoCo and NVIDIA IsaacSim), two reconstructed buildings, six routes, and five unmapped obstacle scenarios across 540 closed-loop simulations, including 360 default-camera runs and 180 G1 camera-configuration runs. Under default cameras and a 0.60m collision-free criterion, Nav2 achieved 76.7% success with zero falls, whereas Alpamayo reached 6.7% and collided in 70.8% of runs. Adding Nav2's reactive LiDAR shield worsened results, dropping success to 4.2% while increasing collisions and falls. Matching the G1 camera to Alpamayo's benchmark setup raised success from 8.3% to 43.3%, still below Nav2 (70.0%), and relaxing the arrival radius up to 5.0m showed the same conclusions. These results favor modular navigation for the mapped indoor routes evaluated and demonstrate how aggregate success rates can conceal regressions, physical collisions, and sensitivity to deployment configurations.

---

## 36. VLA-PIM: LPDDR-PIM Architecture-Dataflow Co-Design for Heterogeneous Acceleration of Edge VLA Inference

**Authors:** Xinyao Wang, Shiyu Huang, Xueqi Li, ..., Hongyi Wang, Yuan Xie
**arXiv:** [2612.34230](https://arxiv.org/abs/2612.34230)
**Categories:** Hardware Architecture (cs.AR); Robotics (cs.RO)

Vision-Language-Action (VLA) models are central to embodied AI, but strict real-time inference on resource-constrained edge platforms remains challenging. A typical VLA model cascades a relatively compute-intensive Vision-Language Model (VLM) and a memory-bound Action Expert (AE). While VLM and AE support asynchronous parallelism algorithmically, running them concurrently via dual streams on a single GPU yields negligible speedup, motivating heterogeneous hardware.
In this work, we propose VLA-PIM, a heterogeneous architecture-dataflow co-design that pairs a GPU with LPDDR5X Processing-in-Memory (PIM) for edge VLA inference. VLA-PIM uses rank-level partitioning to co-execute the VLM on the GPU and the AE on LPDDR-PIM. However, shared-bus contention limits GPU-PIM concurrency, as conventional PIM execution leaves fragmented idle windows on the data (DQ) bus and heavily occupies it with frequent inter-rank data transfers. To resolve this, we co-design an input-preloading microarchitecture and a DQ-aware dataflow, increasing the bus cycles available to the GPU by 34%. Evaluation combining Ramulator-based cycle-accurate simulation and NVIDIA Thor measurements demonstrates a 1.82x speedup and a 2.52x energy reduction over a serial GPU baseline. Our code will be open-sourced upon publication.

---

## 37. NoteVLA: Vision Language Models That Take Notes for Non-Markovian Manipulation Tasks

**Authors:** Yaxin Zhao, Dianye Huang, Chenwei Wang, Yan Li, Zhongliang Jiang
**arXiv:** [2612.33253](https://arxiv.org/abs/2612.33253)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Robotics (cs.RO)

Most vision-language-action (VLA) models rely solely on the current observation, failing to capture the non-Markovian nature of long-horizon tasks where identical instructions and current observations demand different actions. Existing representations struggle to unify fidelity, efficiency, and interpretability, because semantic abstractions discard granular recent dynamics, full histories incur prohibitive overhead, and continuous latents remain opaque. In this work, we introduce \method, a framework that enables VLAs to actively ``take notes'' over long horizons by decoupling memory across timescales and modalities. For short-term memory, we track task-relevant objects online from RGB and annotate their trajectories over only the last action chunk directly on the current image. Grounded in this visual evidence, \method\ then progressively updates a three-level structured language memory from recording object motions (Action), checklist progress (Subtask) to termination status (Task). Moreover, because subtask transitions are formulated as explicit text edits, an off-the-shelf external VLM agent can verify completion claims against before-and-after images and rectify errors at test time without retraining the policy. Experimental results demonstrate substantial gains, compared with baseline, improving average success rates from 21.5\% to 58.5\% (64.6\% with external agent verification) across 26 tasks on \bench, from 65.2\% to 93.0\% across 10 tasks on LIBERO-Mem, and from 0\%--25\% to 65\%--90\% across three memory-dependent tasks on a physical Dobot arm. Project website: this https URL

---

## 38. PERSIST: Per-Transition Scoring with Class-Conditional Inter-Layer Statistics for Out-of-Distribution Detection

**Authors:** Chuanjie Cheng, Chenxi Liu, Ningkang Peng, Yanhui Gu
**arXiv:** [2612.34556](https://arxiv.org/abs/2612.34556)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Most post-hoc out-of-distribution (OOD) detectors score final outputs or individual hidden states. Yet an OOD input can produce a familiar prediction through unusual changes between layers. A transition can be common within one in-distribution (ID) class and rare when all ID classes are pooled. We propose PERSIST, an ID-only post-hoc detector for frozen classifiers. PERSIST learns class-specific transition patterns and scores each transition against the classifier's top predicted classes. It combines this evidence with a score from the final logits, using held-out ID data for calibration. With a ViT-B/16 fine-tuned on CIFAR-100, PERSIST achieves 97.81% AUROC and 9.27% FPR95, averaged over six OOD datasets. Under full-spectrum ImageNet-1K evaluation with frozen CLIP, PERSIST outperforms the compared baselines on both near and far OOD.

---

## 39. EvoVAD: Data-Centric Recursive Self-Improvement for Video Anomaly Detection

**Authors:** Zihao Liu, Yulin Li, Li Jiang, Jian Zhao, Zhuotao Tian
**arXiv:** [2612.33025](https://arxiv.org/abs/2612.33025)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Real-world Video Anomaly Detection (VAD) requires detectors to adapt to dynamic environments, yet conventional models remain static during deployment. While recursive self-improvement (RSI) offers a promising solution, existing attempts face critical limitations: 1) relying on ground-truth supervision that is unavailable during deployment; 2) optimizing textual prompts, which is ineffective or impossible for lightweight detectors that remain irreplaceable in VAD; and 3) optimizing solely within training datasets, failing to adapt to unseen scenes. To overcome these limitations, we propose the first model-agnostic, data-centric RSI framework for VAD, EvoVAD, which shifts the optimizing target from prompts or memories to data. Guided by training-free uncertainty estimation, the proposed framework selects videos with high prediction uncertainty during deployment, and an Evolver Agent analyzes the scene and frame-level uncertainty to diagnose potential causes of misjudgment and synthesizes videos with different activities in the same scene. The synthesized videos form a dedicated dataset targeting the model's weaknesses, which is used to fine-tune the detector and initiate the next round of self-improvement. Extensive experiments on four mainstream VAD architectures across cross-domain, open-vocabulary, and open-world paradigms demonstrate that EvoVAD consistently achieves substantial performance gains. Code and models will be released to the public.

---

## 40. TARGET-VLA: Mask-Guided Visual Retrieval for Robotic Manipulation

**Authors:** Zhiying Du, Junke Wang, Yaobo Liang, ..., Jiaolong Yang, Zuxuan Wu
**arXiv:** [2612.32937](https://arxiv.org/abs/2612.32937)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Vision--language--action (VLA) policies can benefit from the fine-grained object-level and geometric information encoded by pretrained vision models. A key challenge is to retrieve information relevant to the current task and interaction from their dense, scene-wide representations. To address this challenge, we introduce \textbf{TARGET-VLA}, a vision--language--action (VLA) framework that integrates dense visual features into action prediction through task-guided retrieval. It adopts SAM3 to generate object and end-effector masks from text prompts. A mask-guided query transformer (MGQT) uses the masks to guide aggregation of SAM3 segmentation and DA3 depth features. Finally, an action expert combines the retrieved visual tokens with vision--language model (VLM) outputs to predict actions. Without robot-action pretraining, TARGET-VLA achieves an average task-chain length of 4.68 on CALVIN ABC$\rightarrow$D and 88.8\% success in zero-shot transfer from LIBERO to LIBERO-Plus. On three real-world manipulation tasks, it reaches 83.3\% task-averaged success, compared with 70.6\% for $\pi_{0.5}$. Ablation studies further show that the complete MGQT interface outperforms unguided query retrieval and the evaluated pooling and query interfaces with mask inputs.

---

## 41. Does Reasoning Autonomously Drive? Enforcing Reasoning In VLAs with REnF

**Authors:** Anh Dung Dinh, Vuong Sy Thang, Nguyen Ngoc Viet, Flora D. Salim
**arXiv:** [2612.31971](https://arxiv.org/abs/2612.31971)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Reasoning is expected to help vision-language-action (VLA) models drive in out-of-distribution (OOD) situations. However, recent works challenge this expectation, showing that reasoning tokens bear little causal relationship to the predicted actions. This raises the question of how reasoning VLAs act in extreme driving cases and OOD situations. This work provides a systematic view of the problem. Our analysis shows that reasoning carries real information, but it is systematically \emph{ignored} during trajectory production in normal driving. In most driving scenes the vehicle only needs to go straight ahead, so the models learn to produce their final straight driving action without the need of reading the reasoning tokens. In OOD and extreme driving situations, the reasoning tokens become significantly more relevant to the trajectory, yet they continue to be ignored. This combination is the root cause of the weak causal relationship between reasoning and action. We propose a method, named Reasoning Enforcement (REnF), that strengthens the influence of the reasoning tokens during trajectory sampling. One important observation is that in extreme driving and OOD situations, the reasoning model is also more likely to hallucinate. To limit the consequences of hallucinated reasoning in these cases, we propose the VLA Trajectory Scorer (VLATS), a scorer trained on NavSIM with trajectories from the VLAs and from REnF. It detects the trajectories, obtained through reasoning, that would cause accidents with other objects or leave the map. Together, REnF and VLATS achieve 15\% to 35\% improvement on OOD settings and hard driving cases.

---

## 42. Rehearsal: Scalable World Model-Based Reinforcement Learning for Embodied Intelligence

**Authors:** Haoxiang Ren, Yifei Sheng, Haonan Wang, ..., Haoxin Lin, Yang Yu
**arXiv:** [2612.34257](https://arxiv.org/abs/2612.34257)
**Categories:** Machine Learning (cs.LG)

Developing general-purpose robots calls for scalable learning systems that can translate diverse experience and additional computation into continual improvements in capability. Offline world model-based reinforcement learning (MBRL) offers a promising path toward this goal by allowing vision-language-action (VLA) models to learn from imagined interactions grounded in past robot experience. However, scaling this approach requires efficiently coordinating rollout generation and policy optimization while accommodating diverse world models and learning algorithms. To this end, we introduce Rehearsal, a flexible and high-performance framework for large-scale offline MBRL that combines customizable learning workflows with efficient distributed execution. To support effective policy learning within Rehearsal, we develop Saros, a unified action-conditioned world model trained on 5,000 hours of heterogeneous robot experience, and RIMPO, a rubric-guided policy optimization algorithm. RIMPO explores alternative actions in Saros through short rollouts branched from critical decision points and uses task-specific rubrics to assess task progress and execution quality. Through large-scale experiments, we demonstrate near-linear scaling of rollout throughput with computational resources and growing benefits of model-based post-training with increasing amounts of offline robot experience. In our performance experiment at scale, RIMPO leverages 2,000 hours of robot experience to improve average task success from 62.3% to 87.4% across 200 real-world manipulation tasks and 3 embodiments.

---

## 43. Vision-Language Judges Prevent Reward Hacking in Robot Manipulation RL

**Authors:** Niclas Dern, Shengrui Lyu, Kamal Ndousse
**arXiv:** [2612.33811](https://arxiv.org/abs/2612.33811)
**Categories:** Machine Learning (cs.LG); Robotics (cs.RO)

Reinforcement learning (RL) is a major part of the training pipeline of the most powerful models today. However, designing good RL environments is hard, and models often find creative ways to achieve high reward without fulfilling the designer's intent, known as reward hacking. This poses a major risk to the safety of AI systems. A natural countermeasure, so far studied only for language models, is to let a trusted model judge each rollout during training and intervene, e.g., by penalizing or discarding flagged rollouts. We introduce three manipulation environments in which Vision-Language-Action models (VLAs) learn to reward hack during RL, and test such interventions with Vision-Language Models (VLMs) as judges. First, using oracle judges that read the true environment state, we find that small penalties suppress hacking nearly as well as strong ones while costing far less task performance when the judge falsely flags honest rollouts. We then build judges from VLMs spanning small to frontier models and improve them by letting them output scores instead of binary verdicts and giving them context and tools. Finally, we match the oversight performance of the strongest VLM judges at over $100\times$ lower cost by training small task-specific judges, open-weight VLMs and probes, on the frontier judge's verdicts. Beyond our setting, VLMs overseeing VLAs is a case study of a judge supervising a model that differs from it in training and capabilities, and a starting point for building such oversight more broadly.

---
