# Raspberry Pi 4 원격 개발 환경 구축
## Raspberry Pi OS 설치 → iPhone 핫스팟 → SSH → Tailscale

## 1. 실습 목표

Raspberry Pi 4에 Raspberry Pi OS를 새로 설치하고, 별도의 모니터·키보드·랜선 없이 MacBook에서 원격 접속할 수 있는 환경을 구성한다.

이번 실습에서는 다음을 확인했다.

- Raspberry Pi OS (64-bit) 설치
- iPhone 핫스팟 `woongs` 연결
- MacBook ↔ Raspberry Pi 직접 SSH 접속
- Raspberry Pi의 네트워크 상태 확인
- Tailscale 설치 및 장치 등록
- Tailscale IP를 이용한 SSH 접속
- MacBook 네트워크를 DHCP로 복원한 뒤에도 Tailscale SSH가 동작하는지 최종 검증

---

## 2. 실습 환경

| 항목 | 설정 |
|---|---|
| Raspberry Pi | Raspberry Pi 4 |
| OS | Raspberry Pi OS (64-bit) |
| Hostname | `allen` |
| Username | `allen1026` |
| 개발 노트북 | MacBook Air |
| 모바일 네트워크 | iPhone 개인용 핫스팟 |
| Hotspot SSID | `woongs` |
| 원격 접속 | SSH |
| Overlay Network | Tailscale |
| 최종 Raspberry Pi Tailscale IP | `100.101.187.43` |

> 주의: 비밀번호, 개인 이메일, 인증 URL, 토큰은 GitHub Wiki에 공개하지 않는다.

---

## 3. Raspberry Pi OS 새로 설치

Raspberry Pi Imager를 사용해 microSD 카드를 다시 포맷하고 Raspberry Pi OS를 새로 설치했다.

### Imager 설정

- Device: `Raspberry Pi 4`
- OS: `Raspberry Pi OS (64-bit)`
- Hostname: `allen`
- Username: `allen1026`
- Wi-Fi SSID: `woongs`
- Wi-Fi 보안: 사용
- Hidden SSID: 사용하지 않음
- Wi-Fi Country: `KR`
- SSH: 활성화
- SSH Authentication: 비밀번호 인증

### 설치 순서

1. Raspberry Pi Imager 실행
2. Raspberry Pi 4 선택
3. Raspberry Pi OS (64-bit) 선택
4. microSD 카드 선택
5. 사용자 지정 설정 입력
6. Write 및 Verify 완료
7. microSD를 Raspberry Pi 4에 삽입
8. iPhone 핫스팟 `woongs` 활성화
9. Raspberry Pi 전원 연결
10. 3~5분 대기

### 결과 사진

![Raspberry Pi OS 선택 화면](IMAGE_URL_01)

![Imager 사용자 지정 화면](IMAGE_URL_02)

![OS Write 완료 화면](IMAGE_URL_03)

---

## 4. iPhone 핫스팟 연결 확인

OS를 새로 설치한 뒤 Raspberry Pi가 iPhone 핫스팟 `woongs`에 연결되도록 설정했다.

MacBook도 `woongs`에 연결한 뒤 Raspberry Pi의 hostname을 이용해 확인했다.

```bash
ping -c 4 allen.local
```

결과:

```text
PING allen.local (172.20.10.10): 56 data bytes
Request timeout for icmp_seq 0
Request timeout for icmp_seq 1
...
```

`allen.local`이 `172.20.10.10`으로 해석되었기 때문에 Raspberry Pi가 iPhone 핫스팟에서 IP를 받은 것을 확인할 수 있었다.

그러나 MacBook의 IPv4 주소를 확인했을 때 다음과 같이 다른 주소 대역이 할당되어 있었다.

```bash
ifconfig en0 | grep -E 'inet |status:'
```

결과:

```text
inet 192.0.0.2 netmask 0xffffffff broadcast 192.0.0.2
status: active
```

Raspberry Pi는 `172.20.10.10`, MacBook은 `192.0.0.2/32`를 사용하고 있어 직접 통신이 불안정했다.

---

## 5. MacBook IPv4를 임시 수동 설정

Raspberry Pi와 같은 iPhone 핫스팟 내부 대역에서 직접 통신하기 위해 MacBook의 IPv4를 임시로 수동 설정했다.

macOS:

`시스템 설정 → Wi-Fi → woongs → 세부사항 → TCP/IP`

설정값:

```text
IPv4 구성: 수동
IP 주소: 172.20.10.14
서브넷 마스크: 255.255.255.240
라우터: 172.20.10.1
```

설정 후 확인:

