# Minu Baek (백민우)

I study **AI that runs industrial processes safely and can explain its decisions**. My work covers process control, safe control, explainable AI, and foundation models for control, mostly for paper mills and chemical plants.

M.S. student at [Eco AI Lab](https://ecoailab.github.io/), Hanbat National University, advised by Prof. Sangkeum Lee<br />
국립한밭대학교 컴퓨터공학과 석사과정<br />
[Homepage](https://dovi0129.github.io/) · [Google Scholar](https://scholar.google.com/citations?user=ATNX478AAAAJ&hl=ko) · [bmw5779@o365.hanbat.ac.kr](mailto:bmw5779@o365.hanbat.ac.kr)

Since 2025: **29 papers** (6 as first author), including KDD 2027, IJCAI-ECAI 2026, and Applied Energy, and **6 awards**.

## Research

### Process control

I train reinforcement learning controllers for plants that run around the clock and compare them with PID and model predictive control. The main testbed is a digital twin of a paper machine, built from 11 months of operation and 687 production lots. I also work on chemical reactors, including how to switch from one product to the next.

Related: KICS Fall 2025 and Winter 2026 (first author), AAAI-27 (first author), [Applied Energy](https://doi.org/10.1016/j.apenergy.2026.128200)

### Safe control

A controller should be checked before it reaches the plant. I study how to find the conditions where it fails, how to reduce rare but costly failures, and when to hand control back to PID or MPC.

Related: KDD 2026 UDM talk (first author), KICS Summer 2026 Best Poster Paper Award (first author), [IJCAI-ECAI 2026](https://www.ijcai.org/proceedings/2026/718)

### Explainable AI

Operators need to know why an alarm or a control action appeared. I use SHAP to see which measurements a learned controller relies on, and language models to explain abnormal sensor records and answer operators' questions.

Related: KICS Fall 2025 and Winter 2026, papermaking assistant built with EUCLIDSOFT

### Foundation models for control

Forecasting the next sensor value is not enough for control. I study whether pretrained models can predict what changes when an operator takes a different action. This work is ongoing.

Related: [BatteryAgingFM](https://dovi0129.github.io/BatteryAgingFM/), which compares two charging schedules for the same battery

### Industrial anomaly detection

Plant and smart-meter records rarely come with fault labels. I study how to detect faults without them and whether synthetic anomalies really help.

Related: KDD 2027 Research Track, KICS Fall 2026

## Awards and activities

| Date | Award or activity |
|:--|:--|
| 2027.02 | Presenting a first-author student abstract at **AAAI-27** |
| 2026.11 | First-author talk at the KICS Fall Conference |
| 2026.09 | **Excellence Award**, 2026 Public Data Utilization Contest, for [Research Compass](https://github.com/dovi0129/research-compass) |
| 2026.08 | Talk at the **KDD 2026** UDM Workshop, Jeju |
| 2026.08 | **IJCAI-ECAI 2026** paper on certifying RL policies before deployment |
| 2026.06 | [**Best Poster Paper Award**](https://conf.kics.or.kr/2026f/supportInform#best), KICS Summer Conference, first author |
| 2026.06 | [**Best Paper Award**](https://www.hanbat.ac.kr/prog/bbsArticle/BBSMSTR_000000000055/view.do?mno=sub07_0404&nttId=B000000167395Yn3yL7p), KICS Winter Conference, second author |
| 2026.02 | First-author poster at the KICS Winter Conference |
| 2026.01 | Attended **AAAI-26** with a student abstract on quantum battery charging |
| 2025.11 | [**Excellence Award**](https://www.hanbat.ac.kr/prog/bbsArticle/BBSMSTR_000000000053/view.do?mno=sub07_0402&nttId=B000000161188Jw2pV3w), KICS Undergraduate Capstone Design Competition |
| 2025.10 | **Encouragement Prize**, Daejeon Creative Capstone Design Competition |
| 2025 | **Portfolio Competition Scholarship**, Department of Computer Engineering |

## Projects

- **[BatteryAgingFM](https://dovi0129.github.io/BatteryAgingFM/)** forecasts how two charging and operating schedules change the capacity of the same lithium-ion battery. Ongoing; code and weights are private.
- **[Research Compass](https://github.com/dovi0129/research-compass)** finds funded research projects close in meaning to a one-sentence topic, fully offline. Excellence Award, 2026 Public Data Utilization Contest.
- **[Yuseong Parking](https://github.com/dovi0129/yuseong-parking)** plans patrol routes from repeated illegal-parking reports. Entry to the 2026 National University Student Big Data Analysis Competition.
- **Papermaking assistant** answers operators' questions with RAG and a digital twin (React, FastAPI), built with EUCLIDSOFT in the 2026 ABC Bootcamp. Code is private.
- **Strawberry harvesting robot** (capstone 2025): [detection](https://github.com/dovi0129/strawberry-detection), [arm and gripper control](https://github.com/dovi0129/strawberry-harvest-ai), and [runtime bridge](https://github.com/dovi0129/harvest-runtime-bridge).

## Papers

### First author

- **Does Connectome Wiring Help a Recurrent Controller? A Test Against Typed Degree-Preserving Nulls**<br />
  AAAI-27, Student Abstract and Poster Program · [Edge lists](https://github.com/dovi0129/tw-typed-nulls)
- **Less Can Be Safer: Tail-Risk Reduction via Capacity-Constrained Policies in Industrial Reinforcement Learning**<br />
  KDD 2026, UDM Workshop, talk · [Program](https://sites.google.com/view/udmkdd26/home)
- **산업용 스마트미터 부하곡선의 월별 기록 연결가능성: 3개년 다업종 실증 분석**<br />
  KICS Fall 2026, talk
- **Conformal Prediction을 이용한 제지공정 수분 Surrogate의 보장률 검증: 영역별 불균형과 Mondrian CP 기반 해소**<br />
  KICS Summer 2026, Best Poster Paper Award
- **제지공정 강화학습 안전제어를 위한 데이터 기반 운전 영역 정량화 및 품질 영향 분석**<br />
  KICS Winter 2026
- **강화학습 기반 제지 공정 자율 운전: 초기 안정화 가속화 전략**<br />
  KICS Fall 2025

### Co-author

- **Validity Is Not Utility: Auditing Capacity, Selection, and Attribution in Synthetic Anomaly Supervision**<br />
  KDD 2027, Research Track, accepted
- **DEPLOY-RL: Active Boundary Discovery and Conservative Certification for Deployable Reinforcement Learning in Safety-Critical Continuous Processes**<br />
  IJCAI-ECAI 2026, AI4Tech Special Track · [Proceedings](https://www.ijcai.org/proceedings/2026/718)
- **Carbon-Conformal Manufacturing: Conformal Prediction-Guided Carbon Emission Optimization in Paper-Mill Energy Systems**<br />
  Applied Energy, Vol. 421, 2026 · [DOI](https://doi.org/10.1016/j.apenergy.2026.128200)
- **Multi-Stage Reinforcement Learning for Robust Charging of Quantum Batteries**<br />
  AAAI-26, Student Abstract · [DOI](https://doi.org/10.1609/aaai.v40i48.42264)

<details>
<summary>Four more AAAI-27 student abstracts and three workshop papers</summary>

- **Judge Now, Resolve Later: Deferred Resolution of Stage-Cue Timing Under Bursty Wearable Dropout**  
  Gihun Gil, **Minu Baek**, Yeojin Jang, Beomdo Park, Junseong Park and Sangkeum Lee  
  *AAAI-27 Student Abstract*

- **Preference-Conditioned Reinforcement Learning for the Robust–Coherent Ergotropy Trade-Off in Open Quantum Battery Charging**  
  Yeojin Jang, Beomdo Park, Junseong Park, **Minu Baek**, Gihun Gil and Sangkeum Lee  
  *AAAI-27 Student Abstract*

- **Where to Spend Measurement Shots: Structure-Aware Calibration and a Same-Shot Ergotropy Reward for Charging an Open Quantum Battery**  
  Beomdo Park, Junseong Park, Yeojin Jang, Gihun Gil, **Minu Baek** and Sangkeum Lee  
  *AAAI-27 Student Abstract*

- **Confidence Quality, Not Standalone Accuracy, Ranks Deferral Budgets in Neural Quantum Decoding**  
  Junseong Park, Beomdo Park, Yeojin Jang, Gihun Gil, **Minu Baek** and Sangkeum Lee  
  *AAAI-27 Student Abstract*

- **LLM Priors for Sample-Efficient Industrial Control in Digital-Twin Simulation**  
  Gihun Gil, **Minu Baek**, Yeojin Jang, Byounghoon Son, Junseong Park, Beomdo Park, Hyeonseok Jang, Minsung Jung and Sangkeum Lee  
  *AIDataSci@KDD 2026 · Accepted, Poster* · [Paper](https://usail-hkust.github.io/aidatasci/assets/papers/llm-priors-industrial-control.pdf)

- **Structured EXPLAIN Feedback Improves SQL Generation with a 4B SLM on Industrial Time-Series Data**  
  Byounghoon Son, Minsung Jung, Hyeonseok Jang, Beomdo Park, Gihun Gil, Junseong Park, **Minu Baek**, Yeojin Jang and Sangkeum Lee  
  *AIDataSci@KDD 2026 · Accepted, Poster* · [Paper](https://usail-hkust.github.io/aidatasci/assets/papers/structured-explain-feedback.pdf)

- **When Curriculum Becomes Critical: Automated Physics-Grounded Task Progressions for Open Quantum Control**  
  Junseong Park, Hyeonseok Jang, Beomdo Park, Yeojin Jang, **Minu Baek**, Gihun Gil, Byounghoon Son, Minsung Jung and Sangkeum Lee  
  *GLOW Workshop @ IJCAI 2026 · Poster* · [Lab Publications](https://ecoailab.github.io/publications/)

</details>

<details>
<summary>Twelve more domestic conference papers (KICS, IEIE)</summary>

- **센서 기반 무대 큐 정시성 판정기 설계를 위한 허용 창 결정과 결측 구조에 따른 성능 평가**  
  Gihun Gil, **Minu Baek**, Jio Yoo, Juhui Kim, Minseok Jeong, Haegeun Choi and Sangkeum Lee  
  *한국통신학회 2026 추계*

- **Q-learning 기반 선택적 정상 기준선 갱신을 통한 금속 산업 전력 이상탐지**  
  Juhui Kim, **Minu Baek**, Gihun Gil and Sangkeum Lee  
  *한국통신학회 2026 추계*

- **온라인 골격 동작 인식에서 사전학습 미세조정과 발행 잠금의 전달 검증: 인식 개선, 큐 비용과 경계 민감도의 분리 평가**  
  Jio Yoo, **Minu Baek**, Gihun Gil, Juhui Kim, Haegeun Choi, Minseok Jeong and Sangkeum Lee  
  *한국통신학회 2026 추계*

- **강화학습 기반 휴머노이드 로봇 손의 제어를 위한 학습 진행 기반 LLM 적응적 개입 스케줄링**  
  Sanghoon Choo, Jihwan Jeon, Giyong Nam, **Minu Baek** and Sangkeum Lee  
  *대한전자공학회 2026 하계 · 포스터*

- **LLM 의사결정과 강화학습 기반 Action Filtering을 활용한 제지공정 이상 대응 프레임워크**  
  Seoyoung Lee, Gihun Gil, Yeojin Jang, **Minu Baek**, Jio Yoo and Sangkeum Lee  
  *대한전자공학회 2026 하계 · 포스터*

- **산업 IoT 환경에서의 다중 엣지 오프로딩을 위한 강화학습 기법**  
  Yeojin Jang, Gihun Gil, **Minu Baek**, Seoyoung Lee, Jio Yoo and Sangkeum Lee  
  *한국통신학회 2026 하계*

- **LLM 지식 증류 경량 보상 모델을 활용한 제지 공정 자율 운전 강화학습 프레임워크**  
  길기훈, **백민우**, 장여진, 이서영, 유지오, 최진영, 도윤미, 이상금  
  *한국통신학회 2026 하계*

- **CLIP2FL 기반 Long-tail 연합학습을 위한 균형 지식 증류(BKD) 기법**  
  전준, **백민우**, 이상금  
  *한국통신학회 2026 동계*

- **제지 공정 강화학습에서 GMM 기반 OOD 감지와 계층적 안전 스위칭 정책의 CVaR 기반 위험 관리 효과 분석**  
  유지오, **백민우**, 길기훈, 이서영, 장여진, 이상금  
  *한국통신학회 2026 동계*

- **대규모 산업망의 QoS 보장을 위한 CVaR 기반 위험 민감 강화학습 라우팅 기법**  
  장여진, **백민우**, 길기훈, 이서영, 유지오, 이상금  
  *한국통신학회 2026 동계*

- **제지공정 시계열 데이터의 이상 원인 자동 해석을 위한 LLM 기반 설명 생성 모델 연구**  
  이서영, 장여진, 길기훈, **백민우**, 유지오, 이상금  
  *한국통신학회 2026 동계*

- **실시간 제지 공정 운영 효율화를 위한 LLM과 RAG기반 대화형 AI 어시스턴트 설계**  
  길기훈, 이서영, **백민우**, 유지오, 최진영, 도윤미, 이상금  
  *2025 한국통신학회 추계종합학술발표회, 포스터 발표*

</details>

## Skills

- **Machine learning:** Python, PyTorch, Gymnasium, Stable-Baselines3, d3rlpy, scikit-learn, XGBoost, LightGBM
- **Data analysis:** NumPy, Pandas, Matplotlib, Plotly
- **Robotics and systems:** ROS, CUDA, NVIDIA Jetson, Intel RealSense, Git

<details>
<summary>Activities & certifications</summary>

- **2026.08.09** KDD 2026 UDM Workshop 구두발표 (제주)

- **2026.06.17 ~ 2026.06.19** 한국통신학회 하계종합학술발표회 참가 (포스터 발표, 제주)

- **2026.03.06** 데이터분석 준전문가(ADsP) 취득

- **2026.02.05** 통신학회 아이디어 경진대회 참가  
  RL 기반 상황 인지형 적응형 시맨틱 전송 시스템

- **2026.02.04 ~ 2026.02.06** 한국통신학회 동계종합학술발표회 참가 (포스터 발표)

- **2026.01.21 ~ 2026.01.23** AAAI 2026 학회 참가

- **2025.07.07** 산학협력 프로젝트 참여  
  자율주행 주차로봇 운영 소프트웨어 성능 테스트 및 최적화

- **2024.01 ~ 2024.07** 소프트웨어 중심대학 SW특강 3회 (코딩테스트·알고리즘·정보보안)

</details>
