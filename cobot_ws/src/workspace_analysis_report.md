# Fairino 협동로봇 워크스페이스 소스 분석 보고서

> **작성일**: 2026-03-03  
> **대상 경로**: `/home/ttt/cobot_ws/src`  
> **분석 범위**: 전체 파일 및 패키지 구조, 핵심 소스코드, 의존성

---

## 📁 전체 디렉토리 구조 개요

```
/home/ttt/cobot_ws/src/
├── 📄 TalkFile_RANGER-MINI-3.0-User-Manual(Agilex Robots)_compressed.pdf.pdf  (614 KB)
├── 📦 fairino-python-sdk-main/        Python SDK 라이브러리 (플랫폼별)
└── 📦 frcobot_ros2-main/              ROS2 패키지 모음 (10개 패키지)
```

---

## 1. 파일: RANGER-MINI-3.0 사용자 매뉴얼 (PDF)

| 항목 | 내용 |
|------|------|
| 파일명 | `TalkFile_RANGER-MINI-3.0-User-Manual(Agilex Robots)_compressed.pdf.pdf` |
| 파일 크기 | 614 KB |
| 내용 | Agilex Robots 제조사의 RANGER MINI 3.0 모바일 로봇 플랫폼 사용자 매뉴얼 |
| 관련성 | 현재 개발 중인 협동로봇(Fairino) 패키지와는 별도로 포함된 참조 문서 |

---

## 2. 패키지: `fairino-python-sdk-main` — Fairino Python SDK

### 2.1 개요

