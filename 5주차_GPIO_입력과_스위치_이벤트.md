# 6주차 - GPIO 입력과 스위치 이벤트

## 1. 학습 목표

이번 주차에서는 Raspberry Pi 4의 GPIO를 입력으로 사용하여 푸시버튼의 상태를 읽고, 버튼의 물리적인 동작을 Python 프로그램의 이벤트로 처리하는 방법을 학습하였다.

이번 실습의 핵심 흐름은 다음과 같다.

- GPIO 입력과 출력의 차이 이해
- 4핀 푸시버튼 구조 이해
- Floating Input과 Pull-up / Pull-down 이해
- Active-Low 동작 이해
- GPIO17 버튼 입력
- Polling 방식으로 상태 확인
- Event 방식으로 상태 변화 감지
- GPIO17 입력으로 GPIO18 LED 출력 제어
- Toggle 동작 구현
- Switch Bounce와 Debouncing 적용
- `hold_time`을 이용한 길게 누르기 처리

이번 실습에서 사용한 주요 GPIO는 다음과 같다.

| 용도 | BCM 번호 | 물리 핀 번호 |
|---|---:|---:|
| 버튼 입력 | GPIO17 | 11 |
| LED 출력 | GPIO18 | 12 |
| GND | GND | 6 |

* 추가 자료 : 임베디드에서 주로 사용하는 센서에 대한 정보     

