# Sakana Code: The Open Source Coding Agent With a Routing Model, Step by Step

On December 15, 2026, Sakana AI introduced Sakana Code, an open source coding agent, alongside Fugu Max v2, an orchestration model that splits a job into steps and picks an expert model for each step. This guide walks through what it does, how to install it, the permission modes, a safe starter prompt, and the limits to know before your first session.

## What Sakana Code does

- Coding agent used daily inside Sakana AI for coding, document drafting, and research, now released to the public.
- The core engine and CLI are open source on GitHub under the Apache 2.0 license.
- Turns documents, datasets, and spreadsheets into reports with cited sources, in-depth analysis, and clear charts, saved to a folder you choose.
- Runs locally under your account, inside the project you open.
- Tuned for Fugu Max, Sakana AI's orchestration model, which routes each step of a task to a model from a pool of open, closed, and customized models.

## Fugu Max v2 pricing

- $1.00 per million input tokens.
- $4.50 per million output tokens.
- $0.10 per million cached input tokens.
- The app and CLI are free. You pay only for model usage through the Sakana API Platform.
- Launch credits: $10 per account for the first 5,000 accounts that sign in to the Sakana API Platform from Sakana Code, from December 15, 2026 until 23:59 JST on January 31, 2027. Credits expire one month after they are granted.

## Step by step

1. Install the CLI:

```bash
curl -fsSL https://dl.code.sakana.ai/cli/install.sh | sh
```

2. Sign in. Your API key is created automatically:

```bash
sakana login
```

On a machine without a browser, use `sakana login --manual` and paste a key instead.

3. Start a session in your project:

```bash
sakana
```

4. Pick the most restrictive permission mode that still lets the task finish (see below).
5. Hand it one small, undoable job first, and review every diff and command.

## Permission modes

- **Read Only**: the agent inspects files in the workspace and changes nothing.
- **Workspace Write** (the default): it can edit files in the project and run shell commands in a sandbox. File changes stay in the project.
- **Full Access**: unrestricted across the machine, including the network. The sandbox is removed.

## Starter prompt

```text
Read this repo. List the three riskiest files. Change nothing until I approve your plan.
```

Run it in Read Only mode. The last sentence is the point: keep an approval step inside every early prompt, and start with work you can undo.

## Gotchas

- Windows is not supported yet. The desktop app is macOS only (Apple Silicon and Intel), and the CLI is macOS and Linux.
- Files the agent reads, plus your messages and tool results, are sent to the Sakana AI model API, and requests may be processed by other model providers. Under the API terms, inputs and outputs may be used by default to train and improve models, and human reviewers may inspect them. You can opt out in your Sakana AI account settings under Settings, General, Data training.
- Do not give Sakana Code personal, health, or financial information. There is not yet a setting to exclude specific files from what gets sent.
- Fugu Ultra is not available in Sakana Code yet. Fugu Max is the default for everyday coding and reasoning, and Namazu is the alternative for Japanese-language and business tasks.
- Benchmark numbers in the launch post are Sakana AI's own runs. Verify them on your own repository before switching your daily workflow.

## Episode

Hear Liam and Stella break this down on Agentic Pod: https://youtu.be/xCxe2S6ja_w

## Sources

- Sakana AI announcement, December 15, 2026, Sakana Code and Fugu Max v2: Closing the Loop for Evolving Agents: https://sakana.ai/
- Sakana Code product page: https://sakana.ai/code/
