# 시뮬레이터 배경 변경 — 작업 결과

요청서: [`background_refactor_prompt.md`](background_refactor_prompt.md) (같은 폴더)
작업일 2026-12-21 · 브랜치 `backgroud-refactor` · 커밋 `32860eb` · 원격 `origin` · `dr4r` 둘 다에 올림

요청서에 더해 말로 받은 요청이 넷 있었다.

- 연두색 목표(target) 원형 자리는 계속 보이게 둔다
- 원격 두 곳(`origin`, `dr4r`)에 `backgroud-refactor` 브랜치를 새로 만들어 올린다
- 커밋에 공동작업자 표기를 넣지 않는다
- 끝나면 무엇을 했고 어떤 물리 속성을 바꾸거나 보존했는지 그대로 알린다. 그런 값은 되도록 원본을 따른다

## 결과 한 줄

배경을 Light Gray Studio 로 바꿨다. 바뀐 것은 화면뿐이고 **물리 속성은 하나도 바뀌지 않았다** — 변경 전후 시뮬레이션 결과가 비트 단위로 같다.

![Panda place — 변경 전(위) · 후(아래)](../../docs/img/background-refactor/offscreen_panda_place_low.png)

## 바꾼 것

실제 장면 XML 은 `third_party/gym-hil/gym_hil/assets/` 에 있고, 이 저장소에는 패치로 기록된다.
그래서 변경은 새 패치 [`docs/patches/gym-hil/0009-light-gray-studio-background.patch`](../../docs/patches/gym-hil/0009-light-gray-studio-background.patch) 에 담겼다.

환경이 실제로 읽는 MJCF 는 장면 XML 하나와 그 안의 `<include>` 하나다. 네 장면이 같은 배경 블록을 갖고 있어 넷 다 같은 수정을 넣었다.

| 환경 | 장면 XML (고침) | include (그대로) |
| --- | --- | --- |
| `PandaPickCube*` | `scene.xml` | `panda.xml` |
| `PandaArrangeBoxes*` | `arrange_boxes_scene.xml` | `panda.xml` |
| `PandaPlaceCube*` | `place_cube_scene.xml` | `panda.xml` |
| `UR5ePlaceCube*` | `place_cube_scene_ur5e.xml` | `ur5e.xml` |

```diff
-      <texture type="skybox" builtin="gradient" rgb1=".3 .5 .7" rgb2="0 0 0" width="32" height="512"/>
-      <texture name="grid" type="2d" builtin="checker" width="512" height="512" rgb1=".1 .2 .3" rgb2=".2 .3 .4"/>
-      <material name="grid" texture="grid" texrepeat="2 2" texuniform="true" reflectance="0"/>
+      <texture type="skybox" builtin="flat" rgb1=".75 .75 .75" rgb2=".75 .75 .75" width="32" height="512"/>
+      <material name="floor_matte" rgba=".15 .15 .15 1" emission="4.33" specular="0" shininess="0" reflectance="0"/>
 ...
-      <geom name="floor" size="3 3 0.01" type="plane" material="grid"/>
+      <geom name="floor" size="3 3 0.01" type="plane" material="floor_matte"/>
```

- **하늘** — 0.75 단색 회색 (위 · 옆 · 아래 같은 색).
- **바닥** — 바둑판 텍스처를 없애고 무광 재질로 바꿨다 (반사 · 번들거림 0). 바닥 geom 은 지우지 않았고, 가리키는 재질 이름만 바뀌었다.
- **`rgba` 0.15 + `emission` 4.33 인 이유** — 화면에 찍히는 바닥 밝기는 `rgba × (emission + 헤드라이트 ambient + 조명 diffuse)` 다.
  바닥을 그냥 밝은 회색으로 칠하면 기존 조명 아래가 하얗게 날아가 그림자가 사라진다.
  조명에 반응하는 몫(`rgba`)만 작게 잡고 나머지 밝기를 `emission` 으로 채워, 조명을 건드리지 않고 해결했다.
  조명 밖 먼 바닥이 `0.15 × (4.33 + 0.5 + 0.17) = 0.75` 로 하늘색과 같아 지평선이 보이지 않는다.

문서: [`docs/patches/README.md`](../../docs/patches/README.md) 에 "0009 — 배경" 절(값의 근거 · 확인 결과 · 되돌리는 법)을 추가했고,
`README.md` · `docs/01` · `04` · `05` · `06` 에 안내를 넣었다. 커밋에 든 파일은 16개다.

