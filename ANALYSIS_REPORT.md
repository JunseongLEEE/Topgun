# 2026 AI Pilot Top Gun Challenge - 프로젝트 분석 보고서

> 작성일: 2026-05-22
> 대회: SW중심대학 AI Pilot Top Gun Challenge (288팀 참가)
> 기술 파트너: REALTIMEVISUAL
> 후원: 과기정통부, KASA, 방위사업청, 대한민국 공군, 대한항공, KAI, 한화시스템, 현대로템, LIG D&A

---

## 1. 대회 개요

### 1.1 대회 목표
- REALTIMEVISUAL이 제공하는 AI 전투기 개발 환경을 통해 **1:1 근접 공중전(DogFight) AI**를 개발
- DARPA AlphaDogFight 프로젝트의 교전방식을 채용하되, **난이도를 낮춘 방식**으로 진행
- 기총(기관총)만 사용하는 **초근접 교전** (미사일 없음)

### 1.2 대회 일정
| 단계 | 내용 | 시기 |
|------|------|------|
| 컷오프 | 운영팀이 지정한 기체를 이기는 팀만 예선 진출 | TBD |
| 예선 | 스위스 리그, 단판, 최소 3회 이상 교전 → 상위 8팀 + 와일드카드 4팀 | 8월 말 |
| 본선 조별 | 12팀 → 4개 조(3팀씩), 3판 2선승 풀리그 → 조별 상위 2팀 진출 | 9월 중순 |
| 본선 | 8강 토너먼트, 5판 3선승제 | 9월 중순 |

### 1.3 수상 체계
| 명칭 | 상금(만원) | 대상 |
|------|-----------|------|
| 대상 | 1,000 | 우승팀 |
| 최우수상 | 500 | 준우승팀 |
| 우수상 | 200 | 3,4위팀 |
| 학술상 | 200 | 학술 발표 최우수 팀 |
| 장려상 | 100 | 8강 진출팀 |
| 본선진출상 | 50 | 본선 진출팀 |

---

## 2. 교전 규칙 상세 분석

### 2.1 기본 규칙
- **Perfect State Information**: 센서 오차/지연/노이즈 없이 적의 실시간 위치, 자세, 속도를 그대로 제공
- **Frame Rate**: 60Hz (DeltaTime = 0.016666초)로 진행
- **교전 시간**: 200초 내에 상대에게 더 많은 데미지를 입히거나 격추 시 승리
- **최저 고도**: 1,000ft (약 300m) 이하 도달 시 추락 처리
- **응답 시간 제한**: 0.1667초 초과 시 패널티 적용

### 2.2 데미지 모델 (3-Phase 시스템)
교전 경과 시간에 따라 공격 성공 판정이 확대됨:

| Phase | 시간(초) | LOS 각도 | 사거리 | 데미지 계수 |
|-------|---------|---------|-------|-----------|
| Phase 1 | 0~100 | < 1도 | 500~3000ft | 1.0 |
| Phase 2 | 100~150 | < 2도 | 500~3500ft | 0.3 |
| Phase 3 | 150~200 | < 3도 | 500~4000ft | 0.1 |

**데미지 공식:**
- Phase 1: `Damage = 1.0 × (3000 - r) / 2500` (500 ≤ r ≤ 3000 ft, |θ| < 1°)
- Phase 2: `Damage = 0.3 × (3500 - r) / 3000` (500 ≤ r ≤ 3500 ft, |θ| < 2°)
- Phase 3: `Damage = 0.1 × (4000 - r) / 3500` (500 ≤ r ≤ 4000 ft, |θ| < 3°)
- **우선순위**: Phase 1 > Phase 2 > Phase 3 (내부 Phase가 외부 Phase를 덮어씀)

**핵심 인사이트**: Phase 1에서 정밀하게 적기 꼬리를 잡는 것이 가장 효율적. Phase 2, 3은 데미지 콘 부피가 크지만(6.36배, 21.37배) 계수가 낮음.

