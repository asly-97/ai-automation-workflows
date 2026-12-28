# Hermes Agent Guide

Episode: [Agentic Pod EP133 on YouTube](https://youtu.be/n5EnH8K5q1I)

Source: https://github.com/nousresearch/hermes-agent/releases (Hermes Agent v1.1.2 release notes, Nous Research, release date December 27, 2026)

## What shipped in v1.1.2

- A patch release rolling up the work since v1.1.1: 343 merged PRs, 1,128 non-merge commits, 2,583 changed files (+144,361 / -38,416), and 169 closed issues, measured at commit d8778557d325.
- Shipped to every channel: desktop apps (macOS .dmg/.zip, Windows installers, Linux AppImages), the Microsoft Store app, the CLI, Docker and Hermes Cloud.

## The repeat-task offer

- After a task that makes sense to repeat, Hermes can show one card offering to run it on a schedule.
- Nothing is saved unless you allow it, a chat gets at most one offer, and typing your next message dismisses the card.
- This is a trial: only new installs that share usage metrics take part, and half of them see the offer. Existing installs and messaging apps do not.

## Also in the window

- Version history for files in Desktop, with preview, compare and restore.
- Show in Explorer on files the agent displays.
- Group chats across machines with no setup.
- Saved SSH machines on Windows hosts.
- A review dialog for pending memory changes.
- The change drawn on approval cards for guarded file writes (diffs on approval cards).
- Wrapped long lines in text and Markdown previews.
- A finished badge that shows sooner for bots on other machines.
- An opt-in fallback when a Nous plan limit is hit.
- Speed improvements for long chats, chat switching and busy gateways, plus a large batch of new plugin-catalog entries.

## Fine print

- Full curated release notes for this window ship with v1.2.0, covering everything since v1.1.0, including highlights and contributor credits.
- Known issue #177635: in the browser version, a chat from another machine opened in its own window also connects back to the Hermes that served it. The chat works. Fixed for the next release.
- The release notes publish no numeric latency or task-success benchmarks.

## Updating

```bash
# CLI
hermes update
# or re-run the installer
```

- Docker / Hermes Cloud: pull `nousresearch/hermes-agent:stable` (or `:latest`) and recreate the container.
- Desktop: use the in-app updater or download a fresh build. Microsoft Store installs update through the Store.

## Links

- Releases: https://github.com/nousresearch/hermes-agent/releases
- Full changelog: v1.1.1...v1.1.2 (linked from the release notes)
