# 에지 AI 기술 동향

> 본 문서는 강의자료 **「에지 AI 기술 동향」**을 바탕으로 정리한 GitHub Wiki이다.  
> 강의자료의 구성과 용어를 유지하면서, 핵심 개념·구조·하드웨어·소프트웨어·모델 경량화·물리보안 적용 흐름을 중심으로 정리하였다.

---

## 1. 학습 목표

이번 강의에서는 AI의 처리 위치가 기존의 Cloud 중심 구조에서 Edge 및 On-Device 방향으로 이동하는 배경을 이해하고, 물리보안 환경에서 Edge AI가 갖는 의미를 살펴본다.

주요 학습 내용은 다음과 같다.

- AI 처리 위치의 변화
- Cloud AI, Edge AI, On-Device AI의 차이
- 물리보안에서 Edge AI가 중요한 이유
- Edge AI 시스템의 기본 구조
- Edge AI의 핵심 하드웨어인 SoC와 NPU
- Edge AI 소프트웨어 스택과 모델 최적화
- 모델 경량화 기법
- TOPS와 실제 성능의 관계
- 객체 탐지에서 VLM·Agentic AI·Physical AI로 이어지는 발전 과정
- 실제 산업 현장의 Edge AI 적용 사례
- Edge AI 도입 시 판단해야 할 요소

---

# 2. 에지 AI 기술의 전체 흐름

에지 AI의 발전은 단순히 **AI가 실행되는 위치가 변하는 것**에 그치지 않는다.  
강의자료에서는 AI의 배치 위치와 기능이 동시에 발전하고 있음을 보여준다.

## 2.1 AI 실행 위치의 변화

```text
Cloud AI
   ↓
Edge AI
   ↓
On-Device AI
```

- **Cloud AI**: 대규모 연산을 데이터센터에서 수행
- **Edge AI**: 현장 가까운 Gateway 또는 Server에서 AI 처리
- **On-Device AI**: 카메라·단말 등 장치 내부에서 AI 직접 실행

## 2.2 AI 기능의 변화

```text
Detection
   ↓
Multimodal / VLM
   ↓
Agentic AI
   ↓
Physical AI
```

기존 AI가 **“무엇이 있는가?”를 탐지**하는 수준이었다면 이후에는 **상황과 맥락을 이해하고, 판단과 계획을 수행하며, 실제 행동과 제어까지 수행하는 방향**으로 발전한다.

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/507ffd62-bab3-487d-b574-88c5a83e7384" />
> `Cloud AI → Edge AI → On-Device AI`와 `Detection → Multimodal/VLM → Agentic AI → Physical AI`가 함께 나타난 전체 흐름 그림

---

# 3. AI 처리 위치의 변화

기존 Cloud 중심 AI 구조에서는 카메라와 센서에서 발생한 데이터를 네트워크를 통해 Cloud로 전송한 뒤 AI 분석을 수행한다.

```text
Camera / Sensor
      ↓
   Network
      ↓
 Data Center / Cloud
      ↓
   AI 처리
```

이 구조는 대규모 학습과 분석에는 적합하지만 다음과 같은 문제를 가질 수 있다.

- 대역폭 사용량 증가
- 네트워크 지연 발생
- 개인정보 및 보안 이슈
- 네트워크 장애 시 서비스 의존성 증가

Edge 중심 구조에서는 AI가 데이터가 발생하는 현장 가까이 이동한다.

```text
Camera / Sensor
      ↓
 Edge AI 장치
      ↓
현장 실시간 처리
      ↓
이벤트 / 메타데이터만 전송
```

핵심 변화는 다음과 같이 정리할 수 있다.

> **데이터를 AI가 있는 곳으로 보내는 구조 → AI를 데이터가 발생하는 곳으로 가져가는 구조**

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/e9745da5-572a-4b71-b8b6-ced5f94827d5" />
> 기존 Cloud 중심 구조와 Edge 중심 구조를 비교한 그림

