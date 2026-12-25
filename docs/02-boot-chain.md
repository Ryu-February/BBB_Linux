# 2. 부팅 과정 추적

**목표**: 라즈베리파이에서는 비공개라 볼 수 없었던 커널 이전 구간을 실제 보드에서 찾는다.

## 부팅 순서와 저장 위치

```mermaid
flowchart LR
    ROM["ROM"] --> SPL["SPL<br/>DDR 초기화"]
    SPL --> UB["U-Boot<br/>uEnv.txt 읽기"]
    UB --> K["커널 + DTB + initrd"]
    K --> D["Debian 8"]

    CHIP[("AM335x 칩 내부")] -.-> ROM
    RAW[("eMMC 앞부분<br/>파일시스템 바깥")] -.-> SPL
    RAW -.-> UB
    BOOT[("eMMC 파티션<br/>/boot")] -.-> K
    ROOT[("eMMC 파티션<br/>/")] -.-> D
```

실선은 실행 순서, 점선은 각 단계가 저장된 곳입니다.

## 라즈베리파이와 비교

| 단계 | Raspberry Pi 4 | BeagleBone Black |
| --- | --- | --- |
| 1 | 칩 내부 ROM | 칩 내부 ROM |
| 2 | 비공개 부트로더 | SPL (MLO) — DDR 초기화 |
| 3 | 비공개 펌웨어, `config.txt` | U-Boot, `uEnv.txt` |
| 4 | 커널 | 커널 |

## eMMC 에서 부트로더 찾기

파일시스템의 `/boot/uboot` 은 비어 있습니다. eMMC 앞부분(128KB 지점부터 1MB)을 직접 읽어서 찾았습니다. **읽기만 하는 명령입니다.**

```bash
sudo dd if=/dev/mmcblk0 bs=128k skip=1 count=8 2>/dev/null \
  | LC_ALL=C grep -a -o 'U-Boot [ -~]*' | sort -u
```

```
U-Boot 2015.07-00001-g55c3f20 (Aug 11 2015 - 15:30:54 -0500)
U-Boot SPL 2015.07-00001-g55c3f20 (Aug 11 2015 - 15:30:54)
```

부트로더가 둘인 이유는 전원 직후에 DDR 을 쓸 수 없기 때문입니다. 칩 내부의 작은 SRAM 에 들어가는 SPL 이 먼저 DDR 을 초기화하고, 그다음 U-Boot 본체를 DDR 에 올립니다.

`LC_ALL=C` 가 없으면 `U-Boot ` 까지만 나왔습니다. 로케일에 따라 `[ -~]` 의 범위가 달라지는 것으로 보입니다.

## uEnv.txt

주석을 빼면 세 줄입니다.

```
uname_r=4.1.5-ti-r10
cmdline=coherent_pool=1M quiet
uuid=2149f158-fd4b-4367-bb70-984ae9300126
```

이 값이 실제 커널 명령줄에 그대로 나타납니다.

```
$ cat /proc/cmdline
console=ttyO0,115200n8 root=UUID=2149f158-fd4b-4367-bb70-984ae9300126 ro rootfstype=ext4 rootwait fixrtc coherent_pool=1M quiet
```

`uname_r` 은 `/boot` 에 있는 파일들의 이름과 이어집니다.

```
/boot/vmlinuz-4.1.5-ti-r10
/boot/initrd.img-4.1.5-ti-r10
/boot/dtbs/4.1.5-ti-r10/
/lib/modules/4.1.5-ti-r10/
```

## 커널 · DTB · 모듈은 한 세트

`/boot` 에는 `4.1.5-armv7-x2` 커널과 DTB 도 있지만, `/lib/modules` 에는 `4.1.5-ti-r10` 만 있습니다. `uname_r` 만 바꾸면 커널이 뜨더라도 모듈을 찾지 못합니다. 실제로 바꿔서 부팅해 보지는 않았습니다.

## 아직 확인하지 못한 것

- [ ] SPL 과 U-Boot 이 놓인 정확한 오프셋, 첫 파티션의 시작 위치
- [ ] 시리얼 콘솔에서 본 SPL → U-Boot 전환 로그
- [ ] U-Boot 환경변수가 `uEnv.txt` 를 읽는 스크립트

---

[← 1. 첫 부팅](01-first-boot.md) · [목차](../README.md) · [3. USR LED →](03-user-led.md)