### 2.3 교전 시나리오
- **예선**: 단판, AlphaDogFight 방식 (2000~3000ft 거리에서 시작)
- **본선 1~3라운드**: 동일 AlphaDogFight 방식
- **본선 4라운드+**: 10,000ft 이상 거리에서 서로 마주본 상태로 정면 교전 (서든데스)

---

## 3. 시스템 아키텍처

### 3.1 AI 입출력 인터페이스

```
[교전 서버] ──(60Hz)──> [접속 클라이언트] ──> [AI 모델]
    │                                            │
    │   전장정보:                                  │   조종명령:
    │   Plane1: Location(X,Y,Z)                  │   Roll CMD   [-1, 1]
    │           Rotation(Roll,Pitch,Yaw)          │   Pitch CMD  [-1, 1]
    │           Velocity(u,v,w)                   │   Yaw CMD    [-1, 1]
    │   Plane2: (동일 구조)                        │   Throttle   [0, 1]
    │                                             │
    └─────────────<──────────────────────────<────┘
```

### 3.2 핵심 데이터 구조

**입력 (PlaneData - 매 프레임 수신):**
```cpp
struct LPlaneData {
    float LocationX, LocationY, LocationZ;  // 위치 (LLA 좌표)
    float Roll, Pitch, Yaw;                 // 자세 (도)
    float Speed;                            // 속도 (m/s)
    int   Team;                             // 피아 식별
    float Resv0;                            // ID
    float Resv1;                            // HP (체력)
    float Resv2;                            // 유인기/무인기 구분
};
```

**출력 (ControlValue - 매 프레임 전송):**
```cpp
struct ControlValue {
    float RollCMD;     // 롤 명령 [-1, 1]
    float PitchCMD;    // 피치 명령 [-1, 1]
    float RudderCMD;   // 러더(요) 명령 [-1, 1]
    float Throttle;    // 스로틀 [0, 1]
};
```

### 3.3 제공되는 개발 도구

| 도구 | 역할 | 언어 | 결과물 |
|------|------|------|--------|
| **BehaviorTree 개발환경** (AIP_DCS) | 규칙 기반 AI 개발 | C++, XML | DLL + XML |
| **학습환경** (DogFightEnv) | RL 학습 & 테스트 | Python | Checkpoint |
| **교전 뷰어** (Windows_Low) | 시각화 | Unreal Engine | - |
| **교전 서버** | 대회용 시뮬레이터 | - | - |

---

## 4. 강화학습(RL) 환경 상세 분석

### 4.1 환경 구조 (Gymnasium 기반)

```python
# DogFightEnv(gym.Env) - 핵심 학습 환경
Action Space:  Box([-1, -1, -1, 0], [1, 1, 1, 1])  # roll, pitch, rudder, throttle
Obs Space:     다양한 모드 지원 (classic12 / relative14 / tactical16 / custom)
```

### 4.2 관측 공간 (Observation Space)

**tactical16 (권장, 16차원):**
```
[ownship_roll, ownship_pitch, ownship_yaw, ownship_speed, ownship_alt, ownship_health,
 delta_n, delta_e, delta_d,
 ATA, AA, AZ, EL,
 target_health, in_wez, pursuit_score]
```
- 모든 값 [-1, 1]로 정규화됨
- ATA (Antenna Train Angle): 내 기수에서 적기까지의 각도
- AA (Aspect Angle): 적기 기수에서 나까지의 각도
- WEZ (Weapon Engagement Zone) 플래그: 무장 사용 가능 영역 내 여부

**relative14 (14차원):**
```
[delta_n, delta_e, delta_d,
 ownship_roll, ownship_pitch, ownship_yaw,
 target_roll, target_pitch, target_yaw,
 distance, ATA, AA, AZ, EL]
```

**classic12 (12차원):**
```
[ownship_NED(3), target_NED(3), ownship_RPY_norm(3), target_RPY_norm(3)]
```

### 4.3 보상 함수 (Reward Function)

