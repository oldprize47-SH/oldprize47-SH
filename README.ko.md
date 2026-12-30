# 박상헌

**제어 시스템을 설계하고 실제 하드웨어에 구현합니다.**

한동대학교에서 전자제어공학과 컴퓨터공학을 전공했습니다. 센서와 모터를 직접 연결하고, 설계한 제어기가 실제 기계에서 어떻게 동작하는지 시험하는 일을 좋아합니다.

[사진과 시연이 있는 전체 포트폴리오](README.md#korean) &nbsp; / &nbsp; [English](README.md#english)

## 주요 프로젝트

### [01　저가형 무인기의 입사각 제어와 하드웨어 구현](https://github.com/oldprize47-SH/Capstone)

졸업연구에서 팀원과 함께 잔여 비행시간 추정값 없이 입사각을 제어하는 복합 유도기법을 설계했습니다. 제가 기체의 6자유도 운동방정식을 정리하고 팀원이 MATLAB과 Simulink로 모델을 구현했습니다. 함께 설계한 자세제어기는 제가 PX4 모듈로 구현했습니다. 직접 제작한 시험 프레임에서 기체가 처음 설정한 자세를 유지하는지 확인했습니다.

### [02　쿼드로터 착륙 표식 추적](https://github.com/oldprize47-SH/AutonomousDrone)

8인 팀에서 카메라로 착륙 표식의 상대 위치를 구하는 작업을 맡았습니다. 검출기가 다음 영상을 처리하는 동안 특징점을 추적했습니다. 표식이 보이는 구간에서 화면 출력을 끄고 깊이 계산까지 포함해 측정한 영상 처리 속도는 평균 29.2 FPS였습니다.

### [03　짐벌 위치제어기 설계와 실물 시험](https://github.com/oldprize47-SH/MotorControl)

짐벌 헤드를 원하는 방향으로 빠르게 돌리면서 목표 각도를 지나치는 폭을 줄이고자 했습니다. 팀원과 모터의 응답을 측정해 1차 각속도 모델을 선택했습니다. 저는 [MATLAB으로 제어 이득을 구하고](https://github.com/oldprize47-SH/MotorControl/blob/main/Gimbal_board/design.m#L78-L105) 각도와 각속도를 함께 피드백하는 [C++ 제어 코드](https://github.com/oldprize47-SH/MotorControl/blob/main/Gimbal_board/Motor_Implement/motor_Implement.cpp#L135-L149)를 작성했습니다. 실물 시험 여덟 조건에서 90% 상승시간은 0.225~0.260초, 최대 오버슈트는 1.96%였습니다.

### [04　RC카와 자동 분리수거함](https://github.com/oldprize47-SH/EmbeddedControl)

RC카의 수동 조종과 선 추적 코드를 작성하고 팀원과 커브 구간의 모터 출력을 조정해 수업 자동 주행 레이스에서 2위를 했습니다. [자동 분리수거함](https://www.youtube.com/watch?v=dkphMHEKzxE)에서는 바코드로 구분한 물품에 맞춰 분류문과 투입구를 제어했습니다.

### [05　웹캠 시선 추적 마우스](https://github.com/oldprize47-SH/GazeMouse)

눈 이미지 수집과 전처리부터 시선 추정 모델 구현, 학습과 평가까지 맡았습니다. 사용자별 좌표 보정은 팀원과 함께 했고 클릭과 화면 키보드는 김선우가 구현했습니다.

## 수업 과제와 출처

[알고리즘](https://github.com/oldprize47-SH/Algorithms) &nbsp; / &nbsp; [운영체제](https://github.com/oldprize47-SH/OperatingSystems) &nbsp; / &nbsp; [영상처리](https://github.com/oldprize47-SH/ImageProcessing) &nbsp; / &nbsp; [인공지능](https://github.com/oldprize47-SH/AI) &nbsp; / &nbsp; [리뷰 웹앱](https://github.com/oldprize47-SH/Ceneo) &nbsp; / &nbsp; [리뷰 분석](https://github.com/oldprize47-SH/CeneoAnalysis) &nbsp; / &nbsp; [축구 라인업](https://github.com/oldprize47-SH/Football)

이전 저장소 이력에는 <code>oldprize47</code> 또는 <code>sangheon47</code> 계정이 사용됐습니다. 팀원별 역할과 수업 자료의 출처는 각 저장소에서 확인할 수 있습니다. 일부 구현과 실험에는 AI 코딩 도구를 활용했습니다.
