# 🤖 MATE — Mobile Autonomous TurtleBot Exploration

![ROS](https://img.shields.io/badge/ROS-Noetic-brightgreen)
![TurtleBot](https://img.shields.io/badge/Hardware-TurtleBot3-9cf)
![Python](https://img.shields.io/badge/Language-Python-3776AB)
![License](https://img.shields.io/badge/License-BSD--3--Clause-blue)

**MATE** (Mobile Autonomous TurtleBot Exploration)는 ROS 기반으로 설계된 자율 주행
터틀봇 프로젝트입니다. TurtleBot3를 플랫폼으로 하여 SLAM, 내비게이션, 장애물 회피,
주행 데이터 로깅까지 하나의 워크플로우로 통합합니다.

```
                  (◦˘ ˘◦)
                  /|_/|\
                 / /   \
   [SLAM] ──▶ /map     \──▶ [Navigation]
                \       /
   [Sensor] ──▶  \_._._/  ◀── [Logging]
```

## 📌 목차

- [주요 기능](#-주요-기능)
- [아키텍처](#-아키텍처)
- [요구 사항](#-요구-사항)
- [설치](#-설치)
- [빌드](#-빌드)
- [실행](#-실행)
- [주요 노드](#-주요-노드)
- [토픽 & 파라미터](#-토픽--파라미터)
- [데이터 로깅](#-데이터-로깅)
- [시뮬레이션](#-시뮬레이션)
- [테스트](#-테스트)
- [실험 결과](#-실험-결과)
- [기여 가이드](#-기여-가이드)
- [프로젝트 구조](#-프로젝트-구조)
- [라이선스](#-라이선스)

---

## 🎯 주요 기능

- **SLAM Mapping** — `gmapping` 기반 실시간 2D 지도 생성
- **Autonomous Navigation** — `move_base` + DWA 로컬 플래너를 통한 경로 추종
- **Obstacle Avoidance** — LiDAR 기반 동적 장애물 회피
- **Data Logging** — 주행 중 센서/토픽 데이터를 로컬 파일 및 DB로 기록 (`db_first.py`)
- **Simulation Ready** — Gazebo + RViz 가상 환경에서 동일 코드로 동작

## 🏗️ 아키텍처

```
┌─────────────────────────────────────────────────────────────┐
│                          MATE Core                          │
│  ┌──────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │ SLAM     │  │ Navigation   │  │ Logging              │  │
│  │ gmapping │  │ move_base    │  │ rosbag / SQLite      │  │
│  └────┬─────┘  └──────┬───────┘  └──────────┬───────────┘  │
│       └───────────────┼─────────────────────┘              │
└───────────────────────┼─────────────────────────────────────┘
                        │
        ┌───────────────┴───────────────┐
        │        TurtleBot3 Stack       │
        │  /odom  /scan  /cmd_vel  ...  │
        └───────────────┬───────────────┘
                        │
              ┌─────────┴─────────┐
              │  TurtleBot3 Base  │
              │  LiDAR · IMU ·   │
              │  Wheel Encoders   │
              └───────────────────┘
```

**데이터 흐름**
1. `scan` → `/scan` 토픽으로 LiDAR 데이터 발행
2. `gmapping` → `/map` 발행 + `/tf` (map↔odom)
3. `amcl` → 위치 추정 결과 `/amcl_pose` 발행
4. `move_base` → 최종 제어 명령 `/cmd_vel` 발행

## 🧰 요구 사항

| 항목 | 버전 |
|------|------|
| OS | Ubuntu 20.04 (Focal Fossa) |
| ROS | **Noetic** |
| TurtleBot3 | Burger / Waffle Pi |
| Python | 3.8+ |
| Gazebo | 11.x |
| sqlite3 | 시스템 내장 |

## 📦 설치

```bash
# ROS Noetic 필수 패키지 설치
sudo apt update
sudo apt install -y ros-noetic-turtlebot3 \
    ros-noetic-turtlebot3-simulations \
    ros-noetic-gmapping \
    ros-noetic-move-base \
    ros-noetic-nav-core

# 워크스페이스 준비
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
git clone https://github.com/your-id/mate.git
```

## 🔨 빌드

```bash
cd ~/catkin_ws
catkin_make
source devel/setup.bash
```

## 🚀 실행

```bash
# 1) 시뮬레이션 월드 실행 (Gazebo)
export TURTLEBOT3_MODEL=burger
roslaunch turtlebot3_gazebo turtlebot3_world.launch

# 2) SLAM 지도 생성 (RViz)
roslaunch turtlebot3_slam turtlebot3_slam.launch

# 3) 자율 주행
roslaunch turtlebot3_navigation turtlebot3_navigation.launch \
    map_file:=$HOME/map.yaml
```

## 🧠 주요 노드

| 노드 | 역할 | 주요 토픽 |
|------|------|-----------|
| `mate_navigation` | 목표점 도달 및 경로 추종 | `/move_base_simple/goal`, `/cmd_vel` |
| `mate_slam` | SLAM 구동 상태 관리 | `/map`, `/scan` |
| `mate_logger` | 토픽 수신 및 로그 저장 | `/odom`, `/scan`, `/amcl_pose` |
| `mate_db_writer` | 로그 → SQLite DB 적재 (`db_first.py`) | ROSBAG / SQL |

## 📡 토픽 & 파라미터

### 주요 토픽

| 토픽 | 타입 | 설명 |
|------|------|------|
| `/scan` | `sensor_msgs/LaserScan` | LiDAR 360° 스캔 데이터 |
| `/odom` | `nav_msgs/Odometry` | 휠 엔코더 기반 위치 추정 |
| `/map` | `nav_msgs/OccupancyGrid` | SLAM 결과 지도 |
| `/amcl_pose` | `geometry_msgs/PoseWithCovarianceStamped` | 현재 위치 추정값 |
| `/cmd_vel` | `geometry_msgs/Twist` | 로봇 속도 명령 |
| `/tf` | `tf2_msgs/TFMessage` | 좌표 프레임 변환 |

### 핵심 파라미터 (`config/planner_params.yaml`)

```yaml
base_local_planner: base_local_planner/TrajectoryPlannerROS
TrajectoryPlannerROS:
  max_vel_x: 0.22
  max_vel_theta: 2.75
  min_vel_x: 0.0
  min_in_place_vel_theta: 0.5
  holonomic_robot: false
  recovery_behaviors:
    - {name: conservative_reset, type: clear_costmap_recovery/ClearCostmapRecovery}
    - {name: rotate_recovery, type: rotate_recovery/RotateRecovery}
```

## 💾 데이터 로깅

주행 중 발생하는 센서 데이터는 두 경로로 기록됩니다.

1. **ROSBAG**
   ```bash
   rosbag record -O drive_$(date +%s).bag \
       /odom /scan /cmd_vel /amcl_pose
   ```

2. **SQLite DB** — `db_first.py` 를 통해 자동 적재
   ```bash
   python3 db_first.py --source drive.bag --db logs/turtlebot.db
   ```

## 🧪 시뮬레이션

실물 로봇이 없어도 Gazebo + RViz로 전체 파이프라인을 검증할 수 있습니다.

```bash
export TURTLEBOT3_MODEL=burger
roslaunch mate_bringup simulation.launch
```

## ✅ 테스트

```bash
catkin_make run_tests
rostest mate_tests turtlebot_nav.test
```

## 📊 실험 결과

| 시나리오 | 지도 정확도 | 주행 성공률 | 평균 소요시간 |
|----------|------------|------------|--------------|
| 복도 직선 주행 | 98.2% | 100% | 8.4 s |
| S자 곡선 주행 | 96.5% | 97% | 15.2 s |
| 장애물 밀집 구간 | 94.1% | 93% | 21.7 s |

> 🎬 데모 영상: `docs/demo.mp4`

## 🤝 기여 가이드

1. 저장소를 `fork` 후 브랜치를 생성해 주세요. (`feature/`)
2. 코드 스타일은 `ruff` 를 준수해 주세요.
3. 커밋 메시지는 [Conventional Commits](https://www.conventionalcommits.org/) 규칙을 따릅니다.
4. 모든 PR은 팀원 **2명 이상의 리뷰** 후 머지됩니다.

## 📁 프로젝트 구조

```
mate/
├── README.md               # 프로젝트 문서
├── LICENSE                 # BSD-3-Clause
├── db_first.py             # DB 적재 진입점
├── scripts/
│   ├── mate_navigation.py  # 자율 주행 노드
│   ├── mate_logger.py      # 로깅 노드
│   └── mate_db_writer.py   # DB 라이터 노드
├── launch/
│   ├── simulation.launch   # 시뮬레이션 통합 런치
│   └── navigation.launch   # 내비게이션 런치
├── maps/                   # 저장된 SLAM 지도
├── config/
│   ├── costmap_params.yaml
│   └── planner_params.yaml
└── logs/                   # rosbag · SQLite 저장소
```

## 📄 라이선스

본 프로젝트는 **BSD-3-Clause** 라이선스 하에 배포됩니다. 자세한 내용은
[LICENSE](LICENSE) 파일을 참고하세요.

---

> 🛠️ 이 프로젝트는 가상의 교육용 문서이며, 실제 TurtleBot3 하드웨어가 없어도
> 시뮬레이션으로 모든 기능을 체험할 수 있습니다.

<p align="center">
  <sub>Made with ❤️ by the MATE Team · ROS Noetic · TurtleBot3</sub>
</p>