## 물리 속성

| | |
| --- | --- |
| **바꾼 것** | 없음 |
| **보존한 것** | 바닥 geom (삭제 안 함 · `size 3 3 0.01` · 마찰 `1 0.005 0.0001` · 충돌 설정 `contype` / `conaffinity` 1 / 1 · `condim` 3 · `solref` / `solimp`), 질량 · 관성, 관절 · 구동기, 조명 2개와 헤드라이트, 카메라 3대 (위치 · 각도 · FOV), 목표 패드와 블록, timestep, 로봇 XML, 파이썬 코드 전부 (환경 · 제어 · 학습) |

화면에만 쓰이는 값은 이렇게 바뀌었다.

| 무엇 | 전 | 후 |
| --- | --- | --- |
| 하늘 텍스처 | `gradient` `.3 .5 .7` → `0 0 0` | `flat` `.75 .75 .75` |
| 바닥 텍스처 | `checker` 512 × 512 | 없음 |
| 바닥 재질 `rgba` | 기본값 `1 1 1 1` (색은 텍스처가 냈다) | `.15 .15 .15 1` |
| 바닥 재질 `emission` | 0 | 4.33 |
| 바닥 재질 `specular` · `shininess` | 0.5 · 0.5 (기본값) | 0 · 0 |
| 바닥 재질 `reflectance` | 0 | 0 |

변경 전후를 직접 대조했다 (기준 서버 · A100 · MuJoCo 3.8.1).

| 무엇을 | 결과 |
| --- | --- |
| 컴파일된 모델(`mjModel`)의 숫자 필드 676개, 장면 4개 | 달라진 것은 렌더 전용 17개와 이름표 · 식별자 13개뿐. **물리 필드 차이 0** |
| 같은 제어 입력으로 `mj_step` 2,000번, 장면 4개 (바닥 접촉 포함) | `qpos` · `qvel` · 센서 · 접촉 수 **비트 일치** |
| gym 환경 4개, 같은 시드 + 고정 행동열 150스텝 | 상태 · 보상 **비트 일치** |

## 화면 확인

- **지평선 · 그림자** — 하늘과 먼 바닥이 같은 값(191 / 255)이라 지평선이 보이지 않는다. 바닥이 하얗게 날아간 픽셀은 0% 이고 로봇 · 블록 그림자는 남아 있다.
- **연두색 목표 패드** — 색 · 크기 · 투명도를 건드리지 않았고 뚜렷하게 보인다. 정책 입력(128 × 128)에서 패드 픽셀 수는 그대로이고,
  바닥과의 색차(ΔE)는 정면 카메라 105 → 85, 손목 카메라 99 → 71 로 줄었지만 여전히 크다 (2.3 이 겨우 구별되는 정도). 블록은 87 → 79.
- **오프스크린 RGB 와 뷰어 창** — 둘 다 같은 카메라 · 같은 상태로 전후를 찍어 확인했다.

전후 화면: [Panda place](../../docs/img/background-refactor/offscreen_panda_place_low.png) ·
[UR5e place](../../docs/img/background-refactor/offscreen_ur5e_place_reset.png) ·
[Panda pick](../../docs/img/background-refactor/offscreen_panda_pick_reset.png) ·
[Panda arrange](../../docs/img/background-refactor/offscreen_panda_arrange_reset.png) ·
뷰어 창 [Panda](../../docs/img/background-refactor/viewer_panda_place_reset_free.png) · [UR5e](../../docs/img/background-refactor/viewer_ur5e_place_low_front.png)

## 요청서 항목별

