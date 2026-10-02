# 3주차: Raspberry Pi 4 원격 개발 환경 구축 (최종)

> **2주차 원격 개발 환경 매뉴얼을 실제 Raspberry Pi 4 환경에 적용하여 최종 개발 환경을 구축한 과정임  

---

## 1. 실습 목표

Raspberry Pi 4에 Raspberry Pi OS를 새로 설치한 뒤, MacBook Air에서 Raspberry Pi를 원격으로 개발할 수 있는 환경을 최종 구축한다.

전체 구축 흐름은 다음과 같다.

```text
Raspberry Pi OS 설치
        ↓
네트워크 연결
        ↓
SSH
        ↓
Tailscale
        ↓
SSH Config
        ↓
VS Code Remote-SSH
        ↓
Python 가상환경
        ↓
Python 원격 실행
        ↓
Git
        ↓
GitHub
        ↓
SCP
```

이번 실습에서 최종적으로 구축한 기능은 다음과 같다.

- Raspberry Pi OS 64-bit 설치
- iPhone 핫스팟을 이용한 네트워크 연결
- SSH 원격 접속
- Tailscale을 이용한 원격 네트워크 구성
- SSH Config를 이용한 접속 별칭 설정
- VS Code Remote-SSH 개발 환경 구축
- Python 가상환경 `.venv` 구성
- Raspberry Pi에서 Python 원격 실행
- Git 로컬 저장소 구성
- GitHub 원격 저장소 연결 및 Push
- SCP를 이용한 Mac ↔ Raspberry Pi 파일 전송

---

## 2. 실습 환경

| 항목 | 설정 |
| --- | --- |
| Board | Raspberry Pi 4 |
| OS | Raspberry Pi OS (64-bit) |
| Hostname | `allen` |
| Raspberry Pi Username | `allen1026` |
| 개발 PC | MacBook Air |
| 네트워크 | iPhone 개인용 핫스팟 |
| Hotspot SSID | `woongs` |
| 원격 접속 | SSH |
| Overlay Network | Tailscale |
| SSH Alias | `allen-pi` |
| 프로젝트 경로 | `/home/allen1026/projects/week02` |
| GitHub Repository | `jaewoongyoo/Embedded-system` |


---

# 3. Raspberry Pi OS 설치

## 3.1 Raspberry Pi Imager 준비

Raspberry Pi 4를 모니터와 키보드 없이 원격으로 사용하기 위해 Raspberry Pi Imager에서 운영체제 설치 단계부터 네트워크와 SSH 설정을 함께 적용하였다.

Raspberry Pi Imager에서 다음 항목을 선택하였다.

| 설정 | 값 |
| --- | --- |
| Raspberry Pi Device | `Raspberry Pi 4` |
| Operating System | `Raspberry Pi OS (64-bit)` |
| Storage | microSD Card |
 
<img width="675" height="475" alt="OS선택" src="https://github.com/user-attachments/assets/e2acce48-e152-494d-aba1-477d7326a4d6" />


---

## 3.2 OS 사용자 지정 설정

운영체제를 기록하기 전에 Raspberry Pi Imager의 사용자 지정 설정을 이용하여 초기 설정을 구성하였다.

### 일반 설정

```text
Hostname: allen
Username: allen1026
Wi-Fi SSID: woongs
Wi-Fi Country: KR
Hidden SSID: 사용하지 않음
```

Raspberry Pi가 처음 부팅될 때 자동으로 iPhone 핫스팟에 연결될 수 있도록 Wi-Fi 정보를 미리 입력하였다.

### SSH 설정

SSH를 이용해 처음부터 Headless 방식으로 접속할 수 있도록 SSH를 활성화하였다.

```text
Enable SSH: ON
Authentication: Password authentication
```

이 설정을 통해 Raspberry Pi에 별도의 모니터와 키보드를 연결하지 않고 MacBook에서 바로 원격 접속할 수 있도록 구성하였다.

  
<img width="675" height="475" alt="핫스팟 정보입력" src="https://github.com/user-attachments/assets/b80fe516-ef4c-402e-9f1e-b5c2f185d816" />


---

## 3.3 microSD 카드에 OS 기록

설정을 완료한 후 Raspberry Pi OS를 microSD 카드에 기록하였다.

설치 순서는 다음과 같다.

1. Raspberry Pi Imager 실행
2. Raspberry Pi 4 선택
3. Raspberry Pi OS (64-bit) 선택
4. microSD 카드 선택
5. OS 사용자 지정 설정 입력
6. `Write` 실행
7. OS 기록 및 Verify 완료
8. microSD 카드를 Raspberry Pi 4에 삽입
9. iPhone 핫스팟 `woongs` 활성화
10. Raspberry Pi 전원 연결

