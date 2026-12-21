# 상류 코드 패치

`third_party/` 의 lerobot·gym-hil 소스는 **저장소에 올리지 않는다.**
대신 고정 커밋을 clone 한 뒤 여기 패치를 순서대로 적용한다.
`scripts/server22/02_setup_project.sh` 가 자동으로 한다.

```
lerobot  v0.6.1   7e241bd630a3719a56157a497ce5d08f244784f1
gym-hil  0.1.14   f89b3e5556798c44ef95083d92b670afa89d110a
```

패치는 **번호 순서대로, 각 저장소 루트에서** `git apply` 한다.
`02_setup_project.sh` 는 이미 적용된 패치를 `--reverse --check` 로 알아내 건너뛰므로
여러 번 돌려도 안전하다. 뒤 패치가 같은 파일을 다시 고쳐 앞 패치가 혼자서는 역검사되지 않을 때
(gym-hil `0007` 이 `0002`·`0005` 위에, `0008` 이 `0006` 위에, `0009` 가 `0002`·`0006` 위에 얹힌다)는, **고정 커밋에 앞에서부터 k 개를 적용한
결과가 지금 파일과 같은 가장 긴 k** 를 찾아 그 k 개는 건너뛰고 나머지만 적용한다.
그래서 이미 설치된 곳(RunPod pod 등)에서 `git pull` 로 패치가 하나 늘어도 `02` 를 다시 돌리면 새 패치만 얹힌다
(2026-11-20 — 전에는 패치 전체 결과만 비교해, 패치가 늘면 "적용 실패" 로 멈췄다).

---

## lerobot — `000*.patch`

| 패치 | 파일 | 무엇을 |
| --- | --- | --- |
| `0001-buffer-uint8-image-scale` | `rl/buffer.py` | 시연 데이터 이미지가 0~255 로 들어와 온라인(0~1)과 스케일이 달랐다. 맞춘다 |
| `0002-learner-local-metrics-jsonl` | `rl/learner.py` | W&B 없이도 지표를 보려고 `logs/learner_metrics.jsonl` 로 남긴다. `SAVE_NOW`/`STOP_NOW` 트리거 파일 처리도 포함 |
| `0003-envs-configs-reset-joint-positions-type` | `envs/configs.py` | draccus 가 설정을 파싱할 때 나던 `TypeError` |
| `0004-gym-manipulator-close-env-and-fps` | `rl/gym_manipulator.py` | 종료 시 env 를 닫지 않던 것과 fps 처리 |
| `0005-actor-clean-shutdown` | `rl/actor.py` | Ctrl+C 때 정리 종료 |
| `0006-record-progress-output` | `rl/gym_manipulator.py` | 녹화 중 진행 표시가 한 줄도 안 나오던 문제(루트 로거가 WARNING 이라 `logging.basicConfig` 가 무효). 에피소드 시간 누적 버그도 함께 |

## gym-hil — `gym-hil/000*.patch`