---

# 4. Cloud AI, Edge AI, On-Device AI

| 구분 | Cloud AI | Edge AI | On-Device AI |
| --- | --- | --- | --- |
| 실행 위치 | 데이터센터 | 현장 Gateway / Server | 카메라·단말 |
| AI 규모 | 대형 모델 | 중·소형 모델 | 경량·최적화 모델 |
| 네트워크 의존 | 높음 | 낮음 | 매우 낮음 |
| 응답 지연 | 상대적으로 큼 | 낮음 | 매우 낮음 |
| 데이터 이동 | 많음 | 감소 | 최소화 |
| 대표 용도 | 대규모 학습·분석 | 현장 영상 분석 | Camera AI, Robot |

Cloud는 대규모 학습과 통합 분석에 적합하고, Edge는 현장의 실시간 판단에 적합하며, On-Device는 장치 자체의 즉각적인 처리에 적합하다.

따라서 이들은 경쟁 관계라기보다 업무 특성에 따라 서로 다른 역할을 담당하는 구조로 이해할 수 있다.

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/9708cd40-73fa-4a9e-abb5-47136d879d25" />

---

# 5. 물리보안에서 Edge AI가 중요한 이유

강의자료에서는 물리보안에서 Edge AI가 중요한 이유를 네 가지로 설명한다.

## 5.1 실시간성
침입, 화재, 쓰러짐 등 보안 이벤트는 즉시 대응해야 한다. 현장에서 바로 분석하면 응답 지연을 줄일 수 있다.

## 5.2 대규모 영상 데이터
CCTV는 지속적으로 대용량 영상을 생성한다. 모든 영상을 Cloud로 전송하기보다 현장에서 분석하고 필요한 이벤트만 전송하는 방식이 효율적이다.

## 5.3 개인정보 보호
원본 영상이 외부로 이동하지 않고 현장에서 분석되면 개인정보 노출 가능성을 줄일 수 있다.

## 5.4 네트워크 독립성
네트워크 장애가 발생해도 현장 Edge 장치가 계속 분석을 수행할 수 있다.

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/a6821fb2-99e5-4911-8b6a-6ed70ce48d18" />

---

# 6. Edge AI 시스템 기본 구조

```text
Camera / Sensor
       ↓
Edge AI Device
       ↓
AI Runtime
       ↓
AI Models
       ↓
Application
```

## 6.1 Camera / Sensor
현장의 데이터를 입력받는다.

- CCTV
- 열화상 카메라
- 레이더
- 각종 Sensor

## 6.2 Edge AI Device
현장에서 AI 연산을 수행하는 하드웨어이다.

## 6.3 AI Runtime
AI 모델을 실제 하드웨어에서 실행하기 위한 환경이다.

- ONNX Runtime
- TensorRT
- HailoRT
- Rockchip RKNN

## 6.4 AI Models
실제 추론 기능을 수행한다.

- Detection
- Tracking
- Pose
- VLM

## 6.5 Application
AI 결과를 실제 서비스와 연결한다.

- Alarm
- Search
- Control
- Monitoring

따라서 Edge AI는 다음 요소의 결합으로 이해할 수 있다.

```text
센서 + SoC/NPU + Runtime + AI 모델 + 응용 SW
```

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/835b6b37-10aa-42bc-b684-6f66039f2c76" />

---

# 7. Edge AI 핵심 하드웨어 — SoC와 NPU

Edge AI 장치는 제한된 크기와 전력 환경에서 AI를 실행해야 하므로 다양한 연산 기능이 하나의 칩에 통합된 **SoC(System on Chip)**가 사용된다.

SoC의 주요 구성:

- **CPU**: 제어 및 범용 연산
- **GPU**: 그래픽 및 병렬 연산
- **NPU**: AI 추론 전용 연산
- **ISP**: 이미지 신호 처리
- **Video Codec**: 영상 압축·해제
- **Memory Controller**
- **Interconnect**

