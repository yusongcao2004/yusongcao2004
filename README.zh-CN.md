# 你好，我是 Yusong

[English](https://github.com/yusongcao2004/yusongcao2004) · 简体中文 · [Deutsch](https://github.com/yusongcao2004/yusongcao2004/blob/main/README.de.md)

我在慕尼黑工业大学（TUM）读电气工程与信息技术。我做的东西大多围绕大模型 Agent：让几个模型一起完成一件事，核对 Agent 实际做了什么，以及凡是要离开本机的动作都由人来决定。

## 先测量，再下结论

- **[frametime-check](https://github.com/yusongcao2004/frametime-check)** 比较游戏基准测试重复跑出来的帧时间记录，只有差别大于每遍之间的波动时才说「变慢」。附有我自己录的一份数据和一个只读的小型 MCP 服务。

## 让 Agent 动手、由人批准的工具

- **[Storage Steward（存储管家）](https://github.com/yusongcao2004/storage-steward)** 是一个带本地面板的 macOS 文件整理工具。Agent 通过 9 个 MCP 工具提出整理方案、执行已批准的方案；这些工具都不能批准方案，也不能删除原件；每份副本都会读回并用 SHA-256 校验。

## Agent 安全

- **[prompt-injection-demo](https://github.com/yusongcao2004/prompt-injection-demo)** 是一个可以复现的间接提示注入案例。一份被动过手脚的供应商文件，试图让会调用工具的 Agent 泄露事先埋好的标记字符串，并且隐瞒这件事。输入、输出和哈希值都在仓库里。它只有一个场景、一种 Agent 配置，不是基准测试。

## 多个模型做同一件事

- **[Pantheon](https://github.com/yusongcao2004/pantheon-llm-roundtable)** 是一个 Telegram 机器人：几个大模型围绕一个问题讨论多轮，最后给出中立的总结。它为不同的模型服务商做了适配层，有防止模型互相附和的检查，并且按每次讨论统计 token 用量。
- **[codex-claude-relay](https://github.com/yusongcao2004/codex-claude-relay)** 把 Codex 做完的改动交给 Claude Code 做一轮只读审查，再把结果读回来。
- **[ask-models](https://github.com/yusongcao2004/ask-models)** 把同一个问题同时发给本机上其他几个 AI 编程命令行工具，并保留每一份回答。
- **[personal-llm-agent-stack](https://github.com/yusongcao2004/personal-llm-agent-stack)** 是我运行多模型 Agent 的笔记：部署、模型路由和成本控制。

## 每天和编程 Agent 一起工作

- **[claude-phone](https://github.com/yusongcao2004/claude-phone)** 是一个手机网页应用，配一个小型 FastAPI 服务，让我用手机操作 Mac 上的 Claude Code：翻看过去的会话，接着其中一个继续做，实时看结果返回。
- **[agent-session-digest](https://github.com/yusongcao2004/agent-session-digest)** 把本机的 Codex 和 Claude Code 会话日志整理成脱敏后的 Markdown 摘要。
- **[claude-pick](https://github.com/yusongcao2004/claude-pick)** 在终端里列出并搜索本机的 Claude Code 会话；**[longtask](https://github.com/yusongcao2004/longtask)** 让耗时很长的命令在 tmux 里跑，并留下日志和退出码。
- 我给 Agent 写的几个技能，最后一步都由人批准：**[imap-drafts](https://github.com/yusongcao2004/imap-drafts)** 把写好的邮件放进草稿箱，从不发送；**[publish-gate](https://github.com/yusongcao2004/publish-gate)** 在私人项目发到 GitHub 之前做检查；**[local-privacy-sweep](https://github.com/yusongcao2004/local-privacy-sweep)** 在把 Mac 借给别人之前找出上面的个人痕迹。

## 其他项目

- **[Transformer Quest](https://github.com/yusongcao2004/transformer-quest)** 是一个浏览器小游戏，一步一步演示 Transformer 内部发生了什么，每次只走一个注意力步骤。[在浏览器里玩。](https://yusongcao2004.github.io/transformer-quest/)
- **[local-llm-self-distillation](https://github.com/yusongcao2004/local-llm-self-distillation)** 是一篇笔记，讲怎样完全在笔记本电脑上用自己的消息微调一个小模型。
- **[TUM Moodle Archive](https://github.com/yusongcao2004/tum-moodle-archive)** 是一个浏览器扩展，把你自己的课程文件存到本地，不上传任何东西。

这些项目里我一直守着一条规矩：私人数据留在我自己的机器上；模型负责起草，决定由人来做。

联系我：go36fuz@mytum.de · 现居慕尼黑。
