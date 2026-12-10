# Procrastinate Remembers the Job. Give the Next Job a Memory It Can Load

Procrastinate is a PostgreSQL-based task queue for Python. A function is decorated as a task, calling it in a special way defers a job instead of running the function on the spot, and a worker picks that job up elsewhere, now or in the future. Deferring writes a job row in Postgres holding the task name, the arguments passed at defer time, the queue, the scheduled time, and the priority, along with any lock or queueing lock. Jobs move from todo to doing to succeeded or failed. That status record is genuinely useful for an operator, but it is a verdict, not a summary, and nothing delivers it to the next job. This guide shows what actually persists, where the gap bites, and the architecture that fixes it: memory stored outside the job row, in Vilix AI, read by every run and every tool.

Episode: [Agentic Pod EP95 on YouTube](https://youtu.be/M6FVi_S5_XY)
Full post: [Does Procrastinate Remember Between Runs?](https://vilix.ai/blog/does-procrastinate-remember-between-runs/)

## The problem, concretely

- On Monday a daily job checked its sources, contacted a lead, and a person approved one exception by hand.
- On Tuesday the same periodic task was deferred again with the same setup in its arguments. It contacted that same lead again and redid settled work.
- Procrastinate stored every job row correctly. Remembering the work was never assigned to it.
- A job that waits in Postgres for a week arrives with exactly the arguments it was given on day one, and nothing learned by jobs that completed in between.

## What actually persists

- The job row: task name, arguments passed at defer time, queue, scheduled time, priority, and any lock or queueing lock, written when the task is deferred.
- The status: todo when a job is ready to be picked up, doing while a worker processes it, then succeeded or failed. An operator can query the jobs table to see what is waiting, stuck, or failed.
- Retries: a failed job can be attempted again under its retry settings.
- Periodic registrations: a task registered as periodic with a cron expression is deferred again at each matching time.
- Locks: jobs sharing a lock value cannot be in the doing state at the same time, and a queueing lock means only one job with that value can sit in the queue as todo at once.

## The gaps that bite

| Limit | What happens | Why it hurts |
| --- | --- | --- |
| A row is an instruction, not a working memory | The next job is built fresh and handed only the arguments stored with its row | Everything the previous job learned stays out of the next job unless application code saved and reloads it |
| A status is a verdict, not a summary | Succeeded says the function returned without raising. It does not say which sources were checked, which items were skipped and why, which output a person corrected, or which lead was already contacted | A finished record cannot brief a successor, and the queue never merges it into new arguments |
| Retries rerun, they do not learn | A new attempt receives the same original arguments, not a note about why the last attempt failed | The same settled questions get re-answered |
| Periodic tasks repeat the call | Tuesday's firing does not open Monday's run, summarize it, or brief itself before starting | A daily job and its next instance share a schedule, not findings |
| Locks coordinate, they do not remember | A lock answers who may run now; it never answers what the last run already knows, and stores nothing a finished job learned | Ordering protects data, it does not brief the next run |

## Your options, honestly

| Option | How it works | Where it strains |
| --- | --- | --- |
| Arguments alone | Pass everything the next run needs as defer arguments | Only works for fields predicted in advance, and judgments are not fields |
| Save findings in application tables | Yesterday's job writes its conclusions to app tables that today's job loads before reasoning | Your schema, your retrieval code, your maintenance, and only inside this one app |
| A shared memory layer outside every job | One store every run and tool reaches: each run reads what is relevant before it acts and saves what it learned when it finishes | Fixes the gaps at once: shared across runs, apps, and tools, with retrieval built in |

## The fix: one memory every run can load, in Vilix AI

Vilix AI is a cloud-hosted memory layer your agents and tools reach over MCP, so there is zero infrastructure to deploy or manage next to Postgres. A Procrastinate worker, the chat tool used to review its output, and every other connected agent read and write one shared memory instead of separate local notes. Vilix AI stores full conversation history, not just extracted facts, so a later run can revisit what was actually said and decided, in full context.

The loop is two calls:

1. `get_context` loads relevant context before a run acts. Retrieval combines semantic search, so recall finds what you meant, with keyword search, so exact strings like lead names match literally.
2. `save_turn` stores what the run learned when it finishes: the exchange, the decision, and any correction.

What Vilix AI holds for you:

- Full conversation history, not just extracted facts, so a later run can revisit why an earlier run contacted a lead, plus projects, tasks, and reusable rules and skills.
- Source labels on saved turns, so you can see which run saved what.
- Correct a fact once and the newest write wins, so every connected agent follows it going forward.
- One Vilix AI account per client for agencies, so each client's context stays separate.
- Your data stays yours: export everything anytime, or delete it. Your call.
- Start free forever, or try Pro for 7 days, no credit card.

## Setup sketch

1. Connect Vilix AI to the tools you already use from https://vilix.ai/get-started (under two minutes per tool).
2. At the top of your Procrastinate task, call `get_context` with the task name and today's inputs, and brief the run with what comes back before it acts.
3. At the end of the task, call `save_turn` with the run's findings, decisions, and any human corrections, under a source label that names the task.
4. Keep Procrastinate exactly as it is for deferring, scheduling, retries, and locks. It decides when work happens. Vilix AI decides what each run knows.

## Prompts to copy

Before the run acts:

```text
Before you start, use Vilix AI get_context for this task and today's inputs.
List what previous runs already handled, decided, or were corrected on.
Do not redo settled work. Flag anything that contradicts the newest saved decision.
```

After the run finishes:

```text
Use Vilix AI save_turn to store this run: what you checked, what you decided,
what you skipped and why, and any correction a person gave you.
Label the source with this task's name so the next firing can find it.
```

## FAQ

**Does Procrastinate remember between runs?**
It remembers jobs: each deferred job is a row in Postgres with its task name, arguments, queue, scheduled time, and priority, and each job keeps a status of todo, doing, succeeded, or failed. A new job starts with only its own arguments. What a previous job concluded is never passed on automatically.

**Do finished Procrastinate jobs brief the next run?**
No. A status is a verdict for the operator, not a summary. Succeeded does not record which sources were checked, which items were skipped, or which lead was contacted, and nothing delivers even the verdict into the next job's arguments.

**What does a periodic task remember in Procrastinate?**
The schedule. A periodic task is deferred again at each cron time with the same call. Tuesday's firing does not open Monday's run or brief itself from it.

**Do locks share knowledge between jobs?**
No. A lock stops jobs sharing a lock value from running at the same time, and a queueing lock keeps only one such job waiting. Both coordinate execution; neither stores what a finished job learned.

**How does Vilix AI give a Procrastinate job memory every run can share?**
Vilix AI is a cloud hosted memory layer connected over MCP. The task calls get_context before it reasons and save_turn after it works, so periodic jobs, chat assistants, coding tools, and other scheduled agents all read and write one memory.

## Links

- Full post: https://vilix.ai/blog/does-procrastinate-remember-between-runs/
- Vilix AI: https://vilix.ai
- Get started: https://vilix.ai/get-started
