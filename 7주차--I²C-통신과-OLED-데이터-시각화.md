# I²C 통신과 OLED 데이터 시각화

## 1. 학습 목표

이번 실습에서는 Raspberry Pi 4의 I²C 통신 기능을 이용하여 SSD1306 OLED를 연결하고, 화면에 문자열과 온·습도 값을 출력하였다.

이전 실습에서 사용한 DHT22 온·습도 센서와 OLED를 함께 연결하여 센서에서 측정한 값을 작은 디스플레이에 실시간으로 표시하고, 특정 조건을 만족할 경우 경고 화면을 출력하는 통합 프로그램까지 구현하였다.

주요 학습 내용은 다음과 같다.

- GPIO 직접 연결과 통신 버스의 차이 이해
- UART, I²C, SPI 통신 방식 비교
- I²C의 SDA와 SCL 역할 이해
- I²C 장치 주소의 개념 이해
- Raspberry Pi에서 I²C 기능 활성화
- `i2cdetect`를 이용한 OLED 주소 탐색
- SSD1306 OLED 초기화
- OLED 좌표와 프레임버퍼 이해
- 문자열 출력
- 고정 온도·습도 값 출력
- DHT22와 OLED 통합
- 2초 간격 센서값 갱신
- 정상 화면과 오류 화면 분리
- 온도와 습도 조건에 따른 경고 화면 구현

---

## 2. GPIO 직접 연결과 통신 버스

Raspberry Pi에서 LED, 버튼과 같은 간단한 장치를 사용할 때는 GPIO 핀을 직접 연결하는 방식이 편리하다.

하지만 연결해야 하는 장치가 많아지면 각 장치마다 별도의 GPIO 핀이 필요해지고 배선도 복잡해진다.

예를 들어 여러 개의 센서를 각각 독립된 GPIO에 연결한다면 다음과 같은 문제가 발생할 수 있다.

```text
장치 증가
   ↓
사용 GPIO 증가
   ↓
배선 증가
   ↓
핀 번호와 연결 상태 관리가 복잡해짐
```

이러한 문제를 줄이기 위해 여러 장치가 같은 신호선을 공유하는 통신 버스를 사용할 수 있다.

통신 버스를 사용하면 여러 장치가 일부 신호선을 공유하면서 장치별 주소나 선택 신호를 이용해 통신할 수 있다.



---

## 3. UART, I²C, SPI 비교

임베디드 시스템에서 대표적으로 사용하는 통신 방식에는 UART, I²C, SPI가 있다.

| 구분 | UART | I²C | SPI |
|---|---|---|---|
| 주요 신호 | TX, RX | SDA, SCL | MOSI, MISO, SCLK, CS |
| 특징 | 두 장치 간 비동기 통신 | 주소를 이용해 여러 장치 구분 | 빠른 통신 속도 |
| 배선 | 비교적 단순 | 두 신호선을 여러 장치가 공유 | 신호선이 상대적으로 많음 |
| 활용 예 | GPS, 시리얼 콘솔 | 센서, RTC, OLED | 고속 ADC, LCD |

이번 실습에서는 SSD1306 OLED를 I²C 방식으로 연결하였다.

---

# 4. I²C 통신

I²C는 여러 장치가 두 개의 주요 신호선을 공유할 수 있는 통신 방식이다.
<img width="347" height="380" alt="image" src="https://github.com/user-attachments/assets/3f0d772d-c6ee-40c8-a0b0-cd88ae2d6d0e" />


사용하는 두 신호선은 다음과 같다.

```text
SDA
SCL
```

## 4.1 SDA

SDA는 Serial Data의 약자로 실제 데이터가 이동하는 선이다.

SDA를 통해 다음과 같은 정보가 전달된다.

```text
장치 주소
명령
데이터
응답 비트
```

## 4.2 SCL

SCL은 Serial Clock의 약자로 통신의 기준이 되는 클록 신호를 제공한다.

SCL 신호를 기준으로 송신 측과 수신 측이 데이터 비트를 읽는 시점을 맞출 수 있다.

정리하면 다음과 같다.

```text
SDA = 데이터
SCL = 클록
```

Raspberry Pi 4에서는 기본 I²C 연결에 다음 GPIO를 사용한다.

```text
SDA → GPIO2
SCL → GPIO3
```

