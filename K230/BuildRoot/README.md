---
sys: buildroot
sys_ver: "2025.02.1"
sys_var: null

status: basic
last_update: 2026-12-29
---

# Buildroot K230 Test Report

## Test Environment

### Operating System Information

- System Version: Buildroot 2025.02.1
- Kernel Version: Linux 6.6.36
- Download Link: [K230 Linux SDK v1.6 image for CanMV K230](https://download.kendryte.com/k230/release/linux_sdk_images/v1.6/k230_canmv_defconfig/CanMV-K230_V1P0_P1_linux_v1.6_nncase_v2.11.0_c18d3dcc_sdcard.img.gz)
- Reference: [Image Flashing and Serial Port Connection](https://www.kendryte.com/k230_linux/en/v1.6/userguide/how_to_flash.html)

### Hardware Information

- Development Board: Canaan Kendryte K230
- Tested hardware revision: v1.1
- A 32 GB microSD card
- A USB Type-C data cable

## Installation Steps

### Flashing the Image to the microSD Card

Use `dd` to write the decompressed image to the microSD card. Unmount any mounted partitions on the card and replace `/dev/sdX` with the device path for the whole card. Flashing overwrites the data on the card.

```bash
gzip -dk CanMV-K230_V1P0_P1_linux_v1.6_nncase_v2.11.0_c18d3dcc_sdcard.img.gz
sudo dd if=CanMV-K230_V1P0_P1_linux_v1.6_nncase_v2.11.0_c18d3dcc_sdcard.img of=/dev/sdX bs=1M status=progress oflag=sync
```

With the board powered off, insert the microSD card and connect the board's `POWER` port to the computer using the USB data cable.

### Logging into the System

On an Ubuntu host, install `tio`.

```bash
sudo apt install tio
```

Use the first onboard USB serial channel at 115200 baud with 8 data bits, 1 stop bit, no parity, and no flow control. The following example uses `/dev/ttyACM0` as the serial device.

```bash
tio -b 115200 -d 8 -s 1 -p none -f none /dev/ttyACM0
```

If you do not have permission to access the serial port, you can run the command above with `sudo`.

Default Username: `root`
Default Password: None

## Expected Results

The system should boot normally and allow login via the onboard serial port.

## Actual Results

The system booted successfully and login via the onboard serial port was also successful.

### Boot Information

Boot recording

[![asciicast](https://asciinema.org/a/H7bEtOEZrvF5SrHM.svg)](https://asciinema.org/a/H7bEtOEZrvF5SrHM)

Boot log excerpt

```log
#############SDK VERSION######################################
sdk:v1.6-20261217-143628-[REDACTED]-c18d3dcc-nncase2.11.0
CONF:k230_canmv
##############################################################

Welcome to Buildroot
canaan login: [   18.430678] dwc2 91500000.usb: bound driver configfs-gadget.g1

Welcome to Buildroot
canaan login: root


    Welcome to K230, for more information, please visit:
        https://www.kendryte.com/zh/document
        https://www.kendryte.com/answer/
        https://www.kendryte.com/zh/products
        https://github.com/kendryte/k230_linux_sdk/
        https://www.kendryte.com/k230_linux/dev/

[root@canaan ~ ]#uname -a
Linux canaan 6.6.36 #2 SMP Thu Dec 17 14:15:08 CST 2026 riscv64 GNU/Linux
[root@canaan ~ ]#cat /etc/os-release
NAME=Buildroot
VERSION=v1.6
ID=buildroot
VERSION_ID=2025.02.1
PRETTY_NAME="Buildroot 2025.02.1"
[root@canaan ~ ]#cat /proc/cpuinfo
processor	: 0
hart		: 0
isa		: rv64imafdcv_zicbom_zicboz_zicntr_zicsr_zifencei_zihpm_zba_zbb_zbs_svpbmt
mmu		: sv39
uarch		: thead,c908
mvendorid	: 0x5b7
marchid		: 0x8000000009140d00
mimpid		: 0x50000

[root@canaan ~ ]#df -h /
Filesystem                Size      Used Available Use% Mounted on
/dev/root                27.7G    238.6M     26.3G   1% /
[root@canaan ~ ]#cat /sys/class/tty/console/active
ttyS0
[root@canaan ~ ]#id -u
0
[root@canaan ~ ]#uptime
 00:00:57 up 0 min,  load average: 0.68, 0.24, 0.08
[root@canaan ~ ]#
```

## Test Criteria

Successful: The actual result matches the expected result.

Failed: The actual result does not match the expected result.

## Test Conclusion

Test successful.