```
R_total = R_survival + R_step + R_pursuit + R_damage + R_safety + R_terminal
```

| 보상 요소 | 설명 | 기본값 |
|----------|------|--------|
| R_step | 매 스텝 페널티 (효율성 유도) | -0.01 |
| R_pursuit | 추적 셰이핑 (ATA×거리 기반 연속 보상) | scale 0.3 |
| R_damage | 데미지 차이 (적 데미지 - 내 데미지) | scale 20.0 |
| R_safety | 저고도 페널티 (600m 이하) | -0.1 |
| R_terminal (승리) | 적기 격추 | +100 |
| R_terminal (패배) | 내 기체 격추 | -100 |
| R_terminal (무승부) | 시간 초과 | -30 |

### 4.4 종료 조건
- **Terminated**: 고도 < 300m, HP ≤ 0, 연료 소진, FDM 실패
- **Truncated**: 시뮬 시간 > 300초, 스텝 수 > 18,000

### 4.5 DLL 통신 구조 (JSBSim)

```python
# JSBSimWrapper.py - ctypes를 통한 C++ DLL 호출
JSBSim.CreateBattleSpace() → battle_space_id
JSBSim.Init(spaceID, fighterType, forceSide, delta) → fighterID
JSBSim.RunFighter(spaceID, fighterID, ..., stick_X, stick_Y, throttle1, throttle2, rudder, ...)
JSBSim.GetData(spaceID, fighterID, fdm_ptr)
```

**FDM 상태 벡터**: 51개 요소 (위치 NED, 자세 RPY, 속도 uvw, 각속도 pqr, 가속도, AOA, AOS, Mach, 엔진, 연료 등)

### 4.6 Step Ratio
- `step_ratio = 6`: RL 1 action당 JSBSim 6 프레임 실행
- 즉, RL은 10Hz로 의사결정, 물리엔진은 60Hz로 업데이트

---

## 5. AI 모델 접근 방식

### 5.1 Rule-Based (Behavior Tree)

```
상대 비행기 정보 → [Behavior Tree] → VirtualPoint(X,Y,Z) + Throttle
                                          ↓
                         [JSBSIM Controller] → Roll, Pitch, Yaw CMD
                                          ↓
                              [JSBSIM 동역학] → 비행기 상태 업데이트
```

- **장점**: 성능 저점이 높음, 빠르게 성능 도달, 개발 난이도 낮음
- **단점**: 고점이 상대적으로 낮음, 도메인 지식(공중전 전술) 필요
- 제공된 JSBSIM Controller는 **성능 열화 버전** → 수정 필요

### 5.2 Reinforcement Learning

```
상대 비행기 정보 → [AI (Neural Net)] → Roll, Pitch, Yaw, Throttle CMD
     내 정보           ↓                          ↓
                  [JSBSIM 동역학] → 비행기 상태 업데이트
```

- **장점**: 고점이 높음, 도메인 지식 부족해도 가능 (like Heron)
- **단점**: Rule-base가 스파링 상대로 필요할 수 있음, 시간 많이 필요, 고성능 PC 필요

### 5.3 Advanced (Hybrid) - 권장

대회에서 **명시적으로 2트랙 동시 개발을 권장**:
- BT(전술 판단) + RL(전투기 조종)
- BT(전술 판단) + RL(전술 판단) + JSBSIM Controller
- RL(전술 판단) + JSBSIM Controller
- BT(전술 판단) + RL(Throttle 관리)
- 등 다양한 조합 가능

**"무슨 수를 써서라도 접속기에 붙이기만 하면 됩니다"** - 대회 운영진

### 5.4 제공되는 RL 학습 템플릿

| 템플릿 | 알고리즘 | 네트워크 |
|--------|---------|---------|
| student_sac_mlp.yaml | SAC | MLP [256, 256] |
| student_sac_lstm.yaml | SAC | LSTM (hidden 64, seq 8) |
| student_ppo_mlp.yaml | PPO | MLP |
| student_ppo_lstm.yaml | PPO | LSTM |
| student_mixed_initial_sac_*.yaml | SAC | 커리큘럼 학습 |

