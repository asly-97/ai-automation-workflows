# Zuul Shares One Buildset. Vilix AI Remembers Every Buildset

Zuul tests a change against the proposed future: every change ahead of yours in the queue is already merged into the prepared repositories, and every job in one buildset shares the same triggering event, returned values through zuul_return, and provided artifacts through provides and requires. Between buildsets, that shared present ends. Parent job results sit last in variable precedence, build results survive only as history in a database and logs a person can read, and the next buildset starts with the queue, the configuration, and nothing the previous one concluded. This guide shows what Zuul genuinely shares, where its boundary sits, and the architecture that fixes the gap: Zuul for project gating, Vilix AI as the memory the agent carries from buildset to buildset.

Episode: [Agentic Pod EP117 on YouTube](https://youtu.be/pxJii5K1VBE)
Full post: [Does Zuul Remember Between Runs? A Buildset Shares Everything. The Next Buildset Starts Without the Last One's Conclusions.](https://vilix.ai/blog/does-zuul-remember-between-runs/)

## The problem, concretely

- An AI step inside a Zuul job reviews a failing test and decides whether it is a real regression or a known flake, with reasons tied to the subsystem.
- That judgment is the working output of one buildset. When the buildset ends, the judgment ends with it, surviving at best in a log a person could open.
- On the next run, for the next change, the agent gets the queue, the configuration, and the prepared repositories. No build ever loads the earlier judgment as working state.
- The model re-derives the same call from scratch, can land on the opposite answer, and has no way to notice the contradiction.

## What Zuul actually gives your agents

- Speculative gating: changes are tested in the order they will merge, each one as if the changes ahead of it will merge, so a broken combination is caught before it lands.
- A shared queue: with the dependent pipeline manager, changes in one pipeline share a change queue and a shared present; with the independent manager, every change gets its own queue.
- Prepared repositories: the executor prepares fresh git working directories with the change under test and all changes ahead of it already merged into their target branches.
- zuul_return: a job returns values that are supplied as Ansible variables to the jobs that depend on it.
- provides and requires: a job can provide a named resource, and another job, even one running for a different change, can require it, wait for it, and receive its returned artifacts. If the providing job fails, the requiring job does not run.
- History: build results and returned artifact URLs can be stored in a SQL database, logs are collected, and reporters communicate success and failure back to the code review system.

## The boundary Zuul draws on purpose

| Boundary | What it means | Why it hurts recurring AI work |
| --- | --- | --- |
| One shared present per buildset | The queue and buildset are rebuilt if the configuration of items ahead changes | What the earlier buildset learned while it ran is not carried forward |
| Parent results sit last | Variable precedence ends with parent job results, the working notes of one buildset | Notes end when the buildset ends; nothing writes a conclusion into a store the next buildset loads |
| History is a record | Results and logs survive for a person to inspect | A record is not a working memory an agent consults before it decides |
| Extraction is your code | Nothing promotes a run's judgments into a shared memory automatically | Every pipeline needs its own memory plumbing, or none happens |
| Recall is your code | Nothing offers a new buildset its predecessors' conclusions as working state | The recurring run re-derives what it already decided |

## Your options, honestly

| Option | How it works | Where it strains |
| --- | --- | --- |
| Zuul alone | Rely on each buildset's own shared state and history | Perfect inside one buildset, blank between buildsets |
| Zuul plus a DIY memory store | Write run conclusions to a database inside jobs, read them back next run | Your extraction prompts, schema, ranking and retrieval wiring, per pipeline, forever |
| Zuul plus a shared memory layer over MCP | Agents save and load context in Vilix AI over MCP, the same memory across runs and tools | Zuul keeps project gating; the memory outlives every buildset |

## The Vilix AI fix, step by step

1. Connect each tool to Vilix AI once over MCP (ChatGPT, Claude, Codex, Cursor, your Zuul job code, and every other automation in the stack).
2. At the start of a job, the agent calls get_context and loads what past runs decided, promised and learned, retrieved with semantic plus keyword search.
3. The run executes on Zuul as usual, with a fully shared present inside the buildset.
4. At the end, the agent calls save_turn, storing the full conversation history, not just extracted facts, so the reasoning behind a judgment is what the next run retrieves.
5. When two tools write conflicting facts, last write wins, so every tool reads one coherent record.
6. Use projects and project rules for per-pipeline context, personal rules for the operator, and skills for reusable procedures. Agencies keep one Vilix AI account per client so client context stays separate.
7. Export or delete the memory at any time. Start free forever, try Pro free for 7 days, no credit card.

## Prompts

Run start:

```text
Before planning, call get_context for this project and change type. List what past
runs decided, what is still open, and anything that contradicts today's input. If a
past decision covers a case in today's input, follow it and say which run set it.
```

Run end:

```text
Call save_turn with this run: what was decided and why, what was sent, what is still
open, and any fact a future run must not contradict.
```

## FAQ

**Does Zuul remember between runs?**
Inside a buildset, thoroughly: shared queues, speculatively merged repositories, returned values, and provided artifacts all carry context from job to job. Between buildsets, it remembers history, records a person can inspect, and it hands the next run a clean start.

**Why not just read the old build history?**
Nothing in the platform loads a previous buildset's conclusions into a new buildset as working state, and a stored build record holds results and logs, not the extracted, retrievable memory a new run needs before it decides.

**How does Vilix AI give a scheduled agent memory between runs?**
Connect each tool to Vilix AI once over MCP. The agent calls get_context at run start and save_turn at run end, so the next run reads what the last run decided, promised and sent, conflicts resolve with last write wins, and the same memory is shared with your other tools.
