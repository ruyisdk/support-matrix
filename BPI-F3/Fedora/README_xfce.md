---
sys: fedora
sys_ver: "41"
sys_var: Xfce Desktop
provider: Fedora-V Force
status: good
last_update: 2026-12-30
---

# Fedora Xfce Banana Pi BPI-F3 Test Report

## Test Environment

### System Information

- System Version: Fedora Linux 41 (Xfce 4.18, Fedora-V Force)
- Download Links: [Fedora-Xfce-41-20250115091157.riscv64.SpacemiT-K1.raw.gz](https://mirror.iscas.ac.cn/fedora-riscv/releases/41/Spins/riscv64/images/SpacemiT-K1/Fedora-Xfce-41-20250115091157.riscv64.SpacemiT-K1.raw.gz)
- Reference Installation Document: https://docs.banana-pi.org/en/BPI-F3/GettingStarted_BPI-F3

### Hardware Information

- Banana Pi BPI-F3 (4 GB RAM)
- Power Adapter
- A 64 GB microSD card
- A USB to UART Debugger
- An HDMI monitor and cable
- A USB keyboard and mouse

## Installation Steps

### Flashing the Image (SD Card)

The following commands are for a Linux host. Download the image and unmount the microSD card partitions. Replace `/dev/sdX` with the device for the entire card.

```bash
gzip -dk Fedora-Xfce-41-20250115091157.riscv64.SpacemiT-K1.raw.gz &&
    sudo dd if=Fedora-Xfce-41-20250115091157.riscv64.SpacemiT-K1.raw of=/dev/sdX bs=4M status=progress conv=fsync
```

### Logging into the System

With the board powered off, insert the 64 GB microSD card and connect the HDMI monitor, keyboard, mouse and serial adapter. Power on the board.

Connect to the serial port at 115200 baud, 8N1, with no flow control.

At the `fedora login:` prompt, log in using the default account.

- Username: `root`
- Password: `riscv`

In this test, the screen went black when LightDM started with HDMI-1 at 1920×1080 and 120.04 Hz. The image does not include the `xrandr` command. Run the following commands over the serial console to temporarily switch the current X11 session to 60 Hz using the preinstalled Python Xlib library.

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

Once the display returns, use the account above to log in to Xfce through LightDM. The refresh rate was 60 Hz immediately after login. A later check in the display settings showed 120.04 Hz.

## Expected Results

The system should boot normally, allow login through the onboard serial port and provide a usable Xfce desktop.

## Actual Results

The system booted from the 64 GB microSD card, and we logged in through the onboard serial port. After switching to 60 Hz, we could log in and use the Xfce desktop over HDMI.

### Boot Log

Boot recording

[![asciicast](https://asciinema.org/a/idJ2Jb2vFHrCdEfh.svg)](https://asciinema.org/a/idJ2Jb2vFHrCdEfh)

Boot log excerpt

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

Both microSD cards passed readback verification. U-Boot reported the 32 GB card as `30.6 MiB` and displayed `Unknown partition table type 0`. The board failed to boot from that card. It booted successfully from the 64 GB card with the same image.

The system reported `running`, but `firewalld.service` was `inactive`. The service log showed that `python-nftables` reported `Could not process rule: No such file or directory`.

![Xfce Desktop](./xfce-desktop.png)

## Test Criteria

Successful: The actual result matches the expected result.

Failed: The actual result does not match the expected result.

## Test Conclusion

Test successful.