물리 핀 번호로는 다음과 같다.

```text
GPIO2 / SDA → 물리 핀 3
GPIO3 / SCL → 물리 핀 5
```

---

# 5. Controller와 Target

I²C 통신에서는 통신을 시작하고 제어하는 장치와 응답하는 장치가 존재한다.

이번 구성에서는 Raspberry Pi가 통신을 시작하고 OLED가 선택된 주소에 응답한다.

```text
Raspberry Pi
Controller
     │
     ├──── SDA
     │
     └──── SCL
             │
             ▼
        SSD1306 OLED
           Target
```

Raspberry Pi는 버스에 연결된 장치의 주소를 지정해 원하는 장치와 통신한다.

---

# 6. I²C 장치 주소

같은 SDA와 SCL을 여러 장치가 함께 사용하기 때문에 각 장치를 구분할 방법이 필요하다.

I²C에서는 **장치 주소**를 사용하여 같은 버스에 연결된 장치를 구분한다.

<img width="700" height="366" alt="image" src="https://github.com/user-attachments/assets/da81d04e-8746-4c19-b7b6-2b8812e27f99" />


대표적인 형태는 다음과 같다.

```text
0x3C
0x48
0x68
```

`0x`는 뒤의 숫자가 16진수임을 나타낸다.

예를 들어 다음처럼 하나의 I²C 버스에 여러 장치가 연결될 수 있다.

```text
SDA / SCL 공유 버스
   │
   ├── OLED       → 0x3C
   ├── 온도 센서   → 0x48
   ├── RTC        → 0x68
   └── ADC        → 0x49
```

따라서 프로그램에서는 장치의 실제 주소를 확인한 뒤 해당 주소를 사용해야 한다.


---

# 7. I²C 신호의 기본 동작

I²C는 클록 신호인 SCL과 데이터 신호인 SDA를 함께 사용한다.

일반적인 데이터 전달 과정은 다음과 같이 이해할 수 있다.

```text
START
  ↓
장치 주소
  ↓
읽기 / 쓰기 정보
  ↓
ACK
  ↓
데이터
  ↓
ACK
  ↓
STOP
```
<img width="700" height="343" alt="image" src="https://github.com/user-attachments/assets/8ee8b507-621d-4604-b226-d4e824d6c011" />


SCL이 HIGH 상태일 때 SDA 데이터는 안정된 상태를 유지해야 한다.

SCL이 LOW 상태인 구간에서는 다음 데이터 비트로 변경할 수 있다.

이러한 규칙을 통해 송신 장치와 수신 장치가 동일한 시점에 데이터를 해석할 수 있다.



---

# 8. I²C와 풀업 저항

I²C의 SDA와 SCL은 기본적으로 HIGH 상태를 유지할 수 있도록 풀업 저항을 사용한다.

I²C 장치는 주로 신호선을 LOW 상태로 당기는 방식으로 통신한다.

```text
아무 장치도 LOW로 당기지 않음
        ↓
풀업 저항
        ↓
HIGH 상태
```

SSD1306 OLED 모듈은 제품에 따라 필요한 부품이 모듈에 포함되어 있을 수 있으므로 실제 모듈의 회로 구성을 확인하는 것이 중요하다.

---

# 9. SSD1306 OLED

이번 실습에서 사용한 OLED는 SSD1306 계열의 I²C OLED이다.

대표적인 특징은 다음과 같다.

```text
해상도: 128 × 64
표시 방식: 단색 픽셀
통신 방식: I²C
주요 활용:
- 센서값
- 장치 주소
- 동작 상태
- 오류 상태
- 간단한 메뉴
```

OLED는 Raspberry Pi가 처리한 데이터를 사용자가 바로 확인할 수 있도록 하는 출력 장치이다.

이번 실습에서는 DHT22에서 읽은 온도와 습도를 OLED에 표시하였다.

---

# 10. OLED 회로 연결

OLED는 전원 두 선과 I²C 두 선을 사용한다.

```text
VCC
GND
SDA
SCL
```

이번 실습에서 사용한 연결은 다음과 같다.

<img width="640" height="350" alt="image" src="https://github.com/user-attachments/assets/fd4a1aa1-dac9-4d79-8f86-872c269835ef" />