```bash
ifconfig en0 | grep "inet "
```

결과:

```text
inet 172.20.10.14 netmask 0xfffffff0 broadcast 172.20.10.15
```

이후 Raspberry Pi에 다시 ping을 수행했다.

```bash
ping -c 4 172.20.10.10
```

결과:

```text
64 bytes from 172.20.10.10: icmp_seq=1 ttl=64 time=10.402 ms
64 bytes from 172.20.10.10: icmp_seq=2 ttl=64 time=98.918 ms
64 bytes from 172.20.10.10: icmp_seq=3 ttl=64 time=11.729 ms
```

4개 패킷 중 3개가 응답하여 MacBook과 Raspberry Pi 사이의 직접 통신이 가능한 것을 확인했다.

### 결과 사진

![Mac 수동 IPv4 설정 화면](IMAGE_URL_04)

![Raspberry Pi ping 성공 화면](IMAGE_URL_05)

---

## 6. SSH 원격 접속 성공

Raspberry Pi의 iPhone 핫스팟 IP 주소는 `172.20.10.10`이었다.

MacBook에서 다음 명령으로 SSH 접속을 시도했다.

```bash
ssh allen1026@172.20.10.10
```

정상적으로 로그인되어 Raspberry Pi 셸이 열렸다.

```text
allen1026@allen:~ $
```

### 원격 환경 확인

SSH 접속 후 Raspberry Pi에서 다음 명령을 실행했다.

```bash
hostname
whoami
hostname -I
nmcli -t -f ACTIVE,SSID dev wifi
```

결과:

```text
allen
allen1026
172.20.10.10 2001:2d8:2192:e523:da3a:ddff:fee1:e92a
yes:woongs
```

이를 통해 다음을 확인했다.

- Hostname: `allen`
- User: `allen1026`
- Raspberry Pi IPv4: `172.20.10.10`
- 현재 Wi-Fi: `woongs`
- SSH 원격 접속: 정상

### 결과 사진

![SSH 접속 성공 화면](IMAGE_URL_06)

![hostname, whoami, IP, Wi-Fi 확인 화면](IMAGE_URL_07)

---

## 7. Tailscale 설치

네트워크가 변경될 때 Raspberry Pi의 로컬 IP를 다시 찾지 않도록 Tailscale을 사용했다.

Raspberry Pi SSH 터미널에서 설치:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

설치 후 활성화:

```bash
sudo tailscale up
```

현재 Tailscale 상태 확인:

```bash
tailscale status
```

결과:

```text
100.101.187.43  allen-1     ...  linux  -
100.101.139.21  allen       ...  linux  offline, last seen 9h ago
100.120.95.6    macbookair  ...  macOS  -
```

OS를 새로 설치하면서 Raspberry Pi가 Tailscale에서 새로운 장치로 등록되었고, 기존 장치 `allen`은 offline 상태로 남아 있었다.

현재 Raspberry Pi의 새 장치명은 `allen-1`이며 Tailscale IP는 다음과 같다.

```bash
tailscale ip -4
```

결과:

```text
100.101.187.43
```

> 기존 Tailscale IP `100.101.139.21`은 이전 OS 설치에서 사용된 노드이므로 더 이상 사용하지 않는다.

### 결과 사진

![Tailscale status 화면](IMAGE_URL_08)

![Tailscale IP 확인 화면](IMAGE_URL_09)

---

## 8. MacBook에서 Tailscale 연결 확인

Raspberry Pi SSH 세션에서 `exit`하여 MacBook 터미널로 돌아왔다.

MacBook에서 Raspberry Pi의 새 Tailscale IP로 ping을 수행했다.

```bash
tailscale ping 100.101.187.43
```

결과:

```text
pong from allen-1 (100.101.187.43) via 172.20.10.10:41641 in 102ms
```

MacBook과 Raspberry Pi가 Tailscale을 통해 통신 가능한 상태임을 확인했다.

### 결과 사진

![Mac에서 Tailscale ping 성공 화면](IMAGE_URL_10)

---

## 9. MacBook IPv4 설정을 DHCP로 복원

직접 SSH 연결 테스트를 위해 수동으로 설정했던 MacBook IPv4를 다시 DHCP로 복원했다.

```bash
sudo networksetup -setdhcp Wi-Fi
```

그 후 Tailscale 연결을 다시 확인했다.

```bash
tailscale ping 100.101.187.43
```

결과:

```text
pong from allen-1 (100.101.187.43) via [IPv6 주소]:41641 in 11ms
```

