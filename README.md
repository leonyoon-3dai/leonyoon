# Leonard Yoon, Ph.D. | 윤영호

로봇이 자신이 한 행동의 결과를 보고 다음 행동을 바꾸고, 그 경험에서 더 나은 정책을 배울 수 있을까? 제가 **Agentic Robotics**, **Recursive Self-Improvement**, **Robot Policy Learning**을 연구하며 풀고 싶은 질문입니다. KAIST에서 사람의 움직임을 서로 다른 공간에 전달하는 XR 시스템을 연구했고, 리콘랩스에서는 연구팀을 이끌며 촬영 영상을 3D 자산으로 만드는 서비스를 개발했습니다.

## PhyRC | 두 로봇의 협동 착의

[![왼쪽 로봇의 카메라, 전체 장면, 오른쪽 로봇의 카메라에서 같은 순간을 본 PhyRC 협동 착의 시연](assets/phyrc-views.jpg)](https://github.com/leonyoon-3dai/PhyRC_2027_phase1/blob/main/docs/gallery/README.md)

*한 벌의 옷을 함께 다루는 두 로봇. 왼쪽과 오른쪽은 각 로봇이 보는 장면이고, 가운데는 같은 순간을 밖에서 본 모습입니다.*

Isaac Sim에서 GPT-6.2가 카메라 영상과 로봇 상태를 읽고 두 로봇의 행동을 선택하는 시연 수집 환경을 만들었습니다. 에이전트는 행동을 실행한 뒤 천과 로봇이 실제로 어떻게 움직였는지 확인하고 다음 동작을 조정합니다. 현재는 실패를 복구한 시연을 선별해 정책을 다시 학습시키고, 처음 보는 조건에서도 그 경험이 도움이 되는지 검증하는 **Recursive Self-Improvement** 실험을 설계하고 있습니다.

<details>
<summary>협동 착의 시연 재생</summary>

![한 로봇이 옷을 지지하는 동안 다른 로봇이 접근하는 장면을 다섯 카메라로 기록한 영상](assets/phyrc-dressing.gif)

</details>

[시연 갤러리](https://github.com/leonyoon-3dai/PhyRC_2027_phase1/blob/main/docs/gallery/README.md) / [PhyRC 연구 저장소](https://github.com/leonyoon-3dai/PhyRC_2027_phase1)

## BEHAVIOR-1K | 시연에서 배우는 로봇 정책

[![거실과 욕실에서 양팔 로봇이 물체를 조작하는 세 가지 시뮬레이션 장면](assets/behavior-rollouts.jpg)](https://github.com/leonyoon-3dai/behavior-submission-2026)

*챌린지 제출을 준비하며 직접 평가한 로봇 정책의 실행 장면입니다.*

π0.5 기반 Vision-Language-Action 모델에 전문가 시연을 모방하는 **Behavior Cloning**을 적용하고, **Offline RL**로 행동 후보를 보정하거나 선택하는 방식을 비교했습니다. OmniGibson에서 정책을 직접 실행하고 영상과 작업 목표를 대조해, 여러 동작을 이어갈 때 어디에서 수행이 멈추는지 살폈습니다.

[정책과 평가 영상](https://github.com/leonyoon-3dai/behavior-submission-2026)

## OmniSkill | 재현 가능한 시뮬레이션

[![높이가 다른 네 플랫폼 위의 캐릭터와 반복 자산으로 구성한 OpenUSD 실험 장면](assets/omniskill-scenes.jpg)](https://github.com/leonyoon-3dai/omniskill)

Isaac Sim에서 환경 조건을 바꿔 가며 같은 장면을 다시 실행하고, 카메라 영상과 시뮬레이터 상태를 함께 기록했습니다. OpenUSD에서는 같은 자산을 반복 배치하는 방식에 따라 장면을 불러오고 탐색하는 비용이 어떻게 달라지는지 비교했습니다.

[시뮬레이션 실험 기록](https://github.com/leonyoon-3dai/omniskill)

## RECON Labs | 3D 재구성과 생성형 AI 서비스

<p><img src="assets/3dpresso-service.jpg" width="57%" alt="촬영 영상 업로드와 3D 결과를 보여주는 3DPresso 제품 화면"> <img src="assets/genpresso-platform.jpg" width="40%" alt="생성 도구를 소개하는 Genpresso 제품 미리보기"></p>

*왼쪽은 3DPresso, 오른쪽은 Genpresso의 제품 소개 화면입니다. 이미지 출처는 RECON Labs입니다.*

연구팀장으로서 NeRF와 3D Gaussian Splatting을 실제 사용자 영상에서 비교하고, 카메라 포즈 검증부터 메시와 텍스처 생성까지 연결해 **3DPresso**에 적용했습니다. **FashionSnap**에서는 가상 착용 이미지 생성을, **Genpresso**에서는 사용자의 요청에 맞는 생성 도구를 고르고 중간 결과를 이어서 편집하는 멀티모달 에이전트를 개발했습니다.

## KAIST | 서로 다른 공간을 잇는 XR

[![구조가 다른 두 방에서 사람의 위치와 가리키는 동작을 원격 아바타에 맞춰 재현한 장면](assets/xr-2021-teaser.jpg)](https://arxiv.org/abs/2103.04380)

*서로 다른 방에서 같은 대상을 가리키는 원격현존 실험. 그림은 Leonard Yoon, Dongseok Yang, Choongho Chung, Sung-Hee Lee의 2021년 논문에서 가져왔습니다. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)*

가구 배치가 달라져도 상대방이 어디를 보고 무엇을 가리키는지 자연스럽게 전달하는 방법을 연구했습니다. 사람과 주변 사물의 관계를 바탕으로 아바타의 위치를 정하고, 시선과 손짓을 상대방 공간에 맞춰 재현하는 XR 시스템을 구현했습니다.

- [A Full Body Avatar-Based Telepresence System for Dissimilar Spaces (2021)](https://arxiv.org/abs/2103.04380)
- [Placement Retargeting of Virtual Avatars to Dissimilar Indoor Environments (2020)](https://arxiv.org/abs/2012.11878)
