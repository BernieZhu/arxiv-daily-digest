# arXiv Daily Digest — 2026-11-30

**Mode:** direct
**Categories:** cs.AI, cs.LG, cs.RO, cs.CV
**Keywords:** VLA, RSI, RUA, agentic robot, self-improving robot, self-evolving robot, robot harness
**Papers found:** 30

---

## 1. CytoCoScientist: Within-Task Recursive Self-Improvement for Autonomous Biological Research

**Authors:** Jun Huo, Junjie Pang, Kai Liao, ..., Qijin Yin, Shaoshuai Li
**arXiv:** [2611.37495](https://arxiv.org/abs/2611.37495)
**Categories:** Artificial Intelligence (cs.AI); Biomolecules (q-bio.BM)

We present CytoCoScientist, an autonomous biological research system built for long-horizon scientific exploration that realizes within-task recursive self-improvement (RSI) under fixed model parameters across bioinformatics algorithm development and open-ended bioinformatics inquiry. During a multi-stage investigation, retrieved literature and empirical outcomes continually reshape how hypotheses, computational methods, and analytical workflows are judged and revised, separating whether a result was produced from whether it is admissible to support a conclusion. A central main agent sustains this self-correcting loop over a persistent research state through three coupled mechanisms: multi-branch evolution in explicit candidate search spaces that decouples branch selection from critique-guided revision; evidence-based control spanning pre-execution checks, layered post-execution review, completion gating, and independent outer-loop meta-review; and isolated subagent execution paired with a revisable timeline, hierarchical provenance-linked memory, and on-demand domain skills that update superseded interpretations while accumulating reusable experience. CytoCoScientist reduced three-tissue MSE by 4.7% versus MAGIC on OpenProblems and improved C-index by 0.0508 over matched DeepProg on the fixed TCGA-LUAD split. It traced within-patient sepsis trajectories, distinguished memory B-cell TOP2A elevation from compositional shifts, and examined CXCL13 origin in paired ESCC nodes. In acute aortic dissection, it aligned five blood modalities, found a cross-material SMAD3 association, and retracted an unsupported chromatin-contact claim. By coupling open-ended exploration with empirical admissibility control, CytoCoScientist enables autonomous systems to refine not only computational implementations, but also the underlying biological hypotheses, analytical designs, and scientific conclusions.

---

## 2. What Improves, Who Drives It: A Roadmap Towards Reliable Recursive Self-Improvement

**Authors:** Zhaoxu Liu, Yuyuan Feng, Sihan Huang, ..., Qinggang Zhang, Yi Chang
**arXiv:** [2611.37168](https://arxiv.org/abs/2611.37168)
**Categories:** Artificial Intelligence (cs.AI)

Recent advances in Large Language Models (LLMs) have enabled AI systems to evolve beyond conventional question answering toward agents capable of performing complex, long-horizon tasks. Along with this development, agent improvement has expanded from temporal output refinement to persistent updates of models, harnesses, and further to the continuous adaptation of environments and learning conditions. Meanwhile, feedback acquisition, utilization, and evolution have become increasingly automated, enabling agents to guide subsequent improvements. However, sustained improvements in agent capabilities do not necessarily translate into enhanced abilities to generate further improvements. Recursive Self-Improvement extends the improvement to the mechanism responsible for producing subsequent improvements. Nevertheless, achieving reliable RSI remains challenging, particularly in identifying appropriate components for evolution and obtaining valid feedback signals to guide evolutionary updates. Inappropriate evolution targets and feedback sources may lead to ineffective modifications, capability degradation, and error accumulation. To systematically analyze these two challenges for reliable RSI, this survey introduces a two-axis taxonomy comprising \textbf{What Improves} and \textbf{Who Drives Improve}, characterizing agent evolution from the complementary perspectives of evolution targets and driving mechanisms. Building on this taxonomy, we organize existing studies into seven interrelated milestones, covering output refinement, foundation model training, agent harness evolution, environment synthesis, feedback automation, agent-environment co-evolution, and recursive self-improvement. Furthermore, we systematically review representative benchmarks, practical applications, and promising research opportunities toward reliable RSI.

---

## 3. PlayCompass: Recursive Self-Improvement for Game Generation with Visually Grounded Evolving Rubrics

**Authors:** Fuxiang Zhai, Sixiang Chen, Tengjun Huang, Lei Zhu
**arXiv:** [2611.36378](https://arxiv.org/abs/2611.36378)
**Categories:** Artificial Intelligence (cs.AI); Computer Vision and Pattern Recognition (cs.CV)

Coding agents can turn text briefs into playable games whose initial builds often lack content depth and visual polish. A fixed rubric can miss opportunities for improvement that emerge as a game changes, and short gameplay recordings can omit the states needed to verify an improvement. We present PlayCompass, a training-free framework for recursive game development that pairs a fixed anchor rubric for core requirements with an evolving rubric for improvement targets. Each round, PlayCompass uses gameplay frames from the current build to propose new targets and check which targets have been met. It ranks open targets using a theme library distilled from scored tasks outside the evaluation set and frozen before evaluation. After each accepted revision, showcase demos capture the core loop and changes to inform the next rubric update. On 55 GameCraft-Bench tasks with one model in every role, PlayCompass improves the native coding agent on every task, by 14.0 points on average, and outperforms a fixed-rubric loop by 5.4 points with 32% fewer tokens; human raters prefer its games on 25 of 30 tasks.

---

## 4. CogACT2: Pretraining Simple Vision-Language-Action Models for Strong and Generalizable Robotic Manipulation

**Authors:** Yaobo Liang, Lin Luo, Chengtang Yao, ..., Baining Guo, Jiaolong Yang
**arXiv:** [2611.37948](https://arxiv.org/abs/2611.37948)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Computer Vision and Pattern Recognition (cs.CV); Machine Learning (cs.LG)

Since the emergence of vision-language-action (VLA) models, research in generalist robot manipulation has increasingly focused on more complex models, incorporating diverse priors and broader modeling frameworks. While they have delivered increasingly strong results, we investigate how far a simple, general-purpose VLA architecture can go through effective supervision and pretraining. We present CogACT2, a deliberately simple VLA model for generalist robot manipulation. Our model combines a vision-language model with an action transformer and contains only 2.4B total parameters. We curate heterogeneous robot demonstrations and unify their actions in camera space through robust calibration. To extend supervision, we introduce ImageAct, which uses scene geometry to convert still images into robot motion targets. Despite its simplicity and compact size, our model outperforms a broad range of state-of-the-art models on diverse simulation benchmarks and achieves strong performance across three real robots on bimanual manipulation and dexterous hand tasks. Comprehensive analysis demonstrates the effectiveness of ImageAct and identifies key training and inference choices that contribute to strong VLA performance. These results demonstrate that simple VLA architectures can achieve strong generalist manipulation capabilities through scalable supervision and effective pretraining.

---

## 5. Structuring Robotic Harnesses Through Adversarial and Collaborative Play

**Authors:** Hanjun Yoo, Kelvin Li, Kian Hosseinkhani, ..., Trevor Darrell, Roei Herzig
**arXiv:** [2611.37676](https://arxiv.org/abs/2611.37676)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Robotic harnesses let foundation models solve physical tasks through generated code policies. However, these policies still struggle to remain robust to variations in objects and their locations, camera views, or backgrounds, and to generalize across tasks. In this paper, we argue that refining a code policy only on the given task and scenes leaves failures in new scenes or tasks undetected until deployment. Inspired by how coaches rally with players to expose weaknesses and teach new skills, we introduce RALLY, a harness-agnostic framework that structures policy refinement as a two-player game. Alice is an additional agent that reads the policy of an existing harness (Bob) and proposes environment variations or related tasks on which Bob refines it. We consider two settings. To improve policy robustness, Alice acts as an adversary and proposes task-preserving variations (e.g., camera views or object positions) meant to break the current policy. To help the policy generalize across tasks, Alice acts as a collaborator and proposes related tasks (e.g., manipulating a different object), and Bob extends the same policy to solve each new task. We refine all policies on LIBERO. With Alice as an adversary, RALLY raises zero-shot success for ASPIRE (+19.9%), RHO (+15.0%), and GaP (+13.7%) on LIBERO-Pro, LIBERO-Plus, and LIBERO-MAX. With Alice as a collaborator, policies refined on one task of a suite reach 62.8% average success on the suite's other tasks, compared with 11.7% without Alice. Notably, RALLY enables Sonnet 5.5 to outperform Fable 5.2 at a third of its cost, and our simulation-refined policies succeed in 92.5% of real-robot trials on new tasks.

---

## 6. MemRSI: Learning Self-Improving Memory Agents via Recursive Policy-Harness Evolution

**Authors:** Litong Liu, Tianxin Wei, Yuanchen Bei, ..., Weiwei Li, Lizhu Zhang
**arXiv:** [2611.36706](https://arxiv.org/abs/2611.36706)
**Categories:** Computation and Language (cs.CL); Artificial Intelligence (cs.AI); Machine Learning (cs.LG)

Effective memory management enables personalized agents to use historical interactions and adapt to evolving user needs, and recent advances in reinforcement learning (RL) have opened new opportunities for learning memory management policies. However, memory policy learning typically relies on a harness designed in advance. As the policy improves, its remaining failure modes and learning needs change, while a fixed harness continues to organize interaction, feedback, and optimization according to its original design, which can limit further improvement. To address this challenge, this paper introduces MemRSI, a framework for learning self-improving personal memory agents through recursive policy-harness evolution. MemRSI builds a multimodal Memory Environment with a structured Memory Bank, validated operations, source evidence, and outcome feedback; initializes the manager through Memory Policy Learning with SFT and State-Conditioned GRPO (SC-GRPO); and applies Recursive Policy-Harness Evolution, in which the manager diagnoses its own failures, revises the harness, and keeps a revision only when further learning improves memory utility. On three main multimodal long-term conversational memory benchmarks, MemRSI raises the average judge score by 8.6 points over the strongest controlled baseline. A policy trained only on Mem-Gallery also improves over its untrained manager in all seven unseen evaluation settings without adaptation, by up to 11.3 points. The benefits hold across 4B, 9B, and 27B memory managers and extend to diverse answer models, including proprietary LLMs such as GPT and Claude.

---

## 7. TS-RSI: Recursive Self-Improvement in Long-Term Time Series Forecasting

**Authors:** Xinhua Miao, Bowei Yang, Zhengong Cai
**arXiv:** [2611.36174](https://arxiv.org/abs/2611.36174)
**Categories:** Machine Learning (cs.LG); Artificial Intelligence (cs.AI)

Forecasting systems increasingly let LLMs write programs and revise them from validation feedback, a loop of recursive self-improvement (RSI). We introduce TS-RSI, a pre-registered testbed on long-term time series forecasting that pairs every loop with a trivial competitor encoding the same structure by hand. TS-RSI-Code uses one LLM-written program per dataset as a feature generator for a ridge correction to a closed-form CycleNet-style learner, with gap-matched fitting and a per-horizon fallback against drift. Relative to the CycleNet cycle, it lowers error by 14-27% on the held-out PEMS datasets and costs at most 1% on the other held-out datasets. The PEMS gain is a weekly cycle: choosing a daily or weekly cycle on validation does at least as well without an LLM, and iterating on the program improves the median by at most 0.8% while validation overstates its gains. TS-RSI-Struct instead lets the LLM search the cycle length from validation feedback. Starting from a one-day prior on every dataset, it reaches the weekly cycle within three evaluations, beats random search by 4-7% with three LLMs and ties the trivial competitor, for 0.24 CNY. When the prior is wrong on two structural choices, the loop falls behind random search.

---

## 8. Stage by Stage: Coordinating Vision-Language-Action Policy and Code-as-Policy for Long-Horizon Manipulation

**Authors:** Yuchen Sun, Haoyu Wang, Hang Zhang, ..., Qi Jia, Guangtao Zhai
**arXiv:** [2611.35981](https://arxiv.org/abs/2611.35981)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Hierarchical embodied agents for long-horizon manipulation increasingly leverage vision-language models (VLMs) to coordinate pretrained vision-language-action (VLA) policies and Code-as-Policy programs. However, executor reassignment can be coupled with objective transitions, and execution context can become inconsistent across handoffs, limiting fine-grained collaboration within an unfinished objective. We introduce STAGE, an execution framework built on global-local coordination and selective context retention. The VLM planner specifies stages based on observed task progress, each defined by a fixed instruction and a completion criterion. It determines whether to continue the current stage, advance to a new stage, or initiate a recovery stage. Within each stage, the VLM planner coordinates interleaved VLA and code execution at a shared observation interval measured in action steps. STAGE preserves VLA context across executor handoffs within a stage and reinitializes it from the current observation at stage transitions. Experiments on RoboCasa365 and LIBERO-PRO demonstrate that STAGE combines the complementary strengths of VLA policies and code-as-policy programs, outperforming standalone executors and strong agentic baselines. STAGE also achieves performance competitive with recursive self-improvement methods without relying on prior target-task exploration or the resulting memory. Further analysis highlights its potential for coordinating execution across coupled goals.

---

## 9. Reinforcement Learning for VLAs Requires Updating Only a Single Layer

**Authors:** Yueru Jia, Perry Dong, Dorsa Sadigh, Chelsea Finn, Shanghang Zhang
**arXiv:** [2611.37735](https://arxiv.org/abs/2611.37735)
**Categories:** Robotics (cs.RO); Machine Learning (cs.LG)

Online reinforcement learning (RL) has shown promise for improving vision-language-action (VLA) models and unlocking new manipulation capabilities. While selective VLA fine-tuning has been studied under supervised learning, the trainable capacity required during online RL remains less understood. Unlike behavior cloning on fixed demonstrations, the action distribution used to train the VLA continually evolves through environment interaction. This raises the question: How much of a pretrained VLA must remain trainable during online RL? To investigate this question, we conduct a systematic layer-wise study in an online RL framework, where the VLA is fine-tuned alongside an edit policy and critic. Across five LIBERO tasks, updating a single action expert layer of $\pi_{0.5}$ at higher relative depth achieves performance comparable to full VLA transformer-block fine-tuning, with several layers exhibiting competitive results. Further analyses show that individual components within a single layer can support online adaptation, while localized updates induce attention redistribution across downstream frozen layers, revealing changes in network computation beyond the updated layer. We observe similar trends across two additional VLA architectures, MolmoAct2 and GR00T-N1.6. On three real-world precision manipulation tasks, single-layer adaptation achieves 30/30 successful trials per task, matching full VLA fine-tuning under the same online RL framework.

---

## 10. Gated Recursive Self-Improvement for Robot Policies: From Self-Practice to Program Adaptation

**Authors:** Zeyu Wang, Xian Wang, Yuxuan Li, ..., Yujia Zhang, Tianyu Shi
**arXiv:** [2611.36868](https://arxiv.org/abs/2611.36868)
**Categories:** Robotics (cs.RO); Machine Learning (cs.LG)

We study how a robot policy can keep improving over many rounds of practice with simulator success feedback, without costly new demonstrations. Existing self-training methods can improve policies from such feedback, but repeated practice alone does not guarantee continued progress. Each retained policy generates the next round's experience, while the training program determines how that experience is used; poor updates and ineffective programs can therefore hinder subsequent learning. We present a gated recursive self-improvement (RSI) framework for robot policies, in which a language model adapts the training program from the records of past rounds and a gate retains a candidate policy with its program only if it matches or beats its parent on the same validation placements, redrawn each round. We apply RSI to a 7B OpenVLA-OFT policy on LIBERO-Goal and LIBERO-Spatial, measuring success on 1,000 newly sampled placements per suite that training and selection never use. With a working GRPO program kept fixed, RSI raises success over twelve rounds and ends 7.3 to 8.6 points above the same loop with data from the frozen initial policy. With a behaviour-cloning program that degrades the policy when every update is accepted, the gate keeps success 8.4 to 15.5 points above the ungated loop after six rounds, and program adaptation raises success further. Starting from the same program, RSI also exceeds a tuned GRPO baseline on LIBERO-Goal by 2.2 points after six rounds, using about half the GPU-hours spent tuning and training that baseline. These results suggest judging self-training both by the policy it retains and by whether its training program can still produce useful updates.

---

## 11. Do Inference Optimisations Survive the Closed Loop? A Cross-Layer Time-Budget Analysis of SmolVLA with Jetson Orin Nano Inference

**Authors:** Yuhang Huang, Yueheng Zhang, Xinrui Shen, Zhiqiang Que
**arXiv:** [2611.36267](https://arxiv.org/abs/2611.36267)
**Categories:** Robotics (cs.RO); Hardware Architecture (cs.AR); Machine Learning (cs.LG)

Inference optimisations for vision-language-action (VLA) policies are often measured at a component or policy-call boundary, although deployment outcomes depend on whether those gains survive remote execution and the closed loop. We trace optimisation transfer for one SmolVLA checkpoint across fixed-shape components, policy calls, PC-Jetson requests and LIBERO-Spatial episodes. The PC retains simulation and evaluation, while a Jetson Orin Nano serves policy inference over HTTP; each closed-loop configuration contains 50 episodes. Relative to the released (N,E,H)=(10,1,50) setting, the selected (2,20,20) schedule reduced mean PC-local episode time from 90.8 to 28.5 s (68.6%), with observed success of 78% versus 72% and overlapping Wilson intervals. Weight-only post-training quantisation reduced stored-parameter size by up to 35.3% and peak allocation by 25.0%, but none of the configurations beat FP16 mean policy latency in Jetson-hosted hardware-in-the-loop (HIL). A TensorRT connector recovered 3.1% relative to language INT8, yet the integrated policy remained 3.5% slower than the FP16 full-policy baseline. Policy inference contributed 96.1-96.8% of mean request latency, whereas completed remote requests accounted for only 18.7-22.7% of mean episode duration. Counterfactual trace replay at E=20 covered 395/395 FP16 requests but 0/423 mixed 4/8-bit requests under a 1 s deadline. These results show that optimisation decisions change with measurement boundary and request budget. They do not constitute asynchronous control validation and are limited to one checkpoint, one edge device and simulated tasks.

---

## 12. Grasping in the Dark with In-Hand Proximity: Integrating and Verifying a New Modality in VLAs

**Authors:** Simon Won-Jin Kim, Hyung-Soon Park
**arXiv:** [2611.36143](https://arxiv.org/abs/2611.36143)
**Categories:** Robotics (cs.RO); Machine Learning (cs.LG)

Vision-language-action (VLA) models rely on cameras, so they need another sensing modality when the camera images carry no useful information. For example, a camera-only VLA cannot locate an object in complete darkness. In-hand time-of-flight (ToF) proximity sensors, which measure distance by timing how long infrared light takes to bounce off the target object and return, could fill this gap. To our knowledge, however, no VLA has yet used in-hand ToF proximity sensing together with vision. We integrate ToF proximity sensing into the $\pi_{0.5}$ VLA model and call the result the vision-proximity-language-action (VPLA) policy. We test the VPLA policy on taking a Pringles can out of a curtained shelf in complete darkness (0.0 lux), where the camera images carry no information about the Pringles can's location. In an offline exchange test, which replaces only the ToF input with the reading of another demonstration, the VPLA policy ignored the ToF input under standard fine-tuning with the robot's joint angles in its prompt and a ToF encoder trained from scratch. Removing the joint angles from the prompt, pre-training and freezing the ToF encoder, and collecting more demonstrations at the edges and corners of the workspace together made the VPLA policy rely on the ToF input. In blinded robot trials at 16 Pringles can positions not seen in the demonstrations, the VPLA policy approached, grasped and pulled out the Pringles can in all 16 trials. Two controls, a policy whose ToF readings were all marked invalid and a camera-only VLA, approached in 1 and 3 trials (3 expected by chance) and never grasped. In 16 further trials on the following night, in which the operator knew which policy was running, the VPLA policy under standard fine-tuning approached in none.

---

## 13. What Transfers in Robot Learning? Taxonomy and Evidence from Domain Randomization to VLA Models

**Authors:** Yuanzhi He, Jiayu Xu
**arXiv:** [2611.35605](https://arxiv.org/abs/2611.35605)
**Categories:** Robotics (cs.RO); Machine Learning (cs.LG)

Transfer learning allows robots to reuse experience when target-specific data are expensive. This survey organizes a curated corpus of 232 works through November 2026 along two axes: five source-to-target gaps (simulation to reality, task to task, embodiment to embodiment, human to robot, and web to robot) and five forms of transferred knowledge (data, representations, parameters and policies, models and simulators, and task conditioning). Each gap is reviewed through its mechanisms, representative evidence, and failure modes. A classical domain-adaptation bound provides a diagnostic vocabulary, with explicit limits for closed-loop control. We grade one focal transfer claim from each of 185 papers on an E0-E4 comparison-control scale and provide the complete coding. Within the coded subset, 145 claims (78.4%) isolate the transferred artifact, while 15 (8.1%) additionally report dispersion; no independent replication meeting the stated definition was identified in the corpus. These findings concern reported comparisons rather than field-wide evidence quality. The modern pretrain, fine-tune, and post-train pipeline recombines classical transfer mechanisms while retaining their problems of source mismatch, negative transfer, and retention. Cross-gap synthesis links practical source selection to target-relevant coverage, compatible observation-action interfaces, matched adaptation budgets, and retention testing. Open problems include transferability prediction, harmful-mixture detection, physical validation of world models, and evaluation across laboratories.

---

## 14. Metric-VLA: Closing the Loop Between 3D Object Pose and Action

**Authors:** Weihang Li, Junwen Huang, Muayad Chalabi, ..., Slobodan Ilic, Benjamin Busam
**arXiv:** [2611.37830](https://arxiv.org/abs/2611.37830)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

Vision-language-action (VLA) policies learn diverse manipulation skills from large-scale, task-oriented datasets, yet often struggle with metric instructions such as "move the bottle 10 cm to the right". Following these commands requires tracking the object's motion and determining how much remains to reach the target, quantities that current VLAs typically leave implicit. We present Metric-VLA, which closes the loop directly between 3D object pose and action. A goal reasoner combines visual grounding with geometric composition to translate the instruction into a 3D object goal pose. Two continuous pose tokens provide the action expert with the current pose of the commanded object and its remaining residual to the goal. After each action chunk, a CAD-free tracker fuses visual tracks with gripper kinematics to update the object pose and goal residual. The consequence of acting becomes the next condition for planning. We evaluate metric instructions, spatial relations, and their compositions using the achieved object pose. For this, we introduce LIBERO-Pose and ROP to benchmark simulated and real robot actions. On LIBERO-Pose, Metric-VLA outperforms the strongest of seven learned baselines, raising overall success from 17.4% to 71.3%; on ROP, it improves over $\pi_{0.5}$ from 24.0% to 72.7%. Project page: this https URL

---

## 15. How Much Has Embodied AI Progressed? A Meta-Analysis on Robot Manipulation Benchmarks vs. VLA, WAM, and LLM Agents

**Authors:** Gang Yang, Nigel Jian Wei Goh, Shuo Sun, ..., Marcelo H. Ang Jr., Thomas W. Malone
**arXiv:** [2611.37509](https://arxiv.org/abs/2611.37509)
**Categories:** Robotics (cs.RO)

Robot manipulation policies, from vision-language-action models (VLAs) and world-action models (WAMs) to, most recently, large language model (LLM) agents, now improve within months. However, each benchmark separates them only over a narrow range: older benchmarks saturate, while on newer ones most policies score in the single digits, so policies evaluated on different benchmarks cannot be compared and the pace of progress cannot be measured. We place policy capabilities and task difficulties from different benchmarks on one Elo scale, linking the benchmarks through the policies they share, as test linking does for exams in educational measurement; on this scale, a policy's odds of success on a task are the ratio of its capability to the task's difficulty. Applied to 44 policies released between December 2022 and October 2026 on LIBERO, SimplerEnv, RoboTwin 2.0 and RoboDojo (212 test cases, 395,092 trials), the scale predicts a policy's results on a benchmark hidden from the fit with an error of 6.8 points in mean score, against 11.9 for the per-task average. On this unified scale, today's best policy is about 18 times as capable as RT-1. On average, policy capability doubled every 8.5 months, and since June 2026 the best policy has improved about ten times as fast as before. Meanwhile, the difficulty of new benchmarks grew about 8.5-fold a year (95% CI: 2-36): the median task of today's hardest benchmark, RoboDojo, is about 1,200 times as difficult as LIBERO's. Benchmarks that were hard at release saturated 7 to 21 months later, and every benchmark except RoboDojo is already saturated. If the pace since June 2026 holds, the best policy will saturate RoboDojo around September 2027, and the tasks that remain hard, open-ended tasks in randomized scenes, are where the next benchmark should build.

---

## 16. Imagination Needs the Right History: World-Action Models versus VLAs for Long-Horizon Dexterous Bimanual Manipulation

**Authors:** Ji Pei
**arXiv:** [2611.37173](https://arxiv.org/abs/2611.37173)
**Categories:** Robotics (cs.RO)

World-action models (WAMs) predict future video together with actions, on the premise that a policy which imagines the future acts better. We test whether this foresight survives deployment, on a nine-stage bimanual routine with two 7-DoF arms and two 20-DoF hands, learned from 2,932 glove-teleoperated demonstrations. A flow-matching VLA and a video-diffusion WAM are trained on the same data with the same action space, served through the same interface and compared offline on held-out episodes. Deployment takes three things from the WAM. History: with the dense visual history it was trained on, the WAM is 1.9 mm more accurate than the VLA, and a control trained without video prediction attributes 0.8 mm of this to imagining the future; with the one frame per request that a robot actually sends, the lead is gone. Time: scored on the actions executed after each policy's measured latency (100 vs. 308 ms), the VLA is 4.0 mm more accurate, and the WAM stays ahead only in keeping a resting hand still. Continuity: both policies jump about 19 mm where consecutive action chunks meet, three times the natural per-frame motion. We turn these observations into four falsifiable hypotheses and a paired, operator-blind real-robot protocol.

---

## 17. RoboMite: Benchmarking Agentic Robots in Multi-Turn Manipulation with Cross-Task Dependencies

**Authors:** Shilin Ma, Mu Lin, Chubin Zhang, ..., Xuantang Xiong, Yansong Tang
**arXiv:** [2611.37041](https://arxiv.org/abs/2611.37041)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

Recent advances in agentic robots have demonstrated strong manipulation capabilities by integrating foundation models with low-level control policies. However, existing manipulation benchmarks predominantly evaluate agents through isolated task episodes, leaving their ability to leverage accumulated experience across successive tasks insufficiently explored. To bridge this gap, we introduce RoboMite, a benchmark for multi-round interdependent manipulation task evaluation, where later tasks depend on information acquired or generated during earlier tasks. Specifically, RoboMite encompasses four types of cross-task dependencies: Interaction-History for tracking changes caused by prior actions, Incidental-Information for recalling details incidentally observed during earlier tasks, Evidence-Based Reasoning for determining subsequent actions by integrating evidence, and Pattern-Induction for inferring and applying user preferences. We construct 17 multi-turn task suites and develop an LLM-driven data generation pipeline, yielding 1,700 high-quality demonstrations comprising 16,622 annotated atomic task segments. We further establish a unified evaluation framework spanning agent harnesses, foundation models, and manipulation tools. Experiments demonstrate that structured representations of prior interactions improve full-sequence success by 4.9 percentage points compared with a keyframe-only baseline. Furthermore, while VLA-based manipulation slightly outperforms Code-as-Policy execution, providing privileged object pose information substantially improves the latter's full-sequence success by 21.1 percentage points, highlighting the importance of accurate object grounding.

---

## 18. Beyond Global Instructions: Stage-Aware Coordination for Long-Horizon VLA Manipulation

**Authors:** Jingwei Zhang, Xiangrong Sun, Lu Zhang, Zhi-yong Liu
**arXiv:** [2611.37013](https://arxiv.org/abs/2611.37013)
**Categories:** Robotics (cs.RO)

Despite recent progress in VLA models, achieving reliable long-horizon manipulation remains a significant challenge. Our experiments reveal that model success rates drop sharply as task length increases; we hypothesize that as execution unfolds, both task progress and cross-stage dependencies become obscured, posing challenges that current end-to-end approaches have yet to resolve. Based on this observation, we first identify two interrelated bottlenecks in coordinating the different stages of a task: (1) "When to switch": verifying both current-stage completion and next-stage readiness without privileged simulator states or frequent VLM queries; (2) "How to switch": conveying stage information without disrupting the pretrained executor's action generation. To address these issues, we introduce a lightweight stage manager that can be integrated into pretrained VLAs. For "when", a fast monitor combines execution-status predictions and temporal action discrepancy to invoke VLM-based semantic verification. For "how", we employ context-preserving prompting or a lightweight stage residual adapter for prompt-sensitive executors. Experiments show our approach achieves increasingly pronounced gains on longer task compositions. On six RoboCasa365 tasks with at least six subtasks, our stage management improves GR00T N1.5 success from 11.67% to 23.00%, and XR-1 success from 36.33% to 40.00%. On five RoboTwin 2.0 tasks, pi0.5 improves from 58.00% to 67.60%. These findings highlight explicit stage coordination and executor-compatible conditioning as important directions for reliable long-horizon VLA manipulation.

---

## 19. SAGE-3D: Semantic-Aware 3D Representations for Generalizable Vision-Language-Action Models

**Authors:** Pengxiang Ding, Xuanxuan An, Kexian Yu, ..., Donglin Wang, Ning Ding
**arXiv:** [2611.36815](https://arxiv.org/abs/2611.36815)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

Vision-Language-Action (VLA) models have shown strong potential for language-conditioned robotic manipulation, but their reliance on 2D visual backbones limits precise reasoning about depth, spatial relations, and contact-rich actions. We propose SAGE-3D, a semantic-aware 3D VLA framework that aligns geometric structure with task semantics for instruction-conditioned action prediction. Motivated by representation analysis, our key insight is that effective 3D VLA policies require both transferable geometric cues and instruction-relevant semantic grounding: geometry should not be injected as an isolated modality, but organized around objects, relations, and affordances relevant to the task. To realize this, SAGE-3D introduces a 3D Semantic-Aware Feature Generator (SAFG), which integrates RGB semantics, depth information, and task instructions to produce 3D Reasoning Tokens. These tokens are injected into the action head through a FiLM-based geometry-conditioned decoder, allowing semantic-aware spatial context to directly modulate action generation. Extensive experiments in simulation and real-world manipulation show that SAGE-3D improves overall benchmark performance and training efficiency, with the largest gains on spatially demanding tasks. Notably, SAGE-3D reaches 100% success on LIBERO-Spatial, establishing a new state-of-the-art result and, to our knowledge, the first result to saturate this benchmark.

---

## 20. How Force Enters Matters: FiLM Conditioning for Behavior-Cloned VLA Policies

**Authors:** Chanho Lee
**arXiv:** [2611.36786](https://arxiv.org/abs/2611.36786)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) policies increasingly receive wrist wrench and contact signals in their state, yet a behavior-cloned policy given the full wrench can still fail to bind its behavior to it. On a real-robot suction picking task with a force-sensitive payload -- a hard contact-force limit, so that force must govern when the descent ends -- a naively fine-tuned VLA shows the familiar failure: the wrench in its state does not come to govern its behavior, and it presses on through contact until an external safety limit intervenes. We present a conditioning pathway that changes how force is delivered, not what is delivered: a condition vector $\hat{c}$ (contact, force magnitude, seal) computed from signals the policy already receives and fed to the VLA through a FiLM layer. The pathway has three properties. It is drop-in: no backbone change, no new information, no cost in imitation error, and, since it touches only the state input, it applies to any VLA that consumes a proprioceptive state. It is retrofittable: attached to an already-trained naive policy and trained further on the same demonstrations, it rewires how that policy responds to force. And it generalizes beyond the demonstrations: because force magnitude reaches the action through FiLM's affine modulation, the policy brakes harder the harder it is pressed, stopping and retreating at forces beyond the demonstrations, where imitation alone leaves the response unspecified; and because the stop is tied to force rather than to appearance, picks succeed at a stack height absent from training. We also ran it on our robot: every FiLM-policy pick stops on its own at low contact force, whereas the naive policy drives contact force past the limit in every attempt, and on-robot counterfactual probes reproduce the offline crossover.

---

## 21. MotionMEM: Self-Supervised Motion Tokens as Memory for Vision-Language-Action Policies

**Authors:** Hongze Fu, Shaolong Li, Byeongju Woo, ..., Joyce Chai, Nima Fazeli
**arXiv:** [2611.36715](https://arxiv.org/abs/2611.36715)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

Robot manipulation often requires memory of earlier events, such as how many objects have been placed into a bin. A common memory for vision-language-action policies is a sparse set of sampled past frames. However, frames miss what happens between the sampled instants, and denser sampling raises the computational cost with every added frame. We introduce MotionMEM, which augments the frame memory with self-supervised motion tokens that record the changes between the sampled frames. A motion encoder, built on a frozen video VAE, summarizes each completed window of video into a single token. It is trained to reconstruct the rest of a window from its first frame, so the token captures what changed rather than appearance. On four motion-centric tasks derived from RoboMME, with the memory injected by modulation, adding frames to $\pi_{0.5}$ stops helping at 45% success, even with eight times the memory. In contrast, MotionMEM reaches 54% with about one sixth of those tokens. Frozen video features and an encoder trained by the action loss alone do not close this gap. The gain carries over to context injection on the same tasks, and to the 16 general memory tasks of RoboMME. Project website: this https URL

---

## 22. Do Navigation VLA Models Ground What They Are Told? An Empirical Audit of Landmark-Vision Alignment in VLN

**Authors:** Josh Qixuan Sun, Xiaoying Xing, Yurun Chen, ..., Wentao Zhu, Mark Crowley
**arXiv:** [2611.36423](https://arxiv.org/abs/2611.36423)
**Categories:** Robotics (cs.RO)

Vision-and-language navigation (VLN) requires models to connect route instructions with visual observations when selecting actions, but standard navigation metrics do not reveal which visual evidence supports those actions. We introduce LandMarkVLN, a 7,228-sample evaluation dataset constructed from VLN benchmarks. Each sample contains a navigation instruction, a landmark phrase naming one physical object, current and historical observations, same-instance landmark masks, and local reference actions. Using LandMarkVLN, we audit eight released navigation VLA models with two complementary analyses. First, attribution-based vision-action (VxA) analysis measures whether visual attribution localizes the named landmark and whether such localization is more frequent for acceptable local actions. Only two of 60 VxA evaluations support a positive vision-action association. Second, matched visual intervention compares the output change caused by editing the landmark region with that caused by applying the same edit to a comparable non-landmark region. To distinguish landmark-specific effects from general visual responsiveness, we also apply a full-frame edit that removes image structure from all observations in the evaluated temporal scope. All 23 configurations show a positive mean response to the full-frame edit, but only six support a larger response to the landmark than to the matched control. These results show that acceptable local actions and broad visual sensitivity are not, by themselves, reliable evidence that navigation VLA models rely on the instructed landmarks.

---

## 23. HuScale: Scalable Task-Level Data Generation for Humanoid Loco-Manipulation with KeypointVLA

**Authors:** Guanyu Cai, Zheng Cao, Quanbao Lin, ..., Tianchen Deng, Yao Mu
**arXiv:** [2611.36260](https://arxiv.org/abs/2611.36260)
**Categories:** Robotics (cs.RO)

Scaling humanoid loco-manipulation requires diverse demonstrations of whole-body interaction. However, reliance on human motion demonstrations or per-trajectory engineering remains a major bottleneck to scaling up data generation. We introduce HuScale, a pipeline for scalable task-level data generation and humanoid loco-manipulation with KeypointVLA. For data generation, reusable atomic skills are calibrated through object-centric keypoint poses specified at keyframes by human operators or GPT6 Astra. HuScale then composes these skills into whole-body reference sequences. A shared whole-body tracker is trained to execute these references across randomized scenes, both in simulation and in the real world, enabling scalable task-level data generation without task-specific human motion demonstrations. Successful rollouts yield synchronized visual observations and whole-body actions paired with task instructions. For policy learning and execution, KeypointVLA uses a keypoint-based action head to learn spatial targets from the generated demonstrations. Conditioned on previous action chunks, it learns through blended-target supervision to support error correction and continuity across chunks. Experiments show that HuScale generates up to 683 trajectories (8.62 hours of demonstration data) per hour on a single NVIDIA RTX 4090. A data study across three VLA backbones and six tasks verifies the utility of the generated demonstrations for policy training. We also demonstrate that KeypointVLA, combined with visual augmentation, enables zero-shot transfer to a physical Unitree G1 without real-world demonstrations.

---

## 24. PACE-Bench: Physical-interaction Attribution and Capability Evaluation for Vision-Language-Action Policies

**Authors:** Ta Khanh Ly, Dung D Le
**arXiv:** [2611.36256](https://arxiv.org/abs/2611.36256)
**Categories:** Robotics (cs.RO)

Task-success rates rank Vision-Language-Action (VLA) policies, but a single end-to-end score cannot explain where one policy gains an advantage over another during physical interaction. We introduce PACE-Bench, an interaction-centric evaluation framework that maps closed-loop VLA execution into physically meaningful stages: APPROACH, CONTACT, GRASP, STABLE HOLD, and GOAL COMPLETION. Using evaluator-only simulator state, PACE-Bench supports capability profiling, cross-model capability comparison, stage-wise failure attribution, and matched performance-gap attribution, which decomposes an observed task-success difference into net contributions from stage-specific failure modes on matched episodes.
We evaluate pi_0.5, UniVLA, and OpenVLA on 380 matched episodes per policy across four LIBERO suites, obtaining task success rates of 97.4%, 90.8%, and 71.1%, respectively. The attribution analysis reveals that different performance gaps have distinct interaction-level compositions. For UniVLA over OpenVLA, 60% of the net gap is associated with pre-grasp failures, whereas Place/Insert is the largest classified contributor to the pi_0.5-UniVLA gap (36%). Meanwhile, conditional on an observed grasp, STABLE HOLD is nearly saturated across all three policies (98.5-99.7%) despite task-success gaps as large as 26.3 points.
PACE-Bench therefore turns aggregate benchmark differences into stage-level behavioral diagnoses, revealing not only whether VLA performance differs, but which physical failure modes are associated with the observed performance gap.

---

## 25. TrailBlazer-R: Speculative Decoding for Autoregressive Vision-Language-Action Models in Robotics

**Authors:** Haibo Hu, Weilan Wang, Qiao Li, Nan Guan, Chun Jason Xue
**arXiv:** [2611.36064](https://arxiv.org/abs/2611.36064)
**Categories:** Robotics (cs.RO)

Low-latency inference is essential for deploying autoregressive vision-language-action (VLA) models in robotic manipulation. However, existing acceleration methods often reduce computation without fully addressing the serial dependencies of action generation. We introduce TrailBlazer-R, an approximate speculative decoding framework whose lightweight drafters chart candidate action paths ahead of the frozen target, creating opportunities for parallel inference. We simplify complex seven-dimensional action prediction into three focused behavioral tasks: translational continuity, rotational continuity, and grasp timing. This decomposition enables accurate proposals from lightweight, non-autoregressive drafters trained on target-generated actions. Speculative parallel generation then brings these independently generated components together for joint evaluation in one causal target-model forward pass. Controller-aware acceptance applies motion tolerances in physical units and requires gripper-state agreement, providing interpretable criteria for accepting complete actions while maintaining comparable task performance. Experiments with WorldVLA and RynnVLA-002 achieve $1.42$--$1.44\times$ task-completion speedups across four LIBERO suites on NVIDIA L20 servers, within 0.2 percentage points of the native policies' success rates on average. Deployment on Jetson AGX Orin 64GB further achieves $1.42$--$1.52\times$ task-completion speedups on selected LIBERO-Spatial tasks. Our code is this https URL

---

## 26. Anchoring Attention in Clutter: Mask-Guided Latent Distillation for Vision-Language-Action Towards Dexterous Grasping

**Authors:** Xuanyu Zhang, He Li, Xinxiang Lou, ..., Zhongxiang Zhou, Rong Xiong
**arXiv:** [2611.35840](https://arxiv.org/abs/2611.35840)
**Categories:** Robotics (cs.RO)

Dexterous grasping in densely packed same-category clutter remains challenging for Vision-Language-Action (VLA) policies, in part because text-prompted VLAs provide little guidance for selecting among visually identical instances. Although external object masks are commonly provided as visual prompts, making the mask visible does not ensure that the policy maintains focused attention on the masked object -- a failure mode especially consequential for dexterous-hand grasping, where small object-grounding errors directly affect contact and closure. We introduce FOCUS, a novel method for Foreground-aware, Object-anchored Continuous grasping that Uses Self-distillation to turn the mask from a passive visual prompt into a training-time alignment signal internalized by the action pathway. During training, FOCUS injects a mask-derived additive bias into the action expert's cross-attention and distills the resulting object-anchored representation into a bias-free pathway, encouraging control to be related to the mask-specified object region rather than object-specific appearance or illumination. To support sequential grasping across multiple objects, a lightweight progress query token co-attends with state and action tokens to trigger subtask termination and provide phase-aware context. In real-robot experiments at two levels of inter-instance distinguishability, FOCUS achieves 67.5% average grasp success, surpassing all four VLA baselines by at least 26.9 percentage points, with the largest margin (+34.6 points) on the most challenging setting. Additional experiments confirm FOCUS's robustness to unseen object categories (58.4%) and unseen lighting conditions (60.1%), where all four baselines fall below 31%.

---

## 27. Mem-TTT: Plug-in Memory for Pretrained VLAs via Recall-Supervised Test-Time Training

**Authors:** Mingzhe Ye, Xiao Xia, Congsheng Xu, ..., Xinjun Sheng, Zhijie Deng
**arXiv:** [2611.35793](https://arxiv.org/abs/2611.35793)
**Categories:** Robotics (cs.RO)

Test-time training (TTT) equips vision-language-action (VLA) policies with episodic memory by adapting fast weights online. However, training one flat state end to end with the action loss can overwrite early cues, leaves retention unsupervised, and forces slow sequential optimization. We present Mem-TTT, a plug-in, self-supervised multimodal memory bank for pretrained VLAs. Parallel visual and action streams write frozen-VLM tokens and executed action chunks into bounded short-window fast-weight encoders, then recursively fold completed windows into a hierarchical merge tree in logarithmic depth. Supervised via timestamped recall to reconstruct past visual features and actions from raw demonstrations, memory learning decouples from policy control, unlocking exact offline causal caching and $7.1\times$ faster policy optimization steps via near-zero-initialized gated adapters. Across VLA backbones, Mem-TTT boosts GR00T N1.7 on RMBench from 23.4% to 79.9%, nearly doubles $\pi_{0.5}$ success on RoboMME while outperforming the benchmark's end-to-end TTT baseline by 12.7 points, and lifts four-task mean success on real-robot bimanual dexterous manipulation from 33.5% to 77.8%. Project website: this https URL

---

## 28. What Transfers from Judging Grasps? Graded Action Assessment as Pre-Training for Vision-Language-Action Models

**Authors:** Jayaraman J. Thiagarajan, Rushil Anirudh, Bharathan Balaji
**arXiv:** [2611.35161](https://arxiv.org/abs/2611.35161)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

Vision-language-action (VLA) policies inherit their visual and spatial understanding from a pre-trained vision-language backbone, yet further pre-training with descriptive robot objectives such as embodied visual question answering yields little downstream benefit. We ask whether an evaluative objective, judging which of several nearby candidate actions is physically viable, transfers better. We introduce Action Assessment Pre-Training (AAPT), which trains a VLM to assess a scene and a candidate grasp, given as a 6-DoF pose and a gripper width, generate a physical reasoning trace about the contact geometry, and output a graded viability score. Candidates are synthesized around annotated successes, so many comparisons involve near-misses that differ by millimeters or degrees. After pre-training, the assessment interface is discarded and only the backbone initializes the policy. Controls on identical candidates and matched seeds probe what transfers. Graded targets beat a predictive control supervised by simulated collision and stability outcomes on every seed, a ranking reward adds a gain that compute-matched continued training does not reproduce, and breaking the correspondence between a candidate and either its trace or its score removes the gain in seed-1 alignment diagnostics. Across two VLA pipelines, AAPT reaches $88.8\%$ on zero-shot LIBERO-Plus and $4.54$ on CALVIN ABC$\rightarrow$D, gains most under camera and sensor perturbations, and with half of the demonstrations already exceeds a base policy trained on all of them.

---

## 29. Focus and Follow: Action-Guided Patch Allocation with Temporal Priors for Vision-Language-Action Models

**Authors:** Yunkai Guo, Chenhui Shi, Genming Cui, ..., Haoran Jiang, Yihong Wu
**arXiv:** [2611.35694](https://arxiv.org/abs/2611.35694)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Robotics (cs.RO)

Recently, vision-language-action (VLA) models have demonstrated exceptional capability in completing specified tasks. However, most VLAs allocate the same patch density to task-relevant regions as to the background. Existing solutions attempt to implicitly strengthen attention of encoded patch features or explicitly increase patches of task-relevant regions through local image cropping, but the former leaves the initial patch allocation unchanged and the latter needs a substantial computational cost. In addition, we observe that the internal attention distribution of the VLA exhibits short-term continuity along manipulation trajectories. Based on these insights, we propose Focus and Follow (FoFo), an action-guided patch density allocation framework that uses historical attention as a temporal prior. Specifically, Focus uses an action-guided allocation state to assign more patches to task-relevant regions before visual encoding while preserving full-image coverage. Follow uses the historical frame's attention to determine the allocation state of the current frame and repeats this process at each step. We further introduce a training strategy, which reuses the allocation state of the current frame to provide temporal priors for two adjacent frames along the trajectory, avoiding repeated historical-attention computation. Extensive evaluations in simulation and real-world environments demonstrate that FoFo can significantly improve model success rates with only a few fine-tuning steps and 2.6 ms of additional inference delay, while achieving a significant $5.31\times$ training speedup over historical-attention recomputation.

---

## 30. Benchmarking Without Teaching: Unlearnable Robotic Demonstrations for Vision-Language-Action Models

**Authors:** Jiaming He, Shizhe Zhang, Jingsong Liang, ..., Wanhua Li, Xudong Jiang
**arXiv:** [2611.35392](https://arxiv.org/abs/2611.35392)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

A public benchmark for offline policy evaluation also exposes the same robot demonstrations to unauthorized training. Existing unlearnable examples can undermine training, but preserving the appearance of demonstrations does not ensure that frozen policies make comparable predictions on them. We introduce Mute to protect robot demonstrations for vision-language-action models while preserving their value as an offline benchmark. The method builds on an asymmetry between training and evaluation: a perturbation can be a shortcut for a learner even when it barely changes a frozen policy's predictions. Mute encodes continuous action windows as weights over shared noise patterns, selecting patterns that strongly activate pretrained visual encoders while eliciting weak responses from frozen reference policies. It places these patterns on the least sensitive image tiles and verifies both action-error changes and prediction drift before release. Across three LIBERO suites, SmolVLA trained on protected demonstrations achieves at most 7% task success, compared with 74--85% of clean training, while the reference's action error changes by at most 2%. Protection also extends to Meta-World, RoboTwin and SO-100, and transfers to OpenVLA. On a real bimanual robot, $\pi_0$ trained on protected demonstrations fails every trial for which clean training achieves high success.

---