---

## 6. 환경 세팅 가이드

### 6.1 필요 소프트웨어 (Windows 기준 - 공식 지원)

| 소프트웨어 | 용도 |
|----------|------|
| **Windows 10/11 (x64)** | 필수 OS (DLL이 Windows 전용) |
| **Visual Studio 2022** | C++ DLL 빌드 (MSVC v143 필요) |
| **Anaconda 3** | Python 환경 관리 |
| **Python 3.11** | 학습환경 런타임 |
| **VS Code** | 코드 편집기 |

### 6.2 Python 환경 설정
```bash
conda create -n aip python=3.11
conda activate aip
cd [프로젝트경로]/DogFightEnv/Release
python -m pip install -r requirements.txt
# 설치 확인
python -c "import JSBSimWrapper; print('ok')"
```

### 6.3 requirements.txt
```
cloudpickle==3.1.1
filelock==3.18.0
gymnasium>=1.0,<2.0
numpy==2.2.6
pymap3d==3.1.0
ray[rllib]==2.54.0
torch>=2.3,<3.0
PyYAML>=6.0,<7.0
```

### 6.4 RL 학습 실행
```bash
# YAML 기반 실험 실행
python scripts/run_experiment.py experiments/student_sac_mlp.yaml --dry-run  # 검증
python scripts/run_experiment.py experiments/student_sac_mlp.yaml            # 실제 학습

# 직접 실행
python train_rllib.py \
  --algorithm sac \
  --iterations 50 \
  --observation-mode tactical16 \
  --target-mode behavior_tree \
  --target-behavior-dll AIP_BASE_target.dll
```

### 6.5 교전 테스트 (교전 서버 연동)
```bash
# BT 기반
python run_unreal_inference.py --mode bt --team-name [팀이름] --server-ip [서버IP] --server-port 9999

# RL 기반
python run_unreal_inference.py --mode rl --bundle-dir artifacts/models/team01/sac_mlp_v1 --team-name [팀이름] --server-ip [서버IP] --server-port 9999
```

---

## 7. GPU / 서버 요구사항 분석

### 7.1 GPU 필요성

| 용도 | GPU 필요 여부 | 설명 |
|------|------------|------|
| BehaviorTree 개발 | 불필요 | CPU만으로 충분 (C++ DLL 빌드 + XML 편집) |
| RL 학습 (SAC/PPO MLP) | **권장** | PyTorch GPU 가속, 없으면 매우 느림 |
| RL 학습 (LSTM) | **강력 권장** | 시퀀스 처리로 연산량 증가 |
| 교전 뷰어 | 필요 | Unreal Engine 기반 렌더링 |
| 교전 서버 접속 (추론) | 선택적 | CPU로도 60Hz 추론 가능하나 GPU가 안정적 |

### 7.2 권장 하드웨어
- **CPU**: 8코어 이상 (Ray 워커 병렬 실행용)
- **GPU**: NVIDIA RTX 3060 이상 (CUDA 지원, VRAM 8GB+)
- **RAM**: 16GB 이상
- **Storage**: SSD 50GB+ (체크포인트, 로그 저장)

### 7.3 서버/클라우드 고려사항
- RL 학습은 **장시간(수일~수주)** 소요될 수 있음
- Ray RLlib의 `num_env_runners` 설정으로 **멀티 워커 병렬 학습** 가능
- 학교 GPU 서버나 클라우드(AWS, GCP) 활용 권장
- **단, DogFightEnv의 JSBSimAIPLib.dll은 Windows 전용** → 학습 서버도 Windows 필수

---

## 8. 맥북(macOS) 환경에서의 개발 전략

### 8.1 핵심 문제

**이 프로젝트는 Windows 전용입니다.** 다음 핵심 파일들이 모두 Windows DLL:
- `JSBSimAIPLib.dll` - 비행 역학 시뮬레이션 엔진
- `AIP_BASE.dll` / `AIP_BASE_target.dll` - Behavior Tree AI DLL
- `AIP_DCS.dll` - BT 개발 결과물

