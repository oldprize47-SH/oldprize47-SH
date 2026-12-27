# <a id="korean"></a>박상헌 &nbsp; Sang-Heon Park

한동대학교에서 전자제어공학과 컴퓨터공학을 전공했습니다. &nbsp; [English](#english)

센서와 모터를 연결해 장치를 만들고, 예상과 다르게 움직이면 측정값과 코드를 대조해 원인을 찾는 일을 좋아합니다.  
로봇 제어와 임베디드 소프트웨어 분야의 인턴과 신입 직무를 찾고 있습니다.

<p align="center">
  <a href="https://github.com/oldprize47-SH/AutonomousDrone"><img src="https://raw.githubusercontent.com/oldprize47-SH/AutonomousDrone/bb8200138bb962874f00cfe7ec7642893de8add5/assets/drone-photos/drone_field_01.jpg" width="28%" alt="실외 시험에 사용한 기체"></a>
  <a href="https://github.com/oldprize47-SH/EmbeddedControl"><img src="https://raw.githubusercontent.com/oldprize47-SH/EmbeddedControl/70e9308721f19ce1d4a1ad7c8abea42b7eafc378/docs/results/rc-track.jpg" width="42%" alt="RC카 선 추적 시험"></a>
  <a href="https://github.com/oldprize47-SH/Capstone"><img src="https://raw.githubusercontent.com/oldprize47-SH/Capstone/c5cef6680575ab5b12ed92193425c969ec1b17bf/docs/results/test-rig.jpg" width="24.5%" alt="자세제어 시험 프레임"></a>
</p>

<p align="center">
  <sub>쿼드로터 &nbsp; / &nbsp; 선 추적 RC카 &nbsp; / &nbsp; 자세제어 시험 프레임</sub>
</p>

## 주요 프로젝트

### [쿼드로터 착륙 표식 인식](https://github.com/oldprize47-SH/AutonomousDrone)

8인 팀에서 착륙 표식 인식을 담당했습니다. 직접 촬영한 실내외 영상으로 검출기를 학습하고, 검출 사이에는 특징점을 추적해 표식의 상대 위치를 갱신했습니다.

<sub>Python, OpenCV, RealSense</sub> &emsp; [추적 코드](https://github.com/oldprize47-SH/AutonomousDrone/blob/bb8200138bb962874f00cfe7ec7642893de8add5/vision-system/vision/track_helipad.py#L81-L118) &nbsp; / &nbsp; [비전 시험 결과](https://github.com/oldprize47-SH/AutonomousDrone#%EA%B8%B0%EB%A1%9D%EB%90%9C-%EA%B2%B0%EA%B3%BC%EC%99%80-%ED%95%9C%EA%B3%84) &nbsp; / &nbsp; [비행 영상](https://www.youtube.com/watch?v=GLonDTGTSmQ)

<details>
<summary>영상 처리 속도와 측정 조건</summary>

표식이 보이는 구간에서 화면 출력을 끄고 깊이 계산까지 포함해 측정한 영상 처리 속도는 평균 29.2 FPS였습니다. 검출기를 별도 프로세스에서 실행하고, 다음 검출 결과가 나올 때까지 LK Optical Flow로 특징점을 추적했습니다.

</details>

### [선 추적 RC카와 자동 분리수거함](https://github.com/oldprize47-SH/EmbeddedControl)

RC카의 수동 조종과 선 추적 코드를 작성했습니다. 팀원과 함께 커브에서 안쪽 바퀴의 출력을 세 단계로 조절해 수업 주행 대회에서 2위를 했습니다. 자동 분리수거함에서는 분류문과 투입구를 제어했습니다.

<sub>C, STM32</sub> &emsp; [조향 코드](https://github.com/oldprize47-SH/EmbeddedControl/blob/1fd194dc777eaf3526f685d54efeee88fada0314/LAB/LAB_RC_Final.c#L310-L335) &nbsp; / &nbsp; [분리수거함 구현](https://github.com/oldprize47-SH/EmbeddedControl/tree/main/projects/recycling) &nbsp; / &nbsp; [시연 영상](https://www.youtube.com/watch?v=dkphMHEKzxE)

### [무인기 자세제어와 시험 프레임](https://github.com/oldprize47-SH/Capstone)

졸업연구에서 6자유도 동역학 모델과 PX4 자세제어 모듈을 구현했습니다. 기체의 무게중심을 고려해 회전축을 정하고, 직접 제작한 프레임에서 기체가 기준 자세로 복귀하는 동작을 시연했습니다.

<sub>C++, PX4, MATLAB</sub> &emsp; [프레임 설계](https://github.com/oldprize47-SH/Capstone#%EC%8B%9C%ED%97%98-%ED%94%84%EB%A0%88%EC%9E%84-%EC%84%A4%EA%B3%84) &nbsp; / &nbsp; [모의실험과 지상 시험](https://github.com/oldprize47-SH/Capstone#%EA%B2%B0%EA%B3%BC%EC%99%80-%ED%99%95%EC%9D%B8-%EB%B2%94%EC%9C%84)

### [짐벌 위치제어](https://github.com/oldprize47-SH/MotorControl)

팀원과 모터의 계단 응답을 측정해 실측값에 더 가까운 1차 각속도 모델을 골랐습니다. 이 모델로 설계한 위치제어기를 짐벌에 적용한 결과, 여덟 조건 모두 0.3초 안에 목표 각도의 90%에 도달했습니다.

<sub>MATLAB, Simulink</sub> &emsp; [모델 식별 코드](https://github.com/oldprize47-SH/MotorControl/blob/7cd08d1747c885a2809197501a29988b6b77a636/Gimbal_board/chan.m#L27-L103) &nbsp; / &nbsp; [실측 그래프](https://github.com/oldprize47-SH/MotorControl#%EC%A7%90%EB%B2%8C-%EC%9C%84%EC%B9%98%EC%A0%9C%EC%96%B4-%EC%8B%9C%ED%97%98)

### [시선 추적 마우스](https://github.com/oldprize47-SH/GazeMouse)

눈 이미지를 수집하고 전처리한 뒤, 시선이 향하는 화면 좌표를 추정하는 모델을 구현했습니다. 모델 학습과 평가도 맡았습니다. 팀원 김선우는 클릭 기능과 화면 키보드를 구현했습니다.

<sub>Python, PyTorch</sub> &emsp; [모델 구조](https://github.com/oldprize47-SH/GazeMouse/blob/5f013a5df6bf61a6809cc4979f71086522dc8abe/fginet.py#L202-L234) &nbsp; / &nbsp; [평가 결과](https://github.com/oldprize47-SH/GazeMouse#%EA%B2%B0%EA%B3%BC) &nbsp; / &nbsp; [시연 영상](https://www.youtube.com/watch?v=VR9T6X-zanU)

<details>
<summary><strong>그 밖의 수업 과제와 자료 출처</strong></summary>

- [알고리즘 분석](https://github.com/oldprize47-SH/Algorithms)　C++ 과제 다섯 개와 경계 조건 회귀 테스트
- [운영체제](https://github.com/oldprize47-SH/OperatingSystems)　프로세스와 파이프, 읽기와 쓰기 동기화, 다중 스레드 파일 검색
- [영상처리](https://github.com/oldprize47-SH/ImageProcessing)　기어와 색상, 띠 형상, 차선의 특징을 찾는 OpenCV 실습
- [AI 실습](https://github.com/oldprize47-SH/AI)　주차별 노트북과 저장된 출력
- [리뷰 웹앱](https://github.com/oldprize47-SH/Ceneo) / [리뷰 분석](https://github.com/oldprize47-SH/CeneoAnalysis)　폴란드 교환학생 때 수업 예제를 따라 진행한 Flask와 Python 실습
- [축구 라인업 웹사이트](https://github.com/oldprize47-SH/Football)　HTML 페이지와 이미지 연결을 연습한 초기 웹 프로젝트

<sub>이전 저장소 이력에는 <code>oldprize47</code> 또는 <code>sangheon47</code> 계정이 사용됐습니다. 팀 기여와 수업 제공 자료의 출처는 각 저장소에 구분했으며, 일부 구현과 실험에는 AI 코딩 도구를 활용했습니다.</sub>

</details>

<a id="english"></a>

## Sang-Heon Park &nbsp; <sub>[한국어](#korean)</sub>

I studied electronic control engineering and computer science at Handong Global University. I enjoy building systems that connect sensors and motors, then tracing unexpected behaviour back to measurements and code. I'm looking for internships and entry-level roles in robotics, controls and embedded software.

**[Quadrotor landing marker tracking](https://github.com/oldprize47-SH/AutonomousDrone)**  
I developed the vision subsystem on an eight-person team. I trained a detector on indoor and outdoor footage and [tracked features between detections](https://github.com/oldprize47-SH/AutonomousDrone/blob/bb8200138bb962874f00cfe7ec7642893de8add5/vision-system/vision/track_helipad.py#L81-L118) to estimate the marker's position relative to the aircraft. [Flight video](https://www.youtube.com/watch?v=GLonDTGTSmQ)

<details>
<summary>Vision test conditions</summary>

With the marker visible and the display disabled, the pipeline averaged 29.2 FPS including depth processing. This measures image processing rather than the rate of valid position updates. Repeatable precision landing was not achieved.

</details>

**[Embedded control](https://github.com/oldprize47-SH/EmbeddedControl)**  
I implemented manual driving and [line following](https://github.com/oldprize47-SH/EmbeddedControl/blob/1fd194dc777eaf3526f685d54efeee88fada0314/LAB/LAB_RC_Final.c#L310-L335) for an RC car. My teammate and I tuned the motor outputs in turns and placed second in our class race. I also controlled the sorting gate and inlet on an [automatic recycling bin](https://www.youtube.com/watch?v=dkphMHEKzxE).

**[Gimbal position control](https://github.com/oldprize47-SH/MotorControl)**  
My teammate and I measured motor responses, [compared models](https://github.com/oldprize47-SH/MotorControl/blob/7cd08d1747c885a2809197501a29988b6b77a636/Gimbal_board/chan.m#L27-L103) and designed a position controller. In all eight hardware tests, the gimbal reached 90% of the target angle in under 0.3 seconds.

**[UAV capstone](https://github.com/oldprize47-SH/Capstone)**  
I built a six-degree-of-freedom model, implemented a PX4 attitude controller and built a [rotating test rig](https://github.com/oldprize47-SH/Capstone#test-rig). We demonstrated attitude recovery on the ground rig.

**[Gaze Mouse](https://github.com/oldprize47-SH/GazeMouse)**  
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
