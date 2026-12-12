# LangChain Remembers the Thread. Give Your Scheduled Agents a Memory of the Work

LangChain is an agent framework whose memory is two separate mechanisms you opt into. A checkpointer saves a thread's message history step by step, so a conversation can resume. A store saves long term knowledge, facts, preferences, and conventions, that any thread can look up. By default an agent built with create_react_agent is stateless between runs. MemorySaver keeps one thread coherent while the process is alive and loses everything when it restarts. SqliteSaver keeps thread history across restarts on one machine. A Postgres checkpointer plus a store shares knowledge across threads, at the cost of operating the database, the migrations, the embedding model, and the namespace scheme yourself. And all of it stays inside that deployment: your other tools cannot read it or write it. This guide shows what persists, where the gap bites for scheduled agents, and the architecture that fixes it: operational memory in Vilix AI, read by every run and every tool.

Episode: [Agentic Pod EP99 on YouTube](https://youtu.be/mimyNDHuAEw)
Full post: [Does LangChain Remember Between Runs? What Actually Persists](https://vilix.ai/blog/does-langchain-remember-between-runs/)

## The problem, concretely

- Tell a LangChain agent your name, restart the process, and with MemorySaver it asks who you are again.
- A nightly LangChain triage agent re-reads issues it already handled after every restart, and re-drafts replies it already sent.
- With SqliteSaver, one redeploy to a fresh container can strand the checkpoints.db file, and the agent wakes up blank.
- At the Postgres level you are the operator: database, migrations, embedding model, namespaces per user or workspace, and expiry rules.
- The deployed agent's memory and the dev laptop's tools are strangers: Claude Code, Codex, and Cursor cannot read the checkpointer or the store.

## What actually persists

- Inside a thread: the checkpointer replays that thread's message history, keyed by thread_id.
- Across threads: the store layer (for example PostgresStore with an embeddings function) saves long term knowledge any thread can retrieve by semantic search.
- Commercial reality: the framework gives you the parts for free; the infrastructure and its operation are yours.

## The gaps that bite

| Limit | What happens | Why it hurts |
| --- | --- | --- |
| MemorySaver is process local | A restart wipes every thread | Anything scheduled or deployed forgets nightly |
| SqliteSaver is machine local | The file lives where the process runs | Containers and second machines strand the memory |
| Postgres level is self operated | You run the database, migrations, embeddings, namespaces | The memory layer becomes a second product to maintain |
| Memory stays inside the framework | Other tools and agents cannot read or write it | The operation around the agent gets no benefit |
| Scheduled agents need operational memory, not thread history | They need what they processed, flagged, decided, and left open | Without it every run starts from zero and redoes settled work |

## Your options, honestly

| Option | How it works | Where it strains |
| --- | --- | --- |
| MemorySaver only | Thread state in RAM while the process runs | Gone on the first restart |
| SqliteSaver | Thread state in a local SQLite file | One machine only, stranded by redeploys |
| Postgres checkpointer plus store | Durable threads plus cross thread knowledge | You operate all of it, and it stays inside the deployment |
| A shared memory layer outside the framework | One store every run and tool reaches: each run reads what is relevant before it acts and saves what it learned when it finishes | Fixes the gaps at once: shared across runs, frameworks, and tools, with retrieval built in |

## The fix: one memory every run can load, in Vilix AI

Vilix AI is a cloud-hosted memory layer your agents and tools reach over MCP, so there is zero infrastructure to deploy or manage. A LangChain agent connects as a headless agent with an API key as the token. A triage agent on cron, the chat tool used to review output, and every other connected agent read and write one shared memory instead of separate local notes. Vilix AI stores full exchanges, not just distilled facts, so a later run can revisit what was actually said and decided, in full context.

The loop is two calls:

1. `get_context` loads relevant context before a run acts. Retrieval combines semantic search, so recall finds what you meant, with keyword search, so exact strings like issue IDs match literally.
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
2. At the top of each scheduled agent, call `get_context` with the run type and today's inputs, and brief the run with what comes back before it acts.
3. At the end of the run, call `save_turn` with the run's findings, decisions, and any human corrections, under a source label that names the agent.
4. Keep LangChain checkpointers for what they are good at: thread history inside the framework. Keep the work record in Vilix AI, where every run and tool can reach it.

## FAQ

**Does LangChain remember between runs by default?**
No. Agents built with create_react_agent are stateless between runs. Memory appears only when you attach a checkpointer (for thread history) or a store (for long term knowledge).

**What is the difference between MemorySaver and SqliteSaver?**
MemorySaver keeps thread state in RAM and loses it when the process restarts. SqliteSaver writes the same thread state to a local SQLite file, so it survives restarts on the same machine.

**Can a LangChain agent share memory across different threads or agents?**
Yes, through the store layer (for example PostgresStore), which saves long term knowledge any thread can retrieve. Checkpointers only replay the history of the thread that created it.

**Does Vilix AI work with LangChain agents?**
Yes. A LangChain agent connects as a headless agent using an API key as the token to the Vilix AI MCP endpoint. save_turn stores the full exchanges and get_context loads relevant context into later runs, with the same memory shared across your other connected tools.
