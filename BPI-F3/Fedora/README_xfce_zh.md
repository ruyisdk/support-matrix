# Fedora Xfce 香蕉派 BPI-F3 测试报告

## 测试环境

### 系统信息

- 系统版本：Fedora Linux 41（Xfce 4.18，Fedora-V Force）
- 下载链接：[Fedora-Xfce-41-20250115091157.riscv64.SpacemiT-K1.raw.gz](https://mirror.iscas.ac.cn/fedora-riscv/releases/41/Spins/riscv64/images/SpacemiT-K1/Fedora-Xfce-41-20250115091157.riscv64.SpacemiT-K1.raw.gz)
- 参考安装文档：https://docs.banana-pi.org/en/BPI-F3/GettingStarted_BPI-F3

### 硬件信息

- 香蕉派 BPI-F3（4 GB 内存）
- 电源适配器
- 64 GB microSD 卡一张
- USB to UART 调试器一个
- HDMI 显示器及连接线
- USB 键盘和鼠标

## 安装步骤

### 刷写镜像（SD 卡）

以下命令以 Linux 主机为例。下载镜像后，卸载 microSD 卡的各个分区。将 `/dev/sdX` 替换为整张卡的设备路径。

```bash
gzip -dk Fedora-Xfce-41-20250115091157.riscv64.SpacemiT-K1.raw.gz &&
    sudo dd if=Fedora-Xfce-41-20250115091157.riscv64.SpacemiT-K1.raw of=/dev/sdX bs=4M status=progress conv=fsync
```

### 登录系统

开发板断电时插入 64 GB microSD 卡，接好 HDMI 显示器、键鼠和串口后上电。

通过串口连接系统，参数为 115200 波特率、8N1、无流控。

串口出现 `fedora login:` 提示后，使用以下默认账户登录。

- 用户名：`root`
- 密码：`riscv`

本次测试中，进入 LightDM 登录界面时显示器黑屏，此时 HDMI-1 输出为 1920×1080、120.04 Hz。镜像未安装 `xrandr` 命令，可通过串口执行以下命令，使用镜像自带的 Python Xlib 将当前 X11 会话的刷新率临时调至 60 Hz。

```bash
export DISPLAY=:0 XAUTHORITY=/run/lightdm/root/:0
python3 - <<'PYTHON'
from Xlib import display
d = display.Display()
w = d.screen().root
a = w.xrandr_get_screen_info()
r = w.xrandr_set_screen_config(a.size_id, a.rotation, a.config_timestamp, rate=60)
d.sync()
print("Status:", r.status, "Refresh:", w.xrandr_get_screen_info().rate, "Hz")
PYTHON
grep -h 'mode:' /sys/kernel/debug/dri/*/state
```

画面恢复后，在 LightDM 登录界面使用上述账户登录 Xfce 桌面。刚登录时刷新率为 60 Hz，稍后在显示设置中复查时已回到 120.04 Hz。

## 预期结果

系统正常启动，能够通过板载串口登录，Xfce 桌面可正常使用。

## 实际结果

系统从 64 GB microSD 卡启动，串口登录正常。刷新率调至 60 Hz 后，可通过 HDMI 登录并使用 Xfce 桌面。

### 启动信息

启动录像

[![asciicast](https://asciinema.org/a/idJ2Jb2vFHrCdEfh.svg)](https://asciinema.org/a/idJ2Jb2vFHrCdEfh)

启动日志节选

```log
sys: 0x2
try sd...
bm:3
j...

U-Boot SPL 2022.10spacemit (Jan 03 2025 - 11:19:10 +0800)
...
U-Boot 2022.10spacemit (Jan 03 2025 - 11:19:10 +0800)
...
[   5.558] Booting /\EFI\fedora\grubriscv64.efi
...
[    7.497666] mmcblk0: mmc0:aaaa SK64G 59.5 GiB
...
Welcome to the Fedora RISC-V disk image
https://openkoji.iscas.ac.cn/koji/

Build date: Wed Jan 15 09:22:13 UTC 2025

Kernel 6.6.36+ on an riscv64 (ttyS0)
...
Fedora RISC-V
-------------
fedora login: [   39.902652] ldo5: disabling
root
[REDACTED]

[root@fedora ~]# uname -a
Linux fedora 6.6.36+ #1 SMP PREEMPT Sun Jan  5 17:47:49 CST 2025 riscv64 GNU/Linux
[root@fedora ~]# cat /etc/os-release | grep -E '^(PRETTY_NAME|VERSION_ID|VARIANT_ID)='
VERSION_ID=41
PRETTY_NAME="Fedora Linux 41 (Xfce)"
VARIANT_ID=xfce
[root@fedora ~]# findmnt -n -o SOURCE,FSTYPE /
/dev/mmcblk0p7 ext4
...
[root@fedora ~]# systemctl is-active lightdm
active
[root@fedora ~]# cat /sys/class/drm/card*-HDMI-*/{status,enabled,dpms}
connected
enabled
On
[root@fedora ~]# grep -h 'mode:' /sys/kernel/debug/dri/*/state
	mode: "": 120 368881 1920 2072 2288 2656 1080 1081 1084 1157 0x0 0x6
[root@fedora ~]# s=$(loginctl show-seat seat0 -p ActiveSession --value)
[root@fedora ~]# loginctl show-session "$s" -p Type -p Class -p State -p Service -p Display
Display=:0
Service=lightdm-greeter
Type=x11
Class=greeter
State=active
...
[root@fedora ~]# journalctl -b -u firewalld -o cat --no-pager | grep -m1 'Could not process rule' | cut -c1-155
ERROR: 'python-nftables' failed: internal:0:0-0: Error: Could not process rule: No such file or directory
[root@fedora ~]# systemctl is-system-running; systemctl is-active firewalld
running
inactive
...
Status: 0 Refresh: 60 Hz
...
[root@fedora ~]# grep -h 'mode:' /sys/kernel/debug/dri/*/state
	mode: "": 60 148500 1920 2008 2052 2200 1080 1084 1089 1125 0x0 0x5
...
[root@fedora ~]# xfce4-session --version | head -n 2
xfce4-session 4.18.4 (Xfce 4.18)

[root@fedora ~]# loginctl show-session "$(loginctl show-seat seat0 -p ActiveSession --value)" -p Display -p Service -p Class -p State -p Type
Display=:0
Service=lightdm
Type=x11
Class=user
State=active
[root@fedora ~]# systemctl is-system-running
running
[root@fedora ~]# systemctl is-active lightdm
active
[root@fedora ~]# grep -h 'mode:' /sys/kernel/debug/dri/*/state
	mode: "": 60 148500 1920 2008 2052 2200 1080 1084 1089 1125 0x0 0x5
...
ps -e -o comm= | grep -E "^(xfdesktop|xfce4-session|xfce4-panel|xfwm4|Thunar)$"
xfce4-session
xfwm4
xfce4-panel
Thunar
xfdesktop
[root@fedora ~]# systemctl show firewalld -p ActiveState -p SubState -p Result --no-pager
Result=success
ActiveState=inactive
SubState=dead
```

两张卡写入同一镜像后均通过回读校验。U-Boot 将本次使用的 32 GB 卡识别为 `30.6 MiB`，提示 `Unknown partition table type 0`，系统未能启动。换用 64 GB 卡后启动成功。

系统状态为 `running`，但 `firewalld.service` 未运行（`inactive`）。服务日志显示，`python-nftables` 在处理规则时报告 `Could not process rule: No such file or directory`。

![Xfce 桌面](./xfce-desktop.png)

## 测试判定标准

测试成功：实际结果与预期结果相符。

测试失败：实际结果与预期结果不符。

## 测试结论

测试成功。