NPU는 Tensor 및 Matrix 연산 등 딥러닝 추론에 필요한 연산을 효율적으로 처리한다.

하지만 NPU의 TOPS 수치만으로 Edge AI 하드웨어를 평가할 수는 없다.

함께 고려할 항목:

- Memory
- Power
- Thermal
- Codec
- SDK
- Secure Boot
- OTA
- Monitoring

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/9d0bab2c-873f-4e87-b4e3-e198cc5f3635" />

---

# 8. Edge AI 하드웨어와 모델의 진화

## 8.1 하드웨어 진화

```text
CPU
 ↓
GPU
 ↓
NPU
 ↓
Transformer / GenAI 최적화 Edge Platform
```

## 8.2 AI 모델 진화

```text
CNN / YOLO
    ↓
Transformer
    ↓
LLM
    ↓
VLM
    ↓
Multimodal / Agentic AI
```

물리보안 AI도 객체 탐지 FPS 중심에서 현장 VLM 및 생성형 AI를 실행하는 방향으로 확대되고 있다.

<img width="700" height="=400" alt="image" src="https://github.com/user-attachments/assets/2e0c527c-05ac-424f-8573-d402d16dc2f5" />

---

# 9. Edge AI 하드웨어 후보군

강의자료에서는 Edge AI 하드웨어 후보로 다음 플랫폼을 제시한다.

## 9.1 NVIDIA Jetson
- 고성능 AI 가속
- CUDA
- TensorRT
- VLM / 멀티모달 확장

## 9.2 Raspberry Pi + Hailo
- 저전력
- 비교적 낮은 비용
- Hailo AI 가속
- YOLO / CV 활용
- PoC 및 실습에 활용 가능

## 9.3 Orange Pi
- Rockchip 계열 SoC
- NPU 활용
- 다양한 인터페이스
- 가성비 중심

## 9.4 ODROID
- Embedded 활용
- PoC 및 제품화 검토
- 산업용 응용 가능

강의자료에서 강조하는 핵심은 다음과 같다.

> **모델은 바꿀 수 있어도 플랫폼은 프로젝트의 성공을 결정한다.**

> 📷 **이미지 삽입 권장 — 강의자료 p.10**  
> NVIDIA Jetson / Raspberry Pi+Hailo / Orange Pi / ODROID 후보군

---

# 10. Edge AI 하드웨어 비교와 선택

하드웨어를 평가할 때 단순 TOPS 외에도 실제 모델 벤치마크와 SDK 생태계를 함께 봐야 한다.

## 10.1 PoC / 알고리즘 검증
- 빠른 프로토타이핑
- 다양한 SDK 및 예제 활용
- 모델 변환 및 성능 검증

## 10.2 제품화
- 장기 공급
- 동작 온도
- EMC
- Secure Boot
- OTA
- SDK 유지보수
- BSP
- 인증

핵심 기준:

> **가장 높은 TOPS가 아니라 안정적으로 제품화 가능한 플랫폼을 선택해야 한다.**

> 📷 **이미지 삽입 권장 — 강의자료 p.11**  
> Edge AI 하드웨어 후보군 비교표
>
> 📷 **이미지 삽입 권장 — 강의자료 p.12**  
> PoC/알고리즘 검증과 제품화의 선택 기준 비교

---

# 11. Edge AI 소프트웨어 스택

PC에서 학습한 모델이 NPU에서 그대로 동작하는 것은 아니다.

```text
PyTorch / TensorFlow
        ↓
      AI Model
        ↓
       ONNX
        ↓
Optimization / Compiler
        ↓
      Runtime
        ↓
    Edge Device
```

## 11.1 AI Framework
- PyTorch
- TensorFlow

## 11.2 ONNX
서로 다른 Framework와 Runtime 사이에서 모델을 교환하기 위한 형식이다.

