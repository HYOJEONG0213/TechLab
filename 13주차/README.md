# Tech Lab 13주차 (DOF2)

## 🎮 DOF2

**제작 기간**: 2026.11.19 ~ 2026.11.26 (7일)

**작업깃허브** : https://github.com/gusdldi300/Techlab4_Week13_Team9

## ✨ 주요 기능

- PhysX 기반 리지드 바디 시뮬레이션 및 충돌 시스템 통합
- Physics Asset / Constraint 구조 설계와 래그돌 구현
- Physics Asset Editor (제약 편집 UI, 질량중심 시각화)
- 씬 쿼리(Raycast / Sweep / Overlap) 및 충돌 채널 필터링
- Depth of Field, 천(Cloth) 렌더링 등 렌더링 효과 확장

## 👥 담당
- PhysicsAsset, BodySetup, FKAggregateGeom 등 물리 에셋 자료구조 설계
- ConstraintTemplate(Swing / Twist 자유도) 및 PhysicalMaterial 구현
- CollisionChannel 기반 필터 셰이더 구현 (채널 판정, 접촉 알림, Kinematic 필터링)
- PhysicsQuery 6종(Raycast · Sweep · Overlap의 Single/Multi) 구현
- PhysX onContact을 OnComponentHit으로 연결해 FHitResult 전달
- PhysicsDebugDraw 및 에디터 Collision Responses 편집 UI 추가
