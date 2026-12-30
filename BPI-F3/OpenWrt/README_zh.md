# OpenWrt 香蕉派 BPI-F3 测试报告

## 测试环境

### 系统信息

- 系统版本：OpenWrt SNAPSHOT r39914-218fac3ebf
- 下载链接：[microSD 卡镜像](https://downloads.openwrt.org/snapshots/targets/spacemit/k1/openwrt-spacemit-k1-generic-erofs-sdcard.img.gz)、[SHA-256 校验值](https://downloads.openwrt.org/snapshots/targets/spacemit/k1/sha256sums)
- 参考安装文档：[OpenWrt SpacemiT K1 SD 卡安装说明](https://github.com/openwrt/openwrt/commit/425ca99108b15ffd893d758a5500b0f8ec54724b)

### 硬件信息

- 香蕉派 BPI-F3
- 电源适配器
- microSD 卡一张
- USB to UART 调试器一个

## 安装步骤

### 刷写镜像（sd 卡）

SNAPSHOT 镜像和校验值列表会滚动更新。以下 SHA-256 校验值仅适用于本次实测的 `r39914-218fac3ebf` 版本。

以下命令以 Linux 主机为例。下载镜像后，卸载 microSD 卡上已挂载的分区。将 `/dev/sdX` 替换为整张卡的设备路径。刷写会覆盖卡上的数据。

```bash
img=openwrt-spacemit-k1-generic-erofs-sdcard.img
echo "c3b0fd240c1518c9a0990d0ad029d0ce2a0dfecd0884500d7a896772e54d4aa1  $img.gz" | sha256sum -c - &&
    (gzip -dc "$img.gz" > "$img" || test "$?" -eq 2) &&
    echo "3e4010ca60e53e02bb885bd49375c2bebeab502998d431998782607657fd3264  $img" | sha256sum -c - &&
    sudo dd if="$img" of=/dev/sdX bs=4M status=progress conv=fsync
```

OpenWrt 在压缩数据末尾附加了镜像元数据，因此 `gzip` 可能提示 `trailing garbage ignored`（退出码为 2）。上述命令仅在压缩包和解压后的镜像均通过校验后才会写卡。

### 登录系统

开发板断电时插入 microSD 卡，连接 USB to UART 调试器。串口参数为 115200 波特率、8N1、无流控。

默认用户名： `root`

上电后，串口出现 `Please press Enter to activate this console.` 时按回车，无需密码即可进入 Shell。

## 预期结果

系统正常启动，能够通过板载串口登录。

## 实际结果

系统从 microSD 卡正常启动，成功通过串口进入 Shell。

### 启动信息

启动录像

[![asciicast](https://asciinema.org/a/HKHsFjYaU7TFVsd2.svg)](https://asciinema.org/a/HKHsFjYaU7TFVsd2)

启动日志节选

```log
BusyBox v1.38.0 (2026-05-13 02:19:59 UTC) built-in shell (ash)

  _______                     ________        __
 |       |.-----.-----.-----.|  |  |  |.----.|  |_
 |   -   ||  _  |  -__|     ||  |  |  ||   _||   _|
 |_______||   __|_____|__|__||________||__|  |____|
          |__| W I R E L E S S   F R E E D O M
 -----------------------------------------------------
 OpenWrt SNAPSHOT, r39914-218fac3ebf
 -----------------------------------------------------
...
root@OpenWrt:~# uname -a
Linux OpenWrt 6.18.71 #0 SMP Tue Dec 29 22:17:16 2026 riscv64 GNU/Linux
root@OpenWrt:~# cat /etc/openwrt_release
DISTRIB_ID='OpenWrt'
DISTRIB_RELEASE='SNAPSHOT'
DISTRIB_REVISION='r39914-218fac3ebf'
DISTRIB_TARGET='spacemit/k1'
DISTRIB_ARCH='riscv64_generic'
DISTRIB_DESCRIPTION='OpenWrt SNAPSHOT r39914-218fac3ebf'
DISTRIB_TAINTS=''
root@OpenWrt:~# ubus call system board
{
	"kernel": "6.18.71",
	"hostname": "OpenWrt",
	"system": "RISC-V (rv64imafdcv zicbom zicbop zicboz zicntr zicond zicsr zifencei zihintpause zihpm zaamo zalrsc zfh zca zcd zba zbb zbc zbs zkt zve32f zve32x zve64d zve64f zve64x zvfh zvkt sscofpmf sstc svinval svnapot svpbmt)",
	"model": "Banana Pi BPI-F3",
	"board_name": "bananapi,bpi-f3",
	"rootfs_type": "erofs",
	"image_type": "sdcard",
	"release": {
		"distribution": "OpenWrt",
		"version": "SNAPSHOT",
		"firmware_url": "https://downloads.openwrt.org/",
		"revision": "r39914-218fac3ebf",
		"target": "spacemit/k1",
		"manufacturer": "OpenWrt",
		"description": "OpenWrt SNAPSHOT r39914-218fac3ebf",
		"builddate": "1798582636"
	}
}
root@OpenWrt:~#
```

## 测试判定标准

测试成功：实际结果与预期结果相符。

测试失败：实际结果与预期结果不符。

## 测试结论

成功