| OLED | Raspberry Pi 4 |
|---|---|
| VCC | 3.3V / 물리 핀 1 |
| GND | GND |
| SDA | GPIO2 / 물리 핀 3 |
| SCL | GPIO3 / 물리 핀 5 |

개념적으로 표현하면 다음과 같다.

```text
Raspberry Pi 4                    SSD1306 OLED

3.3V       ───────────────────→  VCC

GND        ───────────────────→  GND

GPIO2      ───────────────────→  SDA
Pin 3

GPIO3      ───────────────────→  SCL
Pin 5
```   

<img width="510" height="333" alt="image" src="https://github.com/user-attachments/assets/85a3b3de-0d0b-4f40-a595-60c3c6f44771" />



전원을 연결하기 전에 VCC와 GND 방향, SDA와 SCL 위치, OLED 모듈의 허용 전압을 확인한다.



---

# 11. I²C 활성화

Raspberry Pi에서 I²C 장치를 사용하기 위해 I²C 기능을 활성화한다.

터미널에서 다음 명령을 실행한다.

```bash
sudo raspi-config
```

메뉴에서 다음 순서로 이동한다.

```text
Interface Options
→ I2C
→ Enable
```

<img width="700" height="346" alt="image" src="https://github.com/user-attachments/assets/ec5a31a8-c2d3-4676-823f-255735be0a1f" />

I²C 탐색 도구는 다음 명령으로 설치할 수 있다.

```bash
sudo apt update
sudo apt install i2c-tools
```

운영체제가 제공하는 I²C 버스를 확인한다.

```bash
ls /dev/i2c-*
```

실습 환경에서는 다음과 같은 버스를 확인하였다.

```text
/dev/i2c-1
/dev/i2c-20
/dev/i2c-21
```

이번 OLED 탐색에는 I²C 버스 1을 사용하였다.

---

# 12. 실습 1 - OLED 주소 탐색

OLED를 Python에서 제어하기 전에 Raspberry Pi가 해당 장치를 I²C 장치로 인식하는지 확인하였다.

명령:

```bash
i2cdetect -y 1
```

실행 결과:

<img width="700" height="284" alt="image" src="https://github.com/user-attachments/assets/2eab028e-25eb-4082-9008-a4de0e854339" />


OLED가 응답한 주소는 다음과 같다.

```text
0x3C
```

따라서 이후 OLED 객체를 생성할 때 다음 주소를 사용하였다.

```python
addr=0x3C
```

장치 주소는 프로그램에서 임의로 정하는 값이 아니라 실제 탐색 결과와 일치해야 한다.

---

# 13. Python 실행 환경

실습 파일은 다음 경로에서 관리하였다.

```bash
~/embedded/week07
```

OLED 실습에 사용한 파일은 다음과 같다.

```text
week07/
├── oled_hello.py
├── oled_value.py
├── oled_dht.py
└── oled_warning.py
```

각 파일의 역할은 다음과 같다.

| 파일 | 역할 |
|---|---|
| `oled_hello.py` | OLED에 고정 문자열 출력 |
| `oled_value.py` | 고정된 온도와 습도 값 출력 |
| `oled_dht.py` | DHT22 실제 측정값을 OLED에 표시 |
| `oled_warning.py` | 온도 또는 습도 조건에 따라 경고 표시 |

가상환경은 다음과 같이 활성화하였다.

```bash
cd ~/embedded/week07
source .venv/bin/activate
```

OLED 제어에 필요한 패키지는 다음과 같다.

```bash
python3 -m pip install adafruit-circuitpython-ssd1306 pillow
```

주요 Python 모듈은 다음과 같다.

```python
import board
import busio
import adafruit_ssd1306
```

DHT22와 통합할 때는 다음 모듈도 사용한다.

```python
import adafruit_dht
```

---

# 14. OLED 객체 초기화

Python에서는 먼저 I²C 버스를 생성한다.

```python
i2c = busio.I2C(
    board.SCL,
    board.SDA
)
```

`board.SCL`은 GPIO3, `board.SDA`는 GPIO2를 의미한다.

이후 SSD1306 OLED 객체를 생성한다.

```python
display = adafruit_ssd1306.SSD1306_I2C(
    128,
    64,
    i2c,
    addr=0x3C
)
```

각 값은 다음 의미를 가진다.

