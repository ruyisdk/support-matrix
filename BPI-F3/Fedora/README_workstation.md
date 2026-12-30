---
sys: fedora
sys_ver: "42"
sys_var: Workstation
provider: Fedora-V Force
status: good
last_update: 2026-12-30
---

# Fedora GNOME Banana Pi BPI-F3 Test Report

## Test Environment

### System Information

- System Version: Fedora Linux 42 Workstation (GNOME 48.3, Fedora-V Force)
- Download Links: https://images.fedoravforce.org/Banana%20Pi%20BPI-F3
- Reference Installation Document: https://docs.banana-pi.org/en/BPI-F3/GettingStarted_BPI-F3

### Hardware Information

- Banana Pi BPI-F3 (4 GB RAM)
- Power Adapter
- A 32 GB microSD Card
- A USB to UART Debugger
- An HDMI monitor and cable
- A USB keyboard and mouse

## Installation Steps

### Flashing the Image (SD Card)

The following commands are for a Linux host. Download the image and unmount the microSD card partitions. Replace `/dev/sdX` with the device for the entire card.

```bash
gzip -dk Fedora-GNOME-42-20250927124243.riscv64.SpacemiT-K1.raw.gz &&
    sudo dd if=Fedora-GNOME-42-20250927124243.riscv64.SpacemiT-K1.raw of=/dev/sdX bs=4M status=progress conv=fsync
```

### Logging into the System

With the board powered off, insert the microSD card and connect the HDMI monitor, keyboard, mouse and serial adapter. Power on the board.

Connect to the serial port at 115200 baud, 8N1, with no flow control.

At the `fedora login:` prompt, log in using the default account.

- Username: `root`
- Password: `riscv`

In this test, the screen went black during GNOME Initial Setup at 1920×1080 and 120.04 Hz. Run the following commands over the serial console to list the display modes available in the active graphical session.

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

After confirming that `HDMI-1` supports `1920x1080@60.000`, temporarily switch the current session to 60 Hz.

```bash
gui gdctl set --verify -L -M HDMI-1 -m 1920x1080@60.000 -p -s 1 &&
    gui gdctl set -L -M HDMI-1 -m 1920x1080@60.000 -p -s 1
gui gdctl show
```

Once the display returns, create a local user in GNOME Initial Setup and log in. In this test, the refresh rate reverted to 120 Hz after login. Run both command blocks again over the serial console to set the new desktop session to 60 Hz.

## Expected Results

The system should boot normally, allow login through the onboard serial port and provide a usable GNOME desktop.

## Actual Results

The system booted from the microSD card, and we logged in through the onboard serial port. After switching to 60 Hz, we could log in and use the GNOME desktop over HDMI.

### Boot Log

Boot recording

[![asciicast](https://asciinema.org/a/SDwalyi3E4miyo7i.svg)](https://asciinema.org/a/SDwalyi3E4miyo7i)

Boot log excerpt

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

On the first boot attempt, the board reported `ERROR:   CMD8` and entered download mode. It booted from the microSD card on the next attempt.

During this boot, `firewalld.service` failed to start and the system reported a `degraded` state. The service log showed that `python-nftables` reported `Could not process rule: No such file or directory`.

![GNOME Desktop](./gnome-desktop.png)

## Test Criteria

Successful: The actual result matches the expected result.

Failed: The actual result does not match the expected result.

## Test Conclusion

Test successful.
