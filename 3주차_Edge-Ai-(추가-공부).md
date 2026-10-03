
## 1. 학습 내용
Cloud 중심의 AI 처리 구조가 Edge 및 On-Device AI로 확장되는 흐름과 Edge AI 시스템의 하드웨어·소프트웨어 구조를 학습한다.      
또한 물리보안 분야에서 객체 탐지, VLM, Agentic AI, Physical AI로 발전하는 Edge AI의 적용 방식과 기술 동향을 살펴본다

---

# 2. 에지 AI 기술의 전체 흐름

에지 AI의 발전은 단순히 **AI가 실행되는 위치가 변하는 것**에 그치지 않는다.  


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


---

# 5. 물리보안에서 Edge AI가 중요한 이유

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/a6821fb2-99e5-4911-8b6a-6ed70ce48d18" />   

**5.1 실시간성**
침입, 화재, 쓰러짐 등 보안 이벤트는 즉시 대응해야 한다. 현장에서 바로 분석하면 응답 지연을 줄일 수 있다.

 **5.2 대규모 영상 데이터**
CCTV는 지속적으로 대용량 영상을 생성한다. 모든 영상을 Cloud로 전송하기보다 현장에서 분석하고 필요한 이벤트만 전송하는 방식이 효율적이다.

 **5.3 개인정보 보호**
원본 영상이 외부로 이동하지 않고 현장에서 분석되면 개인정보 노출 가능성을 줄일 수 있다.

 **5.4 네트워크 독립성**
네트워크 장애가 발생해도 현장 Edge 장치가 계속 분석을 수행할 수 있다.



---

# 6. Edge AI 시스템 기본 구조
<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/835b6b37-10aa-42bc-b684-6f66039f2c76" />    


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


따라서 Edge AI는 다음 요소의 결합으로 이해할 수 있다.

```text
센서 + SoC/NPU + Runtime + AI 모델 + 응용 SW
```




---

# 7. Edge AI 핵심 하드웨어 — SoC와 NPU

Edge AI 장치는 제한된 크기와 전력 환경에서 AI를 실행해야 하므로 다양한 연산 기능이 하나의 칩에 통합된 **SoC**가 사용된다.

<img width="700" height="406" alt="image" src="https://github.com/user-attachments/assets/d2771112-7f1b-4667-888c-98228689ca1b" />


**SoC의 주요 구성:**

- **CPU**: 제어 및 범용 연산
- **GPU**: 그래픽 및 병렬 연산
- **NPU**: AI 추론 전용 연산
- **ISP**: 이미지 신호 처리
- **Video Codec**: 영상 압축·해제
- **Memory Controller**
- **Interconnect**

NPU는 Tensor 및 Matrix 연산 등 딥러닝 추론에 필요한 연산을 효율적으로 처리한다.

하지만 NPU의 TOPS 수치만으로 Edge AI 하드웨어를 평가할 수는 없다.

**함께 고려할 항목:**

- Memory
- Power
- Thermal
- Codec
- SDK
- Secure Boot
- OTA
- Monitoring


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
<img width="700" height="=400" alt="image" src="https://github.com/user-attachments/assets/2e0c527c-05ac-424f-8573-d402d16dc2f5" />   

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

---

# 9. Edge AI 하드웨어 후보군

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/2b4fb0a6-12f8-43be-bfcc-4530a91f898d" />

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


---

# 12. Edge AI 모델 경량화

Edge 환경에서는 제한된 Memory, Power, Thermal 조건을 고려해야 하므로 모델 경량화가 중요하다.

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/8188c4a6-ddef-4145-a262-2409bb41a3f8" />


 **12.1 Quantizatio**n
정밀도를 낮춰 모델 크기와 연산량을 줄인다.

```text
FP32 → FP16 → INT8 → INT4
```

 **12.2 Pruning**
중요도가 낮은 Weight 또는 Channel을 제거한다.

**12.3 Knowledge Distillation**
큰 Teacher 모델의 지식을 작은 Student 모델에 전달한다.

 **12.4 Architecture Optimization**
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


---

# 14. 물리보안 Edge AI 적용의 세대별 발전

강의자료에서는 적용 기술 발전을 4단계로 구분한다.

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/e4fb2f25-b32a-4314-b489-f17b5140a4c3" />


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


---

# 15. 기존 방식과 VLM 방식 비교     

<img width="1113" height="383" alt="image" src="https://github.com/user-attachments/assets/f59f3c55-eb6a-4d9c-b25c-f9c093f38e27" />


기존 방식은 사전에 정의한 규칙을 중심으로 동작하지만, VLM은 장면의 의미와 맥락을 이해하여 위험 상황을 추론하는 방향으로 발전한다.

> **정해진 규칙 탐지 → 상황 이해와 추론**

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


---

# 17. Edge AI 적용 사례

## 17.1 국내 산업 현장
국내 산업 현장에서는 AI CCTV를 이용해 안전 관련 이벤트, 작업자 행동, 쓰러짐, 화재 등의 상황을 탐지하고 있다.

또한 서버 중심 AI에서 Camera/Edge 자체 분석으로 이동하는 흐름을 확인할 수 있다.


## 17.2 VLM 적용 사례

기존 구조:

```text
Camera → Detection → Event
```

VLM 구조:

```text
Camera → VLM → Context Understanding → Event / Search / Agent
```


## 17.3 On-Camera AI

기존에는 카메라 영상이 Network를 통해 AI Server로 전달되었다.

On-Camera AI에서는 카메라 내부에 다음 기능이 포함된다.

- Image Sensor
- SoC
- DPU / NPU
- AI Analytics
- Metadata / Event Output

따라서 CCTV는 단순한 영상 센서에서 **Edge AI Computer**로 변화한다.


## 17.4 VLM 기반 AI Agent

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/d37a2405-5299-4097-8465-db38fb91cb52" />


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

---

# 18. Edge AI 기술 트렌드

기술 발전을 다음 5단계로 정리한다.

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
---

# 19. 2026년 산재예방 R&D에서 나타나는 Edge AI 방향

**19.1 사후 대응 → 사전 예측·예방**
사고 발생 후 탐지하는 수준에서 벗어나 위험을 사전에 예측하고 예방하는 방향이다.

**19.2 단일 영상 → Multimodal AI**
영상뿐 아니라 음성, 위치, 환경 가스 등 여러 데이터를 함께 활용한다.

 **19.3 감지·알림 → 현장 제어**
위험을 알리는 것에서 끝나지 않고 작업 환경과 시스템을 직접 제어하는 방향이다.

> **탐지 중심에서 예측·멀티모달·현장제어 방향으로 확대**

---

# 20. AI와 물리보안의 진화 방향

<img width="1124" height="452" alt="image" src="https://github.com/user-attachments/assets/797e053a-22c5-4380-8cd6-f717efeffe77" />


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

최종적으로 Edge AI는 감시 시스템에서 **자율형 안전·보안 시스템**으로 발전한다.


---

# 21. Edge AI 도입 시 판단 요건

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/c0527ec3-c4e9-4a78-a2bc-56073332d967" />




최종 핵심:

> **가장 큰 AI가 아니라, 필요한 AI를 현장에서 안정적으로 실행하는 시스템이 좋은 Edge AI다.**




---


# 23. 결론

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

