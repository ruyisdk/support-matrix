# Fedora 香蕉派 BPI-F3 测试报告

## 测试环境

### 系统信息

- 系统版本：Fedora 42 Minimal（Fedora-V Force）
- 下载链接：https://images.fedoravforce.org/Banana%20Pi%20BPI-F3
- 参考安装文档：https://docs.banana-pi.org/en/BPI-F3/GettingStarted_BPI-F3

### 硬件信息

- 香蕉派 BPI-F3（4 GB 内存）
- 电源适配器
- 32 GB microSD 卡一张
- USB to UART 调试器一个

## 安装步骤

### 刷写镜像（SD 卡）

以下命令以 Linux 主机为例。下载镜像后，卸载 microSD 卡的各个分区。将 `/dev/sdX` 替换为整张卡的设备路径。

```bash
gzip -dk Fedora-Minimal-42-20250927113555.riscv64.SpacemiT-K1.raw.gz
sudo dd if=Fedora-Minimal-42-20250927113555.riscv64.SpacemiT-K1.raw of=/dev/sdX bs=4M status=progress conv=fsync
```

### 登录系统

通过串口连接系统，参数为 115200 波特率、8N1、无流控。

串口出现 `fedora login:` 提示后，使用以下默认账户登录。

- 用户名：`root`
- 密码：`riscv`

## 预期结果

系统正常启动，能够通过板载串口登录。

## 实际结果

系统从 microSD 卡启动，成功通过板载串口登录。

### 启动信息

屏幕录像（从 EFI 启动到登录提示，以及登录后的系统检查）：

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

本次启动中，`firewalld.service` 启动失败，系统状态为 `degraded`。服务日志显示，`python-nftables` 在处理规则时报告 `Could not process rule: No such file or directory`。

## 测试判定标准

测试成功：实际结果与预期结果相符。

测试失败：实际结果与预期结果不符。

## 测试结论

测试成功。
