---
sys: nuttx
sys_ver: "13.1.1"
sys_var: null

status: basic
last_update: 2026-12-29
---

# NuttX CanMV K230 Test Report

## Test Environment

### Operating System Information

- System Version: NuttX 13.1.1 (`canmv230:nsh`)
- Source Code: [NuttX](https://github.com/apache/nuttx) and [NuttX Apps](https://github.com/apache/nuttx-apps)
- Reference Installation Document: [CanMV K230](https://nuttx.apache.org/docs/13.1.1/platforms/risc-v/k230/boards/canmv230/index.html)
- Toolchain: `riscv64-unknown-elf-gcc` 13.2.0
- Boot Image: [K230 Linux SDK v1.6 image for CanMV K230](https://download.kendryte.com/k230/release/linux_sdk_images/v1.6/k230_canmv_defconfig/CanMV-K230_V1P0_P1_linux_v1.6_nncase_v2.11.0_c18d3dcc_sdcard.img.gz)

### Hardware Information

- Development Board: Canaan Kendryte K230
- Tested hardware revision: v1.1
- USB A to C / USB C to C cables
- A 32 GB microSD card

## Installation Steps

### Preparing Source Code and Environment

Install the build dependencies and `tio` on an x86_64 host running Ubuntu 24.04.

```bash
sudo apt install build-essential gcc-riscv64-unknown-elf binutils-riscv64-unknown-elf kconfig-frontends-nox genromfs xxd python3 wget tio
```

Download and extract the NuttX and NuttX Apps source archives.

```bash
wget https://archive.apache.org/dist/nuttx/13.1.1/apache-nuttx-13.1.1.tar.gz
wget https://archive.apache.org/dist/nuttx/13.1.1/apache-nuttx-apps-13.1.1.tar.gz
tar -xzf apache-nuttx-13.1.1.tar.gz
tar -xzf apache-nuttx-apps-13.1.1.tar.gz
```

### Building NuttX

The default build produced no serial output after U-Boot transferred control. In this build, `_eronly` was 248 bytes below `_sdata`, the start of the `.data` section. Copying data from `_eronly` at startup would overwrite the UART configuration.

We relinked the same object files with `--defsym=_eronly=_sdata` to make the addresses match. You can also pass this option at build time.

```bash
cd nuttx
./tools/configure.sh -l canmv230:nsh
make -j8 EXTRALINKCMDS=--defsym=_eronly=_sdata
```

Print the size of `nuttx.bin` in bytes and its CRC32, both in hexadecimal.

```bash
python3 -c 'import pathlib, zlib; b = pathlib.Path("nuttx.bin").read_bytes(); print(f"{len(b):x} {zlib.crc32(b):08x}")'
```

### Flashing the Image

The microSD card provides U-Boot. If it already contains the K230 Linux SDK v1.6 image, skip the flashing commands below.

Run these commands in the directory containing the downloaded boot image. Unmount any mounted partitions on the card and replace `/dev/sdX` with the device path for the whole card. Flashing overwrites the data on the card.

```bash
gzip -dk CanMV-K230_V1P0_P1_linux_v1.6_nncase_v2.11.0_c18d3dcc_sdcard.img.gz
sudo dd if=CanMV-K230_V1P0_P1_linux_v1.6_nncase_v2.11.0_c18d3dcc_sdcard.img of=/dev/sdX bs=1M status=progress oflag=sync
```

With the board powered off, insert the microSD card and connect the board's `POWER` port to the computer using the USB data cable.

### Booting NuttX

Use the first onboard USB serial channel at 115200 baud with 8 data bits, 1 stop bit, no parity, and no flow control. The following example uses `/dev/ttyACM0` as the serial device.

```bash
tio -b 115200 -d 8 -s 1 -p none -f none /dev/ttyACM0
```

If you do not have permission to access the serial port, you can run the command above with `sudo`.

Press any key during the U-Boot countdown to stop autoboot. If Linux has already started, press the reset button with the serial terminal connected and try again. At the `K230#` prompt, start the transfer to the load address for `canmv230:nsh` (`0x06000000`).

```text
K230# loadx 6000000
```

In `tio`, press `Ctrl+T` followed by `x`. Version 2.7 prompts for a file name directly. If your version displays a protocol menu first, select XMODEM-1K send. Enter the path to `nuttx.bin` when prompted.

After the transfer, replace `31bd4` with the hexadecimal size of your `nuttx.bin` in bytes and calculate the CRC32.

```text
K230# crc32 6000000 31bd4
```

Once the CRC32 matches the local value, start NuttX from memory.

```text
K230# go 6000000
```

### Logging into the System

When the `nsh>` prompt appears on the serial console, you can run commands directly.

## Expected Results

Build successful, the development board outputs boot information normally.

## Actual Results

NuttX booted into NSH.

### Boot Information

Boot recording

[![asciicast](https://asciinema.org/a/Px8NKqy2F2SXIKJW.svg)](https://asciinema.org/a/Px8NKqy2F2SXIKJW)

Boot log excerpt

```log
K230# loadx 6000000
## Ready for binary (xmodem) download to 0x06000000 at 115200 bps...
## Total Size      = 0x00031bd4 = 203732 Bytes
## Start Addr      = 0x06000000
K230# crc32 6000000 31bd4
crc32 for 06000000 ... 06031bd3 ==> fde73d55
K230# go 6000000
## Starting application at 0x06000000 ...
ABC
NuttShell (NSH) NuttX-13.1.1
nsh>
nsh> cat /proc/version
NuttX version 13.1.1 4268617f28 Dec 29 2026 18:15:36 canmv230:nsh
nsh> uname -a
NuttX 13.1.1 4268617f28 Dec 29 2026 18:15:36 risc-v canmv230
nsh> hello
Hello, World!!
nsh> free
      total       used       free    maxused    maxfree  nused  nfree name
   16554880       8232   16546648      11432   16546264     24      2 Umem
nsh> cat /proc/uptime
     97.86
nsh>
```

## Test Criteria

Successful: The actual result matches the expected result.

Failed: The actual result does not match the expected result.

## Test Conclusion

Test successful.
