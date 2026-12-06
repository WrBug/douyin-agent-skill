---
name: douyin-open-cli-setup
description: 用 opencli 浏览器会话操作抖音：投稿与定时发布、草稿、作品与数据分析、评论读取与发布、搜索内容与用户、资料与粉丝数、点赞关注列表、账号登录辅助。当用户提到任何抖音相关操作——发视频/投稿、看作品数据、看评论/回评论、搜抖音、查资料/粉丝数、点赞关注列表、安装/更新/排查 opencli 或 douyin 命令——时使用；AI 分身为 App 内功能网页端无入口，相关请求如实说明无法实现。本技能负责环境检查（opencli + 浏览器桥接 + douyin-pro 插件）、登录引导与写操作安全确认规则；具体参数以各命令 -h 与官方文档为准，不臆造命令。不用于抖音内部研发平台。
---

# 抖音命令行操作（opencli 浏览器会话）

`opencli`（https://github.com/jackwener/opencli）通过你已登录的 Chrome 会话驱动抖音网页（创作者中心 `creator.douyin.com` + 主站 `www.douyin.com`），配合内置 `douyin` 适配器与本组织维护的 `douyin-pro` 插件，覆盖抖音操作的绝大部分能力。

历史背景：抖音官方命令行 douyin-open-cli 已停止维护并大幅收缩（三天内 46 条命令缩至 9 条），2026-12-06 起本机已移除官方 CLI，统一走 opencli 单链路。AI 分身（avatar/音色/人设/场景/自建 Agent）是 App 内功能，网页端无入口，**任何方案都无法恢复**；相关请求如实说明。

## 第 0 步：环境检查

依次检查，缺什么补什么：

```sh
command -v opencli || npm install -g @jackwener/opencli    # Node >= 20.18.1
opencli doctor                                              # 扩展与守护进程连通性
opencli plugin list | grep douyin-pro || opencli plugin install github:WrBug/opencli-plugin-douyin-pro
```

`doctor` 显示 `extensionConnected: false` 时：确认 Chrome 正在运行、OpenCLI 桥接扩展已启用（Chrome Web Store 装 OpenCLI，或从 GitHub Releases 加载解压）。守护进程随任意浏览器命令自动启动，无需手动管理；扩展装好后不必重启 opencli。

## 登录（浏览器会话，无需扫码）

opencli 复用 Chrome 的登录态，不走账号密码：

1. 让用户在绑定的 Chrome 里登录 `creator.douyin.com`（投稿/作品/数据）与 `www.douyin.com`（评论/搜索/点赞关注），两个站点都要。
2. `opencli douyin login` 可打开登录页并等待会话生效。
3. 命令抛 `AUTH_REQUIRED` 时按上面步骤引导登录。**同一会话高频调用会触发抖音风控**（登录门/滑块/限流）——遇到即停止，让用户在 Chrome 里人工完成验证后再继续，不要重试或换会话绕过。

## 命令速查

执行前先 `opencli <命令> -h` 核对参数，不凭记忆臆造 flag。

投稿与作品（内置适配器，creator.douyin.com）：

| 任务 | 命令 |
| --- | --- |
| 上传存草稿 | `opencli douyin draft ./video.mp4 --title '标题' --caption '#话题 文案'` |
| 定时发布 | `opencli douyin publish ./video.mp4 --title '标题' --schedule '2026-04-08T12:00:00+09:00'`（2 小时后至 14 天内） |
| 作品列表 | `opencli douyin videos --limit 10`（`--status published/reviewing/scheduled`） |
| 作品数据/详情 | `opencli douyin stats`、`opencli douyin detail <id或分享链接>` |
| 改文案/改时间/删除 | `opencli douyin update <id>`、`opencli douyin delete <id>` |
| 发布辅助 | `douyin collections`、`douyin activities`、`douyin location '地点'`、`douyin hashtag search|suggest|hot` |
| 账号信息/登录 | `opencli douyin profile`、`opencli douyin login` |
| 视频搜索 | `opencli douyin search '关键词' --limit 5` |

douyin-pro 插件（本组织维护，github.com/WrBug/opencli-plugin-douyin-pro）：

| 任务 | 命令 |
| --- | --- |
| 评论列表 | `opencli douyin comments --video <id> --limit 20` |
| 评论的回复 | `opencli douyin comment-replies --video <id> --comment-id <cid>` |
| 发布评论（真实写入） | `opencli douyin comment-post --video <id> --text '...'` |
| 回复指定评论（真实写入） | `opencli douyin comment-reply --video <id> --nickname <昵称> --snippet <片段> --text '...'` |
| 粉丝数/获赞总数 | `opencli douyin follower-count` |
| 点赞过的作品 | `opencli douyin likes --limit 20` |
| 关注列表 | `opencli douyin following --limit 20` |
| 用户搜索 | `opencli douyin user-search --keyword '关键词' --limit 10` |

## 写操作三闸门（强制）

comment-post / comment-reply / draft / publish / update / delete 都是**真实写入**用户账号：

1. **方案确认**：执行前列出目标（视频/评论/用户）、完整文案、发布时间等关键信息，等待用户明确确认。`--yes` 是执行开关，不代替确认；笼统的「帮我发一下」只授权拟方案。
2. **可选预览**：`--dry-run` 只做本地预览，不联网。
3. **显式执行**：确认后才发送。失败信息可能含「已接受但未验证」语义——先查询核实再决定是否重试，绝不自动重发（重复评论/重复投稿无法自动撤回）。

## 风控与安全底线

- 保持人类节奏：命令间留间隔，不做批量循环调用；连续高频会触发登录门/滑块/限流。
- 触发风控即停止并交还用户人工处理，不绕过验证。
- 不打印、记录 Cookie、token 或页面凭据；不使用 `--debug-unsafe`。
- 浏览器会话即账号本体：不在公共或不受信机器上安装桥接扩展。
- 观看/直播/评论历史：网页端无对应页面，无法实现；用户要求时如实说明。
- 结果面向用户用自然语言转述，不贴原始 JSON、内部标识和状态码。

## 错误处理速查

opencli 结果为 JSON（`ok:false` 时读 `error.code`）：

| 错误码 | 处理 |
| --- | --- |
| `AUTH_REQUIRED` | 浏览器未登录目标站点；引导第「登录」节流程 |
| `COMMAND_EXEC` | 页面请求或 UI 操作失败；读 message 与 hint，检查登录态后重试一次，仍失败如实报告 |
| `EMPTY_RESULT` | 页面渲染无结果；可能是搜索无命中、评论关闭或被风控拦成骨架页，按 hint 判断 |
| `ARGUMENT_ERROR` | 参数错误；`-h` 核对后修正 |

浏览器桥接错误（如 `Make sure Chrome or Chromium is open`）：Chrome 未运行或扩展未装/未启用，按第 0 步处理。
