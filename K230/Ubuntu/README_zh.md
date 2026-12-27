# Ubuntu K230 测试报告

## 测试环境

### 操作系统信息

- 系统版本：Ubuntu 24.04 LTS（Noble Numbat）
- 内核版本：Linux 6.6.36
- 镜像源码：[K230 Linux SDK](https://github.com/kendryte/k230_linux_sdk/commit/c18d3dcc877d26b0487153f261d88d79c1635861)（`v1.5-33-gc18d3dc`）
- 参考安装文档：[镜像编译](https://www.kendryte.com/k230_linux/zh/main/userguide/how_to_build.html)、[K230 Debian/Ubuntu 系统使用指南](https://www.kendryte.com/k230_linux/zh/main/app_develop_guide/other/debian_ubuntu.html)

### 硬件信息

- 开发板：Canaan Kendryte K230
- 本次实测硬件版本：v1.1
- 32 GB microSD 卡
- USB Type-C 数据线

## 安装步骤

### 构建镜像

本次在 x86_64 主机的 Ubuntu 22.04 Podman 容器中构建镜像。安装 SDK 编译依赖、`fakeroot` 和玄铁 V3.0.2 工具链后，在容器内以 `root` 用户执行以下命令。

```bash
git clone https://github.com/kendryte/k230_linux_sdk.git
cd k230_linux_sdk
git checkout --detach c18d3dcc877d26b0487153f261d88d79c1635861
export BR2_PRIMARY_SITE=https://download.kendryte.com/k230/downloads/dl
make k230_canmv_defconfig
make buildroot BR2_TAR_OPTIONS=--no-same-owner BR2_JLEVEL=12
fakeroot -u make ubuntu BR2_JLEVEL=12
```

### 刷写镜像到 microSD 卡

使用 `dd` 将解压后的镜像写入 microSD 卡。请先卸载卡上已挂载的分区，并将 `/dev/sdX` 替换为整张卡的设备路径。烧录会覆盖卡上的数据。

```bash
cd output/k230_canmv_defconfig/images
gzip -dk ubuntu.img.gz
sudo dd if=ubuntu.img of=/dev/sdX bs=1M status=progress oflag=sync
```

开发板断电时插入 microSD 卡，用 USB 数据线将板上的 `POWER` 接口连接到电脑。

### 登录系统

使用板载 USB 串口的第一个通道，参数为 115200 波特率、8 位数据位、1 位停止位、无校验、无流控。以下以串口设备 `/dev/ttyACM0` 为例。

```bash
tio -b 115200 -d 8 -s 1 -p none -f none /dev/ttyACM0
```

如遇串口权限不足，可使用 `sudo` 执行上述命令。

默认用户： `root`
默认密码：`root`

## 预期结果

系统正常启动，能够通过板载串口登录。

## 实际结果

系统正常启动，成功通过板载串口登录。

### 启动信息

启动录像

[![asciicast](https://asciinema.org/a/nj6BGfnpj3Rkca6F.svg)](https://asciinema.org/a/nj6BGfnpj3Rkca6F)

启动日志节选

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

## 测试判定标准

测试成功：实际结果与预期结果相符。

测试失败：实际结果与预期结果不符。

## 测试结论

测试成功。