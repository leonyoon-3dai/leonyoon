# Leonard Yoon, Ph.D.

**Physical AI Research Engineer**  
3D Perception / Agentic Robotics / World Models

[![CV and portfolio (PDF)](assets/view-cv.svg)](cv_port.pdf)

## Research Direction

My Ph.D. research focused on adapting human motion to different room layouts. I now study how robots can use visual feedback to detect a failed grasp and plan the next attempt.

<picture>
  <source media="(max-width: 600px)" srcset="assets/research-overview-mobile.png">
  <img src="assets/research-overview.png" width="100%" alt="Research from XR telepresence at KAIST and 3D reconstruction at RECON Labs to BEHAVIOR policy learning, PhyRC robot dressing and proposed world models.">
</picture>

## Robotics Challenges

### 2026 | PhyRC 2027 Phase 1 — Cooperative Robot Dressing

[Official challenge](https://emprise.cs.cornell.edu/phyrc/challenge-2027/) &nbsp; / &nbsp; [My repository](https://github.com/leonyoon-3dai/PhyRC_2027_phase1)

In Isaac Sim, two Stretch 4 robots must guide a seated manikin’s hands through separate sleeves and pull the T-shirt over its head.

<p align="center">
  <img src="assets/phyrc-dressing.gif" width="376" alt="A recorded dressing demonstration with an overview and the head and wrist cameras of both robots.">
  <img src="assets/phyrc-research.svg" width="376" alt="GPT-6.3 receives camera views and robot state, then issues paired commands. Six teleoperated and 19 agent-controlled runs contain 73,233 control steps.">
</p>

**Demonstration collection.** I built a GPT-6.3 robot-use agent to coordinate both robots from camera views and gripper feedback. I labeled 298 wrist-control decisions from 13 demonstrations.

**S02 control policy.** The standalone 20 Hz policy combined RGB-D tracking from five cameras, geometric control and a small MLP for wrist corrections. In a local rollout, the robots grasped the hem, rotated the shirt 180° and rested it on the manikin’s left wrist.

<picture>
  <source media="(max-width: 600px)" srcset="assets/phyrc-s02-mobile.png">
  <img src="assets/phyrc-s02.png" width="100%" alt="Demonstrations, RGB-D hem tracking and a wrist MLP with 61 inputs, eight hidden units and four outputs for 20 Hz control.">
</picture>

**Recursive self-improvement (RSI).** I studied how LoopRUA, the winning entry, used body coverage to decide when to advance. My RSI loop tested new grasp points from the same checkpoint and compared gripper and fabric motion. In one trial both grippers lifted the upper panel while the lower hem stayed in place.

<picture>
  <source media="(max-width: 600px)" srcset="assets/phyrc-rsi-mobile.png">
  <img src="assets/phyrc-rsi.png" width="100%" alt="The checkpoint loop restores the same state, changes the grasp and compares upper and lower fabric motion before the next trial.">
</picture>

**Proposed world model.** A model could use recent RGB-D frames to predict how each grasp would move the shirt and whether it would slip off the wrist. I plan to use those predictions to prioritize trials in Isaac Sim.

<picture>
  <source media="(max-width: 600px)" srcset="assets/phyrc-world-mobile.png">
  <img src="assets/phyrc-world-model.png" width="100%" alt="Proposed screening of three grasp points. The predicted outcomes are slip, a stalled hem and wrist entry. The selected grasp goes to simulation for validation.">
</picture>

### 2026 | BEHAVIOR-1K Challenge — Household Manipulation

[Official challenge](https://behavior.stanford.edu/challenge/index.html) &nbsp; / &nbsp; [My repository](https://github.com/leonyoon-3dai/behavior-submission-2026)

I adapted a vision-language-action (VLA) policy for Stanford’s BEHAVIOR-1K Challenge. The R1 Pro robot uses head and wrist cameras to navigate furnished rooms and manipulate objects in OmniGibson.

<p align="center">
  <img src="assets/behavior-robot-task.jpg" width="376" alt="The R1 Pro and its head and wrist cameras during a trash pickup. Three RGB views and 61 state values feed a policy with 23 action values.">
  <img src="assets/behavior-policy.svg" width="376" alt="The frozen Ilia policy proposes two trajectories. An EXPO-RT editor adds a third and twin critics rank the three choices.">
</p>

**Policy adaptation.** I froze the Ilia π0.5 policy and trained an EXPO-RT action editor and two critics on expert demonstrations. The critics ranked two original trajectories and one edited alternative. The robot executed the selected actions while the policy prepared its next prediction.

**Evaluation.** After a six-task pilot, I evaluated the submitted policy in 12 rollouts across three tasks. The policy earned partial credit for putting away decorations and setting mousetraps. I released the auxiliary networks, Docker image, rollout videos and logs.

![An expert clears dishes in a kitchen. The policy attempts to put away decorations and set mousetraps in two separate rollouts.](assets/behavior-rollouts.jpg)

## Selected Work

### 2026 | OmniSkill — Reproducible Robot Simulation

I built replayable experiments in Isaac Sim and Isaac Lab, recording camera views and simulator states across four platform heights. In a city scene, I measured how OpenUSD references and instancing affected load time and scene traversal.

![Four platform heights in an Isaac Sim test scene and a repeated city layout for OpenUSD performance tests.](assets/omniskill-scenes.jpg)

### 2026 | AI Factory — Digital Twins in NVIDIA Omniverse

I converted equipment CAD models into SimReady OpenUSD assets, then added physics, sensors and operating logic in Omniverse. I used the Asset Administration Shell to organize equipment data and WebRTC to stream the 3D view.

<p align="center">
  <img src="assets/factory-twin.jpg" width="376" alt="An Omniverse equipment view with electrical and thermal monitoring panels.">
  <img src="assets/factory-simulation.svg" width="376" alt="CAD geometry and materials, physics and sensors, equipment data and interactive viewing over WebRTC.">
</p>

### 2021–2026 | RECON Labs — 3D Reconstruction and Multimodal Agents

[RECON Labs products](https://en.reconlabs.ai/solution-business/) &nbsp; / &nbsp; [GenPresso](https://genpresso.ai/en)

**3DPresso.** I led the research team behind a service that turns phone videos into textured 3D models. We validated camera poses, compared NeRF and 3D Gaussian Splatting, and generated meshes for a web viewer.

<p align="center">
  <img src="assets/3dpresso-service.jpg" width="424" alt="3DPresso converts a phone video of a statue into a textured 3D asset.">
  <img src="assets/genpresso-platform.jpg" width="324" alt="GenPresso workspace for generating and editing visual assets.">
</p>

**GenPresso and FashionSnap.** I developed a GenPresso agent that selected image and 3D generation tools and reused their outputs across edits. For FashionSnap, I worked on virtual garment try-on.

<sub>Product images courtesy of RECON Labs.</sub>

### 2021 | KAIST — XR Telepresence Across Different Rooms

[Avatar placement](https://arxiv.org/abs/2012.11878) &nbsp; / &nbsp; [XR telepresence](https://arxiv.org/abs/2103.04380)

I trained a model on human judgments to place remote avatars in rooms with different layouts. I adapted gaze and pointing gestures so both people could refer to the same object despite differences in screen and furniture positions.

![Two users in differently arranged rooms point to a shared target using full-body avatars.](assets/xr-2021-teaser.jpg)

<sub>XR figure by Leonard Yoon, Dongseok Yang, Choongho Chung and Sung-Hee Lee (2021). Resized and cropped for the overview under <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