| 패치 | 파일 | 무엇을 |
| --- | --- | --- |
| `0001-keyboard-listener-join-on-stop` | `wrappers/intervention_utils.py` | 헤드리스 X11(VNC/Xvfb)에서 종료 시 SIGSEGV. pynput 리스너 스레드를 `join` 하고 넘어간다. 미적용 시 3/19(16%), 적용 후 0/27 |
| `0002-panda-place-cube-env` | `__init__.py`, `envs/`, `wrappers/factory.py`, `wrappers/view_stream_wrapper.py`, `assets/place_cube_scene.xml` | **PandaPlaceCube 태스크 전체** (블록을 집어 바닥 목표 패드에 놓기) + 화면 스트림 래퍼(HUD·일시정지·경과시간) |
| `0003-keyboard-configurable-keymap` | `wrappers/intervention_utils.py` | 키 배치를 `configs/keymap.json`(또는 `GYM_HIL_KEYMAP`)으로 바꿀 수 있게. 그리퍼 키가 죽는 문제(X 에서 keyup 유실 시 "no-op" 고착)를 **마지막에 누른 쪽 우선**으로 수정한 것도 포함 |
| `0004-keyboard-config-passthrough` | `wrappers/hil_wrappers.py` | 키맵 설정을 래퍼까지 전달 |
| `0005-robot-neutral-arm-dof` | `mujoco_gym_env.py` | 팔 관절 수를 `range(1, 8)`(Panda 7축 고정) 대신 XML 이름 규약 `joint1..N` / `actuator1..N` 에서 자동 탐지. `_panda_dof_ids` → `_arm_dof_ids`. Panda 동작은 비트 단위로 동일(UR5e PRD Phase 1) |
| `0006-ur5e-assets` | `assets/ur5e.xml`, `assets/place_cube_scene_ur5e.xml` | **UR5e 로봇 자산** (신규 파일만). Menagerie UR5e 팔에 `panda.xml` 의 2F-85 그리퍼·손목 카메라 서브트리를 그대로 접붙이고, 액추에이터를 토크 `<motor>` 로. 장면은 `place_cube_scene.xml` 에서 include 한 줄만 다르다 |
| `0008-ur5e-wrist-camera-body` | `assets/ur5e.xml` | **UR5e 손목 카메라 몸체** — 보이지 않던 손목 카메라(`handcam_rgb` · `handcam_depth`) 자리에 RealSense D405 크기(42 × 42 × 23 mm) 상자. 렌즈 면이 카메라 위치에, 몸체는 그 뒤로만. 충돌 없음 · 질량 0 이라 **물리는 비트 단위로 같다**(고정 행동열 150스텝 상태 해시 일치). **정책 화면은 조금 바뀐다** — front 에 상자, 두 카메라 모두에 그림자(MuJoCo 는 geom 하나만 그림자를 끌 수 없다). 이 패치 전에 녹화한 UR5e 시연과 섞지 않는다 |
| `0007-ur5e-place-cube-env` | `envs/ur5e_place_gym_env.py`, `envs/__init__.py`, `__init__.py`, `wrappers/factory.py`, `mujoco_gym_env.py` | **UR5ePlaceCube 태스크** — `panda_place_gym_env.py` 의 복사본에서 home·작업 범위·장면만 UR5e 로. `UR5ePlaceCube{Base,Viewer,,Keyboard,KeyboardWindow,Gamepad}-v0` 등록. `FrankaGymEnv` 에 로봇별 opspace 게인 인자 `opspace_kwargs` 추가(UR5e 는 `nullspace_stiffness=0`; Panda 는 안 넘겨 기존과 동일) |
| `0009-light-gray-studio-background` | `assets/scene.xml`, `assets/arrange_boxes_scene.xml`, `assets/place_cube_scene.xml`, `assets/place_cube_scene_ur5e.xml` | **배경을 Light Gray Studio 로** — 파란 바둑판 바닥 · 파란 그라데이션 하늘을 무늬 없는 밝은 회색으로. 장면 XML 4개의 `<asset>` 블록(하늘 텍스처 · 바닥 재질)과 바닥 geom 이 가리키는 재질 이름만 바뀐다. 바닥 geom · 조명 · 카메라 · 로봇은 그대로라 **물리는 비트 단위로 같다**. **정책 화면은 통째로 바뀐다** — 이 패치 전에 만든 시연 · 체크포인트와 섞지 않는다. 자세한 것은 아래 [`0009` — 배경](#0009--배경-light-gray-studio) |

> `0003` 은 `0001` 위에 얹히도록 만들어져 있다. 순서를 지켜야 한다.

### 패치 밖의 파일 — UR5e 메시

`0006` 의 `ur5e.xml` 이 참조하는 메시(`assets/universal_robots_ur5e/assets/*.obj`, 20개 · 30 MB)는 패치에 넣지 않는다.
[MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie) `universal_robots_ur5e` 를
고정 커밋 `cda5236f98383f6fbaa4820c6b18dba892cd087f` (BSD-3-Clause) 에서 받는다 —
`scripts/server22/fetch_ur5e_assets.sh` 가 하고, `02_setup_project.sh` 가 패치 다음에 부른다.
상류 소스를 복사해 두지 않는 것과 같은 이유다.

### `0009` — 배경 (Light Gray Studio)

2026-12-21. 요구사항은 [`refactory/261221/background_refactor_prompt.md`](../../refactory/261221/background_refactor_prompt.md), 결과 보고는 같은 폴더의 [`background_refactor_prompt_result.md`](../../refactory/261221/background_refactor_prompt_result.md).
실제로 읽히는 MJCF 는 환경마다 장면 XML 하나 + 그 안의 `<include>` 하나다. 넷 다 같은 배경 블록을 갖고 있어 넷 다 고쳤다.

| 환경 | 장면 XML (고침) | include (그대로) |
| --- | --- | --- |
| `PandaPickCube*` | `assets/scene.xml` | `panda.xml` |
| `PandaArrangeBoxes*` | `assets/arrange_boxes_scene.xml` | `panda.xml` |
| `PandaPlaceCube*` | `assets/place_cube_scene.xml` | `panda.xml` |
| `UR5ePlaceCube*` | `assets/place_cube_scene_ur5e.xml` | `ur5e.xml` |

**바뀐 것 — 네 파일 모두 같다**

| | 전 | 후 |
| --- | --- | --- |
| 하늘 (`texture type="skybox"`) | `builtin="gradient"` `rgb1=".3 .5 .7"` `rgb2="0 0 0"` | `builtin="flat"` `rgb1=".75 .75 .75"` `rgb2=".75 .75 .75"` (위 · 옆 · 아래 같은 색) |
| 바닥 텍스처 (`texture name="grid"`) | `builtin="checker"` 512 × 512, `rgb1=".1 .2 .3"` `rgb2=".2 .3 .4"` | 없음 (삭제) |
| 바닥 재질 | `material name="grid"` — `texture="grid"` `texrepeat="2 2"` `texuniform="true"` `reflectance="0"` (specular · shininess 는 기본값 0.5) | `material name="floor_matte"` — `rgba=".15 .15 .15 1"` `emission="4.33"` `specular="0"` `shininess="0"` `reflectance="0"` |
| 바닥 geom | `material="grid"` | `material="floor_matte"` (이름 · 종류 · 크기 등 나머지 속성은 그대로) |

**왜 `rgba` 0.15 에 `emission` 4.33 인가.** MuJoCo 에서 화면에 찍히는 바닥 밝기는 `rgba × (emission + 헤드라이트 ambient 0.5 + 조명 diffuse)` 다.
바닥을 그냥 밝은 회색(`rgba` 0.8)으로만 두면, 기존 조명 두 개(diffuse 1.0 · 0.8)가 닿는 곳은 하얗게 날아가 그림자가 사라지고 조명 밖은 어두운 회색이 된다.
그래서 조명에 반응하는 몫(`rgba`)을 0.15 로 작게 잡고, 나머지 밝기를 `emission` 으로 채웠다 — 조명 · 헤드라이트 · 카메라를 하나도 건드리지 않고
① 조명 밖 먼 바닥이 `0.15 × (4.33 + 0.5 + 0.17) = 0.75` 로 하늘색과 같아져 지평선이 보이지 않고 ② 조명 받은 곳도 0.98 을 넘지 않아(포화 0%) 그림자가 남는다.
밝기를 바꾸려면: 하늘색을 `S`, 반응 몫을 `r` 이라 할 때 `emission = S / r − 0.67`. `r` 을 키우면 그림자가 진해지고 조명 받은 곳이 더 밝아진다(`S + 1.5 r` 이 1 을 넘으면 하얗게 날아간다 — 지금은 0.75 + 0.225).

**그대로인 것**

- 바닥 geom: 이름 `floor` · `type="plane"` · `size="3 3 0.01"` · 마찰 `1 0.005 0.0001` · `contype` / `conaffinity` 1 / 1 · `condim` 3 · `solref` / `solimp` 기본값. 지우지도 옮기지도 않았다
- 조명 2개(`<light>`)와 헤드라이트(`<visual><headlight>`) · `<global>` · `<quality>`, 그림자 설정
- 카메라 3대: `front`(pos · quat · fovy 45) · `handcam_rgb`(fovy 42.5) · `handcam_depth`(fovy 62)
- 로봇 XML(`panda.xml` · `ur5e.xml`) · 블록 · **목표 패드**(`goal` · `goal_ring` 의 크기 · 색 · 투명도) · `<option>`(timestep 등) · 센서
- 파이썬 코드 전부 (환경 · 제어 · 래퍼 · 학습)

**확인한 것** — 2026-12-21, 기준 서버(A100 · NVIDIA EGL 620.70.10 · MuJoCo 3.8.1). 변경 전 = 고정 커밋 + `0001`~`0008`.

| 무엇을 | 결과 |
| --- | --- |
| 컴파일된 `mjModel` 의 숫자 필드 676개 대조 (장면 4개) | 달라진 것은 렌더 전용 17개(`mat_*` · `tex_*` · `ntex` …)와 이름표 · 식별자 13개(`names` · `name_*adr` · `signature` …)뿐. **그 밖 0개** — geom · 질량 · 관성 · 관절 · 구동기 · 카메라 · 조명 · `opt` · `vis` 모두 같다 |
| 같은 제어 입력으로 `mj_step` 2,000번 (장면 4개, 바닥 접촉 포함) | `qpos` · `qvel` · `sensordata` · 접촉 수 **비트 일치** |
| gym 환경 4개, `reset(seed=0)` + 고정 행동열 150스텝 (pick · arrange 는 100스텝에서 끝난다) | `qpos` · `qvel` · 보상 · `agent_pos` **비트 일치** |
| 오프스크린 RGB (정책 입력 128 × 128 과 640 × 480, `front` · `handcam_rgb` · 자유 시점) | 하늘 191 = 먼 바닥 191 (0~255) 이라 지평선 없음 · 바닥 포화(255) 0% · 그림자 있음(손목 카메라 기준 조명 받은 바닥 237~250, 그림자 진 바닥 208~213) |
| 뷰어 창 (`mujoco.viewer.launch_passive` = `PassiveViewerWrapper`, Xvfb 위) | 오프스크린과 같은 모습. 같은 프로세스에서 EGL 오프스크린 렌더도 정상 |
| 목표 패드가 보이는가 (정책 입력 128 × 128) | 픽셀 수 그대로(front 82 · wrist 2,665). 패드 색 RGB (26, 201, 71) → (33, 208, 78). 주변 바닥과의 색차 ΔE 는 front 105 → 85, wrist 99 → 71 — 줄었지만 여전히 크다(2.3 이 겨우 구별되는 정도). 블록은 87 → 79 |

전후 화면(같은 카메라 · 같은 상태): [Panda place](../img/background-refactor/offscreen_panda_place_low.png) ·
[UR5e place](../img/background-refactor/offscreen_ur5e_place_reset.png) ·
[Panda pick](../img/background-refactor/offscreen_panda_pick_reset.png) ·
[Panda arrange](../img/background-refactor/offscreen_panda_arrange_reset.png) ·
뷰어 창 [Panda](../img/background-refactor/viewer_panda_place_reset_free.png) · [UR5e](../img/background-refactor/viewer_ur5e_place_low_front.png)

![Panda place — 변경 전(위) · 후(아래)](../img/background-refactor/offscreen_panda_place_low.png)

**⚠ 정책 화면이 통째로 바뀐다 — 이 패치 전에 만든 시연 · 체크포인트**

물리는 같지만 카메라 화면은 거의 모든 픽셀이 달라졌다(정책 입력 128 × 128 의 평균 |Δ픽셀| 105~120 / 255).

| 이 패치 전에 만든 것 | 새 배경에서 |
| --- | --- |
| 시연 — 저장소의 `data/panda_place_cube_demo`(43판), 기준 서버의 `data/ur5e_place_cube_demo`(29판) | 영상이 예전 배경이다. 새 배경에서 나오는 온라인 데이터와 **섞지 않는다** — 새 배경에서 다시 녹화한다(`0008` 때와 같은 원칙) |
| 체크포인트 — `outputs/releases/03_exp_b_assist_step242000`, `outputs/train/*` | **새 배경에서는 쓰지 못한다.** 샘플 정책(242,000 스텝)을 2026-12-21 에 쟀다. 물리가 같으므로 차이는 전부 화면에서 온다.<br>① 가중치를 고정한 평가(`scripts/eval_policy.py`, seed 1000~1019, 20판): **예전 배경 20/20 · 성공까지 중앙값 16스텝 → 새 배경 17/20 · 15/20(두 번) · 중앙값 53~54스텝**, 실패는 전부 799스텝 시간 초과. actor 가 쓰는 환경(`PandaPlaceCubeKeyboard-v0`)으로도 20/20 → 15/20.<br>② learner + actor 로 이어서 띄운 20판(학습이 계속 돈다 · 개입 없음): **예전 배경 20/20 → 새 배경 1/20**. learner 가 정책 가중치까지 복원하게 해서 잰 값이고, 문서 절차 그대로면 새 배경 0/20 이다(아래 주).<br>③ 새 배경에서 2,000 스텝 이어서 학습한 체크포인트는 새 배경 0/20, 예전 배경에서도 5/20 으로 무너졌다.<br>그래서 예전 체크포인트를 이어서 학습하지 않는다. 새 배경에서 시연을 다시 녹화해 새 실험으로 시작한다 |
| 설정의 `dataset_stats` | 고칠 것 없다. 이미지 정규화는 시연에서 계산한 값이 아니라 ImageNet 고정값(mean 0.485 · 0.456 · 0.406)이다. 상태 · 행동 통계는 물리가 같아 그대로 맞다(시연을 다시 녹화하면 평소대로 `update_dataset_stats.py` 를 다시 돌린다) |

주 — ②에서 "정책 가중치까지 복원"을 따로 적은 이유: `train.sh learner` 가 체크포인트에서 이어서 띄우면 lerobot v0.6.1 은 critic · 인코더 · 옵티마이저 · 스텝만 되살리고, 행동을 내는 actor 머리와 그리퍼 critic 은 초기값에서 다시 시작한다(재개 때 쓰는 체크포인트 안 설정의 `policy.pretrained_path` 가 비어 있어 `make_policy` 가 정책을 처음부터 만든다). 배경과 무관한 원본 동작이고 이 패치로 바뀐 것이 아니다. 연속한 두 체크포인트의 actor 머리 상관계수는 끊지 않은 학습 0.996, 이어서 띄운 직후 0.356 이고, 원본 런 `03_exp_b_assist` 에서 0.9 아래로 떨어진 4곳은 모두 재개한 지점이다. ②의 숫자는 이 영향을 빼려고 저장소 코드는 그대로 둔 채 실행할 때만 그 값을 채워 잰 것이다. 측정 전체는 [`refactory/261221/background_refactor_prompt_result.md`](../../refactory/261221/background_refactor_prompt_result.md) 의 "추가 확인".

**예전 배경으로 되돌리려면** — 이 패치만 거꾸로 적용한다(다시 얹을 때는 `-R` 을 뺀다):

```bash
git -C third_party/gym-hil apply -R "$PWD/docs/patches/gym-hil/0009-light-gray-studio-background.patch"
```

패치 파일이 폴더에 남아 있으면 `02_setup_project.sh` 가 다시 얹는다. 예전 배경으로 계속 쓰려면 이 패치가 없는 커밋(브랜치)에서 설치한다.

---

## 재현 점검 — 패치가 실제 코드를 만들어 내는가

**새 머신에서 설치한 뒤, 또는 패치를 고친 뒤에는 반드시 이걸 돌린다.**
고정 커밋을 깨끗이 clone 해 패치를 적용하고, 지금 쓰고 있는 코드와 바이트 단위로 대조한다.

```bash
cd "$HIL_ROOT"           # 또는 프로젝트 루트
T=$(mktemp -d)
for R in lerobot gym-hil; do
  BASE=$(git -C third_party/$R rev-parse HEAD)
  git clone -q --shared --no-checkout third_party/$R "$T/$R"
  git -C "$T/$R" checkout -q "$BASE"
  PD="$PWD/docs/patches"; [ "$R" = gym-hil ] && PD="$PD/gym-hil"
  echo "=== $R (${BASE:0:8}) ==="
  for p in "$PD"/0*.patch; do
    [ -f "$p" ] || continue
    printf '  %-50s ' "$(basename "$p")"
    git -C "$T/$R" apply "$p" && echo OK || echo "<<< 실패"
  done
done
# UR5e 메시는 패치가 아니라 Menagerie 고정 커밋에서 받는다(위 '패치 밖의 파일'). 깨끗한 쪽에도 받아 둔다.
bash scripts/server22/fetch_ur5e_assets.sh "$T/gym-hil/gym_hil/assets/universal_robots_ur5e"
echo "--- 대조 ---"
diff -rq "$T/lerobot/src/lerobot" third_party/lerobot/src/lerobot | grep -v __pycache__
diff -rq "$T/gym-hil/gym_hil"     third_party/gym-hil/gym_hil     | grep -v __pycache__
echo "위에 아무것도 안 나오면 완전 일치."
rm -rf "$T"
```

마지막 확인: **2026-12-21, lerobot 6개 / gym-hil 9개 모두 적용 OK + UR5e 메시, 차이 0건.** (gym-hil `0009` 추가 후. 메시는 Menagerie 고정 커밋에서 새로 받아 대조)
그 전: 2026-11-20, lerobot 6개 / gym-hil 8개 (gym-hil `0008` 추가 후) · 2026-10-23, lerobot 6개 / gym-hil 7개 (UR5e PRD Phase 3 후)

---

## 패치를 다시 뜨는 방법

`third_party/` 안의 코드를 고쳤다면 패치를 반드시 다시 떠야 한다.
안 그러면 clone 한 사람은 **다른 코드**를 받는다. (실제로 이 일이 있었다 — `0002` 의
`view_stream_wrapper.py` 가 HUD 작업 이전 버전으로 남아 있었고, `0003` 은 `0001` 을
건너뛴 기준으로 만들어져 충돌했다.)

한 저장소의 전체 변경을 한 패치로:

```bash
git -C third_party/gym-hil diff > docs/patches/gym-hil/00XX-이름.patch
```

파일을 나눠 여러 패치로 유지하려면, 고정 커밋에서 시작해 앞 패치를 적용한 상태를 만들고
해당 파일만 현재 코드로 덮은 뒤 `git diff --cached` 를 뜬다.
뜨고 나면 **위의 재현 점검을 반드시 다시 돌린다.**
