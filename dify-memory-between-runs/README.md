# Dify Remembers the Chat. Give Your Scheduled Workflows Memory That Lasts

Dify is an open platform for building AI apps and workflows. Its memory is real, and it lives in the chat: a Chatflow carries conversation memory and conversation variables inside one conversation, and an agent node keeps previous messages in a memory window while the session is alive. A Workflow is a different thing. It is stateless by design: one input in, one output out, and nothing carries to the next run. A scheduled Workflow has no conversation, so it wakes up blank every time, and operators fake continuity with spreadsheets, Postgres tables, and Redis keys. This guide shows what actually persists, where the gap bites a scheduled automation, and the architecture that fixes it: memory stored outside the workflow, in Vilix AI, read by every run.

Episode: [Agentic Pod EP83 on YouTube](https://youtu.be/CV9PZ0HiIoI)
Full post: [Dify Remembers the Chat. Your Scheduled Workflows Still Start From Zero.](https://vilix.ai/blog/dify-remembers-the-chat-your-scheduled-workflows-still-start-from-zero/)

## The problem, concretely

- Monday's 6am lead enrichment run qualified ten leads and rejected twelve. Next Monday it knows none of that, and re-qualifies the same list.
- A pricing exception approved in one run is invisible to the next, so the agent offers the standard price again.
- A prospect said check back next week. The follow-up was due today, and no run remembers it exists.
- The Chatflow remembers the customer conversation beautifully, which hides the fact that the scheduled Workflow behind it starts from zero.

Dify is doing its job. The problem is expecting a stateless pipeline to be a memory.

## What actually persists

- Conversation memory in a Chatflow: inside one ongoing conversation, the agent remembers what was said earlier in that conversation.
- Conversation variables: values that persist across turns inside a single conversation, so a value collected in turn three is still available in turn ten.
- The agent node memory window, built on TokenBufferMemory: you set how many previous messages the agent keeps in context. Larger windows mean more context and higher token costs, so most builders keep it modest.
- Knowledge Bases: facts or history stored as documents in a vector database, pulled back by a Knowledge Retrieval node. You decide what gets written, how it is chunked, when retrieval fires, and which vector store holds it.
- A Workflow execution: nothing. Each execution is independent, and statelessness is a deliberate design choice that keeps pipelines predictable.

## The gaps that bite

| Limit | What happens | Why it hurts |
| --- | --- | --- |
| Workflow is stateless | Every execution is independent, one input in and one output out | The next run cannot see what the previous run found, handled, or decided |
| Conversation memory needs a conversation | A scheduled run is a fresh Workflow execution with no conversation attached | Chatflow memory, however good, never reaches the automation that runs on a clock |
| Conversation variables are conversation scoped | They live and die inside one conversation | Approvals, exceptions, and follow-ups from last run are not available to the next |
| Knowledge Bases hold documents, not learnings | Run to run findings become retrievable only after you build a document pipeline for them | You become the memory architect on top of your automation: writing, chunking, retrieval, vector store |
| Side stores are private per workflow | A spreadsheet, Postgres table, or Redis key read at the start and written at the end | Every new workflow needs the same plumbing again, and nothing learned is visible to any other agent |

## Your options, honestly

| Option | How it works | Where it strains |
| --- | --- | --- |
| Store run state in a Knowledge Base | Write each run's findings as documents and retrieve them next run | Works for stable facts; run learnings need a writing, chunking, and retrieval design per workflow |
| A hand built side store | A table or Redis key the workflow reads at the start and updates at the end | Needs schema, retention, cleanup, and retrieval rules, and stays private to that one workflow |
| A shared memory layer outside the workflow | One store outside every tool: each run reads what is relevant before it acts and saves what it learned when it finishes | Fixes the gaps at once: shared across runs, tools, and schedules, with retrieval built in |

## The fix: one memory every run can read, in Vilix AI

Vilix AI is a cloud-hosted memory layer your tools and agents reach over MCP, so there is no side store to design and no document pipeline to build for run memory. The scheduled Dify workflow, the ticket triage agent at 2am, the chat assistant at 9am, and the coding tool all read and write the same memory, instead of each keeping private notes. Headless and scheduled agents connect with an API key, the same memory their chat-based tools use.

The loop is two calls:

1. `get_context` loads relevant context before a run acts. Retrieval combines semantic search with keyword matching, so concepts are found by meaning while exact strings like order IDs and SKUs are matched literally.
2. `save_turn` stores what the run learned when it finishes: what it processed, what it decided and why, what failed, and what a person corrected.

What Vilix AI holds for you:

- Full conversation history, not just extracted facts, so a later run can revisit why a decision was made.
- One memory for every run and every tool, instead of state rebuilt per workflow.
- Correct a fact once and the newest write wins, so every connected agent follows it going forward.
- Projects, tasks, personal rules, project rules, and reusable agent skills alongside the history.
- One Vilix AI account per client for agencies, so each client's context stays separate.
- Your data stays yours: export everything anytime, or delete it.
- The free plan is free forever, and the 7-day Pro trial needs no credit card.

Dify does not need replacing. Keep Chatflows for conversations and Workflows for pipelines, and let Vilix AI do the remembering across runs that neither was designed to do.

## Prompts to copy

For any scheduled Dify workflow that should use shared memory, put the loop in its instructions:

```text
First, search memory for what previous runs of this workflow processed, decided, and were corrected on. Then do the work, skipping anything already handled. Then store the key findings, decisions, corrections, and open items back to memory before you finish.
```

## FAQ

**Does Dify remember between runs?**
Inside a conversation, yes: a Chatflow remembers earlier messages and keeps conversation variables across turns. Between Workflow runs, no: a Workflow is stateless, each execution is independent, and a scheduled run starts with only its inputs.

**Is the agent node memory window run memory?**
No. The memory window, built on TokenBufferMemory, controls how many previous messages an agent node keeps in context while the session is alive. It ends with the session and never reaches the next scheduled execution.

**Can a Knowledge Base give a scheduled workflow memory?**
Partly. It holds facts you deliberately stored as documents, and a Knowledge Retrieval node can pull them back. Capturing run to run learnings that way means designing a document pipeline on top of your automation.

**How does Vilix AI give a Dify workflow memory?**
Vilix AI is a cloud hosted memory layer connected over MCP. The workflow calls get_context before it acts and save_turn after it works, so each run starts from what every previous run learned, and the same memory is reachable from every tool in the stack.

## Links

- Vilix AI: https://vilix.ai
- Get started: https://vilix.ai/get-started
- Full post: https://vilix.ai/blog/dify-remembers-the-chat-your-scheduled-workflows-still-start-from-zero/
- Episode: https://youtu.be/CV9PZ0HiIoI
