# arXiv Daily Digest — 2026-12-07

**Mode:** direct
**Categories:** cs.AI, cs.LG, cs.RO, cs.CV
**Keywords:** VLA, RSI, RUA, agentic robot, self-improving robot, self-evolving robot, robot harness
**Papers found:** 12

---

## 1. CoEvo-RSI: A Recursive Self-Improvement Framework for Long-Horizon Model--Harness Co-Evolution

**Authors:** Junde Wu, Jiayuan Zhu, Minhao Hu, ..., Qirong Ho, Min Xu
**arXiv:** [2612.06756](https://arxiv.org/abs/2612.06756)
**Categories:** Artificial Intelligence (cs.AI)

LLM-based agents now often couple a foundation model with an execution harness that determines what the model observes and how its actions are carried out. Recent work has begun enabling agents to self-improve their own harnesses. However, evolving the harness alone can create a growing mismatch between the model and its execution interface. Recursive co-evolution addresses this asymmetry by updating both components iteratively, yet existing approaches struggle over long horizons in that feeding every trajectory to both updates introduces excessive noise and can cause collapse, while hand-crafted attribution rules become misaligned as the system evolves and cause performance to saturate. We introduce CoEvo-RSI, a Recursive Self-Improvement framework proposed for long-horizon model--harness co-evolution. CoEvo-RSI scores each task for a receiving component based on the measured effect of the counterpart's latest update and a failure attribution weighted by the outcomes of prior interventions. Across 40 rounds on four benchmarks, CoEvo-RSI continues to improve as several published allocation strategies plateau or decline, and consistently outperforms existing co-evolution and RSI methods, achieving state-of-the-art performance in recursive model--harness co-evolution.

---

## 2. Minimalist Recursive Self-Improvement: Autonomous Strategy Evolution and Its Stability Limits

**Authors:** Yuxiang Lu, Dongjie Wang, Yanjie Fu, ..., Dong Han, Wei Fan
**arXiv:** [2612.07676](https://arxiv.org/abs/2612.07676)
**Categories:** Machine Learning (cs.LG); Artificial Intelligence (cs.AI); Computation and Language (cs.CL)

Does sustained reasoning improvement require greater complexity in training design, training compute, and inference compute? We study Qwen2.5-Math-1.5B on a fixed, predominantly K12 mathematics corpus. Scaffolded supervised self-training (ScafRSI) improves over 22 generations but slows as entropy contracts sharply. Removing external scaffolds yields MinRSI, which learns directly from the base model via binary answer verification, rank-32 LoRA, and Dr. GRPO, without supervised warm-up, distillation, or learned reward models. Across three seeds, MinRSI matches ScafRSI's mean terminal accuracy in roughly one-tenth of its reported native accelerator-hours and surpasses it after 15 generations in under 30 A100-hours per text-only lineage. Uniform sampling sustains learning. Without length rewards, MinRSI more than doubles internal token efficiency. Under a shared 3,000-token inference budget, it outperforms long-reasoning baselines and rivals official Instruct performance, surpassing it on several benchmarks. Gains across 24 external mathematical views accompany generally modest non-mathematical degradation, with domain-specific losses. Programmatic reasoning emerges as a transient behavioral scaffold: Python code generation and simulated execution follow inverted-U trajectories across three dynamic Text seeds and Uniform, as do global and conditional execution benefits across three dynamic seeds, while accuracy rises. Forking matched R5 checkpoints into live Python training sustains tool invocation and improves tool-enabled accuracy at a cost to tool-free performance. Extending one online lineage to R17 reveals a mirrored failure mode: tool invocation rises while accuracy falls in both inference modes. These findings show that sustained self-improvement can accompany reductions in complexity and that strategy utilization is not a monotonic proxy for reasoning capability.

---

## 3. GRACE-VLA: Geometry-Guided Rapid and Adaptive Contact-Aware Execution for Flow-Matching Vision-Language-Action Models

**Authors:** Zhuolun Zhong, Yaolin Wang, Fengyuan Zuo, ..., Qixiang Jiang, Hao Li
**arXiv:** [2612.06802](https://arxiv.org/abs/2612.06802)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Machine Learning (cs.LG)

Flow-matching Vision-Language-Action (VLA) models largely address 3D grounding, fast denoising, and execution cadence in isolation: external 3D modules add latency and complicate short post-training, while few-step denoising hits a Vision-Language Model (VLM) prefill bottleneck under fixed horizons. We propose GRACE-VLA, a unified geometric guidance framework in which a single observation-only 20-step forward-kinematics anchor--learned in 3,000 frozen-VLM steps without depth encoders or flow distillation--jointly guides high-precision contact manipulation, few-step flow generation, and adaptive execution. Injected via a zero-initialized additive residual, this 3D anchor sharpens contact precision and guides few-step denoising from the first Euler step; at inference, a lightweight CPU HorizonRouterMLP reuses the same anchor with the step-1 Euler draft to shorten horizons near contact and lengthen them in free space. Across SmolVLA and $\pi_{0.5}$, GRACE-VLA ranks first in overall success among five baselines on $\pi_{0.5}$ RoboMimic with negligible head overhead and improves four-seed Square success by +5.25 pp. On ToolHang's 1.25 mm per-side clearance, zero-shot LIBERO-calibrated HorizonRouterMLP sustains +13.50 pp over fixed $h=10$ across four SmolVLA seeds while cutting VLM calls by over a third, and on default-seed Clean LIBERO $\pi_{0.5}$ reaches 5.52x speedup and 211.1 Hz amortized throughput at 98.25% success rate (100% on LIBERO-Long) on a single RTX 4090.

---

## 4. AM-TEC: Action-Relevant Multimodal Token Routing via Expert Choice in Vision-Language-Action Models

**Authors:** Shichao Fan, Kun Wu, Zhuo Zhou, ..., Qingjie Liu, Min Wan
**arXiv:** [2612.07450](https://arxiv.org/abs/2612.07450)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) models provide general-purpose capabilities for robotic manipulation. However, adapting them to downstream sensory configurations does not always benefit from richer inputs: single-view observations can outperform multi-view fusion, while introducing modalities scarce or absent during pretraining, such as tactile sensing, can reduce performance. These results suggest that uniformly processing all sensory tokens may be suboptimal because their relevance to action generation varies across task stages. To address this issue, we propose \ourmethod (\textbf{A}ction-Relevant \textbf{M}ultimodal \textbf{T}oken Routing via \textbf{E}xpert \textbf{C}hoice), a mixture-of-experts framework in which an always-on Shared Expert processes the complete multimodal sequence and an \emph{Expert-Choice Token Router} selects a subset of tokens for additional expert processing. We further introduce \emph{Temporal Motion-Saliency Guidance}, which uses temporal motion information to guide ECTR toward motion-salient tokens. % experiments result Experiments on long-horizon and visuo-tactile simulation benchmarks, as well as real-world tasks with a humanoid robot, show that \ourmethod improves manipulation performance over baseline methods and makes more effective use of tactile sensing in contact-rich manipulation.

---

## 5. Sight-RLT: Control-Oriented RL Tokens from Vision-Language-Action Models

**Authors:** Zixuan Huang, Yanxiang Ma, Jianyuan Guo, ..., Erjin Zhou, Chang Xu
**arXiv:** [2612.07033](https://arxiv.org/abs/2612.07033)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

Vision-language-action (VLA) models provide a foundation for lightweight online reinforcement learning in fine manipulation. However, reconstructing their hidden features does not guarantee that control-relevant information is preserved, and a lightweight controller must also learn to use the resulting readouts effectively. To address these challenges, we propose Sight-RLT, a framework for extracting and aggregating control-relevant readouts from frozen VLA features. Hidden pooling serves as our primary readout, exposing the mean response of each original VLA feature channel without additional readout training. We complement hidden pooling with Action-Q, which uses demonstration actions to learn scoped token-wise attention and emphasize local cues that global averaging can dilute. To enable effective joint use of these readouts, we develop context-conditioned late fusion in the actor and critics. Each branch processes its readout with the same control context before fusion. To support controlled comparisons, we introduce ManiSkill-Fine, a simulation suite for evaluating online policy improvement in visual fine manipulation. Sight-RLT achieves state-of-the-art performance on ManiSkill tasks and ManiSkill-Fine, where relative improvements over RLT reach 22.3% on seen initializations and 26.7% on unseen initializations. Real-world experiments, ablation studies, and geometry probes further support the effectiveness of our readouts and fusion design across diverse manipulation tasks. The code will be released.

---

## 6. TRACE: Tracking Intra- and Inter-Chunk Evolution via Action-to-Action Attention for VLA Failure Detection

**Authors:** Mingxiang Shen, Tianhao Lyu, Yutong Fu, ..., Guanghui He, Ningyi Xu
**arXiv:** [2612.06941](https://arxiv.org/abs/2612.06941)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) policies enable language-conditioned robotic manipulation, yet may still fail silently during closed-loop execution, where mis-grasps, stagnation, or collisions lead to unpredictable consequences and call for reliable online failure detection. Existing detectors commonly rely on external vision-language models, repeated action sampling, or compact policy-internal representations; the former two incur substantial overhead, while the latter discard the dependencies among future actions within each chunk. We show that these dependencies are directly exposed by action-to-action attention in the VLA action expert, and that their evolution provides a signal of execution health: successful rollouts exhibit regular, progress-tracking dynamics, whereas failures are often preceded by stalled, oscillatory, or dispersed patterns. Based on this observation, we propose TRACE (Tracking Intra- and Inter-Chunk Evolution), a lightweight online detector that extracts relational information within each action chunk and causally models its temporal evolution across successive replanning steps. TRACE reuses attention maps from a single policy forward pass, requiring neither external VLMs nor repeated sampling. Across $\pi_0$, $\pi_{0.5}$, and RhinoVLA on LIBERO and real-world tasks, TRACE achieves the strongest overall accuracy and timeliness among all compared detectors and generalizes to unseen tasks, with negligible inference-latency overhead.

---

## 7. CoRGI: Collision-Aware VLA Replanning via Adaptive Guidance and Tail-to-Latent Initialization

**Authors:** Jumin Lee, Taeyeon Kim, Sebin Lee, ..., Youngju Na, Sung-eui Yoon
**arXiv:** [2612.06850](https://arxiv.org/abs/2612.06850)
**Categories:** Robotics (cs.RO); Computer Vision and Pattern Recognition (cs.CV)

Vision-Language-Action (VLA) policies trained on task demonstrations generate action chunks from observations. After partial execution, the remaining actions form a tail reflecting planned future motion, and the VLA replans by generating a new chunk from updated observations. However, the generated actions can collide with obstacles introduced at inference time. Inference-time action correction modifies these actions to reduce collision risk, but excessive correction can disrupt task motion. Task continuation also depends on action generation at subsequent replanning steps. We present CoRGI, a framework for flow-based VLAs that connects adaptive collision correction during generation with tail-conditioned latent initialization at the next replanning step. Adaptive Collision Guidance (ACG) adjusts correction strength using predicted distances between robot and obstacle surfaces, limiting unnecessary changes to task motion. Tail-to-Latent Initialization (TLI) predicts the next chunk's initial latent from the tail and current features from the VLA's vision-language module. The frozen VLA generates actions from this initialization to support task continuation. CoRGI achieves the highest average Safe Success Rate among evaluated methods on SafeLIBERO and LIBERO-Safety, and demonstrates its feasibility on a real PiPER robot. Our project page is available at this https URL

---

## 8. Recursive Self-Improvement in Embodied Agents: What the Robot Experiments Show

**Authors:** Zhaoqing He, Hang Li, Xian Pu, Li Wang
**arXiv:** [2612.06775](https://arxiv.org/abs/2612.06775)
**Categories:** Robotics (cs.RO)

A robot can get better at a task while the procedure that teaches it remains fixed. Recursive self-improvement raises a further question. Can experience change how the robot conducts its next learning experiment, and does the change yield more learning for the same resources? This survey examines that question across robot policies, skill libraries, reward and curriculum design, agent-written training code, and hardware redesign. It traces each reported gain to the artifact that changed, the environment that supplied feedback, and the comparison used to evaluate it. Physical experiments show that robots can collect targeted experience, reuse repairs, and improve policies through repeated trials. Simulated studies offer stronger controls over inheritance, retries, and revisions to the improvement procedure itself. One direct test found that a revised procedure produced useful controllers more often, but its advantage remained unresolved across independent runs. We outline a paired experimental design that measures the value of inherited procedures while accounting for robot time, resets, human assistance, and regression on earlier tasks.

---

## 9. Context-Aware Failure Recovery for Long-Horizon Agentic Robot Task Execution

**Authors:** Gyuree Kang, David Hyunchul Shim
**arXiv:** [2612.06597](https://arxiv.org/abs/2612.06597)
**Categories:** Robotics (cs.RO)

Executing natural-language goals over long horizons requires robots to connect high-level task reasoning with the constraints and failures of physical execution. Existing modular systems can detect planning or execution failures, but determining whether to repair the current plan, replan, or terminate requires reasoning over the task and failure context. Any corrective action must also use parameters grounded in the current state. We present an agentic robot system that combines VLM-based task planning, symbolic plan validation, primitive action execution, and a unified failure recovery model. Planning and execution failures are represented through a common structured context and processed by the same recovery model. The model performs structured recovery prediction by combining recovery-strategy classification, corrective-action classification, and action-conditioned parameter ranking over context-dependent candidates. This allows corrective actions to use parameters that vary with the task and environment without relying on free-form generation or a fixed parameter vocabulary. On a 100-sample recovery evaluation, the proposed model achieves 87.0\% overall accuracy with 0.025\,s inference time per sample, outperforming the evaluated baseline approaches. We further validate the integrated system on a real-world mobile manipulator across three tasks, including a long-horizon multi-floor delivery task, where it recovers from both planning violations and physical execution failures.

---

## 10. $Ψ_{0.1}$: A Steerable Humanoid VLA Model for Long-Horizon Loco-Manipulation

**Authors:** Hongyi Jing, Jionghao Wang, Songlin Wei, ..., Di Huang, Yue Wang
**arXiv:** [2612.06431](https://arxiv.org/abs/2612.06431)
**Categories:** Robotics (cs.RO)

Vision-language-action models predict action chunks efficiently but tend to blindly follow training trajectories when facing out-of-domain tasks. While world models generalize more robustly, their longer inference times hinder humanoid loco-manipulation, which demands real-time execution. Combining the best of both, we present $\Psi_{0.1}$, a hybrid humanoid foundation model with unprecedented steerability that enables up to five minutes of autonomous execution on long-horizon, whole-body loco-manipulation tasks. Specifically, we first train a predictor: a time-conditioned image world model that predicts a future image to steer task execution. We then re-purpose an existing VLA model, which predicts actions from only the current observation, to also condition on a future image. It acts as a planner in action space, steering the humanoid from the current observation toward the future image. Finally, we implement a real-time execution pipeline that streams actions to a whole-body controller, enabling more diverse motions, such as kicking and bending, that are challenging for a decoupled controller. To obtain steerability, we draw on priors from the existing image generation model and further condition it on the time horizon and language instruction. In addition, we pretrain the VLA model with variable-length action chunk prediction, allowing it to better understand the dynamics between the current observation and future image. Compared with baselines, $\Psi_{0.1}$ generalizes better, follows language instructions more reliably, and succeeds more often on long-horizon tasks. Across seven real-world tasks, our model achieves the highest overall performance, outperforming the strongest baseline by 25% in success rate in novel scenes with unseen objects and layouts, and by 43% in task progress on cross-task transitions, supporting whole-body loco-manipulation tasks lasting up to five minutes.

---

## 11. Beyond Visual Saliency: Physical Consistency-Guided Token Compression for Robust Vision-Language-Action Models

**Authors:** Jintao Cheng, Haozhe Wang, Weibin Li, ..., Yunhui Liu, Wei Zhang
**arXiv:** [2612.06518](https://arxiv.org/abs/2612.06518)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Robotics (cs.RO)

Vision-Language-Action (VLA) models have achieved remarkable success in embodied intelligence by enabling end-to-end robotic control from visual observations and language instructions. However, processing dense visual tokens with billion-parameter backbones incurs substantial inference latency, limiting real-time deployment on resource-constrained robots. Existing training-free token pruning methods, largely adapted from Vision-Language Models (VLMs), rely on visual saliency or text-image alignment to rank token importance. Such visual-centric strategies overlook whether retained observations remain compatible with the robot's intended physical interactions, making token selection vulnerable to observation noise and causing action-critical information to be discarded. To address this issue, we propose \textbf{PCP} (\textbf{P}hysical \textbf{C}onsistency \textbf{P}runing), a training-free token compression framework guided by \textit{physical consistency proxy}, defined as the compatibility between visual observations and future physical interactions. Rather than explicitly modeling physical dynamics, PCP estimates physical consistency through multi-order action-conditioned covariance between projected robot actions and visual tokens, enabling robust and interpretable token selection. Extensive experiments on simulation and real-world benchmarks show that PCP consistently outperforms existing pruning methods, maintains clean-observation performance comparable to the unpruned baseline, and improves robustness under observation noise. It remains nearly lossless even at a 70% pruning ratio. Code will be released.

---

## 12. Clutch: Reasoning by Consequence with Selective Chain-of-Thought for Driving VLAs

**Authors:** Jacob Yeung, Wenyuan Zhang, Nadine Chang, ..., Pichao Wang, Ke Chen
**arXiv:** [2612.06901](https://arxiv.org/abs/2612.06901)
**Categories:** Computer Vision and Pattern Recognition (cs.CV)

Embodied agents must decide when explicit reasoning improves an action, and then carry out the action the reasoning states. Driving vision-language-action models (VLAs) write their reasoning as a chain of thought (CoT) before they output a trajectory, yet always using CoT yields small gains over never using it and can even degrade driving performance. Across six VLAs, we find that CoT improves driving performance when the car must act, such as passing a stopped car or taking a turn, and degrades it when the car should keep going in its lane. CoT degrades driving performance for two reasons: the CoT can be wrong, or the trajectory can fail to `listen' to a right CoT. We train a router, Clutch, that decides whether to execute the trajectory generated with CoT or the one generated without it, so that the car does not act on a wrong CoT. The trajectory fails to listen because its decoder learns to rely on the high-dimensional sensor input, which predicts the driver's action in most scenes. Counterfactual supervision removes this shortcut: we train the decoder on CoTs that state a different action, each paired with a trajectory that carries it out. Clutch outperforms always and never using CoT for every VLA in every evaluation and achieves over $7\times$ the gain of a prior router. With counterfactual supervision, CoT improves driving performance over $4\times$ more when the car must act, and Clutch achieves its largest closed-loop gain. These findings echo a lesson from human cognition: the value of reasoning depends on both its influence on action and the judgment to use it selectively.

---