## 11.3 Optimization / Compiler
하드웨어에 맞게 모델을 변환하고 최적화한다.

- TensorRT
- Hailo Compiler
- RKNN Toolkit
- Vendor SDK

## 11.4 Runtime
최적화한 모델을 Edge Device에서 실행한다.

- TensorRT Runtime
- HailoRT
- RKNN
- ONNX Runtime

> 📷 **이미지 삽입 권장 — 강의자료 p.13**  
> PyTorch/TensorFlow → ONNX → Compiler → Runtime → Edge Device 흐름

---

# 12. Edge AI 모델 경량화

Edge 환경에서는 제한된 Memory, Power, Thermal 조건을 고려해야 하므로 모델 경량화가 중요하다.

## 12.1 Quantization
정밀도를 낮춰 모델 크기와 연산량을 줄인다.

```text
FP32 → FP16 → INT8 → INT4
```

## 12.2 Pruning
중요도가 낮은 Weight 또는 Channel을 제거한다.

## 12.3 Knowledge Distillation
큰 Teacher 모델의 지식을 작은 Student 모델에 전달한다.

## 12.4 Architecture Optimization
처음부터 효율적인 모델 구조를 선택한다.

강의자료 예시:

- MobileNet
- YOLO Nano
- Small VLM

최종 목표:

```text
Memory ↓
Latency ↓
Power ↓
Accuracy 유지
```

> 📷 **이미지 삽입 권장 — 강의자료 p.14**  
> Quantization / Pruning / Knowledge Distillation / Architecture Optimization 비교

---

# 13. TOPS와 실제 성능

TOPS는 하드웨어의 AI 연산 성능을 표현하는 지표이지만, 이것만으로 실제 성능을 판단하면 안 된다.

```text
Model
× Precision
× NPU Architecture
× Memory Bandwidth
× Compiler
× Runtime
× Input Resolution
= Real Performance
```

실제 평가 항목:

- FPS
- Latency
- Accuracy
- Memory
- Power
- Temperature

또한 INT8·INT4·FP16 TOPS와 NPU-only·CPU+GPU+NPU Combined TOPS는 직접 비교하면 안 된다.

> **Chip Spec보다 실제 사용할 모델의 Benchmark가 중요하다.**

> 📷 **이미지 삽입 권장 — 강의자료 p.15**  
> TOPS와 실제 성능의 관계

---

# 14. 물리보안 Edge AI 적용의 세대별 발전

강의자료에서는 적용 기술 발전을 4단계로 구분한다.

## 14.1 적용 1세대 — 객체 탐지

```text
CCTV Camera
    ↓
Object Detection
    ↓
Tracking
    ↓
ROI / Line Crossing Rule
    ↓
Alarm
```

적용 예시:

- 침입 탐지
- 차량 탐지
- 사람 수 계산
- PPE 탐지
- 화재 / 연기 탐지

> 📷 **이미지 삽입 권장 — 강의자료 p.16**  
> 객체 탐지 → Tracking → ROI/Rule → Alarm

## 14.2 적용 2세대 — 행동과 상황 분석

단순히 사람이 있는지를 판단하는 것에서 **사람이 무엇을 하고 있는지** 이해하는 방향으로 확장된다.

예시:

- 이동 추적
- 넘어짐 감지
- 싸움 감지
- 배회 감지
- 제한구역 접근 감지

```text
Object Detection
      ↓
Event Understanding
```

> 📷 **이미지 삽입 권장 — 강의자료 p.17**  
> Object Detection과 Event Understanding 비교

## 14.3 적용 3세대 — 단일 영상에서 멀티모달로

다음과 같은 다양한 Sensor 정보를 융합한다.

- RGB Camera
- Thermal
- Radar
- Audio
- Location
- Biometric
- 환경 Sensor

