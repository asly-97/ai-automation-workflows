# OpenClaw 2026.11.11 and 2026.11.12: The Reliability Patch, Step by Step

OpenClaw shipped two patches in one day, November 29, 2026. Version 2026.11.11 is a reliability release built from 100 pull requests, 134 commits and 40 contributors, with no breaking changes. Hours later, 2026.11.12 fixed a message race, stopped scheduled tasks from reporting fake success, and added support for GPT-6.1 Terra. This guide walks through what changed, how to update safely, and the one command that fixes the only documented upgrade quirk.

Episode: Agentic Pod EP74, OpenClaw 2026.11.11: Two Patches in One Day, on YouTube at youtu.be/d48k6qIpKKs

## What OpenClaw is

OpenClaw is an open source personal AI agent from the OpenClaw Foundation, released under the MIT license. It runs on your own hardware on Windows, macOS and Linux, you talk to it through messaging channels and a browser-based control interface, and it installs with npm:

```bash
npm install -g openclaw
```

## What 2026.11.11 fixed

The release focuses on five areas: updates, backups, models, messaging, and the Doctor repair tool.

- Updates and Doctor recovery: the update path and its recovery flows were fixed, so a failed update is no longer a dead end.
- Backups: backup verification no longer holds a live read transaction on the database, so SQLite WAL checkpoints resume and the agent keeps working while backups verify.
- macOS: a LaunchAgent PATH fix, so the background service finds its tools again.
- Docker: the Docker Compose CLI now shares the Gateway process namespace.
- Windows: a Scheduled Task handoff fix, so scheduled work starts with the right state.
- Local models: the built in llama server now defaults to port 9931.
- Models and messaging: model connection fixes, messaging channel fixes, and fixes in the browser-based control interface.

## The one quirk, and its one command

Some pnpm installs upgrading from 2026.11.10 exit with an error code 1 exactly once. Do not reinstall. Run:

```bash
openclaw update repair
```

The repair command settles the install, and the upgrade completes.

## What 2026.11.12 fixed, the same day

- A race where a follow-up message sent while the agent was mid run could swallow the first request's reply. Both messages now get their answers.
- Scheduled tasks could report success when they had not actually succeeded. That fake success reporting is fixed.
- Support for GPT-6.1 Terra was added.

## How to update, step by step

1. Check your current version and take a backup first. The new release makes backup verification safer, so use it.
2. Update the normal way, with npm or the built in updater. Most installs land clean on 2026.11.12.
3. If you installed with pnpm and the upgrade exits with an error once, run `openclaw update repair` instead of reinstalling.
4. Verify with two quick tests: send your agent two messages in a row and confirm both answers arrive, then run a scheduled task and confirm it really did the work.

## Who should update today

Anyone who runs OpenClaw daily, and especially anyone who relies on scheduled tasks or sends follow-up messages while the agent is working. There are no breaking changes in 2026.11.11, so the update is low risk, and the fake success fix alone is worth it.

## Gotchas and limits

- The pnpm quirk only affects upgrades from 2026.11.10, and only once. If your upgrade finished cleanly, you do not need the repair command.
- All figures and fix details here come from the official OpenClaw release notes and changelog. Check them for the full list before updating a production setup.

## Sources

- Official OpenClaw releases on GitHub: https://github.com/openclaw/openclaw/releases
- Official OpenClaw documentation: https://docs.openclaw.ai
- Episode video: https://youtu.be/d48k6qIpKKs
