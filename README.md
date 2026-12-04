# douyin-open-cli-setup

给 AI Agent 用的 [douyin-open-cli](https://open.douyin.com)（抖音开放平台官方命令行）**社区引导技能**。

安装官方 CLI 后，Agent 只拿到了一堆命令；本技能让 Agent 真正"会用"：

- **从零引导**：自动检查 CLI 与官方文档是否在位，不在位就按平台（macOS / Linux / Windows）走官方安装脚本；
- **扫码登录流程**：`--begin` / `--complete` 非阻塞授权、二维码展示规则、`AUTH_REQUIRED` 判断；
- **任务路由**：投稿、评论、搜索、资料、历史、AI 分身等任务按需读取官方 Skill 的 references 参数文档，不凭记忆臆造命令；
- **安全护栏**：写操作三闸门（方案确认 → `--dry-run` 可选 → `--yes` 显式执行）、错误码处理表、凭据与二维码保护规则。

## 与官方 Skill 的关系

| | 本技能（`douyin-open-cli-setup`） | 官方 Skill（`douyin-open-cli`） |
| --- | --- | --- |
| 来源 | 社区维护（本仓库） | 随 CLI 安装器自动安装、随版本更新 |
| 职责 | 触发、安装引导、登录流程、路由、安全护栏 | 逐命令完整参数与请求字段文档 |
| 更新频率 | 低（只固化稳定流程） | 高（CLI 每个版本同步重生成） |

实测官方 CLI 更新很勤（一天内 1.0.4 → 1.0.6，参数文档同步重生成），所以本技能**故意不复制参数表**，只固化流程与护栏，参数细节交给 `help` 与官方文档，避免过期误导。两者配合使用，不相互替代。

## 安装

**前置**：Node.js 22.20+（方式一）或 git（方式二）。

方式一，skills CLI（自动识别本机 Agent 并可选择目标）：

```sh
npx skills add WrBug/douyin-open-cli-skill
```

方式二，git clone 手动安装到用户级 Skill 目录：

```sh
git clone https://github.com/WrBug/douyin-open-cli-skill.git
mkdir -p ~/.agents/skills
cp -R douyin-open-cli-skill/skills/douyin-open-cli-setup ~/.agents/skills/
```

## 安装 douyin-open-cli（前置依赖）

macOS / Linux：

```sh
tmp_dir="$(mktemp -d)"
curl --fail --location --proto '=https' --proto-redir '=https' \
  'https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/install.sh' \
  --output "$tmp_dir/install.sh" &&
sh "$tmp_dir/install.sh"
```

Windows（PowerShell 5.1 / 7）：

```powershell
$installer = Join-Path $env:TEMP "douyin-open-cli-install.ps1"
Invoke-WebRequest -UseBasicParsing `
  "https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/install.ps1" `
  -OutFile $installer
powershell.exe -NoProfile -ExecutionPolicy Bypass -File $installer -AddToPath
```

装完可用 `douyin-open-cli --version` 验证。更多细节（自定义目录、更新、卸载）见 [references/install.md](skills/douyin-open-cli-setup/references/install.md)。

## 使用示例

装好后对 Agent 说：

- 「帮我投稿 /tmp/demo.mp4 到抖音，文案是……」
- 「看看我最新 10 个作品，总结一下评论里的反馈」
- 「用抖音搜一下 XXX 最近半年的热门视频」
- 「抖音 CLI 登录一下 / 检查抖音登录状态」
- 「帮我创建一个抖音 AI 分身」

## 安全须知

- 首次登录会申请**全部默认 scope**（投稿、评论、搜索、资料、浏览历史、分身管理等），请确认知悉后再扫码。
- 写操作（上传/投稿/评论）默认要求 Agent 先展示完整方案、经你确认后才带 `--yes` 执行；`--dry-run` 只做本地预览。
- 登录二维码是短期授权凭证，不要截图外传；凭据保存在本机（macOS Keychain / Windows DPAPI / Linux 用户文件）。
- 官方 CLI 在 macOS/Linux 上每 24 小时自动检测新版本并静默升级；Windows 需手动重跑安装脚本更新。

## License

[MIT](LICENSE)
