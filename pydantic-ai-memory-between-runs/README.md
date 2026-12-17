# Pydantic AI Remembers the Chat. Give Your Agents a Memory for Every Run

You ship an agent with Pydantic AI and put it on a schedule: every morning it reads the support inbox, drafts replies, and flags the tricky ones. Day one looks great. Day four, it flags a ticket it already resolved on day two, drafts a reply that contradicts the answer it gave yesterday, and asks the customer a question they already answered last week. Nothing crashed. Pydantic AI gives you continuity inside a conversation, not memory across days: each agent.run() call is a separate run with a fresh run ID, and the previous message history only comes back if you stored it and fed it back yourself. This guide shows what persists, where the wall sits, the three honest ways to build the missing layer, and the architecture that fixes it: shared memory in Vilix AI, read by every run and every tool.

Episode: [Agentic Pod EP109 on YouTube](https://youtu.be/16OyVq3nn0s)
Full post: [Your Pydantic AI Agent Forgets Between Runs. Here Are the Memory Options That Work.](https://vilix.ai/blog/pydantic-ai-agent-memory-between-runs-options/)

## The problem, concretely

- A scheduled agent reads the support inbox every morning, drafts replies, and flags the tricky tickets. Pydantic AI hands it a clean conversation and none of its own past.
- The agent flags a ticket it already resolved two days earlier, because the resolution lives nowhere readable.
- It drafts a reply that contradicts yesterday's answer, because yesterday's answer was never recorded anywhere the next run can read.
- It asks a customer a question they already answered last week.
- What was resolved, what was promised, and what changed since last run are exactly the three things a scheduled agent needs, and none of them lives in message history.

## What actually persists

- Message history inside one run: pass the previous run's message history back into agent.run() and the new run sees the old messages and carries the same conversation ID, so pause, resume, and multi-turn work line up in your traces.
- A fresh run ID on every call: each agent.run() is a separate run. Correlate runs with the conversation ID, not the run ID.
- Nothing on its own between runs: when the process ends, the schedule fires a fresh run tomorrow, or a different user talks to the same agent, that history is gone unless you stored it and fed it back yourself. Pydantic AI's own storage docs put it plainly: conversation history is an agent's memory of the run it is in, and longer-lived memory is a separate layer you attach.
- The Harness Memory capability: the Pydantic AI Harness SDK added a persistent, namespaced notebook with on-demand search, backed by in-memory, file, or Postgres stores, plus conversation search over stored history. Real progress, and an official answer to where memories live. It does not answer who hosts it, who backs it up, or how the same memory follows the agent to another machine or another tool.

## The gaps that bite

| Limit | What happens | Why it hurts |
| --- | --- | --- |
| Message history ends with the process | Tomorrow's scheduled run starts with nothing | The agent retries, contradicts, and repeats itself |
| A file store lives on one machine | Your laptop's notebook is unreachable from the server agent | Memory that works in the demo dies in production |
| A Postgres store is yours to run | You host, back up, and keep it available | The memory layer becomes another service on your on-call rotation |
| No forgetting path | Stale preferences never die | The agent sounds confident while acting on rotten facts |
| Memory stays in one process or stack | A second agent or tool cannot read it | Every tool rebuilds its own private context |

## Your options, honestly

| Option | How it works | Where it strains |
| --- | --- | --- |
| Message history only | Pass history back into every agent.run() call | Covers one conversation, nothing scheduled or shared |
| Harness Memory with a file store | The framework notebook on local disk | Fine for one prototype, one user, no schedules |
| DIY Postgres memory | Your table, embedding step, retrieval function, and write path | You own storage, ranking, per-user namespacing, forgetting, and backups |
| Embedded memory library | Store and search inside your own process or service | Memory does not follow the agent to a fresh machine or a second stack |
| A shared memory layer over MCP | Agents save and load context in Vilix AI over MCP, the same memory across runs and tools | Fixes the gaps at once: shared across runs and tools, with retrieval built in |

## The fix: one memory every run can load, in Vilix AI

Vilix AI is a cloud-hosted memory layer your agents and tools reach over MCP, so an automation gains memory without gaining a database to host. Pydantic AI agents can act as MCP clients: its docs cover connecting to remote MCP servers over Streamable HTTP and registering them as toolsets on the agent, with per-user authentication for servers that need credentials. Your agent does not need a memory database at all. It needs a memory it can call. Vilix AI keeps the full conversation history, not just extracted facts, so an agent can recover how a conclusion was reached, not only that it exists.

The loop is two calls:

1. `get_context` loads relevant context before a run acts. Retrieval combines semantic search, so recall finds what you meant, with keyword search, so exact strings like ticket names match literally.
2. `save_turn` stores what the run learned when it finishes: what it did, what it decided and why, and what the next run should pick up, with failures saved too.

What Vilix AI holds for you:

- Full conversation history, not just extracted facts, plus projects, tasks, and reusable rules and skills.
- Source labels on saved turns, so you can see which run saved what.
- Correct a fact once and the newest write wins, so every connected agent follows it going forward.
- An agent inbox, so a correction made in any tool reaches the next scheduled run.
- One Vilix AI account per client for agencies, so each client's context stays separate.
- Your data stays yours: export everything anytime, or delete it. Your call.
- Start free forever, or try Pro for 7 days, no credit card.

## Setup sketch

1. Connect Vilix AI to the tools you already use from https://vilix.ai/get-started (under two minutes per tool).
2. Register Vilix AI as a remote MCP toolset on your Pydantic AI agent, with per-user authentication.
3. At the top of every run, call `get_context` with the customer or ticket name and today's inputs, and brief the agent with what comes back before it acts. Make the recall unconditional, before any reasoning.
4. At the end of the run, call `save_turn` with the run's resolutions, promises, answers given, and failures, under a source label that names the job.
5. Decide what gets remembered: what was resolved, what was promised, and what changed since last run. Everything else can be re-derived.

## Prompts

- Run start: "Before you touch the inbox, load your memory for this customer. List what was already resolved, what answer you gave yesterday, and which questions are still open. Do not flag a resolved ticket or contradict a saved answer unless the memory says conditions changed."
- Run end: "Save this run: every ticket you resolved, every answer you sent, every promise you made, and every approach that failed. Write it so tomorrow's run can pick up exactly where you stopped."

## FAQ

**Does Pydantic AI remember between runs?**
It remembers the conversation, not the past. Message history covers the run it is in: pass it back and the new run sees it, under the same conversation ID. Everything older, everything scheduled, and everything shared across tools is a separate layer you choose and operate, or a hosted memory you call over MCP.

**What does the Harness Memory capability store?**
A persistent, namespaced notebook with on-demand search, backed by in-memory, file, or Postgres stores, plus conversation search over stored history. It is the framework's official home for memories. Hosting, backups, multi-user isolation, retention, and following the agent across machines and tools are still yours.

**How does Vilix AI give a Pydantic AI agent memory between runs?**
Register Vilix AI as a remote MCP toolset on the agent. The agent calls get_context at run start and save_turn at run end over MCP, so tomorrow's run reads what today's run resolved, promised, and sent, and the same memory is shared with your other tools.

**When is the built-in history enough?**
One prototype, one user, no schedules: use the framework's conversation history and the Harness Memory capability with a file store. Scheduled runs, multiple agents, or the same user across tools call for hosted memory over MCP.
