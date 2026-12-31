# Does Cline Remember Between Sessions? The Memory Bank, Its Limits, and the Hosted Fix

Episode: [Agentic Pod EP138 on YouTube](https://youtu.be/QdjyPRJ53gQ)

Source: https://vilix.ai/blog/does-cline-remember-between-sessions-honest-breakdown (Vilix AI blog post "Does Cline Remember Between Sessions? The Honest Breakdown", read in full 2026-12-31).

## Inside a task, Cline remembers everything

While a task runs, Cline carries the full conversation: every message, every file it read, every edit, every test result. Long multi-file refactors work because the agent can reference a decision from forty messages ago as easily as one from two messages ago. Checkpoints let you roll back to an earlier point in the task without losing the thread. Within one task, memory is a solved problem.

## Between tasks, everything resets

Start a new task and the conversation is gone. As one long-term user put it, each conversation is a new session, with no persistent memory between sessions unless you configure something extra. The model behind Cline keeps no record of your past tasks, your decisions, or what worked last time.

What survives is whatever lives in your project files. At task start Cline reads configuration: the `.clinerules` folder or file, `.clineignore`, and workspace files like `AGENTS.md` if the project has one. These are standing instructions, a project constitution. They say "use TypeScript strict mode and never commit without running tests." They cannot say "last Thursday we tried three approaches to the auth middleware and the third one worked." Rules describe how to work. History describes what happened. Files give you the first, not the second, unless someone writes it down.

## The Memory Bank, and what it actually is

The Cline community settled on a methodology called the Memory Bank to give sessions continuity. It is not a feature you toggle. It is a discipline: a folder of markdown documents in the project root that Cline reads at the start of each task and updates as it works.

The standard files are **projectbrief.md** (what the project is and what it does), **activeContext.md** (the current work focus, updated most often), **systemPatterns.md** (architecture decisions), **techContext.md** (the technologies in play), and **progress.md** (what works, what is broken, what is left). You set it up by copying the custom instructions from the Memory Bank documentation and asking Cline to initialize one. After that, "update memory bank" gets Cline to document the current state, and opening a new session with "follow your custom instructions" has it rebuild its understanding from the files before doing anything.

Used seriously, it changes multi-day projects. The agent stops asking you to re-explain the architecture, because it wrote down where it left off. For one developer on one project, it works.

## The honest limits

The Memory Bank solves continuity inside one project, on one machine, for a developer who keeps it updated. Step outside that box and it falls apart.

- Switch projects and the memory stays behind. The lessons from debugging the auth service do not transfer to the billing service.
- The files live in the repo or workspace, so a laptop and a desktop hold separate piles of notes unless you sync them yourself.
- It demands constant discipline: end a session in a rush without updating the notes and the next session rebuilds from stale records, then acts on them confidently. The failure mode is not forgetting, it is remembering wrong.
- It is Cline-only. The same developer runs Claude Code in a terminal, asks questions in a chat app, runs automations on a schedule. None of those see the Memory Bank.
- Nothing is automatic: every read and write depends on prompts and habits. No background process decides what is worth keeping. It is a well-labeled filing cabinet, and you are the clerk.

## The fix: memory that behaves like infrastructure

Cline speaks MCP, the Model Context Protocol, so it can talk to a hosted memory service like any other MCP server. Point it at a memory layer that lives in the cloud and the agent gets memory that follows it everywhere. That is the design behind Vilix AI.

1. Connect each tool once over MCP: https://vilix.ai/get-started
2. At the start of a task, the agent calls `get_context` to pull the shared context: past decisions, what was tried, and what worked, across projects and tools. Retrieval is semantic plus keyword.
3. At the end, it calls `save_turn` to store the full exchange, not a summary, with a source label for the tool and session that produced it. Failures are saved too.
4. When records disagree, newest wins. Projects keep clients separate (one Vilix AI account per client works for agencies), project rules scope each project, user rules follow you everywhere, skills store reusable playbooks, and the agent inbox passes notes between agents.
5. The Tuesday session on the laptop and the Thursday session on the desktop draw on the same history. The coding agent and the chat app share what each other learned. No per-project setup, no manual updates, nothing to go stale.

Vilix AI is cloud-hosted, so there is nothing to run and no infrastructure to manage. It stores full conversation history, not just extracted facts. The free plan is free forever, the Pro trial runs seven days with no credit card, and your data stays portable: export everything or delete it anytime.

## Prompts

- "Before you start this task, pull our last sessions on this service. List the approaches already tried and what worked, then continue from there."
- "Save this session in full: the decisions, the dead ends, and the fix that worked, so the next session and every other tool start from this record."

## FAQ

- Does Cline remember between sessions? Inside a task, yes, completely. Between tasks, no, not on its own. Only what lives in project files survives, plus whatever a Memory Bank discipline writes down.
- What is the Memory Bank? A folder of markdown files in the project root (projectbrief.md, activeContext.md, systemPatterns.md, techContext.md, progress.md) that Cline reads at task start and updates on request. It is a methodology, not a built-in feature.
- How does Vilix AI differ from the Memory Bank? The Memory Bank is per-project files on one machine, maintained by hand, visible only to Cline. Vilix AI is one cloud-hosted memory over MCP that follows you across projects, machines and tools, with full history and source labels.

## Links

- Blog post: https://vilix.ai/blog/does-cline-remember-between-sessions-honest-breakdown
- Vilix AI: https://vilix.ai
- Get started: https://vilix.ai/get-started
