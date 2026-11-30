---
sys: openkylin
sys_ver: 2.0-SP2
sys_var: null

status: good
last_update: 2026-11-30
---

# openKylin v2.0 SP2 Banana Pi BPI-F3 Test Report

## Test Environment

### System Information

- System Version: openKylin 2.0-SP2
- Download Link: https://releases.openkylin.top/2.0-SP2/openKylin-Embedded-V2.0-SP2-Release-spacemit-k1-riscv64.img.xz
- Reference Installation Document: https://www.bit-brick.com/2025/08/29/installing-openkylin-on-k1/

### Hardware Information

- Banana Pi BPI-F3 (4 GB RAM)
- Power Adapter
- A 32 GB microSD Card
- A USB to UART Debugger
- An HDMI Monitor
- An HDMI Cable

## Installation Steps

### Flashing the Image (SD Card)

Download and extract the image, unmount the SD card partitions, then flash it. Replace `/dev/sdX` with the SD card device.

```bash
xz -kd openKylin-Embedded-V2.0-SP2-Release-spacemit-k1-riscv64.img.xz
sudo dd if=openKylin-Embedded-V2.0-SP2-Release-spacemit-k1-riscv64.img of=/dev/sdX bs=4M status=progress conv=fsync
```

### Logging into the System

Logging into the system via the serial port.

Default Username: `openkylin`
Default Password: `openkylin`

## Expected Results

The system should boot normally and allow login via the onboard serial port.

## Actual Results

The system booted successfully. Serial login and the HDMI desktop worked.

### Boot Log

Screen recording:

[![asciicast](https://asciinema.org/a/Bf6rhhvd7zWOB3vP.svg)](https://asciinema.org/a/Bf6rhhvd7zWOB3vP)

```log
Welcome to openKylin 2.0 SP2 (GNU/Linux 6.6.63 riscv64)

 * Support:        https://openkylin.top
You do not have any new mail.
openkylin@openkylin:~$ uname -a
Linux openkylin 6.6.63 #2.2~rc3.2 SMP PREEMPT Thu Apr  3 06:53:27 UTC 2025 riscv64 riscv64 riscv64 GNU/Linux
openkylin@openkylin:~$ cat /proc/cpuinfo
processor	: 0
hart		: 0
model name	: Spacemit(R) X60
isa		: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt
mmu		: sv39
uarch		: spacemit,x60
mvendorid	: 0x710
marchid		: 0x8000000058000001
mimpid		: 0x1000000049772200

processor	: 1
hart		: 1
model name	: Spacemit(R) X60
isa		: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt
mmu		: sv39
uarch		: spacemit,x60
mvendorid	: 0x710
marchid		: 0x8000000058000001
mimpid		: 0x1000000049772200

processor	: 2
hart		: 2
model name	: Spacemit(R) X60
isa		: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt
mmu		: sv39
uarch		: spacemit,x60
mvendorid	: 0x710
marchid		: 0x8000000058000001
mimpid		: 0x1000000049772200

processor	: 3
hart		: 3
model name	: Spacemit(R) X60
isa		: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt
mmu		: sv39
uarch		: spacemit,x60
mvendorid	: 0x710
marchid		: 0x8000000058000001
mimpid		: 0x1000000049772200

processor	: 4
hart		: 4
model name	: Spacemit(R) X60
isa		: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt
mmu		: sv39
uarch		: spacemit,x60
mvendorid	: 0x710
marchid		: 0x8000000058000001
mimpid		: 0x1000000049772200

processor	: 5
hart		: 5
model name	: Spacemit(R) X60
isa		: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt
mmu		: sv39
uarch		: spacemit,x60
mvendorid	: 0x710
marchid		: 0x8000000058000001
mimpid		: 0x1000000049772200

processor	: 6
hart		: 6
model name	: Spacemit(R) X60
isa		: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt
mmu		: sv39
uarch		: spacemit,x60
mvendorid	: 0x710
marchid		: 0x8000000058000001
mimpid		: 0x1000000049772200

processor	: 7
hart		: 7
model name	: Spacemit(R) X60
isa		: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt
mmu		: sv39
uarch		: spacemit,x60
mvendorid	: 0x710
marchid		: 0x8000000058000001
mimpid		: 0x1000000049772200

openkylin@openkylin:~$
```

![Desktop](./desktop.png)

## Test Criteria

Successful: The actual result matches the expected result.

Failed: The actual result does not match the expected result.

## Test Conclusion

Test successful.
