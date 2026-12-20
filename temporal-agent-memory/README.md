# Temporal Replays One Run Perfectly. Vilix AI Remembers Every Run

Crash the worker, redeploy the fleet, wait a month, and a Temporal execution resumes at the exact line it left. Inside one workflow execution, Temporal remembers everything: the event history is an ordered, durable log of every activity, timer and signal, persisted by the Temporal Service as the source of truth, and replay rebuilds state by feeding recorded results back instead of doing the work twice. Between executions, it remembers nothing at all. A new execution of the same definition starts with only its input and an empty history, Continue-As-New carries forward only what your code deliberately packs, and fifty nightly executions produce fifty histories the fifty-first cannot consult. This guide shows what Temporal genuinely remembers, where its boundary sits, and the architecture that fixes the gap: Temporal for durable execution, Vilix AI as the memory that lives outside the execution.

Episode: [Agentic Pod EP115 on YouTube](https://youtu.be/v3_uvk4qYM8)
Full post: [Does Temporal Remember Between Runs? An Event History Replays One Execution Perfectly. The Next Execution Starts With Only Its Input.](https://vilix.ai/blog/does-temporal-remember-between-runs/)

## The problem, concretely

- A weekly vendor-review workflow clears two of three borderline invoices in week one, with reasons tied to context the agent worked out during the run.
- The model call runs as an activity, so its result is recorded in that execution's event history and replayed faithfully for every later step that week.
- In week two, a new execution starts with fresh input and an empty history. Week one's reasons sit in a closed event log that nothing reads.
- The agent re-derives the same borderline calls from zero, can land on the opposite answer, and has no way to notice the contradiction.

## What Temporal actually gives your agents

- The event history: a complete, ordered, durable log of one execution (start and input, activities scheduled and completed, timers fired, signals received), persisted by the Temporal Service as the source of truth.
- Replay instead of snapshots: a worker re-runs the workflow code from the beginning and replays the history step by step; a finished activity does not run twice, its stored result is fed back.
- Signals and queries: data delivered into a running workflow becomes a permanent history event, and queries read the current state of a living execution from outside.
- Durable timers: an execution can sleep for months and resume exactly where it left off.
- Continue-As-New: an execution closes itself and starts fresh, carrying only the state the code deliberately passes as the new input.

## The boundary Temporal draws on purpose

| Boundary | What it means | Why it hurts recurring AI work |
| --- | --- | --- |
| One history per execution | The log is addressed by workflow ID and run ID; the next execution starts empty | Fifty executions produce fifty histories the fifty-first cannot consult |
| Continue-As-New packs by hand | Only deliberately passed input survives the handoff | Easy for counters and cursors; judgment and reasons are exactly what gets left behind |
| Deterministic code rules | No raw clock reads or random numbers in workflow code; side effects live in activities | Real engineering discipline you maintain yourself |
| Extraction is your code | Nothing promotes a run's lessons into a shared memory automatically | Every workflow needs its own memory plumbing, or none happens |
| Recall is your code | Nothing offers a new execution a view into its predecessors' histories | The recurring run re-derives what it already decided |

## Your options, honestly

| Option | How it works | Where it strains |
| --- | --- | --- |
| Temporal alone | Rely on each execution's own event history | Perfect inside one run, blank between runs |
| Temporal plus a DIY memory store | Write run conclusions to a database inside activities, read them back next run | Your extraction prompts, schema, ranking and retrieval wiring, per workflow, forever |
| Temporal plus a shared memory layer over MCP | Agents save and load context in Vilix AI over MCP, the same memory across runs and tools | Temporal keeps durable execution; the memory outlives every execution |

## The Vilix AI fix, step by step

1. Connect each tool to Vilix AI once over MCP (ChatGPT, Claude, Codex, Cursor, your Temporal activity code, and every other automation in the stack).
2. At the start of a run, the agent calls get_context and loads what past runs decided, promised and learned, retrieved with semantic plus keyword search.
3. The run executes on Temporal as usual, with replay-perfect memory inside the execution.
4. At the end, the agent calls save_turn, storing the full conversation history, not just extracted facts, so the reasoning behind a decision is what the next run retrieves.
5. When two tools write conflicting facts, last write wins, so every tool reads one coherent record.
6. Use projects and project rules for per-workflow context, personal rules for the operator, and skills for reusable procedures. Agencies keep one Vilix AI account per client so client context stays separate.
7. Export or delete the memory at any time. Start free forever, try Pro free for 7 days, no credit card.

## Prompts

Run start:

```text
Before planning, call get_context for this workflow and client. List what past runs
decided, what is still open, and anything that contradicts today's input. If a past
decision covers a case in today's input, follow it and say which run set it.
```

Run end:

```text
Call save_turn with this run: what was decided and why, what was sent, what is still
open, and any fact a future run must not contradict.
```

## FAQ

**Does Temporal remember between runs?**
Inside one execution, yes, with a fidelity most platforms never approach: the event history replays the execution perfectly after any crash or redeploy. Between executions, no: each new execution starts with only its input and an empty history of its own.

**What is Continue-As-New, in memory terms?**
The honest handoff. The execution closes and a fresh one starts, carrying only what the code deliberately packs into the new input. Whatever deserves to survive must be selected and packaged by the developer.

**Why not just query the old event histories?**
Nothing in the platform offers a new execution a view into its predecessors' histories, and a closed history holds execution events, not the extracted, retrievable memory a new run needs before it plans.

**How does Vilix AI give a scheduled agent memory between runs?**
Connect each tool to Vilix AI once over MCP. The agent calls get_context at run start and save_turn at run end, so the next run reads what the last run decided, promised and sent, conflicts resolve with last write wins, and the same memory is shared with your other tools.
