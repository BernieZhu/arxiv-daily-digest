# arXiv Daily Digest — 2026-12-24

**Mode:** direct
**Categories:** cs.AI, cs.LG, cs.RO, cs.CV
**Keywords:** VLA, RSI, RUA, agentic robot, self-improving robot, self-evolving robot, robot harness
**Papers found:** 10

---

## 1. Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop and Gate

**Authors:** Guanxu Chen, Qihao Lin, Jingyi Yang, ..., Zhuan Shi, Jing Shao
**arXiv:** [2612.39353](https://arxiv.org/abs/2612.39353)
**Categories:** Artificial Intelligence (cs.AI)

We present Multivac-RSI, a platform for general recursive self-improvement aimed at evolving arbitrary objects toward diverse objectives. Acting as a mediated bridge between improvement algorithms and experimental environments, the platform pairs a Unified Loop with a Unified Gate. The Unified Loop supports flexible composition and dynamic rewriting of evolutionary algorithms. Its self-similar recursive nesting further enables agents to iterate on their own improvement methods. The Unified Gate provides controlled access to heterogeneous devices and operating environments. This standardized boundary guarantees safe execution and reliable evaluation across diverse tasks. We validate \texttt{Multivac-RSI} across multimodal channels (text, image, video, and audio) and heterogeneous devices (CPUs, GPUs, KVM desktops, containers, and 3D simulators). Experiments spanning scientific discovery, computer use, embodied manipulation, and network optimization demonstrate both live self-adjustment of evolutionary algorithms and seamless integration of diverse scenarios.

---

## 2. What Makes a Good Harness for Robot-Use Agents?

**Authors:** Hengyi Liu, Jiawei Gu, Linjie Li, ..., Manling Li, Ranjay Krishna
**arXiv:** [2612.38661](https://arxiv.org/abs/2612.38661)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

When a model writes code to control a robot, which decisions should the program make on its own? We argue that the program should handle corrections that cannot wait for the model's next reply. For actions that would be hard to undo, the model should use the program to check its plan before the robot moves. We build Robo-Pi, a simple, extensible harness that runs the model's code in a persistent Python workspace. Its core can schedule a controller to read sensors and adjust commands while the model reasons. Before issuing a motion command, the program can use saved depth maps and camera calibration to check a planned path for collisions. Skills written in plain text can guide the choice of checks, and the program can call learned control policies as tools. With GPT-6.1 Sol at high reasoning effort, Robo-Pi closely matched Codex's success rate across all 481 Embodied First Exam (EFE) Standard core tasks. It used 48.8% fewer input tokens per trial. Robo-Pi's simple, modular design provides a common baseline for studying what makes a good harness for robot use. The harness should let the program correct actions between model calls and supply tools the model struggles to replace with its own code.

---

## 3. WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model

**Authors:** Guangyang Wu, Zhibin Qin, Wenting Luan, ..., Yongbin Zheng, Xiaohong Liu
**arXiv:** [2612.38306](https://arxiv.org/abs/2612.38306)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Robot-use agents let an off-the-shelf language-model agent operate a robot through software, with no robot data and no training. A coding agent, however, owes much of its competence to its environment: a repository keeps what it has learned, and tests check a change before it ships. A robot's world offers neither and has no undo, so robot-use agents learn by trial and error on the robot and largely relearn in every task. We argue that the agent should grow its own world model while it acts, and present WorldRUA, which rehearses every program in this model and runs on the robot only the steps that the rehearsal certifies as safe. Growing the model raises three questions. How much to model: only enough to decide the next step, a criterion we call plan sufficiency, which yields a foveated model, coarse everywhere and precise where the next contact depends on it. When to look: only when a step cannot be certified; the model then names what is in doubt, and the agent actively moves a camera to find out. What to keep: the model itself, which is persistent and stays with the scene, so later tasks start from what is already known. On RoboTwin 2.0, WorldRUA succeeds in 90.6% of episodes, against 85.0% for the strongest robot-use agent with the same agent model, and takes 37% less time per episode. The gain holds with a weaker open-weights agent model, with which WorldRUA takes 58% fewer environment steps than the same baseline on LIBERO-PRO. Relative to the stronger model, the weaker one doubles the model calls but adds only a tenth more environment steps: its extra trial and error stays in the world model, off the robot. On a real dual-arm robot, the same system completes 8 of 12 trials across three multi-stage tasks without human intervention, against 5 for the best prior robot-use agent, and scene memory makes later tasks in a familiar scene 1.7x faster.

---

## 4. MARLIN-VLA: Motion-Aware Representation Learning with Intermediate-Layer Networks for Disturbed Docking

**Authors:** Qiulin Ding, Yue Jin, Aoming Liang, ..., Hao Chen, Weicheng Cui
**arXiv:** [2612.39048](https://arxiv.org/abs/2612.39048)
**Categories:** Robotics (cs.RO)

Vision-language-action models show strong capabilities in manipulation tasks, but they struggle with fine manipulation when targets undergo wind disturbances. Docking manipulation is a representative and challenging task. This paper introduces MARLIN-VLA to address this challenge through two complementary mechanisms. A simulated event-like motion map injects temporal motion cues from causal RGB inputs. Intermediate hidden-layer auxiliary supervision anchors physical docking geometry. In simulation, MARLIN-VLA improves strict docking success from 23.1% to 46.9% on OpenVLA-OFT, from 11.1% to 27.3% on SmolVLA, and from 34.9% to 44.7% on pi0.5. On physical robot hardware, MARLIN-VLA raises the replay success rate from 11.7% to 32.2% and successfully executes closed-loop docking under real wind loads. Ablation experiments also confirm the complementary benefits of SEMM and SEAL. To examine the effect of supervision depth, we train 19 models with different layer configurations. We evaluate them over 8,550 closed-loop simulation episodes to map supervision depth to docking performance. The best-performing configuration among those evaluated achieves a 57.5% relative improvement in docking success over conventional final-layer supervision. This work provides valuable insight into auxiliary task design and hidden-space representation learning in VLAs.

---

## 5. JevBot: Embodied Decision Models as Efficient Robot-Use Agents

**Authors:** Tianshan Zhang, Arsh Chawla, Akira Zhao, ..., Hao Tang, Zeyu Zhang
**arXiv:** [2612.38446](https://arxiv.org/abs/2612.38446)
**Categories:** Robotics (cs.RO)

Robot-use agents (RUAs) operate a robot in the way that computer-use agents operate a computer: a vision-language model observes the camera images and decides the next move. However, recent RUAs reason for thousands of tokens before every move, so a single round takes seconds even on a datacenter GPU. We present JevBot, an RUA built on a decision model that generates no text: in each round, it answers eight choice questions about the next keyframe of the arm in one forward pass, and a motion planner moves the arm there. To train a model that does not reason, we introduce robot-use reinforcement learning (RURL): after supervised training on keyframes from demonstrations, the model learns from its own rollouts in simulation with a binary task reward. On RLBench-18, JevBot reaches 59.1% success at 0.331 s per round on one A800, and on a real robot it succeeds in 100 of 120 trials without any real-robot data.

---

## 6. NUDGE: Efficient Structured Action Correction for Vision-Language-Action Models under Latency

**Authors:** Youngjin Hong, Tian Xie, Mingen Li, ..., Yang Zhao, Changhyun Choi
**arXiv:** [2612.38437](https://arxiv.org/abs/2612.38437)
**Categories:** Robotics (cs.RO)

Vision-language-action models bring about inference delays that can leave commands based on earlier observations, which leads to a temporal mismatch with the current robot state. We present NUDGE, an efficient per-step action corrector that adjusts delayed VLA commands using current robot state, visual feedback, and recent action history, without any language or VLA hidden features. Rather than predicting an arbitrary action offset, it learns a bounded transform around the VLA's nominal action. We also regularize deviation from the nominal action to prevent action correction from competing with the nominal action. NUDGE constructs correction pairs from recorded demonstrations, aligning stale actions from offline inference of the frozen VLA with later recorded observations and expert actions. Across 40 LIBERO tasks, NUDGE achieves success comparable to the evaluated A2C2 corrector at the two largest trained delays, with 38.5 times fewer parameters and 12.9% lower action jerk in simulation. NUDGE+, which uses the same architecture but trains on delayed rollouts, raises success at unseen delays on LIBERO Spatial. On one physical ALOHA2 insertion task with SmolVLA and 30 trials per condition, NUDGE achieves 80.0% success at natural inference latency and 70.0% under approximately one-second delays, versus 70.0% and 53.3% for naive asynchronous execution. These results support compact, structured correction as an efficient alternative to larger per-step correctors. For more details, please refer to our project page: this https URL

---

## 7. ReTranDrive: A Reinforced Transition-Aware Framework for Vision-Language-Action Autonomous Driving

**Authors:** Rongjing Wang, Ji Song, Hao Chen, ..., Chong Zhao, Feiyang Tan
**arXiv:** [2612.38559](https://arxiv.org/abs/2612.38559)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Autonomous driving policies are commonly optimized by evaluating the quality of each predicted plan in isolation, despite being executed through continuous replanning. This formulation overlooks a distinct aspect of sequential decision-making: the quality of transitions between consecutive plans. As a result, a planner can produce individually high-quality trajectories while exhibiting unstable behavior over time, repeatedly altering its intended motion without a corresponding change in the scene. The missing ingredient is an explicit objective over inter-plan transitions, capturing whether successive predictions evolve coherently with the changing scene rather than merely optimizing each plan in isolation. We present ReTranDrive, which defines this objective by shifting the optimization target from single-step planning quality to sequential execution coherence: scoring a plan against the current observation alone becomes a transition-aware formulation over consecutive plan pairs. Applied to a VLM-conditioned diffusion planner as a differentiable term during imitation and a simulator-verifiable reward during reinforcement, it regularizes only those inter-plan changes not warranted by scene evolution rather than enforcing unconditional temporal consistency. To resolve the credit-assignment challenge inherent in pairwise scoring, we introduce an asymmetric scheme that assigns inconsistency strictly to the decision responsible for it. On the NAVSIM benchmark, ReTranDrive attains a state-of-the-art EPDMS of 90.94 under the extended metric and a PDMS of 94.40, reaching 99.58% of human driving performance. Code is available at this https URL

---

## 8. MemReVeil: Agentic Predictive Multimodal Memory with Recursive Self-Improvement for Out-of-Sight Video Generation

**Authors:** Pin-Yen Chiu, Jiang Liu, Jun-Cheng Chen
**arXiv:** [2612.38307](https://arxiv.org/abs/2612.38307)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Video world models must preserve scene identity and physical state evolution even when a scene is temporarily unobserved. Current video generators often freeze or reset hidden processes, while memories of past observations do not explicitly specify how those processes should advance. We present \textbf{MemReVeil}, an \emph{agentic framework} for out-of-sight video generation that integrates \emph{predictive multimodal memory} with \emph{recursive self-improvement (RSI)}. Predictive memory extrapolates a future state from observed dynamics and encodes it as text and an end frame edited from the latest visible frame. The text specifies expected evolution; the edited frame visualizes the predicted future state while preserving scene identity. Together, they guide the video generator toward the predicted state. The RSI loop automatically optimizes the generation pipeline end to end at inference time: it evaluates generated videos, diagnoses failures, and revises prompts, state predictions, or rendered end frames. Each revised video is re-evaluated, with feedback retained across rounds. On 30 randomly sampled full-occlusion STEVO-Bench tasks evaluated with two-segment generation, MemReVeil achieves 27\% joint success, compared with 14\% for the strongest baseline and 13\% for the fine-tuned ReMind under our evaluation protocol. A user study also shows that participants prefer MemReVeil over every baseline. On a separate set of tasks with human annotations, among repaired cases with independently confirmed initial defects, its RSI resolves the diagnosed defect in 46\% of cases with automatic diagnosis and 86\% with human diagnosis.

---

## 9. Predicting What Matters: Calibrated Action Risk for Accepting Latent Forecasts in Dynamic Robot Manipulation

**Authors:** Rafael Miguel Andrade Costa, Isidora Paz Valenzuela Mella, Arnav Prithvi Chatterjee, ..., Lukas Matthias Reinhardt, Mariana Isabel Cifuentes Robledo
**arXiv:** [2612.38688](https://arxiv.org/abs/2612.38688)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

A robot that grasps a moving object must act on where the object will be when the gripper arrives, not where the camera last saw it. A recent latent world model for vision-language-action (VLA) policies forecasts the visual tokens that a frozen policy consumes and stops forecasting further ahead when the variance across sampled forecasts crosses a threshold. This variance weights every token equally, whereas the policy's action depends on some tokens far more than on others, so a low-variance forecast can still change the action. We propose action-risk halting, which keeps the forecast model and the policy unchanged and replaces only the rule that accepts a forecast. A lightweight risk head, trained in simulation and calibrated on held-out episodes, predicts from inference-time statistics whether the policy's action on a forecast would differ from its action on the true future observation by more than a tolerance. A horizon selector extends the forecast until this calibrated risk exceeds a threshold and falls back to the current observation if it accepts no horizon. We evaluate action-risk halting with an OpenVLA policy in 12 simulated dynamic manipulation settings against seven baselines, including matched variance halting and direct sampled action disagreement. Latent variance ranks action error weakly (Spearman correlation 0.31), and the risk head raises the AUROC for detecting high-error forecasts from 0.71 to 0.79 relative to calibrated variance. At the same horizon cap and deadline, action-risk halting raises macro task success by 6.8 percentage points over matched variance halting (paired 95% confidence interval [3.2, 10.4]), with a 0.6-point drop in success on static scenes. The results suggest that accepting forecasts by their predicted effect on the action, rather than by latent uncertainty, aids dynamic manipulation with a frozen policy.

---

## 10. Code of Conduct: Code-Only Policies for Embodied Urban Navigation

**Authors:** Alan Liang, Mengyang Li, Shengmin Song, ..., Lingdong Kong, Runnan Chen
**arXiv:** [2612.38342](https://arxiv.org/abs/2612.38342)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

Just as in human social life, most smooth motions along an urban sidewalk are continuous and permissible, while safe conduct hinges on excluding discrete inadmissible actions. Learning those boundaries from demonstrations demands broad coverage of rare encounters, whereas online language agents handle unfamiliar scenes only by consuming inference time while traffic keeps moving. We present Code of Conduct (CoCo), a Code-Only-as-Policy framework in which an offline coding agent revises executable functions via recursive self-improvement to cover both common norms and corner cases. On the street, these discrete skills predict gap occupancy, verify ground support and constrain a continuous planner without online language calls. To test interactive conduct, we introduce CityNav, a shared-clock benchmark covering crowded sidewalks, intersections and shared streets across varied traffic and weather. On CityNav, CoCo achieves 33.60% safe success and outperforms the strongest online vision language agent by 2.10x while using only 27% of its per-step compute. Under sparse goals, CoCo outperforms FlowPilot by 3.73x, and the identical library transfers zero-shot to real reconstructions in ABotN-Bench, where it reaches 89.8% outdoor PointBench success to surpass ABot-N0 and approach ABot-N1. These results establish Code-Only-as-Policy as a more general, interpretable and safer paradigm for embodied urban navigation.

---
