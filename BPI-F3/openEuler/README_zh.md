# openEuler/oERV 香蕉派 BPI-F3 测试报告

## 测试环境

### 系统信息

- 系统版本：openEuler 25.09（20260110 构建，base，安装 Xfce 4.18）
- 下载链接：https://mirror.iscas.ac.cn/openeuler-sig-riscv/openEuler-RISC-V/BSP/spacemit-k1/system-image/20260110-01/openEuler-25.09-base-SpacemiT-K1-sdmmc.img.zst
- 参考安装文档：https://docs.banana-pi.org/en/BPI-F3/GettingStarted_BPI-F3

### 硬件信息

- 香蕉派 BPI-F3（4 GB 内存）
- 电源适配器
- 32 GB microSD 卡一张
- USB to UART 调试器一个
- HDMI 显示器一台
- HDMI 线一根

## 安装步骤

### 刷写镜像（sd 卡）

下载并解压镜像，卸载 SD 卡分区后写入。将 `/dev/sdX` 替换为 SD 卡设备。

```bash
zstd -dk openEuler-25.09-base-SpacemiT-K1-sdmmc.img.zst
sudo dd if=openEuler-25.09-base-SpacemiT-K1-sdmmc.img of=/dev/sdX bs=4M status=progress conv=fsync
```

### 登录系统

通过串口登录系统。

默认用户名：`root`
默认密码：`openEuler12#$`

### 安装 Xfce

接入网线，以 root 登录后切换到官方软件源，安装 Xfce 并启用图形登录，HDMI 设置为 1920×1080、60 Hz。

```bash
sed -i 's#https://mirror.isrc.ac.cn/openeuler/#https://repo.openeuler.org/#g' /etc/yum.repos.d/openEuler.repo
dnf --disablerepo=debuginfo,source,bsp-common,bsp-spacemit-k1 -y install \
  xfce4-session xfce4-panel xfce4-settings xfdesktop xfwm4 xfce4-terminal \
  Thunar lightdm lightdm-gtk xorg-x11-server-Xorg xorg-x11-drv-libinput \
  xorg-x11-xinit dejavu-fonts xfce4-screenshooter xrandr
printf '[Seat:*]\nuser-session=xfce\ngreeter-show-manual-login=true\ndisplay-setup-script=/usr/bin/xrandr --output HDMI-1 --mode 1920x1080 --rate 60\n' > /etc/lightdm/lightdm.conf.d/50-xfce.conf
systemctl set-default graphical.target
systemctl enable --now lightdm
```

## 预期结果

系统正常启动，能够通过板载串口登录。

## 实际结果

系统可从 SD 卡启动并通过串口登录，安装 Xfce 后可正常使用桌面。软件重启后进入下载模式，断电重新上电可恢复正常启动。

### 启动信息

屏幕录像：

[![asciicast](https://asciinema.org/a/PMqmBfmPwotZdTLt.svg)](https://asciinema.org/a/PMqmBfmPwotZdTLt)

```log
Welcome to 6.6.63-2.2.7.pkg2.oemulti

[root@openeuler-riscv64 ~]# uname -a

Linux openeuler-riscv64 6.6.63-2.2.7.pkg2.oemulti #2.2.7.pkg2.oemulti SMP PREEMPT Sun Dec 14 18:14:05 UTC 2025 riscv64 riscv64 riscv64 GNU/Linux
[root@openeuler-riscv64 ~]# cat /proc/cpuinfo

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
```

![桌面](./desktop.png)

## 测试判定标准

测试成功：实际结果与预期结果相符。

测试失败：实际结果与预期结果不符。

## 测试结论

测试成功。
