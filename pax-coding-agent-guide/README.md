# Pax 1.0 Coding Agent Guide

Episode: [Agentic Pod EP131 on YouTube](https://youtu.be/BYgVTz-MLRU)

Source: https://pydantic.dev/articles/pax-harness-1-0 (Pydantic launch post, published December 22, 2026; launch post on X December 26, 2026)

## What shipped

- Pax 1.0 (`pydantic-ai-pax`): an open source terminal coding agent built on Pydantic AI.
- Pydantic AI Harness 1.0 (`pydantic-ai-harness`): over 100 composable capabilities for building your own agents, under a semantic versioning guarantee from 1.0.
- Both are MIT licensed and need Python 3.11 or newer.

## Try Pax in one command

```bash
# Run without installing
uvx pydantic-ai-pax

# Or install it globally
uv tool install pydantic-ai-pax
```

Add Harness to your own Pydantic AI agents:

```bash
uv add pydantic-ai-harness
```

## The plugin model

- Everything in Pax is a plugin, including the default `Coder` coding agent.
- Each plugin is a type safe wrapper over one or more Capabilities, bundling tools, instructions, lifecycle hooks, slash commands, and status bar widgets.
- `/plugins` toggles plugins live. Disable `coder` and Pax becomes a toolless chat client.
- Ask Pax to write a new plugin for itself mid session, or use `/reload` to hot reload changes without leaving the conversation.
- Code Puppy 1.0 was rebuilt this way: 222,143 lines of runtime code deleted, rebuilt in 3,760 lines as a Pax distribution.

## Models and subscriptions

- Every model and provider Pydantic AI supports: OpenAI, Anthropic, Google Gemini, AWS Bedrock, Google Vertex, Azure, Groq, Mistral, xAI, OpenRouter, and more.
- No API key needed to start: `/login github-copilot`, `/login openai-codex`, or a Claude Code subscription via the Claude Agent SDK provider.
- Switch models mid conversation, pool multiple accounts for automatic rate limit rollover, or add any OpenAI or Anthropic compatible server with `/model add`.

## Remote sandboxes with /workspace

```text
/workspace modal
```

- Providers include Modal, E2B, Daytona, Boxd, OpenSandbox, Render, Sprites, and Kubernetes, plus local Smol and BoxLite micro VMs.
- The agent loop stays on your laptop. Every file edit, build, test run, and shell command executes in the sandbox over gRPC or WebSocket.
- Pax snapshots your branch and uncommitted working tree with a temporary git index, does a blobless clone in the sandbox, and uploads a compact git bundle of your delta. Your local checkout is untouched.
- On proxy enabled providers, your real GitHub token never enters the VM. The egress proxy injects auth headers outside the sandbox.

## Freehand mode

- Enable it with `/plugins enable freehand` or launch with `pax -x freehand`.
- A session starts with about 400 tokens in context: a short prompt, one `shell` tool, a per turn status meter, and an editable `transcript.json` the model manages itself.
- Purist mode holds off every other context shaping plugin. The post strongly recommends running purist mode inside a sandbox.

## Prism and Paxie

- Prism is an open source pull request autoreviewer built entirely from Harness capabilities: a finder agent hunts bugs, then an independent checker agent verifies every claim before anything posts to GitHub.
- Paxie, the author's always on swarm orchestrator (50 to 100 parallel agents, threads executing in disposable sandboxes), is a 0.x preview coming in January. It is not shipped yet.

## Gotchas

- No independent benchmarks of Pax against other coding agents were published in the launch post. Treat quality claims as unverified until you test on your own code.
- A shell tool with no guardrails is dangerous as a local default. Keep permission prompts on, and use sandboxes for Freehand purist mode.
- Harness 1.0 removed the 0.x deprecation shims. Expect breaking changes when upgrading from the beta.

## Links

- Launch post: https://pydantic.dev/articles/pax-harness-1-0
- Pax on PyPI: https://pypi.org/project/pydantic-ai-pax/
