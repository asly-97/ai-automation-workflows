# Solid Queue Remembers the Job. Give the Next Job a Memory It Can Load

Solid Queue is the database-backed Active Job backend that ships as the default in Rails 8. Every job is written as a row in the solid_queue_jobs table before a worker touches it, holding the job class name, the serialized arguments, the queue name, the priority, an optional concurrency key, and timestamps. Around that master record, the execution tables (ready, scheduled, claimed, blocked, and failed executions) describe delivery: where a job is, when it should run, whether it finished, and how it failed. No table records what a job concluded or what the next job should do differently. This guide shows what actually persists, where the gap bites, and the architecture that fixes it: memory stored outside the job row, in Vilix AI, read by every run and every tool.

Episode: [Agentic Pod EP93 on YouTube](https://youtu.be/k8H_Hj8j6aM)
Full post: [Does Solid Queue Remember Between Runs?](https://vilix.ai/blog/does-solid-queue-remember-between-runs/)

## The problem, concretely

- On Monday morning a recurring job that reviews new support tickets learned that one account was already promised a credit, that one ticket had been taken over by a support lead, and that one question had already been answered yesterday inside another tool.
- On Tuesday morning the scheduler enqueued a fresh job. Its arguments carried a date range or a batch of ticket IDs, not Monday's judgments.
- The job repeated settled work and risked contradicting a decision already made.
- Solid Queue stored every job row correctly. Remembering judgments was never assigned to it.

## What actually persists

- The job row: class name, serialized arguments, queue name, priority, an optional concurrency key, and timestamps, written before a worker claims the job, surviving restarts, deploys, and crashed processes.
- Execution state: ready executions for jobs due now, scheduled executions for jobs due later, claimed executions for jobs a worker picked up, blocked executions held by a concurrency limit, and failed executions keeping the error for inspection.
- Finished jobs: by default a completed job is stamped with finished_at and its row stays in solid_queue_jobs until pruned.
- Recurring execution rows: keyed by the task and its run time, they stop the same slot being enqueued twice.

## The gaps that bite

| Limit | What happens | Why it hurts |
| --- | --- | --- |
| A row is an instruction, not a working memory | The next job is built fresh and handed only the arguments stored with its row | Everything the previous job learned stays out of the next job unless application code saved and reloads it |
| Results do not travel | A job's return value is never written back into its row | A finished row is an audit trail for people, never a briefing for a successor |
| Retries rerun, they do not learn | A retry re-runs the same job record with the same arguments; a new enqueue is a new row with no link to the earlier outcome | The same settled questions get re-answered |
| Recurring rows are dedup guards | The recurring execution row proves a slot was claimed; it stores no output and the new job does not read it | A daily job and its next instance share a task key and a schedule, not findings |
| Concurrency passes nothing | A concurrency key orders jobs for a record, then the second job starts with only its own arguments | Ordering protects data, it does not brief the next run |

## Your options, honestly

| Option | How it works | Where it strains |
| --- | --- | --- |
| Arguments alone | Pass everything the next run needs as enqueue arguments | Only works for fields predicted in advance, and judgments are not fields |
| Save findings in application tables | Yesterday's job writes its conclusions to app tables that today's job loads before reasoning | Your schema, your retrieval code, your maintenance, and only inside this one Rails app |
| A shared memory layer outside every job | One store every run and tool reaches: each run reads what is relevant before it acts and saves what it learned when it finishes | Fixes the gaps at once: shared across runs, apps, and tools, with retrieval built in |

## The fix: one memory every run can load, in Vilix AI

Vilix AI is a cloud-hosted memory layer your agents and tools reach over MCP, so there is zero infrastructure to deploy or manage next to the queue database. A Solid Queue job, a chat assistant, a coding tool, and another scheduled agent can all work from one shared memory instead of separate notes. Vilix AI stores full conversation history, not just extracted facts, so a later run can revisit what was actually said and decided, in full context.

The loop is two calls:

1. `get_context` loads relevant context before a run acts. Retrieval combines semantic search, so recall finds what you meant, with keyword search, so exact strings like ticket IDs match literally.
2. `save_turn` stores what the run learned when it finishes: the exchange, the decision, and any correction.

What Vilix AI holds for you:

- Full conversation history, not just extracted facts, so a later run can revisit why an earlier run promised a credit, plus projects, tasks, and reusable rules and skills.
- Source labels on saved turns, so you can see which run saved what.
- Correct a fact once and the newest write wins, so every connected agent follows it going forward.
- One Vilix AI account per client for agencies, so each client's context stays separate.
- Your data stays yours: export everything anytime, or delete it. Your call.
- Start free forever, or try Pro for 7 days, no credit card.

## Setup sketch

1. Connect Vilix AI to the tools you already use from https://vilix.ai/get-started. Each tool takes under two minutes.
2. Give the AI step inside your Solid Queue job its own Vilix AI API key, sent as a Bearer <redacted> to https://api.vilix.ai/mcp.
3. At the start of the job, call `get_context` for the accounts and tickets it is about to process, and pass the returned briefing into the model step.
4. At the end of the job, call `save_turn` with what the run processed, what it decided and why, and anything the next run must not redo.
5. Keep Solid Queue doing delivery: enqueueing, claiming, scheduling, retrying, and recurring work stay exactly as they are.

## Prompts that work

- "Before reviewing this account, load what was decided about it yesterday and say whether your review agrees."
- "When you finish, save what you processed, what you decided and why, and anything the next run must not redo."
- "If today's evidence contradicts a saved decision, follow today's evidence and save the correction so the newest write wins."

## FAQ

**Does Solid Queue remember between runs by default?**
It remembers jobs: each job is a durable database row with its class, arguments, and delivery state, and finished rows stay until pruned. A new job starts with only its own arguments. What a previous job concluded is never passed on automatically.

**Do finished Solid Queue jobs brief the next run?**
No. A finished row keeps the arguments the job started with, stamped with finished_at. It is an audit trail for people. A job's result is not written back into its row and no successor reads it.

**What does a recurring task remember in Solid Queue?**
The recurring execution row, keyed by task and run time, records that a slot was already enqueued so it is not duplicated. It stores no output from the previous run, and the newly enqueued job does not read it for context.

**How does an AI step inside a Solid Queue job connect to Vilix AI?**
With an API key sent as a Bearer <redacted> to https://api.vilix.ai/mcp. The job loads relevant context with get_context before it reasons and saves each run with save_turn, the same memory your other connected tools use.

## Links

- Full post: https://vilix.ai/blog/does-solid-queue-remember-between-runs/
- Vilix AI: https://vilix.ai
- Get started: https://vilix.ai/get-started
