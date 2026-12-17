# rtl9617c-immortalwrt-ci

针对 Realtek **RTL9617C (Taurus)** PON SoC 设备的固件自动构建与发布仓库。

本仓库 fork 自 [crysister/rtl9617c-immortalwrt](https://github.com/crysister/rtl9617c-immortalwrt)（基于 ImmortalWrt / Linux 6.18 的 RTL9617C target），在此基础上提供：

- **每日自动同步上游**：每天北京时间 04:00 自动 merge 上游 crysister master，保持代码最新
- **同步后自动构建**：Sync Upstream 合并推送后通过 workflow_dispatch API 自动触发固件构建（GITHUB_TOKEN 的 push 事件不会触发 workflow，需显式 dispatch），全链路无人值守
- **自动构建发布**：构建成功直接发布以日期为版本号的正式 Release（YYMMDD 格式，如 `261216`）
- **单次编译产出全部设备**：一个 `.config` 同时选中 8 个设备 profile，一次编译出全部镜像，避免重复编译
- **集成网络增强包**：usque / PassWall / smartdns / mosdns / AdGuard Home / WireGuard 全部内置并带 LuCI 管理界面
- **增量编译缓存**：工具链 / host 工具 / ccache / Go 构建缓存 / Go 模块缓存 / 包与内核 build_dir 六层缓存，源码没变的包直接跳过重编译（详见 CI 工作流一节）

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

前往 [Releases](https://github.com/yangyhua/rtl9617c-immortalwrt-ci/releases) 页面：

- **`Release <日期>`（正式版本，main 分支产出）**：构建成功即发布，版本号为构建日期（YYMMDD 格式），同一天内多次构建覆盖更新同一 Release
- **`Dev <日期>`（dev 分支测试版）**：PT1500-H10 专用精简固件，prerelease 标记，资产带 `-dev` 后缀，与正式 Release 完全隔离
- **`v*` tag Release**：手动打 `v` 开头的 tag 可发布固定版本号，便于锁版回退

固件文件名带日期编号：`immortalwrt-<YYMMDD>-rtl9617c-generic-<设备>-squashfs-sysupgrade.itb`（dev 版为 `...-sysupgrade-dev.itb`）。

每个 Release 包含：

- `*sysupgrade.itb` — 升级固件（已刷过本系统时使用）
- `*recovery.itb` — initramfs 救砖/首次刷机固件
- `sha256sums` — SHA256 校验文件
- `config-all-devices.config` — 完整编译配置（8 设备）

登录地址：`192.168.1.1` / `immortalwrt.lan`，用户 `root`，无密码。

## 网络配置教程

### 第一步：从原光猫确认参数

更换设备前，先在**原光猫**上抄齐这几项参数——换机后 OLT 不再提供管理界面，这些值只能自查：

| 参数 | 在原光猫哪里看 |
|---|---|
| 宽带账号 / 密码 | 「网络 → WAN 连接」路由型 PPPoE 连接的 PPP 用户名/密码（账号多为手机号） |
| 上网 VLAN | 同一连接的 **VLAN ID** 字段（部分老小区上网不带 VLAN，见下方说明） |
| IPTV 单播 VLAN | 「网络 → WAN 连接」中类型为 IPTV / Other 的连接 VLAN |
| IPTV 组播 VLAN | 机顶盒所接 LAN 口的绑定/IGMP 配置；查不到可先只做单播直通 |

- 普通用户账号（`useradmin`）看不到 VLAN 时，用超级管理员登录：中国移动 `CMCCAdmin`、电信 `telecomadmin`、联通 `CUAdmin`，密码按型号网上可查或问装维师傅
- 支持备份的光猫可直接导出配置文件，xml 中的 `VLANID` 字段最全
- 原光猫已归还/查不到时：打运营商客服或报装维上门确认

### 第二步：PPPoE 拨号（上网）

```bash
WAN_VID=101    # ← 替换为原光猫查到的上网 VLAN

# WAN VLAN 子接口
uci -q delete network.pon0_$WAN_VID
uci set network.pon0_$WAN_VID=device
uci set network.pon0_$WAN_VID.type='8021q'
uci set network.pon0_$WAN_VID.ifname='pon0'
uci set network.pon0_$WAN_VID.vid=$WAN_VID
uci set network.pon0_$WAN_VID.name=pon0.$WAN_VID

# PPPoE WAN 接口
uci -q delete network.wan
uci set network.wan=interface
uci set network.wan.device=pon0.$WAN_VID
uci set network.wan.proto='pppoe'
uci set network.wan.username='<宽带账号>'
uci set network.wan.password='<宽带密码>'
uci set network.wan.norelease='1'   # 断电/重启时不向运营商发送主动下线报文，重连更快

uci commit network && /etc/init.d/network restart
```

> 当地上网不带 VLAN（原光猫 WAN 无 VLAN ID）时，跳过子接口这步，直接 `uci set network.wan.device='pon0'`。

验证：

```bash
ubus call network.interface.wan status   # "up": true 且拿到 IPv4 地址
logread | grep pppd                      # PPP 会话建立日志
```

> 拨不上号但 PON 已 O5：多为 OLT 侧业务未开通或 VLAN 填错，核对原光猫参数后再试。

### 第三步：IPTV 直通（LAN 口自定义）

方案：把一个空闲 LAN 口从 `br-lan` 拆出，与 PON 侧 IPTV VLAN 子接口桥成 `br-iptv` 二层直通——机顶盒自己完成认证与点播，路由器不参与，其余 LAN 口正常上网。开头三个变量按你的实际情况改，**IPTV 专用 LAN 口任选**：

```bash
IPTV_VID_U=102     # ← 替换为原光猫查到的 IPTV 单播 VLAN
IPTV_VID_M=3900    # ← 替换为 IPTV 组播 VLAN（查不到见下方说明）
IPTV_PORT=lan2     # ← IPTV 专用口，可自定义为 lan3 / lan4 等任意空闲口

# 1. 从 br-lan 移除该口（br-lan 为第一个 device 段）
uci del_list network.@device[0].ports=$IPTV_PORT

# 2. IPTV VLAN 子接口
for vid in $IPTV_VID_U $IPTV_VID_M; do
  uci -q delete network.pon0_$vid
  uci set network.pon0_$vid=device
  uci set network.pon0_$vid.type='8021q'
  uci set network.pon0_$vid.ifname='pon0'
  uci set network.pon0_$vid.vid=$vid
  uci set network.pon0_$vid.name=pon0.$vid
done

# 3. br-iptv 桥
uci -q delete network.br_iptv
uci set network.br_iptv=device
uci set network.br_iptv.type='bridge'
uci set network.br_iptv.name='br-iptv'
uci add_list network.br_iptv.ports=$IPTV_PORT
uci add_list network.br_iptv.ports=pon0.$IPTV_VID_U
uci add_list network.br_iptv.ports=pon0.$IPTV_VID_M

# 4. iptv 接口（二层桥，无需 IP）
uci -q delete network.iptv
uci set network.iptv=interface
uci set network.iptv.device='br-iptv'
uci set network.iptv.proto='none'

uci commit network

# 5. 防火墙 lan 区域放行 iptv，避免整桥被隔离
uci add_list firewall.@zone[0].network='iptv'
uci commit firewall

/etc/init.d/network restart && /etc/init.d/firewall restart
```

也可在 LuCI「网络 → 接口 → 设备」页完成同样操作。验证：

```bash
ip -o link show master br-iptv    # 专用口与两个 VLAN 子接口都在桥里
ip link show br-iptv              # 光纤在位 + 机顶盒接上后变为 state UP
```

注意事项：

- **⚠️ 不要把当前 SSH/管理所在的网口划入 `br-iptv`**：该桥无 DHCP、无 IP，电脑所在口一旦划入会立即失联，只能换口恢复
- 组播 VLAN 查不到时，先去掉 `pon0.$IPTV_VID_M` 相关两行只直通单播——直播可用，点播/回看可能受限，查到后补上即可
- 未插光纤时 `pon0` 无载波，`br-iptv` 显示 DOWN 属正常，光路起来后自动 UP
- 如需在路由器侧收看电视（非机顶盒直通），可另配 `omcproxy`（固件已内置）做 IGMP 代理

## CI 工作流

| 工作流 | 触发 | 作用 |
|---|---|---|
| `Build Firmware Release` | main 推送 / `v*` tag / 手动 | 单 job 一次编译全部 8 个设备并发布 Release |
| `Sync Upstream` | 每天北京时间 04:00 / 手动 | merge 上游 crysister master 到 main；工作流与自定义 feed 冲突自动按本仓库版本保留，其余冲突中止并报错；**合并推送成功后自动 dispatch Build Firmware Release** |
| `Build Dev Firmware`（dev 分支） | 仅手动触发 | PT1500-H10 单设备精简固件，发布 `Dev <日期>` prerelease |

构建环境要点（`.github/workflows/release.yml`）：

- runner 固定 `ubuntu-24.04`，安装 `clang-18 / lld-18 / llvm-18`
  （wfo / pe-offload 固件的 Makefile 优先选用带版本号工具，避免新版 lld 布局差异导致链接失败）
- rustup + `aarch64-unknown-linux-musl` target（pon-omcid、openwrt-fttr、usque）；
  rust host 编译将 `llvm.download-ci-llvm` 关闭为源码编译（rust-lang ci-artifacts 对锁定版本 404）
- **六层增量缓存**，全部命中时只重编上游实际改动的包，冷启动约 3 小时、缓存全热约 1 小时：
  | 缓存 | 内容 | 加速点 |
  |---|---|---|
  | `toolchain` | GCC/binutils 交叉工具链 | 最耗时环节免重编 |
  | `host` | 宿主工具链 | 免重编 |
  | `ccache` | C/C++ 编译中间产物 | 源码微改时近乎全命中 |
  | `pkgbuild` | 包/内核 build_dir + 编译戳 + `bin` + `staging_dir/target-*`（排除 toolchain/host 子目录） | **源码没变的包整个编译过程直接跳过** |
  | `gobuild` | Go 构建缓存（`tmp/go-build`，go.mk 默认位置；上游 `cache_cleanup` 只改权限不删缓存） | xray/sing-box/mosdns/usque 等编译大户增量编译，跨版本有效 |
  | `gomod` | Go 模块下载缓存（`dl/go-mod-cache`） | 免去每次重新拉取全部 Go 依赖 |
- dev 分支的缓存键带 `-dev` 后缀，与 main 完全隔离（两分支包配置不同，共用 build_dir 会互相污染导致全量重编）
- 编译失败自动上传 `buildlogs` artifact 供排查

## dev 分支（测试固件）

`dev` 分支用于 PT1500-H10 的快速测试迭代，与 main 的差异：

- **仅出 PT1500-H10 单设备**，包集精简（luci + 中文 + Vantage 主题 + PON 界面 + tcpdump；不含 PassWall/mosDNS/AdGuardHome/usque/WireGuard）
- **pon-control 打 MIB 调试导出补丁**（`.github/patches/pon-control-data-plane.patch`，基线跟随上游 feed pin）：设 `uci set pon.pon.debug='1'` 并重启 PON 服务后，`pon-omcid` 会把完整 MIB 快照导出到 `/tmp/pon-mib-dump.txt` 供离线分析（默认关闭，零开销）。该功能已作为 [PR #2](https://github.com/crysister/rtl9617c-pon-control/pull/2) 提交上游，合并后 dev 将移除补丁
- 源码树与 main 保持同步；feed `;main` 实时跟踪上游，构建时自动吃到上游最新修复
- 仅手动触发（push 只同步代码不编译），Actions 页 Run workflow 时可传 `commit_note` 标注任务名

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
