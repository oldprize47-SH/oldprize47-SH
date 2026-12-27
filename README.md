# 박상헌

[한국어](#korean) · [English](#english)

<a id="korean"></a>

## 한국어

한동대학교에서 전자제어공학과 컴퓨터공학을 전공했습니다. 임베디드 소프트웨어, 제어, 로보틱스 분야의 인턴과 신입 직무를 준비하고 있습니다.

센서와 모터를 연결해 장치를 만들고, 예상과 다르게 움직일 때 측정값과 코드를 하나씩 대조해 원인을 찾는 일을 좋아합니다.

### 주요 프로젝트

- [쿼드로터 착륙 표식 인식](https://github.com/oldprize47-SH/AutonomousDrone) 8인 팀에서 비전을 맡았습니다. 실내외에서 촬영한 영상으로 검출기를 학습하고, 검출 사이에는 [특징점을 추적](https://github.com/oldprize47-SH/AutonomousDrone/blob/bb8200138bb962874f00cfe7ec7642893de8add5/vision-system/vision/track_helipad.py#L81-L118)해 표식의 상대 위치를 갱신했습니다. 화면 출력을 끄고 깊이 계산까지 포함한 영상 처리 속도는 평균 29.2 FPS였습니다.

- [임베디드 제어](https://github.com/oldprize47-SH/EmbeddedControl) RC카의 수동 조종과 [선 추적 코드](https://github.com/oldprize47-SH/EmbeddedControl/blob/1fd194dc777eaf3526f685d54efeee88fada0314/LAB/LAB_RC_Final.c#L310-L335)를 작성했습니다. 팀원과 함께 커브에서 좌우 모터의 출력 차이를 조정해 수업 자동 주행 레이스에서 2위를 했습니다. [자동 분리수거함](https://www.youtube.com/watch?v=dkphMHEKzxE)에서는 분류 정보를 받아 분류문과 투입구를 제어했습니다.

- [짐벌 위치제어](https://github.com/oldprize47-SH/MotorControl) 팀원과 함께 모터 응답을 측정하고 [모델을 비교](https://github.com/oldprize47-SH/MotorControl/blob/7cd08d1747c885a2809197501a29988b6b77a636/Gimbal_board/chan.m#L27-L103)해 위치제어기를 설계했습니다. 목표 각도와 회전 방향을 바꿔 가며 시험한 여덟 조건 모두 0.3초 안에 목표 각도의 90%에 도달했습니다.

- [시선 추적 마우스](https://github.com/oldprize47-SH/GazeMouse) 눈 이미지 수집과 전처리부터 [시선 추정 모델](https://github.com/oldprize47-SH/GazeMouse/blob/5f013a5df6bf61a6809cc4979f71086522dc8abe/fginet.py#L202-L234) 구현, 학습과 평가까지 맡았습니다. 클릭 기능과 화면 키보드는 팀원 김선우가 구현했습니다.

- [무인기 졸업연구](https://github.com/oldprize47-SH/Capstone) 6자유도 동역학 모델과 PX4 자세제어 모듈을 구현하고 [시험 프레임](https://github.com/oldprize47-SH/Capstone#%EC%8B%9C%ED%97%98-%ED%94%84%EB%A0%88%EC%9E%84-%EC%84%A4%EA%B3%84)을 제작했습니다. 졸업 발표에서는 프레임에 장착한 기체가 기준 자세로 돌아오는 동작을 시연했습니다.

### 기타 실습 기록

- [알고리즘 분석](https://github.com/oldprize47-SH/Algorithms): C++ 과제 다섯 개와 일부 경계 조건의 회귀 테스트.

- [운영체제 실습](https://github.com/oldprize47-SH/OperatingSystems): C로 작성한 프로세스, 파이프, 읽기·쓰기 동기화와 스레드 파일 검색 실습.

- [영상처리 실습](https://github.com/oldprize47-SH/ImageProcessing): 기어·색상·띠 형상·차선의 영상 특징을 다루는 OpenCV 실습.

- [AI·데이터 분석 실습](https://github.com/oldprize47-SH/AI): 주차별 노트북과 저장된 출력.

- [상품 리뷰 웹 애플리케이션](https://github.com/oldprize47-SH/Ceneo)과 [데이터 분석](https://github.com/oldprize47-SH/CeneoAnalysis)은 폴란드 교환학생 때 수업 예제를 따라 진행한 Flask와 Python 실습입니다.

- [축구 라인업 웹사이트](https://github.com/oldprize47-SH/Football): HTML 페이지와 이미지 연결을 연습한 초기 웹 프로젝트.

이전 저장소 이력에는 `oldprize47` 또는 `sangheon47` 계정이 사용됐습니다. 팀 기여와 수업 제공 자료의 출처는 각 저장소에 구분했으며, 일부 구현과 실험에는 AI 코딩 도구를 활용했습니다.

---

<a id="english"></a>

## English

**Sang-Heon Park**

I studied electronic control engineering and computer science at Handong Global University. I am looking for internships and entry-level roles in embedded software, control and robotics.

I enjoy building devices with sensors and motors. When they behave unexpectedly, I trace the cause by comparing measurements with the control code.

### Selected projects

- [Quadrotor landing marker tracking](https://github.com/oldprize47-SH/AutonomousDrone) I developed the vision subsystem on an eight-person team. I trained a detector on indoor and outdoor footage and [tracked features between detections](https://github.com/oldprize47-SH/AutonomousDrone/blob/bb8200138bb962874f00cfe7ec7642893de8add5/vision-system/vision/track_helipad.py#L81-L118). With the display off, the pipeline averaged 29.2 FPS including depth processing.

- [Embedded control](https://github.com/oldprize47-SH/EmbeddedControl) I implemented manual driving and [line following](https://github.com/oldprize47-SH/EmbeddedControl/blob/1fd194dc777eaf3526f685d54efeee88fada0314/LAB/LAB_RC_Final.c#L310-L335) for our RC car. My teammate and I tuned the motor outputs through turns and placed second in the course race. I also controlled the sorting gate and inlet on our [automatic recycling bin](https://www.youtube.com/watch?v=dkphMHEKzxE).

- [Gimbal position control](https://github.com/oldprize47-SH/MotorControl) My teammate and I measured motor responses, [compared models](https://github.com/oldprize47-SH/MotorControl/blob/7cd08d1747c885a2809197501a29988b6b77a636/Gimbal_board/chan.m#L27-L103), designed a controller and tested it on the gimbal. It reached 90% of the target angle in under 0.3 seconds in all eight tests.

- [Gaze Mouse](https://github.com/oldprize47-SH/GazeMouse) I collected and preprocessed eye images, then implemented, trained and evaluated the [gaze estimation model](https://github.com/oldprize47-SH/GazeMouse/blob/5f013a5df6bf61a6809cc4979f71086522dc8abe/fginet.py#L202-L234). Sunwoo Kim implemented clicking and the on-screen keyboard.

- [UAV capstone](https://github.com/oldprize47-SH/Capstone) I built a six-degree-of-freedom model and a [rotating test rig](https://github.com/oldprize47-SH/Capstone#test-rig), and implemented an attitude control module in PX4. We demonstrated attitude recovery on the ground rig at our capstone presentation.

### Other coursework

- [Algorithm Analysis](https://github.com/oldprize47-SH/Algorithms): five C++ coursework programs and regression tests for selected boundary cases.

- [Operating Systems Labs](https://github.com/oldprize47-SH/OperatingSystems): process, pipe, reader/writer and threaded file-search exercises in C.

- [Image Processing Labs](https://github.com/oldprize47-SH/ImageProcessing): OpenCV exercises involving gear geometry, colour regions, strip shape and lane features.

- [AI and Data Analysis Labs](https://github.com/oldprize47-SH/AI): weekly notebooks and saved outputs.

- [Product Review Web App](https://github.com/oldprize47-SH/Ceneo) and [Product Review Analysis](https://github.com/oldprize47-SH/CeneoAnalysis) were guided Flask and Python exercises during my exchange in Poland.

- [Football Lineup Website](https://github.com/oldprize47-SH/Football): an early HTML project connecting pages and images.

Earlier repository history uses `oldprize47` or `sangheon47`. Team contributions and course material are identified in each repository. AI coding tools supported parts of my implementation and experiments.
