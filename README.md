# Leonard Yoon, Ph.D.

**Physical AI Research Engineer**  
3D Perception / Agentic Robotics / World Models

[![CV and portfolio (PDF)](assets/view-cv.svg)](cv_port.pdf)

## Research Direction

- **Agentic Robotics** — Multimodal perception, long-horizon planning, task verification and failure recovery
- **Recursive Self-Improvement (RSI)** — Controller refinement through hypothesis testing in simulation
- **World Models and Robot Learning** — Action-conditioned dynamics and reinforcement learning

<picture>
  <source media="(max-width: 600px)" srcset="assets/research-overview-mobile.png">
  <img src="assets/research-overview.png" width="100%" alt="Research from XR telepresence at KAIST and 3D reconstruction at RECON Labs to BEHAVIOR policy learning, PhyRC robot dressing and proposed world models.">
</picture>

## Robotics Challenges

### 2026 | PhyRC 2027 Phase 1 — Cooperative Robot Dressing

[Official challenge](https://emprise.cs.cornell.edu/phyrc/challenge-2027/) &nbsp; / &nbsp; [Project repository](https://github.com/leonyoon-3dai/PhyRC_2027_phase1)

- **Task** — T-shirt dressing for a seated manikin with two Stretch 4 robots in NVIDIA Isaac Sim
- Built a **GPT-6.3 robot-use agent** to coordinate both robots using RGB-D and gripper feedback.
- Collected **73,233 control steps** across 25 selected runs (6 teleoperated, 19 agent-controlled).

<p align="center">
  <img src="assets/phyrc-dressing.gif" width="376" alt="A recorded dressing demonstration with an overview and the head and wrist cameras of both robots.">
  <img src="assets/phyrc-research.svg" width="376" alt="GPT-6.3 receives camera views and robot state, then issues paired commands. Six teleoperated and 19 agent-controlled runs contain 73,233 control steps.">
</p>

**S02 control policy**

- Built a **standalone 20 Hz controller** combining five-view RGB-D hem tracking with geometric control.
- Trained an MLP for wrist alignment and recovery on **298 labeled decisions from 13 demonstrations**.
- Verified hem grasp, 180° shirt rotation and left wrist support in a local rollout.

<picture>
  <source media="(max-width: 600px)" srcset="assets/phyrc-s02-mobile.png">
  <img src="assets/phyrc-s02.png" width="100%" alt="Demonstrations, RGB-D hem tracking and a wrist MLP with 61 inputs, eight hidden units and four outputs for 20 Hz control.">
</picture>

**Recursive self-improvement (RSI)**

- Analyzed how **LoopRUA**, the Phase 1 winner, used body coverage to trigger stage transitions.
- Built a checkpoint replay loop to test grasp points and compare gripper motion with fabric displacement.
- Identified a failed lift in which both grippers raised the upper panel while the lower hem stalled.

<picture>
  <source media="(max-width: 600px)" srcset="assets/phyrc-rsi-mobile.png">
  <img src="assets/phyrc-rsi.png" width="100%" alt="The checkpoint loop restores the same state, changes the grasp and compares upper and lower fabric motion before the next trial.">
</picture>

**Proposed world model for regrasp planning**

- Predict fabric motion and loss of wrist support from RGB-D observations and candidate actions.
- Rank regrasp candidates by predicted outcome before validation in Isaac Sim.

<picture>
  <source media="(max-width: 600px)" srcset="assets/phyrc-world-mobile.png">
  <img src="assets/phyrc-world-model.png" width="100%" alt="Proposed screening of three grasp points. The predicted outcomes are slip, a stalled hem and wrist entry. The selected grasp goes to simulation for validation.">
</picture>

### 2026 | BEHAVIOR-1K Challenge — Household Manipulation

[Official challenge](https://behavior.stanford.edu/challenge/index.html) &nbsp; / &nbsp; [Submission repository](https://github.com/leonyoon-3dai/behavior-submission-2026)

- **Task** — Long-horizon mobile manipulation with the R1 Pro in OmniGibson
- Integrated **EXPO-RT** with a frozen **Ilia π0.5 vision-language-action (VLA) policy**.
- Trained a residual action editor and twin critics on expert demonstrations.

<p align="center">
  <img src="assets/behavior-robot-task.jpg" width="376" alt="The R1 Pro and its head and wrist cameras during a trash pickup. Three RGB views and 61 state values feed a policy with 23 action values.">
  <img src="assets/behavior-policy.svg" width="376" alt="The frozen Ilia policy proposes two trajectories. An EXPO-RT editor adds a third and twin critics rank the three choices.">
</p>

- Ranked two policy trajectories and one edited alternative using the twin critics.
- Implemented asynchronous policy inference during action execution.

**Evaluation and reproducibility**

- Ran a six-task pilot followed by **12 self-evaluation rollouts across three submission tasks**.
- Recorded partial progress on putting away decorations and setting mousetraps in self-evaluation.
- Released trained auxiliary networks, a Docker image, rollout videos and evaluation logs.

![An expert clears dishes in a kitchen. The policy attempts to put away decorations and set mousetraps in two separate rollouts.](assets/behavior-rollouts.jpg)

## Selected Work

### 2026 | OmniSkill — Reproducible Robot Simulation

- Built replayable experiments in **Isaac Sim and Isaac Lab** across four platform heights.
- Synchronized camera frames with simulator states for frame-by-frame comparison.
- Benchmarked **OpenUSD references and instancing** for scene loading and traversal.

![Four platform heights in an Isaac Sim test scene and a repeated city layout for OpenUSD performance tests.](assets/omniskill-scenes.jpg)

### 2026 | AI Factory — Digital Twins in NVIDIA Omniverse

- Converted equipment CAD models into **SimReady OpenUSD assets**.
- Integrated equipment physics, simulated sensors and operating logic in NVIDIA Omniverse.
- Structured equipment data with the **Asset Administration Shell** and streamed 3D views over **WebRTC**.

<p align="center">
  <img src="assets/factory-twin.jpg" width="376" alt="An Omniverse equipment view with electrical and thermal monitoring panels.">
  <img src="assets/factory-simulation.svg" width="376" alt="CAD geometry and materials, physics and sensors, equipment data and interactive viewing over WebRTC.">
</p>

### 2021–2026 | RECON Labs — 3D Reconstruction and Multimodal Agents

[RECON Labs products](https://en.reconlabs.ai/solution-business/) &nbsp; / &nbsp; [GenPresso](https://genpresso.ai/en)

- Led the research team behind **3DPresso**, a service for reconstructing 3D models from smartphone videos.
- Compared **NeRF and 3D Gaussian Splatting** for reconstruction quality and computational efficiency.
- Integrated camera pose validation and textured mesh generation into the production pipeline.

<p align="center">
  <img src="assets/3dpresso-service.jpg" width="424" alt="3DPresso converts a phone video of a statue into a textured 3D asset.">
  <img src="assets/genpresso-platform.jpg" width="324" alt="GenPresso workspace for generating and editing visual assets.">
</p>

- Built a **GenPresso** agent that selected image and 3D generation tools and reused outputs across edits.
- Developed virtual try-on features for **FashionSnap**.

<sub>Product images courtesy of RECON Labs.</sub>

### 2021 | KAIST — XR Telepresence Across Different Rooms

[Avatar placement](https://arxiv.org/abs/2012.11878) &nbsp; / &nbsp; [XR telepresence](https://arxiv.org/abs/2103.04380)

- Trained an **avatar placement model** on human preference data across dissimilar room layouts.
- Retargeted full-body motion, gaze and pointing gestures to account for differences in object placement.
- Integrated real-time tracking and avatar synchronization with **HTC Vive, ZED and Unity**.

![Two users in differently arranged rooms point to a shared target using full-body avatars.](assets/xr-2021-teaser.jpg)

<sub>XR figure by Leonard Yoon, Dongseok Yang, Choongho Chung and Sung-Hee Lee (2021). Resized and cropped for the overview under <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
