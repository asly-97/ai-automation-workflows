# Dagster Remembers Every Run. Give Your AI Steps a Memory They Can Read

Dagster keeps an excellent record and no agent memory. Run storage keeps the history of runs with per run event logs and compute logs, so an operator can replay a failed step at 3 AM and see which op ran, what it emitted, and where it stopped. Materialized assets persist through an IO manager, so a later run can load yesterday's asset as an input instead of recomputing it, with partitions extending that across days, clients, or regions. Sensor cursors persist too, so a sensor picks up from the last key or timestamp processed and avoids reprocessing the same files. None of these is a memory an AI step reads: a new run never opens the previous run's event log as input, an asset holds a value rather than the conversation and reasoning around it, and a cursor holds one position value rather than an accumulated past. This guide shows what persists, where the gap bites for scheduled AI steps, and the architecture that fixes it: shared memory in Vilix AI, read by every run and every tool.

Episode: [Agentic Pod EP103 on YouTube](https://youtu.be/6-fV5qhqhJ0)
Full post: [Dagster Remembers Every Run. Your AI Steps Still Start Each Run Blank.](https://vilix.ai/blog/dagster-remembers-every-run-your-ai-steps-still-start-each-run-blank/)

## The problem, concretely

- A scheduled run starts and its AI step receives a fresh prompt with none of the run history in it.
- The same exception can be flagged, and seen resolved, three nights in a row, because no run inherits the earlier conclusion.
- An asset can be loaded perfectly while the run still knows nothing about why a source was distrusted or which definition a reviewer settled on.
- Passing context through assets has to be designed in advance, asset by asset and job by job, and the asset graph is the wrong place to share the same past with a second job, a different orchestrator, or a daytime chat assistant.
- A sensor cursor answers where processing stopped and nothing else. It cannot hold patterns, edge cases, or corrections.

## What actually persists

- Run storage: history of runs, per run event logs, and compute logs for the person debugging a failure.
- Assets: outputs written through an IO manager to storage, loadable as inputs by later runs, with partitions across days, clients, or regions.
- Sensor cursors: one small value, typically the last key or timestamp processed, updated after each evaluation.

## The gaps that bite

| Limit | What happens | Why it hurts |
| --- | --- | --- |
| Records are addressed to people | A new run never opens the previous event log | Last night's conclusions never reach tonight's step |
| Assets carry data, not conversation | Reasoning lives around the work, not in the value | Settled questions get re-argued or quietly reversed |
| Sharing through assets is designed in advance | Asset by asset, job by job | A second job or tool cannot just read the past |
| A cursor remembers a position | One value overwritten each cycle | No history of patterns, edge cases, or corrections |
| The history grows, the runner starts empty | Both stay true at once | Scheduled steps re-derive the same findings on a loop |

## Your options, honestly

| Option | How it works | Where it strains |
| --- | --- | --- |
| Run history and event logs | Operators inspect what happened after the fact | The next run does not load them as input |
| Load yesterday's asset | Pipeline data flows forward as inputs | Values survive, reasoning does not |
| Sensor cursors | Incremental jobs resume from a position | A bookmark, not a past |
| Hand state through assets by design | Context modeled into the asset graph in advance | Stays inside that graph, job by job |
| A shared memory layer outside the orchestrator | One store every run and tool reaches: each run reads what is relevant before it acts and saves what it learned when it finishes | Fixes the gaps at once: shared across runs, platforms, and tools, with retrieval built in |

## The fix: one memory every run can load, in Vilix AI

Vilix AI is a cloud-hosted memory layer your agents and tools reach over MCP, so there is no infrastructure to run alongside your pipelines. A scheduled AI step connects to Vilix AI over MCP. At the start of a run it retrieves the relevant saved context, and at the end it saves what it did and decided. Vilix AI stores full conversation history, not just extracted facts, so the next run can revisit what was actually said and decided. Because the memory belongs to your Vilix AI account rather than to one job, the same memory is available everywhere: tonight's Dagster job, a step in a different automation tomorrow, and an assistant in a daytime chat.

The loop is two calls:

1. `get_context` loads relevant context before a run acts. Retrieval combines semantic search, so recall finds what you meant, with keyword search, so exact strings like asset names match literally.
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
2. Keep Dagster for what it is good at: run history, asset lineage, partitions, and sensor cursors.
3. At the top of each scheduled AI step, call `get_context` with the job name and today's inputs, and brief the step with what comes back before it acts.
4. At the end of the run, call `save_turn` with the run's findings, decisions, and any human corrections, under a source label that names the job.

## FAQ

**Does Dagster remember between runs?**
It keeps a record between runs: run history, event logs, materialized assets, and sensor cursors all persist. What it does not provide is agent memory, a shared readable past an AI step loads at the start of the next run.

**Can a later Dagster run load yesterday's asset?**
Yes. When an asset is materialized, its output is written through an IO manager to storage, and a later run can load that asset as an input when the code is written to load it. The asset holds a value, not the reasoning that produced it.

**What does a Dagster sensor cursor remember?**
A position. A sensor can store a cursor, typically the last key or timestamp processed, update it after each evaluation, and pick up next time from exactly where it stopped. It does not hold findings, decisions, or corrections.

**How does Vilix AI give a scheduled AI step memory between runs?**
Vilix AI is a cloud hosted memory layer connected over MCP. The step calls get_context at the start of a run to load what earlier runs decided, and save_turn at the end to store what it did, so scheduled steps, chat assistants, and other tools all read and write one memory.
