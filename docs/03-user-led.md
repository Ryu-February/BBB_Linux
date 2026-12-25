# 3. sysfs 로 USR LED 제어

보드에 붙어 있는 USR LED 4개를 커널의 LED 서브시스템으로 제어했습니다.

```
$ ls /sys/class/leds
beaglebone:green:usr0  beaglebone:green:usr1  beaglebone:green:usr2  beaglebone:green:usr3
```

## 트리거

```
$ cat /sys/class/leds/beaglebone:green:usr0/trigger
none nand-disk usb-gadget usb-host mmc0 mmc1 timer oneshot [heartbeat] backlight gpio cpu0 default-on
```

대괄호가 현재 설정입니다. 직접 켜고 끄려면 먼저 `none` 으로 바꿉니다.

```bash
echo none      | sudo tee /sys/class/leds/beaglebone:green:usr0/trigger
echo 1         | sudo tee /sys/class/leds/beaglebone:green:usr0/brightness
echo 0         | sudo tee /sys/class/leds/beaglebone:green:usr0/brightness
echo heartbeat | sudo tee /sys/class/leds/beaglebone:green:usr0/trigger
```

4개를 동시에 2초 간격으로 켜고 꺼서 실제 동작을 눈으로 확인했습니다.

## 이름은 green, 실제 색은 파란색

이름은 커널이 색을 감지한 것이 아니라 `장치:색:기능` 관례로 붙인 문자열입니다.

## RPI_Linux 의 LED 드라이버와 비교

[RPI_Linux 6단계](https://github.com/Ryu-February/RPI_Linux/blob/main/docs/06-led-subsystem.md)에서는 드라이버를 만들어 `/sys/class/leds/chan:led` 로 등록했습니다. 보드와 드라이버가 달라도 `trigger` 와 `brightness` 를 쓰는 방법은 같습니다.

---

[← 2. 부팅 과정](02-boot-chain.md) · [목차](../README.md)
