# 斐讯 N1：OpenWrt 25.12 打包、刷机与排错记录

官方 `armsr/armv8` 软件包生成 rootfs，再用 [ophub/amlogic-s9xxx-openwrt](https://github.com/ophub/amlogic-s9xxx-openwrt) 配内核打包，不编译源码。

## 1. 固件内容

- OpenWrt 25.12.6（包管理器为 `apk`）+ 内核 6.12.y
- 中文、Argon 主题（设置页带中文）、ttyd、东八区
- PassWall、OpenClash（打包时可取消勾选）
- WiFi 默认关闭，已写入卡顿修复
- 写入 eMMC 和升级所需工具

## 2. 打包

1. 把打包脚本保存为 `.github/workflows/n1.yml`。
2. **Actions → Package N1 OpenWrt → Run workflow**，按需改版本、IP、密码；额外软件包可留空。
3. 在 **Releases** 下载固件。发布报 `403` 时开启 Actions 读写权限。

默认：`192.168.5.2`，`root` / `password`。首次登录后请改密码；开启 WiFi 前先设置 WPA2 密码。

## 3. 刷机

1. 准备一个 U 盘，用 DiskGenius 删掉所有分区并保存（**确认选中的是 U 盘**）。
2. 解压出 `.img`，用 balenaEtcher 写入 U 盘，插靠近 HDMI 的口启动。
3. 写入 eMMC（会覆盖原系统）：

```sh
df -h /                  # /dev/sda 开头表示在 U 盘系统
openwrt-install-amlogic  # 选 Phicomm N1 (s905d)，共享分区选 1 (ext4)
poweroff                 # 关机后等 10 秒，拔掉 U 盘再上电
```

eMMC 系统分区是 1.5G，另有备用系统分区和共享分区，属于正常。

## 4. 遇到的问题和改动

| 问题 | 原因与改动 |
|---|---|
| `openwrt-install-amlogic: not found` | 缺 `bash` 等命令，已加入必备包 |
| 开启无线后后台很卡 | 驱动 `DUMP_OBSS` 超时，参数 `feature_disable=0x282000`（[issue #970](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/970)） |
| 修复无线的参数文件被打包脚本覆盖 ，打包完成后直接写进镜像（关闭后不支持 WPA3） | echo 'brcmfmac feature_disable=0x282000' > /etc/modules.d/brcmfmac |
| 生成 `root.ext4` 失败 | 按空间不足处理：`ROOTFS_PARTSIZE=1024`，`openwrt_size: 256/1024` |

## 5. 验证方法

刷好后开机等两分钟，逐项检查：

```sh
df -h /                       # eMMC 应为 /dev/mmcblk
cat /etc/modules.d/brcmfmac   # 应带 feature_disable=0x282000
cat /sys/kernel/debug/ieee80211/phy*/features  # 不应有 DUMP_OBSS
```

PassWall 和 OpenClash 不要同时启用；OpenClash 需在界面里下载 `arm64` 内核。

## 补充一：PassWall / OpenClash 测速卡在 320M

打开 **网络 → 接口 → 全局网络选项**，把 **数据包引导**设为“启用（所有 CPU）”，保存并应用。本机实测有效。

## 补充二：WiFi 卡顿与内核版本

- 触发卡顿的 `DUMP_OBSS` 功能是 2022 年后才加入驱动的，原生 5.15 内核没有，所以没有这个问题。
- 大约 6.2 起的内核（含 6.6、6.12、6.18）带有该功能，可用 `feature_disable=0x282000` 关闭（同时失去 WPA3）。
- 打包时内核填 `5.15.y` 可换回旧内核，但 5.15 即将停止维护，与 25.12 的搭配也不如 6.12。
