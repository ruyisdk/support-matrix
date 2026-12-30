# Fedora GNOME 香蕉派 BPI-F3 测试报告

## 测试环境

### 系统信息

- 系统版本：Fedora Linux 42 Workstation（GNOME 48.3，Fedora-V Force）
- 下载链接：https://images.fedoravforce.org/Banana%20Pi%20BPI-F3
- 参考安装文档：https://docs.banana-pi.org/en/BPI-F3/GettingStarted_BPI-F3

### 硬件信息

- 香蕉派 BPI-F3（4 GB 内存）
- 电源适配器
- 32 GB microSD 卡一张
- USB to UART 调试器一个
- HDMI 显示器及连接线
- USB 键盘和鼠标

## 安装步骤

### 刷写镜像（SD 卡）

以下命令以 Linux 主机为例。下载镜像后，卸载 microSD 卡的各个分区。将 `/dev/sdX` 替换为整张卡的设备路径。

```bash
gzip -dk Fedora-GNOME-42-20250927124243.riscv64.SpacemiT-K1.raw.gz &&
    sudo dd if=Fedora-GNOME-42-20250927124243.riscv64.SpacemiT-K1.raw of=/dev/sdX bs=4M status=progress conv=fsync
```

### 登录系统

开发板断电时插入 microSD 卡，接好 HDMI 显示器、键鼠和串口后上电。

通过串口连接系统，参数为 115200 波特率、8N1、无流控。

串口出现 `fedora login:` 提示后，使用以下默认账户登录。

- 用户名：`root`
- 密码：`riscv`

本次测试中，GNOME 初始设置界面在 1920×1080、120.04 Hz 下黑屏。通过串口执行以下命令，查看当前图形会话支持的显示模式。

```bash
s=$(loginctl show-seat seat0 -p ActiveSession --value)
u=$(loginctl show-session "$s" -p User --value)
g=$(id -nu "$u")
dir=/run/user/$u
pid=$(pgrep -u "$u" -x gnome-shell)
bus=$(sed -zn 's/^DBUS_SESSION_BUS_ADDRESS=//p' "/proc/$pid/environ" | tr -d '\0')
gui() { runuser -u "$g" -- env XDG_RUNTIME_DIR="$dir" DBUS_SESSION_BUS_ADDRESS="$bus" "$@"; }
gui gdctl show --modes
```

确认 `HDMI-1` 支持 `1920x1080@60.000` 后，执行以下命令，将当前会话的刷新率临时调至 60 Hz。

```bash
gui gdctl set --verify -L -M HDMI-1 -m 1920x1080@60.000 -p -s 1 &&
    gui gdctl set -L -M HDMI-1 -m 1920x1080@60.000 -p -s 1
gui gdctl show
```

画面恢复后，在 GNOME 初始设置中创建本地用户并登录。本次测试中，登录后刷新率又切回了 120 Hz，需在串口重新执行以上两组命令，为新的桌面会话设置 60 Hz。

## 预期结果

系统正常启动，能够通过板载串口登录，GNOME 桌面可正常使用。

## 实际结果

系统从 microSD 卡启动，串口登录正常。刷新率调至 60 Hz 后，可通过 HDMI 登录并使用 GNOME 桌面。

### 启动信息

启动录像

[![asciicast](https://asciinema.org/a/SDwalyi3E4miyo7i.svg)](https://asciinema.org/a/SDwalyi3E4miyo7i)

启动日志节选

```log
sys: 0x2
try sd...
bm:3
j...

U-Boot SPL 2022.10spacemit (Sep 16 2025 - 20:00:50 +0800)
...
U-Boot 2022.10spacemit (Sep 16 2025 - 20:00:50 +0800)
...
[   10.924062] mmcblk0: mmc0:aaaa SD32G 29.7 GiB
...
Welcome to the Fedora-V Force disk image
https://www.fedoravforce.org

Build date: Sat Sep 27 13:24:32 UTC 2025

Kernel 6.6.63+ on an riscv64 (ttyS0)
...
Fedora RISC-V
-------------
fedora login: [   77.496375] mmc1: update tx delaycode: 95
...
root
[REDACTED]
...
journalctl -b -u firewalld -o cat --no-pager | grep -m1 -E 'ERROR|Failed|failed' | cut -c1-155
[  155.163021] mmc1: update tx delaycode: 143
ERROR: 'python-nftables' failed: internal:0:0-0: Error: Could not process rule: No such file or directory
...
└──Monitor HDMI-1 (ViewSonic Corporation 27")
   ├──Current mode
   │   └──1920x1080@120.040
...
grep -h 'mode:' /sys/kernel/debug/dri/*/state
[  483.648144] mmc1: update tx delaycode: 143
	mode: "1920x1080": 60 148500 1920 2008 2052 2200 1080 1084 1089 1125 0x40 0x5
...
[root@fedora ~]# gnome-shell --version
GNOME Shell 48.3
[root@fedora ~]# cat /etc/os-release | grep -E "^PRETTY_NAME|^VARIANT_ID"
PRETTY_NAME="Fedora Linux 42 (Workstation Edition)"
VARIANT_ID=workstation
[root@fedora ~]# [ 1243.125950] mmc1: update tx delaycode: 95
uname -a
Linux fedora 6.6.63+ #1 SMP PREEMPT Tue Sep 16 16:40:35 CST 2025 riscv64 GNU/Linux
[root@fedora ~]# [ 1243.191149] mmc1: update tx delaycode: 143
findmnt -n -o SOURCE,FSTYPE /
/dev/mmcblk0p7 ext4
[root@fedora ~]# systemctl is-system-running
degraded
[root@fedora ~]# systemctl list-units --failed --no-pager --no-legend --plain
firewalld.service loaded failed failed firewalld - dynamic firewall daemon
...
[root@fedora ~]# grep -h 'mode:' /sys/kernel/debug/dri/*/state
	mode: "1920x1080": 120 368881 1920 2072 2288 2656 1080 1081 1084 1157 0x0 0x6
...
[root@fedora ~]# grep -h 'mode:' /sys/kernel/debug/dri/*/state
	mode: "1920x1080": 60 148500 1920 2008 2052 2200 1080 1084 1089 1125 0x40 0x5
[root@fedora ~]# loginctl show-session "$s" -p Type -p Class -p State
Type=wayland
Class=user
State=active
[root@fedora ~]# ps -u "$u" -o comm= | grep -E "^(gnome-shell|nautilus)$"
gnome-shell
```

首次启动时出现 `ERROR:   CMD8`，随后进入下载模式。再次启动时成功从 microSD 卡引导。

本次启动中，`firewalld.service` 启动失败，系统状态为 `degraded`。服务日志显示，`python-nftables` 在处理规则时报告 `Could not process rule: No such file or directory`。

![GNOME 桌面](./gnome-desktop.png)

## 测试判定标准

测试成功：实际结果与预期结果相符。

测试失败：实际结果与预期结果不符。

## 测试结论

测试成功。
