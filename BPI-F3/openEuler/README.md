---
sys: openeuler
sys_ver: 25.09
sys_var: null

status: good
last_update: 2026-11-30
---

# openEuler/oERV Banana Pi BPI-F3 Test Report

## Test Environment

### System Information

- System version: openEuler 25.09 (20260110 build, base with Xfce 4.18 installed)
- Download Link: https://mirror.iscas.ac.cn/openeuler-sig-riscv/openEuler-RISC-V/BSP/spacemit-k1/system-image/20260110-01/openEuler-25.09-base-SpacemiT-K1-sdmmc.img.zst
- Reference Installation Document: https://docs.banana-pi.org/en/BPI-F3/GettingStarted_BPI-F3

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
zstd -dk openEuler-25.09-base-SpacemiT-K1-sdmmc.img.zst
sudo dd if=openEuler-25.09-base-SpacemiT-K1-sdmmc.img of=/dev/sdX bs=4M status=progress conv=fsync
```

### Logging into the System

Logging into the system via the serial port.

Default username: `root`
Default password: `openEuler12#$`

### Installing Xfce

Connect an Ethernet cable. After logging in as root, switch to the official package mirror, install Xfce, and enable graphical login at 1920×1080, 60 Hz.

```bash
sed -i 's#https://mirror.isrc.ac.cn/openeuler/#https://repo.openeuler.org/#g' /etc/yum.repos.d/openEuler.repo
dnf --disablerepo=debuginfo,source,bsp-common,bsp-spacemit-k1 -y install \
  xfce4-session xfce4-panel xfce4-settings xfdesktop xfwm4 xfce4-terminal \
  Thunar lightdm lightdm-gtk xorg-x11-server-Xorg xorg-x11-drv-libinput \
  xorg-x11-xinit dejavu-fonts xfce4-screenshooter xrandr
printf '[Seat:*]\nuser-session=xfce\ngreeter-show-manual-login=true\ndisplay-setup-script=/usr/bin/xrandr --output HDMI-1 --mode 1920x1080 --rate 60\n' > /etc/lightdm/lightdm.conf.d/50-xfce.conf
systemctl set-default graphical.target
systemctl enable --now lightdm
```

## Expected Results

The system should boot up normally and allow login through the onboard serial port and/or HDMI.

## Actual Results

The system boots from the SD card and allows login via the serial console. The Xfce desktop works after installation. Software reboot enters download mode; a power cycle restores normal boot.

### Boot Log

Screen recording:

[![asciicast](https://asciinema.org/a/PMqmBfmPwotZdTLt.svg)](https://asciinema.org/a/PMqmBfmPwotZdTLt)

```log
Welcome to 6.6.63-2.2.7.pkg2.oemulti

[root@openeuler-riscv64 ~]# uname -a

Linux openeuler-riscv64 6.6.63-2.2.7.pkg2.oemulti #2.2.7.pkg2.oemulti SMP PREEMPT Sun Dec 14 18:14:05 UTC 2025 riscv64 riscv64 riscv64 GNU/Linux
[root@openeuler-riscv64 ~]# cat /proc/cpuinfo

processor	: 0
hart		: 0
model name	: Spacemit(R) X60
isa		: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt_ime
mmu		: sv39
uarch		: spacemit,x60
mvendorid	: 0x710
marchid		: 0x8000000058000001
mimpid		: 0x1000000049772200

processor	: 1
hart		: 1
model name	: Spacemit(R) X60
isa		: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt_ime
mmu		: sv39
uarch		: spacemit,x60
mvendorid	: 0x710
marchid		: 0x8000000058000001
mimpid		: 0x1000000049772200

processor	: 2
hart		: 2
model name	: Spacemit(R) X60
isa		: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt_ime
mmu		: sv39
uarch		: spacemit,x60
mvendorid	: 0x710
marchid		: 0x8000000058000001
mimpid		: 0x1000000049772200

processor	: 3
hart		: 3
model name	: Spacemit(R) X60
isa		: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt_ime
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
```

![Desktop](./desktop.png)

## Test Criteria

Successful: The actual result matches the expected result.

Failed: The actual result does not match the expected result.

## Test Conclusion

Test successful.
