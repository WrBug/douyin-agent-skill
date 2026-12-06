# douyin-open-cli-setup

给 AI Agent 用的 [douyin-open-cli](https://open.douyin.com)（抖音开放平台官方命令行）**社区引导技能**。

安装官方 CLI 后，Agent 只拿到了一堆命令；本技能让 Agent 真正"会用"：

- **从零引导**：自动检查 CLI 与官方文档是否在位，不在位就按平台（macOS / Linux / Windows）走官方安装脚本；
- **扫码登录流程**：`--begin` / `--complete` 非阻塞授权、二维码展示规则、`AUTH_REQUIRED` 判断；
- **任务路由**：作品列表与文案、收藏作品查询等任务按需读取官方 Skill 的 references 参数文档，不凭记忆臆造命令；
- **opencli 能力恢复层**：官方 CLI 持续收缩（投稿、评论、搜索、资料、分身相继下线），本技能把已下线能力路由到 [opencli](https://github.com/jackwener/opencli) 的浏览器会话命令（含本组织维护的 [douyin-pro 插件](https://github.com/WrBug/opencli-plugin-douyin-pro)），恢复投稿定时发布、评论读写、用户搜索、粉丝数、点赞/关注列表；
- **能力变化追踪**：CLI 每个版本的变化都会实测核对并如实告知（当前基线 1.0.12）；
- **安全护栏**：写操作三闸门（方案确认 → `--dry-run` 可选 → `--yes` 显式执行）、错误码处理表、凭据与二维码保护规则，同样约束 opencli 写命令。

## 与官方 Skill 的关系

| | 本技能（`douyin-open-cli-setup`） | 官方 Skill（`douyin-open-cli`） |
| --- | --- | --- |
| 来源 | 社区维护（本仓库） | 随 CLI 安装器自动安装、随版本更新 |
| 职责 | 触发、安装引导、登录流程、路由、安全护栏 | 逐命令完整参数与请求字段文档 |
| 更新频率 | 低（只固化稳定流程） | 高（CLI 每个版本同步重生成） |

实测官方 CLI 更新很勤且持续下线能力（当天 1.0.4 → 1.0.6 → 1.0.9 → 1.0.12：投稿、搜索、用户评论先被移除，随后评论查询、历史、资料接口与 AI 分身全套也移除，默认 scope 缩至 3 项），参数文档随版本同步重生成。所以本技能**故意不复制参数表**，只固化流程与护栏并标注适配基线（当前 **1.0.12**），参数细节交给 `help` 与官方文档；能力下线时如实告知用户，不臆造命令。两者配合使用，不相互替代。

## 安装

**前置**：Node.js 22.20+（方式一）或 git（方式二）。

方式一，skills CLI（自动识别本机 Agent 并可选择目标）：

```sh
npx skills add WrBug/douyin-agent-skill
```

方式二，git clone 手动安装到用户级 Skill 目录：

```sh
git clone https://github.com/WrBug/douyin-agent-skill.git
mkdir -p ~/.agents/skills
cp -R douyin-agent-skill/skills/douyin-open-cli-setup ~/.agents/skills/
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

- 「看看我最新 10 个作品」
- 「把这条作品的文案提取出来」
- 「查一下我的收藏列表」
- 「抖音 CLI 登录一下 / 检查抖音登录状态」
- 「帮我把这个视频发到抖音」→ 触发后如实告知：投稿能力自 1.0.9 起已从 CLI 下线，建议手动发布
- 「帮我回评论 / 创建 AI 分身」→ 触发后如实告知：评论查询与 AI 分身能力自 1.0.12 起已从 CLI 下线

## 安全须知

- 首次登录会申请**全部默认 scope**（1.0.12 仅 3 项：user_info、user.video.engagement.records、user.video.list.info，随版本变化），请确认知悉后再扫码。
- CLI 当前版本已无业务写操作；历史版本的写操作护栏（方案确认 → `--dry-run` 可选 → `--yes` 显式执行）在 Skill 中保留，以防能力恢复。
- 登录二维码是短期授权凭证，不要截图外传；凭据保存在本机（macOS Keychain / Windows DPAPI / Linux 用户文件）。
- 官方 CLI 在 macOS/Linux 上每 24 小时自动检测新版本并静默升级；Windows 需手动重跑安装脚本更新。

## License

[MIT](LICENSE)
