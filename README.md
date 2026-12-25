# BeagleBone Black Linux Practice

비글본 블랙으로 **부트로더부터 커널, 루트 파일시스템까지** 임베디드 리눅스의 부팅 과정을 공부하는 개인 학습 기록입니다.

[RPI_Linux](https://github.com/Ryu-February/RPI_Linux) 에서 디바이스 드라이버를 다뤘지만, 라즈베리파이는 부트로더가 비공개 바이너리라 커널 이전 구간을 볼 수 없었습니다. 비글본 블랙은 SPL 과 U-Boot 의 소스가 공개되어 있어 그 구간을 이어서 공부합니다.

> 실무가 아닌 학습 목적의 개인 프로젝트입니다. 실제 보드에서 확인한 것과 아직 확인하지 못한 것을 구분해서 적습니다.

---

## 환경

| 항목 | 값 |
| --- | --- |
| 보드 | BeagleBone Black (TI AM335x ES2.1) |
| 메모리 / 저장장치 | 512MB / eMMC 4GB |
| 기본 이미지 | Debian 8 console (2015-08-17) |
| 커널 | `4.1.5-ti-r10` |
| 부트로더 | U-Boot SPL / U-Boot `2015.07` |
| 접속 | Raspberry Pi 4 → USB 네트워크 → `ssh debian@192.168.7.2` |

---

## 진행 단계

| 단계 | 내용 | 상태 |
| --- | --- | --- |
| [1](docs/01-first-boot.md) | 전원 · USB 네트워크 · 첫 접속 | 완료 |
| [2](docs/02-boot-chain.md) | 부팅 과정 추적 (SPL → U-Boot → 커널) | 완료 |
| [3](docs/03-user-led.md) | sysfs 로 USR LED 제어 | 완료 |
| 4 | microSD 로 최신 데비안 부팅 | 예정 |
| 5 | 시리얼 콘솔로 U-Boot 진입 | 예정 |
| 6 | U-Boot 직접 빌드 · 수정 | 예정 |
| 7 | TFTP 로 커널 부팅 | 예정 |
| 8 | Yocto 이미지와 레이어 작성 | 예정 |

막혔던 문제는 [TROUBLESHOOTING.md](TROUBLESHOOTING.md) 에 정리합니다.
