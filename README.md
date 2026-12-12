## 황유 · Robot SW Engineer

계산한 궤적이 현장의 움직임이 되도록, **인식부터 제어기까지 직접 구현하고 데이터로 검증**하는 로봇 SW 엔지니어입니다.

### Projects

| 프로젝트 | 내용 | 핵심 결과 |
|---|---|---|
| [**SCAR**](https://github.com/hyu07311/SCAR) | 비정형 계단 자율 청소 로봇 (졸업작품 · 3인 팀) — OpenCR 펌웨어, micro-ROS 통신, 상태 머신, 전원 설계, TensorRT 최적화 | 단차 17cm 등반 성공률 93.3% (30회 중 28회) · 한국지능로봇경진대회 우수상 |
| [**turtlebot3**](https://github.com/hyu07311/turtlebot3) | TurtleBot3 + OpenMANIPULATOR-X 쓰레기 수거 모바일 매니퓰레이터 (수업 · 3인 팀) — 14단계 시나리오 통합 (`mission_node` · `arm_server`), Nav2 · 라이다 쓰레기통 정렬 · YOLO 집기 | 실제 로봇 전체 시나리오 완주 · 라이다 통 정렬 오차 8 mm |
| [**omy-motion-planner**](https://github.com/hyu07311/omy-motion-planner) | 6축 로봇팔 URDF 작성, IK · RRT-Connect · Cartesian 경로 C++ 구현, MoveIt과 비교 → 4축 OMX (TurtleBot3) 로 일반화해 그 로봇의 IK · 놓기 코드를 URDF 모델로 검증 | IK 254.9 → 0.35 ms (약 730배) · 픽앤플레이스 20/20 충돌 0 · 교차 검증으로 IK 모델 오류 발견 |
| [**dynamixel-motor-monitor**](https://github.com/hyu07311/dynamixel-motor-monitor) | SDK 없이 Dynamixel Protocol 2.0 패킷 · CRC-16을 직접 구현한 C# 제어 · 모니터링 툴 | 50 ms 주기 모니터링 · SQLite 로깅 · MX-64 실기 검증 |

### Tech Stack

- **Language** Python · C++ (Eigen) · C#
- **Middleware** ROS 2 Foxy · Humble · micro-ROS
- **Robotics** MoveIt 2 · Nav2 · slam_toolbox · ros2_control · URDF · Gazebo · RViz
- **Embedded** OpenCR · Jetson AGX Xavier · Jetson Orin Nano · Dynamixel Protocol 2.0
- **Vision** YOLOv8 · YOLO26n · TensorRT · PyTorch
- **Testing** gtest

### Contact
yuhwang.hy@gmail.com