즉 MacBook의 수동 IPv4 설정을 제거한 뒤에도 Tailscale 연결이 정상적으로 유지되었다.

---

## 10. Tailscale IP를 이용한 최종 SSH 접속

MacBook에서 Raspberry Pi의 로컬 IP가 아닌 Tailscale IP를 사용해 SSH 접속을 수행했다.

```bash
ssh allen1026@100.101.187.43
```

결과:

```text
Linux allen ...
Last login: Mon Sep 28 11:41:36 2026 from 100.120.95.6
allen1026@allen:~ $
```

MacBook의 Tailscale IP `100.120.95.6`에서 Raspberry Pi로 정상 로그인된 것을 확인했다.

### 결과 사진

![DHCP 복원 후 Tailscale ping 및 SSH 성공 화면](IMAGE_URL_11)

---

## 11. 최종 네트워크 구조

```text
              iPhone Hotspot "woongs"
                /              \
               /                \
          MacBook Air        Raspberry Pi 4
             |                    |
             |                    |
       Tailscale              Tailscale
      100.120.95.6          100.101.187.43
             \                    /
              \------ SSH -------/
```

최종적으로 Raspberry Pi가 인터넷에 연결되어 있고 Tailscale이 실행 중이면, Raspberry Pi의 로컬 IP가 변경되더라도 다음 명령으로 접속할 수 있다.

```bash
ssh allen1026@100.101.187.43
```

---

## 12. 문제 및 해결 과정

### 문제 1. MacBook과 Raspberry Pi가 같은 iPhone 핫스팟에 연결되었지만 ping/SSH가 불안정함

Raspberry Pi:

```text
172.20.10.10
```

MacBook:

```text
192.0.0.2/32
```

서로 다른 IPv4 주소 구조로 인해 직접 통신이 정상적으로 되지 않았다.

### 해결

MacBook을 Raspberry Pi와 같은 `172.20.10.x` 대역으로 임시 수동 설정했다.

```text
MacBook: 172.20.10.14/28
Raspberry Pi: 172.20.10.10
Gateway: 172.20.10.1
```

그 결과 ping과 SSH 접속에 성공했다.

---

### 문제 2. 네트워크가 변경되면 Raspberry Pi의 로컬 IP도 변경됨

iPhone 핫스팟, 집 Wi-Fi, 학교 네트워크 등에 따라 Raspberry Pi가 다른 로컬 IP를 받을 수 있다.

### 해결

Tailscale을 설치해 Raspberry Pi에 별도의 Tailscale IP를 할당했다.

```text
Raspberry Pi Tailscale IP: 100.101.187.43
```

이후 로컬 IP 대신 Tailscale IP로 SSH 접속하도록 구성했다.

---

### 문제 3. OS 재설치 후 기존 Tailscale 장치가 offline으로 남음

기존 장치:

```text
allen
100.101.139.21
offline
```

새로 설치된 장치:

```text
allen-1
100.101.187.43
online
```

### 해결

현재 설치된 Raspberry Pi에서는 새 주소 `100.101.187.43`을 사용한다.

필요한 경우 Tailscale 관리 페이지에서 offline 상태인 기존 `allen` 노드를 삭제하고 `allen-1`의 이름을 정리할 수 있다.

---

## 13. 최종 확인 명령

### Raspberry Pi 환경 확인

```bash
hostname
whoami
hostname -I
```

### Wi-Fi 연결 확인

```bash
nmcli -t -f ACTIVE,SSID dev wifi
```

정상 결과:

```text
yes:woongs
```

### Tailscale 확인

```bash
tailscale status
tailscale ip -4
```

현재 Raspberry Pi Tailscale IP:

```text
100.101.187.43
```

### MacBook에서 Raspberry Pi 연결

```bash
tailscale ping 100.101.187.43
ssh allen1026@100.101.187.43
```

---

## 14. 최종 결과

- Raspberry Pi OS (64-bit) 새 설치 완료
- iPhone 핫스팟 `woongs` 연결 성공
- Raspberry Pi IP `172.20.10.10` 확인
- MacBook에서 Raspberry Pi 직접 SSH 성공
- `hostname`, `whoami`, `hostname -I` 확인 완료
- `nmcli`를 통해 `yes:woongs` 확인
- Tailscale 설치 및 새 노드 등록 완료
- Raspberry Pi Tailscale IP `100.101.187.43` 확인
- MacBook → Raspberry Pi Tailscale ping 성공
- MacBook IPv4를 DHCP로 복원
- DHCP 상태에서도 Tailscale SSH 최종 성공

최종 SSH 접속 명령:

```bash
ssh allen1026@100.101.187.43
```
