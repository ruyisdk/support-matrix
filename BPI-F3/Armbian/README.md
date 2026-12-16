---
sys: armbian
sys_ver: 26.11.3
sys_var: xfce

status: good
last_update: 2026-12-16
---

# Armbian Xfce Test Report for Banana Pi BPI-F3

## Test Environment

### System Information

- System Version: Armbian 26.11.3 (Ubuntu 24.04 Noble, Xfce, current kernel 6.18.65)
- Download Links: https://dl.armbian.com/bananapif3/archive/Armbian_26.11.3_Bananapif3_noble_current_6.18.65_xfce_desktop.img.xz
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

The following commands are for a Linux host. Download the image and unmount the microSD card partitions. Replace `/dev/sdX` with the device for the entire card.

```bash
xz -kd Armbian_26.11.3_Bananapif3_noble_current_6.18.65_xfce_desktop.img.xz
sudo dd if=Armbian_26.11.3_Bananapif3_noble_current_6.18.65_xfce_desktop.img of=/dev/sdX bs=4M status=progress conv=fsync
```

### Logging into the System

Connect to the serial port at 115200 baud, 8N1, with no flow control.

On first boot, press Enter at the serial console prompt to keep the default `N` and continue setup on the HDMI display. In this test, we connected to the network and created a local user in the graphical wizard.

When the `bananapif3 login:` prompt appears on the serial console, sign in with that account.

During this test, the monitor reported no signal at the LightDM login screen. HDMI-1 was set to 1920×1080 at 120.04 Hz. Switching to 60 Hz from the serial console restored the display for the current session.

```bash
sudo env DISPLAY=:0 XAUTHORITY=/run/lightdm/root/:0 xrandr --output HDMI-1 --mode 1920x1080 --rate 60
```

## Expected Results

The system should boot up normally and allow login through the onboard serial port.

## Actual Results

The system booted normally and serial login succeeded. The Xfce desktop worked over HDMI at 60 Hz.

### Boot Log

Screen recording:

