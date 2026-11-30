# Cascade Remembers the Project. Give Devin Local Memory That Survives the Next Rewrite

Windsurf's old agent, Cascade, carried a built-in Memories feature: your own notes plus facts it picked up from past interactions, loaded into every new session. In June 2026 Cognition folded Windsurf into the Devin line as Devin Desktop, rewrote the local agent as Devin Local, and the memory went with the old agent. Devin Local's own documentation lists it plainly under limitations: the agent does not persist memories between sessions. This guide shows the gap, what the vendor offers instead, and the architecture that survives rebrands: memory stored outside the tool, in Vilix AI, read by every agent you run.

Episode: [Agentic Pod EP75 on YouTube](https://youtu.be/GwRTJIFig5g)
Full post: [Windsurf's Memories Died With Cascade. Your Devin Local Sessions Start Blank.](https://vilix.ai/blog/windsurf-devin-local-memory-between-sessions/)

## The problem, concretely

- Last week your agent learned how your payments module retries failures, and which queue library you threw out for losing messages.
- Today you open a fresh session and ask it to wire retries into a new endpoint.
- It reaches for the library you already rejected.
- The sidebar still shows Friday's conversation. The agent never read it.

Every session starts from a blank slate and has to reconstruct what it knew. That reconstruction costs tokens, and it costs your attention: you watch the agent re-ask a decision you settled, then you pay again double-checking its re-derivation.

## What Cascade gave you (and what replaced it)

- Memories: notes you set yourself, like which auth pattern the project uses or which files not to touch, plus facts the agent picked up from past interactions by itself.
- Every new session started with those memories loaded into context.
- The shadow side: the model could store memories without you confirming first, which researchers flagged as a quiet spot for injected content to lodge itself and get reloaded into every future session.
- The replacement: Devin Local, rewritten from the ground up, with no memory persistence between sessions.
- The migration path: the "Devin: Open Cascade Migration Wizard" moves your critical memories into skills. What the vendor supports going forward is rules, AGENTS.md files, and skills: context you write down yourself, in files you own.

Your agent's memory went from something the tool maintained for you to something you maintain for the tool.

## The vendor fixes, and how each one strains

| Fix | How it works | Where it strains |
| --- | --- | --- |
| Migration wizard into skills | Moves critical Cascade memories into skills, the supported way to give Devin Local reusable behavior | One-time move. Nothing new gets learned or stored by the agent itself after that |
| Rules and AGENTS.md files | Durable instructions in files you own, read at session start | The moment the file drifts from reality, the agent follows outdated instructions with full confidence, and you find out when something breaks |
| Standing instruction to read and write a notes file | The agent reads a shared file before acting and writes when something gets settled | The file lives in one project. Your other AI tools do not read it, so a second tool means briefing a second amnesiac agent |

Do the vendor steps anyway: run the wizard while your Cascade memories still exist, and consolidate durable facts into one AGENTS.md treated like a living document. Then put the memory itself somewhere the next rebrand cannot reach.

## The fix: memory outside the tool, in Vilix AI

Vilix AI is a cloud-hosted memory layer that plugs into AI tools over MCP. The same memory follows you from Devin Local to Claude Code to Cursor and anything else you run. No servers to maintain, no files to sync, no wizard to run when the vendor rewrites its agent again.

The loop is two calls:

1. At the end of a session, the agent saves the turn with `save_turn`, with a source label, so the memory records which tool settled what. Settled decisions, rejected libraries, and failed attempts all get saved. Failures teach.
2. At the start of the next session, in any tool, the agent calls `get_context` before acting. Newest record wins, so Friday's settled decision beats Monday's fresh guess.

What Vilix AI holds for you:

- Full conversation history, not just extracted facts, so you can reopen the actual discussion behind any decision instead of trusting a summary.
- Semantic retrieval for past decisions by meaning, plus keyword retrieval for exact values like file names, library names, and error codes.
- Projects and project rules, your own user rules, and reusable skills, all in the same memory.
- An agent inbox, so settled facts can be pushed to your agents instead of waiting to be found.
- One Vilix AI account per client for agencies, so each client's context stays separate.

Verify it the hard way: settle a fact in one session, open a fresh session in a different tool, and ask for it back. If the check fails, the instruction to read memory is decoration. With Vilix AI wired in, the check passes because the memory never lived inside the tool that got rewritten.

## Prompts to copy

Session start, as a standing instruction in every tool:

```
Before acting, call get_context in Vilix AI for this project.
Use what it returns as settled fact. If it conflicts with what I say
now, what I say now wins, and save the correction with save_turn.
```

Session end:

```
Save this session to Vilix AI with save_turn: what we decided, what
we rejected and why, what failed, and what is still open. Label the
source with this tool's name.
```

## FAQ

**Does Devin Local remember anything between sessions?**
No. Its own documentation lists memory persistence between sessions as a limitation. Rules, AGENTS.md files, and skills are the supported way to give it reusable context, and all of them are files you maintain yourself.

**What happened to my Cascade Memories?**
Cascade was replaced by Devin Local when Windsurf became Devin Desktop in June 2026. The "Devin: Open Cascade Migration Wizard" moves critical memories into skills. Run it while the old memories still exist.

**Is a rules file enough?**
For one tool in one repo, mostly. It stops working the moment the file goes stale, and it never reaches your other tools. External memory over MCP is read by every tool, so the context follows you instead of living in one project folder.

**What does Vilix AI cost to try?**
Free forever on the free plan, with a 7-day Pro trial and no credit card required. You can export everything or delete it whenever you want, so the memory layer never becomes another lock-in problem.

## Links

- Full post: https://vilix.ai/blog/windsurf-devin-local-memory-between-sessions/
- Vilix AI: https://vilix.ai
- Get started: https://vilix.ai/get-started
- Episode: https://youtu.be/GwRTJIFig5g
