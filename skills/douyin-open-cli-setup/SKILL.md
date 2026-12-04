---
name: douyin-open-cli-setup
description: 安装、登录并使用抖音开放平台官方命令行 douyin-open-cli，让 Agent 能扫码授权、查询作品与文案、查询评论与回复、查询个人资料/关注/收藏与浏览互动历史、创建并管理 AI 分身（人设、音色、场景运行时、以分身身份发布评论或推送 AI 聊天消息、自建 Agent 代码部署）。当用户提到任何抖音相关操作——看作品数据、看评论/评论互动、查资料/粉丝数、浏览历史、抖音登录/授权/扫码、AI 分身/克隆音色，或要求安装、更新、排查 douyin-open-cli 时使用；用户说「发视频到抖音」「帮我投稿」「用抖音搜一下」时也要触发——投稿、搜索与用户身份评论自 1.0.9 起已从 CLI 下线，触发后如实说明并给出替代方案，不调用不存在的命令。本技能负责环境检查、安装引导、扫码登录流程与写操作安全确认规则；具体接口完整参数按任务路由读取 douyin-open-cli 官方 Skill 的 references 文档，不臆造命令。不用于抖音内部研发平台或第三方 CLI。
---

# douyin-open-cli 安装与使用引导

`douyin-open-cli` 是抖音开放接口的官方命令行客户端。本技能负责「从零到可用」：检查/安装 CLI → 扫码登录 → 按任务路由到官方文档。

官方 Skill `douyin-open-cli` 由 CLI 安装器自动装到 `~/.agents/skills/douyin-open-cli/`（Windows 为 `%USERPROFILE%\.agents\skills\douyin-open-cli\`），内含逐命令的完整参数文档，且随 CLI 版本一起更新。两者分工：**本技能管流程与护栏，官方文档管参数细节**，不要在本技能里复制或改写官方参数表。

## 能力版本说明（适配基线：1.0.9，2026-12-04）

CLI 迭代很快且会下线能力，能力清单以本次 `douyin-open-cli -h` 和官方文档为准。相对早期版本的已知变化：

- **已下线**（不要调用，也不要用其他命令变通冒充）：投稿与上传（`video publish` / `video upload` / `video upload-image`）、搜索（`search` 整组）、用户身份评论（`comment create` / `comment reply`）、搜索历史（`history search`）。用户要求这些操作时，如实说明当前版本已移除，建议手动完成。
- **新增的写操作**（均属分身/自建域，动手前必须先读官方 `references/avatar.md`）：`avatar comment create`（以分身身份发布评论或回复）、`avatar message send`（向 AI 聊天推送分身消息）。
- 官方 references 中已不存在的文件（如曾经的 `video/publish.md`、`search.md`）即对应能力已移除的信号。

发现实际版本或文档与本基线不一致时：以实测为准核对命令，再如实向用户说明变化。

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
4. 登录会申请**全部默认 scope**（资料、分身管理与分身评论/音色、粉丝数、关注与好友、观看与互动历史等，1.0.9 为 16 项，随版本变化）。向用户说明授权范围，由用户自主决定。
5. 沙箱环境无法写入系统凭据存储时，用 `DOUYIN_OPEN_CLI_AUTH_DIR`（绝对路径）指定可写目录，begin/complete/业务命令全程复用同一目录；该目录含未加密凭据，不得提交到仓库或共享。

## 第 2 步：按任务路由到官方文档

处理复杂任务前，先读官方 Skill 对应的参考文档（路径基于官方 Skill 安装目录）：

| 用户任务 | 读官方文档 |
| --- | --- |
| 登录 / 授权状态 / 退出 | `references/auth.md` |
| 查作品 / 作品文案 | `references/video/read.md` |
| 评论与回复查询 | `references/comment.md` |
| 个人资料 / 喜欢 / 收藏 / 关注 | `references/user.md` |
| 观看 / 评论 / 直播历史 | `references/history.md` |
| AI 分身（创建/人设/音色/场景/分身评论/分身消息/自建 Agent） | `references/avatar.md` |
| CLI 更新 / 帮助体系 | `references/cli.md` |

路由规则：

- 执行任何命令前先 `douyin-open-cli <命令> -h` 核对参数名，不凭记忆或旧文档臆造 flag。
- 官方文档与实际 `-h` 输出不一致时，以本次实际安装的 help 为准（版本更新频繁，文档可能滞后一版）。
- `avatar` / `high-code-avatar` 流程复杂（法律协议确认、场景运行时切换、异步部署状态机），**必须先读 `references/avatar.md` 再动手**，不要只凭速查经验操作。

## 常用命令速查（已对 1.0.9 实测验证）

只读操作：

```sh
douyin-open-cli auth status
douyin-open-cli video list --count 10                          # 1-30，默认 20
douyin-open-cli video get --video-id 123
douyin-open-cli video text --video-id 123
douyin-open-cli comment list --video-id 123 --page-size 20     # 1-50，默认 20
douyin-open-cli comment reply-list --video-id 123 --comment-id 456
douyin-open-cli user profile
douyin-open-cli user follower-count
douyin-open-cli history video --count 20
```

写操作（全部要求 `--yes`，且必须先走「写操作三闸门」；均属分身域，执行前先读官方 `references/avatar.md`）：

```sh
# 以分身身份发布评论；回复时 --comment 里加 level、comment_id，二级及更深回复再加 parent_id
douyin-open-cli avatar comment create --comment '{"video_id":123}' --comment-text '用户确认的正文' --yes
# 向分身已开通的 AI 聊天场景推送消息；--biz-id 固定为 format
douyin-open-cli avatar message send --biz-id format --user-id 456 --content '[{"type":0,"content":"用户确认的消息","multi_content":[]}]' --yes
```

速查之外的命令（分身创建/人设/音色/场景、自建 Agent 代码上传与发布、history 其他分类等）一律先 `-h` 查参数，完整请求字段读官方文档。`--comment` 的 level/comment_id/parent_id 规则与 `--content` 的 FORMAT 结构以 `references/avatar.md` 为准；`--output` 仅支持 json。

## 写操作三闸门（强制）

1. **方案确认**：执行前向用户列出目标作品/接收用户、使用哪个分身、最终完整正文等关键信息，等待明确确认。笼统的「帮我回个评论」只授权拟方案，不授权发送；`--yes` 是执行开关，不代替用户确认。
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
