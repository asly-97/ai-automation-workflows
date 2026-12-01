# Cursor Is Now Grok Build: What Changed, How to Try It, and the December 7 Deadline

On November 30, 2026, SpaceXSI and Cursor brought their AI coding products together under one name: Grok Build. Cursor becomes the Grok Build desktop app, and the Grok Build TUI becomes its companion terminal product, now with Cursor's agent harness and third-party models built in.

This guide covers what changed, what stayed the same, how to try the new Agents Window step by step, a real code mode workflow prompt, and the one deadline that can break team workflows. It goes with Agentic Pod EP78: https://youtu.be/iyqXjH9I9gY

## What changed

- **The name.** The Cursor desktop app is now the Grok Build desktop app. The Grok Build terminal tool (the TUI) is its companion, running a new, improved version of Cursor's agent harness underneath.
- **The brand map.** Grok is the general chat assistant, Grok Build is the coding app for developers and enterprise teams, Grok Bot covers AI teammates for general knowledge work, the Grok API covers products for voice, image, and more, and Grok Origin is described as an agent-first code repository.
- **The background.** In August 2026, SpaceX completed its acquisition of Cursor, bringing the product and ML teams under one roof. The November 30 post unifies the brand under Grok.

## What stayed the same

The core app experience is unchanged: the IDE, your agent sessions, and third-party models all work as they did before. Command-line and API automations calling `agent` keep working as written.

## The rewritten Agents Window

The Agents Window is the primary interface for coding with agents in Grok Build, and it was completely rewritten for this release:

- It loads faster, uses less memory, and is 3x more responsive. Switching between long agent chats, which used to take up to a few seconds, now feels instant.
- Heavy work was rearchitected into separate worker threads, freeing the renderer to respond to user actions as quickly as possible.
- It is no longer built on top of the IDE's VS Code internals. It is designed from the ground up for managing dozens or hundreds of agents in parallel.
- Grok Build on the web now runs on the same foundation, so cloud agents and Projects work just as well in your browser as on desktop.
- The rewrite itself was done using Grok Build Projects: a small team of engineers, PMs, and designers worked in one team project with shared context and multi-agent coordination, and finished in weeks instead of the months initially planned.
- The new Agents Window is available in open beta now and will roll out more broadly in the coming weeks.

## New features to know

- **Projects, rebuilt for multiplayer.** Multiple team members work with agents in a shared space, with shared context, to ship complex features or migrations.
- **Apps.** Deploy what you build as a hosted app, and share it with a URL.
- **Agents SDK.** Build your own agents and apps on the same harness that powers Grok Build.
- **Computer use, local and in the cloud.** Grok Build agents can drive desktop apps and check UI work, on your machine or on cloud VMs.
- **Agents over SSH** now keep working, even with your laptop closed.

## The terminal: Grok Build TUI

The TUI keeps the original Grok Build TUI interface and runs the new version of Cursor's agent harness underneath. For developers coming from the Cursor CLI, it adds:

- **Third-party model support.** Use the latest models from Anthropic, Google, and open models right in the terminal.
- **Code mode and workflows.** Automatically break down large tasks, run them across hundreds of agents in parallel, verify the work, and summarize the results in one report.
- **Dynamic memory.** Agents learn from your sessions and carry that knowledge forward, so each session starts where the last one left off.
- **Agent-to-agent messaging.** Subagents in a session can talk to each other directly, coordinating and unblocking one another, and you can step in and steer any of them at any level.
- **Remote control.** Start a session on your laptop and keep steering it from the Grok Build mobile app. Commands, file edits, and tests still run on your machine.
- **Interoperability.** Run `/import-claude` to bring over your Claude Code settings in one step, including permissions, environment variables, MCP servers, and hooks. Run `/resume-claude` or `/resume-codex` to pick up your previous Claude Code or Codex sessions in Grok Build.

## How to try it, step by step

1. **Open the desktop app.** It is the same app you already use, now called Grok Build. Your IDE setup, agent sessions, and third-party models carry over.
2. **Join the Agents Window open beta.** The rewritten window is in open beta now, with a broader rollout in the coming weeks. Open a few long agent chats and switch between them to feel the speed change.
3. **Try a multiplayer Project.** Put your team and its agents in one shared space with shared context for a real feature or migration.
4. **Import your terminal setup.** In the Grok Build TUI, run `/import-claude` to bring over Claude Code permissions, environment variables, MCP servers, and hooks, or `/resume-claude` / `/resume-codex` to continue an old session.
5. **Run one real code mode task.** Use the workflow prompt below on a real migration or refactor, and read the single summary report it produces.
6. **Mark December 7 on the team calendar.** See the deadline below, and swap your tags before it arrives.
7. **Optional: join the workshop.** The announcement links a workshop on December 3 to learn more.

## A real workflow prompt

For code mode in the terminal, give the agents a task with a built-in verification step:

> Split this migration across agents, run the tests, verify each part, summarize in one report.

That one line uses the pattern the announcement describes: break a large task down, run it across agents in parallel, verify the work, and summarize the results in one report. Steer any subagent directly if it gets blocked, since agent-to-agent messaging lets them unblock each other first.

## The December 7 deadline

If you currently tag `@Cursor` in Slack, GitHub, Linear, Jira, or other apps to hand work to an agent, switch to `@Build` starting December 7. Audit your team workflows, bots, and docs for the old tag before that date. Command-line and API automations calling `agent` keep working as written, so scripts do not need the same swap.

## Gotchas and limits

- The new Agents Window is an open beta, rolling out more broadly over the coming weeks, so not every install gets it on day one.
- The `@Cursor` to `@Build` tag change has a hard date: December 7. The announcement says to switch starting December 7; it does not promise the old tag keeps working after that.
- Grok Origin gets one line in the announcement (an agent-first code repository) with no product details, so treat it as a name to watch rather than something to plan around yet.
- The performance figures (3x more responsive, less memory, switching that feels instant) are the team's own reported numbers in the announcement, not independent benchmarks.
- The rewrite was completed in weeks using Grok Build Projects, per the announcement. That is the team's own account of its process.

## Who this is for

- Cursor users who need to know exactly what the rename changes and what it does not.
- Teams running many coding agents in parallel, who feel the old Agents Window slow down on long chats.
- Terminal-first developers who want third-party models, code mode workflows, and an easy import path from Claude Code or Codex sessions.
- Team leads with `@Cursor` tags wired into Slack, GitHub, Linear, or Jira, who own the December 7 swap.

## Sources

- Official announcement, November 30, 2026: https://grok.com/news/cursor-is-now-grok-build
- Episode: https://youtu.be/iyqXjH9I9gY
