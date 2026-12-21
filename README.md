# Civilization VI 2K 在线修复工具

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

这是一个面向 Windows Steam 版《文明 VI》的非官方社区工具，用于处理一种特定情况：电脑网络正常，但游戏启动后 2K 服务一直显示离线。

> 本项目与 2K、Firaxis Games、Take-Two Interactive 或 Valve 无隶属或背书关系。工具只支持源码中明确列出的游戏构建，无法确认安全时不会处理游戏进程。

> **本仓库地址（2.x 扩展维护版）：** [github.com/LelandJin/Civ6-2K-Online-Fix](https://github.com/LelandJin/Civ6-2K-Online-Fix)。从其他渠道获得本工具时，请以本仓库的 [Releases](https://github.com/LelandJin/Civ6-2K-Online-Fix/releases)、源码标签和 SHA-256 校验值为准。普通问题可提交到 [GitHub Issues](https://github.com/LelandJin/Civ6-2K-Online-Fix/issues)，安全问题请按 [`SECURITY.md`](SECURITY.md) 私下报告。

## 开源致谢与上游项目（Upstream Attribution）

- 本项目基于 **[yeeesy/Civ6-2K-Online-Fix](https://github.com/yeeesy/Civ6-2K-Online-Fix)**（MIT License，`v1.0.0` – `v1.2.0`）二次开发扩展而来。核心的 `_Mtx_unlock` Guard、运行时身份核验与 Fail-Closed 安全边界、脱敏诊断报告以及签名自动更新架构均源于上游作者 **yeeesy** 及贡献者（包括 PR #2 贡献 `1.0.12.72` 配置的 **TUcookie**）的卓越工作。
- `v2.1.0` – `v2.2.0` 在保留上游完整安全模型与构建支持的基础上，新增了对游戏 `1.0.12.74`（DX11/DX12）的支持，并集成了 `NO_PROXY`/`ProxyOverride` 代理绕行、失效 `hosts` / 失效 DoH / 虚拟网卡 DNS 清理以及创意工坊模组自动下载开关修复。

## 当前版本

**2.3.2** 已适配 Windows Steam 版《文明 VI》`1.0.12.74`、`1.0.12.72` 与 `1.0.12.68` 的 DX11 和 DX12，针对游戏重启及 Steam 重启桩（`SteamAPI_RestartAppIfNecessary`）导致漏挂的问题提供安全重试机制：
- **持续守护、登录自启与系统托盘**：持续守护默认开启，符合白名单的会话结果在游戏退出后重新监听；关窗可能隐藏到托盘。登录自启由用户明确开启，GUI 开启时也会开启持续守护。关闭自启不等于停止当前实例。
- 默认预检只读用户配置；可通过 INI 显式启用用户级代理绕行和 AutoModDownload 修复。
- 「网络/模组修复」或 `--repair-net-mods` 为显式操作，仅清理明确由工具标记的 hosts 记录，备份修改游戏配置，并移动原始模组数据库及 Cache 到独立备份目录；`NO_PROXY` 绕行仅在当前进程内生效，不再持久化写入 Windows 注册表（`HKCU\Environment` / `ProxyOverride`）。不会批量重置 DNS、DoH、虚拟网卡或路由；不提供全局事务回滚。

| 渲染器 | 状态 | 工具行为 |
| --- | --- | --- |
| 1.0.12.68 DX11 / DX12 | 已验证 | 精确匹配并通过运行时校验后可修复 |
| 1.0.12.72 DX11 / DX12 | 已验证 | 精确匹配并通过运行时校验后可修复 |
| 1.0.12.74 DX11 / DX12 | 已验证 | 精确匹配并通过运行时校验后可修复 |
| 未知或更新后的游戏构建 | 不支持 | 拒绝处理 |

## 原理

在受影响的游戏构建中，2K 在线模块可能在本机初始化时遇到线程同步错误，使后续初始化无法继续，因此即使网络正常，游戏也会显示 2K 离线。

本工具会等待游戏启动，确认实际运行的是受支持的 DX11 或 DX12 构建，并核对进程、游戏文件和系统运行库。全部检查一致后，它只纠正这一次已确认的本地同步错误，让游戏原有的 2K 初始化流程继续执行。

工具不会伪造登录结果，也不会绕过 Steam/2K 的账号、游戏所有权或服务器认证。不同电脑、系统运行库和启动时序会影响故障是否出现，所以并非每位玩家都会遇到该问题。

## 使用方法

1. 完全退出《文明 VI》。
2. 从官方 Releases 下载 ZIP，核对 SHA-256 后解压。
3. 使用普通权限运行 `Civ6_2K_Online_Fix.exe`。显式系统 hosts 修复请求管理员授权。
4. 工具进入监听后，在 Steam 中点击“开始游戏”并选择 DX11 或 DX12。
5. 等待最终结果。本次保护随游戏退出结束；持续守护开启时，关窗只隐藏到托盘。完全退出请选择托盘「完全退出守护」。

GUI 默认不自行启动游戏或持久化修改网络配置。这是推荐方式，因为你可以在 Steam 中明确选择 DX11 或 DX12，工具会按实际启动的游戏自动识别。也可以点击“用 Steam 默认项启动”或使用 `--auto-launch-steam`，但该方式使用 Steam 当前的默认启动项，不能保证渲染器。

常用命令：

```text
Civ6_2K_Online_Fix.exe                      图形界面；无限期等待并在游戏退出后自动重武装监听
Civ6_2K_Online_Fix.exe --daemon             后台常驻守护（隐藏启动，自动循环守护每次启动的游戏）
Civ6_2K_Online_Fix.exe --install-autostart  开启开机后台常驻守护
Civ6_2K_Online_Fix.exe --uninstall-autostart 关闭开机常驻守护并停止后台实例
Civ6_2K_Online_Fix.exe --stop               请求现有实例安全退出，不移除自启项
Civ6_2K_Online_Fix.exe --watch-only         不主动启动 Steam，仍执行支持的游戏修复
Civ6_2K_Online_Fix.exe --auto-launch-steam  请求 Steam 使用默认启动项
Civ6_2K_Online_Fix.exe --repair-net-mods    显式修复工具标记 hosts、代理与模组缓存；需授权
Civ6_2K_Online_Fix.exe --no-gui             无图形界面
Civ6_2K_Online_Fix.exe --diagnose           只读诊断
Civ6_2K_Online_Fix.exe --self-test          纯离线自检
```

如需让无参数启动也自动请求 Steam，可将 `Civ6_2K_Online_Fix.ini.example` 复制为同目录下的 `Civ6_2K_Online_Fix.ini`，再把 `auto_launch_steam` 改为 `1`。默认值为 `0`。

从 1.2 起，检测结束后点击 **反馈问题**，会打开本次完整的脱敏 TXT，可直接作为附件发送。重新打开工具后可从 **报告文件夹** 找到以前的报告；1.1 用户仍可用“复制脱敏诊断”。

**检查更新**默认手动触发，启用 `[privacy] automatic_update_check=1` 后才允许启动时自动查询 GitHub（自动检查通常有一天节流）。发现新的正式版后，选择“是”即可下载、验证并更新工具。正在监控时，更新会在本轮会话结束后安装，配置和反馈文件保留。首次从旧版升级到带此功能的版本，仍需下载一次 ZIP。

`1.1.0` 的增强诊断提供读取质量、相对时间线和超时分类，详见 [脱敏诊断与超时反馈](docs/DIAGNOSTICS.md)。旧版 `1.0.0` 仍采用简要报告格式，请以报告中的诊断格式为准。超时只表示未在期限内确认同时就绪，不等于数据库损坏；不要因此直接删除 SQLite 文件。

## 安全与隐私

### 游戏进程 Fail-Closed（原有约束不变）

- 仅精确匹配且允许写入的受支持构建可以进入游戏进程修复；未知或只读候选构建不能写入。
- 修复前重新核对进程、游戏映像、系统运行库及目标位置；身份、所有权、写入或恢复结果不确定时停止并明确报告。
- 持续守护和 Steam 重启桩重试不绕过上述检查；自动重监听结果白名单不扩大。
- 不修改游戏安装目录内的可执行文件、存档、Steam 账号或所有权数据；不伪造登录或服务器认证。
- 配置修复是独立的功能，不应将游戏进程 Fail-Closed 保证泛化为系统配置事务保证。

### 守护、启动与权限

- 持续守护默认开启；关闭窗口可能隐藏至系统托盘。`[guardian] continuous=0` 关闭普通 GUI 的自动重监听；`--daemon` 启动时强制开启持续守护。
- 登录自启不会主动注册，通过用户显式开启后写入 `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` 的 `Civ6_2K_Online_Fix`，命令为当前 EXE 路径加 `--daemon`。
- GUI 开启登录自启时同时开启持续守护。关闭自启不结束当前实例；`--stop` 仅请求实例退出，`--uninstall-autostart` 还移除自启项。
- 不安装 Windows 服务、驱动或计划任务。常规运行使用调用者权限（`asInvoker`）；显式 hosts 修复请求管理员权限。

### 默认配置与诊断

- `--diagnose`、`--observe-candidate` 的安装和构建预检不写入用户网络/模组配置；仍会记录本地日志。
- 普通 GUI/命令行默认不自动修改代理或 `UserOptions.txt`。如确有需要，可在同名 INI 显式设置 `[network] automatic_user_repair=1`。该选项在普通修复预检成功后尝试修改用户级配置；失败会停止会话，不启动或写入游戏进程。
- 显式网络/模组修复仅在当前进程内存中合并 `NO_PROXY`（不写入 `HKCU\Environment` 或 `ProxyOverride` 注册表），并修改 `UserOptions.txt` 的 `AutoModDownload`。
- `--watch-only` 表示不主动启动 Steam，不代表禁用游戏进程修复；自动用户配置仍由 INI 选项决定。

### 显式修复范围与备份恢复

- 点击 GUI「网络/模组修复」确认后或显式执行 `--repair-net-mods`，才进行系统级 hosts 修复和模组缓存归档。GUI 须先关闭持续守护并结束监测；CLI 须先退出已有实例。游戏运行或进程状态不可靠时拒绝执行。
- 管理员操作只处理明确以 `Civ6_2K_Online_Fix` 标记、符合限定域名和单主机记录格式的 hosts 行。不批量修改 DNS/DoH、VPN 网卡、默认路由或静态路由。无法证明归属的配置需人工审查。
- hosts 操作使用系统 PowerShell，先验证独立备份和暂存内容，再原子替换并回读；管理员授权失败、退出码异常或等待结果不确定时不继续用户级修复。
- 每次用户级修复生成独立目录 `%LOCALAPPDATA%\Firaxis Games\Sid Meier's Civilization VI\Civ6Fix-backup-*`，内含 `RESTORE.txt` 和 `UserOptions` 原文件。数据库、SQLite sidecar 和 Cache 使用同卷移动保存原件，不递归删除，不覆盖旧备份。
- hosts 备份在系统 hosts 同目录，名称带 `Civ6Fix-` 和独立随机标识。备份及原始日志可能含敏感本机配置，请勿公开。
- **不是全局事务**：操作之间可能出现部分成功；工具停止后续操作并保留备份，不自动覆盖中途新生成的文件。恢复前先关闭游戏与守护、审查差异并另存当前状态，再按 `RESTORE.txt` 恢复必要项目。不能确认恢复时请人工处理。

### 日志、诊断与联网

- 原始 JSONL 日志保存在 EXE 同目录 `logs`，失败时尝试 `%LOCALAPPDATA%\Civ6_2K_Online_Fix\logs`。GUI 在会话结束时尝试保存脱敏 TXT 到 `%LOCALAPPDATA%\Civ6_2K_Online_Fix\Feedback`。
- 原始日志、备份和 `--diagnose` 输出可能包含本机路径、PID、内存地址、哈希及代理配置；公开反馈仅使用经过检查的脱敏报告。工具不会自动上传日志或报告。
- 默认不自动检查更新；可通过 `[privacy] automatic_update_check=1` 显式开启，或手动点击检查更新。检查会使用 HTTPS 请求 GitHub API，下载会访问受允许的 GitHub 资源域名，服务端可能看到 IP、请求时间及 User-Agent。
- 下载和安装需要用户确认，保留现有签名、哈希、版本与离线自检验证；不降低更新安全边界。

## 局限性

- 仅支持源码中列出的 Windows Steam 构建；游戏更新后可能需要新增兼容配置。
- 游戏进程 Guard 仅处理已确认的本地初始化故障；显式配置修复不保证解决 2K/Steam 服务中断、网络封锁、账号问题、Mod 冲突或多人数据不同步。
- 系统 DNS/DoH、VPN 接口及路由不会自动重置；需要人工识别失效配置。
- 当前发布未做商业 Authenticode 代码签名，Windows SmartScreen 或安全软件可能显示“未知发布者”。请只从官方 Releases 下载并核对 SHA-256，不要因此关闭安全软件。
- 任何进程内修复都无法完全消除并发风险；本项目通过严格识别和失败关闭来限制风险。

## 从源码构建

优先使用 Visual Studio 2022 C++ x64 工具链（`/analyze` 与可复现链接，GitHub Actions CI 默认使用该工具链）；本机未安装 Visual Studio 时，`build.ps1` 会自动回退到 MinGW-w64 (`g++` + `windres` + `.NET Framework 4.x csc.exe`)：

```powershell
& '.\build.ps1' -Analyze
& '.\build\Civ6_2K_Online_Fix.exe' --self-test
```

产品版本的唯一来源是根目录 `version.json`。开发和发布规则见 [`docs/MAINTAINER.md`](docs/MAINTAINER.md)，安全报告见 [`SECURITY.md`](SECURITY.md)，贡献方式见 [`CONTRIBUTING.md`](CONTRIBUTING.md)。本项目现采用 [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)（`LicenseRef-MITNC-1.0`）发布；上游 `yeeesy/Civ6-2K-Online-Fix` 原有部分的 MIT 许可证声明完整保留于 [`NOTICE`](NOTICE)。

## English summary

Civ6 2K Online Fix is an unofficial Windows helper for a local OpenSSL `_Mtx_unlock` initialization failure and 2K/Mod network blockers in the Steam version of Civilization VI. Forked from and crediting **[yeeesy/Civ6-2K-Online-Fix](https://github.com/yeeesy/Civ6-2K-Online-Fix)** (and **TUcookie** for `1.0.12.72` profiles), version `2.3.2` supports verified DX11 and DX12 builds of `1.0.12.68`, `1.0.12.72`, and `1.0.12.74`, adds permanent multi-session auto-rearm, Steam restart-stub recovery (`SteamAPI_RestartAppIfNecessary`), dedicated GUI switches for continuous guarding (`持续守护`) and boot-time autostart (`开机自启`), a Windows system tray icon/menu, offers opt-in user-level proxy/AutoModDownload configuration and explicitly requested, backed-up repair of tool-marked hosts entries and mod caches; it does not automatically reset DNS/DoH/VPN interfaces or routes, exports shareable diagnostics, and builds cleanly under both MSVC and MinGW-w64. See [github.com/LelandJin/Civ6-2K-Online-Fix](https://github.com/LelandJin/Civ6-2K-Online-Fix).

**Security notice:** continuous guarding defaults on; sign-in autostart is opt-in. User configuration writes and automatic update checks default off. Explicit repair uses independent verified backups, not a global transaction. Logs are local; update requests contact GitHub. Existing fail-closed game-process checks and rearm eligibility remain unchanged. See the security section above.
