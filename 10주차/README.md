# Tech Lab 10주차 (More Than Just Weight, Decal)

## 🎮 More Than Just Weight, Decal

**제작 기간**: 2026.10.29 ~ 2026.11.05 (7일)

**작업깃허브** : https://github.com/Seokwon-Park/Techlab4_Week10_Team3

## ✨ 주요 기능

- FBX 임포터 구현 (스켈레톤 계층, 바인드 포즈, 스킨 웨이트 추출 및 바이너리 에셋화)
- GPU Skinning 구현
- 에셋 에디터 프레임워크 구현 (StaticMesh / SkeletalMesh 뷰어, Bone 계층, Bone 피킹)
- 투영 데칼(Decal) 렌더링 파이프라인 구현
- OBB Tree, BVH 기반 데칼 컬링 및 Stat 계측

## 👥 담당
- 투영 데칼 구현 (DecalComponent/Actor, Decal Pass, Ortho/Perspective 투영)
- 데칼 알파·Additive 블렌딩, SortOrder, Fade 구현
- SAT 기반 OBB 충돌 판정과 FOBBTree 설계
- BVH Pruning 기반 데칼 컬링으로 후보 프록시만 순회하도록 최적화
- Stat, GPUTimer 추가 및 스트레스 테스트 씬으로 최적화 검증

## 📈 데칼 컬링 최적화 결과

비교 씬(리시버 2,932개, 데칼 508개)에서 측정

**BVH** — 큐브 하나에만 닿는 작은 데칼 300개

| 조건 | CPU (ms) | GPU (ms) | FPS | 드로우콜 | CPU+GPU 향상률 |
|---|---|---|---|---|---|
| 컬링 없음 | 59.04 | 59.731 | 16.4 | 928,116 | 기준 |
| Linear AABB | 3.11 (94.73%) | 0.011 (99.98%) | 166.1 (+912.80%) | 274 (99.97%) | 97.37% |
| BVH | 0.87 (98.53%) | 0.012 (99.98%) | 269.0 (+1540.24%) | 274 (99.97%) | **99.26%** |

- 닿지 않는 리시버를 걸러 드로우콜 감소. BVH는 비교 횟수까지 줄여(93만 → 4.4만) CPU 추가 감소
![alt text](image.png)



**SAT** — Yaw 45°로 돌린 길이 12 × 폭 0.3 띠 데칼 60개

| 조건 | CPU (ms) | GPU (ms) | FPS | 드로우콜 | CPU+GPU 향상률 |
|---|---|---|---|---|---|
| BVH | 1.63 | 1.839 | 214.2 | 7,743 | 기준 |
| BVH + SAT | 1.54 (5.52%) | 1.254 (31.81%) | 233.7 (+9.10%) | 1,034 (86.65%) | **19.46%** |

- 회전된 데칼의 커진 AABB 대신 OBB로 판정해, 실제로 닿지 않는 리시버를 제거

![alt text](image-1.png)



**OBBTree** — 구 AABB 모서리 96개, L자 빈 사분면 20개, 실제로 닿는 데칼 32개

| 조건 | CPU (ms) | GPU (ms) | FPS | 드로우콜 | CPU+GPU 향상률 |
|---|---|---|---|---|---|
| BVH + SAT | 0.78 | 0.175 | 260.4 | 159 | 기준 |
| BVH + SAT + OBBTree | 0.88 (−12.82%) | 0.022 (87.43%) | 275.3 (+5.72%) | 59 (62.89%) | **5.55%** |

- 메시 내부 빈 공간의 데칼을 걸러 GPU 감소. 트리 탐색으로 CPU는 증가했지만 합계는 향상

![alt text](image-3.png)