```text
128      → 화면 가로 픽셀
64       → 화면 세로 픽셀
i2c      → 사용할 I²C 버스
0x3C     → 실제 탐색된 OLED 주소
```

화면을 지울 때는 다음 명령을 사용한다.

```python
display.fill(0)
```

하지만 `fill(0)`만으로 실제 OLED 화면이 즉시 바뀌는 것은 아니다.

화면에 최종 내용을 반영하려면 다음 명령이 필요하다.

```python
display.show()
```

---

# 15. OLED 좌표 시스템

128×64 OLED의 좌표는 왼쪽 위가 원점이다.

<img width="700" height="384" alt="image" src="https://github.com/user-attachments/assets/20324e85-9d74-4fa9-98ac-dfac4aaf30ee" />


```text
(0, 0)
```

x 좌표는 오른쪽으로 증가한다.

```text
x = 0 → 127
```

y 좌표는 아래쪽으로 증가한다.

```text
y = 0 → 63
```

개념적으로는 다음과 같다.

```text
(0,0) ------------------------→ X
  |
  |
  |
  |
  ↓
  Y
```

문자 위치를 정할 때 `x`, `y` 좌표를 지정한다.

예:

```python
display.text(
    "Hello!",
    0,
    32,
    1
)
```

여기서:

```text
"Hello!" → 출력 문자열
0        → x 좌표
32       → y 좌표
1        → 픽셀 ON
```

을 의미한다.

---

# 16. 프레임버퍼

OLED에서는 일반적으로 화면 내용을 바로 하나씩 전송하기보다 메모리에서 먼저 화면을 구성한다.

이 메모리 영역을 프레임버퍼라고 이해할 수 있다.

이번 실습의 기본 화면 출력 과정은 다음과 같다.

```text
display.fill(0)
      ↓
이전 프레임버퍼 지우기
      ↓
display.text(...)
      ↓
버퍼에 문자 그리기
      ↓
display.show()
      ↓
실제 OLED에 전송
```

따라서 새로운 화면을 출력할 때는 일반적으로:

```python
display.fill(0)
```

으로 이전 내용을 지운 다음,

```python
display.text(...)
```

로 새 화면을 구성하고,

```python
display.show()
```

로 OLED에 반영한다.

---

# 17. 실습 2 - OLED에 문자열 출력

첫 번째 Python 실습에서는 OLED에 문자열을 출력하였다.

파일:

```text
oled_hello.py
```

전체 코드:

```python
import board
import busio
import adafruit_ssd1306


# I2C 버스 생성
i2c = busio.I2C(
    board.SCL,
    board.SDA
)

# OLED 초기화
display = adafruit_ssd1306.SSD1306_I2C(
    128,
    64,
    i2c,
    addr=0x3C
)

# 이전 화면 지우기
display.fill(0)

# 문자열 출력
display.text(
    "Embedded System",
    0,
    0,
    1
)

display.text(
    "I2C OLED",
    0,
    16,
    1
)

display.text(
    "Hello!",
    0,
    32,
    1
)

# 실제 OLED에 반영
display.show()
```

실행:

```bash
python3 oled_hello.py
```

**실행 결과** :

<img width="286" height="311" alt="image" src="https://github.com/user-attachments/assets/a6c5fe5c-6c4e-4d98-97dc-f839217b836c" />






이 실습을 통해 문자열을 프레임버퍼에 배치한 뒤 `show()`를 호출해야 실제 OLED 화면에 반영된다는 것을 확인하였다.


---

# 18. 실습 3 - 고정 온도·습도 값 표시

실제 센서와 결합하기 전에 고정값을 사용하여 OLED 화면 배치를 확인하였다.

파일:

```text
oled_value.py
```

전체 코드:

```python
import board
import busio
import adafruit_ssd1306


# I2C 초기화
i2c = busio.I2C(
    board.SCL,
    board.SDA
)

# OLED 초기화
display = adafruit_ssd1306.SSD1306_I2C(
    128,
    64,
    i2c,
    addr=0x3C
)


# 테스트용 고정값
temperature = 25.4
humidity = 61.2


# 화면 지우기
display.fill(0)

# 온도 항목명
display.text(
    "Temperature",
    0,
    0,
    1
)

# 온도 값
display.text(
    f"{temperature:.1f} C",
    0,
    16,
    1
)

# 습도 항목명
display.text(
    "Humidity",
    0,
    34,
    1
)

# 습도 값
display.text(
    f"{humidity:.1f} %RH",
    0,
    50,
    1
)

# 화면 반영
display.show()
```

