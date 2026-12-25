# 1. 첫 부팅과 접속

## 연결 구성

```mermaid
flowchart LR
    PC["PC (Windows)<br/>Xshell"]
    RPI["Raspberry Pi 4<br/>usb0: 192.168.7.1"]
    BBB["BeagleBone Black<br/>192.168.7.2"]
    PWR["5V DC 어댑터"]

    PC -->|"SSH (집 네트워크)"| RPI
    RPI -->|"USB 케이블로 SSH"| BBB
    PWR -->|"전원"| BBB
    PC -.->|"USB 직접 연결은 실패"| BBB
```

### 라즈베리파이는 왜 있나

**PC 와 비글본 사이의 경유지입니다.** 비글본은 USB 로 연결하면 네트워크 장치처럼 동작하는데, 윈도우는 이것을 시리얼 포트로 잘못 인식해 접속할 수 없었습니다. 리눅스인 라즈베리파이는 바로 인식하므로, PC 에서 라즈베리파이에 먼저 접속한 뒤 거기서 비글본으로 들어갑니다.

이 USB 케이블은 **통신용**이고, 비글본의 전원은 5V 어댑터가 따로 공급합니다.

![비글본과 라즈베리파이를 USB 로 연결한 모습](images/bbb-rpi-connection.jpg)

*왼쪽 아래가 비글본 블랙, 오른쪽 위 검은 케이스가 라즈베리파이 4. 둘 사이의 검은 선이 USB 케이블입니다.*

### 케이블

- 전원: 5V DC 어댑터 (5.5 x 2.1mm, 가운데 +)
- 통신: 보드의 USB mini-B → Raspberry Pi 4 의 USB 포트

PC 의 USB 전원만으로는 LED 가 켜졌다가 바로 꺼졌고, 윈도우는 보드를 네트워크 장치로 인식하지 못했습니다. 과정은 [TROUBLESHOOTING.md](../TROUBLESHOOTING.md) 에 있습니다.

## 접속

라즈베리파이에 꽂으면 `usb0` 이 생기고 주소가 붙습니다.

```
root@pi:/ # ip -br addr
usb0             UNKNOWN        192.168.7.1/30
```

```bash
ssh debian@192.168.7.2
```

## 보드 확인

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
