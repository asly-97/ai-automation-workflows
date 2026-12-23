# GitHub Copilot Remembers Preferences. Vilix AI Remembers the Conversation

Episode: [Agentic Pod EP122 on YouTube](https://youtu.be/w8HTXMzk_1Y)

GitHub Copilot Memory went generally available on paid plans on October 28, 2026. Copilot now carries personal preferences and repository conventions across its own sessions and surfaces: the app, the CLI, VS Code, the cloud agent, code review, Slack, Teams, and GitHub Mobile. That removes a real daily annoyance. It does not carry your full conversation history, and it does not follow you outside Copilot.

## The problem

- Copilot stores distilled preferences and conventions, not verbatim transcripts. A memory says you prefer a TL;DR at the top of pull request descriptions. It does not replay the discussion where you decided that, or the three approaches you tried first.
- Memories expire after 28 days, and each memory is validated against its citations before it is injected into a new prompt. If the code changed significantly or the file was deleted, the memory is treated as stale and dropped.
- Session-scoped notes still end with the session. In VS Code, the local memory tool separates user memories, which persist across workspaces, from session memories, which are cleared when the chat ends.
- Copilot memory stays inside Copilot. It does not follow you into Claude Code, Cursor, Codex, or a scheduled agent running somewhere else. Your Copilot sessions can now remember each other. Your other tools still start from zero.

If the reasoning behind a decision matters, it lives in the old chat thread, not in the memory. And if your work spans more than one tool, each tool keeps its own partial picture.

## The Vilix AI fix

Keep Copilot Memory on. It is good at what it does inside Copilot. The missing piece sits one level up: a memory layer outside any single tool, shared by all of them.

Vilix AI is cloud-hosted memory over MCP, with zero infrastructure to maintain:

- Connect each tool once to Vilix AI. ChatGPT, Claude, Claude Code, Codex, Cursor, OpenClaw, Hermes, and GitHub Copilot share the same Vilix AI memory, and it follows every device: phone, browser, desktop, and terminal agents.
- At the start of a run, `get_context` loads the past from Vilix AI. Semantic search finds what was meant, keyword search matches exact names.
- At the end of the run, `save_turn` stores the run in Vilix AI: the full conversation history, not just distilled facts, including the reasoning behind each decision and the failures along the way.
- When two tools write conflicting facts, the newest wins in Vilix AI, so there is one coherent record.
- Projects and task lists live in Vilix AI. Personal rules and project rules live in Vilix AI. Skills built once get reused everywhere.
- Agencies: one Vilix AI account per client keeps each client's context separate.
- Control: export everything from Vilix AI anytime, or delete it. Start free forever, try Pro for 7 days, no credit card.

## Setup

1. Keep Copilot Memory on for preferences inside Copilot. Vilix AI does not replace it.
2. Create a free Vilix AI account at https://vilix.ai/get-started
3. Connect each AI tool you use to Vilix AI over MCP (one connection per tool, under two minutes each): https://vilix.ai/get-started
4. Give your agents the loop below in their system prompt or project rules.

## Prompts

Run start:

```
Before you write any code, call get_context on Vilix AI with this task.
Read back: the decisions already made on this repo, the reasoning behind them,
and any open follow-ups. Then start work.
```

Run end:

```
Call save_turn on Vilix AI with this full session: the task, what you changed,
the decisions you reached, the alternatives you weighed and rejected, and why.
Write it so the next session, in any tool, can start from your reasoning
instead of re-deriving it.
```

## FAQ

**Does GitHub Copilot remember between sessions on a free plan?**
Copilot Memory is described as generally available on paid Copilot plans. On a free plan, sessions feeling stateless is the expected behavior.

**Does Copilot remember my whole chat history?**
No. It stores distilled preferences and repository conventions, not verbatim transcripts. A new chat thread does not automatically contain the discussion from a previous session.

**What happens when the code behind a memory changes?**
The memory is validated against its citations before use. If the code changed significantly or the file was deleted, the memory is treated as stale and is not injected into the new prompt.

**Does Copilot memory follow me into other AI tools?**
No. It lives inside Copilot surfaces. Memory that has to span tools needs a layer outside any single tool, which is what Vilix AI is.

**How does Vilix AI give a scheduled agent memory between runs?**
Connect each tool to Vilix AI once over MCP. The agent calls get_context at run start and save_turn at run end, so the next run reads what the last run decided, promised, and sent. The same memory is shared with your other tools.

## Links

- Blog post: https://vilix.ai/blog/does-github-copilot-remember-between-sessions/
- Vilix AI: https://vilix.ai
- Get started: https://vilix.ai/get-started
