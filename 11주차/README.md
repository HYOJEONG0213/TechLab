# Tech Lab 11주차 (Let's go, move!)

## 🎮 Let's go, move!

**제작 기간**: 2026.11.05 ~ 2026.11.12 (7일)

**작업깃허브** : https://github.com/HYOJEONG0213/TechLabWeek11

## ✨ 주요 기능

- FBX 애니메이션 임포트 및 `.anim.bin` 에셋 저장 / 로드
- 스켈레탈 에디터에서 애니메이션 재생
- Lua 스크립트로 애니메이션 파라미터 제어 및 상태 전환
- 이동 속도에 따른 BlendSpace 블렌딩 (Idle / Walk / Run)
- 점프 애니메이션 (Jump_Start → Loop → Land)

## 👥 담당
- 애니메이션 데이터 구조(AnimTypes, AnimSequence) 설계 및 FBX 본별 트랙 추출
- `.anim.bin` 직렬화로 애니메이션 에셋 저장·로드
- AnimInstance 파라미터와 Lua 바인딩
- 상태 이름으로 직접 전환하는 PlayState API 구현
- BlendSpace 축 파라미터 바인딩, 중력·점프 상태 전이 구현
