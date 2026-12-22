# 斐讯 N1：OpenWrt 25.12 打包、刷机与排错记录

官方 `armsr/armv8` 软件包生成 rootfs，再用 [ophub/amlogic-s9xxx-openwrt](https://github.com/ophub/amlogic-s9xxx-openwrt) 配内核打包，不编译源码。

## 1. 固件内容

- OpenWrt 25.12.6（包管理器为 `apk`）+ 内核 6.12.y
- 中文、Argon 主题、ttyd、东八区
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
| LEDE 编译时高负载补丁打不上 | 源码已含中断号修复，删除该补丁 |
| `openwrt-install-amlogic: not found` | 缺 `bash`，已加入必备包 |
| 开 WiFi 后后台很卡 | 驱动 `DUMP_OBSS` 超时，参数 `feature_disable=0x282000`（[issue #970](https://github.com/ophub/amlogic-s9xxx-openwrt/issues/970)） |
| 修复打进固件后没生效 | `modules.d/brcmfmac` 被打包脚本覆盖，改为首次开机写入 |
| PassWall 缺 `dns2socks` | 改用 openwrt-passwall-build 软件源 |
| 生成 `root.ext4` 失败 | 按空间不足处理：`ROOTFS_PARTSIZE=1024`，`openwrt_size: 256/2048` |
| 缺 `kmod-nft-socket` / `tproxy` | 勾选 PassWall 时一并安装 |
| PassWall 测速卡在 300M | 收包集中在单核，设置 `rps_cpus=e` 后速度恢复 |

## 5. 验证方法

刷好后开机等两分钟，逐项检查：

```sh
df -h /                                        # eMMC 应为 /dev/mmcblk
cat /sys/kernel/debug/ieee80211/phy*/features  # 不应有 DUMP_OBSS
time iwinfo                                    # 应在 1 秒左右内返回
cat /sys/class/net/eth0/queues/rx-0/rps_cpus   # 应为 e
apk list -I | grep -E 'kmod-nft-(socket|tproxy)'
modprobe nft_tproxy; modprobe nft_socket; lsmod | grep -E 'nft_(tproxy|socket)'
ls /etc/rc.d/ | grep wifi-firstboot            # 无输出表示首启脚本已停用
```

PassWall 日志不应再提示缺少依赖。PassWall 和 OpenClash 不要同时启用；OpenClash 需在界面里下载 `arm64` 内核。

## 6. 验证状态

- 已在设备上确认：写入 eMMC；手动设置的 WiFi 修复参数生效；手动设置 `rps_cpus` 后速度恢复。
- 尚未打包实测：最后几次改动（写进固件的 WiFi 修复与自动开启、`rps_cpus`、`kmod-nft`）。请按第 5 节检查。
- 关闭 `0x282000` 后不支持 WPA3。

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
      passwall:
        description: "集成 PassWall"
        type: boolean
        default: true
      openclash:
        description: "集成 OpenClash"
        type: boolean
        default: true

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-24.04
    env:
      # 固定预装的软件包
      BASE_PACKAGES: >-
        luci luci-i18n-base-zh-cn luci-i18n-firewall-zh-cn luci-i18n-package-manager-zh-cn wpad-basic-mbedtls iw iwinfo wifi-scripts luci-app-ttyd luci-i18n-ttyd-zh-cn bash blkid lsblk fdisk parted losetup uuidgen block-mount dosfstools e2fsprogs btrfs-progs zstd tar pv
    steps:
      - uses: actions/checkout@v4

      - name: Build rootfs
        env:
          V: ${{ inputs.openwrt_version }}
          EXTRA_PKGS: ${{ inputs.packages }}
          LAN_IP: ${{ inputs.lan_ip }}
          ROOT_PW: ${{ inputs.root_password }}
          GH_TOKEN: ${{ github.token }}
          PASSWALL: ${{ inputs.passwall }}
          OPENCLASH: ${{ inputs.openclash }}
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
          # 网络收包分摊到其他核心（开机 30 秒后设置，避免被网络脚本覆盖）
          # 放在首次开机时写入 rc.local，避免打包时被覆盖
          cat >> files/etc/uci-defaults/99-custom <<'EOT'
          sed -i '/rps_cpus/d' /etc/rc.local
          sed -i '/^exit 0/i (sleep 30; echo e > /sys/class/net/eth0/queues/rx-0/rps_cpus) &' /etc/rc.local
          grep -q rps_cpus /etc/rc.local || echo '(sleep 30; echo e > /sys/class/net/eth0/queues/rx-0/rps_cpus) &' >> /etc/rc.local
          EOT
          # 首次开机自动开启 WiFi（只执行一次，之后手动关闭会一直保持关闭）
          mkdir -p files/etc/init.d
          cat > files/etc/init.d/wifi-firstboot <<'EOT'
          #!/bin/sh /etc/rc.common
          START=99

          enable_wifi() {
              i=0
              while [ $i -lt 60 ]; do
                  [ -n "$(uci -q get wireless.radio0)" ] && break
                  wifi config
                  sleep 2
                  i=$((i+1))
              done
              [ -n "$(uci -q get wireless.radio0)" ] || return
              uci set wireless.radio0.disabled='0'
              uci set wireless.default_radio0.disabled='0'
              uci commit wireless
              wifi reload
              /etc/init.d/wifi-firstboot disable
              # 本次开机驱动已按旧参数加载，需要时重启一次（脚本已停用，不会循环重启）
              sleep 10
              if grep -q DUMP_OBSS /sys/kernel/debug/ieee80211/phy*/features 2>/dev/null; then
                  sync
                  reboot
              fi
          }

          start() {
              enable_wifi &
          }
          EOT
          chmod +x files/etc/init.d/wifi-firstboot
          echo '/etc/init.d/wifi-firstboot enable' >> files/etc/uci-defaults/99-custom
          # N1 板载 WiFi 卡顿修复（ophub issue #970）
          # 打包时 modules.d/brcmfmac 会被覆盖，所以改在首次开机时写入
          echo "echo 'brcmfmac feature_disable=0x282000' > /etc/modules.d/brcmfmac" >> files/etc/uci-defaults/99-custom
          # Argon 不在官方源，下载最新版 apk 放进本地软件源
          gh release download --repo jerrykuku/luci-theme-argon -p 'luci-theme-argon-*.apk' -D packages
          PROXY_PKGS=""
          if [ "$PASSWALL" = true ]; then
            # 使用 PassWall 的软件源（openwrt-passwall-build），依赖自动解决
            SF=https://master.dl.sourceforge.net/project/openwrt-passwall-build
            wget -O keys/openwrt-passwall-build.pem "$SF/apk.pub"
            for feed in passwall_luci passwall_packages; do
              echo "$SF/releases/packages-${V%.*}/aarch64_generic/$feed/packages.adb" >> repositories
            done
            PROXY_PKGS="luci-app-passwall luci-i18n-passwall-zh-cn xray-core kmod-nft-socket kmod-nft-tproxy"
          fi
          if [ "$OPENCLASH" = true ]; then
            gh release download --repo vernesong/OpenClash -p 'luci-app-openclash-*.apk' -D packages
            PROXY_PKGS="$PROXY_PKGS luci-app-openclash"
          fi
          # 两个插件都需要 dnsmasq-full 替换默认的 dnsmasq
          [ -n "$PROXY_PKGS" ] && PROXY_PKGS="$PROXY_PKGS -dnsmasq dnsmasq-full"
          make image PROFILE=generic PACKAGES="$BASE_PACKAGES $EXTRA_PKGS luci-theme-argon $PROXY_PKGS" FILES="$PWD/files" ROOTFS_PARTSIZE=1024

      - name: Package for N1
        uses: ophub/amlogic-s9xxx-openwrt@main
        with:
          openwrt_path: openwrt-imagebuilder-*/bin/targets/armsr/armv8/*rootfs.tar.gz
          openwrt_board: s905d
          # 引导/系统分区大小（MiB）
          openwrt_size: 256/2048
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
