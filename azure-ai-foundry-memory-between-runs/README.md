# Azure AI Foundry Remembers the Thread. Give Your Scheduled Agents Memory That Lasts

Azure AI Foundry is Microsoft's platform for building and running AI agents. Its memory is real, and it lives in the thread: a thread persists server-side, every message and agent run attaches to it, and reusing the same thread ID resumes the conversation even across application restarts. A new thread is a different story. It starts with zero knowledge of any previous thread, there is no built-in shared memory across threads, and there is no built-in long-term semantic memory. A scheduled job or a webhook typically creates a fresh thread per run, so the agent wakes up blank, and builders fake continuity with thread ID stores in Redis or Cosmos DB, hand built state stores, and embeddings in Azure AI Search. This guide shows what actually persists, where the gap bites a scheduled automation, and the architecture that fixes it: memory stored outside the thread, in Vilix AI, read by every run.

Episode: [Agentic Pod EP85 on YouTube](https://youtu.be/7nUeDSjB-1Y)
Full post: [Does Azure AI Foundry Remember Between Runs? What Threads Actually Keep](https://vilix.ai/blog/does-azure-ai-foundry-remember-between-runs-threads/)

## The problem, concretely

- Last night's run concluded the vendor feed is flaky on Tuesdays. Tonight's run creates a new thread and cannot know that.
- A nightly job already processed an item and already sent the alert. The next run, in a new thread, does both again.
- A decision made in thread A on Monday is invisible to thread B on Tuesday. Summaries and decisions do not travel on their own.
- The Playground remembers you beautifully, which hides the fact that the scheduled agent behind it starts from zero.

Foundry is doing its job. The problem is expecting a conversation thread to be an operational memory.

## What actually persists

- Thread history: within one thread, the agent sees the full conversation history, stored server-side.
- Thread resume: reuse the same thread ID and the conversation resumes, even across application restarts.
- Storage choice: Microsoft managed storage by default, or your own Azure Storage account with Bring Your Own Storage for tighter control.
- Nothing across threads: state does not cross thread boundaries, and nothing is extracted across threads automatically.
- Thread hygiene is yours: threads do not clean themselves up and must be deleted explicitly, or unused threads accumulate storage in production.

## The gaps that bite

| Limit | What happens | Why it hurts |
| --- | --- | --- |
| Memory is thread scoped | A new thread starts with no knowledge of any previous thread | Every run that creates a fresh thread starts from zero |
| No built-in cross-thread memory | There is no shared memory across threads and no long-term semantic memory | Learnings stay stranded in threads no future run will open |
| Scheduled runs have no session | A timer function or webhook creates a new thread per invocation | The standard fix is manual thread ID management you build and own |
| Threads record dialogue, not conclusions | A thread remembers what was said, not what the agent learned while working | A nightly job needs processed items, sent alerts, and decisions, not a chat log |
| Side stores are private per automation | A Redis or Cosmos DB thread store, a state schema, or an Azure AI Search index per job | Every new automation needs the same plumbing again, plus truncation, retention, and stale state debugging |

## Your options, honestly

| Option | How it works | Where it strains |
| --- | --- | --- |
| Thread ID persistence | Store one thread ID per job or user in Redis or Cosmos DB and reuse it every run | Continuity, plus an ever-growing thread that eventually needs truncation or summarization |
| An explicit state store | Each run ends by writing a structured record of what was processed, decided, and observed; the next run reads it back | You design the schema and retention yourself, per automation |
| Retrieval-based long-term memory | Embeddings of past runs in Azure AI Search or another vector database, pulled back as context when relevant | The only approach that scales to recall from any past run, and you build it entirely yourself |
| A shared memory layer outside the platform | One store outside every tool: each run reads what is relevant before it acts and saves what it learned when it finishes | Fixes the gaps at once: shared across runs, tools, and schedules, with retrieval built in |

## The fix: one memory every run can read, in Vilix AI

Vilix AI is a cloud-hosted memory layer your tools and agents reach over MCP, so there is no Redis cluster to run, no database container to manage, and no vector index to tune. The scheduled job, the webhook handler, and the chat interface all read and write one shared memory, instead of a thread per run that never talks to the others. Headless and scheduled agents connect with an API key, the same memory their chat-based tools use.

The loop is two calls:

1. `get_context` loads relevant context before a run acts. Retrieval combines semantic search with keyword matching, so concepts are found by meaning while exact strings like order IDs and SKUs are matched literally.
2. `save_turn` stores what the run learned when it finishes: what it processed, what it decided and why, what failed, and what a person corrected.

What Vilix AI holds for you:

- Full conversation history, not just extracted facts, so a later run can revisit why a decision was made.
- One memory for every run and every tool, instead of state rebuilt per automation.
- Correct a fact once and the newest write wins, so every connected agent follows it going forward.
- Projects, tasks, personal rules, project rules, and reusable agent skills alongside the history.
- One Vilix AI account per client for agencies, so each client's context stays separate.
- Your data stays yours: export everything anytime, or delete it.
- The free plan is free forever, and the 7-day Pro trial needs no credit card.

Foundry does not need replacing. Keep threads for conversations and scheduled agents for automation, and let Vilix AI do the remembering across runs that neither was designed to do.

## Prompts to copy

For any scheduled Foundry agent that should use shared memory, put the loop in its instructions:

```text
First, search memory for what previous runs of this agent processed, decided, and were corrected on. Then do the work, skipping anything already handled. Then store the key findings, decisions, corrections, and open items back to memory before you finish.
```

## FAQ

**Does Azure AI Foundry remember between runs?**
Inside one thread, yes: the conversation persists server-side and resumes when you reuse the thread ID. Across runs that create new threads, no: a new thread starts with no knowledge of any previous thread.

**Is a Foundry thread long-term memory?**
No. A thread is conversation memory. It holds what was said in that thread, shares nothing with other threads, and there is no built-in long-term semantic memory across threads.

**Why does my scheduled Foundry agent forget?**
A scheduled job has no session to inherit a thread from, so the code usually creates a fresh thread per run. Unless you store and reuse a thread ID yourself, every run starts blank.

**Can Azure AI Search give a Foundry agent memory?**
Partly. Embeddings of past runs in Azure AI Search can be pulled back as context, and it is the only native pattern that scales to recall from any past run. You build and own the whole pipeline: writing, embedding, retrieval, and retention.

**How does Vilix AI give a Foundry agent memory?**
Vilix AI is a cloud hosted memory layer connected over MCP. The agent calls get_context before it acts and save_turn after it works, so each run starts from what every previous run learned, and the same memory is reachable from every tool in the stack.