운영체제 기록이 완료되면 microSD 카드를 Raspberry Pi에 삽입하고 첫 부팅을 진행하였다.

<img width="675" height="475" alt="굽기완료" src="https://github.com/user-attachments/assets/283cd239-2ad0-468e-8644-093deed34357" />


---

# 4. 네트워크 연결

OS 설치 단계에서 등록한 iPhone 핫스팟 `woongs`에 Raspberry Pi를 연결하였다.

Raspberry Pi의 네트워크 상태 확인에는 다음 명령을 사용하였다.

```bash
hostname -I
nmcli -t -f ACTIVE,SSID dev wifi
```

실제 확인 결과 Raspberry Pi의 로컬 IPv4 주소는 다음과 같았다.

```text
172.20.10.10
```

현재 연결된 Wi-Fi도 다음과 같이 확인하였다.

```text
yes:woongs
```

MacBook과 Raspberry Pi의 직접 통신 과정에서 MacBook이 `192.0.0.2/32` 주소를 받아 바로 통신하지 못하는 문제가 발생하였다.  
직접 SSH 연결을 확인하기 위해 MacBook의 IPv4 주소를 Raspberry Pi와 같은 대역으로 임시 설정하였다.

```text
MacBook:       172.20.10.14/28
Raspberry Pi:  172.20.10.10
Gateway:       172.20.10.1
```

이후 다음 명령으로 Raspberry Pi와의 통신을 확인하였다.

```bash
ping -c 4 172.20.10.10
```

<img width="498" height="105" alt="ping 명령어" src="https://github.com/user-attachments/assets/3421695f-0a00-4ca4-8e31-8299e69c7c88" />


---

# 5. SSH 원격 접속

네트워크 연결을 확인한 뒤 MacBook에서 Raspberry Pi로 SSH 접속을 수행하였다.

```bash
ssh allen1026@172.20.10.10
```

접속 후 다음 명령으로 실제 Raspberry Pi 환경에 접속했는지 확인하였다.

```bash
hostname
whoami
hostname -I
```

확인 결과:

```text
hostname : allen
user     : allen1026
IPv4     : 172.20.10.10
```

이를 통해 MacBook에서 Raspberry Pi의 Linux Shell을 원격으로 사용할 수 있음을 확인하였다.

<img width="262" height="188" alt="연결된 정보 확인" src="https://github.com/user-attachments/assets/ecbb5003-24e1-473c-89b4-ec117aa45c53" />


---

# 6. Tailscale 구성

로컬 네트워크가 변경되더라도 동일한 주소로 Raspberry Pi에 접속하기 위해 Tailscale을 설치하였다.

Raspberry Pi에서 다음 명령으로 Tailscale을 설치하였다.

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

연결 상태 및 Tailscale IPv4 주소를 확인하였다.

```bash
tailscale status
tailscale ip -4
```

현재 Raspberry Pi의 Tailscale IP:

```text
100.101.187.43
```

MacBook에서는 다음 명령으로 Raspberry Pi와의 Tailscale 통신을 확인하였다.

```bash
tailscale ping 100.101.187.43
```

이후 Tailscale IP를 이용해 최종 SSH 접속에 성공하였다.

```bash
ssh allen1026@100.101.187.43
```

Tailscale 연결이 정상적으로 구성된 후 MacBook의 임시 수동 IPv4 설정은 다시 DHCP로 복원하였다.

<img width="564" height="298" alt="tailscale 연동" src="https://github.com/user-attachments/assets/173ce805-3924-469f-b8cb-58ecc0f6cc3d" />   
<img width="564" height="298" alt="image" src="https://github.com/user-attachments/assets/ac4aab74-53aa-4279-9b42-2d65295ac42b" />



---

# 7. SSH Config 설정

매번 사용자 이름과 Tailscale IP를 입력하지 않도록 MacBook의 SSH Config에 접속 정보를 등록하였다.

MacBook의 다음 파일을 사용하였다.

```text
~/.ssh/config
```

설정 내용:

```ssh
Host allen-pi
    HostName 100.101.187.43
    User allen1026
    Port 22
```

설정 이후에는 다음과 같이 간단하게 Raspberry Pi에 접속할 수 있다.

```bash
ssh allen-pi
```
<p>
<img width="316" height="129" alt="config 파일" src="https://github.com/user-attachments/assets/8df81367-d06e-4c95-bc6c-168e188bc1bb" />           
</p>
<img width="600" height="50" alt="image" src="https://github.com/user-attachments/assets/83de367a-8d42-4668-8c6e-4d025456b9d2" />