실행:

```bash
python3 oled_value.py
```

**실행 결과**:     

<img width="289" height="332" alt="image" src="https://github.com/user-attachments/assets/a9ffd344-4d40-4b69-9ff2-8be948c289fa" />   

여기서 `25.4`와 `61.2`는 실제 센서 측정값이 아니라 OLED의 화면 배치를 확인하기 위한 고정값이다.

f-string의 `.1f`를 사용하여 소수 첫째 자리까지 표시하였다.

```python
f"{temperature:.1f}"
```





온도와 습도는 값만 출력하지 않고 항목명과 단위를 함께 표시하여 사용자가 어떤 값인지 쉽게 판단할 수 있도록 구성하였다.



---

# 19. DHT22와 OLED 통합

다음 단계에서는 DHT22 온·습도 센서와 OLED를 동시에 연결하였다.

DHT22는 입력 장치이고 OLED는 출력 장치이다.

```text
실제 환경
   ↓
DHT22
   ↓
Raspberry Pi
   ↓
Python에서 측정 및 검증
   ↓
SSD1306 OLED
   ↓
사용자가 온·습도 확인
```

DHT22의 DATA는 GPIO17을 사용한다.

OLED의 I²C는 GPIO2와 GPIO3을 사용한다.

따라서 각 장치가 사용하는 신호선은 다음과 같이 구분된다.

```text
DHT22 DATA → GPIO17

OLED SDA   → GPIO2
OLED SCL   → GPIO3
```

DHT22의 DATA와 OLED의 SDA/SCL은 서로 다른 GPIO를 사용한다.

---

# 20. DHT22 + OLED 통합 회로

최종 연결은 다음과 같다.

<img width="594" height="310" alt="image" src="https://github.com/user-attachments/assets/21008a19-540e-4d4b-8168-c2ee0c3086c2" />


## DHT22

```text
VCC  → 3.3V
DATA → GPIO17 / 물리 핀 11
GND  → GND
```

## SSD1306 OLED

```text
VCC → 3.3V
GND → GND
SDA → GPIO2 / 물리 핀 3
SCL → GPIO3 / 물리 핀 5
```

브레드보드의 전원 레일을 사용하면 DHT22와 OLED가 같은 3.3V와 GND를 공유할 수 있다.

```text
Raspberry Pi 3.3V
        │
        ▼
브레드보드 + 전원 레일
   ├── DHT22 VCC
   └── OLED VCC


Raspberry Pi GND
        │
        ▼
브레드보드 - 전원 레일
   ├── DHT22 GND
   └── OLED GND
```

신호선은 다음과 같이 각각 연결된다.

```text
GPIO17 ───→ DHT22 DATA

GPIO2  ───→ OLED SDA

GPIO3  ───→ OLED SCL
```
   
<img width="293" height="336" alt="image" src="https://github.com/user-attachments/assets/e623e040-ea51-4c5b-a8e3-9ef58ce19fea" />


---

# 21. 실습 4 - DHT22 측정값을 OLED에 표시

파일:

```text
oled_dht.py
```

전체 코드:

```python
import time
import board
import busio
import adafruit_dht
import adafruit_ssd1306


# DHT22 초기화
sensor = adafruit_dht.DHT22(
    board.D17,
    use_pulseio=False
)

# I2C 초기화
i2c = busio.I2C(
    board.SCL,
    board.SDA
)

# OLED 초기화
display = adafruit_ssd1306.SSD1306_I2C(
    128,
    64,
    i2c,
    addr=0x3C
)


try:
    while True:

        try:
            # 온도와 습도 측정
            temperature = sensor.temperature
            humidity = sensor.humidity

            # 값 없음 검사
            if temperature is None or humidity is None:
                raise ValueError("No value")

            # 측정 범위 검사
            if not (
                -40 <= temperature <= 80
                and
                0 <= humidity <= 100
            ):
                raise ValueError("Out of range")

            # OLED 화면 지우기
            display.fill(0)

            # 온도 표시
            display.text(
                f"T: {temperature:.1f} C",
                0,
                8,
                1
            )

            # 습도 표시
            display.text(
                f"H: {humidity:.1f} %RH",
                0,
                32,
                1
            )

        except (RuntimeError, ValueError) as error:

            # 오류 화면
            display.fill(0)

            display.text(
                "Sensor Error",
                0,
                8,
                1
            )

            display.text(
                str(error)[:20],
                0,
                32,
                1
            )

        # OLED 화면 반영
        display.show()

        # 2초 간격
        time.sleep(2.0)


finally:

    # 종료 시 OLED 지우기
    display.fill(0)
    display.show()

    # 센서 자원 정리
    sensor.exit()
```

