---
name: douyin-open-cli-setup
description: 安装并使用抖音开放平台命令行的两条链路——官方 douyin-open-cli（扫码授权、作品与文案、收藏、版本管理的残余能力）和 opencli 浏览器插件（恢复投稿与定时发布、评论读取与发布、搜索、资料、点赞关注列表等已下线能力），让 Agent 能完整操作抖音。当用户提到任何抖音相关操作——发视频/投稿、看作品数据、看评论/回评论、搜抖音、查资料/粉丝数、抖音登录/授权/扫码、安装/更新/排查 douyin-open-cli 或 opencli——时使用；AI 分身自 1.0.12 下线且网页端无入口，相关请求触发后如实说明无法恢复。本技能负责环境检查、两条链路的安装引导、登录流程与写操作安全确认规则；具体参数按任务路由读取 douyin-open-cli 官方 Skill 的 references 文档与 opencli 帮助，不臆造命令。不用于抖音内部研发平台或第三方 CLI。
---

# douyin-open-cli 安装与使用引导

`douyin-open-cli` 是抖音开放接口的官方命令行客户端。本技能负责「从零到可用」：检查/安装 CLI → 扫码登录 → 按任务路由到官方文档。

官方 Skill `douyin-open-cli` 由 CLI 安装器自动装到 `~/.agents/skills/douyin-open-cli/`（Windows 为 `%USERPROFILE%\.agents\skills\douyin-open-cli\`），内含逐命令的完整参数文档，且随 CLI 版本一起更新。两者分工：**本技能管流程与护栏，官方文档管参数细节**，不要在本技能里复制或改写官方参数表。

## 能力版本说明（适配基线：1.0.12，2026-12-05）

CLI 迭代很快且持续下线能力，能力清单以本次 `douyin-open-cli -h` 和官方文档为准。已知变化：

- **1.0.9 下线**：投稿与上传（`video publish` / `video upload` / `video upload-image`）、搜索（`search` 整组）、用户身份评论（`comment create` / `comment reply`）、搜索历史（`history search`）。
- **1.0.12 下线**：AI 分身全套（`avatar` / `high-code-avatar` 整组，含分身评论、分身消息、人设、音色、场景、自建 Agent）、评论查询（`comment` 整组）、观看/直播/评论历史（`history` 整组）、多数资料接口（`user profile` / `likes` / `mutuals` / `following` / `follower-count`）、`video get`。
- **当前能力**：`auth`（扫码登录/状态/退出）、`video list` / `video text` / `video parse`（作品列表与文案）、`user favorites`（收藏作品）、`self update`（版本管理）；默认 scope 缩减为 3 项（user_info、user.video.engagement.records、user.video.list.info）。
- 当前版本已无业务写操作；官方 references 只剩 `auth.md`、`cli.md`、`user.md`、`video/read.md`，缺失的文件即对应能力已移除。
- **维护状态（2026-12-05 起）**：官方 CLI 已进入收缩/不维护状态（三天内从 46 条命令缩至 9 条）。已下线能力的恢复方案见下方「opencli 能力恢复层」；对官方 CLI 的适配基线仍为 1.0.12。

发现实际版本或文档与本基线不一致时：以实测为准核对命令，再如实向用户说明变化。

## opencli 能力恢复层（浏览器会话）

官方 CLI 之外，[opencli](https://github.com/jackwener/opencli) 通过你已登录的 Chrome 会话驱动抖音网页（创作者中心 + www），配合本组织维护的 `douyin-pro` 插件恢复老版本 CLI 的绝大部分能力。两条链路并存：**官方 CLI 能做的（作品/文案/收藏/版本管理）优先用官方 CLI，其余一律走 opencli**。

前置检查与安装：

```sh
command -v opencli || npm install -g @jackwener/opencli        # Node >= 20.18.1
opencli doctor                                                  # 检查浏览器桥接扩展与守护进程
opencli plugin install github:WrBug/opencli-plugin-douyin-pro  # 本组织维护的评论/资料扩展命令
```

首次使用需要用户在绑定的 Chrome 里登录 `www.douyin.com` 与 `creator.douyin.com`（`opencli douyin login` 可辅助）。桥接扩展未装或会话无效时命令抛 `AuthRequiredError`——按 `opencli doctor` 输出引导用户处理，不要反复重试。

常用命令速查（执行前先 `<命令> -h` 核对；🧪 为实验性命令，首次使用用小 limit 试跑）：

| 用户任务 | opencli 命令 |
| --- | --- |
| 投稿 / 定时发布 / 草稿 / 修改删除 | `douyin draft`、`douyin publish --schedule`、`douyin update`、`douyin delete` |
| 作品与数据 | `douyin videos`、`douyin stats`、`douyin detail` |
| 评论读取 | `douyin comments`、`douyin comment-replies` 🧪 |
| 评论写入（真实生效） | `douyin comment-post`、`douyin comment-reply` 🧪 |
| 搜索 | `douyin search`（视频）、`douyin user-search` 🧪（用户） |
| 资料 | `douyin profile`、`douyin follower-count`、`douyin likes` 🧪、`douyin following` 🧪 |
| 登录辅助 | `opencli douyin login` |

安全约束：opencli 操作的是用户真实账号会话。所有写命令（comment-post/comment-reply/publish/update/delete）执行前必须走「写操作三闸门」；高频自动化会触发抖音风控（限流/验证码/账号限制），保持人类节奏，不做批量循环调用。

AI 分身（avatar/音色/人设/场景/自建 Agent）为 App 内功能，网页端无入口，**两条链路都无法恢复**；相关请求如实说明。

## 第 0 步：环境检查

依次检查，缺什么补什么：

1. CLI 是否存在：`command -v douyin-open-cli`，存在则再看 `douyin-open-cli --version`。
2. 官方 Skill 文档是否在：`ls ~/.agents/skills/douyin-open-cli/references/`。

- CLI 缺失 → 按[安装指引](references/install.md)安装。`install.sh` / `install.ps1` 会连同官方 Skill 一起装好，装完回到本步验证。
- CLI 在但官方文档缺失 → 运行 `douyin-open-cli self update` 或按安装指引重装补齐（安装器管理的安装会自动刷新文档）；等待期间用 `-h` 逐层查看帮助代替文档。

## 第 1 步：登录与授权

先 `douyin-open-cli auth status` 判断：已登录且覆盖本次任务的 scope 就直接继续；只有收到 `AUTH_REQUIRED` 时才引导登录，不因任意接口报错要求重登。

登录命令：人类终端直接用 `douyin-open-cli auth login`（阻塞等扫码）；Agent 用非阻塞流程：

```sh
douyin-open-cli auth login --begin     # 返回 qr_image_path、expires_at、retry_after_seconds
douyin-open-cli auth login --complete  # 按 retry_after_seconds 串行轮询，不并发
```

二维码展示与完成规则（完整流程以官方 `references/auth.md` 为准）：

1. 在发给用户的**消息正文**中先展示提示文案，再用 Markdown 图片语法嵌入 `data.qr_image_path` 的 PNG（Windows 路径用正斜杠）。宿主不能渲染本地文件时，用宿主的附件/产物通道上传同一张 PNG 后展示；仍失败才退回 `verification_url` 文字链接并说明二维码未能展示。
2. 等用户回复「已确认」后才开始轮询；`pending` 不算登录成功，不重复请码、不删除有效二维码。`--begin` 返回 `status=success` 表示复用已有登录态，无需扫码。
3. 只把二维码展示给发起登录的用户，不公开传播；成功后不再引用旧二维码路径。
4. 登录会申请**全部默认 scope**（1.0.12 仅 3 项：user_info、user.video.engagement.records、user.video.list.info，随版本变化）。向用户说明授权范围，由用户自主决定。
5. 沙箱环境无法写入系统凭据存储时，用 `DOUYIN_OPEN_CLI_AUTH_DIR`（绝对路径）指定可写目录，begin/complete/业务命令全程复用同一目录；该目录含未加密凭据，不得提交到仓库或共享。

## 第 2 步：按任务路由到官方文档

处理复杂任务前，先读官方 Skill 对应的参考文档（路径基于官方 Skill 安装目录）：

| 用户任务 | 读官方文档 |
| --- | --- |
| 登录 / 授权状态 / 退出 | `references/auth.md` |
| 查作品 / 作品文案 | `references/video/read.md` |
| 收藏作品 | `references/user.md` |
| CLI 更新 / 帮助体系 | `references/cli.md` |

路由规则：

- 执行任何命令前先 `douyin-open-cli <命令> -h` 核对参数名，不凭记忆或旧文档臆造 flag。
- 官方文档与实际 `-h` 输出不一致时，以本次实际安装的 help 为准（版本更新频繁，文档可能滞后一版）。
- 已下线能力的文档文件已从官方 references 移除（如 `comment.md`、`avatar.md`、`search.md`、`video/publish.md`）；不要引用不存在的文件。这些能力的执行转「opencli 能力恢复层」，AI 分身除外。

## 常用命令速查（已对 1.0.12 实测验证）

只读操作：

```sh
douyin-open-cli auth status
douyin-open-cli video list --count 10                          # 1-30，默认 20
douyin-open-cli video text --video-id 123
douyin-open-cli user favorites --count 20
douyin-open-cli self update --check                            # 只查版本，不升级
```

当前版本已无业务写操作（投稿、评论等写命令已全部移除，见「能力版本说明」）；如未来版本恢复写能力，仍须遵守下方三闸门。速查之外的命令一律先 `-h` 查参数，完整请求字段读官方文档；`--output` 仅支持 json。

## 写操作三闸门（强制）

当前版本（1.0.12）无业务写命令，以下规则保留用于管理类操作及未来版本能力恢复：

1. **方案确认**：执行任何有副作用的操作前，向用户列出目标与内容关键信息，等待明确确认。笼统的授权不等于对具体操作的确认；`--yes` 是执行开关，不代替用户确认。
2. **可选预览**：`--dry-run` 只做本地参数预览，不联网、不证明服务端接受参数，不是必经步骤。
3. **显式执行**：用户确认后才加 `--yes` 发送。

## 错误处理速查

CLI 结果恒为 JSON（stdout），`ok:false` 时按 `error.code` 处理：

| 错误码 | 含义与处理 |
| --- | --- |
| `AUTH_REQUIRED` | 无有效登录或票据过期；引导第 1 步登录 |
| `AUTH_REFRESH_FAILED` | 续期未完成，请求未发送；临时故障稍后重试，持续失败引导重登 |
| `CONFIRMATION_REQUIRED` | 写操作缺 `--yes`；先取得用户确认再补，不要在未确认时自动补发 |
| `INVALID_ARGUMENT` | 参数错误；用 `-h` 核对后修正，不重复发送 |
| `REQUEST_TIMEOUT` / `WRITE_OUTCOME_UNKNOWN` | 写请求结果不确定：先查询实际状态（如 `video list`）核实，核实前不自动重发；确认未发送才可重试 |
| `ok:false` 但 `data` 有内容 | 服务端返回内容在 `data` 里，保留为排查证据，不要忽略 |

其他约定：面向用户用自然语言转述结果，不贴原始 JSON、内部标识和状态码；写超时先核对再行动，不盲目重试；实验性接口或已申请 scope 不代表正式授权成功，以服务端实际返回为准。

## 安全底线

- 不打印、记录或分享 token、私钥、完整认证请求；不使用 `--debug-unsafe`；`--debug` 输出仍可能含用户数据，谨慎外发。
- 二维码与凭据不公开传播；不把含凭据的目录提交到仓库。
- 版本机制：macOS/Linux 每 24 小时自动检测新版本并静默升级（提示在 stderr，不影响 stdout 业务结果）；Windows 不支持自升级，需重跑 `install.ps1 -Force -AddToPath`。`DOUYIN_OPEN_CLI_NO_UPDATE_CHECK` 已不再生效，不要建议用户设置它。