---

# 8. VS Code Remote-SSH

SSH 연결을 기반으로 VS Code에서 Raspberry Pi의 파일을 직접 수정하고 실행할 수 있도록 Remote-SSH 환경을 구성하였다.

VS Code에서 다음 순서로 접속하였다.

```text
Command Palette
→ Remote-SSH: Connect to Host...
→ allen-pi 선택
```

접속 후 VS Code 원격 터미널에서 다음 명령으로 실행 환경을 확인하였다.

```bash
hostname
whoami
pwd
```

확인 결과:

```text
allen
allen1026
/home/allen1026
```

프로젝트 폴더는 Raspberry Pi 내부의 다음 경로를 사용하였다.

```text
/home/allen1026/projects/week02
```

즉, VS Code의 화면과 입력은 MacBook에서 사용하지만 프로젝트 파일과 터미널은 실제 Raspberry Pi에서 동작한다.

<img width="564" height="96" alt="ssh ip입력" src="https://github.com/user-attachments/assets/5b043c2c-5cc8-449a-949a-9e6fcb78a660" />

---

# 9. Python 가상환경 구성

Raspberry Pi 프로젝트별 Python 패키지를 독립적으로 관리하기 위해 `.venv` 가상환경을 구성하였다.

프로젝트 디렉터리:

```bash
mkdir -p ~/projects/week02
cd ~/projects/week02
```

가상환경 생성 및 활성화:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

가상환경이 활성화되면 터미널 앞에 `(.venv)`가 표시된다.

```text
(.venv) allen1026@allen:~/projects/week02 $
```

Python 경로 확인:

```bash
which python
python --version
pip --version
```

실제 Python 인터프리터 경로:

```text
/home/allen1026/projects/week02/.venv/bin/python
```

VS Code의 Python Interpreter 역시 동일한 `.venv/bin/python`을 선택하였다.

---

# 10. Python 원격 실행

VS Code에서 작성한 Python 코드가 실제 Raspberry Pi에서 실행되는지 확인하기 위해 `remote_check.py`를 작성하였다.

```python
import socket
from pathlib import Path
from datetime import datetime

print("hostname:", socket.gethostname())
print("path:", Path.cwd())
print("time:", datetime.now().isoformat(timespec="seconds"))
```

실행:

```bash
python remote_check.py
```

실제 결과:

```text
hostname: allen
path: /home/allen1026/projects/week02
time: 2026-09-28T12:04:04
```

`hostname`이 `allen`으로 출력되고 실행 경로가 Raspberry Pi의 프로젝트 경로로 나타났으므로, MacBook의 VS Code에서 편집한 프로그램이 실제 Raspberry Pi에서 실행되고 있음을 확인하였다.

<img width="547" height="58" alt="ssh 원격 확인" src="https://github.com/user-attachments/assets/86234cc9-7a73-48cf-becc-04e5ac6b8030" />


---

# 11. Git 설정

프로젝트의 버전을 관리하기 위해 Raspberry Pi의 `week02` 디렉터리를 Git 저장소로 초기화하였다.

```bash
cd ~/projects/week02
git init
git branch -M main
```

Git 사용자 정보를 설정하였다.

```bash
git config --global user.name "jaewoongyoo"
git config --global user.email "<GitHub 이메일>"
```

가상환경 및 불필요한 파일이 저장소에 포함되지 않도록 `.gitignore`를 작성하였다.

```gitignore
.venv/
__pycache__/
*.pyc
.env
.vscode/
logs/
*.db
```

파일을 Staging한 뒤 첫 Commit을 생성하였다.

```bash
git add .
git commit -m "Add week 2 remote development setup"
```

<img width="570" height="173" alt="파일 커밋" src="https://github.com/user-attachments/assets/86483802-398e-4be8-a4ac-a9e400287cca" />


---

# 12. GitHub 연동

로컬 Git 저장소를 GitHub의 `Embedded-system` Repository와 연결하였다.

Repository:

```text
jaewoongyoo/Embedded-system
```

원격 저장소 등록:

```bash
git remote add origin https://github.com/jaewoongyoo/Embedded-system.git
```

`main` 브랜치를 GitHub로 Push하였다.

```bash
git push -u origin main
```

Push 후 상태를 확인하였다.

```bash
git status
git log --oneline -5
```

