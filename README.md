# 斐讯 N1：OpenWrt 25.12 打包、刷机与排错记录

官方 `armsr/armv8` 软件包生成 rootfs，再用 [ophub/amlogic-s9xxx-openwrt](https://github.com/ophub/amlogic-s9xxx-openwrt) 配内核打包，不编译源码。

## 1. 固件内容

- OpenWrt 25.12.6（包管理器为 `apk`）+ 内核 6.12.y
- 中文、Argon 主题（设置页带中文）、ttyd、东八区
- PassWall、OpenClash（打包时可取消勾选）
- WiFi 首次开机自动开启，带卡顿修复
- 写入 eMMC 和升级所需工具

## 2. 打包

1. 把文末代码保存为 `.github/workflows/n1.yml`。
2. **Actions → Package N1 OpenWrt → Run workflow**，按需改版本、IP、密码；额外软件包可留空。
3. 在 **Releases** 下载固件。发布报 `403` 时开启 Actions 读写权限。

默认：`192.168.5.2`，`root` / `password`。**WiFi 默认无密码**，首次登录后改密码并设置 WPA2。

## 3. 刷机

1. 解压出 `.img`，用 balenaEtcher 写入 U 盘，插靠近 HDMI 的口启动。
2. Windows 里“未格式化”的分区不要格式化。
3. 写入 eMMC（会覆盖原系统）：

```sh
df -h /                  # /dev/sda 开头表示在 U 盘系统
openwrt-install-amlogic  # 选 Phicomm N1 (s905d)，共享分区选 1 (ext4)
poweroff                 # 拔掉 U 盘再上电
```

eMMC 系统分区是 1.5G，另有备用系统分区和共享分区，属于正常。

## 4. 遇到的问题和改动

| 问题 | 原因与改动 |
|---|---|
| `openwrt-install-amlogic: not found` | 缺 `bash等命令，已加入必备包 |
| 开 WiFi 后后台很卡 | 驱动 `DUMP_OBSS` 超时，参数 `feature_disable=0x282000`（[issue #970](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/970)） |
| 修复打进固件后没生效 | `modules.d/brcmfmac` 被打包脚本覆盖，改为首次开机写入 |
| PassWall 缺 `dns2socks` | 改用 openwrt-passwall-build 软件源 |
| 生成 `root.ext4` 失败 | 按空间不足处理：`ROOTFS_PARTSIZE=1024`，`openwrt_size: 256/2048` |

## 5. 验证方法

刷好后开机等两分钟，逐项检查：

```sh
df -h /                                        # eMMC 应为 /dev/mmcblk
cat /sys/kernel/debug/ieee80211/phy*/features  # 不应有 DUMP_OBSS
time iwinfo                                    # 应在 1 秒左右内返回
ls /etc/rc.d/ | grep wifi-firstboot            # 无输出表示首启脚本已停用
```

PassWall 日志不应再提示缺少依赖。PassWall 和 OpenClash 不要同时启用；OpenClash 需在界面里下载 `arm64` 内核。

## 6. 验证状态

- 已在设备上确认：写入 eMMC；手动设置的 WiFi 修复参数生效。
- 尚未打包实测：写进固件的 WiFi 修复与自动开启、`kmod-nft` 两个包。请按第 5 节检查。
- 关闭 `0x282000` 后不支持 WPA3。

## 补充一：PassWall / OpenClash 测速卡在 300M

打开 **网络 → 接口 → 全局网络选项**，把 **流量导向RPS**（steering flows）设为 `128`，保存并应用。本机实测有效。

检查是否保存：

```sh
uci get network.globals.steering_flows   # 应为 128
```

此项目前需要手动设置，workflow 里没有包含。

## 补充二：WiFi 卡顿与内核版本

- 触发卡顿的 `DUMP_OBSS` 功能是 2022 年后才加入驱动的，原生 5.15 内核没有，所以没有这个问题。
- 大约 6.2 起的内核（含 6.6、6.12、6.18）带有该功能，可用 `feature_disable=0x282000` 关闭（同时失去 WPA3）。
- 打包时内核填 `5.15.y` 可换回旧内核，但 5.15 即将停止维护，与 25.12 的搭配也不如 6.12。

          gh release create "n1-$V-k$K-${{ github.run_number }}" "$PACKAGED_OUTPUTPATH"/*.img* \
            --repo "$GITHUB_REPOSITORY" \
            --title "N1 OpenWrt $V / Kernel $K" \
            --notes-file notes.md
```
