# Does Claude Code Remember Between Sessions?

Episode: [Agentic Pod EP130 on YouTube](https://youtu.be/pw1e7PykH4I)

Source post: https://vilix.ai/blog/does-claude-code-remember-between-sessions/

## The short answer

Partly. Every Claude Code session starts fresh, with its own context window. Two mechanisms carry over, and the session itself is not one of them.

## What persists

### 1. CLAUDE.md: instructions you write

- Loaded at every session start: the project file in your repo, your global file in `~/.claude/`, and subfolder files when Claude works inside them.
- Start one fast with `/init`, which drafts a CLAUDE.md from your codebase.
- Type `#` followed by text mid session to save a note straight into the most relevant CLAUDE.md.
- Since version 2.1.277, Claude Code reads a repo's AGENTS.md when no CLAUDE.md exists.
- Treat it as standing instructions, not memory: build commands, conventions, project layout, auth patterns.

### 2. Auto memory: notes Claude writes

- Preferences, corrections, and ongoing work, stored in `~/.claude/projects/<project>/memory/` on your machine.
- At session start, Claude loads the first 200 lines or 25 KB of MEMORY.md, then pulls topic files when needed.
- `/memory` opens the files or turns the feature off. `/context` shows exactly what loaded.
- It captures learned patterns. It does not store your conversations.

## The gap

- Compaction summaries belong to the session that made them. The next session never receives them.
- Scheduled tasks start a fresh session every firing. Learned state survives only in hand built state files you design, and a crash mid write can leave them half updated.
- Memory is per machine: a second machine or a teammate gets none of it.
- Memory is per tool: Codex, Cursor, n8n, and Make start from zero.
- Nothing retrieves: files load in full or not at all, with no semantic search over past work.

## The fix: a hosted memory layer

Vilix AI is cloud-hosted memory over MCP, with zero infrastructure to run:

1. Connect each tool once over MCP: https://vilix.ai/get-started
2. At session start, the agent calls `get_context` to load the past.
3. At session end, it calls `save_turn` to store the full exchange.
4. Retrieval is semantic plus keyword search, with last write wins and recency aware ranking.
5. Full conversation history is stored, so a scheduled task wakes up, pulls what its previous runs did and said, and continues.
6. One Vilix AI account per client keeps agency client context separate.
7. Export or delete everything anytime. Free forever, with a 7-day Pro trial and no credit card.

## FAQ

**Can Claude Code remember between sessions at all?**
Its rules can, through CLAUDE.md, and its learned patterns can, through auto memory on that one machine. Its sessions cannot.

**Why do scheduled Claude Code runs forget?**
Each firing is a brand new session. Without an external memory layer or hand built state files, nothing from the last run is in context.

**Does Vilix AI store summaries or full conversations?**
Full conversation history, saved with save_turn and loaded with get_context, with semantic plus keyword retrieval on top.

## Links

- Blog post: https://vilix.ai/blog/does-claude-code-remember-between-sessions/
- Vilix AI: https://vilix.ai
- Get started: https://vilix.ai/get-started
