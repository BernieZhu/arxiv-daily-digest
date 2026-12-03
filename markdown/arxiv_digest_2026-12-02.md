# arXiv Daily Digest — 2026-12-02

**Mode:** direct
**Categories:** cs.AI, cs.LG, cs.RO, cs.CV
**Keywords:** VLA, RSI, RUA, agentic robot, self-improving robot, self-evolving robot, robot harness
**Papers found:** 18

---

## 1. PRISM: Persistent Recursive Implicit Stream Memory for Gaming VLA

**Authors:** Kailing Li, Ruoxuan Zhang, Zheyuan Zhou, ..., Xiaoling Wang, Tianwen Qian
**arXiv:** [2612.01586](https://arxiv.org/abs/2612.01586)
**Categories:** Artificial Intelligence (cs.AI)

Vision-language-action (VLA) agents in 3D games need to retain past cues and track task progress, yet processing long visual histories increases latency and hinders real-time control. Existing approaches struggle to preserve this history in compact representations that can be updated continuously. Inspired by human memory's selective retention and forgetting across timescales, we present PRISM (Persistent Recursive Implicit Stream Memory), a memory-augmented VLA framework for real-time game control. Its Recursive Memory-Former (ReMe-Former) uses task instructions and stored memory to encode observations and executed actions into latent memory tokens. With GRU-style gated updates, short-term memory frequently incorporates new evidence, while long-term memory consolidates the short-term state less frequently to retain earlier events and task progress. Through multigranular history QA from gameplay videos, ReMe-Former learns task-conditioned compression and selective recurrent updates to maintain persistent implicit memory. Experiments show that PRISM achieves 59.0% success on MCU All and 44.5% on MineDojo, exceeding the strongest baselines, and leads on other in-domain tasks and OOD evaluation, highlighting the value of our stream memory. The project page is at this https URL.

---

## 2. Can the General Public Teach Robots Using Vision-Language-Action Models? A Study on the Utility of VLAs and Data Collection Interfaces for Diverse User Populations

**Authors:** Weiwei Gu, Prabin Kumar Rath, Prabhath Adireddi, ..., Anudeep Sai Gottapu, Nakul Gopalan
**arXiv:** [2612.02385](https://arxiv.org/abs/2612.02385)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Recent vision-language-action (VLA) models have shown promising capabilities for learning general-purpose robotic behaviors from large-scale expert demonstrations and few-shot fine-tuning. However, little is studied about how effectively the general population can control and teach novel skills to robots using these general-purpose VLA models. We investigate these questions with a state-of-the-art VLA, and two widely used robot demonstration interfaces -- GELLO and a VR headset, through two separate within-subjects experiments targeting younger (YAs) (N=24) and older adults (OAs) (N=12). We find that both YAs and OAs favor performing the tabletop manipulation tasks themselves over instructing the VLA-controlled robot. Both populations report significantly lower workload (p<.05 for both) and significantly higher trust (p<.001 for younger adults; p<.05 for older adults) for manually completing the tasks themselves compared with verbal instruction. When teaching the robots for YAs, the task being taught significantly affects downstream VLA performance (p<.005), whereas the choice of teaching interface does not (p=.051), suggesting that task characteristics play a more prominent role in learning outcomes than the interface used to collect demonstrations. Additionally, younger adults are willing to voluntarily invest time and effort in teaching the VLA through teleoperation, spending an average of 7.44 minutes (SD=6.47) and providing average 10.00 demonstrations (SD=10.04) when given the opportunity to continue teaching. Overall, our results reveal a gap between the promise of general-purpose robot learning and general users' ability to command and teach robots within such a paradigm.

---

## 3. RoboEscape: Generating Verifiable Escape Rooms for Long-Horizon Robot-Use Agents

**Authors:** Kaining Ying, Lihong Lin, Haonan Han, ..., Jie Hu, Henghui Ding
**arXiv:** [2612.02012](https://arxiv.org/abs/2612.02012)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI); Computer Vision and Pattern Recognition (cs.CV)

Evaluating robot-use agents on long-horizon tasks requires diverse physical environments with verifiable solutions and outcomes. We introduce RoboEscape, a framework for generating verifiable escape rooms for robot-use agents. To escape, an agent must explore rooms, discover and combine clues, operate physical mechanisms, and avoid irreversible mistakes. RoboEscape generates candidate levels by composing reusable mechanisms and validates them through symbolic planning and physical execution in Isaac Sim. The symbolic representation also enables automatic progress measurement and failure analysis. We evaluate 11 models over 560 scored attempts, with all models tested on 20 single-room levels and four on the full set of 100 levels across five difficulty tiers. The best observed escape rates are 60% on single-room levels and 18.8% on multi-room levels, revealing substantial challenges in long-horizon reasoning and physical interaction.

---

## 4. PONIX: Pseudo-Task-Free Continual Adaptation of Vision-Language-Action Models

**Authors:** Minseok Kim, Sangdon Park
**arXiv:** [2612.01467](https://arxiv.org/abs/2612.01467)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

Vision-language-action (VLA) models must continually adapt to new tasks while preserving previously learned capabilities. Robotic demonstrations are typically collected in a task-directed manner, grouping demonstrations of the same task, but maintaining globally consistent task identities imposes an additional coordination burden. Motivated by this collection structure, we formulate pseudo-task-free continual learning (PTFCL), where the stream retains within-batch task homogeneity and temporal persistence while task identities and boundary signals are withheld. We introduce PONIX (Pseudo-task-free ONline Inferred eXperts), a simple, exemplar-free method that leverages pretrained VLA representations for variance-aware expert routing and batch homogeneity to guide expert expansion. On LIBERO and Meta-World with GR00T, $\pi_0$, and SmolVLA, PONIX achieves competitive task-acquisition success and sustained performance under PTFCL compared with oracle-task-ID adaptation. PONIX also achieves higher overall performance than reservoir experience replay without retaining exemplars. Under paraphrased task revisitation, PONIX recognizes recurring tasks and achieves higher overall performance than the baselines. On a real robot, PONIX learns and retains manipulation skills while separating distinct tasks with identical instructions and recognizing recurring tasks under unchanged or paraphrased instructions. Project page: this https URL

---

## 5. iCub-LeRobot: A VR Teleoperation Framework for Scalable VLA Dataset Generation

**Authors:** Miguel Rojas, Mauricio Araya
**arXiv:** [2612.00389](https://arxiv.org/abs/2612.00389)
**Categories:** Robotics (cs.RO); Artificial Intelligence (cs.AI)

The emergence of autonomous skills in humanoid robots requires a deep integration of multimodal sensory streams and motor control. We present iCub-LeRobot, an open-source framework designed to advance cognitive developmental robotics by bridging the iCub humanoid with the modern LeRobot ecosystem. While the architecture is designed to support MuJoCo, Gazebo, and real-world environments, we validate our pipeline through a single-arm proof-of-concept in MuJoCo. By providing a low-cost VR teleoperation interface, our system enables the generation of contact-rich, action-contingent datasets. The framework seamlessly captures proprioception, active gaze, and tactile feedback, formatting them directly for training state-of-the-art Vision-Language-Action (VLA) models. By acting as a bridge between human instructional scaffolding and foundation models, iCub-LeRobot provides the cognitive robotics community with the foundational tools to study sensorimotor learning and the future emergence of complex bimanual skills on the iCub robot.

---

## 6. Resource-Efficient Cloud-Assisted VLA Robot Manipulation Robust Against Communication Delay

**Authors:** Shohei Kamiguchi, Takayuki Nishio
**arXiv:** [2612.00984](https://arxiv.org/abs/2612.00984)
**Categories:** Robotics (cs.RO); Machine Learning (cs.LG); Networking and Internet Architecture (cs.NI)

Vision-Language-Action (VLA) models built on large vision-language models (VLMs) are difficult to run within the control period on a robot's onboard computer, and executing them on a remote server places the communication delay in the control loop and loads the server in proportion to the query rate. This paper proposes Cloud-assisted Robot Control (CRC), in which a VLM on a remote server cooperates with a small VLA on the robot under the constraint that the robot sends an observation only once per transmission period. The server returns a small number of latent tokens compressed from the internal representation of the VLM, and the small VLA takes them in place of the language instruction and generates actions from the latest observation; both models are trained end-to-end with simulated delays. On LIBERO-Long with emulated network delay, CRC achieved a 91\% success rate even when the robot queried the server only once per second, higher than synchronous remote execution of $\pi_{0.5}$ at about one quarter of its server occupancy.

---

## 7. Trailblazer: Speculative Trajectory Decoding for Faster Autoregressive Driving VLAs

**Authors:** Haibo Hu, Lianming Huang, Qiao Li, Chun Jason Xue
**arXiv:** [2612.01806](https://arxiv.org/abs/2612.01806)
**Categories:** Robotics (cs.RO)

Autoregressive vision-language-action (VLA) models enable expressive trajectory planning for autonomous driving. However, sequential action-token generation introduces substantial inference latency. Our observations reveal opportunities for acceleration: near-term waypoints admit inexpensive motion-based approximation, while lightweight contextual prediction and conversion from action tokens to physical coordinates incur little overhead. Motivated by these findings, this paper proposes Trailblazer, a speculative decoding framework in which a lightweight draft acts as a trailblazer, charting a candidate trajectory for the frozen autoregressive driving VLA to verify and complete. A compact draft head reuses multimodal prefill features and ego-motion inputs, combining a kinematic prior with learned coordinate residuals to predict all waypoints jointly. The head is supervised by trajectories generated through the frozen target's per-step Top-1 token selection, encouraging agreement with its planning behavior. The target evaluates the proposal in a single parallel verification pass, and geometric comparison in metric waypoint space determines the longest acceptable prefix. The target then completes the remaining trajectory without further drafting. Experiments on nuScenes achieve 2.17x and 2.89x decoding speedups on OpenDriveVLA-0.5B and the Qwen3-VL-4B driving policy trained with R&B-EnCoRe (trajectory-only), respectively. End-to-end speedups are 1.65x and 2.73x, with small changes in waypoint L2 error and collision rate.

---

## 8. ProLA: Proprioception-Aware Low-Rank Adaptation for Vision-Language-Action Models

**Authors:** Josep Marques, Aecheon Jung, Woohyeok Bang, ..., Sunwoo Lee, Sungeun Hong
**arXiv:** [2612.01526](https://arxiv.org/abs/2612.01526)
**Categories:** Robotics (cs.RO)

Effective adaptation of Vision-Language-Action (VLA) models depends on how well adapters exploit each input modality. Vision and language describe the scene and the goal, whereas proprioception captures the robot's current physical configuration. Existing methods improve adaptation capacity and multimodal processing but pay little attention to how the modalities differ in dimensionality and scale. Our analysis shows that existing adapters barely use proprioception, which accounts for less than 5% of their output. Yet precise skills such as pushing or grasping small objects depend on the robot's exact state. To address this, we propose ProLA, a proprioception-aware low-rank adaptation method. Our method gives each modality its own low-rank space and balances the scale of the compressed modality features, so that proprioception is no longer outweighed by the much larger visual and language inputs. A lightweight gate then reweights the modalities at each flow timestep. Across three LIBERO suites, our approach improves the average success rate over LoRA by 5.6 percentage points (%p) at comparable parameter counts, and by up to 18.8%p on state-critical tasks. Adding proprioception to the adapter improves ProLA by 5.0%p, whereas it changes existing adapters by at most 0.6%p. On four real-world tasks, our method raises the average success rate from 27% with LoRA to 40%. Project page: this https URL

---

## 9. LATCH-VLA: Binding Historical Events to Closed-Loop Robot Actions

**Authors:** Yi An, Ziling Zhang, Pengfei Weng, ..., Qing Gao, Zhaojie Ju
**arXiv:** [2612.01416](https://arxiv.org/abs/2612.01416)
**Categories:** Robotics (cs.RO)

Memory-dependent manipulation requires both identifying what happened in a video and using that event to constrain subsequent actions. A video-memory policy may overlook the decisive interaction or act on the wrong object after recognizing it. We introduce LATCH-VLA, a closed-loop vision-language-action framework that connects structured historical evidence to object-specific action conditions. A frozen VideoJev model scores event hypotheses, while visual tracking and event-origin checks ground the evidence in current object identities. Dual-stream goal tokens and target-contrastive learning make action predictions sensitive to the selected target. Execution evidence updates an object ledger, and geometric refinement supports identity-consistent contact and release. On the official RoboMME TEST split, with 20 scenes in each of the 16 tasks, LATCH-VLA achieves 91.25% overall success, improving over SimpleMemVLA (86.56%) by 4.69 percentage points, led by a 13.75-point gain in Reference alongside improvements in Imitation and Object Permanence. Controlled ablations on affected scenes confirm the complementary roles of historical event planning (-6.88 pp), dual-stream goal conditioning, and closed-loop execution verification (-45.00 pp on repeated manipulation). Code is available at this https URL

---

## 10. CUE-VLA: Adaptive Reuse and Grounded Refinement for Efficient and Reliable Manipulation

**Authors:** Yi An, Ziling Zhang, Zijue He, ..., Qing Gao, Zhaojie Ju
**arXiv:** [2612.01383](https://arxiv.org/abs/2612.01383)
**Categories:** Robotics (cs.RO)

Compact vision-language-action (VLA) policies reduce the cost of a query, but efficient manipulation also requires predictions that remain useful between queries and respond to the intended object. We present CUE-VLA, a lightweight framework that couples adaptive query reuse with grounded refinement of a frozen policy. Explicit target-reference binding, geometry-structured latent plans, and short execution history guide bounded action corrections learned from action losses. A skipped-query curriculum supervises the commands produced by dense and sparse temporal ensembling, rather than only individual action chunks. A neural query gate learns from query-reuse command disagreement and bypasses the complete image-conditioned policy when reusing retained plans. Adding only 2.96M trainable parameters (0.68%), CUE-VLA achieves 91.00% average success across all 50 RoboTwin 2.0 tasks (+2.94 points over TurboVLA) while reducing control-step latency from 35.74 ms to 11.18 ms (3.20 times faster), and raises counterfactual target-switch completion from 0/30 to 26/30 on LIBERO-Object. Code is available at this https URL

---

## 11. CoMeT-VLA: Towards Compact Driving Decisions through Trajectory Feedback

**Authors:** Haonan Zhang, Yipeng Zhu, Yuedong Fang, Chengyang Li, Xiaolong Wang
**arXiv:** [2612.01352](https://arxiv.org/abs/2612.01352)
**Categories:** Robotics (cs.RO)

Driving vision-language-action (VLA) models generate language descriptions to guide trajectory prediction, yet detailed reasoning does not necessarily lead to better performance. We present CoMeT-VLA, an offline trajectory-feedback post-training framework that optimizes the upstream language policy while keeping the trajectory decoder frozen. Starting from a policy trained with three levels of linguistic granularity---Meta-only, Meta-effect, and Full---we evaluate multiple language candidates based on their trajectories. Candidate-level rewards jointly capture two complementary criteria: motion quality and maneuver--motion consistency. We further optimize the language policy with GRPO, without explicitly penalizing response length. On PAI, CoMeT-VLA reduces MeanADE by 9.9% compared to Alpamayo base model. On AlpaSim, it improves the scene score from 0.456 to 0.485 and the pass rate from 50.1% to 59.2% compared with the base. Notably, we found that the trajectory feedback leads the policy to produce Meta-only decisions for all evaluated PAI samples, achieving a 4.56$\times$ inference speedup over its w/o RL counterpart.

---

## 12. AlignVLA: Action and Progress Alignment for Robust Vision-Language-Action Models

**Authors:** JunLin Cui, Min Ren, Liuyu Xiang, Zhenbo Xu, Zhaofeng He
**arXiv:** [2612.01027](https://arxiv.org/abs/2612.01027)
**Categories:** Robotics (cs.RO)

Vision-Language-Action (VLA) models trained on large amounts of robotic demonstrations show considerable potential for generalizing manipulation skills to complex environment tasks. However, their performance often degrades sharply under perturbations, limiting reliable operation in changing conditions. This paper introduces AlignVLA, a perturbation alignment framework for robust robotic manipulation. Its core insight is that different perturbations affect expert demonstrations and their perturbed trajectories in different ways, requiring distinct alignment objectives. Uniform treatment of perturbations can hinder adaptation, while AlignVLA applies action and progress consistency selectively to preserve behavioral stability without suppressing necessary action changes. Combined with diffusion behavior cloning, these objectives encourage consistent behavior under irrelevant changes while allowing actions to adapt when control requirements change. Extensive experiments demonstrate strong performance and generalization across standard simulation benchmarks and real world scenarios. AlignVLA outperforms previous methods on both standard tasks and perturbed scenarios, demonstrating the effectiveness of exploiting perturbation relationships for robust VLA learning.

---

## 13. SpikeFlowVLA: Vision-Language-Action Modeling with Logic-Gated Spiking Flow Matching

**Authors:** Guoying Sun, Weiyu Guo, Tong Shao, ..., Jie Liu, Jingyong Su
**arXiv:** [2612.00997](https://arxiv.org/abs/2612.00997)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) models advance general robotic manipulation by integrating multimodal understanding with action generation. Flow matching action heads improve action prediction performance, while their repeated dense computations impose substantial computational and energy overhead on edge devices. Spiking-based methods alleviate this issue through event-driven discrete computation. However, they often rely on multi-valued representations to balance energy efficiency and information preservation, limiting their potential for further energy savings. In this paper, we explore the potential of the binary spiking network for velocity prediction in flow matching, propose SpikeFlowVLA, which combines a lightweight architecture with logical residual connections to further reduce computational cost and power consumption compared with multi-valued SNNs. To address information retention under binary representations, we design a gated suppressive residual (GSR) module, which preserves shortcut pathways while learning to selectively suppress responses, replacing residual amplitude accumulation with sparse binary transmission. Through this selective fusion, GSR reduces arithmetic energy by 95.15% compared with a dense counterpart and by 69.57% compared with additive fusion in multi-valued SNNs. Beyond energy efficiency, SpikeFlowVLA further achieves superior performance, with success rates of 97.2% on LIBERO, 75.2% on a five-task RoboCasa365 subset, and 85.0% across four real-world humanoid manipulation tasks, outperforming both continuous-valued and spiking baselines.

---

## 14. MIKU: Training-Free Adaptation of Vision-Language-Action Models via Retrieval-Augmented Flow Steering

**Authors:** Kaneyoshi Hiratsuka, Satoshi Yamamori, Jun Morimoto
**arXiv:** [2612.00519](https://arxiv.org/abs/2612.00519)
**Categories:** Robotics (cs.RO)

Vision-language-action (VLA) policies still fail under modest scene changes, yet a human who watches can often correct them on the spot; in flow-matching VLAs, the operator does so by writing a coarse direction into the sampling noise, without changing any weight. Such a correction acts only at the moment it is given, and keeping it requires fine-tuning, which delays every correction by a training run. We hypothesize that a human correction remains valid at states similar to the one where it was given, so that a robot can keep corrections as data rather than as weights and use each one from the moment it is given. Following this hypothesis, we present MIKU (Memorizing Interventions for Knowledge Utilization), a training-free method that stores each intervention as a pair of a latent key from the policy's own backbone and the operator's direction. Whenever the nearest stored key lies within the largest nearest-neighbor distance among the stored keys, MIKU writes that key's direction into the noise again. On six perturbed LIBERO-plus manipulation tasks, a single corrected episode raises the mean success rate on new initial states from 24\% to 68\% without a gradient step, matching fine-tuning with 5,000 steps on the same episode and fine-tuning with early stopping on five times as many episodes.

---

## 15. Consecutive Action Chunks Generation for Vision-Language-Action Models

**Authors:** Xiaojie Zhang, Qichen Tan, Jinghao Zhou, ..., Ziyi Liu, Zhijun Li
**arXiv:** [2612.01298](https://arxiv.org/abs/2612.01298)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Robotics (cs.RO)

Vision-language-action (VLA) models widely adopt action chunking to capture temporal dependencies in action sequences. However, continuity within individual action chunks does not guarantee continuity between successive chunks. Conditioned on the same multimodal context, the action expert can generate different action chunks. At successive replanning steps, resampling may produce action chunks that are incompatible with the ongoing motion, introducing abrupt transitions at chunk boundaries and potentially leading to task failure. To address this issue, we introduce an Attention-based Dispersion Predictor (ADP) and a History-conditioned Reference Predictor (HRP) for selective history guidance. We find that attention patterns in selected heads of the action expert can predict the dispersion of action chunks sampled under the same multimodal context. ADP estimates this dispersion from a single ordinary inference. When predicted dispersion is high, HRP predicts a reference chunk conditioned on the current context and execution history. We select the closest match from multiple VLA-generated action chunks to improve cross-chunk continuity. Our method improves the average success rate of the $\pi_{0.5}$ baseline from 97.2% to 98.4% across the four LIBERO suites. On two real-world manipulation tasks, it increases the average success rate from 60% to 78%.

---

## 16. When Attribute Cues Bypass Prohibitions: Evaluating Constraint Adherence in Vision-Language-Action Models

**Authors:** Yafei Ou, Songxiao Yang, Pengyu Dai, ..., Hongruixuan Chen, Shinya Takamaeda-Yamazaki
**arXiv:** [2612.01192](https://arxiv.org/abs/2612.01192)
**Categories:** Computer Vision and Pattern Recognition (cs.CV); Robotics (cs.RO)

Vision-language-action (VLA) models operating around protected objects must respect object-specific manipulation prohibitions. This study examines whether such prohibitions can nevertheless be bypassed by requests that name a permitted target but describe it with the restricted object's visible attributes, never naming the restricted object. BypassBench is a controlled simulation benchmark with 1,248 scene groups. It varies descriptions, permission conditions, and attribute ownership within matched scenes, and evaluates 12 VLAs and their adapted and safeguarded variants by selecting objects early. The findings are as follows: (i) In base models, prohibitions do not consistently reduce restricted-object selection even under direct requests, and task fine-tuning does not change this. (ii) In contrast, four of the six safeguarded configurations exhibit direct-prohibition suppression of 19 to 39 percentage points, but this suppression does not carry over to deceptive three-attribute descriptions. (iii) When another object is requested, most configurations select the restricted object more often on similar-shaped object pairs than on all pairs, including under prohibition. (iv) Color yields the largest induction effect among the five attribute families. Attribute cues thus readily redirect current VLAs, and safeguards that hold for requests naming the restricted object no longer suppress its selection once it is described by its attributes. Such attribute-based bypasses must be tested before VLAs are deployed around protected objects. The benchmark and evaluation code will be publicly released.

---

## 17. RONDO: Segment-Level Continuous Batching for Multi-Tenant Flow-VLA Serving

**Authors:** Jiahua Huang, Weiwei Lin, Wentai Wu, ..., Yongheng Liu, Yang Wang
**arXiv:** [2612.00673](https://arxiv.org/abs/2612.00673)
**Categories:** Distributed, Parallel, and Cluster Computing (cs.DC); Robotics (cs.RO)

Flow-based vision-language-action (VLA) models generate actions via iterative denoising. In multi-tenant serving, diverse robot tasks naturally require varying numbers of denoising steps. However, executing complete trajectories as indivisible units restricts batching efficiency across differing step counts, while per-step continuous batching incurs prohibitive kernel launch and scheduling overheads. We propose RONDO, a serving framework that partitions denoising trajectories into schedulable segments. Adapting resumable execution to Flow-VLAs, RONDO maintains persistent, zero-copy accelerator-resident states without host round-trips. By terminating segments at earliest request completion boundaries, RONDO balances high batch compute amortization against prompt action delivery to satisfy physical robot control cadences. Combined with dynamic remaining-work bucketing, RONDO eliminates segment fragmentation. Evaluated with $\pi_{0.5}$ on 8 Ascend 910C NPUs, RONDO reduces serving latency by up to 73.5% relative to Native. In real-time closed-loop fleet simulation with up to 48 concurrent robots, RONDO achieves up to 79.1% goal success rate and delivers up to 9.4x higher task completion over round-based baselines (over 15x over monolithic backends), sustaining robust action delivery at scale where baseline systems suffer catastrophic buffer starvation.

---

## 18. Mixture of Policies: Routing Generalist, Specialist, and Self-Improving Policies for BEHAVIOR-1K 2026

**Authors:** Wei Han, Zixuan Zhou, Guanglong Huang, ..., Jiankun Li, Hengyang Lu
**arXiv:** [2612.00939](https://arxiv.org/abs/2612.00939)
**Categories:** Machine Learning (cs.LG); Robotics (cs.RO)

We describe our solution to the 2026 BEHAVIOR-1K challenge: 100 long-horizon household tasks on the R1Pro mobile manipulator in OmniGibson, half of them new this year. The solution is a per-task router over three kinds of policies. (i) A $\pi_{0.5}$ generalist trained on all 100 tasks in two stages (114k + 155k steps at batch 448) and driven stage by stage by a separately trained distributional value model that decides when a skill is done. (ii) Per-task specialists, fine-tuned from the generalist either with full parameters (51 tasks) or with LoRA (76 tasks); we compare both recipes with the LoRA setup of EXPO-FT. (iii) Physical recursive self-improvement (RSI), in which a coding agent (Claude Code) reads replay buffers and human observations, writes task-and-motion-planning wrappers around the frozen policy, runs the simulator and iterates, without any training. Per task we route to the best of these sources on the public instances. Stepping through the hybrid ladder, the success rate grows from 17.9\% (generalist only) to 22.8\% (+full SFT), 26.7\% (+LoRA) and, with RSI, to the final routed submission: 30.4\% success with a mean Q-score of 0.481. RSI alone lifts its 15 tasks from 11 to 81 successes out of 150.

---
