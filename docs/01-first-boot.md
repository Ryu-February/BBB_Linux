# 1. 첫 부팅과 접속

**목표**: 보드에 전원을 넣고, PC 에서 비글본의 셸까지 들어간다.

## 하드웨어 연결

```mermaid
flowchart LR
    subgraph HOST["접속하는 쪽"]
        PC["PC (Windows)<br/>Xshell"]
        RPI["Raspberry Pi 4<br/>wlan0 · usb0 192.168.7.1"]
    end
    subgraph BOARD["BeagleBone Black"]
        USB["USB mini-B<br/>usb0 192.168.7.2"]
        DC["DC 잭"]
    end
    PWR["5V DC 어댑터"]

    PC -->|"Wi-Fi 공유기"| RPI
    RPI -->|"USB 케이블 (통신)"| USB
    PWR ==>|"전원"| DC
```

![비글본과 라즈베리파이를 USB 로 연결한 모습](images/bbb-rpi-connection.jpg)

*왼쪽 아래가 비글본 블랙, 오른쪽 위 검은 케이스가 라즈베리파이 4. 둘 사이의 검은 선이 USB 케이블입니다.*

| 연결 | 케이블 | 역할 |
| --- | --- | --- |
| 어댑터 → 비글본 DC 잭 | 5V DC, 5.5 x 2.1mm, 가운데 + | 전원 |
| 라즈베리파이 USB → 비글본 USB mini-B | USB A to mini-B | 통신 |

### 라즈베리파이를 거치는 이유

비글본은 USB 로 연결하면 네트워크 장치처럼 동작합니다. 윈도우는 이것을 시리얼 포트로 잘못 인식해 접속할 수 없었지만, 리눅스인 라즈베리파이는 바로 인식했습니다. 그래서 PC → 라즈베리파이 → 비글본 순서로 접속합니다. 자세한 과정은 [TROUBLESHOOTING.md](../TROUBLESHOOTING.md) 에 있습니다.

## 접속 과정

**1) 라즈베리파이에서 `usb0` 확인**

```bash
ip -br addr
```

`usb0` 은 비글본을 꽂으면 생깁니다. 케이블 양쪽 끝에 주소가 하나씩 있습니다.

| 주소 | 장치 |
| --- | --- |
| `192.168.7.1` | 라즈베리파이 쪽 `usb0` |
| `192.168.7.2` | 비글본 |

**2) 비글본에 접속**

```bash
ssh debian@192.168.7.2
```

![usb0 주소를 확인하고 비글본에 SSH 로 접속하는 화면](images/xshell-ssh-connect.png)

*처음 접속할 때는 호스트 키를 등록할지 묻습니다. `y` 가 아니라 `yes` 를 모두 입력해야 합니다. IPv6 주소는 가렸습니다.*

## 결과

프롬프트가 `debian@arm` 으로 바뀌면 비글본 안입니다.

```
$ uname -a
Linux arm 4.1.5-ti-r10 #1 SMP PREEMPT Thu Aug 13 20:24:29 UTC 2015 armv7l GNU/Linux

$ cat /proc/device-tree/model
TI AM335x BeagleBone Black

$ lsblk
mmcblk0      179:0    0  3.7G  0 disk
└─mmcblk0p1  179:1    0  3.7G  0 part /
```

---

[목차](../README.md) · [2. 부팅 과정 →](02-boot-chain.md)
