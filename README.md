# rtl9617c-firmware-ci

针对 Realtek **RTL9617C (Taurus)** PON SoC 设备的固件自动构建与发布仓库。

本仓库 fork 自 [crysister/rtl9617c-immortalwrt](https://github.com/crysister/rtl9617c-immortalwrt)（基于 ImmortalWrt / Linux 6.18 的 RTL9617C target），在此基础上提供：

- **每日自动同步上游**：每天北京时间 04:00 自动 merge 上游 crysister master，保持代码最新
- **自动构建发布**：构建成功直接发布以日期为版本号的正式 Release（YYMMDD 格式，如 `261216`）
- **单次编译产出全部设备**：一个 `.config` 同时选中 8 个设备 profile，一次编译出全部镜像，避免重复编译
- **集成网络增强包**：usque / PassWall / smartdns / mosdns / AdGuard Home / WireGuard 全部内置并带 LuCI 管理界面

## 分支说明

| 分支 | 内容 | 构建触发 |
|---|---|---|
| **main** | 源码与上游 crysister master 完全一致，仅 CI 与软件包配置不同 | push / `v*` tag / 手动 |
| **dev** | main + pon-control 数据面补丁（PLOAM Alloc-ID 兼容、孤儿 T-CONT 上行路径合成等实验性修复） | 仅 `v*` tag / 手动（Actions 页 Run workflow） |

## 支持设备

| 设备 | 变体 | 包集 |
|---|---|---|
| Youhua PT1500-H10 | 2.5G | 公共 + FXS 语音 |
| Youhua PT1500-H01 | 2.5G | 公共 |
| Youhua PT1570-H10-CU | 2.5G | 公共 + WiFi |
| Youhua PT1570-R10 | 4GE | 公共 + WiFi |
| Tianyi TYFZA1 | 2.5G | 公共 + WiFi + FXS |
| Tianyi TYFZA1 | 4GE | 公共 + WiFi + FXS |
| Tianyi TYFZA1 | 2.5G ASIC | 公共 + WiFi + FXS |
| Tianyi TYFZA1 | 4GE ASIC | 公共 + WiFi + FXS |

- **公共包集**（所有设备）：`omcproxy`、`rtl9617c-pon-control`、`rtl9617c-pe-offload`
- **WiFi**（PT1570-H10-CU / PT1570-R10 / TYFZA1 全系）：`kmod-rtw89-8852ce` / `kmod-rtw89-8192xbe` / `kmod-rtl9617c-wfo`
- **FXS 语音**：`kmod-rtl9617c-fxs`
- 默认启用 LuCI 管理界面

## 内置网络增强

以下包在所有设备固件中默认启用，均带 LuCI 管理界面。**官方 feed 优先，第三方 feed 仅补官方缺口且全部锁定 commit**：

| 包 | 说明 | 来源 |
|---|---|---|
| **smartdns** (`luci-app-smartdns`) | 多上游 DNS 并发解析、测速优选 | 官方 packages + luci feed |
| **AdGuard Home** (`luci-app-adguardhome`) | 全网去广告 + DNS 管理 | 官方 packages + luci feed |
| **mosDNS** (`luci-app-mosdns`) | 可编程 DNS 分流/去广告引擎，含 geo2txt、v2ray-geoip/geosite | [sbwml/luci-app-mosdns](https://github.com/sbwml/luci-app-mosdns) v5 + [sbwml/v2ray-geodata](https://github.com/sbwml/v2ray-geodata) |
| **PassWall** (`luci-app-passwall`) | 代理工具箱（sing-box、xray、hysteria 等核心全在官方 feed） | 官方 luci + packages feed |
| **Usque** (`luci-app-usque`) | 通过 MASQUE 协议连接 Cloudflare WARP，换出口 IP | [kenzok8/openwrt-usque](https://github.com/kenzok8/openwrt-usque) feed |
| **WireGuard** (`kmod-wireguard` + `wireguard-tools` + `luci-proto-wireguard`) | 内核态 WireGuard VPN | 官方 feed |
| **Vantage 主题** (`luci-theme-vantage`) | LuCI 界面主题 | [anothaDev/luci-theme-vantage](https://github.com/anothaDev/luci-theme-vantage) feed |
| **tcpdump** | 命令行抓包（PON/网络调试用） | 官方 packages feed |
| **PON 管理界面** (`luci-app-rtl9617c-pon`) | RTL9617C PON 状态/配置管理页 | 上游 rtl9617c feed |

> **mosDNS 接入方式**：按 sbwml README 官方推荐，`luci-app-mosdns`（含 mosdns 核心 + geo2txt 三件套）与 `v2ray-geodata` 直接克隆进 `package/` 树并锁定 commit（其仓库为根级/混合布局，feed 扫描器无法索引）；官方 packages feed 的同名 `mosdns`、`v2ray-geodata` 在 CI 中删除防冲突。Go 工具链使用 sbwml 维护的 `packages_lang_golang` 27.x。

## 固件下载

前往 [Releases](https://github.com/yangyhua/rtl9617c-firmware-ci/releases) 页面：

- **`Release <日期>`（正式版本）**：构建成功即发布，版本号为构建日期（YYMMDD 格式），同一天内多次构建覆盖更新同一 Release
- **`v*` tag Release**：手动打 `v` 开头的 tag 可发布固定版本号，便于锁版回退

固件文件名带日期编号：`immortalwrt-<YYMMDD>-rtl9617c-generic-<设备>-squashfs-sysupgrade.itb`。

每个 Release 包含：

- `*sysupgrade.itb` — 升级固件（已刷过本系统时使用）
- `*recovery.itb` — initramfs 救砖/首次刷机固件
- `sha256sums` — SHA256 校验文件
- `config-all-devices.config` — 完整编译配置（8 设备）

登录地址：`192.168.1.1` / `immortalwrt.lan`，用户 `root`，无密码。

## CI 工作流

| 工作流 | 触发 | 作用 |
|---|---|---|
| `Build Firmware Release` | main 推送 / `v*` tag / 手动（dev 仅手动） | 单 job 一次编译全部 8 个设备并发布 Release |
| `Sync Upstream` | 每天北京时间 04:00 / 手动 | merge 上游 crysister master 到 main/dev；工作流与自定义 feed 冲突自动按本仓库版本保留，其余冲突中止并报错 |

构建环境要点（`.github/workflows/release.yml`）：

- runner 固定 `ubuntu-24.04`，安装 `clang-18 / lld-18 / llvm-18`
  （wfo / pe-offload 固件的 Makefile 优先选用带版本号工具，避免新版 lld 布局差异导致链接失败）
- rustup + `aarch64-unknown-linux-musl` target（pon-omcid、openwrt-fttr、usque）；
  rust host 编译将 `llvm.download-ci-llvm` 关闭为源码编译（rust-lang ci-artifacts 对锁定版本 404）
- 三层缓存加速：**ccache**（软件包编译）、**toolchain**（GCC/binutils 工具链）、缓存全热时构建约 1~1.5 小时
- 编译失败自动上传 `buildlogs` artifact 供排查

## 本地构建

依赖与上游一致（Debian 11+ / Ubuntu 24.04，约 25 GB 磁盘）：

```bash
./scripts/feeds update -a && ./scripts/feeds install -a
cat > .config <<EOF
CONFIG_TARGET_rtl9617c=y
CONFIG_TARGET_rtl9617c_generic=y
# 多设备模式（不开此开关时设备选择为单选）
CONFIG_TARGET_MULTI_PROFILE=y
CONFIG_TARGET_DEVICE_rtl9617c_generic_DEVICE_<设备profile>=y
EOF
make defconfig
make -j$(nproc)
```

> 注意：多设备同编需同时设置 `CONFIG_TARGET_MULTI_PROFILE=y` 与
> `CONFIG_TARGET_DEVICE_*` 前缀的符号；`CONFIG_TARGET_*_DEVICE_*`（无 `DEVICE_` 中缀）
> 是 "Target Profile" choice 内的单选成员，与之互斥。

设备 profile 见 `target/linux/rtl9617c/image/Makefile`。输出位于
`bin/targets/rtl9617c/generic/`。完整构建环境配置参考
[上游 README](https://github.com/crysister/rtl9617c-immortalwrt#development)。

## 许可

与上游一致，遵循各组件原始许可（GPL-2.0-only 为主）。