```text
여러 Sensor
    ↓
Multimodal Edge AI
    ↓
Context-aware Risk Analysis
```

> **현장 맥락은 하나의 센서가 아니라 여러 데이터의 조합으로 이해한다.**

> 📷 **이미지 삽입 권장 — 강의자료 p.18**  
> Multimodal Edge AI와 Context-aware Risk Analysis

## 14.4 적용 4세대 — VLM

기존 Vision AI:

```text
Image / Camera
      ↓
    YOLO
      ↓
   Label 출력
```

VLM:

```text
Image / Camera
       +
Natural Language Question
       ↓
      VLM
       ↓
Scene Understanding
       ↓
Natural Language Response
```

핵심 변화:

> **객체를 탐지하는 AI → 장면의 의미를 이해하는 AI**

> 📷 **이미지 삽입 권장 — 강의자료 p.19**  
> 기존 Vision AI Pipeline과 VLM Pipeline 비교

---

# 15. 기존 방식과 VLM 방식 비교

기존 방식:

```text
Camera → Object Detection → Tracking → ROI Rule → Event
```

VLM 방식:

```text
Camera → VLM → Scene Understanding → Risk 판단 → Event
```

기존 방식은 사전에 정의한 규칙을 중심으로 동작하지만, VLM은 장면의 의미와 맥락을 이해하여 위험 상황을 추론하는 방향으로 발전한다.

> **정해진 규칙 탐지 → 상황 이해와 추론**

> 📷 **이미지 삽입 권장 — 강의자료 p.20**  
> Detection + Rule 방식과 VLM Understanding + Reasoning 방식 비교

---

# 16. On-Device VLM 구현

모든 영상 Frame을 VLM으로 처리하면 연산량이 매우 커질 수 있다.

강의자료에서는 다음과 같은 구조를 제시한다.

```text
Camera
   ↓
Lightweight AI
   ↓
Candidate Event 선택
   ↓
VLM 정밀 분석
   ↓
LLM / Rule 위험 판단
   ↓
Action
```

즉,

> **경량 AI로 전체 프레임 처리 → 후보만 VLM 정밀 분석**

최종 Action:

- Alarm
- Search
- Control

> 📷 **이미지 삽입 권장 — 강의자료 p.21**  
> Camera → Lightweight AI → Candidate → VLM → LLM/Rule → Action

---

# 17. Edge AI 적용 사례

## 17.1 국내 산업 현장
국내 산업 현장에서는 AI CCTV를 이용해 안전 관련 이벤트, 작업자 행동, 쓰러짐, 화재 등의 상황을 탐지하고 있다.

또한 서버 중심 AI에서 Camera/Edge 자체 분석으로 이동하는 흐름을 확인할 수 있다.

> 📷 **이미지 삽입 권장 — 강의자료 p.22**  
> 국내 산업 현장 AI CCTV 적용 사례

## 17.2 VLM 적용 사례

기존 구조:

```text
Camera → Detection → Event
```

VLM 구조:

```text
Camera → VLM → Context Understanding → Event / Search / Agent
```

> 📷 **이미지 삽입 권장 — 강의자료 p.23**  
> 기존 CV 구조와 VLM 기반 Vision Agent 구조 비교

## 17.3 On-Camera AI

기존에는 카메라 영상이 Network를 통해 AI Server로 전달되었다.

On-Camera AI에서는 카메라 내부에 다음 기능이 포함된다.

- Image Sensor
- SoC
- DPU / NPU
- AI Analytics
- Metadata / Event Output

따라서 CCTV는 단순한 영상 센서에서 **Edge AI Computer**로 변화한다.

> 📷 **이미지 삽입 권장 — 강의자료 p.24**  
> Server 기반 AI와 On-Camera AI 구조 비교

## 17.4 VLM 기반 AI Agent

```text
Video / CCTV
     ↓
Computer Vision
     ↓
VLM
     ↓
LLM + RAG
     ↓
Visual AI Agent
```