| 요청 | 결과 |
| --- | --- |
| **[시각]** Ground plane 의 checker texture 제거 | 텍스처 자체를 지웠다 |
| 바닥은 무늬 없는 밝은 회색 | 텍스처 없는 단색 재질. 화면 밝기 0.75~0.98 |
| Skybox 도 유사한 밝은 회색 | 0.75 단색. 먼 바닥과 같은 값이다 |
| 무광 재질 적용 | `specular` 0 · `shininess` 0 |
| 바닥 반사 제거 | `reflectance` 0 |
| 로봇과 물체의 그림자 유지 | 유지. 조명 · 그림자 설정은 건드리지 않았다 |
| 불필요한 격자선 및 수평선 최소화 | 격자 없음. 하늘 = 먼 바닥이라 지평선이 보이지 않는다 |
| **[범위]** 실제 로드되는 MJCF XML 과 include 확인 | 위 표의 장면 4개 + include 2개 |
| asset 의 texture · material · visual 중심으로 수정 | `<asset>` 블록과 바닥 geom 의 재질 이름만. `<visual>` 은 고칠 필요가 없었다 |
| 로봇 모델 및 URDF / MJCF 구조 유지 | `panda.xml` · `ur5e.xml` 그대로 |
| 바닥 geom 자체는 삭제하지 않을 것 | 그대로 있다 (이름 · 종류 · 크기 동일) |
| collision · friction · mass 등 물리 파라미터 유지 | 물리 필드 차이 0, 궤적 비트 일치 |
| 카메라 위치 · 각도 · FOV 유지 | 그대로 |
| 제어 및 학습 코드 유지 | 파이썬 코드 변경 없음 |
| **[검증]** 변경한 파일과 diff | 위 diff, 전체는 패치 파일 |
| 동일한 카메라에서 변경 전후 화면 캡처 | `docs/img/background-refactor/` 6장 |
| viewer 와 offscreen RGB rendering 모두 확인 | 둘 다 확인 |
| **[추가]** 연두색 목표 원 유지 | 그대로 보인다 (위 "화면 확인") |

## 알아둘 것

- **기존 시연 · 체크포인트는 예전 배경이다.** 물리는 같지만 카메라 화면이 통째로 달라졌다.
  예전 배경에서 학습한 정책은 새 배경에서 쓰지 못한다 — 가중치를 고정해 재면 20 / 20 → 15~17 / 20 이고,
  평소처럼 learner + actor 로 이어서 띄우면 20 / 20 → 0~1 / 20 이다(아래 "추가 확인").
  새 배경에서는 시연을 다시 녹화해 새 실험으로 시작한다.
- **예전 배경으로 되돌리려면** 이 패치만 거꾸로 적용한다.

  ```bash
  git -C third_party/gym-hil apply -R "$PWD/docs/patches/gym-hil/0009-light-gray-studio-background.patch"
  ```

- **브랜치 이름**은 요청에 적힌 철자 그대로 `backgroud-refactor` 다 (`background` 에서 n 이 빠져 있다).
- **패치 재현 점검** — 고정 커밋에 lerobot 패치 6개 · gym-hil 패치 9개를 순서대로 적용한 결과가 실제 코드와 같다 (차이 0건).
- **기준 서버에서만 해당하는 것**
  - 서버 드라이버가 620.70.10 으로 올라가 있어 GPU 렌더가 죽어 있었다. `nvidia-gl/` 을 같은 버전 라이브러리로 바꿨다 (git 에 올라가지 않는 폴더).
  - `scripts/preflight.sh` 와 `scripts/server22/05_nvidia_gl.sh` 가 이 드라이버의 버전 문구를 `for` 로 잘못 읽어 "드라이버 버전 불일치" 로 막는다.
    배경 작업의 범위 밖이라 이 커밋에는 고친 것이 들어 있지 않다. 임시로는 명령 앞에 `HIL_SKIP_PREFLIGHT=1` 을 붙인다.
  - 뷰어 창 캡처 스크립트가 끝날 때 core dump 가 났는데, 변경 전에도 똑같이 났다.

## 추가 확인 — 기존 정책을 새 배경에서 돌려 보면

배경을 바꾼 뒤 "기존에 학습한 정책이 새 배경에서 도는가"를 같은 날(2026-12-21) 따로 확인했다.
물리가 같으므로 아래 차이는 전부 화면에서 온다.

**결론: 예전 배경에서 학습한 정책은 새 배경에서 쓰지 못한다.**
가중치를 고정해 재면 성공률이 100 % → 75~85 % 로 떨어지고 3~4배 느려진다.
평소처럼 learner + actor 로 이어서 띄우면(학습이 계속 돈다) 20판 중 0~1판만 성공한다. 예전 배경에서는 같은 절차가 20판 모두 성공한다.

### Panda — 샘플 정책 `03_exp_b_assist` 242,000 스텝

가중치를 고정한 평가 (`scripts/eval_policy.py`, seed 1000~1019, 20판, 학습 없음)

| 환경 | 예전 배경 | 새 배경 |
| --- | --- | --- |
| `PandaPlaceCube-v0` | 20 / 20 · 성공까지 중앙값 16스텝 | 17 / 20 · 15 / 20 (두 번 쟀다) · 중앙값 53~54스텝 |
| `PandaPlaceCubeKeyboard-v0` (actor 가 쓰는 환경) | 20 / 20 · 중앙값 17스텝 | 15 / 20 · 중앙값 72스텝 |

