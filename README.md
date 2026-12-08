# TechLab — 크래프톤 정글 Tech Lab (DirectX 11 게임 엔진 제작)

> 15주간 매주 팀을 바꿔가며 **DirectX 11 기반 게임 엔진을 바닥부터** 만든 기록입니다.
> 2D 렌더러에서 시작해 에디터, 리소스 파이프라인, 공간 분할 최적화, 라이팅/섀도우, 애니메이션·물리·내비게이션까지 확장하고, 그 엔진으로 직접 게임까지 제작했습니다.

**기간** 2026.08.31 ~ 2026.12.07 (15주) · **언어/기술** C++, DirectX 11, HLSL, ImGui, FBX SDK, PhysX, Recast/Detour, Lua, FMOD

---

## 한눈에 보기

| 주차 | 주제 | 맡은 작업 | 저장소 |
|---|---|---|---|
| [1주차](1주차/README.md) | 게임 테크랩 입성 (게임잼 — 핀볼킹) | 마우스 Picking, 발사 UI, 용암/게임오버 로직 | [PinballKing](https://github.com/HyoJeongYang0213/PinballKing) |
| [2주차](2주차/README.md) | 2D World to 3D World | 카메라 시스템(원근/직교), **뮐러-트럼보어 레이캐스트 피킹**, 프레임 상수 버퍼 최적화 | [week2team2](https://github.com/Kimyoungkyun-jg/week2team2) |
| [3주차](3주차/README.md) | Texture and Wireframe | 라이트 액터 설계 + ImGui 편집 UI, **JSON 씬 직렬화 확장**, Batch Line 렌더링 | [week3](https://github.com/HyoJeongYang0213/week3) |
| [4주차](4주차/README.md) | OBJ Import, StaticMesh and multiple viewport rendering | **Splitter Tree 기반 4분할 에디터 뷰포트**, 뷰포트별 독립 카메라, 작업 환경 저장·복원 | [GameLabWeek4](https://github.com/chsportfor/GameLabWeek4) |
| [5주차](5주차/README.md) | Brute Force Competition (최적화 게임잼) | **Octree 공간 분할 + Frustum Culling**, BVH 피킹 → **피킹 지연 -93%** | [podoEngine-w5](https://github.com/ksang9609/podoEngine-w5) |
| [6주차](6주차/README.md) | Editor Mode and PIE Mode, Clearing the Fog | **후처리(ScreenPass) 파이프라인**, SceneDepth 뷰모드, Height/Distance Fog | [Week6](https://github.com/grukall/Week6) |
| [7주차](7주차/README.md) | Let There Be Light | PointLight 컴포넌트/액터, **Uber Shader 라이팅**, screen-space TBN 노멀맵 | [Week7](https://github.com/songkuk1/GameTechLabWekk7) |
| [8주차](8주차/README.md) | Where there is light, there is also shadow (Shadow Map) | **다단계 Shadow Map 컬링**, ShadowPass, `stat shadow` 통계 및 스트레스 테스트 | [Week8](https://github.com/808Jade/Techlab4_Week8) |
| [9주차](9주차/README.md) | Make sure to delegate, Light, Camera, Action! (게임잼 — Jungle Rider) | **시퀀서(컷신) 시스템**, **Slomo(TimeDilation)**, Delegate 이벤트, HUD Pass·게임 UI | [Week9](https://github.com/sadoe3/TechLab_Week9_Team8) |
| [10주차](10주차/README.md) | More Than Just Weight, Decal (Skeletal Mesh · Decal) | **투영 데칼 렌더링 파이프라인**, SAT 기반 OBB 판정, **OBB Tree·BVH Pruning 컬링** | [Week10](https://github.com/Seokwon-Park/Techlab4_Week10_Team3) |
| [11주차](11주차/README.md) | Let's go, move! (Skeletal Animation) | **FBX 애니메이션 임포트**, `.anim.bin` 직렬화, 스켈레탈 에디터 재생 | [Week11](https://github.com/HYOJEONG0213/TechLabWeek11) |
| [12주차](12주차/README.md) | Dance of the Dust (Particle) | 파티클 충돌 모듈·이벤트 시스템, **Depth Buffer 기반 GPU 파티클 충돌** | [week12team3](https://github.com/Kimyoungkyun-jg/week12team3) |
| [13주차](13주차/README.md) | DOF2 (Rigid Body Physics · Depth of Field) | PhysicsAsset·Constraint 설계, 충돌 채널 필터 셰이더, **씬 쿼리 6종** | [Week13](https://github.com/gusdldi300/Techlab4_Week13_Team9) |
| [14주차](14주차/README.md) | Walk This Way (Terrain & Navigation) | **Recast/Detour NavMesh 빌드 파이프라인**, A*+Funnel 길찾기, 경로 안내 연출 | [week14_team7](https://github.com/ppika-chu/week14_team7) |
| [15주차](15주차/README.md) | The stage is set. Let the game begin! (게임잼 — MapleBonk) | GameFlow 상태 머신, 인게임 HUD·랭킹, 오디오 시스템, **레벨 디자인·풀링 최적화** | [Week15](https://github.com/Y0ngjun/GTL4WEEK15TEAM6) |

---

## 대표 성과

### 1. 공간 분할로 피킹 지연 93% 감소 (5주차)
Octree를 설계해 Frustum Culling과 피킹 후보 필터링에 함께 적용하고, `Contains()`를 Inside/Intersect/Outside 3단계로 판정해 서브트리 단위로 컬링했습니다.
카메라 기준 front-to-back 순회 + 거리순 정렬 + 조기 종료로 **피킹 지연 시간 -93.03%**, 이후 BVH로 전환해 **추가 -75.87%** 를 얻었습니다.

### 2. Splitter Tree 기반 4분할 에디터 뷰포트 (4주차)
`SWindow` / `SSplitter(H·V)` 를 트리로 구성해 비율 조절이 가능한 4분할 뷰포트를 만들고, 뷰포트마다 독립 카메라(Perspective / Ortho 6방향)·뷰 모드·기즈모를 동기화했습니다. 스플리터 비율과 카메라 상태를 `editor.ini`와 씬 파일에 저장해 작업 환경을 복원합니다.

### 3. Recast/Detour NavMesh 빌드 파이프라인과 길찾기 (14주차)
삼각형 복셀화 → 거리장 → Watershed 구역 분할 → 윤곽 추출 → PolyMesh + Detail Mesh로 이어지는 NavMesh 빌드 파이프라인을 구현하고, Recast 데이터를 Detour 형태로 변환했습니다.
A*로 다각형 통로를 찾고 Funnel로 경로를 펴는 길찾기를 만들어 클릭 이동과 경로 안내 연출에 연결했으며, 빌드 결과를 에셋으로 직렬화해 재사용합니다.

### 4. 후처리 파이프라인과 Shadow Map 컬링 (6·8주차)
렌더타깃 → 풀스크린 ScreenPass 구조의 멀티패스 후처리를 구현하고 깊이 버퍼 선형화로 SceneDepth 뷰모드, 셰이더 적분 기반 Fog를 추가했습니다.
8주차에는 밝기·반경·Caster/Receiver 유무·광원 Frustum·화면 점유율 기준의 다단계 Shadow Map 컬링과 `stat shadow` 통계를 만들어 스트레스 테스트로 효과를 검증했습니다.

---

## 다룬 기술 영역

- **렌더링** Forward Shading, Per-Vertex/Per-Pixel Lighting, Uber Shader 퍼뮤테이션, Shadow Map(Acne·Bias·Peter Panning), 멀티패스 후처리, 투영 데칼, GPU 파티클, Batch Line
- **엔진 구조** UObject·UWorld·ULevel·AActor·UActorComponent, Component Pattern, Editor/PIE 모드, 씬·에셋 직렬화, Delegate 이벤트, Lua 스크립팅
- **애셋 파이프라인** OBJ·FBX 임포터, Skeletal Mesh, GPU Skinning, 애니메이션 시퀀스 베이크
- **물리 / 내비게이션** PhysX 리지드 바디, 충돌 채널 필터링, 씬 쿼리, 래그돌, Recast/Detour NavMesh, A* 길찾기
- **최적화** Octree·BVH·OBB Tree, Frustum/Light/Decal Culling, 오브젝트 풀링, 상수 버퍼 갱신 최소화, 스트레스 테스트 기반 프로파일링
- **에디터 툴링** ImGui 패널, 기즈모, 멀티 뷰포트, 에셋 에디터, 시퀀서, Stat 계측