발전 방향:

```text
Video Analytics
      ↓
Video Understanding
      ↓
Video Agent
```

> 📷 **이미지 삽입 권장 — 강의자료 p.25**  
> VLM 기반 Visual AI Agent Pipeline

---

# 18. Edge AI 기술 트렌드

강의자료는 기술 발전을 다음 5단계로 정리한다.

```text
1. Detection
      ↓
2. Tracking & Behavior Recognition
      ↓
3. Context Understanding
      ↓
4. Reasoning & Planning
      ↓
5. Action
```

AI가 답해야 하는 질문도 변화한다.

```text
무엇이 보이는가?
        ↓
무슨 상황이며 어떻게 대응할 것인가?
```

> 📷 **이미지 삽입 권장 — 강의자료 p.26**  
> Detection → Tracking → Context → Reasoning → Action 기술 트렌드

---

# 19. 2026년 산재예방 R&D에서 나타나는 Edge AI 방향

강의자료는 산재예방 관련 기술품목 분석을 바탕으로 세 가지 방향을 제시한다.

## 19.1 사후 대응 → 사전 예측·예방
사고 발생 후 탐지하는 수준에서 벗어나 위험을 사전에 예측하고 예방하는 방향이다.

## 19.2 단일 영상 → Multimodal AI
영상뿐 아니라 음성, 위치, 환경 가스 등 여러 데이터를 함께 활용한다.

## 19.3 감지·알림 → 현장 제어
위험을 알리는 것에서 끝나지 않고 작업 환경과 시스템을 직접 제어하는 방향이다.

> **탐지 중심에서 예측·멀티모달·현장제어 방향으로 확대**

> 📷 **이미지 삽입 권장 — 강의자료 p.27**  
> 산재예방 R&D의 세 가지 Edge AI 방향

---

# 20. AI와 물리보안의 진화 방향

## 20.1 VLM — 인지·상황 이해
```text
Perception → Understanding
```

## 20.2 Agentic AI — 추론·의사결정·계획
```text
Reasoning → Planning
```

## 20.3 Physical AI — 물리적 행동·제어
```text
Planning → Action
```

예시:

- 로봇 / 드론 제어
- 출입 통제
- 경고 / 알람
- 설비 제어
- 실시간 Monitoring

최종적으로 Edge AI는 감시 시스템에서 **자율형 안전·보안 시스템**으로 발전한다.

> 📷 **이미지 삽입 권장 — 강의자료 p.28**  
> VLM → Agentic AI → Physical AI 발전 단계

---

# 21. Edge AI 도입 시 판단 요건

강의자료에서는 다음 6가지 질문을 통해 Edge AI 도입 여부를 판단하도록 한다.

## 21.1 무엇을 AI로 판단할 것인가?
- Object
- Behavior
- Situation
- VLM

## 21.2 얼마나 빨라야 하는가?
- 1 s
- 100 ms
- 10 ms

## 21.3 어디에서 처리할 것인가?
- Camera
- Edge
- Cloud

## 21.4 어떤 AI가 필요한가?
- YOLO
- Multimodal
- VLM
- Agent

## 21.5 어떤 하드웨어인가?
- CPU
- GPU
- NPU

## 21.6 제품화 가능한가?
- SDK
- 발열
- 전력
- 보안
- OTA
- 운영·유지보수

최종 핵심:

> **가장 큰 AI가 아니라, 필요한 AI를 현장에서 안정적으로 실행하는 시스템이 좋은 Edge AI다.**

> 📷 **이미지 삽입 권장 — 강의자료 p.29**  
> Edge AI 도입 시 판단해야 하는 6가지 요건

---

# 22. 핵심 용어 정리

