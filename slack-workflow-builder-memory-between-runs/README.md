# Slack Workflow Builder Remembers the Steps. Give Your Scheduled Agents a Memory of the Work

Slack Workflow Builder carries no memory from one run to the next. Inside a single run, a workflow has real working memory: the trigger supplies the starting data, and each step can pass its output forward as a variable, so a later step can post a summary built from earlier answers. When the run finishes, those variables are discarded. The next run, whether it starts from a shortcut, a channel message, a webhook, or a schedule, begins with only the data attached to its own trigger. What survives a run is not memory a workflow loads: Slack messages, threads, canvases, and lists persist as content for people; a connected app keeps a value in its own schema; and datastores in coded workflow apps persist typed items under a primary key and attributes defined in code. None of the three gives the next run the previous run's reasoning, and none loads automatically when a run begins. This guide shows what persists, where the gap bites for scheduled workflows with AI steps, and the architecture that fixes it: operational memory in Vilix AI, read by every run and every tool.

Episode: [Agentic Pod EP101 on YouTube](https://youtu.be/KaVlb80Sm-8)
Full post: [Does Slack Workflow Builder Remember Between Runs?](https://vilix.ai/blog/does-slack-workflow-builder-remember-between-runs/)

## The problem, concretely

- A workflow run ends, and every variable, form answer, and step output from that run is discarded with it.
- A scheduled morning digest notes on Monday that a request is waiting on legal review, not engineering. Tuesday's run rebuilds the picture from raw messages and can summarise the same request the opposite way.
- Monday's posts still exist in the channel, but a new run does not search the channel or load its own earlier posts as starting context.
- A datastore can hold that a request was escalated twice. It cannot hold the conversation that explains why the second escalation changed tone, or what a colleague decided in a different tool in between.
- Every operator workaround (a summary channel, a spreadsheet row, datastore counters) keeps memory inside one workspace or one app, in a format designed in advance, holding values and posts rather than the full context behind them.

## What actually persists

- Inside one run: variables carry values between steps, from the trigger data to the final action.
- In Slack itself: messages, threads, canvases, and lists a workflow creates stay in the workspace, as content for people to read.
- In connected apps: a step can add a row to a spreadsheet or update a record in another tool, where the value survives in that app's schema.
- In datastores (coded workflow apps only): items persist between runs under a primary key with typed attributes, read and written by custom functions with datastore scopes, on a paid Slack plan.

## The gaps that bite

| Limit | What happens | Why it hurts |
| --- | --- | --- |
| Variables are run scoped | The scratchpad is discarded when the run ends | Every run starts from its own trigger and nothing else |
| Channel content is not inheritance | A new run never loads its earlier posts | Yesterday's conclusions do not inform today's run |
| Datastores hold typed values | Schema is fixed in code before the first write | Judgements and reasoning do not fit in attributes |
| Memory stays inside one workspace or app | Other tools doing related work cannot read it | The operation around the workflow gets no benefit |
| Scheduled AI steps need judgements, not counts | They need what was decided, why, and what is still open | Without it every run re-derives settled calls, sometimes the opposite way |

## Your options, honestly

| Option | How it works | Where it strains |
| --- | --- | --- |
| Variables only | Values pass between steps inside one run | Gone the moment the run finishes |
| A summary channel or Slack list | Each run's outcome is posted where people can read it | The next run does not load it as context on its own |
| A spreadsheet or connected app row | One row per run in an external schema | Values survive, reasoning does not |
| A datastore in a coded app | Typed items under a primary key, read by your functions | You model and code the schema, and it stays inside that one app |
| A shared memory layer outside the workflow | One store every run and tool reaches: each run reads what is relevant before it acts and saves what it learned when it finishes | Fixes the gaps at once: shared across runs, platforms, and tools, with retrieval built in |

## The fix: one memory every run can load, in Vilix AI

Vilix AI is a cloud-hosted memory layer your agents and tools reach over MCP, so there is no infrastructure to run alongside your workflows. A scheduled agent connects to Vilix AI over MCP. At the start of a run it retrieves the relevant saved context, and at the end it saves what it did and decided. Vilix AI stores full conversation history, not just extracted facts and counters, so the next run can revisit what was actually said and decided. Because the memory belongs to your Vilix AI account rather than to one workflow, the same memory is available everywhere: the scheduled agent, a session in another AI tool, and the next automation you build on a different platform.

The loop is two calls:

1. `get_context` loads relevant context before a run acts. Retrieval combines semantic search, so recall finds what you meant, with keyword search, so exact strings like request names match literally.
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
2. Keep the Slack workflow for what it is good at: a clean path from trigger to action inside one run.
3. At the top of each scheduled agent step, call `get_context` with the run type and today's inputs, and brief the run with what comes back before it acts.
4. At the end of the run, call `save_turn` with the run's findings, decisions, and any human corrections, under a source label that names the workflow.

## FAQ

**Do variables in Workflow Builder persist between runs?**
No. Variables carry values between steps inside a single run. When the run ends, those values end with it, and the next run starts from its own trigger data.

**Does a scheduled workflow remember what it did yesterday?**
No. A scheduled trigger starts a fresh run. Yesterday's messages and outputs remain in Slack for people to read, and the new run does not load them as context on its own.

**Can a Slack datastore remember state between runs?**
Yes, within its design. A datastore in a coded workflow app persists items under a primary key, so a value written by one run can be read by a later run. The items hold typed attributes defined in code, not conversation history or reasoning.

**How does Vilix AI give a scheduled agent memory between runs?**
Vilix AI is a cloud hosted memory layer connected over MCP. The agent calls get_context at the start of a run to load what earlier runs decided, and save_turn at the end to store what it did, so scheduled agents, chat assistants, and other tools all read and write one memory.
