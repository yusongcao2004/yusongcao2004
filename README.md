# Hi, I'm Yusong

English · [简体中文](https://github.com/yusongcao2004/yusongcao2004/blob/main/README.zh-CN.md) · [Deutsch](https://github.com/yusongcao2004/yusongcao2004/blob/main/README.de.md)

I study electrical engineering and information technology at TUM. Most of what I build is around LLM agents: getting several models to work on one task, checking what an agent actually did, and keeping a person in charge of anything that leaves the machine.

## Measuring instead of guessing

- **[frametime-check](https://github.com/yusongcao2004/frametime-check)** compares frame-time captures of repeated game benchmark runs and says "slower" only when the difference is larger than the spread between repeated runs. It comes with a capture I recorded myself and a small read-only MCP server.

## Agent tools with human approval

- **[Storage Steward](https://github.com/yusongcao2004/storage-steward)** is a macOS file organiser with a local dashboard. An agent proposes file operations and carries out approved plans through nine MCP tools. None of these tools can approve a plan or delete originals, and every copy is read back and checked by SHA-256.

## Agent security

- **[prompt-injection-demo](https://github.com/yusongcao2004/prompt-injection-demo)** is a reproducible indirect prompt-injection case. A poisoned supplier document tries to make a tool-using agent leak a planted canary and hide that it did. Inputs, outputs and hashes are in the repository. It is one scenario with one agent configuration, not a benchmark.

## Several models on one task

- **[Pantheon](https://github.com/yusongcao2004/pantheon-llm-roundtable)** is a Telegram bot where several LLMs discuss a question across rounds and then produce a neutral synthesis. It has provider adapters, a check against models simply agreeing with each other, and token accounting per discussion.
- **[codex-claude-relay](https://github.com/yusongcao2004/codex-claude-relay)** hands a finished Codex change to Claude Code for one read-only review round and reads the result back.
- **[ask-models](https://github.com/yusongcao2004/ask-models)** sends the same question to the other AI coding CLIs on the machine in parallel and keeps each answer.
- **[personal-llm-agent-stack](https://github.com/yusongcao2004/personal-llm-agent-stack)** collects my notes from running multi-model agents: deployment, model routing and cost control.

## Working with coding agents every day

- **[claude-phone](https://github.com/yusongcao2004/claude-phone)** is a mobile web app with a small FastAPI server that lets me drive Claude Code on my Mac from my phone: browse past sessions, resume one, and watch results stream back.
- **[agent-session-digest](https://github.com/yusongcao2004/agent-session-digest)** turns local Codex and Claude Code session logs into redacted Markdown digests.
- **[claude-pick](https://github.com/yusongcao2004/claude-pick)** lists and searches local Claude Code sessions in the terminal, and **[longtask](https://github.com/yusongcao2004/longtask)** keeps a long command running in tmux with its log and exit code.
- Skills I wrote for agents, each with a person approving the last step: **[imap-drafts](https://github.com/yusongcao2004/imap-drafts)** puts prepared emails into Drafts and never sends, **[publish-gate](https://github.com/yusongcao2004/publish-gate)** checks private work before it goes to GitHub, and **[local-privacy-sweep](https://github.com/yusongcao2004/local-privacy-sweep)** finds personal traces on a Mac before it is lent out.

## Other projects

- **[Transformer Quest](https://github.com/yusongcao2004/transformer-quest)** is a browser game that walks through what happens inside a Transformer, one attention step at a time. [Play it in the browser.](https://yusongcao2004.github.io/transformer-quest/)
- **[local-llm-self-distillation](https://github.com/yusongcao2004/local-llm-self-distillation)** is a write-up on fine-tuning a small model on my own messages, fully on the laptop.
- **[TUM Moodle Archive](https://github.com/yusongcao2004/tum-moodle-archive)** is a browser extension that archives your own course files locally and uploads nothing.

A rule I keep in all of these: private data stays on my machine, and the model drafts while a person makes the call.

Reach me at go36fuz@mytum.de · based in Munich.
