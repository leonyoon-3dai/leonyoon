# Leonard Yoon, Ph.D.

[![View CV and portfolio (PDF)](assets/view-cv.svg)](cv_port.pdf)

## Research Direction

- **Agentic robotics** — Build robot agents that choose actions from camera views and robot state, then check what actually moved before deciding what to do next.
- **Recursive self-improvement** — Use that feedback to reproduce failures, test recovery actions, and turn verified recoveries into demonstrations for the next round of training.
- **VLA fine-tuning with reinforcement learning** — Adapt pretrained vision-language-action policies with behavior cloning and offline reinforcement learning, then evaluate task success from held-out initial states.

## 2026 | PhyRC 2027 Phase 1 — Cooperative Robot Dressing

![Two Stretch 4 robots handling the same garment, seen from each robot and from an overhead camera](assets/phyrc-views.jpg)

- Built a demonstration system in Isaac Sim where GPT-6.2 coordinates two Stretch 4 robots as they help dress a seated manikin. The agent uses depth queries and checks camera views after each action to decide whether to continue or adjust its grasp.
- Designed a policy-learning experiment that replays failures from the same starting state, selects demonstrated recoveries, and evaluates a policy trained with behavior cloning and residual RL on fresh starts.

![The implemented GPT-6.2 observation and action loop, followed by a planned experiment that learns from verified recoveries](assets/phyrc-research.svg)

<details>
<summary>Watch the two robots handle the garment</summary>

![A multi-camera recording of one robot supporting the fabric while the other approaches it](assets/phyrc-dressing.gif)

</details>

[Research repository](https://github.com/leonyoon-3dai/PhyRC_2027_phase1) / [Official challenge](https://emprise.cs.cornell.edu/phyrc/challenge-2027/)

## 2026 | BEHAVIOR-1K Challenge — Learning Household Manipulation

![R1 Pro and synchronized head and wrist views from a trash-picking rollout. The policy takes three RGB views and 61 robot-state values and returns 23 controls.](assets/behavior-robot-task.jpg)

![Three household tasks in OmniGibson. An expert demonstration shows a robot reaching for a plate in a kitchen. The submitted policy attempts to put away decorations in a living room and set mousetraps in a bathroom.](assets/behavior-rollouts.jpg)

- Fine-tuned a π0.5-based VLA policy with **behavior cloning** on expert demonstrations. Compared small corrections to the model’s proposed actions with selecting actions by predicted value.
- Kept the base policy frozen in the challenge submission. Trained an **EXPO-RT** action editor and value model offline, ranked original and edited actions, and evaluated the selected actions in OmniGibson against task goals.

<details>
<summary>How the policy selects an action</summary>

![Expert demonstrations train the EXPO-RT editor and value model offline. At rollout, the value model ranks original and edited actions from a frozen VLA.](assets/behavior-policy.svg)

</details>

[Research repository](https://github.com/leonyoon-3dai/behavior-submission-2026) / [Official challenge](https://behavior.stanford.edu/challenge/index.html) / [Figure sources](assets/behavior-figure-sources.md)

## 2026 | OmniSkill — Reproducible Robot Simulation

![An Isaac Sim scene with four platform heights and an OpenUSD scene built from repeated assets](assets/omniskill-scenes.jpg)

- Replayed Isaac Sim scenes under different physical conditions and recorded camera frames alongside simulator state to compare runs.
- Measured how **OpenUSD** references and instancing affected scene load time and the cost of traversing repeated assets.

[Research repository](https://github.com/leonyoon-3dai/omniskill)

## 2026 | RECON Labs — 3D Reconstruction and Multimodal Agents

<p><img src="assets/3dpresso-service.jpg" width="57%" alt="3DPresso product screen with video upload and a reconstructed 3D asset"> <img src="assets/genpresso-platform.jpg" width="40%" alt="Genpresso product preview with creative tools"></p>

- **3DPresso** — Led the research team at RECON Labs (2021–2026). Evaluated NeRF and 3D Gaussian Splatting on user-recorded video and connected camera pose validation, reconstruction, and mesh and texture generation in a production service.
- **FashionSnap and Genpresso** — Developed virtual try-on image generation for FashionSnap. Built a multimodal workflow for Genpresso that selects tools from a user request and carries intermediate results into the next edit.
- *Product images courtesy of RECON Labs.*

## 2021 | KAIST — XR Telepresence Across Different Rooms

![A remote avatar adapts its placement and pointing gesture so that people in different rooms can refer to the same target](assets/xr-2021-teaser.jpg)

- Learned avatar placement from how people judged the relationship between a person, nearby furniture, and a remote conversation partner. Adapted gaze and pointing gestures to preserve their intended target across different room layouts.
- **2021 paper** — [A Full Body Avatar-Based Telepresence System for Dissimilar Spaces](https://arxiv.org/abs/2103.04380)
- **2020 paper** — [Placement Retargeting of Virtual Avatars to Dissimilar Indoor Environments](https://arxiv.org/abs/2012.11878)
- *Figure by Leonard Yoon, Dongseok Yang, Choongho Chung, and Sung-Hee Lee (2021), resized under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).*
