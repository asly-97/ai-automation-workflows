# How to Give Your n8n AI Agent Persistent Memory Between Workflow Runs

Episode: [Agentic Pod EP140 on YouTube](https://youtu.be/WURyBbPWHQo)

Source: https://vilix.ai/blog/how-to-give-your-n8n-ai-agent-persistent-memory-between-workflow-runs (Vilix AI blog post "How to Give Your n8n AI Agent Persistent Memory Between Workflow Runs", read in full 2027-01-01).

## Why n8n agents forget between runs

Your n8n AI agent works great inside a single execution. It reads your inputs, calls its tools, drafts the email, posts to Slack. Then the run ends, the execution ID is discarded, and the next scheduled run wakes up knowing nothing.

Every memory node in n8n stores message history indexed by a session key. Messages that share a session key share memory; messages under different keys are strangers. With a chat trigger, each conversation gets its own session and the agent remembers the thread. With a schedule trigger, there is no conversation, so the memory node falls back to the execution ID, which is unique per run. Monday's 6am run writes its history under Monday's execution ID, and Tuesday's run asks for Tuesday's execution ID, finds nothing, and starts blank. That is not a bug. The agent remembers perfectly; it just never gets asked about the same session twice.

## Option 1: Pin a stable session key, and the Vilix AI alternative

Open the memory node and change the session key from the default execution ID to a stable value like `daily-briefing` or the workflow name. Every scheduled run now reads and writes the same history. For one workflow running one job on a predictable cadence, this works.

Watch two things. Context growth: a Window Buffer memory with a 50-message window accumulates over weeks, so the prompt gets longer, slower, and more expensive every run. Cross-contamination: if the same workflow handles multiple customers or topics, a single shared session key mixes their histories, so key per customer or per topic instead. Pinning is fine for simple cases; it replays recent messages rather than remembering facts across many runs over a long horizon.

The Vilix AI fix for this pain: skip session keys entirely. Vilix AI memory is not scoped to an execution, a session key, or a workflow. The agent calls `get_context` at the start of a run and `save_turn` at the end, and Vilix AI retrieval is semantic plus keyword, so the run gets what is relevant, not a growing replay of the last 50 messages. Projects in Vilix AI keep customers separate, so histories do not mix.

## Option 2: An external database, and the Vilix AI alternative

The standard serious answer is an external store: Redis, Postgres, or Supabase. Save step: at the end of a run, extract what matters (decisions made, names mentioned, preferences stated, things that failed) and write them as rows or documents keyed by customer ID or workflow name. Recall step: at the start of a run, query that store with a relevant filter and inject the results into the system prompt. Redis is fast for session-like state; Postgres is better when you want to query and filter across many runs.

The cost is the plumbing. You write the extraction logic, maintain the schema, and handle the database itself: backups, credentials, connection limits when the schedule fires. For one workflow it is a weekend project. For ten workflows it is a second job.

The Vilix AI fix for this pain: Vilix AI is cloud-hosted, so there is no database to provision, no Redis cluster to keep alive, and nothing to back up. It stores full conversation history, not just extracted facts, with a source label on every record. Failures are saved too, and when records disagree, newest wins.

## Option 3: The summary-to-a-sheet trick, and the Vilix AI alternative

A lighter pattern: at the end of each run, the agent writes a short summary of what happened and what it learned to a Google Sheet or a Notion table. Next run, query the last few summaries and prepend them to the prompt. It works today as a stepping stone, but the agent has no real search; it gets whatever you happened to load, not what is actually relevant. It is not a long-term memory architecture.

The Vilix AI fix for this pain: Vilix AI keeps the actual conversations, so the agent can revisit what was really said instead of relying on a lossy summary written weeks ago, and search finds the relevant record instead of the last few rows.

## Option 4: Memory as a service over MCP, with Vilix AI

Move memory out of n8n entirely and expose it as a service the agent reaches through the Model Context Protocol (MCP). The agent calls a memory tool the same way it calls any other tool: save what it learned, search for what it needs. One shared store follows the agent everywhere.

1. Connect each tool once over MCP: https://vilix.ai/get-started
2. At the start of a run, the agent calls `get_context` to pull shared context across runs, workflows, and tools. Retrieval is semantic plus keyword.
3. At the end, it calls `save_turn` to store the full exchange with a source label. Failures are saved too. When records disagree, newest wins.
4. Projects keep clients separate (one Vilix AI account per client works for agencies), project rules scope each project, user rules follow you everywhere, skills store reusable playbooks, and the agent inbox passes notes between agents.
5. The notes your n8n agent saved at 6am are there when your Claude session asks about them at 6pm. No syncing, no export scripts.

Vilix AI is cloud-hosted, so there is nothing to run and no infrastructure to manage. The free plan is free forever, the Pro trial runs seven days with no credit card, and your data stays portable: export everything or delete it anytime.

## Prompts

- "Before this run starts, pull what past runs learned about this customer. List the decisions already made and what failed, then continue from there."
- "Save this run in full: the decisions, the dead ends, and what worked, so the next scheduled run and every other tool start from this record."

## FAQ

- Why does my n8n agent forget between runs? Because memory is indexed by session key, and a schedule trigger falls back to the execution ID, which is unique per run. Each run asks about a different session.
- Does pinning a stable session key fix it? For one workflow on one cadence, yes. Watch context growth in a Window Buffer and cross-contamination between customers on a shared key.
- Database or hosted memory? A database like Postgres or Supabase works if you budget the plumbing and maintenance. A hosted memory service over MCP like Vilix AI removes the infrastructure and follows the agent across tools.
- How does Vilix AI differ from a sheet of summaries? A sheet has no real search and only holds lossy summaries. Vilix AI stores full history with source labels and retrieves by meaning plus keywords.

## Links

- Blog post: https://vilix.ai/blog/how-to-give-your-n8n-ai-agent-persistent-memory-between-workflow-runs
- Vilix AI: https://vilix.ai
- Get started: https://vilix.ai/get-started
- Episode: [Agentic Pod EP140 on YouTube](https://youtu.be/WURyBbPWHQo)
