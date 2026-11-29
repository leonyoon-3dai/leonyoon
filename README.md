# Leonard Yoon, Ph.D.

Physical AI researcher working on 3D perception and robot learning.

[![CV and portfolio (PDF)](assets/view-cv.svg)](cv_port.pdf)

## Research Direction

<picture>
  <source media="(max-width: 600px)" srcset="assets/research-direction-mobile.svg">
  <img src="assets/research-direction.svg" alt="Research in XR, 3D reconstruction, generative AI and robot learning feeds into Recursive Self-Improvement (RSI). The goal is Agentic Robotics: robots that observe the effects of their actions and adapt.">
</picture>

## Robotics Challenges

### 2026 | PhyRC 2027 Phase 1 — Cooperative Robot Dressing

<sub>ICRA 2027 Workshop (planned for Phase 2)</sub>

- In the Physical Robot Caregiving Challenge, two Stretch 4 robots dress a seated manikin in Isaac Sim. Both hands must pass through separate sleeves and the head through the neckline.

<p align="center">
  <a href="assets/phyrc-dressing.gif"><img src="assets/phyrc-dressing.gif" width="376" alt="A recorded dressing trial. One robot supports the T-shirt while the other adjusts its grasp."></a>
  <a href="assets/phyrc-research.svg"><img src="assets/phyrc-research.svg" width="376" alt="GPT-6.2 controls both robots using camera and state feedback. The proposed policy-learning experiment uses verified recoveries for behavior cloning and residual RL."></a>
</p>

- **Demonstration collection.** Built a GPT-6.2 agent that checks whether the fabric moves with the gripper. One autonomous run earned 20/50 locally, including first-sleeve passage. [Scored run](https://github.com/leonyoon-3dai/PhyRC_2027_phase1/blob/main/docs/active/20261123-demonstrations.ko.md)
- **Next experiment.** Replay failed grasps, retain verified recoveries, and test whether they improve a π0.5 policy on new garment placements.

[Research repository](https://github.com/leonyoon-3dai/PhyRC_2027_phase1) / [Official challenge](https://emprise.cs.cornell.edu/phyrc/challenge-2027/) / [Camera stills](assets/phyrc-views.jpg)

### 2026 | BEHAVIOR-1K Challenge — Learning Household Manipulation

<sub>CoRL 2026 Workshop</sub>

- Stanford’s BEHAVIOR Challenge tests 100 household tasks in OmniGibson. The R1 Pro navigates furnished rooms and uses both arms for jobs such as putting away decorations.

<p align="center">
  <a href="assets/behavior-robot-task.jpg"><img src="assets/behavior-robot-task.jpg" width="376" alt="R1 Pro and three synchronized camera views from a trash-picking trial. The policy reads three RGB images and 61 robot-state values and returns 23 action values."></a>
  <a href="assets/behavior-policy.svg"><img src="assets/behavior-policy.svg" width="376" alt="A frozen π0.5 policy proposes an action. EXPO-RT edits it, a value model ranks both candidates, and the robot executes the selected action."></a>
</p>

- **Policy learning.** Fine-tuned the π0.5 vision-language-action (VLA) policy with behavior cloning. For submission, froze the base policy and trained an action editor and value model offline.
- **Evaluation.** The submitted policy earned partial credit for putting away decorations and setting mousetraps.

![A kitchen expert demonstration of clearing dishes, followed by policy rollouts for putting away decorations in a living room and setting mousetraps in a bathroom.](assets/behavior-rollouts.jpg)

[Research repository](https://github.com/leonyoon-3dai/behavior-submission-2026) / [Official challenge](https://behavior.stanford.edu/challenge/index.html) / [Figure sources](assets/behavior-figure-sources.md)

## Earlier Work

### 2026 | OmniSkill — Reproducible Robot Simulation

- Built replayable experiments in Isaac Sim and Isaac Lab. Compared how OpenUSD references and instancing affected scene loading and traversal.

![An Isaac Sim test scene with four platform heights and an OpenUSD city scene used to measure asset loading.](assets/omniskill-scenes.jpg)

[Research repository](https://github.com/leonyoon-3dai/omniskill)

### 2026 | RECON Labs — 3D Reconstruction and Multimodal Agents

- **3DPresso.** Led the research team from 2021 to 2026. Evaluated NeRF and 3D Gaussian Splatting and built a service that turns user videos into textured 3D assets.
- **FashionSnap and Genpresso.** Developed virtual try-on for FashionSnap and a Genpresso agent that selects generation tools and carries results into the next edit.

<p><img src="assets/3dpresso-service.jpg" width="57%" alt="3DPresso video upload and reconstructed 3D asset"> <img src="assets/genpresso-platform.jpg" width="40%" alt="Genpresso creative tools"></p>

<sub>Product images courtesy of RECON Labs.</sub>

### 2021 | KAIST — XR Telepresence Across Different Rooms

- Learned where to place a remote avatar from human judgments. Adapted its gaze and pointing so people in different rooms could refer to the same object.

![An avatar adapts its placement and pointing gesture across rooms with different furniture layouts.](assets/xr-2021-teaser.jpg)

- [Avatar-based telepresence system (2021)](https://arxiv.org/abs/2103.04380) / [Avatar placement retargeting (2020)](https://arxiv.org/abs/2012.11878)

<sub>Figure by Leonard Yoon, Dongseok Yang, Choongho Chung, and Sung-Hee Lee (2021). Resized under <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub>
