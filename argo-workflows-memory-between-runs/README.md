# Argo Workflows Remembers One Run. Give the Next Run a Memory It Can Load

Argo Workflows is an open-source, container-native workflow engine for Kubernetes. A Workflow is a Kubernetes resource, each step or DAG task runs in its own pod, and the controller records node status, handles retries, and decides what runs next. Inside that one Workflow, parameters pass small values between templates and artifacts pass files through a repository such as S3, GCS, or MinIO. All of it belongs to that Workflow, with its own name and UID. A new Workflow, including every CronWorkflow run, starts with only the parameters and artifacts it was submitted with. This guide shows what actually persists, where the gap bites, and the architecture that fixes it: memory stored outside the Workflow, in Vilix AI, read by every run and every tool.

Episode: [Agentic Pod EP91 on YouTube](https://youtu.be/CpUCl_dI670)
Full post: [Does Argo Workflows Remember Between Runs?](https://vilix.ai/blog/does-argo-workflows-remember-between-runs/)

## The problem, concretely

- On Monday night an agent inside a CronWorkflow learned which records were duplicates, which contact had asked for a pause, and which exception a human approved for one account only.
- On Tuesday night a new Workflow object started. Its parameters said which date range to process. They did not say what Monday concluded.
- The agent re-checked the duplicates, risked contacting the paused contact, and treated the one-off exception as either a general rule or no rule at all.
- The evidence sat in Monday's archived Workflow and artifacts, inside the Argo setup, invisible to the operator's other tools.

Argo Workflows is doing its job. The problem is expecting one run's record to brief the next run.

## What actually persists

- Parameters: small values such as strings and numbers, passed from one template to another inside one Workflow. A step outputs a value and a later step reads it as an input.
- Artifacts: files and directories passed between steps. The controller uploads an output artifact to a configured repository (S3, GCS, or MinIO) and downloads it into a later step's container.
- Node status and outputs: recorded on the Workflow object while it runs, scoped to that Workflow's name and UID.
- Retry: works on the same Workflow object. Failed or errored nodes reset and run again, successful nodes keep their recorded results.
- The workflow archive: completed Workflows can persist to PostgreSQL or MySQL and stay viewable, with logs, after the Workflow resources are deleted from the cluster.

## The gaps that bite

| Limit | What happens | Why it hurts |
| --- | --- | --- |
| Resubmit starts fresh | A resubmitted Workflow gets a new name and a new UID, the graph is evaluated again, and node status is not carried over | A new run never loads what the last run learned |
| Memoization is narrow | A memoized resubmit or a memoized template reuses one successful step's output for matching inputs | You get one step's output back, not the reasoning or context built around it |
| The archive is a record, not a briefing | Nothing in the submission path reads the archive back into a new Workflow | Audit is answered, the next run's question (what should I know before acting today?) is not |
| Artifacts need explicit wiring | A kept artifact is read only by a step wired to that exact artifact | Argo never scans last night's artifacts and assembles a briefing |
| Workarounds cover predicted fields only | A summary file, a database table, or swollen CronWorkflow parameters | Each lives inside the Argo setup and stays invisible to your other tools |

## Your options, honestly

| Option | How it works | Where it strains |
| --- | --- | --- |
| Parameters and artifacts alone | Pass everything the next run needs as submission inputs | Only works for fields predicted in advance, and conclusions are not fields |
| Query the archive or a side table | Custom code in the first step fetches yesterday's record and turns it into inputs | Your schema, your interpretation code, your maintenance, Argo only |
| A shared memory layer outside every run | One store every run and tool reaches: each run reads what is relevant before it acts and saves what it learned when it finishes | Fixes the gaps at once: shared across runs, orchestrators, and tools, with retrieval built in |

## The fix: one memory every run can load, in Vilix AI

Vilix AI is a cloud-hosted memory layer your agents and tools reach over MCP, so there is zero infrastructure to run: no extra database, archive store, or sync job to operate for the memory itself. An agent step running in an Argo pod, a job in another orchestrator, and a tool used interactively all read and write the same memory, so a conclusion saved by tonight's Workflow can be read tomorrow by the next Workflow and by any other connected tool.

The loop is two calls:

1. `get_context` loads relevant context before a run acts. Retrieval combines semantic search, so recall finds what you meant, with keyword search, so exact strings like account IDs match literally.
2. `save_turn` stores what the run learned when it finishes: the exchange, the decision, and any correction.

What Vilix AI holds for you:

- Full conversation history, not just extracted facts, so a later run can revisit why an earlier run skipped a record, plus projects, tasks, and reusable rules and skills.
- Source labels on saved turns, so you can see which run saved what.
- Correct a fact once and the newest write wins, so every connected agent follows it going forward.
- One Vilix AI account per client for agencies, so each client's context stays separate.
- Your data stays yours: export everything anytime, or delete it. Your call.
- Start free forever, or try Pro for 7 days, no credit card.

## Setup sketch

1. Connect Vilix AI to the tools you already use from https://vilix.ai/get-started. Each tool takes under two minutes.
2. Give the agent step in your Workflow its own Vilix AI API key, sent as a Bearer <redacted> to https://api.vilix.ai/mcp.
3. Make the first step of the nightly Workflow call `get_context` for the account or date range it is about to process, and pass the returned briefing into the agent step as an input parameter.
4. Make the last step call `save_turn` with what the run processed, what it decided and why, and anything the next run must not redo.
5. Keep Argo Workflows doing orchestration: retries, DAG order, and artifact passing stay exactly as they are.

## Prompts that work

- "Before reviewing this account, load what was approved in the Workflow yesterday and say whether your review agrees."
- "When you finish, save what you processed, what you decided and why, and anything the next run must not redo."
- "If today's evidence contradicts a saved decision, follow today's evidence and save the correction so the newest write wins."

## FAQ

**Does Argo Workflows remember between runs by default?**
Inside one Workflow, yes: parameters, artifacts, and node status carry data between steps. A new Workflow starts with only its submitted parameters and artifacts. The archive keeps finished Workflows viewable, but no new run reads it back on its own.

**What is the difference between retry and resubmit in Argo Workflows?**
Retry continues the same Workflow object: failed nodes reset, successful nodes keep their results, and the name and UID stay the same. Resubmit creates a new Workflow with a new name and UID and does not carry node status over, except that a memoized resubmit can reuse specific successful pod outputs chosen at resubmit time.

**Can the next Workflow read the workflow archive?**
Not through any built-in submission path. The archive (PostgreSQL or MySQL) answers audit questions: what ran, when, with which parameters, and how it ended. Turning it into a briefing for the next run takes custom code, or a memory layer the next run loads directly.

**How does an agent inside an Argo pod connect to Vilix AI?**
With an API key sent as a Bearer <redacted> to https://api.vilix.ai/mcp. The agent loads relevant context with get_context and saves each run with save_turn, the same memory your other connected tools use.

## Links

- Full post: https://vilix.ai/blog/does-argo-workflows-remember-between-runs/
- Vilix AI: https://vilix.ai
- Get started: https://vilix.ai/get-started