[임베디드_센서_8종.pptx.pdf](https://github.com/user-attachments/files/33595720/_._8.pptx.pdf)


---

## 2. GPIO 입력과 출력

GPIO 출력은 프로그램이 GPIO 핀의 상태를 결정하여 외부 장치를 제어하는 방식이다.

```text
Python → GPIO → 외부 장치
```

<img width="766" height="386" alt="image" src="https://github.com/user-attachments/assets/1b9557a6-6a62-478f-b83e-256411d10515" />


예를 들어 LED, 부저, 제어 신호 등이 GPIO 출력에 해당한다.

GPIO 입력은 외부 장치의 전기적 상태를 GPIO 핀이 읽고 Python 프로그램에서 사용하는 방식이다.

```text
외부 장치 → GPIO → Python
```

예를 들어 버튼, 접점, 디지털 센서 등이 GPIO 입력에 해당한다.

이번 실습에서는 GPIO17을 입력, GPIO18을 출력으로 사용하였다.


---

## 3. 4핀 푸시버튼의 구조

실습에서 사용한 4핀 푸시버튼은 같은 쪽 두 핀이 내부적으로 항상 연결되어 있다.    

<img width="774" height="429" alt="image" src="https://github.com/user-attachments/assets/5d1f289e-d2f8-483c-96da-4ae59bcc1ae6" />

```text
A1 ─── A2

B1 ─── B2
```

버튼을 누르지 않았을 때는 A 그룹과 B 그룹이 분리되어 있고, 버튼을 누르면 두 그룹이 서로 연결된다.

따라서 브레드보드에서는 버튼이 중앙 홈을 가로지르도록 배치해야 하며, GPIO와 GND는 서로 다른 접점 그룹에 연결해야 한다.

---

## 4. Floating Input

GPIO 입력 핀이 어느 전압에도 확실하게 연결되지 않은 상태를 Floating 상태라고 한다.    

<img width="775" height="353" alt="image" src="https://github.com/user-attachments/assets/4bf1e1d0-36b5-4c3d-83ca-da3cbd4cd4cd" />


Floating 상태에서는 주변 전기적 잡음의 영향을 받아 입력값이 HIGH와 LOW 사이에서 불규칙하게 변할 수 있다.

```text
HIGH
LOW
HIGH
HIGH
LOW
...
```

이러한 불안정한 입력을 방지하기 위해 Pull-up 또는 Pull-down 저항을 사용하여 입력 핀의 기본 상태를 결정한다.

---

## 5. Pull-up과 Pull-down

GPIO 입력 핀에는 버튼을 누르지 않았을 때의 기본 상태가 필요하다.

<img width="786" height="405" alt="image" src="https://github.com/user-attachments/assets/02ecfb6a-501b-4f06-b58d-0a86b080abf9" />


### Pull-up

Pull-up 방식에서는 기본 상태를 HIGH로 유지한다.

```text
3.3V
  |
Pull-up
  |
GPIO
  |
Button
  |
 GND
```

버튼을 누르지 않았을 때는 HIGH, 버튼을 누르면 GND와 연결되어 LOW가 된다.

```text
버튼 해제 → HIGH
버튼 누름 → LOW
```

### Pull-down

Pull-down 방식에서는 기본 상태를 LOW로 유지한다.

```text
3.3V
  |
Button
  |
GPIO
  |
Pull-down
  |
 GND
```

버튼을 누르지 않았을 때 LOW, 버튼을 누르면 HIGH가 된다.

```text
버튼 해제 → LOW
버튼 누름 → HIGH
```

이번 실습에서는 Raspberry Pi의 내부 Pull-up 기능을 사용하였다.

> [이론 이미지 삽입 위치]  
> Pull-up과 Pull-down 회로 비교 그림 삽입  
> 권장 이미지: 8페이지

---

## 6. Active-Low

이번 버튼 회로는 내부 Pull-up을 사용하므로 Active-Low 방식으로 동작한다.

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/c4630580-4e46-49aa-b4c0-4853a2290ce5" />


버튼을 누르지 않았을 때:

```text
GPIO17 = HIGH (약 3.3V)
button.is_pressed = False
```

버튼을 누르면 GPIO17이 GND에 연결된다.

```text
GPIO17 = LOW (0V)
button.is_pressed = True
```

즉 전기적으로 LOW가 되었을 때 버튼이 활성화되므로 Active-Low라고 한다.

| 버튼 상태 | GPIO17 전압 | 논리 상태 | gpiozero |
|---|---:|---|---|
| 버튼 해제 | 약 3.3V | HIGH | `False` |
| 버튼 누름 | 0V | LOW | `True` |

`gpiozero`는 Active-Low 회로를 사용자가 이해하기 쉽게 버튼 중심의 `True/False` 값으로 해석한다.

### Active-Low를 사용하는 이유

Active-Low 방식은 내부 Pull-up을 사용하여 버튼을 누르지 않은 기본 상태를 안정적으로 HIGH로 고정할 수 있다.

또한 버튼을 GPIO와 GND 사이에 연결하기만 하면 되므로 회로가 단순하고, Raspberry Pi의 내부 Pull-up을 활용하면 외부 Pull-up 저항을 별도로 연결하지 않아도 된다.

```text
내부 Pull-up으로 기본 상태 HIGH 유지
                ↓
버튼을 누르면 GPIO와 GND 연결
                ↓
GPIO가 LOW가 되면서 버튼 활성 상태로 판단
```


---

## 7. 버튼 입력 회로 구성

버튼은 GPIO17과 GND 사이에 연결하였다.

<img width="797" height="428" alt="image" src="https://github.com/user-attachments/assets/87ef2c77-4138-4719-a863-026214b5a2e6" />


```text
GPIO17 (BCM17, 물리 핀 11)
        |
      [버튼]
        |
GND (물리 핀 6)
```

Python에서 다음과 같이 `Button(17)` 객체를 생성하면 내부 Pull-up이 사용된다.

```python
from gpiozero import Button

button = Button(17)
```

따라서 외부 Pull-up 저항을 별도로 연결할 필요가 없다.



### 배선 전 확인 사항

```text
GPIO17 = BCM17 = 물리 핀 11
GND = 물리 핀 6
버튼은 브레드보드 중앙 홈을 가로질러 배치
서로 다른 접점 그룹 사용
GPIO에 5V 직접 연결 금지
배선 변경은 Raspberry Pi 전원이 꺼진 상태에서 진행
```
<img width="284" height="329" alt="image" src="https://github.com/user-attachments/assets/7f23dfb6-a636-4022-a197-65dfe60f6d16" />
---

# 8. 실습 환경

실습 파일은 다음 경로에서 관리하였다.

```bash
~/embedded/week06
```

파일 구성:

```text
week06/
├── button_wait.py
├── button_polling.py
├── button_event.py
├── button_press_release.py
├── button_led.py
├── button_toggle.py
├── button_debounce.py
└── button_hold.py
```

---

# 9. 실습 1 - 버튼 입력 대기

파일:

```text
button_wait.py
```

```python
from gpiozero import Button

button = Button(17)

print("버튼을 누르세요.")

button.wait_for_press()

print("버튼이 눌렸습니다.")

button.close()
```

실행:

```bash
python3 button_wait.py
```

실행 직후:

```text
버튼을 누르세요.
```

버튼을 누르면:

```text
버튼이 눌렸습니다.
```

가 출력되고 프로그램이 종료된다.

`wait_for_press()`는 버튼이 눌릴 때까지 프로그램을 대기시키며, `close()`는 사용한 GPIO 자원을 반환한다.


https://github.com/user-attachments/assets/adc2ffab-333a-4caa-872c-9c3ea644ccd1



---

# 10. 실습 2 - Polling으로 버튼 상태 확인

Polling은 현재 입력 상태를 일정한 간격으로 반복해서 확인하는 방식이다.

파일:

```text
button_polling.py
```

```python
from gpiozero import Button
from time import sleep

button = Button(17)

try:
    while True:
        if button.is_pressed:
            print("PRESSED")
        else:
            print("RELEASED")

        sleep(0.1)

finally:
    button.close()
```

실행:

```bash
python3 button_polling.py
```

버튼을 누르지 않았을 때:

```text
RELEASED
RELEASED
RELEASED
...
```

버튼을 누르고 있을 때:

```text
PRESSED
PRESSED
PRESSED
...
```

Active-Low 방식이므로 실제 GPIO 전압은 LOW이지만 `gpiozero`에서는 버튼이 눌렸다는 의미로 `True`가 반환된다.


https://github.com/user-attachments/assets/68ca0f16-f4e1-45f2-b8ff-8393af198b50


---

# 11. Polling 주기 비교

Polling 주기는 반응 속도와 반복 비용 사이의 절충이다.

### 너무 느린 Polling

```python
sleep(2.0)
```

2초마다 한 번씩 상태를 확인하므로 사용자가 버튼을 짧게 눌렀다가 떼면 입력을 놓칠 수 있다.

### 적절한 Polling

```python
sleep(0.01)
```

또는

```python
sleep(0.1)
```


https://github.com/user-attachments/assets/95216409-4073-483b-9a32-695b58ae402f

### 너무 빠른 Polling

```python
sleep(0.001)
```


https://github.com/user-attachments/assets/81b7a9e1-2863-4391-bbf9-23e0b99ff065


필요 이상으로 같은 상태를 반복해서 확인하게 된다.

| Polling 주기 | 특징 |
|---|---|
| `2.0초` | 짧은 입력을 놓칠 수 있음 |
| `0.01 ~ 0.1초` | 버튼 실습에 적절 |
| `0.001초` | 필요 이상으로 반복 확인 |

Polling 주기는 감지해야 하는 최소 입력 지속 시간보다 충분히 짧아야 한다.




---


# 12. Polling과 Event 방식 비교

<img width="820" height="429" alt="image" src="https://github.com/user-attachments/assets/4938ec52-6c0b-40cf-8737-463e4726f1c2" />


Polling은 프로그램이 입력 상태를 계속 확인하는 방식이다.



```text
입력 상태 확인 → 대기 → 입력 상태 확인 → 대기 → 반복
```

Event 방식은 입력 상태가 변하는 순간에 등록된 Callback 함수를 실행한다.

```text
입력 변화 발생 → Callback 실행
```

| 구분 | Polling | Event |
|---|---|---|
| 처리 방식 | 상태를 반복 확인 | 상태 변화에 반응 |
| 코드 구조 | 반복문 중심 | Callback 중심 |
| 입력이 없을 때 | 계속 상태 확인 | Event 대기 |
| 대표 기능 | `is_pressed` | `when_pressed`, `when_released` |

---

# 13. 실습 3 - when_pressed Event

파일:

```text
button_event.py
```

```python
from gpiozero import Button
from signal import pause

button = Button(17)


def pressed():
    print("버튼을 눌렀습니다.")


button.when_pressed = pressed

try:
    pause()

finally:
    button.close()
```

실행:

```bash
python3 button_event.py
```

버튼을 누를 때마다:

```text
버튼을 눌렀습니다.
```

가 한 번씩 출력된다.

중요한 부분은 다음과 같다.

```python
button.when_pressed = pressed
```

`pressed()`가 아니라 `pressed`를 사용하여 함수 자체를 Callback으로 등록해야 한다.

`pause()`는 프로그램을 종료하지 않고 계속 실행하면서 다음 Event를 기다리게 한다.    

https://github.com/user-attachments/assets/816583ea-fe2b-41c5-8efb-c4ac628673e7


---

# 14. 실습 4 - 누름과 해제 Event

파일:

```text
button_press_release.py
```

```python
from gpiozero import Button
from signal import pause

button = Button(17)


def pressed():
    print("PRESSED")


def released():
    print("RELEASED")


button.when_pressed = pressed
button.when_released = released

try:
    pause()

finally:
    button.close()
```

실행:

```bash
python3 button_press_release.py
```

버튼을 누르면:

```text
PRESSED
```

버튼을 떼면:

```text
RELEASED
```

가 출력된다.

전기적인 상태 변화는 다음과 같다.

```text
버튼 누름
HIGH → LOW
→ when_pressed

버튼 해제
LOW → HIGH
→ when_released
```

Event 방식에서는 단순한 현재 상태뿐 아니라 상태가 변하는 순간을 하나의 사건으로 처리할 수 있다.    


https://github.com/user-attachments/assets/bfb3cdc2-a088-404f-af5e-de184357d8d5


---

# 15. 버튼 입력과 LED 출력 회로

다음 실습에서는 GPIO17 버튼 입력으로 GPIO18 LED 출력을 제어하였다.

<img width="766" height="405" alt="image" src="https://github.com/user-attachments/assets/d2487d9e-ad2e-4130-ad69-a90832ad5075" />

```text
[버튼 입력]

GPIO17
   |
 [버튼]
   |
  GND


[LED 출력]

GPIO18
   |
 330Ω
   |
 LED 긴 다리(+)
 LED 짧은 다리(-)
   |
  GND
```

LED 연결 순서는 다음과 같다.

```text
GPIO18 → 330Ω 저항 → LED 긴 다리(Anode) → LED 짧은 다리(Cathode) → GND
```

GPIO18은 BCM 번호 18이며 물리 핀 12에 해당한다.

<img width="280" height="347" alt="image" src="https://github.com/user-attachments/assets/bd472934-0231-4273-b5d5-96669239e944" />


---

# 16. 실습 5 - 버튼을 누르는 동안 LED 켜기

파일:

```text
button_led.py
```

```python
from gpiozero import Button, LED
from signal import pause

button = Button(17)
led = LED(18)

button.when_pressed = led.on
button.when_released = led.off

try:
    pause()

finally:
    led.off()
    button.close()
    led.close()
```

실행:

```bash
python3 button_led.py
```

동작:

```text
버튼 누름 → LED ON
버튼 해제 → LED OFF
```

다음 코드에서도 괄호 없이 메서드 자체를 Callback으로 등록한다.

```python
button.when_pressed = led.on
button.when_released = led.off
```

프로그램 종료 시 `finally`에서 LED를 끄고 버튼과 LED의 GPIO 자원을 반환한다.

https://github.com/user-attachments/assets/d049a1c7-f44d-4b0b-87b4-efc8fe52fb95

---

# 17. 실습 6 - LED Toggle

버튼을 누를 때마다 LED 상태를 반대로 전환하였다.

파일:

```text
button_toggle.py
```

```python
from gpiozero import Button, LED
from signal import pause

button = Button(17, bounce_time=0.1)
led = LED(18)


def toggle_led():
    led.toggle()

    state = "ON" if led.is_lit else "OFF"
    print(f"LED={state}")


button.when_pressed = toggle_led

try:
    pause()

finally:
    led.off()
    button.close()
    led.close()
```

실행:

```bash
python3 button_toggle.py
```

동작:

```text
초기 상태 → OFF
1회 누름 → ON
2회 누름 → OFF
3회 누름 → ON
4회 누름 → OFF
5회 누름 → ON
```

`led.toggle()`은 현재 LED 상태를 반대로 바꾼다.

```text
OFF → ON
ON → OFF
```


https://github.com/user-attachments/assets/8cc1beba-6eeb-4407-b2c8-a18b91fdc247



---

# 18. Switch Bounce

실제 기계식 스위치는 이상적인 스위치처럼 한 번에 정확하게 상태가 바뀌지 않는다.

<img width="759" height="411" alt="image" src="https://github.com/user-attachments/assets/126f7760-74bb-4d87-a180-eacbbc3a77a5" />


버튼을 한 번 눌러도 접점이 매우 짧은 시간 동안 여러 번 붙었다 떨어질 수 있다. 이 현상을 Bounce라고 한다.

이상적인 입력:

```text
HIGH ─────────┐
              └──────── LOW
```

실제 스위치 입력:

```text
HIGH ─────────┐ ┌─┐ ┌─┐
              └─┘ └─┘ └──── LOW
```

프로그램에서는 사용자가 버튼을 한 번 눌렀음에도 여러 번 눌린 것처럼 Event가 발생할 수 있다.

특히 Toggle 또는 입력 횟수를 세는 프로그램에서 Bounce의 영향을 쉽게 확인할 수 있다.


---

# 19. Debouncing

Bounce에 의해 발생하는 중복 입력을 제거하거나 줄이는 과정을 Debouncing이라고 한다.

`gpiozero`에서는 `bounce_time`을 사용하여 Software Debouncing을 적용할 수 있다.

```python
button = Button(
    17,
    pull_up=True,
    bounce_time=0.1
)
```

`bounce_time=0.1`은 짧은 접점 흔들림을 하나의 입력으로 처리하기 위한 설정이다.

값이 너무 짧으면 Bounce를 충분히 제거하지 못할 수 있고, 값이 너무 길면 정상적인 빠른 두 번째 입력까지 무시할 수 있다.

강의에서는 약 `0.05 ~ 0.2초` 범위를 비교하여 용도에 맞는 값을 선택하도록 한다.

---

# 20. 실습 7 - Debouncing과 Count

파일:

```text
button_debounce.py
```

```python
from gpiozero import Button
from signal import pause

button = Button(
    17,
    pull_up=True,
    bounce_time=0.1
)

count = 0


def count_press():
    global count
    count += 1
    print(f"count={count}")


button.when_pressed = count_press

try:
    pause()

finally:
    button.close()
```

실행:

```bash
python3 button_debounce.py
```

버튼을 누를 때마다:

```text
count=1
count=2
count=3
count=4
count=5
...
```

와 같이 증가한다.

이 실습에서는 버튼 한 번의 물리적인 입력이 프로그램에서도 가능한 한 한 번의 Event로 처리되도록 `bounce_time=0.1`을 적용하였다.


https://github.com/user-attachments/assets/112ab78a-aa97-46f7-a696-8af699757456


---

# 21. 실습 8 - hold_time을 이용한 길게 누르기

파일:

```text
button_hold.py
```

```python
from gpiozero import Button
from signal import pause

button = Button(
    17,
    bounce_time=0.1,
    hold_time=2.0
)


def pressed():
    print("짧게 누름")


def held():
    print("2초 이상 누름")


button.when_pressed = pressed
button.when_held = held

try:
    pause()

finally:
    button.close()
```

실행:

```bash
python3 button_hold.py
```

`hold_time=2.0`으로 설정했기 때문에 버튼을 누른 상태가 2초 이상 유지되면 `when_held`에 등록된 함수가 실행된다.

짧게 누른 경우:

```text
짧게 누름
```

2초 이상 계속 누른 경우:

```text
짧게 누름
2초 이상 누름
```

### 주의할 점

강의 코드의 다음 함수 이름과 출력 문구는 실제 Short Press 판정과는 다르다.

```python
def pressed():
    print("짧게 누름")
```

`pressed()`는 `when_pressed`에 연결되어 있으므로 버튼을 누르는 순간 항상 실행된다.

따라서 길게 누르는 경우에도 먼저 `"짧게 누름"`이 출력되고, 2초 이상 유지되면 `"2초 이상 누름"`이 추가로 출력된다.


https://github.com/user-attachments/assets/8e8ed54e-4a3a-40ff-a4c7-a4a3ca0917ab

---

# 22. 실습 결과 정리

| 과제 | 조건 | 예상 결과 | 검증 내용 |
|---|---|---|---|
| 상태 모니터 | 0.1초 Polling | 누르는 동안 `True` | `PRESSED` 반복 출력 |
| 직접 제어 | 누름 ON / 해제 OFF | 누르는 동안 LED ON | LED 동작 확인 |
| Toggle | `bounce_time=0.1` | 누를 때마다 ON ↔ OFF | 상태 전환 확인 |
| 길게 누름 | `hold_time=2.0` | 2초 후 별도 메시지 | `2초 이상 누름` 출력 |

### Toggle 5회 상태표

초기 LED 상태가 OFF인 경우:

| 버튼 입력 횟수 | LED 상태 |
|---:|---|
| 초기 | OFF |
| 1회 | ON |
| 2회 | OFF |
| 3회 | ON |
| 4회 | OFF |
| 5회 | ON |

> [실습 영상 삽입 위치]  
> 상태 모니터 실습 영상 삽입

> [실습 영상 삽입 위치]  
> 버튼 직접 제어 실습 영상 삽입

> [실습 영상 삽입 위치]  
> Toggle 5회 동작 영상 삽입

> [실습 영상 삽입 위치]  
> 길게 누르기 동작 영상 삽입

---


# 23. 전체 동작 흐름

이번 주차에서 학습한 전체 흐름은 다음과 같다.

```text
사용자가 버튼을 누름
        ↓
스위치 접점 연결
        ↓
GPIO17이 GND와 연결
        ↓
GPIO17 = LOW
        ↓
gpiozero에서 is_pressed = True
        ↓
Polling 또는 Event로 입력 감지
        ↓
Python Callback 실행
        ↓
GPIO18 출력 제어
        ↓
LED ON / OFF
```

실제 버튼에서는 Bounce가 발생할 수 있기 때문에 다음과 같이 Debouncing을 적용한다.

```text
실제 버튼 입력
     ↓
Bounce 발생
     ↓
bounce_time 적용
     ↓
안정적인 Event
     ↓
Python 프로그램에서 처리
```

> [이론 이미지 삽입 위치]  
> 버튼 입력 → GPIO17 → Python Event → GPIO18 LED 출력의 전체 흐름 그림 삽입  
> 권장 이미지: 5페이지 또는 19페이지

---

# 24. 정리

이번 주차에서는 GPIO 입력을 이용하여 푸시버튼의 물리적인 상태 변화를 Python 프로그램의 Event로 변환하는 방법을 학습하였다.

입력 핀은 Floating 상태가 되지 않도록 기본 상태가 필요하며, 이번 실습에서는 Raspberry Pi의 내부 Pull-up을 사용하여 버튼을 누르지 않은 상태를 HIGH로 고정하였다.

버튼을 누르면 GPIO17이 GND와 연결되어 LOW가 되는 Active-Low 방식으로 동작하며, `gpiozero`는 이를 버튼 중심의 의미로 해석하여 `is_pressed=True`를 반환한다.

Polling 방식은 현재 상태를 일정한 주기로 계속 읽고, Event 방식은 눌림이나 해제처럼 상태가 변화하는 순간 Callback 함수를 실행한다.

또한 실제 기계식 스위치에는 Bounce가 존재하기 때문에 `bounce_time`을 이용한 Debouncing이 필요할 수 있다. `hold_time`과 `when_held`를 이용하면 일반적인 누름과 길게 누르는 동작을 서로 다른 입력 Event로 확장할 수 있다.

최종적으로 다음과 같은 흐름을 확인하였다.

```text
입력 회로 구성
    ↓
Pull-up으로 기본 상태 설정
    ↓
Active-Low 버튼 입력
    ↓
Polling으로 상태 확인
    ↓
Event Callback으로 변화 처리
    ↓
버튼 입력으로 LED 출력 제어
    ↓
Bounce 확인 및 Debouncing
    ↓
길게 누르기와 같은 확장 입력 구현
```

이번 실습을 통해 물리적인 버튼 입력이 전압 변화, GPIO 상태, Python Event를 거쳐 실제 출력 장치 제어로 연결되는 전체 과정을 확인할 수 있었다.