실행:

```bash
python3 oled_dht.py
```

**실행 결과:**

<img width="285" height="320" alt="image" src="https://github.com/user-attachments/assets/b7779c22-508b-4afc-9d95-873562478dbc" />


정상적으로 센서값이 측정되면 OLED에 다음과 같은 형태로 표시된다.



실제 센서값은 2초마다 다시 측정되며 새로운 값으로 화면이 갱신된다.

센서 측정 중 오류가 발생하면 이전 정상값을 그대로 남겨두는 것이 아니라 화면을 지우고 다음과 같이 오류 상태를 표시한다.

```text
Sensor Error
오류 내용
```

이렇게 하면 사용자는 현재 화면에 표시된 값이 정상 데이터인지 센서 오류 상태인지 구분할 수 있다.



---

# 22. 정상 데이터와 오류 화면

센서와 OLED를 결합할 때 중요한 점은 정상 데이터와 오류를 같은 방식으로 처리하지 않는 것이다.

<img width="700" height="283" alt="image" src="https://github.com/user-attachments/assets/b6187ea3-fe9c-4473-b673-b75e4c8dfe30" />


정상적인 측정값인 경우:

```text
DHT22 측정
   ↓
None 검사
   ↓
범위 검사
   ↓
OLED 정상 화면
```

측정 과정에서 오류가 발생한 경우:

```text
DHT22 측정
   ↓
오류 발생
   ↓
예외 처리
   ↓
OLED 오류 화면
```

따라서 사용자는 OLED만 보더라도 현재 시스템 상태를 파악할 수 있다.

```text
정상
→ 온도와 습도 표시

오류
→ Sensor Error 표시
```



---

# 23. 중첩 try 구조

통합 프로그램에서는 반복 전체를 관리하는 `try-finally`와 한 번의 센서 측정을 처리하는 `try-except`를 함께 사용하였다.

개념적으로 다음과 같다.

```python
try:

    while True:

        try:
            # 한 번의 센서 측정
            # 값 검증
            # 정상 화면 구성

        except:
            # 해당 회차 오류 화면 구성

        # 화면 반영
        # 2초 대기

finally:
    # 프로그램 종료 처리
```

안쪽 `try-except`는 한 번의 측정에서 발생하는 오류를 처리한다.

바깥 `finally`는 `Ctrl + C` 등으로 프로그램이 종료될 때 OLED 화면과 센서 자원을 정리한다.

---

# 24. 2초 간격 OLED 갱신

DHT22에서 측정한 값을 계속 표시하기 위해 무한 반복문을 사용하였다.

```python
while True:
```

한 번의 측정과 화면 표시가 끝난 뒤:

```python
time.sleep(2.0)
```

을 사용해 2초 대기한다.

따라서 전체 흐름은 다음과 같다.

```text
센서 측정
   ↓
값 검증
   ↓
OLED 화면 구성
   ↓
display.show()
   ↓
2초 대기
   ↓
다시 측정
```

이를 통해 OLED가 현재 온도와 습도를 주기적으로 표시하는 상태 화면 역할을 하도록 구현하였다.

---

# 25. 실습 5 - 온·습도 경고 화면

마지막 실습에서는 측정값이 특정 기준 이상일 때 OLED에 경고 화면을 표시하도록 확장하였다.

파일:

```text
oled_warning.py
```

경고 조건은 다음과 같다.

```text
온도 30℃ 이상
또는
습도 70%RH 이상
```

Python 조건식으로는 다음과 같다.

```python
if temperature >= 30 or humidity >= 70:
```

`or` 연산자를 사용했기 때문에 온도와 습도 중 하나만 조건을 만족해도 경고 상태가 된다.

---

# 26. oled_warning.py 전체 코드

