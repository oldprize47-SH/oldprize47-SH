<a id="korean"></a>

<picture><source media="(max-width: 700px)" srcset="assets/portfolio/cover-mobile.png"><img src="assets/portfolio/cover.png" width="100%" alt="박상헌 Sang-Heon Park. 한동대학교 전자제어공학, 컴퓨터공학. Robotics & Embedded Control"></picture>

**제어 시스템을 설계하고 실제 하드웨어에 구현합니다.**  
센서와 모터를 직접 연결하고, 장치가 의도한 대로 움직이는지 시험하며 설계를 다듬는 일을 좋아합니다. &nbsp; [English](#english)

<p align="center"><a href="https://github.com/oldprize47-SH/Capstone"><picture><source media="(max-width: 700px)" srcset="assets/portfolio/track-mobile.png"><img src="assets/portfolio/track.png" width="49%" alt="무인기 입사각 제어와 하드웨어 구현. 졸업연구 기록 열기"></picture></a>&nbsp;<a href="https://github.com/oldprize47-SH/AutonomousDrone/blob/bb8200138bb962874f00cfe7ec7642893de8add5/vision-system/vision/track_helipad.py#L81-L118"><picture><source media="(max-width: 700px)" srcset="assets/portfolio/flight-mobile.png"><img src="assets/portfolio/flight.png" width="49%" alt="쿼드로터 착륙 표식 추적. 특징점 추적 코드 열기"></picture></a></p>

[졸업연구](#attitude) &nbsp; [쿼드로터](#vision) &nbsp; [짐벌](#position) &nbsp; [RC카](#drive) &nbsp; [시선 추적](#mouse)

<a id="attitude"></a>

<a href="https://github.com/oldprize47-SH/Capstone#%EC%B4%88%EA%B8%B0-%EC%9E%90%EC%84%B8-%EC%9C%A0%EC%A7%80-%EC%8B%9C%EC%97%B0"><picture><source media="(max-width: 700px) and (prefers-reduced-motion: no-preference)" srcset="assets/portfolio/attitude-mobile.webp"><source media="(min-width: 701px) and (prefers-reduced-motion: no-preference)" srcset="assets/portfolio/attitude.webp"><source media="(max-width: 700px)" srcset="assets/portfolio/attitude-mobile.png"><img src="assets/portfolio/attitude.png" width="100%" alt="01. 저가형 무인기의 입사각 제어와 하드웨어 구현. 자세제어 시험 프레임 개략도와 기체가 왼쪽 기울기, 수직에 가까운 자세, 오른쪽 기울기를 각각 유지하는 세 차례의 지상 시험. 영상 열기. C++, PX4, MATLAB."></picture></a>

**졸업논문 공동저자(제1저자)**  
피동 영상센서만으로는 목표점까지의 거리를 직접 측정할 수 없어 잔여 비행시간을 정확히 추정하기 어렵습니다. 팀원과 함께 관측각 기반 선회유도와 비례항법유도(PNG)를 결합해 잔여 비행시간 추정값에 의존하지 않고 입사각을 제어하는 복합 유도기법을 설계했습니다.

센서 편향을 고려해 선회반경과 비례항법유도로 전환할 거리를 정한 뒤, 2차원 모의실험으로 목표점에서의 헤딩각 오차를 평가했습니다.

**기체 모델링과 자세제어**  
제가 기체의 6자유도 운동방정식을 정리하고 팀원이 이를 MATLAB과 Simulink로 구현했습니다. 피치축과 요축의 PD 자세제어기는 함께 설계했습니다. 저는 이 제어기를 PX4 모듈로 구현하고 자세제어 시험 프레임을 제작했습니다. 기체를 수직에 가깝게 세우거나 좌우로 기울여 제어를 시작한 뒤, 각각의 초기 자세를 유지하는지 확인했습니다.

[졸업연구](https://github.com/oldprize47-SH/Capstone) &nbsp; / &nbsp; [▶ 초기 자세 유지 시연](https://github.com/oldprize47-SH/Capstone#%EC%B4%88%EA%B8%B0-%EC%9E%90%EC%84%B8-%EC%9C%A0%EC%A7%80-%EC%8B%9C%EC%97%B0) &nbsp; / &nbsp; [프레임 설계](https://github.com/oldprize47-SH/Capstone#%EC%8B%9C%ED%97%98-%ED%94%84%EB%A0%88%EC%9E%84-%EC%84%A4%EA%B3%84) &nbsp; / &nbsp; [모의실험과 지상 시험](https://github.com/oldprize47-SH/Capstone#%EA%B2%B0%EA%B3%BC%EC%99%80-%ED%99%95%EC%9D%B8-%EB%B2%94%EC%9C%84)

<details>
<summary>시험 프레임의 회전축과 보강 구조</summary>

기체의 무게중심과 길이를 고려해 회전축을 정하고, 기체가 한 바퀴 돌아도 프레임에 닿지 않도록 공간을 확보했습니다. 회전축에는 베어링을 달아 마찰을 줄이고, 시험 중 프레임이 흔들리지 않도록 측면을 보강했습니다.

</details>

<a id="vision"></a>

<a href="https://github.com/oldprize47-SH/AutonomousDrone"><picture><source media="(max-width: 700px)" srcset="assets/portfolio/vision-mobile.png"><img src="assets/portfolio/vision.png" width="100%" alt="02. 쿼드로터 착륙 표식 검출과 추적. 기체에 장착한 깊이 카메라와 착륙 표식을 검출한 화면. Python, OpenCV, RealSense."></picture></a>

**8인 팀에서 착륙 표식의 위치를 추정하는 비전 시스템을 맡았습니다.** 비행제어팀과 정한 목표는 초당 20회 위치 갱신이었지만, 먼 거리의 표식까지 찾으려고 해상도를 높이자 검출 속도는 약 12 FPS에 그쳤습니다.

검출기가 다음 영상을 처리하는 동안에는 LK Optical Flow로 표식 안의 특징점을 추적했습니다. 영상 좌표와 깊이 카메라의 거리 정보로 표식의 상대 위치를 계산했습니다. 표식이 보이는 구간에서 화면 출력을 끄고 측정한 영상 처리 속도는 평균 29.2 FPS였습니다.

[저장소](https://github.com/oldprize47-SH/AutonomousDrone) &nbsp; / &nbsp; [추적 코드](https://github.com/oldprize47-SH/AutonomousDrone/blob/bb8200138bb962874f00cfe7ec7642893de8add5/vision-system/vision/track_helipad.py#L81-L118) &nbsp; / &nbsp; [거리 계산](https://github.com/oldprize47-SH/AutonomousDrone/blob/d6cc9df8a38228afc4a77efbdd4458c49a5a90ad/vision-system/vision/track_helipad.py#L294-L400) &nbsp; / &nbsp; [▶ 비행 영상](https://www.youtube.com/watch?v=GLonDTGTSmQ) &nbsp; / &nbsp; [시험 결과](https://github.com/oldprize47-SH/AutonomousDrone#%EA%B8%B0%EB%A1%9D%EB%90%9C-%EA%B2%B0%EA%B3%BC%EC%99%80-%ED%95%9C%EA%B3%84)

<details>
<summary>검출 모델과 처리 속도 측정 조건</summary>

직접 수집한 실내외 영상으로 SSDLite-MobileNetV3-Small을 학습한 뒤 Arduino UNO Q에서 검출기를 별도 프로세스로 실행했습니다. 29.2 FPS는 추적과 깊이 계산까지 포함한 영상 처리 속도입니다. 이 수치만으로 실제 비행 중 유효한 위치 정보가 초당 20회 전달됐는지는 판단할 수 없습니다.

</details>

<a id="position"></a>

<a href="https://github.com/oldprize47-SH/MotorControl"><picture><source media="(max-width: 700px)" srcset="assets/portfolio/position-mobile.png"><img src="assets/portfolio/position.png" width="100%" alt="03. 짐벌 위치제어기 설계와 실물 시험. 각도와 각속도를 피드백하는 Simulink 모델"></picture></a>

**짐벌 헤드가 지정한 방향으로 빠르게 돌아가 목표 각도에서 멈추도록** 팀원과 위치제어기를 설계했습니다. 모터의 회전 방향에 따라 구동 전압을 보정하고, 두 가지 각속도 모델의 계단 응답을 실측값과 비교해 1차 모델을 선택했습니다.

저는 MATLAB으로 제어 이득을 구하고 Simulink로 응답을 예측했습니다. 실제 장치에서는 각도 오차가 클수록 모터를 빠르게 돌리고, 목표에 접근할 때는 자이로로 측정한 각속도를 반영해 감속하도록 C++로 구현했습니다. 양방향으로 15°, 30°, 45°, 60°씩 회전시켰을 때 **목표 각도의 90%에 도달하는 데 0.225~0.260초**가 걸렸습니다.

[설계와 시험 결과](https://github.com/oldprize47-SH/MotorControl) &nbsp; / &nbsp; [MATLAB 설계 코드](https://github.com/oldprize47-SH/MotorControl/blob/main/Gimbal_board/design.m#L78-L105) &nbsp; / &nbsp; [C++ 제어 코드](https://github.com/oldprize47-SH/MotorControl/blob/main/Gimbal_board/Motor_Implement/motor_Implement.cpp#L135-L149) &nbsp; / &nbsp; [실측 데이터](https://github.com/oldprize47-SH/MotorControl/tree/main/Gimbal_board/Degree_Control_Final)

<a id="drive"></a>

<a href="https://github.com/oldprize47-SH/EmbeddedControl#%EC%BB%A4%EB%B8%8C-%EC%A3%BC%ED%96%89-%EC%98%81%EC%83%81"><picture><source media="(max-width: 700px) and (prefers-reduced-motion: no-preference)" srcset="assets/portfolio/drive-mobile.webp"><source media="(min-width: 701px) and (prefers-reduced-motion: no-preference)" srcset="assets/portfolio/drive.webp"><source media="(max-width: 700px)" srcset="assets/portfolio/drive-mobile.png"><img src="assets/portfolio/drive.png" width="100%" alt="04. 선 추적 RC카와 자동 분리수거함. 커브 주행 시험과 조향 단계별 안쪽 모터 제어값. 직진 명령 대비 60%, 40%, 30%. C, STM32."></picture></a>

커브에서 안쪽 바퀴를 조금만 늦추면 차가 선을 벗어났고, 너무 늦추면 좌우로 흔들렸습니다. 두 적외선 센서의 값 차이에 따라 안쪽 모터의 출력을 세 단계로 조절하도록 C 코드를 작성했습니다. 팀원과 함께 트랙에서 단계별 출력을 조정해 수업 주행 대회에서 2위를 했습니다.

이듬해에는 **수업 조교**로 참여해 동료 조교와 함께 새 주행 과제를 설계했습니다. 실습 중 장치가 작동하지 않으면 학생들과 배선부터 점검하고 코드를 한 줄씩 실행해 보며 원인을 찾는 법을 지도했습니다.

[RC카 저장소](https://github.com/oldprize47-SH/EmbeddedControl) &nbsp; / &nbsp; [▶ 주행 영상](https://github.com/oldprize47-SH/EmbeddedControl#%EC%BB%A4%EB%B8%8C-%EC%A3%BC%ED%96%89-%EC%98%81%EC%83%81) &nbsp; / &nbsp; [조향 코드](https://github.com/oldprize47-SH/EmbeddedControl/blob/1fd194dc777eaf3526f685d54efeee88fada0314/LAB/LAB_RC_Final.c#L310-L335) &nbsp; / &nbsp; [새 주행 과제](https://ykkim.gitbook.io/ec/ec-course/projects/project-line-tracing-car)

<a href="https://www.youtube.com/watch?v=dkphMHEKzxE"><picture><source media="(max-width: 700px)" srcset="assets/portfolio/sorting-mobile.png"><img src="assets/portfolio/sorting.png" width="100%" alt="자동 분리수거함 시연 영상 열기. 페트병의 바코드를 인식한 뒤 분류문을 돌리고 페트병을 투입하는 과정."></picture></a>

같은 수업에서 캔, 페트, 비닐을 한 투입구로 받아 분류하는 시제품도 만들었습니다. 팀원이 바코드 인식을 맡았고, 저는 분류문과 투입구의 동작을 제어했습니다. 재활용품의 종류에 맞춰 스테퍼 모터로 분류문을 돌리고, 적외선 센서가 투입을 감지하면 서보 모터로 투입구를 닫았습니다.

[분류문 제어](https://github.com/oldprize47-SH/EmbeddedControl/blob/f68458d4d565b89ce0ea6caaeb6ee19a0b597feb/projects/recycling/firmware/board-1/app/main.c#L221-L245) &nbsp; / &nbsp; [투입구 제어](https://github.com/oldprize47-SH/EmbeddedControl/blob/f68458d4d565b89ce0ea6caaeb6ee19a0b597feb/projects/recycling/firmware/board-1/app/main.c#L270-L305) &nbsp; / &nbsp; [두 보드의 연동](https://github.com/oldprize47-SH/EmbeddedControl/tree/main/projects/recycling) &nbsp; / &nbsp; [▶ 시연 영상](https://www.youtube.com/watch?v=dkphMHEKzxE)

<a id="mouse"></a>

<a href="https://www.youtube.com/watch?v=VR9T6X-zanU"><picture><source media="(max-width: 700px) and (prefers-reduced-motion: no-preference)" srcset="assets/portfolio/mouse-mobile.webp"><source media="(min-width: 701px) and (prefers-reduced-motion: no-preference)" srcset="assets/portfolio/mouse.webp"><source media="(max-width: 700px)" srcset="assets/portfolio/mouse-mobile.png"><img src="assets/portfolio/mouse.png" width="100%" alt="05. 웹캠 기반 시선 추적 마우스. 웹캠 영상과 실제 포인터 경로를 바탕으로 D와 L을 입력하는 과정을 재구성했습니다. 팀 시연 영상 열기. Python, PyTorch."></picture></a>

일반 웹캠으로 사용자가 바라보는 곳을 추정해 마우스 포인터를 움직였습니다. 저는 눈 이미지 수집과 전처리, **FGI-Net 기반 시선 추정 모델의 구현과 학습, 평가**를 맡았습니다. 사용자별 좌표 보정은 함께 작업했고, 클릭과 화면 키보드는 팀원 김선우가 구현했습니다.

[저장소](https://github.com/oldprize47-SH/GazeMouse) &nbsp; / &nbsp; [모델 구조](https://github.com/oldprize47-SH/GazeMouse/blob/5f013a5df6bf61a6809cc4979f71086522dc8abe/fginet.py#L202-L234) &nbsp; / &nbsp; [평가 결과](https://github.com/oldprize47-SH/GazeMouse#%EA%B2%B0%EA%B3%BC) &nbsp; / &nbsp; [▶ 시연 영상](https://www.youtube.com/watch?v=VR9T6X-zanU)

<details>
<summary><strong>그 밖의 수업 과제와 자료 출처</strong></summary>

- [알고리즘 분석](https://github.com/oldprize47-SH/Algorithms)　C++ 과제 다섯 개와 경계 조건 회귀 테스트
- [운영체제](https://github.com/oldprize47-SH/OperatingSystems)　프로세스와 파이프, 읽기와 쓰기 동기화, 다중 스레드 파일 검색
- [영상처리](https://github.com/oldprize47-SH/ImageProcessing)　기어와 색상, 띠 형상, 차선의 특징을 찾는 OpenCV 실습
- [AI 실습](https://github.com/oldprize47-SH/AI)　주차별 노트북과 저장된 출력
- [리뷰 웹앱](https://github.com/oldprize47-SH/Ceneo) / [리뷰 분석](https://github.com/oldprize47-SH/CeneoAnalysis)　폴란드 교환학생 때 수업 예제를 따라 진행한 Flask와 Python 실습
- [축구 라인업 웹사이트](https://github.com/oldprize47-SH/Football)　HTML 페이지와 이미지 연결을 연습한 초기 웹 프로젝트

원본 사진 &nbsp; [RC카](https://raw.githubusercontent.com/oldprize47-SH/EmbeddedControl/70e9308721f19ce1d4a1ad7c8abea42b7eafc378/docs/results/rc-track.jpg) &nbsp; / &nbsp; [쿼드로터](https://raw.githubusercontent.com/oldprize47-SH/AutonomousDrone/bb8200138bb962874f00cfe7ec7642893de8add5/assets/drone-photos/drone_field_01.jpg) &nbsp; / &nbsp; [자세제어 시험 프레임](https://raw.githubusercontent.com/oldprize47-SH/Capstone/c5cef6680575ab5b12ed92193425c969ec1b17bf/docs/results/test-rig.jpg)

<sub>이전 저장소 이력에는 <code>oldprize47</code> 또는 <code>sangheon47</code> 계정이 사용됐습니다. 팀 기여와 수업 제공 자료의 출처는 각 저장소에 구분했으며, 일부 구현과 실험에는 AI 코딩 도구를 활용했습니다.</sub>

</details>

---

<a id="english"></a>

## Sang-Heon Park &nbsp; <sub>[한국어](#korean)</sub>

I studied electronic control engineering and computer science at Handong Global University. I design control systems and implement them on real hardware. I enjoy wiring up sensors and motors, testing how the system responds and refining the design. I'm interested in robotics, control engineering and embedded systems.

**01　[UAV impact-angle guidance and hardware implementation](https://github.com/oldprize47-SH/Capstone)**  
I was first author of our undergraduate thesis. My teammate and I combined bearing-based turn guidance with proportional navigation to control the approach angle without estimating time to go. We evaluated the effect of sensor bias in 2D simulations.

I worked out the equations of motion for the six-degree-of-freedom model. My teammate implemented the model in MATLAB and Simulink. We designed the pitch and yaw PD controllers together. I implemented the controllers in a PX4 module and built a [rotating test rig](https://github.com/oldprize47-SH/Capstone#test-rig). In [three ground tests](https://github.com/oldprize47-SH/Capstone#%EC%B4%88%EA%B8%B0-%EC%9E%90%EC%84%B8-%EC%9C%A0%EC%A7%80-%EC%8B%9C%EC%97%B0), the aircraft held its starting attitude, whether nearly upright or tilted to the left or right.

**02　[Quadrotor landing marker tracking](https://github.com/oldprize47-SH/AutonomousDrone)**  
I developed the vision subsystem on an eight-person team. I trained a detector on indoor and outdoor footage and [tracked features between detections](https://github.com/oldprize47-SH/AutonomousDrone/blob/bb8200138bb962874f00cfe7ec7642893de8add5/vision-system/vision/track_helipad.py#L81-L118) to estimate the marker's position relative to the aircraft. [Flight video](https://www.youtube.com/watch?v=GLonDTGTSmQ)

<details>
<summary>Vision test conditions</summary>

With the marker visible and the display disabled, the pipeline averaged 29.2 FPS including depth processing. This measures image processing rather than the rate of valid position updates. Repeatable precision landing was not achieved.

</details>

**03　[Gimbal position control](https://github.com/oldprize47-SH/MotorControl)**  
My teammate and I designed a controller to turn a gimbal head quickly while limiting overshoot. We compared two motor models with measured step responses. I [calculated the gains in MATLAB](https://github.com/oldprize47-SH/MotorControl/blob/main/Gimbal_board/design.m#L78-L105), checked the response in Simulink and implemented [position and rate feedback in C++](https://github.com/oldprize47-SH/MotorControl/blob/main/Gimbal_board/Motor_Implement/motor_Implement.cpp#L135-L149). Across eight tests, the gimbal reached 90% of its target angle in 225–260 ms. The largest overshoot was 1.96%.

**04　[Line-following RC car and automatic recycling bin](https://github.com/oldprize47-SH/EmbeddedControl)**  
I implemented manual driving and [line following](https://github.com/oldprize47-SH/EmbeddedControl/blob/1fd194dc777eaf3526f685d54efeee88fada0314/LAB/LAB_RC_Final.c#L310-L335) for an RC car. My teammate and I tuned the motor outputs in turns and placed second in our class race. A year later, I returned as a teaching assistant and co-designed a [new driving challenge](https://ykkim.gitbook.io/ec/ec-course/projects/project-line-tracing-car). In the original course I also controlled the [sorting gates](https://github.com/oldprize47-SH/EmbeddedControl/blob/f68458d4d565b89ce0ea6caaeb6ee19a0b597feb/projects/recycling/firmware/board-1/app/main.c#L221-L245) and [inlet](https://github.com/oldprize47-SH/EmbeddedControl/blob/f68458d4d565b89ce0ea6caaeb6ee19a0b597feb/projects/recycling/firmware/board-1/app/main.c#L270-L305) on an [automatic recycling bin](https://www.youtube.com/watch?v=dkphMHEKzxE).

**05　[Gaze Mouse](https://github.com/oldprize47-SH/GazeMouse)**  
I collected and preprocessed eye images, then implemented, trained and evaluated the [gaze estimation model](https://github.com/oldprize47-SH/GazeMouse/blob/5f013a5df6bf61a6809cc4979f71086522dc8abe/fginet.py#L202-L234). Sunwoo Kim implemented clicking and the on-screen keyboard. [Demo](https://www.youtube.com/watch?v=VR9T6X-zanU)

<details>
<summary><strong>Other coursework and credits</strong></summary>

- [Algorithms](https://github.com/oldprize47-SH/Algorithms)　Five C++ assignments with regression tests for selected edge cases
- [Operating systems](https://github.com/oldprize47-SH/OperatingSystems)　C exercises in processes, pipes, reader–writer synchronization and multithreaded file search
- [Image processing](https://github.com/oldprize47-SH/ImageProcessing)　OpenCV exercises on gears, colour, strip geometry and lane features
- [AI labs](https://github.com/oldprize47-SH/AI)　Weekly notebooks and saved outputs
- [Review web app](https://github.com/oldprize47-SH/Ceneo) / [Review analysis](https://github.com/oldprize47-SH/CeneoAnalysis)　Guided Flask and Python exercises during my exchange in Poland
- [Football lineup](https://github.com/oldprize47-SH/Football)　An early exercise in linking HTML pages and images

<sub>Earlier repository history uses <code>oldprize47</code> or <code>sangheon47</code>. Each repository identifies team contributions and course materials. AI coding tools supported parts of the implementation and experiments.</sub>

</details>
