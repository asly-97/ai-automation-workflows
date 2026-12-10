# Proton Lumo Code: a practical starter guide

Proton launched Lumo Code on December 10, 2026: an open source AI coding agent that works on your projects from the terminal, plus the Lumo API for your own apps. This guide walks through what it does, how to try it safely, and where the limits are. All product claims below are as Proton reports them in its launch post.

- Episode: EP96 on Agentic Pod: https://youtu.be/8e-a42nZ71U

## What Lumo Code does

- Runs on macOS, Windows and Linux, inside one project folder. It can only read and write inside the folder you started it in.
- Reads code, edits files, runs commands and tests, and shows its work as it goes.
- Typical jobs Proton names: trace a regression, update a dependency and fix what breaks, or implement a feature.
- Review is built in: press Ctrl+R for file by file diffs (unified or side by side), comment on single lines, and send the agent back for another revision.
- Every session keeps a signed activity record. Run `lumo verify` to check the record has not been altered.
- Works as the coding agent in Zed and other editors that support the Agent Client Protocol, and in scripts and CI with plain or JSON output.

## Privacy, as Proton describes it

- Proton is Swiss based and runs Lumo on infrastructure in Switzerland and the EU. Requests are never used to train models.
- With Lumo models, requests are encrypted on your computer for Proton's European inference servers, the servers keep no logs, and sessions saved to your Lumo account use zero access encryption.
- Optional privacy mode replaces email addresses, phone numbers, card numbers, API keys and terms you specify with placeholders before a request leaves your computer, then restores them in the reply.
- Important limit: if you connect a model from another provider, that provider's own data policies govern what you send it. Privacy mode still limits what leaves your machine.

## Pick your model

- Default: Lumo 2.0 Max, from Proton.
- Or connect models from Anthropic or OpenAI with your own API key.
- Or run local models through Ollama or LM Studio.
- Lumo Code adapts prompts and tool calls to different model families, per Proton.

## Step by step: your first session

1. Install Lumo Code using the install command for your operating system, linked from Proton's launch post and its installation guide.
2. Sort your API key. Lumo Code requires one: bring your own from a supported provider, or use a Lumo API key (included with Lumo Ultra, which lists at $39.99 a month with $50 in monthly API credits).
3. Open a terminal in your project folder and start Lumo Code there.
4. Add project rules in `AGENTS.md` (or keep your existing `CLAUDE.md`). Lumo Code reads those files, keeps project notes, and loads Skills when a task needs them. Run `lumo insights` to review recent sessions and save lessons.
5. Start in Plan mode (read only) and give it this first task, word for word:

```text
Find why this test started failing this week.
Show me the cause first. Do not edit anything yet.
```

6. Approve one small fix, then press Ctrl+R and read the whole diff before you run the tests.
7. Set permission rules and hooks for repeat work: for example, a hook that runs your formatter after an edit, and a rule that blocks pushing code.

## Connect your tools with MCP

Lumo Code can connect MCP servers for the tools around your code. Proton lists Slack, Atlassian (Jira), GitHub, Sentry and Proton Mail, or you can add your own. Review and trust any executable configuration a project provides before it runs.

## Hunting: watching for problems

- Hunting watches connected error trackers, dashboards, logs, failed CI runs and tickets, groups reports of the same problem, and alerts you on Slack, by email or on your desktop, based on the sources and severity thresholds you choose.
- If you turn on fixes, it prepares a patch in a separate checkout, runs your tests, and opens a draft merge request on GitLab. It never merges changes itself.
- It can also draft support replies from your code and documentation, and group feature requests and feedback into themes with evidence (Discover).

## The Lumo API

- OpenAI compatible chat completions endpoint with streaming, multi turn conversations, vision and tool calling.
- To switch an existing compatible client, update the base URL, API key and model name.
- API access is included with Lumo Ultra and Proton Visionary personal plans, and Lumo Professional and Proton Workspace Premium business plans. Additional credits start at $20.
- Rates as Proton lists them, per 1 million tokens: Lumo Lite $0.25 input, $0.03 cached input, $1 output. Lumo Max $1.50 input, $0.30 cached input, $5 output.

## Gotchas and limits

- Launch day product: no independent tests or benchmarks exist yet. Treat performance claims as Proton's own.
- The strong privacy story applies to Lumo models on Proton infrastructure. Outside models follow their own policies.
- Lumo Code is free and open source to install, but every request spends API credits or another provider's tokens.
- Hunting never merges, but it can open draft merge requests, so set severity thresholds and sources carefully.
- Keep the human review step: read diffs with Ctrl+R and run `lumo verify` on sessions that matter.

## Who it is for

Developers and teams with private or proprietary code who want a coding agent they can inspect, run with a choice of models (including local ones), and keep under European privacy rules, and builders who want an OpenAI compatible private AI endpoint for their own apps.

## Sources

- Proton, December 10, 2026, "Lumo Code and API: Private AI for coding and building": https://proton.me/blog/lumo-code-api
