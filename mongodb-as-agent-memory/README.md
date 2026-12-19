# MongoDB Stores the Documents. Vilix AI Remembers What Matters

Your agent already stores its facts in MongoDB. Each fact is a document with a source, a timestamp and a confidence score, queryable in a way a key-value blob never is. Documents match the shape of memory, Atlas Vector Search retrieves by meaning with metadata filters, TTL indexes expire old documents, and LangChain ships MongoDB chat history support. But MongoDB stores what you tell it to store and decides nothing. Nobody promotes a mid-run lesson into a memory, semantic recall needs an embedding pipeline you run, TTL forgets on a timer instead of relevance, a quiet free cluster pauses after 30 days, and the facts stay invisible to every other tool you use. This guide shows what MongoDB actually gives an agent, the five memory jobs it never does, the honest DIY bill, and the architecture that fixes it: MongoDB as the document store, Vilix AI as the memory layer on top.

Episode: [Agentic Pod EP113 on YouTube](https://youtu.be/a-_uQcAPngw)
Full post: [Can You Use MongoDB as AI Agent Memory? Where Documents Shine and Where They Stall](https://vilix.ai/blog/can-i-use-mongodb-as-ai-agent-memory/)

## The problem, concretely

- A nightly agent stores every fact it learns as a MongoDB document, with source, timestamp and confidence. The store works perfectly and the agent still starts over.
- A client switched to net-15. The fact sits in the collection, saved weeks ago.
- The next run queries by date instead of meaning, never finds its own fact, quotes net-30 again, and re-asks a question the client already answered.
- Nothing in the database promotes that fact into tonight's context, and no other tool the agent uses can see it at all.

## What MongoDB actually gives your agents

- Queryable documents: facts stored as documents with source, timestamp and confidence fields, so you can filter and sort memory in a way a key-value blob never allows.
- A flexible schema with no migrations: new fact shapes land without altering tables first, which fits how fast agent memory changes shape.
- Atlas Vector Search with metadata filters: semantic recall over your documents, narrowed by client, source or date, once you supply the embeddings.
- TTL indexes: old documents expire automatically, a crude but real form of forgetting.
- LangChain MongoDB chat history support: conversation history persistence is a shipped integration, not a custom build.

## The five jobs MongoDB never does

| Missing job | What happens without it | Why it hurts |
| --- | --- | --- |
| Extraction | Raw runs pile up; nobody decides which facts are worth keeping as memories | Extraction is an LLM call with a schema and a rubric after every run, and it is your code to build and maintain |
| Semantic recall pipeline | Finding a fact by meaning needs embeddings generated, stored and kept in sync | You run the whole embedding pipeline yourself, forever, and a stale index quietly returns the wrong facts |
| Relevance instead of timers | TTL indexes forget on a timer, not on relevance | A fact can expire while it still matters, or linger long after it stopped being true |
| Staying awake and hosted | A quiet free M0 cluster pauses after 30 days with no connections | The memory layer sleeps exactly when a scheduled agent comes back for it |
| Cross-tool sharing | The facts stay inside your database, invisible to every other tool | Each tool keeps its own silo, the exact disease a shared memory layer exists to cure |

## Your options, honestly

| Option | How it works | Where it strains |
| --- | --- | --- |
| MongoDB as the whole memory | Store facts and transcripts as documents, query them back per workflow | You own extraction, the embedding pipeline, index health, TTL policy and per-tool retrieval wiring, forever |
| MongoDB plus a DIY memory layer | Your extraction prompts, embedding pipeline and ranking logic on top of MongoDB | A real engineering project to build and keep honest, per deployment |
| MongoDB as the store only | MongoDB keeps the documents it is great at; a hosted memory layer holds the past | Fixes the gaps at once: extraction, ranking, enforcement and sharing are the layer's job |
| A shared memory layer over MCP | Agents save and load context in Vilix AI over MCP, the same memory across runs and tools | MongoDB keeps doing what it is best at, and the memory follows every tool |

## The fix: MongoDB as the store, Vilix AI as the memory

Vilix AI is a cloud-hosted memory layer your agents and tools reach over MCP, so an automation gains memory without gaining a memory system to build and operate. Vilix AI stores full conversation history, not just extracted facts, so the reasoning behind a decision is still there when you need it, and retrieval is semantic plus keyword, so recall finds what you meant and exact names still match literally.

The loop is two calls:

1. `get_context` loads relevant context before a run acts, at the start of every run.
2. `save_turn` stores what the run learned when it finishes: what it did, what it decided and why, and what the next run should pick up, with failures saved too.

What Vilix AI holds for you:

- Full conversation history, not just extracted facts, plus projects, rules and skills you build once and reuse everywhere.
- Semantic plus keyword retrieval with reranking and recency, so the right facts surface without an embedding pipeline of your own.
- When two tools write conflicting facts, last write wins, so there is always one coherent record everywhere at once.
- One Vilix AI account per client for agencies, so each client's context stays separate.
- Cloud-hosted with zero infrastructure: no cluster to keep awake, no indexes to babysit.
- Your data stays yours: export everything anytime, or delete it. Your call.
- Start free forever, or try Pro for 7 days, no credit card.

## Setup sketch

1. Connect Vilix AI to the tools you already use from https://vilix.ai/get-started (under two minutes per tool).
2. Keep MongoDB where it already earns its place: application documents, run state and anything your code queries directly.
3. At the top of every run, call `get_context` with the client or job name and today's inputs, and brief the agent with what comes back before it acts. Make the recall unconditional, before any reasoning.
4. At the end of the run, call `save_turn` with the run's decisions, promises, answers given and failures, under a source label that names the job.
5. Decide what gets remembered: what was decided, what was promised, and what changed since last run. Everything else can stay in MongoDB or be re-derived.

## Prompts

- Run start: "Before you act, load your memory for this client. List the current payment terms, what you promised last run, and which questions are still open. Do not quote terms or repeat a question unless the memory says conditions changed."
- Run end: "Save this run: every decision you made, every answer you sent, every promise you made, and every approach that failed. Write it so tomorrow's run can pick up exactly where you stopped."

## FAQ

**Can you use MongoDB as AI agent memory?**
Yes, as the store. Documents match the shape of memory, they are queryable with source, timestamp and confidence, Atlas Vector Search retrieves by meaning with metadata filters, and TTL indexes expire old documents. But MongoDB is storage, not a memory manager: extraction, the semantic recall pipeline, relevance judgments, hosting and cross-tool sharing are software you build on top, or a hosted layer you connect over MCP.

**What does MongoDB do well for agents?**
Queryable documents with a flexible schema and no migrations, Atlas Vector Search with metadata filters, TTL indexes, and LangChain chat history support out of the box.

**What breaks first in a DIY MongoDB memory?**
The find. A fact can sit in the collection and still never surface, because the run queries by date or keyword instead of meaning. Extraction is second: without it, the collection fills with raw runs nobody promoted into memories.

**How does Vilix AI give a scheduled agent memory between runs?**
Connect each tool to Vilix AI once over MCP. The agent calls get_context at run start and save_turn at run end, so tomorrow's run reads what today's run decided, promised and sent, conflicts resolve with last write wins, and the same memory is shared with your other tools.
