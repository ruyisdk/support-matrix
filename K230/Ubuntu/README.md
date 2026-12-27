---
sys: ubuntu
sys_ver: "24.04"
sys_var: null

status: basic
last_update: 2026-12-27
---

# Ubuntu K230 Test Report

## Test Environment

### Operating System Information

- System Version: Ubuntu 24.04 LTS (Noble Numbat)
- Kernel Version: Linux 6.6.36
- Image Source: [K230 Linux SDK](https://github.com/kendryte/k230_linux_sdk/commit/c18d3dcc877d26b0487153f261d88d79c1635861) (`v1.5-33-gc18d3dc`)
- References: [Image Compilation](https://www.kendryte.com/k230_linux/en/main/userguide/how_to_build.html) and [K230 Debian/Ubuntu System User Guide](https://www.kendryte.com/k230_linux/en/main/app_develop_guide/other/debian_ubuntu.html)

### Hardware Information

- Development Board: Canaan Kendryte K230
- Tested hardware revision: v1.1
- A 32 GB microSD card
- A USB Type-C data cable

## Installation Steps

### Building the Image

The test image was built in an Ubuntu 22.04 Podman container on an x86_64 host. Install the SDK build dependencies, `fakeroot` and the Xuantie V3.0.2 toolchain. Run the following commands as `root` inside the container.

```bash
git clone https://github.com/kendryte/k230_linux_sdk.git
cd k230_linux_sdk
git checkout --detach c18d3dcc877d26b0487153f261d88d79c1635861
export BR2_PRIMARY_SITE=https://download.kendryte.com/k230/downloads/dl
make k230_canmv_defconfig
make buildroot BR2_TAR_OPTIONS=--no-same-owner BR2_JLEVEL=12
fakeroot -u make ubuntu BR2_JLEVEL=12
```

### Flashing the Image to the microSD Card

Use `dd` to write the decompressed image to the microSD card. Unmount any mounted partitions on the card and replace `/dev/sdX` with the device path for the whole card. Flashing overwrites the data on the card.

```bash
cd output/k230_canmv_defconfig/images
gzip -dk ubuntu.img.gz
sudo dd if=ubuntu.img of=/dev/sdX bs=1M status=progress oflag=sync
```

With the board powered off, insert the microSD card and connect the board's `POWER` port to the computer using the USB data cable.

### Logging into the System

Use the first onboard USB serial channel at 115200 baud with 8 data bits, 1 stop bit, no parity, and no flow control. The following example uses `/dev/ttyACM0` as the serial device.

```bash
tio -b 115200 -d 8 -s 1 -p none -f none /dev/ttyACM0
```

If you do not have permission to access the serial port, you can run the command above with `sudo`.

Default Username: `root`
Default Password: `root`

## Expected Results

The system should boot normally and allow login via the onboard serial port.

## Actual Results

The system booted successfully and login via the onboard serial port was also successful.

### Boot Information

Boot recording

[![asciicast](https://asciinema.org/a/nj6BGfnpj3Rkca6F.svg)](https://asciinema.org/a/nj6BGfnpj3Rkca6F)

Boot log excerpt

```log
Ubuntu 24.04 LTS k230 ttyS0

#############SDK VERSION######################################
sdk:v1.5-20261216-085318-root-[REDACTED]-c18d3dc-nncase2.11.0
CONF:k230_canmv
##############################################################
k230 login: root
[REDACTED]

Welcome to Ubuntu 24.04 LTS (GNU/Linux 6.6.36 riscv64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro
root@k230:~# uname -a
Linux k230 6.6.36 #2 SMP Wed Dec 16 08:24:14 UTC 2026 riscv64 riscv64 riscv64 GNU/Linux
root@k230:~# cat /etc/os-release
PRETTY_NAME="Ubuntu 24.04 LTS"
NAME="Ubuntu"
VERSION_ID="24.04"
VERSION="24.04 LTS (Noble Numbat)"
VERSION_CODENAME=noble
ID=ubuntu
ID_LIKE=debian
HOME_URL="https://www.ubuntu.com/"
SUPPORT_URL="https://help.ubuntu.com/"
BUG_REPORT_URL="https://bugs.launchpad.net/ubuntu/"
PRIVACY_POLICY_URL="https://www.ubuntu.com/legal/terms-and-policies/privacy-policy"
UBUNTU_CODENAME=noble
LOGO=ubuntu-logo
root@k230:~# cat /proc/cpuinfo
processor	: 0
hart		: 0
isa		: rv64imafdcv_zicbom_zicboz_zicntr_zicsr_zifencei_zihpm_zba_zbb_zbs_svpbmt
mmu		: sv39
uarch		: thead,c908
mvendorid	: 0x5b7
marchid		: 0x8000000009140d00
mimpid		: 0x50000

root@k230:~# df -h /
Filesystem      Size  Used Avail Use% Mounted on
/dev/root        30G  2.3G   27G   8% /
root@k230:~# systemctl is-system-running
running
root@k230:~#
```

## Test Criteria

Successful: The actual result matches the expected result.

Failed: The actual result does not match the expected result.

## Test Conclusion

Test successful.
