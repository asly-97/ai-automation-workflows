# Qwen Code 0.35.0 Guide: Swarm, Send Now and Reversible Skill Rollback

Episode: [Agentic Pod EP137 on YouTube](https://youtu.be/QTdB0sBp-g0)

Source: https://github.com/QwenLM/qwen-code/releases/ (Qwen Code v0.35.0 official release notes, read in full 2026-12-30). Qwen Code 0.35.0 shipped on GitHub at 05:02 UTC on December 30, 2026, with 60 features, 40 bug fixes and 8 performance improvements and no known breaking changes, as reported from the official notes.

## What Qwen Code is

Qwen Code is Alibaba's open source coding agent, distributed under the Apache 2.0 license. It covers terminal, editor, desktop, browser and chat, with MCP, subagents and skills built in. The npm package requires Node.js 22 or newer. Its repository shows about 31,700 GitHub stars. Version 0.35.0 is a control release: there is no new model in it and no new benchmark score. The work is in orchestration, visibility and rollback.

## What shipped in 0.35.0

### 1. Swarm: daemon-first multi-session orchestration

The headline feature is daemon-first multi-session Swarm orchestration with a live Web Shell Swarm panel (PR 22615). The daemon is the long-lived background service that browser, editor, SDK and automation clients already share, and Swarm now coordinates many sessions from that same point instead of from a single client. The feature is gated behind the `experimental.swarm` setting, which is off by default, and the setting applies without a daemon restart.

### 2. Send now and Send all now

Managed Agent sessions now offer Send now and Send all now for queued messages, interrupting the in-flight model stream to deliver them mid-turn (PR 22951). Before this release, a queued message waited until the current turn finished.

### 3. Reversible installs for learned SKILL.md drafts

Skills the agent wrote for itself from experience can now be installed into a workspace through a controlled, auditable and reversible process, with server-rendered content and safety blocking (PR 23102). A learned skill can be rolled back cleanly.

### 4. Runtime resources

Local service status gains Runtime resources: search, sort and release idle runtimes individually, by workspace, or across matching pages (PR 22923).

### 5. Clearer sessions

Web Shell now shows centered chat dividers for context compaction, model switches and Thinking Effort changes, with before and after values (PR 22912), and a read-only, bounded daemon log tail viewer in the Web Shell Daemon Status Diagnostics view (PR 21206). First-turn latency optimizations for CPU-constrained containers also landed, including a first-turn yield gate, async JSONL init, schema compiler cache, and standby prewarm (PR 23004).

## Try it step by step

1. Upgrade the CLI with `npm install -g @qwen-code/qwen-code@latest`, or take the build from the GitHub release assets. A desktop build tagged desktop-v0.35.0 also shipped the same day.
2. Use it normally for a day. There are no known breaking changes, so single-session work should feel familiar.
3. Try Send now on the next wrong turn: queue a correction, then deliver it mid-turn instead of waiting.
4. Enable Swarm on a side project: set `experimental.swarm` to `true` in your Qwen Code settings, then open Web Shell and look for the live Swarm panel. The setting applies without a daemon restart.
5. Draft a learned skill, install it into the workspace, then roll it back, so you feel the audit trail before you trust it.

## Gotchas

- Swarm is experimental and off by default. Expect its behaviour to change between point releases, and evaluate it on a separate project before production workflows.
- There is no new model in 0.35.0 and no new benchmark score. Judge it on control and supervision, not raw capability.
- Model access is separate from the open source tool: the authentication documentation describes Qwen Plus and Pro subscriptions, model-provider accounts and API keys depending on the selected plan.

## Who it is for

- Teams running several agent sessions at once, who need one supervised place to watch and steer them.
- Solo developers who mostly want mid-turn steering: Send now alone justifies the upgrade.
- Anyone experimenting with self-taught agent skills who wants an install path with an undo button.

## Links

- Release notes: https://github.com/QwenLM/qwen-code/releases/
- Repository: https://github.com/QwenLM/qwen-code
