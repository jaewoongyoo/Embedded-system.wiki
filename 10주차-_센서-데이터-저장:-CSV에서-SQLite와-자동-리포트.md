# 1. 학습 목표

이번 주차에서는 Raspberry Pi 4와 DHT22 센서에서 측정한 온도·습도 값을 단순히 화면에 출력하는 수준을 넘어, **시간·상태·장치 정보와 함께 저장 가능한 데이터로 설계하고 CSV와 SQLite에 기록한 뒤 통계와 HTML 리포트까지 생성하는 과정**을 학습하였다.

추가로 웹기반 IOT 서버 학습을 위해 아래 PDF 자료를 참고했다.

[웹기반_IoT서버_개념.pptx.pdf](https://github.com/user-attachments/files/34541493/_IoT._._10.pptx.pdf)  


핵심 목표는 다음과 같다.

- 센서 측정값에 시간과 상태 정보를 포함한 레코드를 설계한다.
- CSV와 SQLite의 특징을 이해하고 상황에 맞게 사용한다.
- 센서 오류를 정상값과 같은 구조로 기록한다.
- SQL을 사용하여 최신값, 기간 데이터, 평균·최솟값·최댓값 등을 조회한다.
- 저장된 데이터를 이용하여 HTML 리포트와 CSV 내보내기를 생성한다.
- CSV와 SQLite에 저장된 데이터가 서로 일치하는지 교차 검증한다.

---

# 2. 센서 데이터를 저장해야 하는 이유

센서 값을 화면에 출력하기만 하면 현재 상태는 확인할 수 있지만, 프로그램이 종료되거나 시간이 지나면 이전 값은 사라진다. 따라서 센서 데이터를 분석하거나 특정 시점의 상태를 다시 확인하려면 **측정 결과를 기록으로 남기는 과정**이 필요하다.

센서 데이터를 저장하면 다음과 같은 작업이 가능해진다.

### 2.1 현재 상태를 기록으로 남기기

온도와 습도가 특정 시점에 얼마였는지 확인할 수 있다.

### 2.2 시간에 따른 변화 추적

여러 측정값을 시간순으로 저장하면 온도와 습도의 상승·하락, 반복되는 패턴 등을 확인할 수 있다.

### 2.3 오류 상황 재현

측정 실패 시점과 오류 메시지를 함께 저장하면 나중에 어떤 상황에서 문제가 발생했는지 확인할 수 있다.

---

# 3. 센서 데이터가 저장되기까지의 전체 흐름

센서에서 읽은 값은 바로 저장하는 것이 아니라 여러 단계를 거쳐 분석 가능한 데이터로 만들어진다.

<img width="690" height="357" alt="image" src="https://github.com/user-attachments/assets/7c40eae3-6850-48a0-9832-e974c239166b" />


```text
DHT22 센서 측정
        ↓
Raspberry Pi에서 데이터 읽기
        ↓
측정값 검증
        ↓
타임스탬프 생성
        ↓
CSV / SQLite 저장
        ↓
조회 및 통계 계산
        ↓
HTML 리포트 / CSV 내보내기
```

이 과정에서 중요한 점은 **측정값 자체뿐 아니라 시간, 상태, 오류 원인까지 함께 기록한다는 것**이다.



---

# 4. 센서 레코드 설계와 데이터 스키마

## 4.1 측정값만 저장하면 부족한 이유

예를 들어 다음과 같은 데이터만 저장했다고 가정한다.

```text
22.6
37.2
```

이 값만으로는 다음 내용을 알 수 없다.

- 언제 측정한 값인지
- 어떤 장치에서 측정했는지
- 정상적인 측정인지
- 측정 과정에서 오류가 발생했는지

따라서 센서 레코드는 **값(Value), 맥락(Context), 품질(Quality)** 정보를 함께 가져야 한다.

<img width="668" height="344" alt="image" src="https://github.com/user-attachments/assets/d258acf2-cd4b-4360-83d7-e69dca1fe6ca" />


| 구분 | 필드 | 의미 |
|---|---|---|
| 값 | `temperature` | 측정 온도 |
| 값 | `humidity` | 측정 습도 |
| 맥락 | `timestamp` | 측정 시각 |
| 맥락 | `device_id` | 측정 장치 식별자 |
| 품질 | `status` | 정상 또는 오류 상태 |
| 품질 | `error_message` | 오류 발생 원인 |



## 4.2 동일한 스키마 유지

이번 실습에서 사용한 기본 스키마는 다음과 같다.

```text
timestamp, temperature, humidity, status, device_id, error_message
```

정상 측정과 오류 측정 모두 같은 필드를 사용한다.

정상 레코드 예시:

```text
2026-11-08T16:40:34+09:00,22.6,37.2,OK,rpi-01,
```

오류 레코드 예시:

```text
2026-11-08T16:40:39+09:00,,,ERROR,rpi-01,A full buffer was not returned. Try again.
```

오류가 발생했을 때 온도와 습도를 `0`으로 저장하지 않는 것이 중요하다. `0`은 실제 측정값으로 해석될 수 있기 때문이다. 측정 실패 값은 비어 있는 값 또는 `NULL`로 표현하고, `status`와 `error_message`를 이용해 오류임을 명확히 구분한다.



---

# 5. 시간 정보와 ISO 8601

센서 데이터를 시간순으로 분석하려면 측정 시각을 일관된 형식으로 저장해야 한다.

이번 실습에서는 Python의 `datetime`과 `zoneinfo`를 사용해 한국 시간대를 포함한 ISO 8601 형식을 사용하였다.

```python
from datetime import datetime
from zoneinfo import ZoneInfo

KST = ZoneInfo("Asia/Seoul")


def now_text():
    return datetime.now(KST).isoformat(timespec="seconds")
```

출력 예시:


<img width="550" height="40" alt="1  timestamp(ISO 시간생성)" src="https://github.com/user-attachments/assets/e0bdb951-2516-4444-be2c-002193096e81" />

```text
2026-11-08T16:40:34+09:00
```

여기서 `+09:00`은 UTC보다 9시간 빠른 한국 표준시를 의미한다.

타임존을 저장하지 않으면 서로 다른 지역의 장치에서 생성한 데이터를 비교할 때 같은 시각이 다른 의미로 해석될 수 있다. 따라서 장기적으로 데이터를 수집할 때는 **시간대가 포함된 시각 형식**을 사용하는 것이 중요하다.



---

# 6. 센서 측정 주기와 샘플링

센서 데이터를 얼마나 자주 저장할 것인지도 중요한 설계 요소이다.

측정 주기가 너무 짧으면 다음 문제가 발생할 수 있다.

- 비슷한 값이 반복해서 저장된다.
- 저장 데이터 양이 빠르게 증가한다.
- microSD 쓰기 횟수가 늘어난다.
- 센서가 안정적으로 응답할 시간보다 빠르게 요청할 수 있다.

반대로 측정 주기가 너무 길면 짧은 시간 동안 발생하는 변화나 오류를 놓칠 수 있다.

따라서 샘플링 주기는 다음 요소를 고려하여 결정한다.

- 센서의 응답 시간
- 측정 대상의 변화 속도
- 데이터를 보관할 기간
- 이후 수행할 분석의 목적

이번 핵심 실습에서는 **5초 간격**으로 측정값을 기록하였다.


---

# 7. CSV 데이터 저장

## 7.1 CSV 구조

CSV(Comma-Separated Values)는 각 값을 쉼표로 구분하여 저장하는 텍스트 기반 형식이다.

<img width="534" height="31" alt="2  csv 기본파일 및 헤더" src="https://github.com/user-attachments/assets/601edbfe-6387-486c-892c-7c0420a522b7" />


```text
timestamp,temperature,humidity,status,device_id,error_message
2026-11-08T16:40:34+09:00,22.6,37.2,OK,rpi-01,
```

첫 번째 줄은 각 열의 이름을 나타내는 **헤더**, 이후 줄은 각각 하나의 데이터 레코드이다.

CSV의 장점은 구조가 단순하고 사람이 직접 열어볼 수 있다는 점이다. 텍스트 편집기, Excel, Python 등 다양한 환경에서 쉽게 확인하고 공유할 수 있다.


## 7.2 CSV에 정상과 오류를 함께 저장

정상 데이터와 오류 데이터를 별도의 파일로 나누지 않고 같은 스키마에 저장하면 시간 순서와 오류 발생 시점을 함께 확인할 수 있다.

정상일 때는 다음과 같은 형태가 된다.

```text
status = OK
error_message = 없음
```

오류가 발생하면 다음과 같이 저장한다.

```text
temperature = 빈 값
humidity = 빈 값
status = ERROR
error_message = 오류 원인
```


## 7.3 CSV의 한계

CSV는 실험 결과를 빠르게 기록하고 공유하기에는 편리하지만 데이터가 많아질수록 다음과 같은 한계가 있다.\

<img width="693" height="383" alt="image" src="https://github.com/user-attachments/assets/0fa2143d-bfd4-4ef4-8eff-d1de04065a4e" />


- 특정 기간의 데이터만 찾으려면 파일을 순차적으로 읽어야 한다.
- 여러 스레드가 같은 파일에 동시에 기록하면 데이터가 섞일 수 있다.
- 각 열의 데이터 타입이나 필수 조건을 파일 자체가 강제하지 않는다.

따라서 소규모 실험이나 결과 공유에는 CSV가 편리하지만, 검색과 장기 저장이 필요한 경우에는 SQLite가 더 적합하다.

## 7.4 CSV 센서값 저장 

<img width="570" height="128" alt="5  실제 센서 레코드 1컨 CSV 저장" src="https://github.com/user-attachments/assets/ed24fd80-19ea-439d-96f5-c474942b2f52" />

---

# 8. SQLite 데이터베이스

## 8.1 SQLite의 특징

SQLite는 별도의 데이터베이스 서버 없이 하나의 파일로 동작하는 관계형 데이터베이스이다.

이번 실습에서는 다음 파일을 사용하였다.

```text
sensors.db
```

SQLite의 주요 특징은 다음과 같다.

- 하나의 파일로 저장되기 때문에 이동과 백업이 쉽다.
- SQL을 사용해 필터링, 정렬, 기간 조회, 집계를 수행할 수 있다.
- 트랜잭션을 사용해 여러 변경을 하나의 작업 단위로 처리할 수 있다.


## 8.2 SQLite 처리 흐름

SQLite에서 센서 데이터를 처리하는 기본 흐름은 다음과 같다.

<img width="670" height="328" alt="image" src="https://github.com/user-attachments/assets/6856cf33-1997-4bb5-b312-7160a200341a" />


```text
DB 연결
   ↓
테이블 생성
   ↓
데이터 INSERT
   ↓
조건에 맞는 데이터 조회
   ↓
AVG / MIN / MAX / COUNT 집계
   ↓
리포트 생성
```



## 8.3 readings 테이블

이번 실습에서는 다음과 같은 `readings` 테이블을 사용하였다.

<img width="312" height="111" alt="image" src="https://github.com/user-attachments/assets/b4741fc9-7cfe-4b9d-b734-aedc852c66eb" />


```sql
CREATE TABLE IF NOT EXISTS readings (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp TEXT NOT NULL,
    temperature REAL,
    humidity REAL,
    status TEXT NOT NULL,
    device_id TEXT NOT NULL,
    error_message TEXT
)
```

여기서 `temperature`와 `humidity`는 오류가 발생한 경우 값이 존재하지 않을 수 있으므로 `NULL`을 허용한다.

반면 `timestamp`, `status`, `device_id`는 모든 레코드에 반드시 있어야 하므로 `NOT NULL`로 정의하였다.



---

# 9. 안전한 데이터 삽입과 트랜잭션

## 9.1 매개변수 방식 INSERT

SQL 문자열 안에 값을 직접 합치는 대신 `?` 위치에 값을 전달하는 매개변수 방식을 사용한다.

```python
INSERT_SQL = """
INSERT INTO readings (
    timestamp,
    temperature,
    humidity,
    status,
    device_id,
    error_message
)
VALUES (?, ?, ?, ?, ?, ?)
"""
```

Python의 `None`은 SQLite에 저장될 때 SQL의 `NULL`로 변환된다.

이 방식은 값과 SQL 구문을 분리하기 때문에 코드를 더 안전하고 일관되게 작성할 수 있다.



## 9.2 트랜잭션

`with conn:` 블록을 사용하면 작업이 성공했을 때 변경 사항을 확정하고, 실행 중 예외가 발생하면 변경 내용을 되돌릴 수 있다.

<img width="526" height="41" alt="트랜잭션삽입" src="https://github.com/user-attachments/assets/3a9d9a65-3664-48b1-b2b0-509296911502" />


```python
with conn:
    conn.execute(INSERT_SQL, values)
```

즉 데이터 저장 과정 중 문제가 발생하더라도 중간 상태의 데이터를 남기지 않도록 관리할 수 있다.



---

# 10. SQL을 이용한 데이터 조회와 통계

## 10.1 최신 레코드 조회

가장 최근 측정값은 시간을 내림차순으로 정렬한 뒤 한 행만 선택하여 조회할 수 있다.

```sql
SELECT timestamp, temperature, humidity, status
FROM readings
ORDER BY timestamp DESC
LIMIT 1;
```

<img width="486" height="89" alt="최신레코드" src="https://github.com/user-attachments/assets/4a840ac6-9320-46cd-a038-60b69b591caa" />

`status='OK'` 조건을 넣지 않으면 오류 데이터도 최신 기록에 포함된다.


## 10.2 기간 조회

특정 날짜 또는 기간의 정상 데이터만 조회할 때는 시작 시각과 종료 시각을 조건으로 지정한다.

```sql
WHERE status = 'OK'
  AND timestamp >= ?
  AND timestamp < ?
```

<img width="529" height="101" alt="기간조회" src="https://github.com/user-attachments/assets/e457c783-3e42-45e0-8262-e088bee88467" />


종료 시각을 포함하지 않는 `[시작, 끝)` 형태를 사용하면 날짜 범위가 서로 겹치지 않는다.



## 10.3 집계 함수

SQLite에서는 SQL 집계 함수를 사용해 데이터베이스에서 직접 통계를 계산할 수 있다.

| 함수 | 의미 |
|---|---|
| `AVG()` | 평균 |
| `MIN()` | 최솟값 |
| `MAX()` | 최댓값 |
| `COUNT(*)` | 조건을 만족한 데이터 개수 |

```sql
SELECT
    AVG(temperature),
    MIN(temperature),
    MAX(temperature),
    AVG(humidity),
    COUNT(*)
FROM readings
WHERE status = 'OK';
```

<img width="529" height="101" alt="기간통계계산" src="https://github.com/user-attachments/assets/60eeb9e8-514d-4c91-a5e8-a69479f6494f" />


평균만 보면 순간적인 큰 변화가 감춰질 수 있기 때문에 평균, 최소, 최대, 정상 데이터 수, 오류 데이터 수를 함께 확인하는 것이 중요하다.


---

# 11. 자동 리포트와 데이터 내보내기

센서 데이터를 저장하는 것만으로 끝나는 것이 아니라, 필요한 기간의 데이터를 조회하고 통계를 계산한 뒤 사람이 쉽게 확인할 수 있는 형태로 변환할 수 있다.

전체 흐름은 다음과 같다.

<img width="707" height="353" alt="image" src="https://github.com/user-attachments/assets/992e188d-8da6-4bc4-9fdc-c46ca5489091" />

```text
SQLite 데이터
      ↓
기간 SQL 조회
      ↓
데이터 집계
      ↓
통계값 생성
      ↓
HTML 리포트
      ↓
브라우저 확인
      ↓
CSV 내보내기
```


HTML 리포트를 사용하면 평균 온도, 최소·최대 온도, 평균 습도, 정상·오류 기록 수 등을 한 화면에서 확인할 수 있다.

또한 SQL 조회 결과를 다시 CSV 파일로 내보내면 다른 프로그램에서 분석하거나 결과를 공유할 수 있다.



---

# 12. Queue와 SQLite 저장 구조

여러 작업이 동시에 데이터를 생성하는 멀티스레드 환경에서는 각 스레드가 SQLite에 직접 접근하도록 만들기보다, **Queue에 데이터를 전달하고 하나의 DB 저장 스레드가 순차적으로 기록하는 방식**이 안정적이다.

<img width="690" height="369" alt="image" src="https://github.com/user-attachments/assets/fcd42789-b930-4fb6-8a1d-38dd621e59be" />


```text
센서 수집 스레드 ─┐
GPIO 이벤트 스레드 ├──> Queue ───> DB Writer ───> SQLite
상태 수집 스레드 ─┘
```

Queue는 여러 생산자가 전달한 데이터를 순서대로 보관하고, DB Writer가 하나씩 가져와 저장한다.

종료할 때는 `None`과 같은 종료 신호를 Queue에 넣고, DB Writer가 남은 작업을 처리한 뒤 연결을 종료할 수 있다.



---

# 13. microSD 기반 저장 시 고려할 점

Raspberry Pi는 주로 microSD를 저장장치로 사용하기 때문에 일반 PC 저장장치와 다른 특성을 고려해야 한다.

### 쓰기 전략

매번 파일 전체를 다시 작성하기보다 새로운 행이나 트랜잭션을 추가하는 방식으로 기록한다.

### 보존 정책

데이터를 무한히 저장하기보다 오래된 데이터는 요약하거나 백업한 뒤 삭제하는 정책을 사용할 수 있다.

### 전원 안정성

저장 중 갑작스럽게 전원이 차단되면 파일이나 데이터베이스가 손상될 수 있으므로 정상 종료와 안정적인 전원 공급이 중요하다.


---

# 14. 핵심 실습

이번 주차에서는 모든 개별 테스트 코드를 나열하기보다 **센서 데이터가 저장되고 최종 리포트로 만들어지는 핵심 흐름**을 중심으로 정리하였다.

---

## 14.1 DHT22 측정값 30개 CSV 저장

DHT22에서 온도와 습도를 읽고 5초 간격으로 총 30개의 레코드를 `environment.csv`에 저장하였다.

사용한 레코드 구조는 다음과 같다.

```text
timestamp,temperature,humidity,status,device_id,error_message
```

정상 측정은 `status=OK`, 측정 실패는 `status=ERROR`로 기록하였다. 오류 레코드의 온도와 습도에는 잘못된 숫자를 넣지 않고 비어 있는 값으로 저장하였다.

실행 결과 총 30개의 레코드가 저장되었다.

<img width="474" height="311" alt="csv에30개 측정값저장" src="https://github.com/user-attachments/assets/b2f56e24-3ce9-4dbd-ab99-60403c9db4f5" />

```text
데이터 레코드: 30
OK: 1
ERROR: 29
```

CSV 구조 검증 결과도 모두 정상으로 확인되었다.

```text
===== CSV 검증 =====
1. 헤더 확인
정상: 헤더 일치

2. 데이터 개수 확인
데이터 레코드: 30
정상: 30개 이상 저장

3. 열 개수 확인
정상: 모든 레코드가 6개 열

4. 시간 순서 확인
정상: 시간 순서대로 저장

5. 상태 개수 확인
OK: 1
ERROR: 29

6. 오류 원인 확인
정상: 모든 ERROR에 오류 원인 기록
```

---

## 14.2 CSV의 30개 레코드를 SQLite에 저장

CSV에 저장된 30개의 레코드를 `sensors.db`의 `readings` 테이블에도 동일하게 저장하였다.

오류 데이터의 빈 온도·습도 값은 Python에서 `None`으로 변환한 뒤 SQLite의 `NULL`로 저장하였다.

실행 결과는 다음과 같다.

<img width="565" height="60" alt="csv 30개를 SQL에 저장" src="https://github.com/user-attachments/assets/20f2a2d3-d19c-42e1-b8a4-fa30a37b5dc0" />


```text
CSV에서 읽은 레코드: 30
SQLite 저장 레코드: 30
CSV와 SQLite 레코드 수 일치
```

이를 통해 원본 CSV와 SQLite에 같은 개수의 레코드가 저장된 것을 확인하였다.


---

## 14.3 SQLite 최신값·기간 조회·통계 계산

SQLite에 저장된 데이터에서 가장 최근 레코드를 조회하였다.

```text
최신 레코드
 timestamp: 2026-11-08T16:43:09+09:00
 temperature: None
 humidity: None
 status: ERROR
```

가장 마지막 측정이 오류였기 때문에 측정값은 `None`으로 조회되었다.

같은 날짜의 정상 데이터만 조회한 결과는 다음과 같다.

<img width="529" height="101" alt="기간조회" src="https://github.com/user-attachments/assets/89744ba6-8cc8-4eff-bc49-20340a1d021b" />


정상 데이터에 대해 SQL 집계 함수를 사용한 결과는 다음과 같다.

<img width="551" height="116" alt="레포트6개통계" src="https://github.com/user-attachments/assets/dae893b5-cb0d-4ad6-bacc-5a48292ce47b" />


정상 데이터가 1건이었기 때문에 평균, 최소, 최대 온도가 모두 동일하게 계산되었다.

오류 기록까지 포함한 리포트용 통계는 다음과 같다.

```text
평균 온도: 22.6
최저 온도: 22.6
최고 온도: 22.6
평균 습도: 37.2
정상 기록: 1
오류 기록: 29
```

---

## 14.4 HTML 센서 리포트 생성

SQLite에서 계산한 통계와 저장된 센서 레코드를 이용하여 브라우저에서 확인할 수 있는 HTML 리포트를 생성하였다.

최종 리포트에는 다음 정보가 포함되도록 구성하였다.

- 측정 날짜
- 평균 온도
- 최저·최고 온도
- 평균 습도
- 전체 기록 수
- 정상 기록 수
- 오류 기록 수
- 정상 측정 비율
- CSV와 SQLite의 데이터 일치 여부
- 전체 센서 측정 로그

최종 데이터 기준 결과는 다음과 같다.

```text
전체 기록: 30
정상 기록: 1
오류 기록: 29
평균 온도: 22.6 °C
최저 온도: 22.6 °C
최고 온도: 22.6 °C
평균 습도: 37.2 %
```

<img width="691" height="907" alt="최종" src="https://github.com/user-attachments/assets/51ee87ea-b6d5-4104-8f82-f291b4cda278" />

브라우저에서 HTML 파일을 열어 센서 데이터와 통계 결과를 한 페이지에서 확인할 수 있도록 하였다.


---

## 14.5 CSV·SQLite·내보낸 데이터 교차 검증

마지막으로 각 저장 결과가 서로 일치하는지 확인하였다.

```text
===== 최종 검증 =====

원본 CSV: 30
SQLite 전체: 30
SQLite 정상: 1
SQLite 오류: 29
내보낸 CSV: 1

[정상] 원본 CSV와 SQLite 전체 개수 일치
[정상] 정상 + 오류 = 전체 레코드
[정상] daily_export.csv와 정상 레코드 수 일치
```

검증 결과 다음 관계가 모두 성립하였다.

<img width="551" height="168" alt="최종검증" src="https://github.com/user-attachments/assets/a4abb72c-2e5a-4b7f-a3ae-7c6617fe4424" />


```text
원본 CSV 30건 = SQLite 전체 30건

SQLite 정상 1건 + 오류 29건 = 전체 30건

daily_export.csv 1건 = SQLite 정상 1건
```

이를 통해 센서 측정부터 CSV 저장, SQLite 저장, 데이터 조회, 통계 계산, CSV 내보내기까지 데이터 개수가 일관되게 유지되는 것을 확인하였다.


---

# 15. 전체 데이터 처리 흐름 정리

이번 주차의 전체 데이터 흐름을 정리하면 다음과 같다.

```text
DHT22
  ↓
온도·습도 측정
  ↓
측정값 검증
  ↓
Asia/Seoul 타임스탬프 생성
  ↓
status / error_message 추가
  ↓
environment.csv 저장
  ↓
SQLite readings 테이블 저장
  ↓
SQL 최신값·기간 조회
  ↓
AVG / MIN / MAX / COUNT 계산
  ↓
daily_export.csv 생성
  ↓
HTML 센서 리포트 생성
  ↓
CSV / SQLite / 리포트 결과 교차 검증
```

이 과정의 핵심은 단순히 센서 값을 저장하는 것이 아니라, **측정값이 언제 생성되었고 정상인지 오류인지 알 수 있도록 데이터 구조를 설계한 뒤 저장·조회·분석·검증까지 하나의 흐름으로 연결하는 것**이다.

---

# 16. 정리

이번 주차에서는 DHT22 센서의 온도·습도 데이터를 CSV와 SQLite에 저장하고, 저장된 데이터를 SQL로 조회하여 통계를 계산한 뒤 HTML 리포트와 CSV 파일로 다시 출력하는 과정을 구현하였다.

CSV는 구조가 단순하고 사람이 직접 확인하기 쉬워 빠른 실험과 공유에 적합하다. 반면 SQLite는 테이블 구조, 데이터 타입, SQL 조회, 트랜잭션을 지원하기 때문에 데이터가 많아지고 검색·집계 기능이 필요할수록 유리하다.

특히 센서 측정 실패 값을 `0`으로 기록하지 않고 `NULL`과 `ERROR` 상태로 구분하여 저장함으로써 실제 측정값과 오류를 명확하게 구별할 수 있었다.

또한 최종적으로 CSV와 SQLite의 전체 레코드 수, 정상·오류 수, 내보낸 CSV의 행 수를 비교하여 저장 과정에서 데이터가 누락되지 않았는지 검증하였다.

따라서 센서 데이터 저장에서 중요한 것은 단순히 많은 값을 쌓는 것이 아니라 다음 요소를 함께 설계하는 것이다.

```text
측정값
+ 시간
+ 장치 정보
+ 정상/오류 상태
+ 저장 구조
+ 조회 방법
+ 검증 방법
```

이러한 구조를 기반으로 하면 이후 저장된 데이터를 웹 서버나 REST API와 연결하여 브라우저 기반 센서 대시보드로 확장할 수 있다.
