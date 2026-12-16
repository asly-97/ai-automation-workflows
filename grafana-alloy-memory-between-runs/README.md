# Grafana Alloy Remembers the Data. Give Your Agents a Memory for the Decisions

Grafana Alloy is the telemetry collector that replaced Grafana Agent: one process, built from components wired into pipelines, collecting metrics, logs, traces, and profiles and forwarding them to wherever they belong. It restarts constantly in real deployments, for config reloads, upgrades, and pod rescheduling. When Alloy comes back, what does it still know? The documented answer is real, useful, and entirely about data in motion: a positions file for log offsets, a write-ahead log for undelivered metrics, and an optionally persistent queue for OpenTelemetry exports, all of it only as durable as the --storage.path volume. None of it is about reasoning. Yesterday's incident summary, the hypothesis that was ruled out, the escalation that was already sent, and the threshold that was tuned for a reason live nowhere in Alloy. This guide shows what persists, where the wall sits, and the architecture that fixes it: shared memory in Vilix AI, read by every run and every tool.

Episode: [Agentic Pod EP107 on YouTube](https://youtu.be/0V_sQfSgJmE)
Full post: [Does Grafana Alloy Remember Between Runs?](https://vilix.ai/blog/does-grafana-alloy-remember-between-runs/)

## The problem, concretely

- A scheduled agent reviews the night's telemetry, summarizes an incident, or checks whether yesterday's anomaly came back. Alloy hands it perfectly continuous data and none of its own past.
- The agent retries a hypothesis that was already ruled out yesterday, because the ruling-out lives nowhere readable.
- It sends the same escalation a second time, because the first send was never recorded anywhere the next run can read.
- What was decided, what is pending, and what changed since last run are exactly the three things a scheduled agent needs, and none of them lives in a positions file, a WAL, or a queue.

## What actually persists

- Component state on disk: each component stores data in a subdirectory named by its fully qualified name, under the location set by the --storage.path flag on alloy run.
- The positions file: loki.source.file stores read offsets in its data path, so tailing resumes from the same spot after a restart instead of rereading the file or skipping unread lines. tail_from_end decides what happens when no stored position is found, and legacy_positions_file converts the older format.
- The remote write WAL: prometheus.remote_write buffers unsent metrics during intermittent network problems and repopulates the in-memory cache after a restart. The log lives in a component-specific directory relative to the storage path, tuned by the wal block.
- The otelcol sending queue: otelcol.exporter.otlp has sending_queue enabled by default, an in-memory buffer with a default queue size of 1000 batches and 10 parallel consumers. Pass an otelcol.storage component to the storage argument and it becomes a persistent queue, processed on startup after a kill or restart.
- The durability line: Grafana's requirements documentation says the WAL persists across restarts only when persistent storage is configured with --storage.path. By default data sits in a temporary directory, and without persistent storage Alloy loses buffered data on restart.

## The gaps that bite

| Limit | What happens | Why it hurts |
| --- | --- | --- |
| Alloy state is delivery state | Positions, buffered samples, and queued exports survive | None of it records why a spike mattered or how an investigation ended |
| Durability depends on the volume | Skip the persistent mount and a restart is a reset | State the components intended to keep is lost with the container |
| The WAL empties on success | Once delivery succeeds, the WAL's job is done | No record remains of what was delivered or what it meant |
| The positions file answers one question | How far into this file did reading get | It says nothing about what those log lines meant or what anyone decided |
| Pipeline state stays in the pipeline | The state sits inside Alloy's storage path | Your Claude session and your n8n workflow cannot read that past, so every tool builds its own memory silo |

## Your options, honestly

| Option | How it works | Where it strains |
| --- | --- | --- |
| Alloy state only | Positions file, WAL, and sending queue under --storage.path | Delivery memory only: the agent on top still starts from zero |
| Persistent volume everywhere | Mount --storage.path on durable storage for every deployment | Correct and necessary for data, and it still holds no decisions |
| Hand-rolled run notes | The agent writes summaries to a file or database you maintain | You own the schema, the retrieval, and the habit of reading it back |
| A shared memory layer over MCP | Agents save and load context in Vilix AI over MCP, the same memory across runs and tools | Fixes the gaps at once: shared across runs and tools, with retrieval built in |

## The fix: one memory every run can load, in Vilix AI

Vilix AI is a cloud-hosted memory layer your agents and tools reach over MCP, so an automation gains memory without gaining another volume to mount or another state directory to protect. The agent summarizing telemetry, the assistant investigating it, and the workflow following up can all read and write one shared context instead of each rebuilding a private one. Vilix AI keeps the full conversation history, not just extracted facts, so an agent can recover how a conclusion was reached, not only that it exists.

The loop is two calls:

1. `get_context` loads relevant context before a run acts. Retrieval combines semantic search, so recall finds what you meant, with keyword search, so exact strings like alert names match literally.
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
2. Point your scheduled telemetry agent at Vilix AI over MCP, alongside its Alloy data sources.
3. At the top of every run, call `get_context` with the service or incident name and today's inputs, and brief the agent with what comes back before it acts. Make the recall unconditional, before any reasoning.
4. At the end of the run, call `save_turn` with the run's decisions, ruled-out hypotheses, escalations sent, and failures, under a source label that names the job.
5. Decide what gets remembered: what was decided, what is pending, and what changed since last run. Everything else can be re-derived.

## Prompts

- Run start: "Before you touch the telemetry, load your memory for this service. List what was decided last run, which hypotheses were already ruled out, and which escalations were already sent. Do not retry a ruled-out hypothesis unless the memory says conditions changed."
- Run end: "Save this run: every decision you made and why, every hypothesis you ruled out, every escalation you sent and to whom, and every approach that failed. Write it so tonight's run can pick up exactly where you stopped."

## FAQ

**Does Grafana Alloy remember between runs?**
Yes, in three narrow, well-built ways: a positions file for log offsets, a WAL for undelivered metrics, and an optionally persistent OpenTelemetry export queue, all of it only as durable as the --storage.path volume. That is delivery memory. It records nothing about what an agent concluded, decided, or promised.

**What is the positions file?**
The loki.source.file component stores a positions file in its own data path under --storage.path. It holds read offsets, so after a restart tailing picks up from the same spot. tail_from_end decides the starting point when no position is found, and legacy_positions_file converts the older format.

**What does the remote write WAL keep?**
prometheus.remote_write collects metrics into a write-ahead log that buffers unsent metrics during backend outages and repopulates the in-memory cache after a restart. It keeps samples waiting for delivery, not conclusions. Once delivery succeeds, its job is done.

**How do I give the agent on top of Alloy a memory?**
Give the pipeline its persistent volume, and give the agent one shared memory in Vilix AI. The agent calls get_context at run start and save_turn at run end over MCP, so tonight's run reads what last night's run decided, ruled out, and sent.

## Links

- Blog post: https://vilix.ai/blog/does-grafana-alloy-remember-between-runs/
- Vilix AI: https://vilix.ai
- Get started: https://vilix.ai/get-started