```python
import time
import board
import busio
import adafruit_dht
import adafruit_ssd1306


# 경고 기준값
WARNING_TEMP = 30
WARNING_HUMIDITY = 70


# DHT22 초기화
sensor = adafruit_dht.DHT22(
    board.D17,
    use_pulseio=False
)


# I2C 초기화
i2c = busio.I2C(
    board.SCL,
    board.SDA
)


# OLED 초기화
display = adafruit_ssd1306.SSD1306_I2C(
    128,
    64,
    i2c,
    addr=0x3C
)


try:

    while True:

        try:

            # 센서 측정
            temperature = sensor.temperature
            humidity = sensor.humidity


            # 값 존재 여부 검사
            if temperature is None or humidity is None:
                raise ValueError("No value")


            # 범위 검사
            if not (
                -40 <= temperature <= 80
                and
                0 <= humidity <= 100
            ):
                raise ValueError("Out of range")


            # 화면 지우기
            display.fill(0)


            # 경고 조건
            if (
                temperature >= WARNING_TEMP
                or
                humidity >= WARNING_HUMIDITY
            ):

                display.text(
                    "WARNING!",
                    0,
                    0,
                    1
                )

                display.text(
                    f"T: {temperature:.1f} C",
                    0,
                    24,
                    1
                )

                display.text(
                    f"H: {humidity:.1f} %RH",
                    0,
                    40,
                    1
                )


            else:

                display.text(
                    "NORMAL",
                    0,
                    0,
                    1
                )

                display.text(
                    f"T: {temperature:.1f} C",
                    0,
                    24,
                    1
                )

                display.text(
                    f"H: {humidity:.1f} %RH",
                    0,
                    40,
                    1
                )


        except (RuntimeError, ValueError) as error:

            display.fill(0)

            display.text(
                "Sensor Error",
                0,
                8,
                1
            )

            display.text(
                str(error)[:20],
                0,
                32,
                1
            )


        # OLED 화면 반영
        display.show()


        # 2초 대기
        time.sleep(2.0)


finally:

    # OLED 화면 정리
    display.fill(0)
    display.show()

    # DHT22 정리
    sensor.exit()
```

실행:

```bash
python3 oled_warning.py
```

---

# 27. 정상 화면

온도와 습도가 설정한 경고 기준보다 낮으면 `NORMAL` 화면을 표시한다.

<img width="290" height="239" alt="image" src="https://github.com/user-attachments/assets/fccefa4f-7b1f-4569-974e-da7b1bb9f7e6" />


정상 화면은 센서값이 존재하고 범위 검증을 통과했으며 경고 조건에도 해당하지 않는 상태를 의미한다.

---

# 28. 경고 화면

다음 조건 중 하나라도 만족하면 경고 화면으로 전환한다.

```text
temperature >= 20
```

또는:

```text
humidity >= 70
```

경고 상태에서는 OLED에 다음과 같은 형태로 표시된다.

<img width="287" height="238" alt="image" src="https://github.com/user-attachments/assets/f8ba8a07-a8c9-4b9e-bd22-3f1834611bb3" />


따라서 OLED는 단순히 센서값을 보여주는 장치를 넘어 시스템의 상태를 사용자에게 전달하는 역할을 수행한다.




---

# 29. 입력과 출력의 통합

이번 실습에서는 DHT22를 입력 장치, SSD1306 OLED를 출력 장치로 사용하였다.

전체 데이터 흐름은 다음과 같다.

```text
실내 환경
   ↓
DHT22
   ↓
온도 / 습도 측정
   ↓
Raspberry Pi
   ↓
Python
   ↓
값 존재 여부 검사
   ↓
범위 검사
   ↓
상태 판단
   ↓
SSD1306 OLED
```

정상 데이터라면:

```text
온도
습도
NORMAL
```

등의 정보를 표시할 수 있다.

경고 조건을 만족하면:

```text
WARNING!
```

을 표시하고, 센서 측정에 문제가 발생하면:

```text
Sensor Error
```

를 표시할 수 있다.

이 과정을 통해 센서 입력과 화면 출력을 하나의 임베디드 프로그램으로 통합하였다.


---

# 30. OLED 화면 갱신 과정

OLED 화면을 갱신하는 핵심 과정은 다음 세 단계이다.

```text
1. 지우기
2. 그리기
3. 반영
```

코드로 표현하면:

