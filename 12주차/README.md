# Tech Lab 12주차 (Dance of the Dust)

## 🎮 Dance of the Dust

**제작 기간**: 2026.11.12 ~ 2026.11.19 (7일)

**작업깃허브** : https://github.com/Kimyoungkyun-jg/week12team3

## ✨ 주요 기능

- 파티클 충돌 모듈 및 충돌 이벤트 시스템 구현
- Depth Buffer 기반 GPU 파티클 충돌 / 물리 시뮬레이션
- GPU Mesh 파티클 타입 추가
- Anim Notify 기반 사망 디졸브 VFX, 피격 상태 및 무기 충돌 연출
- LOD 및 에디터 Stat 기능 추가

## 👥 담당
- 초기 파티클 시스템 프로토타입 구현 (스폰·수명, 알파·크기·색 변화, SubUV 플립북)
- UParticleModuleCollision 설계 — 위치 복원, 반발·마찰 적용, 충돌 횟수 관리
- 파티클 충돌 델리게이트와 ParticleEventManager로 이벤트 경로 일원화, 에디터에서 Event Name 제어
- 깊이 버퍼 기반 GPU 파티클 충돌 (선형 깊이·Thickness 비교)
- 이웃 픽셀로 노멀 복원 후 속도 반사, HLSL 충돌 반응 리팩토링
