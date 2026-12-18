# Perplexity for Engineering: The Coding Agent That Swaps Models Mid-Task, Step by Step

On December 17, 2026, Perplexity launched Perplexity for Engineering, a coding agent built for work across local development environments, remote machines, and the cloud. This guide walks through what it does, how to set it up, a safe starter workflow, and the limits to know before your first session.

## What Perplexity for Engineering does

- Coding agent that orchestrates frontier models from one workspace, in the Mac app or the Perplexity CLI.
- Code Mode, its harness, keeps the context a task needs (the conversation, codebase knowledge, and product decisions) independent of the model.
- Switch models between messages inside one task, even across providers, and the task keeps its history.
- Pair two models on one task: one writes the code, the other reviews it.
- Connected Devices links a laptop, a workstation, and remote Linux or GPU servers. Import existing SSH configs and choose the machine for each task.
- Teammates are persistent agents with standing assignments. They keep working after the laptop closes, check in and report progress, and take no consequential actions without approval.
- Track tasks and review diffs from the web, Slack, iOS, or Android.

## Reported results

- Artificial Analysis Coding Agent Index v2.1: top score 60.2, from a multi-model setup with Gemini 4 Carbon (high) writing and Claude Opus 5.5 as critic (max). Perplexity post, December 17, 2026.
- Terminal-Bench 4.1 Computer runs: pass rates within 2 points of each native harness in Perplexity's own runs, for example 56% versus Claude Code at 55% for Claude Opus 5.5, at $3.04 versus $4.31 average cost. Perplexity reports 21% lower API cost than Codex and 28% lower than Claude Code.
- CobbleDB, Perplexity's page retrieval storage system: two engineers worked with hundreds of agents for two months, and median batch read time fell from 31.4 ms to 5.6 ms after the migration.
- Perplexity reports that the vast majority of its pull requests are now authored, reviewed, and merged with Perplexity Computer.

## Step by step

1. Open the Perplexity Mac app, or install the Perplexity CLI on macOS or Linux.
2. Sign in with a Pro or Max plan. Perplexity for Engineering is included in those plans.
3. Migrate your existing setup: chats, skills, and remote MCP servers import from Claude Code or Codex.
4. Connect your machines: open Connected Devices, import your SSH config, and confirm each laptop, workstation, or remote server shows up.
5. Start a first task on the machine that fits it: a quick test on the laptop, a heavy job on the GPU server.
6. Review every diff before anything merges, and keep approval gates on for Teammates.

## Starter prompt

```text
Read this repo and map the riskiest files. Change nothing until I approve your plan.
```

Then follow up in the same task: approve the plan, switch the model between messages if you want a second opinion, and let a second model review the diff before you merge.

## Gotchas

- Windows and a browser version are not available yet, per launch reports. At launch it is the Mac app plus the CLI on macOS and Linux.
- The 60.2 index score comes from one specific two model pairing in Perplexity's own post. No outside team had independently tested the full setup at launch time, so verify results on your own repository.
- The cost comparisons are Perplexity's own Terminal-Bench runs. Treat them as reported numbers, not independent benchmarks.
- Tasks run through Perplexity count toward your plan's Computer usage, so long Teammate jobs can eat the allowance. Check the meter before leaving big jobs running.
- Teammates do not take consequential actions without approval. Keep that approval step on, especially for merges and rollouts.

## Episode

Hear Liam and Stella break this down on Agentic Pod: https://youtu.be/AvZkZvelE0E

## Sources

- Perplexity blog, December 17, 2026, Introducing Perplexity for Engineering: https://www.perplexity.ai/hub/blog/introducing-perplexity-for-engineering
