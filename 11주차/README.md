# Tech Lab 11주차 (Let's go, move!)

## 🎮 Let's go, move!

**제작 기간**: 2026.11.05 ~ 2026.11.12 (7일)

**작업깃허브** : https://github.com/HYOJEONG0213/TechLabWeek11

## ✨ 주요 기능

- FBX 애니메이션 임포트 (AnimStack / AnimLayer 선택, 본별 키프레임 트랙 추출)
- 애니메이션 데이터 모델 설계 (AnimTypes, AnimSequence)
- `.anim.bin` 바이너리 애니메이션 에셋 저장 / 로드
- 스켈레탈 에디터에서 애니메이션 재생 및 본 트랜스폼 갱신

## 👥 담당
- 애니메이션 데이터 구조(AnimTypes, AnimSequence) 설계
- FBX AnimStack / AnimLayer 순회로 애니메이션 커브가 있는 본 추출
- `.anim.bin` 직렬화로 애니메이션 에셋 저장·로드 구현
- SkeletalMeshComponent Tick에서 프레임 보간 및 본 로컬 트랜스폼 적용
