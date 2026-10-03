# 4주차: GPIO 출력과 LED 제어

> Raspberry Pi 4의 **GPIO17**에 LED를 연결하고, Python의 `gpiozero`를 이용해  
> **단일 점등 → 반복 점멸 → 비대칭 점멸 → `blink()` → 경고 패턴 → PWM → 상태 표시** 순서로 실습하였다.    

실습에 필요한 추가 이론 학습은  [KCL/옴의법칙/저항/KVL](https://github.com/jaewoongyoo/Embedded-system/wiki/4%EC%A3%BC%EC%B0%A8_KCL-%EC%98%B4%EC%9D%98-%EB%B2%95%EC%B9%99-%EC%A0%80%ED%95%AD-(%EC%B6%94%EA%B0%80-%ED%95%99%EC%8A%B5))에 정리되어있다.

---

## 1. 실습 목표

이번 실습의 목표는 GPIO 출력이 실제 회로의 동작으로 이어지는 과정을 직접 확인하는 것이다.

```text
Python 코드
   ↓
GPIO17 출력
   ↓
HIGH / LOW
   ↓
3.3V / 0V
   ↓
LED ON / OFF
```

이번 실습에서는 다음 내용을 순서대로 확인하였다.

```text
GPIO 출력 이해
   ↓
GPIO17 배선
   ↓
LED 단일 점등
   ↓
반복 점멸
   ↓
비대칭 점멸
   ↓
blink() 비동기 점멸
   ↓
경고 패턴
   ↓
PWM 밝기 제어
   ↓
상태 표시 패턴
```

---

# 2. 실습 준비

## 2.1 준비물

| 항목 | 내용 |
| --- | --- |
| Board | Raspberry Pi 4 |
| GPIO | BCM GPIO17 |
| LED | 1개 |
| 저항 | 330Ω |
| Breadboard | 1개 |
| Jumper Wire | 여러 개 |
| Python Library | `gpiozero` |

---

## 2.2 GPIO HIGH / LOW

<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/cb4ac2fe-fb35-45f0-b693-ea318d645cdd" />


Raspberry Pi GPIO는 **3.3V 논리**를 사용한다.

| 상태 | 의미 | 출력 전압 | LED |
| --- | --- | --- | --- |
| `LOW` | 논리 0 | 약 0V | OFF |
| `HIGH` | 논리 1 | 약 3.3V | ON |

Python에서는 다음 명령으로 상태를 변경한다.

```python
led.on()
```

```text
GPIO17 HIGH
→ 약 3.3V
→ LED ON
```

```python
led.off()
```

```text
GPIO17 LOW
→ 약 0V
→ LED OFF
```

> **주의:** GPIO 핀에 5V를 직접 연결하지 않는다.

---

# 3. GPIO17 핀 확인

이번 실습에서는 **BCM GPIO17**을 사용하였다.

<img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/f256c903-0879-4ef6-ae93-c451a08dc022" />


```text
BCM GPIO17 = 물리 핀 11
GND        = 물리 핀 6
```

Python 코드에서 사용하는

```python
LED(17)
```

의 `17`은 **물리 핀 번호가 아니라 BCM 번호**이다.

특히 다음 두 핀을 혼동하지 않도록 주의한다.

```text
GPIO17      → 물리 핀 11
물리 핀 17 → 3.3V 전원
```

---

# 4. LED 회로 구성

## 4.1 LED 극성

LED는 방향이 있는 부품이다.

```text
긴 다리   → 애노드(Anode, +)
짧은 다리 → 캐소드(Cathode, -)
```

이번 실습에서는 LED의 긴 다리가 GPIO 쪽, 짧은 다리가 GND 쪽을 향하도록 연결하였다.

---

## 4.2 배선 순서

안전한 전류 경로는 다음과 같다.         

<p>
<img width="1001" height="445" alt="image" src="https://github.com/user-attachments/assets/8060fdad-df8f-4989-bce6-0f99f3a8f34c" />
</p>


<img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/15fa3984-7203-414b-86b3-f67876e73459" />

```text
GPIO17
  ↓
330Ω 저항
  ↓
LED 긴 다리(+)
  ↓
LED 짧은 다리(-)
  ↓
GND
```

실제 핀 번호를 포함하면 다음과 같다.

```text
Raspberry Pi 물리 핀 11(GPIO17)
          ↓
        330Ω
          ↓
     LED 긴 다리(+)
          ↓
     LED 짧은 다리(-)
          ↓
Raspberry Pi 물리 핀 6(GND)
```

<img width="270" height="346" alt="image" src="https://github.com/user-attachments/assets/85469389-2eeb-4deb-8794-5171d23137cf" />


---

## 4.3 전원 연결 전 확인

배선을 변경할 때는 Raspberry Pi의 전원을 끈 상태에서 작업하였다.

전원을 다시 연결하기 전에 다음 항목을 확인한다.

- [ ] 전원이 분리되어 있는가?
- [ ] BCM GPIO17이 물리 핀 11에 연결되어 있는가?
- [ ] 저항이 LED와 직렬로 연결되어 있는가?
- [ ] LED 애노드가 GPIO 쪽인가?
- [ ] LED 캐소드가 GND 쪽인가?
- [ ] GND가 올바르게 연결되어 있는가?
- [ ] 전원 레일과 GND 레일이 섞이지 않았는가?

---

# 5. Python 실습 환경 확인

실습 코드는 **Raspberry Pi에서 실행**하였다.

VS Code Remote-SSH로 Raspberry Pi에 접속한 뒤 다음 폴더를 사용하였다.

```bash
mkdir -p ~/embedded/week03
cd ~/embedded/week03
```
<img width="500" height="132" alt="image" src="https://github.com/user-attachments/assets/3f11c673-d091-469b-9a3d-d48fe6181353" />


현재 위치 확인:

```bash
pwd
```

```text
/home/allen1026/embedded/week03
```

Python 버전 확인:

```bash
python3 --version
```

`gpiozero` import 확인:

```bash
python3 -c "import gpiozero; print('gpiozero import OK')"
```

실제 확인 결과:

<img width="700" height="184" alt="image" src="https://github.com/user-attachments/assets/2d44ec9f-a98d-4f53-b1bb-b1d189fb3dc3" />


```text
gpiozero import OK
```

다음 명령도 실행하였다.

```bash
python3 -c "import gpiozero; print(gpiozero.__version__)"
```

이번 실습에서 사용한 파일은 다음과 같다.

```text
led_on.py
blink.py
pwm_led.py
status_led.py
```
---

# 6. 실습 1 — LED 단일 점등

가장 먼저 LED가 정상적으로 연결되었는지 확인하기 위해 **2초 동안 LED를 켰다가 끄는 코드**를 실행하였다.

## 6.1 코드 작성

`led_on.py`

```python
from gpiozero import LED
from time import sleep

led = LED(17)   # BCM GPIO17 사용

led.on()        # LED ON
sleep(2)

led.off()       # LED OFF
led.close()     # GPIO 리소스 정리
```

## 6.2 실행

```bash
python3 led_on.py
```

## 6.3 예상 동작

```text
프로그램 실행
   ↓
LED ON
   ↓
2초 대기
   ↓
LED OFF
   ↓
프로그램 종료
```

## 6.4 결과


https://github.com/user-attachments/assets/05c24ef6-ca5c-4478-b206-05ef38acf60a


LED가 **약 2초 동안 켜진 뒤 정상적으로 꺼지는 것**을 확인하였다.

> `led_on.py` 실행 → LED ON → 2초 후 OFF

---

# 7. 실습 2 — 안전한 종료

GPIO 프로그램은 실행 도중 오류가 발생하거나 `Ctrl+C`로 중단될 수 있다.

이때 LED를 켜진 상태로 남기지 않도록 `try / finally`를 사용하였다.

## 7.1 코드

```python
from gpiozero import LED
from time import sleep

led = LED(17)

try:
    led.on()
    sleep(2)

finally:
    led.off()
    led.close()
```

## 7.2 핵심

```text
try
→ 정상적으로 실행할 GPIO 코드

finally
→ 오류 또는 중단 여부와 관계없이 실행
→ LED OFF
→ GPIO 리소스 반환
```
## 7.3 결과

https://github.com/user-attachments/assets/c7532996-3ac2-4519-8118-cb8e1441e2c6


`close()`를 사용하면 사용한 GPIO 리소스를 정리할 수 있다.



---

# 8. 실습 3 — 기본 반복 점멸

다음으로 `for` 반복문을 이용해 LED를 **1초 ON / 1초 OFF** 상태로 5회 반복하였다.

## 8.1 코드

`blink.py`

```python
from gpiozero import LED
from time import sleep

led = LED(17)

try:
    for count in range(5):
        led.on()
        sleep(1.0)

        led.off()
        sleep(1.0)

        print(count + 1)

finally:
    led.close()
```

## 8.2 실행

```bash
python3 blink.py
```

## 8.3 설정

```text
ON   : 1.0초
OFF  : 1.0초
반복 : 5회
```

한 주기는 다음과 같다.

```text
1초 ON + 1초 OFF = 2초
```

터미널 출력:

```text
1
2
3
4
5
```

## 8.4 결과

LED가 일정한 속도로 천천히 5회 점멸하는 것을 확인하였다.

 
https://github.com/user-attachments/assets/2d6aef49-06ad-454e-ad00-826a9590b733


> `1.0초 ON / 1.0초 OFF × 5회`

---

# 9. 실습 4 — 비대칭 점멸

기본 점멸 코드에서 ON 시간과 OFF 시간을 변경하였다.

## 9.1 변경 조건

```text
ON   : 0.2초
OFF  : 0.8초
반복 : 10회
```

## 9.2 코드

```python
from gpiozero import LED
from time import sleep

led = LED(17)

try:
    for count in range(10):
        led.on()
        sleep(0.2)

        led.off()
        sleep(0.8)

        print(count + 1)

finally:
    led.off()
    led.close()
```

## 9.3 실행

```bash
python3 blink.py
```

## 9.4 결과


https://github.com/user-attachments/assets/2eb87d79-06fe-4103-9ed6-e33de5ff34d9



```text
짧게 켜짐
→ 길게 꺼짐
→ 반복
```

---

# 10. 실습 5 — blink()를 이용한 비동기 점멸

반복문을 직접 작성하지 않고 `gpiozero`의 `blink()`를 사용하였다.

## 10.1 코드

```python
from gpiozero import LED
from signal import pause

led = LED(17)

led.blink(
    on_time=0.2,
    off_time=0.8
)

try:
    pause()

finally:
    led.close()
```

## 10.2 실행

```bash
python3 blink.py
```

## 10.3 동작

`blink()`를 호출하면 LED 점멸이 백그라운드에서 실행된다.

```text
led.blink()
   ↓
0.2초 ON / 0.8초 OFF 반복
```

`pause()`는 프로그램이 종료되지 않도록 유지한다.

프로그램을 종료하려면:

```text
Ctrl + C
```

를 입력한다.

## 10.4 반복문과 blink() 비교

| 방식 | 특징 |
| --- | --- |
| `for` + `sleep()` | 반복 횟수와 시간을 직접 제어 |
| `blink()` | 간단한 코드로 백그라운드 점멸 |
| `pause()` | 프로그램이 종료되지 않도록 유지 |

  
## 10.4 결과
https://github.com/user-attachments/assets/6e755de6-f990-43cf-bede-0b778dcb4e24

---

# 11. 실습 6 — 경고 패턴 만들기

단순 반복이 아닌 **의미가 있는 점멸 패턴**을 직접 만들었다.

## 11.1 패턴

```text
0.1초 ON
0.1초 OFF
× 3회
   ↓
1.5초 휴지
```

## 11.2 코드

```python
from gpiozero import LED
from time import sleep

led = LED(17)

try:
    for _ in range(3):
        led.on()
        sleep(0.1)

        led.off()
        sleep(0.1)

    sleep(1.5)

finally:
    led.off()
    led.close()
```

## 11.3 결과

https://github.com/user-attachments/assets/a97d6940-bfd1-4f82-94bb-c479f3429b93


LED가 **세 번 빠르게 점멸한 뒤 긴 시간 동안 꺼져 있는 패턴**으로 동작하였다.

---

# 12. 점멸 실습 비교

| 실습 | 설정 | 실제 동작 |
| --- | --- | --- |
| 기본 점멸 | 1.0s / 1.0s × 5 | 일정한 느린 점멸 |
| 비대칭 점멸 | 0.2s / 0.8s × 10 | 짧게 켜지고 길게 꺼짐 |
| `blink()` | 0.2s / 0.8s | 종료 전까지 반복 |
| 경고 패턴 | 0.1s × 3 + 1.5s 휴지 | 세 번 빠르게 점멸 후 휴지 |

점멸 패턴은 기본적으로 다음 요소를 변경하여 만들 수 있다.

```text
ON 시간
OFF 시간
반복 횟수
휴지 시간
```

---

# 13. 실습 7 — PWM 밝기 제어

## 13.1 PWM

PWM은 빠르게 `HIGH`와 `LOW`를 반복하여 LED의 **평균 밝기**를 조절하는 방식이다.

GPIO는 실제로 계속 두 상태만 출력한다.

```text
HIGH ≈ 3.3V
LOW  ≈ 0V
```

PWM은 실제 아날로그 전압을 출력하는 방식이 아니다.

---

## 13.2 Duty Cycle

HIGH 상태가 한 주기에서 차지하는 비율을 **Duty Cycle**이라고 한다.  

<img width="500" height="323" alt="image" src="https://github.com/user-attachments/assets/b72fc9b0-295c-4714-bbc3-7395d62c2394" />

   
```text
0%   → 항상 LOW
25%  → 25%만 HIGH
50%  → 절반이 HIGH
75%  → 75%가 HIGH
100% → 항상 HIGH
```


---

## 13.3 PWMLED 코드

`pwm_led.py`

```python
from gpiozero import PWMLED
from time import sleep

led = PWMLED(17)

try:
    for value in [0.0, 0.25, 0.5, 0.75, 1.0]:
        led.value = value
        print(f"duty={value:.2f}")
        sleep(2)

    led.pulse(
        fade_in_time=1,
        fade_out_time=1
    )

    sleep(6)

finally:
    led.close()
```

## 13.4 실행

```bash
python3 pwm_led.py
```

## 13.5 value와 밝기

| `value` | Duty Cycle | LED |
| --- | --- | --- |
| `0.0` | 0% | OFF |
| `0.25` | 25% | 어두움 |
| `0.5` | 50% | 중간 |
| `0.75` | 75% | 밝음 |
| `1.0` | 100% | 최대 밝기 |

터미널 출력:

```text
duty=0.00
duty=0.25
duty=0.50
duty=0.75
duty=1.00
```

## 13.6 결과


https://github.com/user-attachments/assets/adf22263-7fa4-422d-9480-6da27fa3616c



LED 밝기가

```text
0%
↓
25%
↓
50%
↓
75%
↓
100%
```

순서로 단계적으로 밝아지는 것을 확인하였다.


---
# 14. 실습 8 — pulse() 밝기 변화

`PWMLED`의 `pulse()`를 이용하면 LED가 서서히 밝아졌다가 다시 어두워지는 효과를 만들 수 있다.

```python
led.pulse(
    fade_in_time=1,
    fade_out_time=1
)
```

동작:

```text
LED 어두움
   ↓
서서히 밝아짐
   ↓
최대 밝기
   ↓
서서히 어두워짐
   ↓
반복
```

https://github.com/user-attachments/assets/51e7c8a6-56e4-4165-b10d-a36a166a4305




---
# 15. 실습 9 — LED 상태 패턴

LED의 점멸 패턴을 시스템의 상태와 연결하였다.

```text
정상
→ 느린 점멸

경고
→ 빠른 점멸

오류
→ 세 번 빠르게 점멸 후 긴 휴지
```

---

## 15.1 상태 함수 작성

`status_led.py`

```python
from gpiozero import LED
from time import sleep

led = LED(17)


def show_ok():
    led.blink(1.0, 1.0)


def show_warning():
    led.blink(0.2, 0.2)


def show_error():
    led.off()

    for _ in range(3):
        led.on()
        sleep(0.1)

        led.off()
        sleep(0.1)

    sleep(1.5)
```

상태별 코드를 함수로 분리하면 동일한 패턴을 다시 사용하기 쉬워진다.

---

## 15.2 정상 상태 — show_ok()

테스트 코드:

```python
try:
    show_ok()
    sleep(6)

finally:
    led.off()
    led.close()
```

동작:

```text
1.0초 ON
1.0초 OFF
→ 느린 점멸
```

https://github.com/user-attachments/assets/31f83253-4aa8-4e04-a719-94d100b1f812

> `show_ok()` 느린 점멸

---

## 15.3 경고 상태 — show_warning()

테스트 코드:

```python
try:
    show_warning()
    sleep(6)

finally:
    led.off()
    led.close()
```

동작:

```text
0.2초 ON
0.2초 OFF
→ 빠른 점멸
```


https://github.com/user-attachments/assets/d57b4242-25fa-414e-9c56-d3a7fcd47794


> `show_warning()` 빠른 점멸

---

## 15.4 오류 상태 — show_error()

최종 테스트 코드는 다음과 같다.

```python
from gpiozero import LED
from time import sleep

led = LED(17)


def show_ok():
    led.blink(1.0, 1.0)


def show_warning():
    led.blink(0.2, 0.2)


def show_error():
    led.off()

    for _ in range(3):
        led.on()
        sleep(0.1)

        led.off()
        sleep(0.1)

    sleep(1.5)


try:
    show_error()

finally:
    led.off()
    led.close()
```

실행:

```bash
python3 status_led.py
```

동작:

```text
빠른 점멸
   ↓
빠른 점멸
   ↓
빠른 점멸
   ↓
1.5초 휴지
   ↓
LED OFF
```


https://github.com/user-attachments/assets/e8cf8628-d20f-495e-9b89-f119dea1afc3


> `show_error()` 세 번 빠른 점멸 후 긴 휴지

---

---

# 16. 문제 해결

<img width="1052" height="501" alt="image" src="https://github.com/user-attachments/assets/f7defa38-a24c-4252-895c-b0234bd0c250" />


---

# 17. 최종 정리

이번 실습의 전체 회로는 다음과 같다.

```text
GPIO17
  ↓
330Ω 저항
  ↓
LED
  ↓
GND
```

코드는 다음 순서로 확장하였다.

```text
on() / off()
     ↓
for 반복 점멸
     ↓
비대칭 점멸
     ↓
blink()
     ↓
경고 패턴
     ↓
PWMLED
     ↓
pulse()
     ↓
상태 패턴
```

이번 실습을 통해 Python 코드가 단순히 프로그램 내부에서만 동작하는 것이 아니라 Raspberry Pi의 GPIO 출력을 변화시키고, 그 결과 실제 LED의 상태와 밝기가 변하는 것을 직접 확인하였다.

```text
Python 코드
    ↓
GPIO 논리 상태
    ↓
전압 출력
    ↓
회로 전류
    ↓
LED 동작
```

또한 LED가 정상적으로 동작하지 않을 경우에는

```text
환경 → 핀 → 코드 → 배선 → 부품
```

순서로 점검하는 것이 효율적이라는 것을 확인하였다.

실습 종료 후에는

```text
코드 저장
→ LED OFF
→ 프로그램 종료
→ 전원 차단
```

순서로 정리하였다.
