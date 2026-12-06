# douyin-open-cli-setup

给 AI Agent 用的抖音**命令行操作技能**：通过 [opencli](https://github.com/jackwener/opencli) 的浏览器会话（你已登录的 Chrome）完整操作抖音——投稿与定时发布、草稿、作品与数据分析、评论读取与发布、搜索、资料与粉丝数、点赞关注列表。

> 背景：抖音官方命令行 douyin-open-cli 已停止维护（三天内 46 条命令收缩到 9 条，投稿/评论/搜索/资料/分身相继下线），本机已于 2026-12-06 移除。本技能因此转为 opencli 单链路方案；技能名保留原名以兼容已装用户。

## 能力覆盖

| 能力 | 命令（opencli） | 来源 |
| --- | --- | --- |
| 投稿/定时发布/草稿/改删 | `douyin publish` / `draft` / `update` / `delete` | opencli 内置 |
| 作品列表/数据/详情 | `douyin videos` / `stats` / `detail` | opencli 内置 |
| 视频搜索 | `douyin search` | opencli 内置 |
| 评论读取 | `douyin comments` / `comment-replies` | [douyin-pro 插件](https://github.com/WrBug/opencli-plugin-douyin-pro) |
| 评论发布/回复 | `douyin comment-post` / `comment-reply` | douyin-pro 插件 |
| 粉丝数/点赞/关注 | `douyin follower-count` / `likes` / `following` | douyin-pro 插件 |
| 用户搜索 | `douyin user-search` | douyin-pro 插件 |
| 账号信息/登录 | `douyin profile` / `douyin login` | opencli 内置 |
| AI 分身 | ❌ App 内功能，网页端无入口，无法恢复 | — |

## 安装

**前置**：Chrome（登录抖音用）、Node.js ≥ 20.18.1。

```sh
# 1. Skill 本体（本仓库）
npx skills add WrBug/douyin-agent-skill
# 或手动：
git clone https://github.com/WrBug/douyin-agent-skill.git
mkdir -p ~/.agents/skills
cp -R douyin-agent-skill/skills/douyin-open-cli-setup ~/.agents/skills/

# 2. opencli 主程序
npm install -g @jackwener/opencli

# 3. 浏览器桥接扩展（Chrome Web Store 装 OpenCLI，或 Releases 下载解压加载）
#    验证：
opencli doctor

# 4. 抖音扩展命令插件
opencli plugin install github:WrBug/opencli-plugin-douyin-pro
```

然后在 Chrome 里登录 `creator.douyin.com` 与 `www.douyin.com`（`opencli douyin login` 可辅助），即可对 Agent 说人话操作抖音。

## 使用示例

- 「帮我把 /tmp/demo.mp4 投稿到抖音，明天中午 12 点发，文案是……」
- 「看看我最新 10 个作品的数据」
- 「看看这条视频下大家在评论什么：<链接>」
- 「用抖音搜一下 XXX，看看有哪些相关账号」
- 「帮我把这个视频发到抖音」→ Agent 拟完整方案（文件/标题/时间）→ 你确认后执行

## 安全须知

- 所有写操作（投稿/评论/删除）**真实生效**：Agent 会先展示完整方案，经你确认后才执行。
- 自动化操作有触发抖音风控的可能（限流/验证码），保持正常节奏，不要批量循环。
- 凭据就是你 Chrome 里的登录态，不在公共或不受信机器上装桥接扩展。
- 首次联调某个实验性命令时用小 `--limit` 试跑。

## License

[MIT](LICENSE)
