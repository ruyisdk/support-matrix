# NuttX CanMV K230 测试报告

## 测试环境

### 操作系统信息

- 系统版本：NuttX 13.1.1（`canmv230:nsh`）
- 源码链接：[NuttX](https://github.com/apache/nuttx)、[NuttX Apps](https://github.com/apache/nuttx-apps)
- 参考安装文档：[CanMV K230](https://nuttx.apache.org/docs/13.1.1/platforms/risc-v/k230/boards/canmv230/index.html)
- 工具链：`riscv64-unknown-elf-gcc` 13.2.0
- 启动镜像：[K230 Linux SDK v1.6 的 CanMV K230 镜像](https://download.kendryte.com/k230/release/linux_sdk_images/v1.6/k230_canmv_defconfig/CanMV-K230_V1P0_P1_linux_v1.6_nncase_v2.11.0_c18d3dcc_sdcard.img.gz)

### 硬件信息

- 开发板：Canaan Kendryte K230
- 本次实测硬件版本：v1.1
- USB A to C / USB C to C 线缆
- 32 GB microSD 卡

## 安装步骤

### 准备源码及环境

在 x86_64 主机的 Ubuntu 24.04 上安装构建依赖和 `tio`。

```bash
sudo apt install build-essential gcc-riscv64-unknown-elf binutils-riscv64-unknown-elf kconfig-frontends-nox genromfs xxd python3 wget tio
```

下载并解压 NuttX 和 NuttX Apps 源码。

```bash
wget https://archive.apache.org/dist/nuttx/13.1.1/apache-nuttx-13.1.1.tar.gz
wget https://archive.apache.org/dist/nuttx/13.1.1/apache-nuttx-apps-13.1.1.tar.gz
tar -xzf apache-nuttx-13.1.1.tar.gz
tar -xzf apache-nuttx-apps-13.1.1.tar.gz
```

### 构建 NuttX

默认构建的固件在 U-Boot 跳转后无串口输出。本次构建中，`_eronly` 比 `.data` 段起始地址 `_sdata` 低 248 字节，启动时从 `_eronly` 复制数据会覆盖 UART 配置。

本次用 `--defsym=_eronly=_sdata` 重新链接同一批目标文件，使两个地址一致。也可在构建时直接传入该参数。

```bash
cd nuttx
./tools/configure.sh -l canmv230:nsh
make -j8 EXTRALINKCMDS=--defsym=_eronly=_sdata
```

查看 `nuttx.bin` 的字节数和 CRC32，输出均为十六进制。

```bash
python3 -c 'import pathlib, zlib; b = pathlib.Path("nuttx.bin").read_bytes(); print(f"{len(b):x} {zlib.crc32(b):08x}")'
```

### 烧写镜像

本次用 microSD 卡启动 U-Boot。若卡上已有 K230 Linux SDK v1.6 镜像，可跳过以下烧录命令。

在启动镜像的下载目录中执行以下命令。请先卸载卡上已挂载的分区，并将 `/dev/sdX` 替换为整张卡的设备路径。烧录会覆盖卡上的数据。

```bash
gzip -dk CanMV-K230_V1P0_P1_linux_v1.6_nncase_v2.11.0_c18d3dcc_sdcard.img.gz
sudo dd if=CanMV-K230_V1P0_P1_linux_v1.6_nncase_v2.11.0_c18d3dcc_sdcard.img of=/dev/sdX bs=1M status=progress oflag=sync
```

开发板断电时插入 microSD 卡，用 USB 数据线将板上的 `POWER` 接口连接到电脑。

### 启动 NuttX

使用板载 USB 串口的第一个通道，参数为 115200 波特率、8 位数据位、1 位停止位、无校验、无流控。以下以串口设备 `/dev/ttyACM0` 为例。

```bash
tio -b 115200 -d 8 -s 1 -p none -f none /dev/ttyACM0
```

如遇串口权限不足，可使用 `sudo` 执行上述命令。

上电后按任意键中断 U-Boot 自动启动。若已进入 Linux，可在串口连接时按下复位键重试。在 `K230#` 提示符下执行以下命令，准备将固件加载到 `canmv230:nsh` 的入口地址 `0x06000000`。

```text
K230# loadx 6000000
```

在 `tio` 中按 `Ctrl+T` 后按 `x`。2.7 版会直接提示输入文件名。若所用版本先显示协议菜单，选择 XMODEM-1K 发送。按提示输入 `nuttx.bin` 的路径。

传输完成后，将 `31bd4` 替换为本地 `nuttx.bin` 的十六进制字节数，计算板端 CRC32。

```text
K230# crc32 6000000 31bd4
```

确认 CRC32 与本地计算结果一致后，从内存启动 NuttX。

```text
K230# go 6000000
```

### 登录系统

串口出现 `nsh>` 提示符后，可直接执行命令。

## 预期结果

构建成功，开发板正常输出启动信息。

## 实际结果

系统正常启动，进入 NSH。

### 启动信息

启动录像

[![asciicast](https://asciinema.org/a/Px8NKqy2F2SXIKJW.svg)](https://asciinema.org/a/Px8NKqy2F2SXIKJW)

启动日志节选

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

## 测试判定标准

测试成功：实际结果与预期结果相符。

测试失败：实际结果与预期结果不符。

## 测试结论

测试成功