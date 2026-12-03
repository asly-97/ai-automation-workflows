# Taskiq Remembers the Return Value. Give Your Recurring Tasks Memory That Lasts

Taskiq is a modern async task queue for Python. A broker message carries a task name, its arguments, and its labels. That is delivery, and Taskiq does it well. It is not memory: two messages for the same task, sent a week apart, have no built in link, the optional result backend stores one return value under one task ID for a caller who kept that ID, TaskiqState holds worker resources rather than run history, and the scheduler carries timing forward and nothing else. This guide shows what actually persists, where the gaps bite a recurring AI task, and the architecture that fixes them: memory stored outside the queue, in Vilix AI, read by every run.

Episode: [Agentic Pod EP81 on YouTube](https://youtu.be/Azvq_ghTQHk)
Full post: [Does Taskiq Remember Between Runs?](https://vilix.ai/blog/does-taskiq-remember-between-runs/)

## The problem, concretely

- Monday's run discovered a lead had already replied. Tuesday's run sends a follow up anyway, because nothing carried that finding forward.
- A run returns a short success status while its real value, the material it read and the correction it received, is stored nowhere.
- A result sits in Redis under an old task ID that nobody kept, so the next run never consults it.
- The worker restarts, startup rebuilds its state, and the history of prior runs is not rebuilt with it.

Taskiq is doing its job. The problem is expecting a queue to be a memory.

## What actually persists

- The broker message: task name, arguments, and labels for scheduling or retries. A durable broker can keep the message itself alive across a restart.
- The result backend, only if configured with with_result_backend: one result object per task ID, holding whether it errored, its return value, execution time, and labels, in a backend such as Redis, PostgreSQL, or MongoDB.
- Results can expire depending on backend settings, and keeping a result after a read is itself a setting, keep_results, on several backends.
- TaskiqState: shared worker resources such as an HTTP client or a database pool, built at startup and shared while tasks run.
- The schedule: when to fire, for example an hourly or daily cron label. Nothing about prior outcomes.

## The gaps that bite

| Limit | What happens | Why it hurts |
| --- | --- | --- |
| No link between messages | Each kick is an independent message with only its arguments | The next run cannot see what the previous run found, handled, or decided |
| Result backend is caller driven | The next run never loads the previous result automatically | Someone must keep the task ID, call get_result or wait_result, extract what matters, and pass it in by hand |
| A return value is narrow | Reasoning, source material, and human corrections are not in it | The real value of an AI run is lost even when its status survives |
| State is not history | TaskiqState is rebuilt at worker startup | A database pool answers queries; it does not say what last night's query returned |
| The schedule carries timing only | Monday and Tuesday instances share a function and argument shape | They share no findings, so recurring work restarts from zero |

## Your options, honestly

| Option | How it works | Where it strains |
| --- | --- | --- |
| Thread the result forward by hand | Keep each task ID, fetch its result, pass it into the next call | Works until IDs, expiry, and extraction logic become their own project |
| A hand built side store | A table or Redis key the task reads at the start and updates at the end | Needs schema, retention, cleanup, and retrieval rules, and stays private to that one task |
| A shared memory layer outside the queue | One store outside every tool: each run reads what is relevant before it acts and saves what it learned when it finishes | Fixes the gaps at once: shared across runs, tools, and schedules, with retrieval built in |

## The fix: one memory every run can read, in Vilix AI

Vilix AI is a cloud-hosted memory layer your tools and agents reach over MCP, so there is no result store to provision for memory and no side table to design. The scheduled Taskiq task, the webhook handler, the chat assistant, and the coding tool all read and write the same memory, instead of each keeping private notes.

The loop is two calls:

1. `get_context` loads relevant context before a run acts. Retrieval combines semantic search with keyword matching, so concepts are found by meaning while exact strings like IDs and names are matched literally.
2. `save_turn` stores what the run learned when it finishes: what it processed, what it decided and why, what failed, and what a person corrected.

What Vilix AI holds for you:

- Full conversation history, not just extracted facts or one return value, so a later run can revisit why a decision was made.
- One memory for every run and every tool, instead of a result per task ID that nothing reads.
- Correct a fact once and the newest version is what every tool sees.
- One Vilix AI account per client for agencies, so each client's context stays separate.
- Your data stays yours: export everything anytime, or delete it.
- The free plan is free forever, and the 7-day Pro trial needs no credit card.

Taskiq does not need replacing. Keep it for reliable delivery, and let Vilix AI do the remembering it was never designed to do.

## Prompts to copy

For any recurring Taskiq task that should use shared memory, put the loop in its instructions:

```text
First, search memory for what previous runs of this task processed, decided, and were corrected on. Then do the work, skipping anything already handled. Then store the key findings, decisions, corrections, and open items back to memory before you finish.
```

## FAQ

**Does Taskiq remember between runs?**
It delivers the arguments it was given, and, if a result backend is configured, it can keep one return value under one task ID for a caller who kept that ID. It does not hand the next run the findings, reasoning, or corrections of the previous run.

**Is the result backend the same as memory?**
No. A result backend stores a return value so a caller can fetch it with get_result or wait_result. The next scheduled task does not load it automatically, does not receive it as an argument, and cannot search past results by task name.

**Is TaskiqState run memory?**
No. TaskiqState holds shared worker resources, such as an HTTP client or a database pool, set up at startup. It is not a record of completed work, and it is rebuilt when the worker restarts.

**How does Vilix AI give a Taskiq task memory?**
Vilix AI is a cloud hosted memory layer connected over MCP. The task calls get_context before it acts and save_turn after it works, so each run starts from what every previous run learned, and the same memory is reachable from every tool in the stack.

## Links

- Vilix AI: https://vilix.ai
- Get started: https://vilix.ai/get-started
- Full post: https://vilix.ai/blog/does-taskiq-remember-between-runs/
- Episode: https://youtu.be/Azvq_ghTQHk
