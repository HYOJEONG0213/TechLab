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
