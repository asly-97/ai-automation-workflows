# Claude Code Persistent Memory Between Sessions: How to Set It Up

Episode: [Agentic Pod EP132 on YouTube](https://youtu.be/n3iJAuuggXA)

Source post: https://vilix.ai/blog/claude-code-persistent-memory-between-sessions/

## The short answer

Claude Code only keeps working context for the lifetime of a session. To get persistent memory between sessions, combine its built-in memory files with an external memory store: keep durable project facts in CLAUDE.md files, and connect an MCP memory server so decisions, progress, and conventions are saved once and recalled automatically at the start of every future session, on any machine.

## Step 1: CLAUDE.md for stable facts

Claude Code automatically reads CLAUDE.md memory files at the start of a session, from the current directory, parent directories, and your home folder. Good candidates:

- The stack and how to run the project (build, test, and lint commands)
- Coding conventions the project follows
- Architecture notes that rarely change
- Hard rules, like "never commit directly to main"

CLAUDE.md is static. It does not record what happened: the decision you made on Tuesday, the approach that failed on Wednesday, the half-finished refactor you need to resume on Thursday. Someone has to write and maintain it by hand, and it only travels with the machine or repo that holds the file.

## Step 2: Add an MCP memory server in five steps

1. Pick a memory store. Local file-backed keeps everything on your disk; hosted means the memory follows you to any machine with no files to sync.
2. Register it with Claude Code. Add the server to Claude Code's MCP configuration so its tools (save memory, recall memory, list, delete) are available in every session.
3. Write a session-start habit. Add a short instruction to your CLAUDE.md or project rules: at the start of each session, query the memory store for relevant context about the current task before doing anything else.
4. Write a session-end habit. Same place, second instruction: before wrapping up, save the durable outcomes: decisions made, approaches that failed, and where the work stands.
5. Test it with a fresh session. Close everything, open a new session, and ask what it knows about the project. If it briefs you correctly, the loop is working.

Steps 3 and 4 are what turn a memory store into actual persistent memory. The tools alone do nothing; the agent has to be told when to read and when to write.

## The hosted option: Vilix AI

Vilix AI exposes shared memory over MCP, so every Claude Code session, and every other connected tool, pulls from the same store with nothing to sync and zero infrastructure to run:

1. Connect each tool once over MCP: https://vilix.ai/get-started
2. At session start, the agent calls `get_context` to load relevant context, with semantic plus keyword retrieval.
3. At session end, it calls `save_turn` to store the full exchange, with a source label for the tool and session.
4. Failures are saved too, so future sessions skip dead ends. Newest wins when facts are updated.
5. Projects and project rules keep each project's context scoped. User rules follow you everywhere. Skills store reusable know-how. The agent inbox passes notes between agents.
6. Export or delete everything anytime. Free forever, with a 7-day Pro trial and no credit card.

## Keep memory useful, not noisy

- Save decisions and outcomes, not play-by-plays. "Chose Postgres over SQLite for the queue table because of concurrent writers" beats a transcript of the whole debugging session.
- Save failures. The approaches that did not work are the most valuable memories.
- Prune on a schedule. Once a month, delete or update entries that no longer reflect the project. Stale memory is worse than no memory.
- Prefer semantic recall. "The caching decision" should surface even if you saved it under "Redis removal."

## FAQ

**Does Claude Code remember between sessions on its own?**
Within a session it remembers everything. Across sessions, only what CLAUDE.md holds and what an external memory store saves and recalls.

**Why not just use CLAUDE.md?**
It holds stable facts well, but it is static, hand maintained, and local to one machine or repo. It never records decisions, failures, or progress.

**How does Vilix AI give Claude Code persistent memory?**
Connect once over MCP. Claude Code calls get_context at session start and save_turn at session end, so the next session on any machine reads what the last one did, with the same memory shared across your other tools.

## Links

- Blog post: https://vilix.ai/blog/claude-code-persistent-memory-between-sessions/
- Vilix AI: https://vilix.ai
- Get started: https://vilix.ai/get-started
