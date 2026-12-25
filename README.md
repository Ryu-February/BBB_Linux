# BeagleBone Black Embedded Linux Practice

비글본 블랙에서 **부트로더부터 커널, 루트 파일시스템까지** 임베디드 리눅스가 켜지는 전 과정을 단계적으로 다루는 **개인 학습 프로젝트**입니다.

[RPI_Linux](https://github.com/Ryu-February/RPI_Linux) 에서 디바이스 드라이버를 구현했지만, 라즈베리파이는 부트로더가 비공개라 커널 이전 구간을 볼 수 없었습니다. 비글본 블랙은 SPL 과 U-Boot 의 소스가 공개되어 있어 그 구간을 이어서 공부합니다.

> 실무 프로젝트가 아닌 학습 목적의 개인 프로젝트입니다. 실제 보드에서 확인한 것만 완료로 표기하고, 확인하지 못한 것은 따로 적습니다.

---

## 하드웨어 구성

```mermaid
flowchart LR
    PC["PC (Windows)<br/>Xshell"]
    RPI["Raspberry Pi 4<br/>usb0 192.168.7.1"]
    BBB["BeagleBone Black<br/>usb0 192.168.7.2"]
    PWR["5V DC 어댑터"]

    PC -->|"Wi-Fi 공유기 · SSH"| RPI
    RPI -->|"USB 케이블 · SSH"| BBB
    PWR ==>|"전원"| BBB
```

<img src="docs/images/bbb-rpi-connection.jpg" width="640" alt="비글본 블랙과 라즈베리파이 4 를 USB 케이블로 연결한 모습">

*왼쪽 아래가 비글본 블랙, 오른쪽 위 검은 케이스가 라즈베리파이 4 입니다.*

**이 프로젝트의 대상은 비글본이고, 라즈베리파이는 접속 경유지입니다.** 윈도우 PC 에 비글본을 직접 꽂으면 네트워크 장치로 인식되지 않아, 리눅스인 라즈베리파이를 거쳐 접속합니다. USB 케이블은 통신용이고 전원은 어댑터가 따로 공급합니다.

---

## 개발 환경

| 항목 | 값 |
| --- | --- |
| 타깃 보드 | BeagleBone Black (TI AM335x ES2.1) |
| 메모리 / 저장장치 | 512MB / eMMC 4GB |
| 부트로더 | U-Boot SPL · U-Boot `2015.07` |
| 커널 | `4.1.5-ti-r10` (armv7l) |
| 루트 파일시스템 | Debian 8 console (2015-08-17) |
| 접속 | PC → Raspberry Pi 4 → `ssh debian@192.168.7.2` |

---

## 진행 단계

각 단계는 **실제 하드웨어에서 동작을 확인한 것만** 완료로 표기했습니다.

| 단계 | 내용 | 핵심 | 상태 |
| --- | --- | --- | --- |
| [1](docs/01-first-boot.md) | 첫 부팅과 접속 | 전원, USB 네트워크, SSH | 완료 |
| [2](docs/02-boot-chain.md) | 부팅 과정 추적 | SPL, U-Boot, `uEnv.txt` | 완료 |
| [3](docs/03-user-led.md) | USR LED 제어 | LED 서브시스템, `trigger`, `brightness` | 완료 |
| 4 | microSD 로 최신 데비안 부팅 | 부팅 장치 선택 | 예정 |
| 5 | 시리얼 콘솔로 U-Boot 진입 | UART, U-Boot 환경변수 | 예정 |
| 6 | U-Boot 직접 빌드 · 수정 | 크로스 컴파일, MLO | 예정 |
| 7 | TFTP 로 커널 부팅 | 네트워크 부팅 | 예정 |
| 8 | Yocto 이미지와 레이어 작성 | BSP 레이어, 레시피 | 예정 |

---

## 지금까지의 결과

### 1단계 — 보드에 접속

라즈베리파이에 꽂으면 `usb0` 이 생기고, 그 너머의 비글본에 SSH 로 들어갑니다.

<img src="docs/images/xshell-ssh-connect.png" width="640" alt="라즈베리파이에서 usb0 주소를 확인하고 비글본에 SSH 로 접속하는 화면">

### 2단계 — 커널 이전에 무엇이 실행되는지 확인

eMMC 앞부분을 직접 읽어 SPL 과 U-Boot 을 찾고, `uEnv.txt` 의 값이 커널 명령줄까지 이어지는 것을 확인했습니다.

```mermaid
flowchart LR
    ROM["ROM<br/>칩 내부"] --> SPL["SPL 2015.07<br/>DDR 초기화"]
    SPL --> UB["U-Boot 2015.07<br/>uEnv.txt 읽기"]
    UB --> K["커널<br/>4.1.5-ti-r10"]
    K --> D["Debian 8"]
```

### 3단계 — 명령으로 보드의 LED 제어

`/sys/class/leds` 의 파일에 값을 써서 USR LED 4개를 동시에 켜고 껐습니다.

<img src="docs/images/bbb-usr-led-on.jpg" width="360" alt="USR LED 4개가 모두 켜진 비글본 블랙">

*이더넷 단자 오른쪽에 나란히 켜진 4개가 USR LED 입니다. DC 잭 옆에 따로 켜진 하나는 전원 LED 입니다.*

---

## 배운 것

**부트로더가 둘인 이유는 메모리 때문이다.**
전원 직후에는 DDR 을 쓸 수 없습니다. 칩 내부의 작은 SRAM 에 들어가는 SPL 이 먼저 DDR 을 초기화하고, 그다음 크기가 큰 U-Boot 본체를 DDR 에 올립니다.

**커널, DTB, 모듈은 한 세트다.**
이 보드의 `/boot` 에는 커널이 두 버전 있지만 모듈은 한 버전만 있습니다. `uEnv.txt` 의 `uname_r` 만 바꾸면 모듈을 찾지 못하는 구성입니다.

**서브시스템을 따르면 보드가 달라도 사용법이 같다.**
RPI_Linux 에서 직접 만든 LED 드라이버와 비글본의 LED 는 칩도 드라이버도 다르지만, 둘 다 `trigger` 와 `brightness` 로 제어합니다.

---

## 실패와 해결

원인을 좁혀간 과정은 [TROUBLESHOOTING.md](TROUBLESHOOTING.md) 에 정리했습니다.

- **USB 로 켜면 LED 가 켜졌다가 바로 꺼짐** — 5V 어댑터로 바꿔 해결했습니다. 보드 불량이 아니라 USB 쪽 전원 문제였습니다.
- **윈도우에서 접속되지 않음** — 윈도우가 USB 네트워크 장치에 시리얼 드라이버를 붙이고 있었습니다. 라즈베리파이를 경유해 우회했습니다.

---

## 저장소 구성

```
.
├── docs/                    # 단계별 상세 기록
│   └── images/              # 실물 사진과 터미널 화면
├── TROUBLESHOOTING.md       # 실패와 해결 기록
└── CHANGELOG.md
```

---

## 다음 계획

- [ ] microSD 로 최신 데비안을 부팅하고 기존 eMMC 환경과 비교
- [ ] 시리얼 콘솔을 연결해 SPL → U-Boot 전환 로그 확인
- [ ] U-Boot 을 직접 빌드해 교체