| 항목 | 내용 |
|------|------|
| 종류 | Fairino 협동로봇 전용 Python 언어 SDK 라이브러리 |
| 지원 플랫폼 | Linux, Windows |
| 공식 문서 | [Python SDK 문서](https://fair-documentation.readthedocs.io/en/latest/SDKManual/python_intro.html) |
| 총 파일 수 | ~304개 (양 플랫폼 합산) |

### 2.2 디렉토리 구조

```
fairino-python-sdk-main/
├── LICENSE           Apache 라이선스 파일 (11 KB)
├── README.md         SDK 소개 및 문서 링크
├── linux/            Linux 플랫폼용 SDK
│   ├── fairino/          핵심 SDK 모듈
│   │   ├── Robot.py          ← 메인 SDK 클래스 (514 KB, 핵심)
│   │   ├── setup.py          패키지 설치 스크립트
│   │   ├── README.txt        사용 안내
│   │   └── build/            빌드 산출물
│   ├── example/          예제 스크립트 (100여 개)
│   └── libfairino/       C SDK 공유 라이브러리 (libfairino.so)
└── windows/          Windows 플랫폼용 SDK
    └── (linux와 동일한 구조)
```

### 2.3 핵심 파일: `Robot.py` (514 KB)

SDK의 **핵심 파일**로, `FRRobot` 클래스를 정의하며 Fairino 로봇 제어에 필요한 모든 API를 포함합니다.

**주요 API 카테고리:**

| 카테고리 | 대표 기능 |
|----------|-----------|
| 연결 관리 | `RPC()`, `CloseRPC()`, `SetReConnectParam()` |
| 로봇 상태 | `GetActualJointPosDegree()`, `GetRobotRealTimeState()`, `RobotEnable()` |
| 모션 제어 | `MoveJ()`, `MoveL()`, `MoveC()`, `ServoJ()` |
| 힘/토크 제어 | 힘 센서 기반 컴플라이언스 제어 |
| IO 제어 | 디지털/아날로그 입출력 제어 |
| 용접 기능 | `ArcWeldTrace()` 등 용접 궤적 제어 |
| 확장 축 | 4축까지 확장 외부축 지원 |
| TPD (Teaching) | 경유점 기록/재생 |
| 그리퍼 | `MoveGripper()` 등 말단 장치 제어 |
| Lua 스크립트 | `EndLua()` 등 내장 스크립트 실행 |
| 충돌 감지 | `SetAnticollision()` 충돌 감지 설정 |
| 키네마틱스 | 정/역기구학 계산 |

### 2.4 예제 파일 목록 (linux/example/)

100개 이상의 예제 스크립트가 포함되어 있습니다. 주요 카테고리별 분류:

| 카테고리 | 파일명 예시 |
|----------|-------------|
| 기본 동작 제어 | `TestBasicCommand.py`, `TestMotionCommand.py` |
| IO 제어 | `TestIOCommand.py` |
| 힘 제어 | `TestForceControlCommand.py` |
| 확장 축 | `ExtendedAxes_Test.py` |
| 용접 | `ArcWeldTrace.py`, `TestReWeld.py` |
| 그리퍼 | `TestPeripheralsCommand.py` |
| 안전 설정 | `TestSafetySetCommand.py` |
| TPD 경로 기록 | `TestTPDCommand.py` |
| Lua 스크립팅 | `TestLuaEndCommand.py`, `EndLua.py` |
| 특이점 회피 | `TestSingularAvoid.py` |
| UDP 확장 제어 | `TestUDPExCommand.py` |
| 드라이빙 벨트 | `TestDrivingBeltCommand.py` |
| 웹앱 명령 | `TestWebAppCommand.py` |
| 날짜별 개발 테스트 | `NewTest0609.py`, `test0917.py` 등 수십 개 |

> **Note**: 날짜별 테스트 파일(예: `test1121.py`, `Test0324.py` 등)은 개발 과정에서 생성된 비정형 테스트 파일이며, 정리가 필요한 상태입니다.

---

## 3. 패키지 그룹: `frcobot_ros2-main` — Fairino ROS2 패키지

### 3.1 개요

| 항목 | 내용 |
|------|------|
| 종류 | Fairino 협동로봇용 ROS2 API 패키지 묶음 |
| ROS2 요구 버전 | Fairino 로봇 소프트웨어 **V3.7.1 이상** 필요 |
| 출시 버전 | V1.0 (2023.7.18) |
| 총 패키지 수 | 10개 |
| 참조 문서 | [ROS2 튜토리얼](https://fair-documentation.readthedocs.io/en/latest/ROSGuide/index.html#frcobot-ros2) |
| 포함 PDF | `API_Instruction.pdf` (140 KB), `ErrorCode_Instruction.pdf` (43 KB) |

### 3.2 패키지 목록

```
frcobot_ros2-main/
├── fairino_msgs/                   커스텀 메시지 및 서비스 정의
├── fairino_hardware/               ros2_control 하드웨어 플러그인 + 명령 서버
├── fairino_description/            URDF 모델 및 메시 파일
├── fairino3_v6_moveit2_config/     FR3 (3kg) MoveIt2 설정
├── fairino3mt_v6_moveit2_config/   FR3MT (Mini Table) MoveIt2 설정
├── fairino5_v6_moveit2_config/     FR5 (5kg) MoveIt2 설정
├── fairino10_v6_moveit2_config/    FR10 (10kg) MoveIt2 설정
├── fairino16_v6_moveit2_config/    FR16 (16kg) MoveIt2 설정
├── fairino20_v6_moveit2_config/    FR20 (20kg) MoveIt2 설정
└── fairino30_v6_moveit2_config/    FR30 (30kg) MoveIt2 설정
```

---

### 3.3 패키지 상세: `fairino_msgs`

**역할**: ROS2 인터페이스(메시지/서비스) 정의 패키지

#### 빌드 정보
- 빌드 시스템: `ament_cmake`
- 인터페이스 생성기: `rosidl_default_generators`

#### 메시지 정의: `RobotNonrtState.msg` (비실시간 로봇 상태)

총 108개 필드로 구성된 포괄적 로봇 상태 메시지 (버전: V3.0.4)

| 필드 그룹 | 필드 예시 | 타입 |
|-----------|-----------|------|
| 관절 위치 | `j1_cur_pos` ~ `j6_cur_pos` | `float64` |
| 관절 토크 | `j1_cur_tor` ~ `j6_cur_tor` | `float64` |
| TCP 위치 (데카르트) | `cart_x/y/z/a/b/c_cur_pos` | `float64` |
| 플랜지 위치 | `flange_x/y/z/a/b/c_cur_pos` | `float64` |
| 확장 축 (4개) | `exaxispos1~4`, `exaxistatus1~4` | `float64`, `int32[10]` |
| 힘/토크 센서 | `ft_fx/fy/fz/tx/ty/tz_data` | `float64` |
| 로봇 상태 | `robot_mode`, `prg_state`, `emg` | `uint8` |
| 용접 상태 | `welding_voltage`, `welding_current`, `weldarcstate` | `float64`, `uint8` |
| 오류 코드 | `main_error_code`, `sub_error_code` | `uint32` |
| 알람/경고 | `collision_err`, `safetydoor_alarm`, `drag_alarm` 등 | `uint8`, `float64` |
| 통신 상태 | `modbusmasterconnectstate`, `socket_conn_timeout` | `uint8` |
| 안전 | `safetyboxsig[6]`, `safety_data_state` | `uint8` |

#### 서비스 정의

| 서비스 파일 | 요청 필드 | 응답 필드 | 용도 |
|-------------|-----------|-----------|------|
| `RemoteCmdInterface.srv` | `string cmd_str` | `string cmd_res` | 문자열 형태의 로봇 명령 전송 (예: `movej(p1,100)`) |
| `RemoteScriptContent.srv` | `string line_str` | `string res` | 스크립트 내용 전송 |

---

### 3.4 패키지 상세: `fairino_hardware`

**역할**: ROS2 Control 하드웨어 플러그인 + 명령 서버 노드

#### 빌드 정보
- 빌드 시스템: `ament_cmake` (C++17)
- 빌드 타입: Release
- 링크 라이브러리: `libfairino.so.2.2.4` (Fairino C SDK)

#### 생성 바이너리 및 라이브러리

| 산출물 | 타입 | 설명 |
|--------|------|------|
| `ros2_cmd_server` | 실행 파일 | 문자열 명령 수신 ROS2 서비스 서버 |
| `srv_test_client` | 실행 파일 | 서비스 테스트 클라이언트 |
| `fairino_hardware` | 공유 라이브러리 (.so) | ros2_control 하드웨어 플러그인 |

#### 소스 파일 상세

##### `fairino_hardware_interface.cpp` (219줄, 10.7 KB)

`hardware_interface::SystemInterface`를 상속받은 `FairinoHardwareInterface` 클래스 구현

| 메서드 | 기능 |
|--------|------|
| `on_init()` | 관절 인터페이스 검증 (위치 명령/상태 각 1개씩 확인) |
| `export_state_interfaces()` | 6개 관절 위치 상태 인터페이스 등록 |
| `export_command_interfaces()` | 6개 관절 위치 명령 인터페이스 등록 |
| `on_activate()` | SDK 연결(`RPC()`), 초기 관절 각도 읽기, `FRRobot` 인스턴스 생성 |
| `on_deactivate()` | `StopMotion()` → `CloseRPC()` → SDK 인스턴스 해제 |
| `read()` | `GetActualJointPosDegree(1, ...)` 호출 → 6관절 위치 읽기 (degree→radian 변환) |
| `write()` | `ServoJ()` 호출 → 6관절 위치 명령 전송 (radian→degree 변환, 주기 8ms) |

> **제어 방식**: 현재 위치 제어 모드(mode=0) 구현. 토크 제어(mode=1)는 코드 예약됨.

##### `command_server.cpp` (3,033줄, 118 KB)

`robot_command_thread` 클래스: ROS2 서비스 기반 문자열 명령 파서 및 실행기

**핵심 아키텍처:**
- `RemoteCmdInterface` 서비스 수신 → 정규표현식으로 `함수명(파라미터)` 파싱
- 함수명을 맵(`_fr_function_list`)에서 검색 → 대응 멤버 함수 호출
- 10ms 타이머(`_getRobotRTState()`)로 실시간 에러코드 폴링

**지원 명령 목록 (일부):**

| 명령 | 기능 |
|------|------|
| `JNTPoint(idx,j1~j6)` | 관절 위치 포인트 저장 |
| `CARTPoint(idx,x,y,z,rx,ry,rz)` | 데카르트 위치 포인트 저장 |
| `GET(JNT\|CART, idx)` | 저장된 포인트 조회 |
| `MoveJ(...)` | 관절 공간 이동 |
| `MoveL(...)` | 직선 이동 |
| `MoveC(...)` | 원호 이동 |
| `ServoJ(...)` | 실시간 관절 서보 제어 |
| `DragTeachSwitch(mode)` | 드래그 티칭 모드 전환 |
| `RobotEnable(0/1)` | 로봇 활성화/비활성화 |
| `Mode(mode)` | 수동/자동 모드 전환 |
| `SetSpeed(%)` | 속도 설정 |
| `SetToolCoord(id,x,y,z,rx,ry,rz)` | 툴 좌표계 설정 |
| `SetWObjCoord(id,x,y,z,rx,ry,rz)` | 워크피스 좌표계 설정 |
| `SetLoadWeight(id, weight)` | 말단 부하 중량 설정 |
| `SetAnticollision(level[6])` | 충돌 감지 레벨 설정 |
| `SetRobotInstallPos(install)` | 로봇 설치 방향 설정 |

**언어 지원**: 소스 내 `CHN_VERSION` / `ENG_VERSION` 조건부 컴파일로 한국어/영어 로그 메시지 전환 가능

##### `command_server_node.cpp` (740 B)

`robot_command_thread` 노드를 생성하고 `rclcpp::spin()` 하는 최소 진입점

#### 헤더 파일

| 파일 | 내용 |
|------|------|
| `command_server.hpp` (16.7 KB) | `robot_command_thread` 클래스 선언, 함수 맵, 포인트 컨테이너 |
| `data_type_def.h` (24.6 KB) | Fairino SDK의 데이터 타입 정의 (`JointPos`, `DescPose`, `ROBOT_STATE_PKG` 등) |
| `fairino_hardware_interface.hpp` (2.4 KB) | `FairinoHardwareInterface` 클래스 선언 |
| `version_control.h` (627 B) | 버전 번호 및 컨트롤러 IP 상수 정의 |
| `visibility_control.h` (2.2 KB) | DLL 내보내기/가져오기 매크로 |

#### 설정 파일

**`fairino_hardware.xml`**: pluginlib 플러그인 등록
```
클래스: fairino_hardware/FairinoHardwareInterface
기반 클래스: hardware_interface::SystemInterface
```

**`fairino_remotecmdinterface_para.yaml`**: ROS2 파라미터 서버 기본값

| 파라미터 그룹 | 파라미터 예시 |
|----------------|---------------|
| IO 제어 | `DO_block=1`, `AO_block=1`, `DO_smooth=0` |
| JOG 제어 | `JOG_acc=40%`, `JOG_maxdis=5mm` |
| 이동 명령 | `MoveJ_blendT=500ms`, `MoveL_blendR=500mm`, `MoveC_blendR=500mm` |
| 이동 공통 | `MoveJLC_ovl=100`, `MoveJLC_tool=0`, `MoveJLC_user=0` |
| 샘플러 | `NewSpline_blendR=10mm`, `Spline_ovl=100` |
| 그리퍼 | `gripper_vel=50%`, `gripper_force=50%`, `gripper_maxtime=30000ms` |
| 충돌 | `collision_mode=0`, `collision_config=1` |
| ServoJT | `ServoJT_timeinterval=0.008s (8ms)` |

---

### 3.5 패키지 상세: `fairino_description`

**역할**: 로봇 URDF 모델 및 메시 리소스 제공

#### 구조

```
fairino_description/
├── CMakeLists.txt
├── package.xml
├── urdf/                   7개 로봇 모델 URDF
│   ├── fairino3_v6.urdf        FR3 (3kg 페이로드)
│   ├── fairino3_mt_v6.urdf     FR3MT (미니 테이블형)
│   ├── fairino5_v6.urdf        FR5 (5kg)
│   ├── fairino10_v6.urdf       FR10 (10kg)
│   ├── fairino16_v6.urdf       FR16 (16kg)
│   ├── fairino20_v6.urdf       FR20 (20kg)
│   └── fairino30_v6.urdf       FR30 (30kg)
├── meshes/                 7개 로봇별 시각화/충돌 메시
│   ├── fairino3_v6/            STL/DAE 메시 파일 (7개 링크)
│   ├── fairino3_mt_v6/
│   ├── fairino5_v6/
│   ├── fairino10_v6/
│   ├── fairino16_v6/
│   ├── fairino20_v6/
│   └── fairino30_v6/
└── rviz/                   RViz 시각화 설정
```

#### 지원 로봇 모델

| 모델 | 파일 | 페이로드 | 특징 |
|------|------|----------|------|
| FR3 v6 | `fairino3_v6.urdf` | 3 kg | 표준형 |
| FR3 MT v6 | `fairino3_mt_v6.urdf` | 3 kg | 미니 테이블 설치형, URDF 경량 (7.7KB) |
| FR5 v6 | `fairino5_v6.urdf` | 5 kg | - |
| FR10 v6 | `fairino10_v6.urdf` | 10 kg | - |
| FR16 v6 | `fairino16_v6.urdf` | 16 kg | - |
| FR20 v6 | `fairino20_v6.urdf` | 20 kg | - |
| FR30 v6 | `fairino30_v6.urdf` | 30 kg | - |

**링크 구성** (FR3 기준):  
`base_link` → `shoulder_link` → `upperarm_link` → `forearm_link` → `wrist1_link` → `wrist2_link` → `wrist3_link`

---

### 3.6 패키지 상세: `fairino*_moveit2_config` (7개)

각 로봇 모델에 대응하는 MoveIt2 설정 패키지. `fairino3_v6_moveit2_config`를 대표로 설명합니다.

#### 설정 파일 구조

```
fairino3_v6_moveit2_config/
├── CMakeLists.txt
├── package.xml              (MoveIt2, ros2_control 의존성 선언)
├── .setup_assistant         MoveIt Setup Assistant 메타데이터
├── config/
│   ├── fairino3_v6_robot.urdf.xacro     URDF xacro 참조
│   ├── fairino3_v6_robot.ros2_control.xacro   ros2_control 하드웨어 설정
│   ├── fairino3_v6_robot.srdf           의미론적 로봇 설명
│   ├── kinematics.yaml                  역기구학 설정
│   ├── joint_limits.yaml                관절 한계값
│   ├── initial_positions.yaml           초기 자세
│   ├── moveit_controllers.yaml          MoveIt 컨트롤러
│   ├── ros2_controllers.yaml            ros2_control 컨트롤러
│   ├── pilz_cartesian_limits.yaml       Pilz 카테시안 한계
│   ├── moveit.rviz                      RViz MoveIt 설정
│   └── mtc.rviz                         Task Constructor RViz 설정
└── launch/                              런치 파일 (8개)
```

#### SRDF 핵심 내용 (FR3 기준)

| 항목 | 내용 |
|------|------|
| 플래닝 그룹 | `fairino3_v6_group` |
| 관절 구성 | j1, j2, j3, j4, j5, j6 (6 DOF) |
| 체인 | `base_link` → `wrist3_link` |
| 사전 정의 자세 | `pos1` (접힘), `pos2` (작업 자세) |
| 충돌 무시 쌍 | Adjacent 링크 쌍 및 Never-collide 쌍 설정 |

#### ros2_controllers.yaml (FR3 기준)

```yaml
controller_manager:
  update_rate: 100  # Hz (10ms 주기)

fairino3_controller:
  type: joint_trajectory_controller/JointTrajectoryController
  joints: [j1, j2, j3, j4, j5, j6]
  command_interfaces: [position]
  state_interfaces: [position]
```

#### 각 모델별 moveit2_config 패키지

| 패키지명 | 빌드 자식 수 |
|---------|-------------|
| `fairino3_v6_moveit2_config` | 21개 파일 |
| `fairino3mt_v6_moveit2_config` | 20개 파일 |
| `fairino5_v6_moveit2_config` | 20개 파일 |
| `fairino10_v6_moveit2_config` | 20개 파일 |
| `fairino16_v6_moveit2_config` | 20개 파일 |
| `fairino20_v6_moveit2_config` | 20개 파일 |
| `fairino30_v6_moveit2_config` | 20개 파일 |

---

## 4. 시스템 전체 아키텍처 다이어그램

```
┌─────────────────────────────────────────────────────────────┐
│                    사용자 / 애플리케이션                      │
└────────────┬───────────────────────────┬────────────────────┘
             │                           │
    Python SDK 직접 사용          ROS2 인터페이스 사용
             │                           │
┌────────────▼────────────┐   ┌──────────▼──────────────────┐
│  fairino-python-sdk     │   │  frcobot_ros2-main           │
│  ─────────────────      │   │  ─────────────────────────── │
│  Robot.py               │   │                              │
│  (FRRobot 클래스)       │   │  ┌─────────────────────┐    │
│                         │   │  │  MoveIt2 플레이너   │    │
│  직접 API 호출          │   │  │  (moveit2_config×7) │    │
└────────────┬────────────┘   │  └──────────┬──────────┘    │
             │                │             │                 │
             │                │  ┌──────────▼──────────┐    │
             │                │  │  ros2_control        │    │
             │                │  │  JointTrajectory     │    │
             │                │  │  Controller (100Hz)  │    │
             │                │  └──────────┬──────────┘    │
             │                │             │                 │
             │                │  ┌──────────▼──────────────┐ │
             │                │  │ FairinoHardwareInterface│ │
             │                │  │ (ServoJ 8ms 주기)       │ │
             │                │  └──────────┬──────────────┘ │
             │                │             │                 │
             │                │  ┌──────────▼──────────────┐ │
             │                │  │  ros2_cmd_server        │ │
             │                │  │  (문자열 명령 서비스)    │ │
             │                │  └──────────┬──────────────┘ │
             │                └─────────────┼─────────────────┘
             │                              │
             └──────────────┬───────────────┘
                            │
               ┌────────────▼────────────┐
               │   libfairino.so 2.2.4   │
               │   (Fairino C SDK)       │
               └────────────┬────────────┘
                            │  XMLRPC / TCP
               ┌────────────▼────────────┐
               │   Fairino 로봇 컨트롤러  │
               │   (V3.7.1 이상)         │
               └─────────────────────────┘
```

---

## 5. 의존성 요약

### ROS2 패키지 의존성

| 패키지 | 주요 의존성 |
|--------|-------------|
| `fairino_msgs` | `rosidl_default_generators` |
| `fairino_hardware` | `rclcpp`, `hardware_interface`, `pluginlib`, `rclcpp_lifecycle`, `fairino_msgs` |
| `fairino_description` | (메시 파일, 의존성 최소) |
| `fairino*_moveit2_config` | `moveit_ros_planning_interface`, `ros2_control`, `fairino_hardware`, `fairino_description` |

### 외부/시스템 의존성

| 의존성 | 버전 | 용도 |
|--------|------|------|
| `libfairino.so` | 2.2.4 | Fairino 로봇 C SDK |
| C++ 표준 | C++17 | `fairino_hardware` 빌드 |
| ROS2 | Humble 이상 권장 | 전체 ROS2 패키지 |
| MoveIt2 | - | moveit2_config 패키지들 |

---

## 6. 정리 및 권고사항

### 현황 요약

| 항목 | 상태 |
|------|------|
| Python SDK | ✅ 완성도 높음 (514KB 단일 파일, 포괄적 API) |
| ROS2 하드웨어 인터페이스 | ✅ 구현 완료 (ServoJ 기반 위치 제어) |
| 명령 서버 | ✅ 구현 완료 (60+ 명령 지원) |
| MoveIt2 설정 | ✅ 7개 모델 설정 완료 |
| 로봇 설명 (URDF) | ✅ 7개 모델 URDF 및 메시 완비 |

### 권고사항

1. **테스트 파일 정리**: `linux/example/` 내 날짜별 테스트 파일(약 60개)은 용도 불명확, 정리 또는 분류 권고
2. **토크 제어 구현**: `fairino_hardware_interface.cpp`에 토크 제어 코드가 주석 처리됨 → 필요시 활성화 검토
3. **버전 관리**: `version_control.h`의 컨트롤러 IP 하드코딩 확인 및 파라미터화 권고
4. **언어 통일**: `command_server.cpp`의 CHN_VERSION/ENG_VERSION 조건부 컴파일 매크로를 기본값으로 정리 권고
5. **PDF 문서 이동**: `TalkFile_RANGER-MINI-3.0` 문서는 Fairino 패키지와 무관, 별도 위치로 이동 권고

---

*보고서 생성: 2026-03-03 | 분석 대상: `/home/ttt/cobot_ws/src` 전체*
