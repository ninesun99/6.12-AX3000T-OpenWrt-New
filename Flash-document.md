# 小米 AX3000T V1 刷入教程（XMiR-Patcher）

本教程适用于联发科 MT7981 版小米 AX3000T V1（国行 RD03 / 国际版 RD23），使用 XMiR-Patcher 利用原厂固件接口漏洞自动开启 SSH，再刷入本仓库的 stock 分区固件。

这条路线保留小米原厂 Bootloader，不需要手工抓 `stok`、拼 curl 命令，也不需要刷第三方 U-Boot 或选择 `qwrt` 分区。

> **先确认硬件：** 本固件只支持 MT7981 版 AX3000T V1。后来推出的 RD03V2 是高通方案，硬件完全不同，**不要刷本固件**。如果无法确认自己的硬件版本，先停下核对，不要试刷。

## 原厂固件版本

不要为了刷机先把原厂固件升级到最新版。多数常见版本可以直接用 XMiR-Patcher 开启 SSH，例如国行 RD03 的 1.0.98 已有直接解锁记录；但并非所有版本都可以，国行 1.0.106 目前不能直接开启 SSH，需要先降级到可利用版本。

如果 XMiR-Patcher 明确提示当前版本不支持，不要强行套用其他机型的方法。先查 [OpenWrt 官方 AX3000T 页面](https://openwrt.org/inbox/toh/xiaomi/ax3000t) 的最新支持表，再决定是否用小米路由器修复工具或 TFTP 降级。降级有变砖风险，硬件版本不明时不要降级。

## 准备

1. 一台电脑，优先用网线连接路由器 LAN 口。AX3000T 网口为 WAN/LAN 通用，刷机时建议连接中间的 LAN 口。
2. 先断开路由器 WAN 口，避免原厂系统在刷机前自动升级；电脑关闭 VPN、代理，防火墙如有提示要允许 XMiR-Patcher 联网到路由器。
3. 在小米原厂后台完成初始化并设置管理密码。原厂后台默认地址为 `192.168.31.1`，记下管理密码和当前固件版本。
4. 从 [XMiR-Patcher 官方仓库](https://github.com/openwrt-xiaomi/xmir-patcher) 下载最新版并解压。
5. 从本仓库同一个 [Release](https://github.com/ninesun99/6.12-AX3000T-OpenWrt-New/releases) 下载下面两个文件，并用该 Release 的 `sha256sums` 校验：
   - `immortalwrt-mediatek-filogic-xiaomi_mi-router-ax3000t-initramfs-factory.ubi`
   - `immortalwrt-mediatek-filogic-xiaomi_mi-router-ax3000t-squashfs-sysupgrade.bin`

两个文件必须来自同一个 Release，不要混用不同日期或不同仓库的固件。

## 第一步：用 XMiR-Patcher 开启 SSH 并备份

启动 XMiR-Patcher：

- Windows：运行 `run.bat`
- Linux / macOS：先安装 Python 3.8+ 和 OpenSSL，再运行 `./run.sh`

然后按菜单操作：

1. 选 `1 - Set IP-address`，确认路由器地址为 `192.168.31.1`；如果你改过原厂后台地址，填实际地址。
2. 选 `2 - Connect to device (install exploit)`，按提示输入小米后台管理密码。
3. 看到 `SSH server are activated!`，说明 SSH 已开启。同时核对输出中的 `device_name` 是 `RD03` 或 `RD23`；如果不是，立即停止。
4. 选 `4 - Create full backup` 做完整备份。备份完成后，把工具目录里的 `backups` 文件夹另行保存好，不要公开分享，里面包含本机校准信息、MAC 地址等数据。
5. `6 - Install permanent SSH` 是可选项。准备马上刷 OpenWrt 时可以跳过；如果想先停在原厂系统、以后再刷，可以选它安装永久 SSH。

## 第二步：刷入 initramfs 临时系统

1. 打开 XMiR-Patcher 目录里的 `firmware` 文件夹。
2. 只放入这一个文件：

   ```text
   immortalwrt-mediatek-filogic-xiaomi_mi-router-ax3000t-initramfs-factory.ubi
   ```

   不要把 `squashfs-sysupgrade.bin`、`initramfs-kernel.bin` 或其他固件一起放进去。
3. 回到 XMiR-Patcher，选 `7 - Install firmware`。
4. 写入和重启期间不要断电、不要拔网线，也不要让电脑睡眠。等工具提示完成、路由器重启。

重启后进入的是 initramfs 临时系统，还不是最终安装。本固件默认后台地址为 `192.168.8.1`，用户名 `root`，密码为空。电脑如果打不开后台，先断开再重新连接网线，让电脑重新获取 IP，并确认电脑已进入 `192.168.8.x` 网段。

## 第三步：刷入正式固件

1. 浏览器打开 `http://192.168.8.1`，用 `root` 和空密码登录。
2. 进入 `System -> Backup / Flash Firmware -> Flash new firmware image`。
3. 上传同一个 Release 的：

   ```text
   immortalwrt-mediatek-filogic-xiaomi_mi-router-ax3000t-squashfs-sysupgrade.bin
   ```

4. 首次安装不要保留配置，确认后开始刷写。期间不要断电，等待路由器自动重启。
5. 重启后再次打开 `http://192.168.8.1`，用 `root` 和空密码登录，**立即设置 root 密码**，再配置 WAN 和 Wi-Fi。

到这里才算刷机完成。以后已经运行本固件时升级，只需在后台刷新的 `squashfs-sysupgrade.bin`，不要再走 XMiR-Patcher，也不要重复刷 initramfs。

## 备选：用手机 Termux 运行 XMiR-Patcher

没有电脑时，可以在安卓手机的 Termux 里运行 XMiR-Patcher，菜单步骤与电脑版相同。这是备选方法，不如电脑网线连接稳定；刷写时手机要保持亮屏、关闭 VPN，并确保手机一直连着这台路由器。

在 Termux 中执行：

```bash
pkg update
pkg install git python openssl-tool clang cmake make libssh2
git clone https://github.com/openwrt-xiaomi/xmir-patcher.git
cd xmir-patcher
./run.sh
```

把 `initramfs-factory.ubi` 放进 `xmir-patcher/firmware` 文件夹后，再按上面的菜单 `2 -> 4 -> 7` 操作。Termux 和 Python 版本不同，`ssh2-python` 依赖的编译结果可能不同；如果依赖安装失败，改用电脑，不要在依赖不完整时强行刷机。

## 常见问题

### 菜单 2 开不了 SSH

依次检查：原厂系统是否已完成初始化、管理密码是否正确、路由器地址是否填对、电脑是否连在 LAN 口、XMiR-Patcher 是否为最新版。仍失败时再看原厂固件版本是否在支持范围内；1.0.106 需要先降级，不能靠反复重试解决。

### 菜单 7 找不到固件

确认文件在 XMiR-Patcher 的 `firmware` 文件夹里，文件名以 `initramfs-factory.ubi` 结尾，并且文件夹里只有一个固件镜像。

### 刷完打不开后台

先等路由器完全重启，再检查网线和电脑 IP。临时系统和正式系统的后台都是 `192.168.8.1`。如果电脑还停留在 `192.168.31.x` 网段，重新插拔网线或关闭再打开电脑网卡，让它重新获取地址。

### 刷坏或想回原厂

不要反复断电试刷。先看 [刷回小米官方固件](BackXiaomi.md)，用小米路由器修复工具恢复；完整备份也要保留好，严重损坏时恢复分区会用到。
