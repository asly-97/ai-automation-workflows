# Neuralis Guide

Episode: [Agentic Pod EP135 on YouTube](https://youtu.be/enBlkdkZ2j0)

Source: https://github.com/neuralisapp/neuralis (Neuralis GitHub repository README, read in full 2026-12-29, including the maturity scorecard dated 2026-12-21). Neuralis entered public beta on December 29, 2026, launching on Product Hunt the same day.

## What Neuralis is

- A self-hosted, multi-agent and multiplayer AI platform built around one package protocol: people and agents work in shared projects, on infrastructure you control.
- An agent holds a seat. It works under the same roles as the people: the grants that decide what a person sees also decide which tools, skills and files the agent's model is told about.
- One workspace of apps: Chat, Calendar, Terminal, Files, Admin and Machine. A package adds its own app through the same contract.
- One URI-addressed filesystem per project over all its sources. Indexing and keyword search need no embedding model.
- A virtual desktop: every user can have a persistent Linux desktop in its own container, streamed into the workspace; agents drive a real Chromium, the whole desktop and a shell in it.
- One provider layer: Anthropic, OpenAI, Google Gemini, xAI Grok, DeepSeek, Moonshot Kimi, Alibaba Qwen and MiniMax, plus Ollama or any OpenAI-compatible custom endpoint.
- MCP in both directions: agents connect out to MCP servers, and the host is itself an MCP server for Claude Desktop, Cursor, VS Code, ChatGPT or any MCP client.
- Skills in the agentskills.io SKILL.md layout load without edits, and a repository's .claude/, .cursor/ or .github/ folder contributes its markdown as it is.

## Try it step by step

1. Try the interactive demo on the Neuralis site first, in your browser, with no install.
2. Install on Linux or Windows (WSL2) with Docker (recommended):

```bash
curl -fsSL https://neuralisapp.com/install.sh | sh
```

The installer checks Docker, creates ~/.neuralis and ~/neuralis, runs setup from the image, and writes the neuralis command. Setup asks for the owner account (password twice) and the address users reach Neuralis on. Neuralis then answers on http://localhost:3100.

3. Connect a model from the model picker's Connect button or in Admin, then Credentials: your ChatGPT subscription (for Codex models), a provider API key, or a local model server such as Ollama.
4. Create a project, invite members with roles, and add an agent with a role, like you would a person. The role decides which tools, skills and files the agent's model is told about.

Other installs: `npm create neuralis` (needs Node.js 26 or newer plus Docker), from source on Linux and macOS, or the desktop app on Windows, Linux and macOS (preview).

## A real workflow: the Monday report

Workflows (beta) fire an agent's instruction on a timezone-aware schedule, from a webhook, from a channel message or on demand.

- Trigger: schedule, Monday 09:00, your timezone.
- Instruction:

```text
Read the launch project files from last week.
Draft the status post and the task list.
Flag anything with no owner. Stop there.
```

The agent drafts, a person approves. Nothing runs past the stop line.

## Security and governance, as documented

- Deny by default: every request, from a person, an agent, a skill script, a scheduled run or an MCP client, passes the same six deny-by-default layers.
- Four scopes run through the whole system: platform, project, user and agent. Credentials stay in the encrypted credential store, never in workspace files or agent instructions.
- Read, write and exec are decided per caller and per path.
- USD spend caps are set per project, role, user and agent, on daily, weekly or monthly windows, and checked before every step of a turn.
- An append-only audit log records logins, credential use, rule edits and every shell command.
- Confined shells depend on a Linux kernel with Landlock support; without it, lower-trust shells are refused rather than run unconfined.

## Fine print (the project's own maturity scorecard, 2026-12-21)

- Package system stable 85. Brain core stable 90. Machine core stable 90. Host stable 90.
- Agent core beta 80. Workflows and scheduling beta 75: workflows run in a single process, so a second replica would run every schedule twice.
- Install channels beta 70. Desktop app preview 60. Messaging preview 55: Telegram and WhatsApp are the only messaging platforms.
- Platform macOS experimental 50: Neuralis has not been run on macOS so far. The live-tested setup is Docker on WSL2.
- Sign-in is email and password only. Single sign-on (OIDC, SAML) is not available.
- Self-hosting means your team owns the server, upgrades and backups.

## License

- Neuralis uses FSL-1.1-ALv2, with each version converting to Apache-2.0 two years after it is first made available. The package-system contract layer is Apache-2.0.

## Links

- Repository: https://github.com/neuralisapp/neuralis
- Documentation: https://docs.neuralisapp.com
- Releases: https://github.com/neuralisapp/neuralis/releases