macOS에서는 이 DLL들을 직접 실행할 수 없으므로, **반드시 Windows 환경이 필요**합니다.

### 8.2 맥북에서 프로젝트 진행하는 방법

#### 방법 1: Windows 가상머신 (Parallels / UTM) - 가장 현실적

**Apple Silicon (M1/M2/M3/M4) 맥북:**
```
Parallels Desktop (유료, 가장 안정적)
  └── Windows 11 ARM → x86/x64 에뮬레이션으로 DLL 실행
      ├── Visual Studio 2022 → BT DLL 빌드
      ├── Anaconda + Python 3.11 → RL 학습
      └── DogFightEnv 전체 실행
```

- **Parallels Desktop**: ARM Windows에서 x64 에뮬레이션 지원, 성능 양호
- **UTM (무료)**: QEMU 기반, 무료지만 성능이 다소 떨어짐
- **주의**: GPU 패스스루가 제한적 → RL 학습은 CPU로만 가능할 수 있음

**Intel 맥북:**
```
Parallels / VMware Fusion / Boot Camp
  └── Windows 10/11 x64 → 네이티브 DLL 실행 가능
      └── GPU 패스스루 가능 (Boot Camp 시)
```
- Boot Camp가 가장 좋은 성능이나, macOS와 동시 사용 불가

#### 방법 2: 원격 Windows 서버 접속 - RL 학습에 최적

```
맥북 (코드 편집, 분석, 설계)
  │
  ├── SSH/RDP ──> 학교 GPU 서버 (Windows)
  │                 └── RL 학습 실행 (PyTorch + Ray)
  │
  └── SSH/RDP ──> 팀원 Windows PC
                    └── BT 빌드 + 교전 테스트
```

- 맥북에서 코드를 작성하고 Git으로 동기화 → Windows 서버에서 실행
- VS Code Remote SSH 확장 활용
- **Ray Dashboard**를 원격으로 모니터링 가능

#### 방법 3: Windows PC 별도 확보 (가장 확실)

- 팀원 중 Windows PC 보유자가 빌드/테스트 담당
- 맥북 사용자는 알고리즘 설계, 코드 작성, 분석 담당
- 대회 당일 교전 서버 접속도 Windows PC 필수

#### 방법 4: 하이브리드 전략 (권장)

```
┌──────────────────────────────────────────────────────────┐
│ 맥북에서 할 수 있는 것                                      │
├──────────────────────────────────────────────────────────┤
│ - Python 코드 작성/디버깅 (순수 로직 부분)                    │
│ - 보상함수, 관측공간 설계 (student/my_reward.py 등)          │
│ - 신경망 아키텍처 설계 (PyTorch 모델)                        │
│ - 전술 알고리즘 설계 및 시뮬레이션 분석                       │
│ - YAML 실험 설정 파일 편집                                  │
│ - 학습 로그/텐서보드 분석                                    │
│ - Git 버전 관리                                            │
│ - 문서 작성, 학술 발표 준비                                  │
├──────────────────────────────────────────────────────────┤
│ Windows에서만 가능한 것                                     │
├──────────────────────────────────────────────────────────┤
│ - DogFightEnv 실행 (JSBSimAIPLib.dll 의존)                 │
│ - BehaviorTree DLL 빌드 (Visual Studio MSVC v143)         │
│ - RL 학습 실행 (train_rllib.py)                            │
│ - 교전 서버 접속 테스트 (run_unreal_inference.py)            │
│ - 교전 뷰어 실행 (Unreal Engine)                           │
│ - 대회 당일 실전 접속                                       │
└──────────────────────────────────────────────────────────┘
```

### 8.3 맥북 개발 환경 세팅 (코드 작성 용도)

