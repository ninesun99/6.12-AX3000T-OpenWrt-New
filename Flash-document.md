# 小米 AX3000T V1 刷机思路（仅供参考）

适用于联发科 MT7981 版 AX3000T V1（RD03 / RD23）。高通版 RD03V2 不要刷。刷机有变砖风险，操作前先确认型号，并保存好自己的完整备份。

核心思路只有三步：**XMiR-Patcher 解锁 SSH → 先刷不死 U-Boot 防砖 → 进 U-Boot 后台刷固件。**

## 1. 解锁 SSH 并备份

用 [XMiR-Patcher](https://github.com/openwrt-xiaomi/xmir-patcher) 连接路由器，选菜单 `2` 输入小米后台管理密码，自动开启 SSH；再选菜单 `4` 做完整备份并保存好。电脑和手机 Termux 都可以运行，Termux 只是备选。

多数常见原厂版本可直接解锁，如国行 1.0.98；国行 1.0.106 目前不能直接解锁，需要先降级。不要为了刷机先把原厂固件升到最新版。

## 2. 先刷不死 U-Boot

SSH 登录原厂系统（`root@192.168.31.1`），把 AX3000T 对应的多布局 U-Boot 文件上传到 `/tmp`，例如 hanwckf 的 `mt7981_ax3000t-fip-fixed-parts-multi-layout.bin`，核对型号和校验值后执行：

```bash
mtd write /tmp/mt7981_ax3000t-fip-fixed-parts-multi-layout.bin FIP
mtd verify /tmp/mt7981_ax3000t-fip-fixed-parts-multi-layout.bin FIP
```

写入期间不要断电。U-Boot 本身刷错仍会变砖，所谓防砖的前提是这一步刷对；刷好以后，系统再刷坏也能进 U-Boot 后台重刷。

## 3. 在 U-Boot 后台刷固件

断电，按住 Reset 再上电，等指示灯变化后松开。电脑网线连接路由器，网卡设为 `192.168.1.2/24`，浏览器打开 `192.168.1.1` 进入 U-Boot 后台。

本固件是 stock 分区布局，分区布局选 `default`，上传本仓库 Release 的 `squashfs-sysupgrade.bin`，等待刷完自动重启。不要选 `qwrt` 或 `immortalwrt-112m`，那是给对应布局固件用的。

重启后后台为 `http://192.168.8.1`，用户名 `root`、密码为空，登录后立即设置密码。以后正常升级在系统后台刷新的 `squashfs-sysupgrade.bin` 即可；系统进不去时，重新进 U-Boot 后台刷。
