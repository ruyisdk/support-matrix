---
sys: fedora
sys_ver: "42"
sys_var: minimal
provider: Fedora-V Force
status: basic
last_update: 2026-12-16
---

# Fedora Banana Pi BPI-F3 Test Report

## Test Environment

### System Information

- System Version: Fedora 42 Minimal (Fedora-V Force)
- Download Links: https://images.fedoravforce.org/Banana%20Pi%20BPI-F3
- Reference Installation Document: https://docs.banana-pi.org/en/BPI-F3/GettingStarted_BPI-F3

### Hardware Information

- Banana Pi BPI-F3 (4 GB RAM)
- Power Adapter
- A 32 GB microSD Card
- A USB to UART Debugger

## Installation Steps

### Flashing the Image (SD Card)

The following commands are for a Linux host. Download the image and unmount the microSD card partitions. Replace `/dev/sdX` with the device for the entire card.

```bash
gzip -dk Fedora-Minimal-42-20250927113555.riscv64.SpacemiT-K1.raw.gz
sudo dd if=Fedora-Minimal-42-20250927113555.riscv64.SpacemiT-K1.raw of=/dev/sdX bs=4M status=progress conv=fsync
```

### Logging into the System

Connect to the serial port at 115200 baud, 8N1, with no flow control.

At the `fedora login:` prompt, log in using the default account.

- Username: `root`
- Password: `riscv`

## Expected Results

The system should boot up normally and allow login through the onboard serial port.

## Actual Results

The system booted from the microSD card, and we logged in through the onboard serial port.

### Boot Log

Screen recording (EFI boot to the login prompt and post-login system checks):

[![asciicast](https://asciinema.org/a/NRXave0xT1OuP6Th.svg)](https://asciinema.org/a/NRXave0xT1OuP6Th)

```log
Welcome to the Fedora-V Force disk image
https://www.fedoravforce.org

Build date: Sat Sep 27 11:58:05 UTC 2025

Kernel 6.6.63+ on an riscv64 (ttyS0)

If DNS isn’t working, try editing ‘/etc/resolv.conf’ or using 'resolvctl'.

For updates and latest information read:
https://images.fedoravforce.org

Fedora RISC-V
-------------
fedora login: [   39.911340] ldo5: disabling

[root@fedora ~]# uname -a
Linux fedora 6.6.63+ #1 SMP PREEMPT Tue Sep 16 16:40:35 CST 2025 riscv64 GNU/Linux
[root@fedora ~]# cat /etc/os-release
NAME="Fedora Linux"
VERSION="42 (Adams)"
RELEASE_TYPE=stable
ID=fedora
VERSION_ID=42
VERSION_CODENAME=""
PLATFORM_ID="platform:f42"
PRETTY_NAME="Fedora Linux 42 (Adams)"
ANSI_COLOR="0;38;2;60;110;180"
LOGO=fedora-logo-icon
CPE_NAME="cpe:/o:fedoraproject:fedora:42"
DEFAULT_HOSTNAME="fedora"
HOME_URL="https://fedoraproject.org/"
DOCUMENTATION_URL="https://docs.fedoraproject.org/en-US/fedora/f42/"
SUPPORT_URL="https://ask.fedoraproject.org/"
BUG_REPORT_URL="https://bugzilla.redhat.com/"
REDHAT_BUGZILLA_PRODUCT="Fedora"
REDHAT_BUGZILLA_PRODUCT_VERSION=42
REDHAT_SUPPORT_PRODUCT="Fedora"
REDHAT_SUPPORT_PRODUCT_VERSION=42
SUPPORT_END=2026-05-13
[root@fedora ~]# cat /proc/cpuinfo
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

[root@fedora ~]# free -h
               total        used        free      shared  buff/cache   available
Mem:           3.8Gi       365Mi       3.3Gi       1.2Mi       238Mi       3.4Gi
Swap:          3.8Gi          0B       3.8Gi
[root@fedora ~]# lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,RM
NAME          SIZE TYPE FSTYPE MOUNTPOINTS RM
mmcblk0      29.7G disk                     0
├─mmcblk0p1   256K part                     0
├─mmcblk0p2    64K part                     0
├─mmcblk0p3   384K part                     0
├─mmcblk0p4     2M part                     0
├─mmcblk0p5   500M part vfat   /boot/efi    0
├─mmcblk0p6     1G part ext4   /boot        0
└─mmcblk0p7    15G part ext4   /            0
mmcblk2      14.6G disk                     0
mmcblk2boot0    4M disk                     0
mmcblk2boot1    4M disk                     0
zram0         3.8G disk swap   [SWAP]       0
[root@fedora ~]# findmnt -no SOURCE,FSTYPE,OPTIONS /
/dev/mmcblk0p7 ext4 rw,relatime
[root@fedora ~]# cat /sys/block/mmcblk0/device/type
SD
[root@fedora ~]# systemctl --failed --no-pager
  UNIT              LOAD   ACTIVE SUB    DESCRIPTION
● firewalld.service loaded failed failed firewalld - dynamic firewall daemon

Legend: LOAD   → Reflects whether the unit definition was properly loaded.
        ACTIVE → The high-level unit activation state, i.e. generalization of SUB.
        SUB    → The low-level unit activation state, values depend on unit type.

1 loaded units listed.
[root@fedora ~]# systemctl is-system-running
degraded
[root@fedora ~]# systemctl show firewalld.service -p Result -p ExecMainStatus
Result=exit-code
ExecMainStatus=0
```

During this boot, `firewalld.service` failed to start and the system reported a `degraded` state. The service log showed that `python-nftables` reported `Could not process rule: No such file or directory`.

## Test Criteria

Successful: The actual result matches the expected result.

Failed: The actual result does not match the expected result.

## Test Conclusion

Test successful.