```bash
# 1. Python 환경 (DLL 실행은 안 되지만 코드 편집/린트/타입체크용)
conda create -n aip python=3.11
conda activate aip
pip install gymnasium numpy pymap3d pyyaml torch ray[rllib]

# 2. Git 설정 (Windows 팀원과 코드 공유)
cd "/Users/ijunseong/Desktop/2026-1/Topgun AI"
git init
echo "*.dll\n*.exe\n*.pdb\n__pycache__/\n*.pyc\nartifacts/\n.vs/" > .gitignore

# 3. VS Code 확장 추천
# - Python (ms-python.python)
# - Remote - SSH (ms-vscode-remote.remote-ssh)
# - C/C++ (ms-vscode.cpptools)
# - XML Tools (dotjoshjohnson.xml)
```

---

## 9. RL 학습 전략 분석: EXE/DLL과의 소통 가능성

### 9.1 핵심 답변: DLL과 유기적 소통이 가능한가?

**Yes. 완전히 가능합니다.** 제공된 환경이 이를 위해 설계되었습니다.

#### Python ↔ C++ DLL 통신 구조:
```
Python (RL Agent)
  │
  ├── ctypes ──> JSBSimAIPLib.dll (비행 역학)
  │                RunFighter(stick_X, stick_Y, throttle, rudder)
  │                GetData() → 51-element state vector
  │
  ├── ctypes ──> AIP_BASE.dll (BehaviorTree AI)
  │                CreateBehaviorTree(OwnerID, ForceID)
  │                Step(MyData, Others) → ControlValue(Roll, Pitch, Yaw, Throttle)
  │
  └── DogFightEnv (Gymnasium wrapper)
        step(action) → obs, reward, terminated, truncated, info
```

### 9.2 조종 입력 정리

**AI가 제어할 수 있는 키(커맨드)는 정확히 4개:**

| 커맨드 | 범위 | 설명 |
|--------|------|------|
| **Roll CMD** | [-1, 1] | 좌우 롤 (에일러론) |
| **Pitch CMD** | [-1, 1] | 상하 피치 (엘리베이터) |
| **Rudder CMD** | [-1, 1] | 좌우 요 (러더) |
| **Throttle** | [0, 1] | 엔진 출력 |

- 키보드 입력이 아닌 **연속 값(continuous)** 조종
- 미사일, 플레어 등 무기 시스템은 이번 대회에서 사용하지 않음 (기총만 사용, 자동 판정)

### 9.3 모방학습 (Imitation Learning) 가능성

**가능합니다.** 다음과 같은 방식으로 데이터 수집 가능:

1. **BT AI의 행동 로깅**: 제공된 BehaviorTree AI가 교전하는 동안 `(state, action)` 쌍을 저장
   ```python
   # DogFightEnv에서 BT vs BT 교전 실행 → 양쪽 state/action 로깅
   ownship_state = env.get_ownship_state()  # 51-element
   action = bt_ai.Step(my_data, others)      # ControlValue
   ```
2. **DAgger/BC**: 수집된 데이터로 Behavior Cloning → 이후 PPO/SAC로 Fine-tuning
3. **Self-Play**: 학습된 정책끼리 대전하며 개선

### 9.4 PPO 학습 파이프라인

```yaml
# experiments/student_ppo_mlp.yaml 기반
algo:
  name: ppo
  framework: torch
  lr: 3.0e-4
  gamma: 0.99
  train_batch_size: 4096
  sgd_minibatch_size: 256
  num_sgd_iter: 10
  clip_param: 0.2
  mlp:
    enabled: true
    fcnet_hiddens: [256, 256]
    fcnet_activation: relu
```

### 9.5 학습 시 타겟(상대) 모드

| target_mode | 설명 | 난이도 |
|-------------|------|--------|
| `fixed` | 정지 상태 | 매우 쉬움 (초기 디버깅용) |
| `loiter` | 일정 패턴 선회 | 쉬움 |
| `autopilot` | 자동조종 직진 | 중간 |
| `behavior_tree` | 제공된 BT AI | 어려움 (실전 스파링) |

**권장 커리큘럼**: fixed → loiter → behavior_tree 순으로 난이도 증가

