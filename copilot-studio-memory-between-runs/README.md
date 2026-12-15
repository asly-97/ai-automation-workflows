# Copilot Studio Agents Start Blank. Give Them a Memory That Survives the Session

Every Monday at 8 AM, a Power Automate flow wakes up a Copilot Studio agent. It reads the support queue, drafts replies, and flags the escalations. And every single Monday, it does all of that with no idea what happened the Monday before. Copilot Studio keeps real session memory: topic variables track working state, global variables carry user level state across topics, and system variables identify the user and the conversation. The wall is the session boundary. When the conversation ends, or when a scheduled flow starts a fresh run, the agent starts blank. Microsoft's own agent samples say it plainly: persistent memory across sessions requires external storage, typically Dataverse, SharePoint, or Azure Cosmos DB. This guide shows what persists, what the built in routes cost, and the architecture that fixes it: shared memory in Vilix AI, read by every run and every tool.

Episode: [Agentic Pod EP105 on YouTube](https://youtu.be/BlRBFbtcW9k)
Full post: [How to Give a Copilot Studio Agent Persistent Memory Between Runs](https://vilix.ai/blog/how-to-give-copilot-studio-agent-persistent-memory-between-runs/)

## The problem, concretely

- A scheduled run is a new session every time, so the agent opens the support queue with fresh eyes and makes fresh versions of last week's mistakes.
- The billing workaround was tried twice and failed, and the agent tries it a third time because that failure lives in a dead session.
- A customer was promised a follow-up and is still waiting, and nothing in the new session knows the promise exists.
- What was decided, what is pending, and what changed since last run are exactly the three things a scheduled agent needs, and none of them survives the session boundary by default.

## What actually persists

- Topic variables: working state inside one conversation.
- Global variables: user level state carried across topics inside the session.
- System variables: the user and the conversation identity.
- Nothing above crosses into the next session or the next scheduled run without external storage you wire up yourself.

## The gaps that bite

| Limit | What happens | Why it hurts |
| --- | --- | --- |
| Memory is scoped to the session | A scheduled run starts as a brand new session | Every run repeats settled work and settled mistakes |
| Dataverse memory is a database project | You design an AgentMemory table with key, value, scope, and expiration fields | Schema changes, index tuning, cleanup jobs, and expired fact hygiene become your job |
| A Dataverse table nobody queries is an archive | The read at run start is a habit you must enforce | Stored facts never reach the run that needed them |
| SharePoint gives filters, not search | The agent reads too much and burns tokens, or too little and misses the key fact | Retrieval gets clumsy as the list grows |
| Tables and lists stay inside one tool | Your n8n workflow and your Claude session cannot read the Dataverse past | Every tool builds its own memory silo |

## Your options, honestly

| Option | How it works | Where it strains |
| --- | --- | --- |
| Session variables only | Topic, global, and system variables inside one conversation | Dies at the session boundary, every scheduled run starts blank |
| Dataverse memory table | AgentMemory table with auditing and Entra identity scoping, System.User.Id as the key for authenticated users | Governance is strong, and you are now a database team for one agent |
| SharePoint list | One list, one item per memory, structured facts in lists and narrative memory in markdown files, scoped keys like report:last-baseline | A filing cabinet: great when you know exactly where you filed things, weak at search |
| An MCP memory layer outside the agent | Published Copilot Studio agents support MCP tools, so the agent saves and loads context over MCP like any connector call | Fixes the gaps at once: shared across runs and tools, with retrieval built in |

## The fix: one memory every run can load, in Vilix AI

Vilix AI is a cloud-hosted memory layer your agents and tools reach over MCP, so there is no infrastructure to run alongside your flows. A published Copilot Studio agent connects to one Vilix AI account over MCP. At the start of a run it retrieves the relevant saved context, and at the end it saves what it did and decided. Vilix AI stores full conversation history, not just extracted facts, so the next run can answer "did we try this already?" from what actually happened. Because the memory belongs to your Vilix AI account rather than to one agent, the same memory is available everywhere: next Monday's scheduled run, the n8n workflow beside it, and the Claude session your team uses.

The loop is two calls:

1. `get_context` loads relevant context before a run acts. Retrieval combines semantic search, so recall finds what you meant, with keyword search, so exact strings like ticket IDs and policy names match literally.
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
2. Add Vilix AI as an MCP tool on your published Copilot Studio agent, the same way you add any connector.
3. At the top of every scheduled run, call `get_context` with the queue or process name and today's inputs, and brief the agent with what comes back before it acts. Make the recall unconditional, before any reasoning.
4. At the end of the run, call `save_turn` with the run's decisions, pending follow-ups, and failures, under a source label that names the flow.
5. Decide what gets remembered: what was decided, what is pending, and what changed since last run. Everything else can be re-derived.

## Prompts

- Run start: "Before you touch the queue, load your memory for this process. List what was decided last run, what is still pending, and which approaches already failed. Do not retry a failed approach unless the memory says conditions changed."
- Run end: "Save this run: every decision you made and why, every follow-up you promised and to whom, and every approach that failed. Write it so next week's run can pick up exactly where you stopped."

## FAQ

**Does Copilot Studio remember between sessions?**
Inside a conversation, yes: topic variables, global variables, and system variables all work. Across sessions and scheduled runs, no: conversation state is scoped to the session, and Microsoft's own samples point to external storage such as Dataverse, SharePoint, or Azure Cosmos DB for persistent memory.

**What is the Dataverse memory pattern?**
A table, often called AgentMemory, with fields for the memory key, the value, a scope (per user, per process, global), and an expiration date. The agent writes a row when something worth keeping happens and queries the table at the start of every run. Auditing and Entra identity scoping are strong, and the upkeep is yours.

**What is the SharePoint pattern?**
One list, one item per memory, with columns for scope and expiry, and scoped keys like report:last-baseline or escalation:policy. Microsoft's copilot-agent samples prescribe structured memory in SharePoint lists and narrative memory in markdown files. Retrieval is filters, not search, so it works best while the list stays small and well keyed.

**How does Vilix AI give a Copilot Studio agent memory between runs?**
Published Copilot Studio agents support MCP tools. Vilix AI is a cloud hosted memory layer connected over MCP, with zero infrastructure to maintain. The agent calls get_context at the start of a run to load what earlier runs decided, and save_turn at the end to store what it did, so scheduled runs and your other tools all read and write one memory.
