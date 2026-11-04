<div align="center">
  <a href="https://github.com/clash-downloads/Clash" title="Clash 分系统下载中心">
<img width="150" height="150" alt="Clash" src="https://github.com/user-attachments/assets/8c03e994-fa71-48a7-919f-30a019839813" />

  </a>
  <h1>Clash 分系统下载中心 (2026年11月更新)</h1>
  <p>
    <b>Win / Mac / Linux / Android / iOS / OpenWrt 分区取包与资产命名对照</b>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Update-2026.11-brightgreen.svg" alt="Update">
    <img src="https://img.shields.io/badge/Platform-Win%20%7C%20Mac%20%7C%20iOS%20%7C%20Android%20%7C%20Linux-blue.svg" alt="Platform">
    <img src="https://img.shields.io/badge/Ecosystem-Clash%20%7C%20Mihomo%20%7C%20Sing--box%20%7C%20Xray-orange.svg" alt="Ecosystem">
  </p>
</div>

如果你觉得这个项目对你有帮助，欢迎点右上角的**Star**⭐ 支持一下！

[代理雷达](https://github.com/guiforcores/dailileida)：每日追踪 mihomo、sing-box、Xray、V2Ray、Clash 及自研内核的代理客户端：开源项目看 GitHub Star，商店应用看美区 App Store / Google Play 评分数。

[节点雷达](https://jiedianleida.com/)：下载中心配套的免费节点测速墙（V2Ray / Clash / SS / Trojan），取包装好后可先看延迟再选订阅源。

本页按 **Clash下载中心** 组织：先选系统，再进对应 Releases 挑安装包；文末有 **资产命名对照**，避免下错 `x64` / `arm64` / `setup` / `portable`。日期请保持 `YYYY年M月更新` 与 `Update-YYYY.MM`，由例行任务自动改。

**快速跳转**：[Windows](#windows) · [macOS](#macos) · [Linux](#linux) · [Android](#android) · [iOS](#ios) · [OpenWrt / 路由器](#openwrt--路由器) · [资产命名](#资产命名对照) · [停更备份](#停更与备份下载) · [节点](#节点与订阅入口) · [FAQ](#下载常见问题)

---

## 下载前三件事

1. **只从官方 Releases / 本仓备份链接取包**，第三方网盘与改名安装包风险高。  
2. **先确认架构**：Intel / AMD 多数是 `x64` / `amd64`；Apple Silicon、多数新安卓旗舰偏 `arm64` / `aarch64`。  
3. **标题里的月份 ≠ 客户端发版日**；以各仓库最新 Release 页为准。

---

## Windows

面向日常桌面：安装器（setup / msi）或便携包（portable / zip）二选一即可。

| 客户端 | 状态 | 去哪下 | 教程 |
|:-------|:----:|:-------|:-----|
| Clash Verge Rev | 维护中 | [Releases](https://github.com/clash-verge-rev/clash-verge-rev/releases) | [clashverge.com](https://clashverge.com/) |
| Clash Party | 维护中 | [Releases](https://github.com/mihomo-party-org/clash-party/releases) | [clash-party.org](https://clash-party.org/) |
| FlClash | 维护中 | [Releases](https://github.com/chen08209/FlClash/releases) | [getflclash.org](https://getflclash.org/) |
| Clash Mi | 维护中 | [Releases](https://github.com/KaringX/clashmi/releases) | [clash-mi.org](https://clash-mi.org/) |
| Clash Nyanpasu | 维护中 | [Releases](https://github.com/LibNyanpasu/clash-nyanpasu/releases) | [clashnyanpasu.org](https://clashnyanpasu.org/) |
| Hiddify | 维护中 | [Releases](https://github.com/hiddify/hiddify-app/releases) | [gethiddify.org](https://gethiddify.org/) |
| Sparkle | 维护中 | [Releases](https://github.com/xishang0128/sparkle/releases) | [getsparkle.org](https://getsparkle.org/) |
| Bettbox | 维护中 | [Releases](https://github.com/appshubcc/Bettbox/releases) | [getbettbox.org](https://getbettbox.org/) |

**Windows 选包提示**

- 文件名含 `setup` / `installer` / `.msi`：走安装向导，适合长期用。  
- 含 `portable` / `.zip`：解压即用，适合 U 盘或不想写注册表。  
- 含 `x64` / `amd64`：64 位常规 PC；几乎不要再找 32 位包。  
- 被 SmartScreen 拦截时，优先核对发布页校验和 / 签名说明，再决定是否继续。

---

## macOS

菜单栏轻量与跨平台桌面端并存；Apple Silicon 请优先 `arm64` / `aarch64` / `apple-silicon`。

| 客户端 | 状态 | 去哪下 | 教程 |
|:-------|:----:|:-------|:-----|
| ClashX Meta | 维护中 | [Releases](https://github.com/MetaCubeX/ClashX.Meta/releases) | [clashxmeta.org](https://clashxmeta.org/) |
| Clash Verge Rev | 维护中 | [Releases](https://github.com/clash-verge-rev/clash-verge-rev/releases) | [clashverge.com](https://clashverge.com/) |
| Clash Party | 维护中 | [Releases](https://github.com/mihomo-party-org/clash-party/releases) | [clash-party.org](https://clash-party.org/) |
| FlClash | 维护中 | [Releases](https://github.com/chen08209/FlClash/releases) | [getflclash.org](https://getflclash.org/) |
| Clash Mi | 维护中 | [Releases](https://github.com/KaringX/clashmi/releases) | [clash-mi.org](https://clash-mi.org/) |
| Hiddify | 维护中 | [Releases](https://github.com/hiddify/hiddify-app/releases) | [gethiddify.org](https://gethiddify.org/) |

**macOS 选包提示**

- `.dmg`：挂载后拖进「应用程序」。  
- `.pkg`：安装器流程；按提示输入密码。  
- Intel Mac 选 `x64` / `amd64` / `intel`；M 系列选 `arm64`。  
- 首次打开若提示「无法验证开发者」，到「系统设置 → 隐私与安全性」按官方教程放行，勿随便关 SIP。

---

## Linux

发行版与架构差异大：先看自己是 `amd64` 还是 `arm64`，再选 `AppImage` / `deb` / `rpm` / 压缩包。

| 客户端 | 状态 | 去哪下 | 教程 |
|:-------|:----:|:-------|:-----|
| Clash Verge Rev | 维护中 | [Releases](https://github.com/clash-verge-rev/clash-verge-rev/releases) | [clashverge.com](https://clashverge.com/) |
| Clash Party | 维护中 | [Releases](https://github.com/mihomo-party-org/clash-party/releases) | [clash-party.org](https://clash-party.org/) |
| FlClash | 维护中 | [Releases](https://github.com/chen08209/FlClash/releases) | [getflclash.org](https://getflclash.org/) |
| Clash Mi | 维护中 | [Releases](https://github.com/KaringX/clashmi/releases) | [clash-mi.org](https://clash-mi.org/) |
| Clash Nyanpasu | 维护中 | [Releases](https://github.com/LibNyanpasu/clash-nyanpasu/releases) | [clashnyanpasu.org](https://clashnyanpasu.org/) |
| Hiddify | 维护中 | [Releases](https://github.com/hiddify/hiddify-app/releases) | [gethiddify.org](https://gethiddify.org/) |
| Sparkle | 维护中 | [Releases](https://github.com/xishang0128/sparkle/releases) | [getsparkle.org](https://getsparkle.org/) |

**Linux 选包提示**

- `AppImage`：加执行权限后直接跑，依赖最少。  
- `.deb`：Debian / Ubuntu 系；`.rpm`：Fedora / openSUSE 等。  
- 无桌面环境或只想跑内核时，另看 Mihomo / sing-box 官方二进制，本页以 GUI 客户端为主。  
- Wayland / 权限问题以各项目 Issue 与教程为准，不要混用过期 AppImage。

---

## Android

优先走 GitHub Releases 的 `apk`；商店渠道以各项目说明为准。

| 客户端 | 状态 | 去哪下 | 教程 |
|:-------|:----:|:-------|:-----|
| Clash Meta for Android | 维护中 | [Releases](https://github.com/MetaCubeX/ClashMetaForAndroid/releases) | [clashmetaforandroid.org](https://clashmetaforandroid.org/) |
| FlClash | 维护中 | [Releases](https://github.com/chen08209/FlClash/releases) | [getflclash.org](https://getflclash.org/) |
| Clash Mi | 维护中 | [Releases](https://github.com/KaringX/clashmi/releases) | [clash-mi.org](https://clash-mi.org/) |
| Hiddify | 维护中 | [Releases](https://github.com/hiddify/hiddify-app/releases) | [gethiddify.org](https://gethiddify.org/) |
| ClashBox | 维护中 | [Releases](https://github.com/xiaobaigroup/ClashBox/releases) | [clashbox.org](https://clashbox.org/) |
| Bettbox | 维护中 | [Releases](https://github.com/appshubcc/Bettbox/releases) | [getbettbox.org](https://getbettbox.org/) |

**Android 选包提示**

- 常见后缀：`universal`（体积大、兼容广）、`arm64-v8a`、`armeabi-v7a`。  
- 不确定就选 `universal` / `apk` 主包；确定是 64 位机再下 `arm64` 以省空间。  
- 安装需允许「未知来源」时，装完可再关掉该权限。  
- 原 [Clash for Android](https://github.com/clash-downloads/Clash-for-Android) 已停更，仅作备份对照。

---

## iOS

移动端以各项目商店页 / TestFlight / 官方说明为准，本页只给入口，不保证上架状态。

| 客户端 | 状态 | 去哪下 | 教程 |
|:-------|:----:|:-------|:-----|
| Clash Mi | 维护中 | [Releases / 说明](https://github.com/KaringX/clashmi/releases) | [clash-mi.org](https://clash-mi.org/) |
| Hiddify | 维护中 | [Releases / 说明](https://github.com/hiddify/hiddify-app/releases) | [gethiddify.org](https://gethiddify.org/) |

**iOS 注意**：地区商店、企业签、TestFlight 名额会变；下架或审核中时以项目 README / Telegram / 官网公告为准，勿信「破解 IPA」来源。

---

## OpenWrt / 路由器

路由器端通常装 **核心 / 插件**，不是桌面 GUI。常见路径：

- 固件插件商店里搜 `mihomo` / `openclash` / `passwall` 等（名称因固件而异）  
- 官方内核二进制：[MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo/releases)  
- 配置与规则需单独准备；刷机与插件冲突风险自负

本仓不提供定制固件，只作入口索引。

---

## 资产命名对照

在 Releases 文件列表里，用关键词快速过滤：

| 你看到的词 | 大致含义 | 怎么选 |
|:-----------|:---------|:-------|
| `x64` / `amd64` / `x86_64` | 64 位 Intel / AMD | Windows / Linux / Intel Mac 默认项 |
| `arm64` / `aarch64` / `arm64-v8a` | 64 位 ARM | Apple Silicon、多数新安卓、部分 ARM 板 |
| `armeabi-v7a` / `armv7` | 较老 32 位 ARM | 仅老安卓设备需要 |
| `setup` / `installer` / `.msi` / `.pkg` | 安装包 | 希望写入系统、开始菜单 / Applications |
| `portable` / `zip` / `7z` | 便携包 | 解压即用、少写系统目录 |
| `.dmg` / `.AppImage` / `.deb` / `.rpm` / `.apk` | 平台封装格式 | 对上自己的系统即可 |
| `universal` | 多架构合一 | 体积更大，架构拿不准时可用 |
| `debug` / `symbols` | 调试符号 | 一般用户不要下 |
| `source` / `src` | 源码包 | 给开发者，不是安装包 |

**校验建议**：优先看 Release 正文里的 checksum（SHA256 等）；浏览器下完可与发布页比对。本页不托管安装包文件本身。

---

## 停更与备份下载

以下项目已停止维护，**仅作历史备份**，不推荐作为日常主力：

| 客户端 | 备份 / 原仓库 | 教程（存档） |
|:-------|:--------------|:-------------|
| Clash for Windows | [clash-downloads/Clash-for-Windows](https://github.com/clash-downloads/Clash-for-Windows) | [clashforwindows.org](https://clashforwindows.org/) |
| ClashX | [clash-downloads/ClashX](https://github.com/clash-downloads/ClashX) | [clashx.org](https://clashx.org/) |
| Clash for Android | [clash-downloads/Clash-for-Android](https://github.com/clash-downloads/Clash-for-Android) | [clashforandroid.org](https://clashforandroid.org/) |
| Clash Verge（原版） | [zzzgydi/clash-verge](https://github.com/zzzgydi/clash-verge/releases) | [clashverge.org](https://clashverge.org/) |
| ClashN | [2dust/clashN](https://github.com/2dust/clashN/releases) | [getclashn.org](https://getclashn.org/) |

迁移建议：Windows / Linux → Clash Verge Rev 或 Clash Party；macOS → ClashX Meta 或 Verge Rev；Android → Clash Meta for Android 或 FlClash。

---

## 节点与订阅入口

客户端只负责代理与规则，**节点 / 订阅需自行准备**。下面是本页附带的参考入口（自行甄别稳定性与隐私政策）：

| 名称 | 简介 | 链接 |
|:-----|:-----|:-----|
| 扬帆云 | IPLC 向、流媒体 / AI 向宣传 | [优惠入口](https://clash-downloads-github.affout.com/yangfanyun/) |
| 尔湾云 | 性价比 IPLC 向 | [优惠入口](https://clash-downloads-github.affout.com/erwan/) |
| 大哥云 | 老牌中转向 | [优惠入口](https://clash-downloads-github.affout.com/dageyun/) |
| 龙猫云 | 专线向 | [优惠入口](https://clash-downloads-github.affout.com/totorocloud/) |
| 肥猫云 | 带宽 / 设备数向 | [优惠入口](https://clash-downloads-github.affout.com/fatcatcloud/) |

更多汇总：[ClashNode](https://github.com/clash-downloads/ClashNode) · [机场推荐长文](https://clash.info/jichangtuijian/)

导入方式因客户端而异，常见为「订阅 URL」或「上传 YAML」；具体点进上表教程站。

---

## 下载常见问题

**Q：Releases 里一堆文件，到底点哪个？**  
A：先锁定系统（Win / Mac / Linux / Android），再按「资产命名对照」筛架构与封装格式；仍不确定就看该 Release 正文的 Assets 说明或项目 README。

**Q：下载很慢 / GitHub 打不开？**  
A：可换网络、代理后再下，或使用项目文档允许的镜像；不要改用来历不明的「加速盘」。

**Q：装上后没有节点？**  
A：客户端不含机场订阅。需自备订阅链接或配置文件，再在软件里导入。

**Q：本仓 Star / 更新日期能代表客户端新旧吗？**  
A：不能。本页月份只表示索引文案刷新；客户端版本以各自 Releases 为准。

**Q：能不能一次下「全家桶」？**  
A：不建议。按系统下 1 个维护中客户端即可，减少权限与兼容问题。

---

## 免责声明

- 本仓库为**下载入口与备份索引**，不开发、不分发破解版，也不保证第三方机场可用性。  
- 请遵守当地法律法规与各软件许可证；因下载、安装、配置或使用产生的风险由使用者自行承担。  
- 链接失效、改名或迁移时，以各上游仓库最新说明为准；发现失效可开 Issue。  
- 商标与产品名归原权利方所有。