---

## 10. 프로젝트 킥오프 로드맵 제안

### Phase 1: 환경 구축 (1주차)
- [ ] Windows PC/VM 확보 및 개발환경 설치
- [ ] Anaconda + Python 3.11 + requirements.txt 설치
- [ ] Visual Studio 2022 + MSVC v143 설치
- [ ] DogFightEnv 실행 확인 (`python -c "import JSBSimWrapper; print('ok')"`)
- [ ] 제공된 BT AI로 교전 테스트 실행
- [ ] Discord 채널 가입 (https://discord.gg/RagK27Av - 7일 내 만료)

### Phase 2: 기초 이해 (1~2주차)
- [ ] 제공된 Rule.xml 분석 및 BT 노드 이해
- [ ] DogFightEnv로 기본 RL 학습 실행 (student_sac_mlp.yaml)
- [ ] 관측 공간, 보상 함수, 종료 조건 이해
- [ ] 교전 뷰어로 BT AI vs BT AI 교전 시각적 관찰

### Phase 3: 2트랙 개발 시작 (2~4주차)
**Track A - Rule-Based (BehaviorTree):**
- [ ] 기존 BT 노드 분석 (Pure Pursuit, Lag Pursuit 등)
- [ ] 전투기 기동 전술 학습 (BFM: Basic Fighter Maneuvers)
- [ ] 커스텀 BT 노드 추가 (새로운 전술 구현)
- [ ] JSBSIM Controller 성능 개선 (열화 버전 → 최적화)

**Track B - Reinforcement Learning:**
- [ ] 커스텀 보상 함수 설계 (student/my_reward.py)
- [ ] 커스텀 관측 공간 설계 (student/my_observation.py)
- [ ] SAC/PPO 하이퍼파라미터 튜닝
- [ ] 커리큘럼 학습: fixed → loiter → BT AI
- [ ] Self-Play 구현 검토

### Phase 4: 통합 및 최적화 (4~8주차)
- [ ] Hybrid 모델 구현 (BT + RL 조합)
- [ ] 모방학습으로 BT 행동 클로닝 → RL Fine-tuning
- [ ] Phase 1/2/3 데미지 모델에 최적화된 전술 개발
- [ ] 다양한 초기 시나리오에서 로버스트니스 테스트
- [ ] 교전 서버 연동 테스트 반복

### Phase 5: 대회 준비 (8월)
- [ ] 컷오프 기준 클리어
- [ ] 네트워크 안정성 확보 (대회 당일 2번 이상 불안정 시 탈락)
- [ ] 응답 시간 최적화 (0.1667초 이내)
- [ ] DLL + XML 또는 CheckPoint 최종 제출물 정리
- [ ] 학술 발표 자료 준비 (학술상 200만원)

---

## 11. 전략적 권장사항

### 11.1 승리 전략 핵심
1. **Phase 1 (0~100초) 집중**: LOS < 1도, 500~3000ft에서 데미지 계수 1.0 → 이 Phase에서 승부를 결정지어야 함
2. **꼬리 잡기 (Tail Chase)**: ATA를 최소화하는 것이 핵심. Pure Pursuit보다 Lead/Lag Pursuit 전환이 중요
3. **에너지 관리**: 속도(에너지) = 생존. Throttle 관리가 장기전에서 승패를 가름
4. **고도 관리**: 1000ft 이하 추락 → 절대적 하한선 확보 전략 필요
5. **60Hz 응답**: 추론 시간이 0.1667초를 넘기면 패널티 → 경량 모델 필수

### 11.2 기술적 조언
- **SAC > PPO**: 연속 행동 공간에서 SAC가 일반적으로 더 효율적 (샘플 효율성)
- **tactical16 관측**: 가장 정보가 풍부하고 정규화가 잘 되어 있음
- **step_ratio=6**: RL이 10Hz로 판단하므로, 부드러운 기동이 자연스럽게 나옴
- **JSBSIM Controller 개선**: 제공된 것은 열화 버전 → PID 튜닝 또는 새 컨트롤러 작성으로 큰 성능 향상 가능
- **커스텀 관측/보상**: student/ 디렉토리의 템플릿을 활용해 도메인 지식 반영

---

## 12. 참고 자료

- **BehaviorTree.CPP 라이브러리**: https://www.behaviortree.dev/
- **대회 Discord**: https://discord.gg/RagK27Av
- **DLL 빌드 결과물 위치**: `AIP_LIB/bin/debug.x64/`
- **학습환경 루트**: `AIP_LIB/DogFightEnv/Release/`
- **교전 뷰어**: `Windows_Low/DogFightViewer/`
- **YAML 실험 파일**: `DogFightEnv/Release/experiments/`
- **학생 커스텀 코드**: `DogFightEnv/Release/student/`

---

## 부록: 파일 구조 맵

```
Topgun AI/
├── AIP_LIB/                          # 메인 개발 패키지
│   ├── AIP_DCS/                      # BehaviorTree C++ 프로젝트 (Visual Studio)
│   │   ├── AIP_DCS.sln              # VS 솔루션 파일
│   │   ├── LibMain.cpp              # DLL 진입점 (핵심 API 정의)
│   │   ├── BehaviorTree/            # BT 라이브러리 + 커스텀 노드
│   │   │   ├── BT_Content/          # 커스텀 BT 노드
│   │   │   │   ├── Task/            # Task 노드 (VP 생성)
│   │   │   │   ├── Decorator/       # 조건 판단 노드
│   │   │   │   ├── Service/         # 상태 업데이트 노드
│   │   │   │   └── BlackBoard/      # 공유 메모리
│   │   │   └── behaviortree_cpp_v3/ # BT 라이브러리 헤더
│   │   └── Geometry/                # 3D 기하학 유틸리티
│   │
│   ├── DogFightEnv/Release/         # Python RL 학습 환경
│   │   ├── FighterSim.py            # JSBSim 래퍼 (비행 역학)
│   │   ├── JSBSimWrapper.py         # ctypes C++ DLL 인터페이스
│   │   ├── DogFightEnvWrapper.py    # Gymnasium 환경 래퍼
│   │   ├── GeoMathUtil.py           # 기하학 계산 (ATA, AA, LOS 등)
│   │   ├── train_rllib.py           # RL 학습 스크립트
│   │   ├── train_curriculum.py      # 커리큘럼 학습 스크립트
│   │   ├── run_unreal_inference.py  # 교전 서버 접속 추론
│   │   ├── requirements.txt         # Python 의존성
│   │   ├── experiments/             # YAML 실험 설정
│   │   ├── student/                 # 학생 커스텀 코드 템플릿
│   │   ├── src/dogfight/            # 코어 환경 모듈
│   │   │   ├── envs/               # 환경, 관측, 보상, 종료
│   │   │   ├── sim/                # 상태 스키마
│   │   │   └── ai/                 # 액션 프로바이더
│   │   ├── AIP_BASE.dll            # BT AI (ownship용)
│   │   ├── AIP_BASE_target.dll     # BT AI (target용)
│   │   └── JSBSimAIPLib.dll        # JSBSim 물리엔진
│   │
│   ├── Windows/                     # 교전 서버 (Unreal Engine)
│   └── bin/debug.x64/              # DLL 빌드 출력
│
├── Windows_Low/                     # 교전 뷰어 (Unreal Engine 경량)
│   ├── DogFightViewer/
│   └── Engine/
│
└── drive-download-*/                # 대회 자료
    ├── 2026 AI Pilot Top Gun Challenge.pdf   # 메인 규정서
    ├── 2026 AI Pilot Top Gun Challenge.pptx  # 발표 자료
    ├── AIP_경진대회_매뉴얼_rev7.pptx           # 매뉴얼
    ├── DogFightEnv_Log_Check_CLI_YAML_Guide.docx
    ├── Release_매뉴얼.docx
    └── *.mp4                                 # 교전 영상
```
