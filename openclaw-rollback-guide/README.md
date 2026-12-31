# OpenClaw 2026.12.24: Safe Rollback, Install Cards and the projectId Change

OpenClaw version 2026.12.24 went live on GitHub on December 31, 2026 (release published 04:12 UTC). The official release notes list 5 highlights, 15 changes and 69 fixes, and no new model. This guide covers what changed, the one breaking change to fix before you upgrade, and the plugin SDK deadline that lands today.

Episode: [Agentic Pod EP139 on YouTube](https://youtu.be/2cVsPlbB-_A)

## What is new

- Failed upgrade rollback keeps your chats and restores `HEARTBEAT.md`, the file that lists the agent's standing checks (PR 230670, PR 214099).
- Knowledge page owners can compare saved versions and restore an earlier title and text without losing the version they replace (PR 231471).
- Asking for a plugin or skill shows a reviewable install card before the installation starts (PR 231503). Plugins can be filtered by capability, and a plugin's website, privacy policy and terms can be checked before installing (PR 230904). Newly installed plugins become the default for the tools they provide.
- Telegram: connect a new bot with a one-time link and choose whether the bot can see ordinary group messages (PR 231839).
- Terminal: steer the current turn, or queue messages, commands and shell lines while the agent works (PR 229803).
- Tool Search can be turned on or off per agent, and tools can be searched with Chinese terms (PR 230727, PR 230289).
- Side chat drafts open immediately; the parent conversation is copied only when you send the first message (PR 230616).
- Command-K finds older conversations with partial words or typos, and sessions can be filtered by device (PR 230233).
- On iPhone, change the model, effort or speed without losing your draft, or send a voice note straight from the recorder (PR 209149).

## Before you upgrade: the projectId change

Coordinators can now start workers in a project. In `sessions_create`, replace `cwd` with `projectId`, or omit it to use the destination defaults. Calls that still pass `cwd` are rejected (PR 230914, PR 231779).

1. Search every script and automation you own for `sessions_create`.
2. Replace each `cwd` argument with the matching `projectId`, or remove it to use the destination defaults.
3. Only then upgrade. Upgrading first means the old calls fail until you fix them.

## Plugin authors: 51 contracts expire today

The release notes list 51 synchronous plugin SDK contracts with `removeAfter: 2026-12-31`. The notes call these dates review points, not removals in this release, but removal ships in the first January 2027 stable release, without an SDK major version bump. Migrate the synchronous calls to their Async-suffixed replacements now; the migration paths are linked from each deprecation entry in the official notes.

## Upgrade step by step

1. Fix the `sessions_create` calls first (see above).
2. Upgrade the `openclaw` npm package to version 2026.12.24, or take the build from the GitHub release assets.
3. Start the Gateway and open one old chat: your history should be intact.
4. Ask the agent for a plugin and confirm the install card appears before anything installs.
5. If you run remote access setups, note that new setups use OpenClaw ID v2, set up while signed in through Tailscale or Cloudflare Access (PR 231390).

## Fixes worth knowing

- On Windows, the next Claude Code call no longer pauses for eight seconds (PR 235127).
- ACP detects Antigravity installed after the Gateway started (PR 234719).
- Codex loads `AGENTS.md` even without file tools (PR 216903).
- Scheduled jobs no longer report a denied command as successful after a model retry or fallback (PR 232833).
- `openclaw resume` opens an exact session key even when the conversation is older than seven days (PR 207149).
- Backup verification rejects archives that list no assets, and Git backup checks and restores reject blank references.

## Gotchas

- The `cwd` rejection is the only change that breaks running automation on upgrade day. Handle it first.
- There is no new model in 2026.12.24 and no new benchmark score. Judge the release on safety and control.
- The 51 deprecations are not removed in this release, but the first January 2027 stable removes them without an SDK major.

## Who it is for

- Anyone running OpenClaw in production who has been putting off upgrades for fear of losing chats.
- Coordinators running multi-agent workers, who must do the projectId swap.
- Plugin authors with synchronous SDK calls still in their code.

## Links

- Release notes: https://github.com/openclaw/openclaw/releases/tag/v2026.12.24
- Repository: https://github.com/openclaw/openclaw
