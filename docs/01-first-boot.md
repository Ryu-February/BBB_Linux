# 1. 첫 부팅과 접속

## 연결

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