```python
display.fill(0)
```

으로 이전 프레임버퍼를 지운다.

그다음:

```python
display.text(...)
```

를 이용해 새 내용을 그린다.

마지막으로:

```python
display.show()
```

를 호출하여 실제 OLED에 전송한다.

이를 반복하면 화면의 값이 계속 변경되는 실시간 상태 화면을 만들 수 있다.

---

# 31. 장치별 역할 정리

이번 실습에서 각 구성 요소의 역할은 다음과 같다.

| 구성 요소 | 역할 |
|---|---|
| Raspberry Pi 4 | 센서값 처리 및 전체 프로그램 실행 |
| DHT22 | 온도와 상대습도 측정 |
| SSD1306 OLED | 온·습도 및 시스템 상태 표시 |
| GPIO17 | DHT22 DATA |
| GPIO2 | OLED SDA |
| GPIO3 | OLED SCL |
| I²C | Raspberry Pi와 OLED 사이 통신 |
| `i2cdetect` | I²C 장치 주소 탐색 |
| `adafruit_dht` | DHT22 제어 |
| `adafruit_ssd1306` | OLED 제어 |
| `busio` | I²C 버스 생성 |

---

# 32. 전체 실습 흐름

이번 실습의 전체 진행 과정은 다음과 같다.

```text
SSD1306 OLED 연결
      ↓
I²C 활성화
      ↓
I²C 버스 확인
      ↓
i2cdetect 실행
      ↓
OLED 주소 0x3C 확인
      ↓
OLED 객체 생성
      ↓
문자열 출력
      ↓
고정 온도·습도 값 출력
      ↓
DHT22 연결
      ↓
실제 온·습도 측정
      ↓
값 검증
      ↓
OLED에 표시
      ↓
2초마다 갱신
      ↓
정상 / 경고 상태 판단
      ↓
OLED 상태 화면 출력
```
---

# 35. 정리

이번 실습에서는 Raspberry Pi 4에서 I²C 통신을 사용하여 SSD1306 OLED를 제어하였다.

I²C는 SDA와 SCL 두 신호선을 여러 장치가 공유할 수 있으며, 같은 버스에 연결된 장치는 각각의 주소를 이용해 구분된다.

SSD1306 OLED를 연결한 뒤 `i2cdetect -y 1` 명령으로 실제 응답 주소를 탐색하였고, 실습에서는 `0x3C` 주소가 정상적으로 확인되었다.

Python에서는 `busio.I2C()`를 이용해 I²C 버스를 생성하고 `SSD1306_I2C()` 객체를 생성하여 OLED를 제어하였다.

OLED 화면은 단순히 문자열을 직접 출력하는 개념보다 프레임버퍼에 화면을 구성한 뒤 `display.show()`를 통해 실제 디스플레이에 전송하는 방식으로 동작한다.

문자열 출력 실습에서는 `Embedded System`, `I2C OLED`, `Hello!`를 화면에 출력하였다.

이후 고정된 온도와 습도 값을 사용해 화면 배치를 확인한 다음 DHT22 센서를 함께 연결하여 실제 측정값을 OLED에 표시하였다.

DHT22는 GPIO17을 사용하고 OLED는 GPIO2와 GPIO3을 사용하므로 각 장치의 신호선이 구분되어 동작한다.

센서값은 2초 간격으로 반복 측정하고 `None` 여부와 온도·습도 범위를 검사한 뒤 정상 데이터만 화면에 표시하도록 구성하였다.

또한 센서 측정에 실패하면 `Sensor Error` 화면을 표시하도록 정상 경로와 오류 경로를 분리하였다.

마지막으로 온도가 30℃ 이상이거나 습도가 70% 이상이면 `WARNING!`을 출력하도록 조건문을 추가하여 OLED를 단순 출력 장치가 아닌 시스템 상태 표시 장치로 활용하였다.

전체 구조는 다음과 같이 정리할 수 있다.

```text
센서 입력
   ↓
Raspberry Pi 처리
   ↓
값 검증
   ↓
상태 판단
   ↓
I²C 통신
   ↓
OLED 표시
```

이를 통해 여러 장치가 I²C 버스를 이용해 통신하는 기본 구조와 센서 입력을 디스플레이 출력으로 연결하는 임베디드 시스템의 전체 흐름을 확인하였다.
