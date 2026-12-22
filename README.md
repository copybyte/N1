# 斐讯 N1：OpenWrt 25.12 打包与刷机流程

用官方 `armsr/armv8` 软件包生成 rootfs，再用 [ophub/amlogic-s9xxx-openwrt](https://github.com/ophub/amlogic-s9xxx-openwrt) 配上内核打包。不需要编译源码。

## 1. 固件内容

- OpenWrt 25.12.6（包管理器是 `apk`，旧的 `.ipk` 不能用）
- 内核 6.12.y，ophub stable 源
- 中文、Argon 主题、ttyd 网页终端、东八区
- 写入 eMMC 和升级需要的工具
- 默认不配置 WiFi

## 2. 打包

1. 把文末的内容保存为仓库里的 `.github/workflows/n1.yml`。
2. 打开 **Actions → Package N1 OpenWrt → Run workflow**。
3. 按需修改版本、IP、密码；“额外软件包”可留空。
4. 完成后到 **Releases** 下载固件。发布报 `403` 时，在 Settings → Actions → General 里开启读写权限。

默认登录：`192.168.5.2`，用户 `root`，密码 `password`。**首次登录后请修改密码。**

## 3. 从 U 盘启动

1. 解压得到 `.img`，用 balenaEtcher 写入 U 盘。
2. 插到靠近 HDMI 的 USB 口。
3. 已是 OpenWrt 的 N1 直接重启；原厂系统需开启 ADB 后执行 `adb shell reboot update`。
4. Windows 显示“未格式化”的分区是 Linux 分区，**不要格式化**。

## 4. 写入 eMMC

会覆盖盒子原有系统和配置，过程中不要断电。

```sh
df -h /                    # /dev/sda 开头表示在 U 盘系统
openwrt-install-amlogic    # 选 Phicomm N1 (s905d)
poweroff                   # 拔掉 U 盘后重新上电
```

再次执行 `df -h /`，显示 `/dev/mmcblk` 开头即成功。

以后升级：把新固件传到 `/mnt/mmcblk2p4/`，解压后执行 `openwrt-update-amlogic`。

## 5. 常见问题

| 现象 | 处理 |
|---|---|
| LEDE 编译时 `001-dts-s905d-fix-high-load.patch` 打不上 | 确认源码里网卡中断号已是 25，再删除该补丁 |
| `openwrt-install-amlogic: not found`，但文件存在 | 缺少 `bash`：`apk update && apk add bash` |
| U 盘启动不了 | 换 USB 2.0 小容量盘，重新写盘 |
| 后台打不开 | 用网线连接，电脑设为同网段，检查 IP 冲突 |
| 只有部分中文 | 安装对应的 `luci-i18n-*-zh-cn` |

## 6. 附录：板载 WiFi 导致后台卡顿

本固件已不含 WiFi 组件。如需自行启用，参考 [issue #970](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/970)：

```sh
apk update
apk add wpad-basic-mbedtls iw iwinfo wifi-scripts
echo 'brcmfmac feature_disable=0x282000' > /etc/modules.d/brcmfmac
reboot
```

重启后检查 `cat /sys/kernel/debug/ieee80211/phy*/features`，不应出现 `DUMP_OBSS`。此设置同时关闭 WPA3，请用 WPA2 并设置密码。打包进固件时，该文件曾被打包脚本覆盖，所以要在刷机后检查。

> 说明：文末 workflow 的最终版本只做过语法检查，尚未完整打包验证。

## 7. Workflow

```yaml
name: Package N1 OpenWrt

on:
  workflow_dispatch:
    inputs:
      openwrt_version:
        description: "OpenWrt 固件版本（仅支持使用 apk 的 25.12.x 等版本）"
        required: true
        default: "25.12.6"
        type: string
      kernel_version:
        description: "内核版本，如 6.12.y / 6.18.y"
        required: true
        default: "6.12.y"
        type: string
      kernel_usage:
        description: "内核来源"
        required: true
        default: "stable"
        type: choice
        options:
          - stable
          - flippy
          - beta
      packages:
        description: "额外软件包（空格分隔，可留空）"
        required: false
        default: ""
        type: string
      lan_ip:
        description: "后台 IP"
        required: true
        default: "192.168.5.2"
        type: string
      root_password:
        description: "root 密码（会公开写在发布说明里，不要含单引号）"
        required: true
        default: "password"
        type: string

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-24.04
    env:
      # 固定预装的软件包
      BASE_PACKAGES: >-
        luci luci-i18n-base-zh-cn luci-i18n-firewall-zh-cn luci-i18n-package-manager-zh-cn luci-app-ttyd luci-i18n-ttyd-zh-cn bash blkid lsblk fdisk parted losetup uuidgen block-mount dosfstools e2fsprogs btrfs-progs zstd tar pv
    steps:
      - uses: actions/checkout@v4

      - name: Build rootfs
        env:
          V: ${{ inputs.openwrt_version }}
          EXTRA_PKGS: ${{ inputs.packages }}
          LAN_IP: ${{ inputs.lan_ip }}
          ROOT_PW: ${{ inputs.root_password }}
          GH_TOKEN: ${{ github.token }}
        run: |
          sudo apt-get update
          sudo apt-get install -y build-essential libncurses-dev zlib1g-dev gawk gettext unzip file wget rsync zstd
          wget "https://downloads.openwrt.org/releases/$V/targets/armsr/armv8/openwrt-imagebuilder-$V-armsr-armv8.Linux-x86_64.tar.zst"
          tar --zstd -xf openwrt-imagebuilder-*.tar.zst
          cd openwrt-imagebuilder-*/
          mkdir -p files/etc/uci-defaults
          cat > files/etc/uci-defaults/99-custom <<EOT
          uci -q delete network.lan.ipaddr
          uci -q delete network.lan.netmask
          uci add_list network.lan.ipaddr='$LAN_IP/24'
          uci commit network
          uci set system.@system[0].zonename='Asia/Shanghai'
          uci set system.@system[0].timezone='CST-8'
          uci commit system
          uci set luci.main.mediaurlbase='/luci-static/argon'
          uci commit luci
          printf '%s\n%s\n' '$ROOT_PW' '$ROOT_PW' | passwd root
          EOT
          # Argon 不在官方源，下载最新版 apk 放进本地软件源
          gh release download --repo jerrykuku/luci-theme-argon -p 'luci-theme-argon-*.apk' -D packages
          make image PROFILE=generic PACKAGES="$BASE_PACKAGES $EXTRA_PKGS luci-theme-argon" FILES="$PWD/files"

      - name: Package for N1
        uses: ophub/amlogic-s9xxx-openwrt@main
        with:
          openwrt_path: openwrt-imagebuilder-*/bin/targets/armsr/armv8/*rootfs.tar.gz
          openwrt_board: s905d
          openwrt_ip: ${{ inputs.lan_ip }}
          openwrt_kernel: ${{ inputs.kernel_version }}
          kernel_usage: ${{ inputs.kernel_usage }}
          # 填精确版本号时按原样使用，不自动升级
          auto_kernel: ${{ endsWith(inputs.kernel_version, '.y') }}

      - name: Release
        env:
          GH_TOKEN: ${{ github.token }}
          V: ${{ inputs.openwrt_version }}
          SOURCE: ${{ inputs.kernel_usage }}
          LAN_IP: ${{ inputs.lan_ip }}
          ROOT_PW: ${{ inputs.root_password }}
          EXTRA_PKGS: ${{ inputs.packages }}
        run: |
          # 从生成的文件名里取实际内核版本
          K=$(ls "$PACKAGED_OUTPUTPATH" | grep -oP '_k\K[0-9]+\.[0-9]+\.[0-9]+' | head -n1)
          test -n "$K"
          cat > notes.md <<EOT
          | 项目 | 内容 |
          |---|---|
          | 设备 | 斐讯 N1 (s905d) |
          | 固件版本 | OpenWrt $V |
          | 内核版本 | $K ($SOURCE) |
          | 后台 IP | $LAN_IP |
          | 用户名 | root |
          | 密码 | $ROOT_PW |
          | 额外软件包 | ${EXTRA_PKGS:-无} |

          首次登录后请立即修改密码。
          EOT
          gh release create "n1-$V-k$K-${{ github.run_number }}" "$PACKAGED_OUTPUTPATH"/*.img* \
            --repo "$GITHUB_REPOSITORY" \
            --title "N1 OpenWrt $V / Kernel $K" \
            --notes-file notes.md
```