| 용어 | 의미 |
| --- | --- |
| Edge AI | 데이터가 발생하는 현장 가까이에서 AI 추론을 수행하는 방식 |
| Cloud AI | 데이터센터 및 Cloud에서 AI 연산을 수행하는 방식 |
| On-Device AI | 카메라·단말 등 장치 내부에서 AI를 직접 실행하는 방식 |
| SoC | CPU, GPU, NPU, ISP 등 여러 기능을 하나의 칩에 통합한 시스템 |
| NPU | Neural Network 추론에 특화된 AI 연산 장치 |
| TOPS | 초당 수행 가능한 연산량을 나타내는 지표 |
| ONNX | AI 모델을 서로 다른 Framework / Runtime 사이에서 교환하기 위한 형식 |
| Runtime | 최적화된 AI 모델을 실제 하드웨어에서 실행하는 환경 |
| Quantization | 모델 연산 정밀도를 낮춰 크기와 연산량을 줄이는 기법 |
| Pruning | 중요도가 낮은 Weight 또는 Channel을 제거하는 기법 |
| Knowledge Distillation | 큰 모델의 지식을 작은 모델에 전달하는 방법 |
| VLM | Vision과 Language를 함께 처리해 장면의 의미를 이해하는 모델 |
| Agentic AI | 상황을 이해하고 추론·계획·의사결정을 수행하는 AI |
| Physical AI | AI 판단 결과를 실제 물리 장치의 행동과 제어로 연결하는 방식 |

---

# 23. 전체 흐름 정리

```text
Cloud 중심 AI
      ↓
Edge / On-Device AI
      ↓
센서 가까이에서 실시간 처리
      ↓
SoC / GPU / NPU 기반 Edge Platform
      ↓
ONNX + Compiler + Runtime
      ↓
모델 경량화 및 최적화
      ↓
Detection
      ↓
Behavior Recognition
      ↓
Context Understanding
      ↓
VLM
      ↓
Agentic AI
      ↓
Physical AI
```

초기 Edge AI가 객체 탐지와 Tracking 중심이었다면 최근에는 Multimodal AI와 VLM을 통해 장면의 맥락을 이해하는 방향으로 확대되고 있다.

향후에는 AI가 상황을 이해하고 위험을 추론하며 계획을 세운 뒤 로봇·설비·출입통제 시스템과 연결해 실제 행동까지 수행하는 구조로 발전한다.

---

# 24. 최종 정리 및 고찰

이번 강의를 통해 Edge AI는 단순히 Cloud AI를 작은 장치에서 실행하는 개념이 아니라, **데이터가 발생하는 현장 가까이에서 필요한 AI를 안정적으로 실행하기 위한 전체 시스템 구조**라는 점을 이해할 수 있었다.

Edge 환경에서는 제한된 전력과 Memory 안에서 실시간으로 AI를 실행해야 하므로 Hardware, Runtime, AI Model, 경량화 방식, SDK 생태계를 함께 고려해야 한다.

특히 TOPS와 같은 Chip Spec만으로 성능을 판단하기보다 실제 사용할 모델의 FPS, Latency, Accuracy, Memory, Power, Temperature를 함께 평가하는 것이 중요하다.

물리보안 분야에서 Edge AI는 실시간성, 대규모 영상 처리, 개인정보 보호, 네트워크 독립성 측면에서 중요한 역할을 하며, CCTV 또한 단순 영상 입력 장치에서 AI 연산 기능을 포함한 Edge Computer로 발전하고 있다.

전체 발전 방향은 다음과 같이 정리할 수 있다.

```text
객체 탐지
   ↓
행동 분석
   ↓
상황 이해
   ↓
Multimodal / VLM
   ↓
추론 및 계획
   ↓
현장 제어
```

결국 좋은 Edge AI 시스템은 단순히 가장 높은 AI 연산 성능을 가진 시스템이 아니라, **필요한 AI 모델을 실제 현장에서 안정적이고 지속적으로 실행할 수 있는 시스템**이라고 정리할 수 있다.

---

