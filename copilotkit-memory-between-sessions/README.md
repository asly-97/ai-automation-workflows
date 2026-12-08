# CopilotKit Remembers the Thread. Give Your Agents Memory Every Tool Can Read

CopilotKit is an open-source frontend stack for agents. It connects your React app to an agent over the AG-UI protocol, renders the agent's UI inside your product, and syncs shared state between the UI and the agent while a session runs. Durable memory across sessions comes from its Intelligence platform, where a Thread persists messages, generative UI, approvals, shared state, voice, and files. That memory lives inside your CopilotKit app. An agent outside that app, in another tool or on a schedule, still starts blank unless it reads a memory layer of its own. This guide shows what actually persists, where the gap bites, and the architecture that fixes it: memory stored outside the app, in Vilix AI, read by every tool and agent.

Episode: [Agentic Pod EP89 on YouTube](https://youtu.be/NQn1V4V3vyE)
Full post: [Does CopilotKit Remember Between Sessions?](https://vilix.ai/blog/does-copilotkit-remember-between-sessions/)

## The problem, concretely

- Yesterday a user approved a plan inside your CopilotKit app. Today your nightly agent reviewed the same account and knew nothing about it.
- A decision reached inside your app is not visible to the same user working in Claude, Codex, or Cursor.
- A Thread can show that a user approved a plan. It does not hand the next agent, in the next tool, the project board and the rules that plan was made under.
- Inside one app the continuity feels complete, which hides the fact that every surface outside it starts from zero.

CopilotKit is doing its job. The problem is expecting one app's Thread store to be every agent's memory.

## What actually persists

- Shared state (SDK): live, bidirectional sync between your frontend and your agent while they work together, via useCoAgent in v1 or useAgent in v2. The agent adds a result, the panel renders it. The user edits a field, the agent sees the edit. Approvals pause the agent and the UI decision flows back into the run.
- Threads (Intelligence platform): a persistent object that survives sessions, devices, and agent runs, capturing messages, generative UI components, human-in-the-loop approvals and edits, shared state, voice, and files.
- User Memories: durable facts and preferences carried across conversations and recalled semantically, inside the same app.
- Nothing outside the app automatically: a Thread is scoped to the CopilotKit application that created it.

## The gaps that bite

| Limit | What happens | Why it hurts |
| --- | --- | --- |
| Thread is app scoped | Memory is the record of what happened inside one app, for that product's users | Other tools and surfaces keep their own separate record |
| Headless agents render no UI | Nightly agents, cron jobs, and n8n workflows never open your app | None of them read or write its Threads, so each run starts from its own inputs |
| Work state sits above the conversation | Projects, tasks, and standing rules are not Thread contents | The next agent gets the approval, not the project board or rules behind it |
| Shared state is sync, not memory | State lives while the session runs | It becomes memory only when a persistence layer underneath saves it |

## Your options, honestly

| Option | How it works | Where it strains |
| --- | --- | --- |
| Threads alone | Rely on the Intelligence platform inside your app | Perfect inside the app, invisible everywhere else |
| A recall tool on an external database | Cookbook pattern: the external store remembers, CopilotKit converses, your agent code is the seam | Your schema, your retrieval, your maintenance |
| A shared memory layer outside every tool | One store every client reaches: each run reads what is relevant before it acts and saves what it learned when it finishes | Fixes the gaps at once: shared across apps, tools, and schedules, with retrieval built in |

## The fix: one memory every tool can read, in Vilix AI

Vilix AI is a cloud-hosted memory layer your tools and agents reach over MCP, so there is zero infrastructure to run: no database to operate, no Kubernetes cluster to maintain. The copilot inside your app, your scheduled agents, and your daily AI tools all read and write one record. A built agent connects with its own API key as a Bearer token to the MCP endpoint and gets the same memory as the tools you use yourself.

The loop is two calls:

1. `get_context` loads relevant context before a run acts. Retrieval combines semantic search, so recall finds what you meant, with keyword search, so exact strings like order IDs and policy names match literally.
2. `save_turn` stores what the run learned when it finishes: the exchange, the decision, and any correction.

What Vilix AI holds for you:

- Full conversation history, not just extracted facts, plus projects, tasks, and reusable rules and skills.
- One memory for every app, tool, and schedule, instead of one Thread store per product.
- Correct a fact once and the newest write wins, so every connected agent follows it going forward.
- One Vilix AI account per client for agencies, so each client's context stays separate.
- Your data stays yours: export everything in a portable format anytime, or delete individual memories or the whole account.
- Start free forever, or try Pro for 7 days, no credit card.

## Setup sketch

1. Keep CopilotKit for what it is good at: the in-app experience, shared state, and generative UI.
2. Connect each tool and agent you use to the same Vilix AI memory account over MCP (headless agents use an API key).
3. At the start of a session or run, call `get_context` before the agent acts.
4. At the end of the run, call `save_turn` with the exchange, the decision, and any correction.
5. Correct memory in one place when something changes, so the newest version is what every client retrieves next.

## Prompts that work

- "Before reviewing this account, load what was approved in the app yesterday and say whether your review agrees."
- "When you finish, save what you processed, what you decided and why, and anything the next run must not redo."
- "If today's evidence contradicts a saved decision, follow today's evidence and save the correction so the newest write wins."

## FAQ

**Does CopilotKit remember between sessions by default?**
In the open-source SDK, shared state syncs your UI and agent during a session. Durable cross-session memory comes from the Intelligence platform's persistent Threads, which store messages, UI, state, approvals, voice, and files so a conversation can resume across sessions and devices.

**What is the difference between shared state and memory in CopilotKit?**
Shared state is live, bidirectional sync between your frontend and your agent while they work together. Memory is what survives after the session ends. Shared state becomes memory only when a persistence layer, a Thread store or an external memory service, saves it.

**Can an agent outside my CopilotKit app use its Thread memory?**
A Thread is scoped to the CopilotKit application that created it. Agents in other tools, scheduled jobs, and headless runners do not read it. To share context with them, save it to a memory layer those agents can also connect to, over MCP.

**How does a built agent connect to Vilix AI?**
With an API key sent as a Bearer token to https://api.vilix.ai/mcp. The agent loads relevant context with get_context and saves each exchange with save_turn, the same memory your other connected tools use.

## Links

- Full post: https://vilix.ai/blog/does-copilotkit-remember-between-sessions/
- Vilix AI: https://vilix.ai
- Get started: https://vilix.ai/get-started
