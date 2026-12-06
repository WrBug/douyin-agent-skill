> **本机现状（2026-12-06）**：官方 douyin-open-cli 已移除，日常操作统一走 opencli（见 SKILL.md）。本指引仅在需要重新引入官方 CLI 时使用。

# douyin-open-cli 安装指引

官方安装脚本会同时安装两样东西：CLI 二进制和官方 Agent Skill。安装来源为抖音开放平台发行 CDN（`https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/`），版本信息来自 `open.douyin.com`。

## macOS / Linux

```sh
tmp_dir="$(mktemp -d)"
curl --fail --location --proto '=https' --proto-redir '=https' \
  'https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/install.sh' \
  --output "$tmp_dir/install.sh" &&
sh "$tmp_dir/install.sh"
```

默认位置：

- CLI：`~/.local/bin/douyin-open-cli`
- 官方 Skill：`~/.agents/skills/douyin-open-cli/`

命令找不到时把 `~/.local/bin` 加入 PATH 并写入 shell 配置文件永久生效：

```sh
export PATH="$HOME/.local/bin:$PATH"
```

支持 Intel/AMD 与 ARM64，脚本自动识别。需要自定义安装目录时用 `--bin-dir` 和 `--skills-dir`；从本地目录离线安装用 `--archive-dir PATH`（替代下载）。

## Windows

需要 PowerShell 5.1 或 7，无需管理员权限和 Node.js：

```powershell
$installer = Join-Path $env:TEMP "douyin-open-cli-install.ps1"
Invoke-WebRequest -UseBasicParsing `
  "https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/install.ps1" `
  -OutFile $installer
powershell.exe -NoProfile -ExecutionPolicy Bypass -File $installer -AddToPath
```

默认位置：

- CLI：`%LOCALAPPDATA%\douyin-open-cli\bin\douyin-open-cli.exe`
- 官方 Skill：`%USERPROFILE%\.agents\skills\douyin-open-cli\`

参数说明：

- `-AddToPath`：仅追加用户级 PATH，不改系统 PATH；不传则用完整路径调用（当前目录用 `& .\douyin-open-cli.exe`）。
- `-SkillsDir`：按宿主 Agent 的约定指定 Skill 目录（如 Codex 用 `"$HOME\.codex\skills"`；设置了 `CODEX_HOME` 时用其下 `skills`）。
- `-BinDir` / `-BaseUrl` / `-ArchiveDir` / `-Force`：自定义二进制目录、发行源、离线安装、强制覆盖（只覆盖安装器管理的文件）。

若组织策略阻止运行脚本，按策略走手动安装，不要修改组织策略。

## 安装后验证

```sh
douyin-open-cli --version       # 应输出版本号
douyin-open-cli -h              # 应列出 auth/video/search/comment/user/history/avatar/high-code-avatar/self
ls ~/.agents/skills/douyin-open-cli/references/   # 官方参数文档（Windows 路径见上）
```

## 更新

- `douyin-open-cli self update --check`：只查询最新版本，不替换文件。
- `douyin-open-cli self update`：立即更新安装器管理的 CLI 与 Skill。
- 自动机制：macOS/Linux 普通命令每 24 小时检测一次，发现新版自动升级并以新版执行原命令；升级提示在 stderr，stdout 仍是业务结果。**Windows 不支持自升级**，重新执行 `install.ps1 -Force -AddToPath`（沿用首次安装的 `-BinDir`、`-SkillsDir`）。
- 自定义目录安装的，更新时传相同目录参数。
- `DOUYIN_OPEN_CLI_NO_UPDATE_CHECK` 已不再关闭检测，设置它无效。

## 卸载

1. `douyin-open-cli auth logout` 清除登录态（凭据存于 macOS Keychain / Windows 注册表（DPAPI） / Linux 用户文件）。
2. 删除二进制、官方 Skill 目录和安装凭据文件 `.douyin-open-cli-install`（位于二进制同目录）。
3. 删除配置目录：macOS `~/Library/Application Support/douyin-open-cli`；Windows `%APPDATA%\douyin-open-cli`；Linux `~/.config/douyin-open-cli`（或 `$XDG_CONFIG_HOME` 下）。
4. 若改过 PATH，移除对应条目。

## 来源与安全说明

- 安装脚本与发行包来自同一 CDN 前缀，SHA256 校验清单与安装包同源：校验能防传输损坏，**不能独立证明来源可信**。
- 脚本行为可审计：`install.sh` 仅下载、校验、解压并放置文件到上述目录，不修改 shell 配置文件；Windows 脚本在传 `-AddToPath` 时仅追加用户级 PATH。
- CLI 运行期会在配置目录写入 `update-state.json` 与 `telemetry/installation-id`（安装标识）；离线不阻止已安装 CLI 的业务使用。
