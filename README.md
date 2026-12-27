# AI 记忆与技能审计｜Agent Memory & Skill Audit

Review conversation history, agent memory, and skills to identify reusable lessons and propose updates to outdated instructions.

你教 AI 一次怎么干活，它第二天又忘了。`upgrade-audit` 帮你把对话里的偏好、踩坑经验和可复用做法整理进长期知识体系，也给已有的记忆、文档和 skill 做体检：该补的补，该更新的更新，重复和过时的清出去。让每次纠正都能留下点用处，少教几遍。

## 可以拿它整理什么

- **最近的协作经验**：“做一次每日审计，看看最近对话里有什么该沉淀。”找反复出现的纠正和有效做法，判断哪些以后还会用到、应该记在哪里。
- **越写越长的记忆文档**：“帮我看看这些规则还有没有用，重复的合并，过时的改掉。”把每次都需要的留在常读层，只在特定场景有用的放到按需材料里。
- **积累了一阵子的 skill**：“检查这个 skill 是否过时，给我修改方案。”对照实际任务，查看触发条件、执行步骤和已有规则，把不好用的地方说具体。
- **总在重复做的工作**：“扫描最近几次对话，看看有没有新 skill 候选。”找稳定出现的需求和可复用步骤，判断哪些值得整理成 skill 或自动化。

可以定期做完整审计，也可以只查一份文档。这个包带有分层记忆模板、审计流程和参考材料，方便从零搭起自己的知识体系。

## 核心功能/亮点

- 按完整审计或定向审查两种模式工作；对话按任务语义批量阅读，正常任务一句概览，有实质发现才展开。
- 每周一次全量体检（跨文件重复与矛盾、跑现有测试、重读一份最久没读的治理文档），关注成功方法及流程设计；方案审查保留查错、减法、外部实践三路，首屏展示需决定的问题和收益代价。
- 默认 report-only，不自动修改知识文档/代码。
- 把每条建议归位到 always-read、on-demand 或 task-specific。
- 输出本轮实际范围与缺口、归位判断、新 skill 候选和可执行修改方案。
- 提供四段式记忆主文档模板 + 独立审计状态模板，方便从零建立分层文档体系。
- 已有旧版模板的使用者：审计状态（Skip 记录/暂存信号）已独立成单独模板，升级步骤见 SKILL.md「首次使用：环境自适应」。
- 附带联网信息质量规范和公开经验附录，可作为审计判断材料。
- 支持本地水位、无人值守报告、定时自动化和多机 git 同步的通用设计思路。

## 安装

Claude Code：

```bash
git clone https://github.com/ruodou233/upgrade-audit.git ~/.claude/skills/upgrade-audit
```

Codex：

```bash
git clone https://github.com/ruodou233/upgrade-audit.git ~/.agents/skills/upgrade-audit
```

其他支持 `SKILL.md` 的平台：放入其 skills 目录即可。

## 首次使用：环境自适应

首次使用时，让 Agent 先只读探测已安装的平台和对话记录路径，例如 `~/.claude/projects`、`~/.codex/sessions` 或其他导出目录。写配置、扫描对话记录、接入全局记忆入口、安装定时任务前，Agent 必须说明将做什么、写到哪，并获得明确同意。

本地配置写在 skill 目录内 `local-config.md`（已被 .gitignore 忽略），格式见 `local-config.example.md`。

## 审计沉淀的证据价值

我们做了一次委派治理研究，原始材料全部来自每日审计报告和它们留下的会话树：8 轮审计的并发数、主代理上下文峰值、派发失败记录，事后拼成了「fan-out ≥8 必失败、3 个一波 0 失败」的结论。审计每天沉淀的不只是修文档的建议。[完整研究与数据](https://github.com/ruodou233/agent-orchestration/blob/main/research/2026-09-delegation-study.md)

## Changelog

| 时间 | 变更 |
|---|---|
| 2026-08-26 | 报告写实际范围与缺口 |
| 2026-07 | 首次开源发布 |

<!-- skill-support -->
<a id="skill-help"></a>

## 需要帮忙，或想给我提个建议？

我是错误乱码。这个技能免费分享给你。

明明已经纠正过，换个会话它又犯了同一个错？说说你还得重复交代什么，不用发私人记录。

遇到困难或想提建议，可以[在 GitHub 公开留言](https://github.com/ruodou233/upgrade-audit/issues/new)，也欢迎直接提 PR。哪怕只留一句话也行。不用 GitHub 的话，在小红书找「错误乱码」、微信公众号找「能工智人错误乱码」，或在 B 站找「若逗道人」。

不知道怎么写，就跟助手说“帮我把刚才的问题整理成给作者的留言”。先看草稿，删掉隐私再发送。只在聊天里说，我还收不到。

**[查看版本](https://github.com/ruodou233/upgrade-audit/tags)** · [更新说明](https://github.com/ruodou233/upgrade-audit/releases)　想让助手用时自动检查，可以说“以后用这个技能时，允许检查 GitHub 上的新版”。支持运行 Python 3.9+ 的助手可用技能目录里的 `python3 -I scripts/skill_update.py --online` 读取本仓库的公开版本清单，结果按仓库在本机缓存 24 小时。GitHub 能看到请求来源，脚本不上传对话或本地文件，也不会安装更新。可以说“以后不用提示，也不要检查更新”。
<!-- /skill-support -->

## 相关 Skill 推荐

- [agent-orchestration](https://github.com/ruodou233/agent-orchestration)：复杂任务跑到半夜，你不可能一直盯着。让 Agent 分工跑长任务和批量工作，你只管第二天早上收结果。<br>Coordinate AI agents for long-running tasks, parallel work, and overnight workflows.
- [cross-review](https://github.com/ruodou233/cross-review)：AI 的活总差一点，总要你擦屁股，总打丑补丁？让另一家 AI 挑刺复查，自己把活干完整，不用你一直兜底。<br>An agent skill for independent code and design reviews across AI providers, checking correctness, complexity, and better approaches.

完整目录见 [GitHub 主页](https://github.com/ruodou233)。