[![asciicast](https://asciinema.org/a/FglsSOr7FtBdotsm.svg)](https://asciinema.org/a/FglsSOr7FtBdotsm)

```log
    _             _    _
   /_\  _ _ _ __ | |__(_)__ _ _ _
  / _ \| '_| '  \| '_ \ / _` | ' \
 /_/ \_\_| |_|_|_|_.__/_\__,_|_||_|

 v26.11.3 for BananaPi BPI-F3 running Armbian Linux 6.18.65-current-spacemit

 Packages:     Ubuntu stable (noble)

bpif3@bananapif3:~$ uname -a
Linux bananapif3 6.18.65-current-spacemit #1 SMP PREEMPT_DYNAMIC Mon Nov 23 15:07:19 UTC 2026 riscv64 riscv64 riscv64 GNU/Linux

bpif3@bananapif3:~$ cat /etc/os-release
PRETTY_NAME="Armbian 26.11.3 noble"
NAME="Ubuntu"
VERSION_ID="24.04"
VERSION="24.04 LTS (Noble Numbat)"
VERSION_CODENAME=noble
ID=ubuntu
ID_LIKE=debian
HOME_URL="https://www.armbian.com"
SUPPORT_URL="https://forum.armbian.com"
BUG_REPORT_URL="https://www.armbian.com/bugs"
PRIVACY_POLICY_URL="https://www.armbian.com"
UBUNTU_CODENAME=noble
LOGO="armbian-logo"
ARMBIAN_PRETTY_NAME="Armbian 26.11.3 noble"

bpif3@bananapif3:~$ cat /proc/cpuinfo
processor	: 0
hart		: 0
model name	: Spacemit(R) X60
isa		: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zaamo_zalrsc_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt
mmu		: sv39
uarch		: spacemit,x60
mvendorid	: 0x710
marchid		: 0x8000000058000001
mimpid		: 0x1000000049772200
hart isa	: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zaamo_zalrsc_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt

processor	: 1
hart		: 1
model name	: Spacemit(R) X60
isa		: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zaamo_zalrsc_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt
mmu		: sv39
uarch		: spacemit,x60
mvendorid	: 0x710
marchid		: 0x8000000058000001
mimpid		: 0x1000000049772200
hart isa	: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zaamo_zalrsc_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt

processor	: 2
hart		: 2
model name	: Spacemit(R) X60
isa		: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zaamo_zalrsc_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt
mmu		: sv39
uarch		: spacemit,x60
mvendorid	: 0x710
marchid		: 0x8000000058000001
mimpid		: 0x1000000049772200
hart isa	: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zaamo_zalrsc_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt

processor	: 3
hart		: 3
model name	: Spacemit(R) X60
isa		: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zaamo_zalrsc_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt
mmu		: sv39
uarch		: spacemit,x60
mvendorid	: 0x710
marchid		: 0x8000000058000001
mimpid		: 0x1000000049772200
hart isa	: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zaamo_zalrsc_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt

processor	: 4
hart		: 4
model name	: Spacemit(R) X60
isa		: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zaamo_zalrsc_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt
mmu		: sv39
uarch		: spacemit,x60
mvendorid	: 0x710
marchid		: 0x8000000058000001
mimpid		: 0x1000000049772200
hart isa	: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zaamo_zalrsc_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt

processor	: 5
hart		: 5
model name	: Spacemit(R) X60
isa		: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zaamo_zalrsc_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt
mmu		: sv39
uarch		: spacemit,x60
mvendorid	: 0x710
marchid		: 0x8000000058000001
mimpid		: 0x1000000049772200
hart isa	: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zaamo_zalrsc_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt

processor	: 6
hart		: 6
model name	: Spacemit(R) X60
isa		: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zaamo_zalrsc_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt
mmu		: sv39
uarch		: spacemit,x60
mvendorid	: 0x710
marchid		: 0x8000000058000001
mimpid		: 0x1000000049772200
hart isa	: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zaamo_zalrsc_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt

processor	: 7
hart		: 7
model name	: Spacemit(R) X60
isa		: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zaamo_zalrsc_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt
mmu		: sv39
uarch		: spacemit,x60
mvendorid	: 0x710
marchid		: 0x8000000058000001
mimpid		: 0x1000000049772200
hart isa	: rv64imafdcv_zicbom_zicboz_zicntr_zicond_zicsr_zifencei_zihintpause_zihpm_zaamo_zalrsc_zfh_zfhmin_zca_zcd_zba_zbb_zbc_zbs_zkt_zve32f_zve32x_zve64d_zve64f_zve64x_zvfh_zvfhmin_zvkt_sscofpmf_sstc_svinval_svnapot_svpbmt

bpif3@bananapif3:~$ free -h
               total        used        free      shared  buff/cache   available
Mem:           3.7Gi       503Mi       2.7Gi       6.3Mi       610Mi       3.2Gi
Swap:          1.9Gi          0B       1.9Gi

bpif3@bananapif3:~$ lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,RM
NAME          SIZE TYPE FSTYPE MOUNTPOINTS  RM
mmcblk2      14.6G disk                      0
mmcblk2boot0    4M disk                      0
mmcblk2boot1    4M disk                      0
mmcblk0      29.7G disk                      0
└─mmcblk0p1  29.4G part ext4   /var/log.hdd  0
                               /
zram0         1.9G disk        [SWAP]        0
zram1          50M disk        /var/log      0
zram2           0B disk                      0

bpif3@bananapif3:~$ findmnt -no SOURCE,FSTYPE,OPTIONS /
/dev/mmcblk0p1 ext4   rw,relatime,errors=remount-ro,commit=15

bpif3@bananapif3:~$ cat /sys/block/mmcblk0/device/type
SD

bpif3@bananapif3:~$ systemctl --failed --no-pager
  UNIT LOAD ACTIVE SUB DESCRIPTION

0 loaded units listed.

bpif3@bananapif3:~$ systemctl is-system-running
running
```

![Desktop](./desktop.png)

## Test Criteria

Successful: The actual result matches the expected result.

Failed: The actual result does not match the expected result.

## Test Conclusion

Test successful.
