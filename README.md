# rtl9617c-firmware-ci

针对 Realtek **RTL9617C (Taurus)** PON SoC 设备的固件自动构建与发布仓库。

本仓库 fork 自 [crysister/rtl9617c-immortalwrt](https://github.com/crysister/rtl9617c-immortalwrt)（基于 ImmortalWrt / Linux 6.18 的 RTL9617C target），在此基础上提供：

- **每日自动同步上游**：每天北京时间 04:00 自动 merge 上游 crysister master，保持代码最新
- **每日自动构建发布**：上游有更新即自动编译，构建成功直接发布以日期为版本号的正式 Release
- **集成网络增强包**：usque / PassWall / smartdns / mosdns / AdGuard Home / WireGuard 全部内置并带 LuCI 管理界面
- **按型号发布固件**：8 个设备型号矩阵并行编译，Release 中独立出包，文件名带日期编号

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

以下包在所有设备固件中默认启用，均带 LuCI 管理界面，来源为本仓库追加的
[kenzok8](https://github.com/kenzok8) 系 feed（版本固定到具体 commit，保证可复现构建）：

| 包 | 说明 |
|---|---|
| **Usque** (`luci-app-usque`) | 通过 MASQUE 协议连接 Cloudflare WARP，换出口 IP；LuCI 内注册账号、TUN/SOCKS5 模式切换 |
| **PassWall** (`luci-app-passwall`) | 代理工具箱，核心依赖（sing-box、xray 等）由 `kenzok8/small` feed 提供 |
| **smartdns** (`luci-app-smartdns`) | 多上游 DNS 并发解析、测速优选，加速域名解析 |
| **mosdns** (`luci-app-mosdns`) | 可编程 DNS 分流/去广告插件化引擎 |
| **AdGuard Home** (`luci-app-adguardhome`) | 全网去广告 + DNS 管理，LuCI 集成管理页 |
| **WireGuard** (`kmod-wireguard` + `wireguard-tools` + `luci-proto-wireguard`) | 内核态 WireGuard VPN，LuCI 直接配置接口 |

## 固件下载

前往 [Releases](https://github.com/yangyhua/rtl9617c-firmware-ci/releases) 页面：

- **`Release <日期>`（正式版本）**：每日上游同步后自动构建发布，版本号即构建日期
  （YYMMDD 格式，如 `261209`），同一天内多次构建覆盖更新同一 Release，始终保持最新
- **`v*` tag Release**：手动打 `v` 开头的 tag 可发布固定版本号，便于锁版回退

固件文件名带日期编号：`immortalwrt-<YYMMDD>-rtl9617c-generic-<设备>-squashfs-sysupgrade.itb`。

每个 Release 包含：

- `*sysupgrade.itb` — 升级固件（已刷过本系统时使用）
- `*recovery.itb` — initramfs 救砖/首次刷机固件
- `sha256sums` — SHA256 校验文件
- `config-*.config` — 对应设备的完整编译配置

登录地址：`192.168.1.1` / `immortalwrt.lan`，用户 `root`，无密码。

## CI 工作流

| 工作流 | 触发 | 作用 |
|---|---|---|
| `Build Firmware Release` | master 推送 / `v*` tag / 手动 | 8 设备矩阵编译并发布正式 Release（日期版本号；`v*` tag 用 tag 名） |
| `Sync Upstream` | 每天北京时间 04:00 / 手动 | merge 上游 crysister master；工作流与自定义 feed（kenzok8 系）冲突自动按本仓库版本保留，其余冲突中止并报错；同步后自动触发构建发布 |

构建环境要点（`.github/workflows/release.yml`）：

- runner 固定 `ubuntu-24.04`，安装 `clang-18 / lld-18 / llvm-18`
  （wfo / pe-offload 固件的 Makefile 优先选用带版本号工具，避免新版 lld 布局差异导致链接失败）
- rustup + `aarch64-unknown-linux-musl` target（pon-omcid、openwrt-fttr、usque）
- ccache 缓存加速重复构建；编译失败自动上传 `buildlogs-*` artifact 供排查

## 本地构建

依赖与上游一致（Debian 11+ / Ubuntu 24.04，约 25 GB 磁盘）：

```bash
./scripts/feeds update -a && ./scripts/feeds install -a
cat > .config <<EOF
CONFIG_TARGET_rtl9617c=y
CONFIG_TARGET_rtl9617c_generic=y
CONFIG_TARGET_rtl9617c_generic_DEVICE_<设备profile>=y
EOF
make defconfig
make -j$(nproc)
```

设备 profile 见 `target/linux/rtl9617c/image/Makefile`。输出位于
`bin/targets/rtl9617c/generic/`。完整构建环境配置参考
[上游 README](https://github.com/crysister/rtl9617c-immortalwrt#development)。

## 许可

与上游一致，遵循各组件原始许可（GPL-2.0-only 为主）。
