# Tech Lab 14주차 (Walk This Way)

## 🎮 Walk This Way

**제작 기간**: 2026.11.26 ~ 2026.12.03 (7일)

**작업깃허브** : https://github.com/ppika-chu/week14_team7

**영상** : https://youtu.be/8e_qEIgQBLk 


## ✨ 주요 기능

- Recast / Detour 기반 NavMesh 빌드 파이프라인 구현
- A* + Funnel 알고리즘 길찾기 및 클릭 이동
- 지형(Terrain) 청크, 레벨 전환, LOD 구현

## 👥 담당
- 월드 단위 NavigationSystem 모듈 설계
- NavMesh 빌드 파이프라인 구현 (삼각형 복셀화 → 거리장 → Watershed 구역 분할 → 윤곽 → PolyMesh + Detail Mesh)
- Recast 데이터를 Detour 형태로 변환하는 BuildDetourNavMesh 구현
- A*로 다각형 통로 탐색 후 Funnel로 경로를 펴는 FindPathSync 구현
- NavMesh 빌드 결과 에셋 직렬화, 재빌드 시 경로 무효화 처리
- Detail Mesh 기준 NavMesh 디버그 드로우 및 플레이 중 토글 기능
- 경로 캐시 기반 경로 안내 연출(몬스터 헌터식 안내벌레) 구현
![alt text](<스크린샷 2026-12-02 153522.png>)