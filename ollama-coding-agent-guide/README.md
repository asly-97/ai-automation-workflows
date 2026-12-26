# Ollama Coding Agent Guide: One Flag, Three Guardrails

Episode: [Agentic Pod EP129 on YouTube](https://youtu.be/bUM6LKgj-XQ)

Ollama 0.40.26 shipped on December 24, 2026, and pull request 20443, merged December 22, 2026, added a native agent runtime inside ollama run behind an experimental flag. Run ollama run -x in a project folder, pick a local or cloud model with tool support, and that model can read your files, edit them, write new ones, and run shell commands. Plain ollama run is unchanged.

## What shipped

- Ollama 0.40.26 (December 24, 2026): more reliable tool calling for Muse Glimmer 1.0 and 1.5, faster Claude Code responses on the MLX runner.
- Pull request 20443 (merged December 22, 2026): a native agent runtime inside ollama run, hidden behind the experimental -x flag.
- Tools: read, edit, write, shell (bash, or PowerShell on Windows), plus web search and web fetch when signed in, and skill tools.
- AGENTS.md works as standing instructions. Skills load from .ollama skills folders. The new terminal UI streams Markdown and tool output. Switch models mid conversation with /model.

## The three guardrails: Ask, Auto, Full

- Ask: you approve each action yourself.
- Auto: a reviewer model approves or denies actions. Interactive sessions start in Auto.
- Full (the yolo flag): everything runs unasked. Only use it in a trusted, disposable environment.
- Headless is stricter: tools stay off by default and you must pick a permission mode to enable them.

## The 128K reviewer catch, step by step

- A local Auto reviewer only exists when the model has at least 131,072 tokens of context (LocalReviewerMinContext = 128 x 1024 in the source).
- Ollama's context defaults: 4K below 24 GiB of VRAM, 32K at 24 to 48 GiB, 256K only at 48 GiB and above. Most consumer machines never reach 128K by default, so Auto quietly becomes Ask.
- The default cloud reviewer is deepseek-v4.1-flash:cloud. A cloud reviewer sees your tool arguments, and the reviewer request is trimmed to 2,000 characters.
- An experimental auto verify flag checks work after five or more tool calls.

## How to try it safely

1. Update to Ollama 0.40.26 or later.
2. Work in a git tracked project so every edit is reversible.
3. To get a real local Auto reviewer, start the server with OLLAMA_CONTEXT_LENGTH=131072 and accept the memory cost of 128K context.
4. Check the CONTEXT column of `ollama ps` and confirm what you actually got before you run.
5. Run `ollama run -x` in the project folder, pick a model with tool support, and stay in Ask mode while you learn its habits. You can pick a reviewer with /reviewer.

## What is not proven

- No user documentation for the agent yet.
- No published evaluation of task success, no latency figures, no cost per task numbers, and no comparison against established coding agents.
- Anyone quoting success rates for this feature today is guessing.

## FAQ

**How do I turn on the Ollama coding agent?**
Run `ollama run -x` in a project folder with Ollama 0.40.26 or later, and pick a local or cloud model with tool support.

**Why does Auto mode keep asking me?**
Your local model is probably below the 131,072 token context minimum for a local reviewer, so Ollama falls back to Ask. Raise OLLAMA_CONTEXT_LENGTH to 131072 or accept Ask on purpose.

**Is Full mode safe?**
Full mode runs every action unasked, including shell commands. Keep it for trusted, disposable environments only.

**Does plain ollama run change?**
No. Without the -x flag, ollama run behaves exactly as before.

## Links

- Ollama v0.40.26 release notes: https://github.com/ollama/ollama/releases/tag/v0.40.26
- Pull request 20443: https://github.com/ollama/ollama/pull/20443
