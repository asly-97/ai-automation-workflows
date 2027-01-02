# Does pg-boss Remember Between Runs?

Episode: [Agentic Pod EP142 on YouTube](https://youtu.be/ujb2tPcHemE)

Source: https://vilix.ai/blog/does-pg-boss-remember-between-runs (Vilix AI blog post "Does pg-boss Remember Between Runs? Jobs Are Stored in Postgres. The Next Job Still Starts With Only Its Data.", read in full 2027-01-02).

## The short answer

No. pg-boss stores the job, its data, and its state until a worker runs it, and it can keep a completed job for a retention window. The next job still starts with only the data it was sent with. What the last run found, decided, or already handled is not passed along.

## A job is a row, and its data is chosen at send time

Sending a job creates a row in pg-boss's own schema in Postgres. That row holds the queue name, the data payload passed to `send()`, and the delivery options chosen at that moment: priority, a start time for delayed work, retry limits and delays, an expiration window (15 minutes active by default), and uniqueness settings such as singleton or debounce keys. A worker registered with `work()` then fetches a ready job and receives that job object, including its id and its data.

Every field answers an execution question: which queue, with which data, when ready, how long active, how many retries. None answers a work question: which records did yesterday's run already process, which exception did a person approve, or which conclusion should today's run build on? The data is also fixed in advance by the code that calls `send()`. If the sending code does not already know a fact at send time, the next job does not learn it from pg-boss.

The Vilix AI fix for this pain: the job writes what it learned to Vilix AI at the end of the run, with a source label, instead of relying on send-time data. The next job calls `get_context` before it acts and starts from the full record, not from a payload frozen before the last run happened.

## Completed is a state, not a briefing for the next job

When a handler finishes, pg-boss moves that job to completed. A completed job can carry output data from that one job, and a person or another piece of code can look that specific job up by its id. Completed jobs are not kept as a growing memory: by default they are deleted after a retention period, with `deleteAfterSeconds` set to seven days after completion.

pg-boss does not assemble completed jobs into a briefing. It does not take yesterday's output, merge it with the outputs before it, and hand the result to tomorrow's handler. A handler that wants yesterday's result has to fetch that exact job itself, know its id, and interpret the output itself. Failure follows the same boundary: a failed job can be retried with backoff, can expire, and can move to a dead letter queue if one is configured, but a retry receives the same queue and the same data, with no note about what the first attempt finished or what a person decided after seeing the failure.

The Vilix AI fix for this pain: Vilix AI stores full conversation history, not just extracted facts, and failures are saved too. When records disagree, newest wins. Nothing is deleted on a seven day retention clock, and retrieval is semantic plus keyword, so the next run finds the relevant record without knowing a job id.

## Schedules remember when, not what was learned

A pg-boss schedule stores a queue name, a cron expression, and the data and options to use each time, so a job can be created every day or every hour without outside code sending it again. That makes the timing durable, even across restarts.

A schedule changes nothing about knowledge. Every firing creates a fresh job from the stored schedule entry, with the same stored data. If Monday's run discovered that a lead was already contacted, that a report was already sent, or that a source had changed its format, Tuesday's scheduled job does not receive that discovery unless some outside system updated the schedule's data or the handler loads it from somewhere else. The schedule is an excellent clock. A clock is not a memory of the work.

The Vilix AI fix for this pain: the memory lives outside the schedule entry. The handler loads it at run start with `get_context`, so every firing, on any schedule, starts briefed with what earlier runs established.

## Keep the queue, add one shared memory beside it, with Vilix AI

None of this is a reason to replace the queue. pg-boss does the job it promises: durable jobs in Postgres, workers claiming with SKIP LOCKED, retries with backoff, cron schedules, dead letter queues, priorities, and singleton and debounce policies, all without a separate queue service. The gap appears when the job is an AI agent step in a recurring automation, because that step needs a past, not just a trigger, across every tool in the workflow, not only inside one Postgres schema.

1. Connect each tool once over MCP: https://vilix.ai/get-started
2. Before the job acts, it calls `get_context` to check what earlier runs already found, which items are already handled, and which corrections a person already gave. Retrieval is semantic plus keyword.
3. After the job finishes, it calls `save_turn` to save its findings back with a source label. Failures are saved too. When records disagree, newest wins.
4. Projects keep clients separate (one Vilix AI account per client works for agencies), project rules scope each project, user rules follow you everywhere, skills store reusable playbooks, and the agent inbox passes notes between agents.
5. The pg-boss worker reads Vilix AI at 6am, and your Claude session, Cursor, ChatGPT, or the Slack review thread reads the same memory later. No syncing, no export scripts.

Vilix AI is cloud-hosted, so there is nothing to run and no infrastructure to manage: no extra database to provision and no memory service to deploy next to the worker. The free plan is free forever, the Pro trial runs seven days with no credit card, and your data stays portable: export everything or delete it anytime.

## Prompts

- "Before this job acts, pull what past runs learned about this queue. List the items already handled, the decisions already made, and what failed, then continue from there."
- "Save this run in full: the findings, the dead ends, and the corrections a person gave, so the next firing and every other tool start from this record."

## FAQ

- Does pg-boss remember between runs? No. It stores the job, its data, and its state, and can keep a completed job for a retention window. The next job starts with only the data it was sent with.
- Can I pass context through the job data? Only facts the sending code already knows at send time. A finished job does not automatically write what it learned into the next job's data.
- How long do completed jobs last? By default they are deleted seven days after completion, set by `deleteAfterSeconds`. Even while they exist, pg-boss does not merge them into a briefing.
- Does a retry know what the first attempt finished? No. A retry receives the same queue and the same data. It is not told what the first attempt completed or what a person decided after the failure.
- How does Vilix AI differ from the job table? The job table answers execution questions inside one Postgres schema. Vilix AI is one shared memory over MCP that every run and every tool reads and writes, with full history, source labels, and semantic plus keyword search.

## Links

- Blog post: https://vilix.ai/blog/does-pg-boss-remember-between-runs
- Vilix AI: https://vilix.ai
- Get started: https://vilix.ai/get-started
- Episode: [Agentic Pod EP142 on YouTube](https://youtu.be/ujb2tPcHemE)