새 배경의 실패는 전부 799스텝(40초) 시간 초과다.

learner + actor + 대시보드로 이어서 띄운 20판 (학습이 계속 돈다 · 개입 없음)

| | 예전 배경 | 새 배경 |
| --- | --- | --- |
| learner 가 정책 가중치까지 복원하게 해서 | 20 / 20 · 중앙값 33스텝 | 1 / 20 |
| 문서 절차 그대로 (`train.sh learner` → `train.sh actor --window --policy.path=…`) | 9 / 20 — 2026-09-29 원본 런이 같은 체크포인트에서 재개한 직후 20판의 기록(개입 2판) | 0 / 20 |

- 새 배경에서 2,000 스텝 이어서 학습한 뒤 저장된 체크포인트(244,000)는 새 배경 0 / 20, **예전 배경에서도 5 / 20** 이었다.
  이어서 학습한다고 기존 정책이 새 배경에 맞춰지지 않고 오히려 무너졌다
  (이어서 학습에 쓴 버퍼가 그 체크포인트 시점의 것이 아니라 런의 마지막 스냅샷이라는 점도 섞여 있다).
- 그래서 예전 체크포인트를 이어서 학습하지 않는다. 새 배경에서 시연을 다시 녹화해 새 실험으로 시작한다.

### UR5e — `ur5e_place_v1` 10,000 스텝 (기준 서버에 있는 유일한 UR5e 정책)

| | 예전 배경 | 새 배경 |
| --- | --- | --- |
| 가중치를 고정한 평가 20판 (`UR5ePlaceCube-v0`) | 0 / 20 | 0 / 20 |
| learner + actor 로 이어서 20판 (문서 절차) | — | 0 / 20 |

이 정책은 10,000 스텝만 학습했고, 학습하던 42판 동안 개입 없이 성공한 적이 없다(개입으로 1판). 0 % 는 배경과 무관하다.

### 같이 드러난 것 — 이어서 띄운 learner 는 actor 를 복원하지 않는다

위 표에 "문서 절차 그대로" 줄이 따로 있는 이유다. 배경과 무관하고 이번 작업으로 바뀐 것도 아니다 — lerobot v0.6.1 원본 동작이며,
이 저장소의 패치는 그 경로를 건드리지 않는다.

- `train.sh learner` 가 체크포인트를 찾아 `--resume=true` 로 띄우면 critic · 인코더 · 옵티마이저 · 스텝만 되살아난다.
  **행동을 내는 actor 머리(텐서 12개)와 그리퍼 critic(10개)은 초기값에서 다시 시작한다.**
  actor 프로세스는 `--policy.path` 로 받은 가중치를 첫 판에만 쓰고 둘째 판부터 learner 가 보낸 것으로 돈다.
- 원인: 재개 때 설정을 체크포인트 안의 것으로 통째로 바꾸는데(`learner.py` 의 `handle_resume_logic`) 그 설정의 `policy.pretrained_path` 가 비어 있어,
  뒤따르는 `make_policy` 가 정책을 처음부터 만든다. learner 로그에 `You are instantiating a policy from scratch` 가 찍힌다.
- 확인: 연속한 두 체크포인트의 actor 머리가 얼마나 닮았는지(상관계수) — 끊지 않은 학습 0.996, 이어서 띄운 직후 0.356.
  원본 런 `03_exp_b_assist` 의 연속 408쌍 가운데 0.9 아래는 4곳뿐이고 넷 다 재개한 지점(242,000 · 270,000 · 288,000 · 802,000)이다.
- `policy.pretrained_path` 를 `<런>/checkpoints/last/pretrained_model` 로 채워 띄우면 0.993 으로 이어진다.
  위 표의 "복원" 줄은 저장소 코드는 그대로 두고 실행할 때만 이 값을 채워 잰 것이다. 저장소에는 반영하지 않았다.

### 기록이 있는 곳

기준 서버의 `outputs/background_refactor/` (git 에 올라가지 않는다) — `eval/*.json` 평가 결과, `dashboard_*/` 실행별 지표 · 로그 · 대시보드 "지금 시뮬레이터" 화면 영상(mp4).
원본 런(`outputs/train/03_exp_b_assist`, `ur5e_place_v1`)은 건드리지 않고 복사본으로 돌렸다.
