# 3. sysfs 로 USR LED 제어

**목표**: 배선을 추가하지 않고, 보드에 붙어 있는 USR LED 4개를 명령만으로 켜고 끈다.

## 하드웨어와 제어 경로

```mermaid
flowchart LR
    subgraph SW["소프트웨어"]
        SH["셸<br/>echo 1"] --> SYS["/sys/class/leds/<br/>.../brightness"]
        SYS --> SUB["LED 서브시스템"]
        SUB --> DRV["LED 드라이버"]
    end
    subgraph HW["BeagleBone Black"]
        GPIO["AM335x GPIO"] --> LED["USR0 ~ USR3<br/>파란색 LED 4개"]
    end
    DRV --> GPIO
```

LED 는 이더넷 단자 옆에 나란히 있고, 이미 보드 안에서 GPIO 에 연결되어 있습니다.

## LED 확인

```
$ ls /sys/class/leds
beaglebone:green:usr0  beaglebone:green:usr1  beaglebone:green:usr2  beaglebone:green:usr3
```

## 하나만 켜고 끄기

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

## 4개를 동시에 깜빡이기

하나만 바꿨을 때는 변화를 알아보지 못해서, 4개를 2초 간격으로 5번 켜고 끈 뒤 원래 트리거로 되돌렸습니다.

```bash
sudo sh -c '
cd /sys/class/leds
for n in 0 1 2 3; do
  d=beaglebone:green:usr$n
  eval "t$n=$(grep -o "\[.*\]" $d/trigger | tr -d "[]")"
  echo none > $d/trigger
done
for i in 1 2 3 4 5; do
  echo ON;  for n in 0 1 2 3; do echo 1 > beaglebone:green:usr$n/brightness; done; sleep 2
  echo OFF; for n in 0 1 2 3; do echo 0 > beaglebone:green:usr$n/brightness; done; sleep 2
done
for n in 0 1 2 3; do eval "echo \$t$n" > beaglebone:green:usr$n/trigger; done
'
```

![Xshell 에서 점멸 스크립트를 실행한 화면](images/xshell-usr-led.png)

## 결과

화면에 `ON` 이 나올 때 4개가 함께 켜지고, `OFF` 에서 함께 꺼지는 것을 눈으로 확인했습니다.

![USR LED 4개가 모두 켜진 비글본 블랙](images/bbb-usr-led-on.jpg)

*이더넷 단자 오른쪽에 나란히 켜진 4개가 USR LED 입니다. 왼쪽 DC 잭 옆에 따로 켜진 하나는 전원 LED 라 명령으로 바뀌지 않습니다.*

## 이름은 green, 실제 색은 파란색

이름은 커널이 색을 감지한 것이 아니라 `장치:색:기능` 관례로 붙인 문자열입니다.

## RPI_Linux 의 LED 드라이버와 비교

[RPI_Linux 6단계](https://github.com/Ryu-February/RPI_Linux/blob/main/docs/06-led-subsystem.md)에서는 드라이버를 만들어 `/sys/class/leds/chan:led` 로 등록했습니다. 보드와 드라이버가 달라도 `trigger` 와 `brightness` 를 쓰는 방법은 같습니다.

---

[← 2. 부팅 과정](02-boot-chain.md) · [목차](../README.md)