확인 결과 로컬 `main` 브랜치와 `origin/main`이 동일한 상태임을 확인하였다.

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```   
<p>
<img width="570" height="201" alt="git 연결" src="https://github.com/user-attachments/assets/337a8c5e-6164-4143-9ea0-3fc625812761" />               
</p>
    
<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/a34d8865-f7db-4b55-b442-83a355c29f83" />



---

# 13. SCP 파일 전송

SSH 연결을 이용해 MacBook과 Raspberry Pi 사이에서 파일을 전송하기 위해 SCP를 사용하였다.

## 13.1 MacBook → Raspberry Pi

MacBook의 Desktop에 테스트 파일을 생성한다.

```bash
cd ~/Desktop
echo "Hello Raspberry Pi" > hello.txt
```

SSH Config의 `allen-pi` 별칭을 이용하여 Raspberry Pi의 프로젝트 폴더로 전송한다.

```bash
scp hello.txt allen-pi:/home/allen1026/projects/week02/
```

Raspberry Pi에서 전송 결과를 확인한다.

```bash
cd ~/projects/week02
ls
cat hello.txt
```

<img width="1000" height="106" alt="image" src="https://github.com/user-attachments/assets/41309f42-c7c8-4490-9898-0cbfd0bdd043" />

---

## 13.2 Raspberry Pi → MacBook

Raspberry Pi의 파일을 MacBook의 현재 디렉터리로 가져올 수 있다.

MacBook에서:

```bash
mkdir -p ~/Desktop/scp_receive
cd ~/Desktop/scp_receive
scp allen-pi:/home/allen1026/projects/week02/hello.txt .
```

확인:

```bash
ls
cat hello.txt
```

> <img width="1000" height="296" alt="image" src="https://github.com/user-attachments/assets/97feeb74-8336-43fc-bbd5-d92b42b6ade0" />

---

## 13.3 디렉터리 전체 전송

디렉터리 전체를 전송할 때는 `-r` 옵션을 사용한다.

```bash
scp -r project allen-pi:/home/allen1026/projects/
```

Raspberry Pi에서 다음과 같이 확인할 수 있다.

```bash
ls -R ~/projects/project
```
<p>
<img width="1000" height="348" alt="image" src="https://github.com/user-attachments/assets/bf699738-4c0f-4923-bbd6-cee113b040f8" />      
</p>     
<img width="888" height="138" alt="image" src="https://github.com/user-attachments/assets/719d9d41-fb38-42a4-bd8f-2a31cb4ae259" />


---

# 14. 최종 원격 개발 환경

최종적으로 구성한 개발 환경은 다음과 같다.

```text
┌─────────────────────┐
│     MacBook Air     │
│                     │
│ VS Code             │
│ SSH Config          │
│ Tailscale           │
│ Git / SCP Client    │
└─────────┬───────────┘
          │
          │ SSH / Tailscale
          ▼
┌─────────────────────┐
│   Raspberry Pi 4    │
│                     │
│ Raspberry Pi OS     │
│ SSH Server          │
│ VS Code Server      │
│ Python .venv        │
│ Git Repository      │
└─────────┬───────────┘
          │
          │ git push
          ▼
┌─────────────────────┐
│       GitHub        │
│  Embedded-system    │
└─────────────────────┘
```

MacBook은 화면 표시와 코드 편집을 담당하고, 실제 프로젝트 파일 저장과 Python 실행은 Raspberry Pi에서 수행된다.

Tailscale과 SSH Config를 이용해 Raspberry Pi의 로컬 IP를 매번 확인하지 않고 다음 명령으로 접속할 수 있도록 구성하였다.

```bash
ssh allen-pi
```

VS Code에서도 동일한 `allen-pi` 설정을 사용하여 Remote-SSH로 접속할 수 있다.

---

# 16. 최종 정리

이번 실습에서는 Raspberry Pi OS 설치부터 시작하여 실제 개발에 사용할 수 있는 원격 개발 환경을 최종적으로 구축하였다.

```text
Raspberry Pi OS 설치
        ↓
네트워크 연결
        ↓
SSH 원격 접속
        ↓
Tailscale 원격 네트워크
        ↓
SSH Config
        ↓
VS Code Remote-SSH
        ↓
Python 가상환경
        ↓
Python 원격 실행
        ↓
Git 버전 관리
        ↓
GitHub Repository 연동
        ↓
SCP 파일 전송
```

2주차에서 학습한 원격 개발 환경의 각 요소를 실제 Raspberry Pi 4에 적용하였으며, 이후 임베디드 시스템 실습에서는 이 환경을 기반으로 Raspberry Pi의 GPIO, 센서 및 외부 장치를 제어할 수 있다.

