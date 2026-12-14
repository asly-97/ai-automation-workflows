# Claude Code in VS Code reads your terminal: ask why your build failed, no paste needed

On December 13, 2026, Anthropic announced that the Claude Code extension in VS Code can look up recent commands you ran in the integrated terminal, along with their output, and which files you have open in tabs. Ask "why did my build fail?" in the chat panel and Claude fetches the error itself. This guide covers exactly what Claude can see, how to try it step by step, the permission rule to set first, and the limits Anthropic states in its own docs.

- Episode: EP104 on Agentic Pod: https://youtu.be/st5TbpDPQKY

## What changed on December 13

- Anthropic's changelog entry, "Ask about your VS Code terminal" (December 13, 2026), says you can now ask Claude why a build failed in VS Code without copying the terminal output into your prompt.
- In the VS Code extension chat panel, Claude can look up recent commands from the integrated terminal and their output, and ask about the files open in your tabs.
- Permission mode decides whether Claude asks first: in Auto (the default), Plan, or Bypass permissions mode it might not ask before a lookup; in Manual or Accept edits mode it asks first.
- The feature is not available in some setups, including third party providers or with telemetry turned off.

## What Claude can actually see

The VS Code guide names two tools:

| Tool | What Claude receives |
| --- | --- |
| `mcp__claude-vscode__getTerminalCommands` | Recent commands started in a workspace folder, in terminals that are still open, with their exit codes and the end of their output |
| `mcp__claude-vscode__getOpenEditors` | The paths of the workspace files in your editor tabs, the line numbers in view, and which files have unsaved changes |

The terminal lookup requires extension version 2.1.339 or later. Your active file and any selected text reach Claude separately; the Attach Open File and Attach Selection settings control that channel.

## Step by step: try it today

1. Update the Claude Code extension in VS Code to version 2.1.339 or later, and sign in with a paid Claude plan (Pro, Max, Ultra, Team, or Enterprise) or a Claude Console account.
2. Run your build or tests in VS Code's integrated terminal, inside your workspace folder, and leave that terminal open.
3. Open the Claude Code chat panel and ask in plain words: "Why did my build fail?" or "What does the last test failure mean?" Do not paste anything.
4. If the "Allow reading this terminal text?" prompt appears, check the text it shows: that is exactly what Claude would receive. Approve only if it is safe to share.
5. Read Claude's answer against the open tab it points at, including the line numbers in view and any unsaved changes it flags.

## Set the permission rule first

Terminal output can include secrets or the contents of files you keep from Claude. The extension masks likely secrets in the output it looks up, but Anthropic warns it can miss some, and `Read` rules, hooks on the `Read` tool, and the sandbox do not filter terminal text.

To make Claude ask before every lookup in any mode, add an `ask` rule. Type `/` in the prompt box and select Permissions, or edit `~/.claude/settings.json`:

```json
{
  "permissions": {
    "ask": [
      "mcp__claude-vscode__getTerminalCommands",
      "mcp__claude-vscode__getOpenEditors"
    ]
  }
}
```

To turn a lookup off completely, put the same tool name under `deny` instead of `ask`. Rules are read from the same places as the Claude Code CLI: your user, project, and local settings files, plus your organization's managed settings, so a team admin can set the rule once for everyone.

## Gotchas and limits

- Auto is the default mode, and in Auto, Plan, or Bypass permissions mode Claude might not ask before reading your terminal or tabs. If you have a `Read` deny rule, it asks before reading your terminal.
- Masking is best effort. Treat anything printed in your terminal (keys, tokens, environment dumps, file contents) as potentially visible to the model unless an ask or deny rule says otherwise.
- Only commands started in a workspace folder, in terminals that are still open, are available. Close the terminal and there is nothing to look up.
- Not available with third party providers or when telemetry is turned off.
- The tabs lookup covers workspace files in editor tabs: paths, visible line numbers, and unsaved flags. It is not a read of your whole disk.

## Who it is for

Developers who use Claude Code inside VS Code and lose time copying build and test failures into chat. The win is real, one question instead of a paste, but set the ask rule first so convenience never outruns control.

## Sources

- Anthropic, Ask about your VS Code terminal, December 13, 2026: https://claude.com/changelog/vs-code-reads-terminal-and-tabs
- Claude Code docs, Use the VS Code extension: https://code.claude.com/docs/en/vs-code-guide
