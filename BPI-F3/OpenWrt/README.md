---
sys: openwrt
sys_ver: "SNAPSHOT r39914-218fac3ebf"
sys_var: null

status: basic
last_update: 2026-12-30
---

# OpenWrt Banana Pi BPI-F3 Test Report

## Test Environment

### System Information

- System version: OpenWrt SNAPSHOT r39914-218fac3ebf
- Download Links: [microSD card image](https://downloads.openwrt.org/snapshots/targets/spacemit/k1/openwrt-spacemit-k1-generic-erofs-sdcard.img.gz), [SHA-256 checksums](https://downloads.openwrt.org/snapshots/targets/spacemit/k1/sha256sums)
- Reference Installation Document: [OpenWrt SD card installation for SpacemiT K1](https://github.com/openwrt/openwrt/commit/425ca99108b15ffd893d758a5500b0f8ec54724b)

### Hardware Information

- Banana Pi BPI-F3
- Power Adapter
- A microSD Card
- A USB to UART Debugger

## Installation Steps

### Flashing the Image (SD Card)

The SNAPSHOT image and checksum list change with each build. The SHA-256 checksums below apply only to the tested build, `r39914-218fac3ebf`.

On a Linux host, download the image and unmount any mounted partitions on the microSD card. Replace `/dev/sdX` with the device path for the entire card. Flashing overwrites the data on the card.

```bash
img=openwrt-spacemit-k1-generic-erofs-sdcard.img
echo "c3b0fd240c1518c9a0990d0ad029d0ce2a0dfecd0884500d7a896772e54d4aa1  $img.gz" | sha256sum -c - &&
    (gzip -dc "$img.gz" > "$img" || test "$?" -eq 2) &&
    echo "3e4010ca60e53e02bb885bd49375c2bebeab502998d431998782607657fd3264  $img" | sha256sum -c - &&
    sudo dd if="$img" of=/dev/sdX bs=4M status=progress conv=fsync
```

OpenWrt appends image metadata to the compressed data, so `gzip` may report `trailing garbage ignored` (exit code 2). The commands above verify both the archive and the decompressed image before writing to the card.

### Logging into the System

With the board powered off, insert the microSD card and connect the USB to UART debugger. Set the serial port to 115200 baud, 8N1, with no flow control.

Default User: root

Power on the board. When `Please press Enter to activate this console.` appears, press Enter to open a shell without a password.

## Expected Results

The system should boot normally and allow login via the onboard serial port.

## Actual Results

The system booted from the microSD card and the shell was accessible over the serial port.

### Boot Log

Boot recording

[![asciicast](https://asciinema.org/a/HKHsFjYaU7TFVsd2.svg)](https://asciinema.org/a/HKHsFjYaU7TFVsd2)

Boot log excerpt

```log
BusyBox v1.38.0 (2026-05-13 02:19:59 UTC) built-in shell (ash)

  _______                     ________        __
 |       |.-----.-----.-----.|  |  |  |.----.|  |_
 |   -   ||  _  |  -__|     ||  |  |  ||   _||   _|
 |_______||   __|_____|__|__||________||__|  |____|
          |__| W I R E L E S S   F R E E D O M
 -----------------------------------------------------
 OpenWrt SNAPSHOT, r39914-218fac3ebf
 -----------------------------------------------------
...
root@OpenWrt:~# uname -a
Linux OpenWrt 6.18.71 #0 SMP Tue Dec 29 22:17:16 2026 riscv64 GNU/Linux
root@OpenWrt:~# cat /etc/openwrt_release
DISTRIB_ID='OpenWrt'
DISTRIB_RELEASE='SNAPSHOT'
DISTRIB_REVISION='r39914-218fac3ebf'
DISTRIB_TARGET='spacemit/k1'
DISTRIB_ARCH='riscv64_generic'
DISTRIB_DESCRIPTION='OpenWrt SNAPSHOT r39914-218fac3ebf'
DISTRIB_TAINTS=''
root@OpenWrt:~# ubus call system board
{
	"kernel": "6.18.71",
	"hostname": "OpenWrt",
	"system": "RISC-V (rv64imafdcv zicbom zicbop zicboz zicntr zicond zicsr zifencei zihintpause zihpm zaamo zalrsc zfh zca zcd zba zbb zbc zbs zkt zve32f zve32x zve64d zve64f zve64x zvfh zvkt sscofpmf sstc svinval svnapot svpbmt)",
	"model": "Banana Pi BPI-F3",
	"board_name": "bananapi,bpi-f3",
	"rootfs_type": "erofs",
	"image_type": "sdcard",
	"release": {
		"distribution": "OpenWrt",
		"version": "SNAPSHOT",
		"firmware_url": "https://downloads.openwrt.org/",
		"revision": "r39914-218fac3ebf",
		"target": "spacemit/k1",
		"manufacturer": "OpenWrt",
		"description": "OpenWrt SNAPSHOT r39914-218fac3ebf",
		"builddate": "1798582636"
	}
}
root@OpenWrt:~#
```

## Test Criteria

Successful: The actual result matches the expected result.

Failed: The actual result does not match the expected result.

## Test Conclusion

Test successful.
