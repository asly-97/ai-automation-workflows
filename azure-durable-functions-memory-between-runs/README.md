# Azure Durable Functions Remembers the History. Give Your Scheduled Agents Memory That Lasts

Azure Durable Functions is Microsoft's framework for stateful orchestrations on Azure Functions. Its memory is real, and it lives in one orchestration's history: the framework records an append-only history of everything the orchestration did, checkpoints it into the task hub at every await or yield, and replays it on wake so local variables rebuild to exactly where execution paused, even after the process recycles or the virtual machine reboots. A new instance is a different story. It starts with only its code, its configuration, and the JSON input it was given, and it never opens the previous instance's history. Durable entities persist small JSON values between runs, and continue-as-new carries exactly one packed JSON value into the next generation. This guide shows what actually persists, where the gap bites a scheduled AI agent, and the architecture that fixes it: memory stored outside the orchestration, in Vilix AI, read by every run.

Episode: [Agentic Pod EP87 on YouTube](https://youtu.be/XuuJQY4d8kw)
Full post: [Does Azure Durable Functions Remember Between Runs?](https://vilix.ai/blog/does-azure-durable-functions-remember-between-runs/)

## The problem, concretely

- Monday's instance read a support case and decided the customer is waiting on a replacement part, not an answer. Tuesday's instance is a new instance, so it classifies the same case from the raw text again and can reach a different conclusion.
- A nightly job already processed an item and already sent the alert. The next instance, with a fresh history, does both again.
- Monday's finished history still sits in storage where a person can inspect it. Inspection is not inheritance: it is never fed into the next instance as context.
- Inside one orchestration the replay feels bulletproof, which hides the fact that the next scheduled instance starts from zero.

Durable Functions is doing its job. The problem is expecting one orchestration's execution history to be an agent's memory.

## What actually persists

- Orchestration history: an append-only record of activities completed, timers fired, external events received, and the results each step returned.
- Checkpoints: progress is checkpointed at each await in C# or yield in JavaScript and Python, into the task hub, by default Azure Storage tables, queues, and blobs.
- Replay: on wake the orchestrator re-executes from the first line, completed calls are answered from history instead of running again, and local variables rebuild to where execution left off.
- Durable entities: a small stateful actor addressed by type and ID, operations processed one at a time in order, state persisted as JSON that a later orchestration can read.
- Nothing across instances automatically: a new instance starts with its code, its configuration, and its JSON input. Nothing else carries across.

## The gaps that bite

| Limit | What happens | Why it hurts |
| --- | --- | --- |
| Memory is instance scoped | The statefulness is real, and scoped to one instance ID | Every new timer or queue instance starts with only its input |
| History is never inherited | A finished instance's history remains in storage for inspection only | Decisions like the replacement part call are stranded where no future run will read them |
| Replay demands determinism | Orchestrator code must make the same calls on every replay, so dates, random values, and direct input and output belong in activity functions | The memory mechanism constrains how you write the orchestration itself |
| Entities hold values, not reasoning | An entity can hold that a customer has been contacted three times | It does not hold the conversation that explains why the third contact changed tone, or what a person in another tool decided |
| Continue-as-new packs one value | The eternal orchestration restarts under the same instance ID, its history resets, and only the JSON value passed as input carries over | Whatever was learned but not packed is gone by design |
| Bridges stay inside one app | Input passing, entities, external tables and blobs, and custom status fields all live in one function app and task hub, in a schema designed in advance | Every new automation rebuilds the same plumbing, and other tools never see the knowledge |

## Your options, honestly

| Option | How it works | Where it strains |
| --- | --- | --- |
| Pass it as input | The starter of the next instance includes the value in the JSON input | Only works when the starter already knows the value |
| Store it in a durable entity | A small JSON value keyed by entity ID, updated by one run and read by a later one | Values designed in advance, read back operation by operation by your own code |
| Write it to an external store | An activity writes to a database, table, or blob; the next instance reads it back at the start | Your schema, your retention, your debugging when a run reads stale state |
| Custom status fields | Knowledge parked in fields people can query | Built for people to inspect, not for the next run to reason from |
| A shared memory layer outside the platform | One store outside every tool: each run reads what is relevant before it acts and saves what it learned when it finishes | Fixes the gaps at once: shared across instances, tools, and schedules, with retrieval built in |

## The fix: one memory every run can read, in Vilix AI

Vilix AI is a cloud-hosted memory layer your tools and agents reach over MCP, so there is no task hub schema to design, no database container to manage, and no vector index to tune. The scheduled agent, the chat session, and the next automation on a different platform all read and write one shared memory, instead of one history per instance that never talks to the others. Headless and scheduled agents connect with an API key, the same memory their chat-based tools use.

The loop is two calls:

1. `get_context` loads relevant context before a run acts. Retrieval combines semantic search with keyword matching, so concepts are found by meaning while exact strings like case IDs and order IDs are matched literally.
2. `save_turn` stores what the run learned when it finishes: what it processed, what it decided and why, what failed, and what a person corrected.

What Vilix AI holds for you:

- Full conversation history, not just extracted facts and counters, so a later run can revisit why a decision was made.
- One memory for every instance and every tool, instead of state rebuilt per automation.
- Correct a fact once and the newest write wins, so every connected agent follows it going forward.
- Projects, tasks, personal rules, project rules, and reusable agent skills alongside the history.
- One Vilix AI account per client for agencies, so each client's context stays separate.
- Your data stays yours: export everything anytime, or delete it.
- Start free forever, or try Pro for 7 days, no credit card.

## Setup sketch

1. Keep the orchestration for what it is good at: sequencing activities, timers, and retries inside one run.
2. Connect the agent to Vilix AI over MCP (headless runs use an API key).
3. At the start of each instance, call `get_context` with the job name and the item being processed, and pass the returned context into the AI activity.
4. At the end of the instance, call `save_turn` with what was processed, decided, and observed, including failures.
5. Retire the hand-built bridges one at a time as the shared memory proves itself.

## Prompts that work

- "Before classifying this case, load what previous runs decided about this customer and say whether your classification agrees."
- "When you finish, save what you processed, what you decided and why, and anything the next run must not redo."
- "If today's evidence contradicts a saved decision, follow today's evidence and save the correction so the newest write wins."

## FAQ

**Does an orchestrator lose its local variables when the process recycles?**
No. At each await or yield, the framework checkpoints the history to durable storage. On wake, the orchestrator replays from the start and completed calls are answered from history, so local variables rebuild to where execution paused.

**Does a new Durable Functions instance read the previous instance's history?**
No. Each instance has its own history. A new instance begins with its code, its configuration, and the input it was given. A previous instance's history remains in storage for inspection, and it is not loaded as context for the next instance.

**Can a durable entity remember state between runs?**
Yes, within its design. An entity persists a small JSON state under its entity ID and processes operations in order, so a value written by one run can be read by a later run. The state holds values you model in advance, not conversation history or reasoning.

**How does Vilix AI give a Durable Functions agent memory?**
Vilix AI is a cloud hosted memory layer connected over MCP. The agent calls get_context before it acts and save_turn after it works, so each new instance starts from what every earlier run learned, and the same memory is reachable from every tool in the stack.

## Links

- Full post: https://vilix.ai/blog/does-azure-durable-functions-remember-between-runs/
- Vilix AI: https://vilix.ai
- Get started: https://vilix.ai/get-started
