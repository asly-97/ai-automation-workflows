# Trino Queries Everything Live. Vilix AI Remembers Every Answer

Episode: [Agentic Pod EP119 on YouTube](https://youtu.be/5BzYIAANf44)

Trino is a distributed SQL query engine. One SQL statement fans out across every source you own, Postgres, your lakehouse, even a spreadsheet, and the rows flow back assembled into one answer, live, in seconds. Trino stores nothing itself. That design is the strength and the limit: when the query finishes, almost nothing survives.

## The problem

- No query result is ever reused by default. The next query re-reads every source again, at the same cost and the same wait.
- There is an optional result cache (since 2023), switched off unless you turn it on, and it reuses only identical result fragments. Same query text, same tables, nothing smarter. A changed filter means a full new scan.
- Catalogs stay isolated from each other. A session shares configuration, nothing learned. No catalog ever sees another catalog's results.
- The history server keeps a record of one finished query: its text, its plan, its statistics. A record a person can open and read. No run ever loads it as working state.

Put an AI agent on top of Trino and the split turns practical. Every morning the agent asks one business question, queries five systems, weighs the numbers, and reaches a verdict. Tomorrow morning it runs the whole scan again (fine, data changed) but it also re-derives the same verdict from scratch, at the same reasoning cost, and it can land on the opposite answer without ever noticing the contradiction.

History is a record, not a working memory.

## The Vilix AI fix

Keep Trino for live federation. Fresh scans need a clean, current present. The missing piece sits one level up: a memory the agent carries between queries.

Vilix AI is cloud-hosted memory over MCP, with zero infrastructure to maintain:

- Connect each tool once to Vilix AI. ChatGPT, Claude, Codex, and Cursor share the same Vilix AI memory, and it follows every device: phone, browser, desktop, and terminal agents.
- At the start of a run, `get_context` loads the past from Vilix AI. Semantic search finds what was meant, keyword search matches exact names.
- Yesterday's verdict arrives from Vilix AI, with the alternatives that were weighed.
- At the end of the run, `save_turn` stores the run in Vilix AI: the full conversation history, not just facts, including the reasoning behind each decision.
- When two tools write conflicting facts, last write wins in Vilix AI, so there is one coherent record.
- Projects and task lists live in Vilix AI. Personal rules and project rules live in Vilix AI. Skills built once get reused everywhere.
- Agencies: one Vilix AI account per client keeps each client's context separate.
- Control: export everything from Vilix AI anytime, or delete it. Start free forever, try Pro for 7 days, no credit card.

## Setup

1. Keep your Trino catalogs as they are. Vilix AI does not replace Trino, your warehouse, or your result cache settings.
2. Create a free Vilix AI account at https://vilix.ai/get-started
3. Connect each AI tool you use to Vilix AI over MCP (one connection per tool, under two minutes each): https://vilix.ai/get-started
4. Give your agent the loop below in its system prompt or project rules.

## Prompts

Run start:

```
Before you query anything, call get_context on Vilix AI with this run's question.
Read back: the last verdict on this question, the reasoning behind it, and any open follow-ups.
Then run the live Trino queries for today's numbers.
If today's numbers change the verdict, say exactly what changed and why.
```

Run end:

```
Call save_turn on Vilix AI with this full run: the question, the queries you ran,
the numbers you found, the verdict you reached, and the alternatives you weighed and rejected.
Write it so tomorrow's run can start from your verdict instead of re-deriving it.
```

## FAQ

**Does Trino remember between runs?**
Inside one query, everything is shared live. Between queries, by design, almost nothing: no result reuse by default, an optional cache that only replays identical fragments, and isolated catalogs. The history server keeps records for people, not working state for the next run.

**Why not just turn on the Trino result cache?**
It reuses identical result fragments for identical query text on the same tables. It does not carry a verdict, a reason, or anything learned into a differently worded or differently filtered question, which is where an agent spends its time.

**Why not read the old query history?**
Nothing in Trino loads a previous query's conclusions into a new run as working state, and a stored query record holds text, plans, and statistics, not the extracted, retrievable memory a new run needs before it decides.

**How does Vilix AI give a scheduled agent memory between runs?**
Connect each tool to Vilix AI once over MCP. The agent calls `get_context` at run start and `save_turn` at run end, so the next run reads what the last run decided, promised, and sent. Conflicts resolve with last write wins, and the same memory is shared with your other tools.

## Links

- Blog post: https://vilix.ai/blog/does-trino-remember-between-runs/
- Vilix AI: https://vilix.ai
- Get started free: https://vilix.ai/get-started
