# Buildroot K230 测试报告

## 测试环境

### 操作系统信息

- 系统版本：Buildroot 2025.02.1
- 内核版本：Linux 6.6.36
- 下载链接：[K230 Linux SDK v1.6 的 CanMV K230 镜像](https://download.kendryte.com/k230/release/linux_sdk_images/v1.6/k230_canmv_defconfig/CanMV-K230_V1P0_P1_linux_v1.6_nncase_v2.11.0_c18d3dcc_sdcard.img.gz)
- 参考安装文档：[镜像烧录及串口连接](https://www.kendryte.com/k230_linux/zh/v1.6/userguide/how_to_flash.html)

### 硬件信息

- 开发板：Canaan Kendryte K230
- 本次实测硬件版本：v1.1
- 32 GB microSD 卡
- USB Type-C 数据线

## 安装步骤

### 刷写镜像到 microSD 卡

使用 `dd` 将解压后的镜像写入 microSD 卡。请先卸载卡上已挂载的分区，并将 `/dev/sdX` 替换为整张卡的设备路径。烧录会覆盖卡上的数据。

```bash
gzip -dk CanMV-K230_V1P0_P1_linux_v1.6_nncase_v2.11.0_c18d3dcc_sdcard.img.gz
sudo dd if=CanMV-K230_V1P0_P1_linux_v1.6_nncase_v2.11.0_c18d3dcc_sdcard.img of=/dev/sdX bs=1M status=progress oflag=sync
```

开发板断电时插入 microSD 卡，用 USB 数据线将板上的 `POWER` 接口连接到电脑。

### 登录系统

在 Ubuntu 主机上安装 `tio`。

```bash
sudo apt install tio
```

使用板载 USB 串口的第一个通道，参数为 115200 波特率、8 位数据位、1 位停止位、无校验、无流控。以下以串口设备 `/dev/ttyACM0` 为例。

```bash
tio -b 115200 -d 8 -s 1 -p none -f none /dev/ttyACM0
```

如遇串口权限不足，可使用 `sudo` 执行上述命令。

默认用户： `root`
默认密码：无

## 预期结果

系统正常启动，能够通过板载串口登录。

## 实际结果

系统正常启动，成功通过板载串口登录。

### 启动信息

启动录像

[![asciicast](https://asciinema.org/a/H7bEtOEZrvF5SrHM.svg)](https://asciinema.org/a/H7bEtOEZrvF5SrHM)

启动日志节选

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

## 测试判定标准

测试成功：实际结果与预期结果相符。

测试失败：实际结果与预期结果不符。

## 测试结论

测试成功。