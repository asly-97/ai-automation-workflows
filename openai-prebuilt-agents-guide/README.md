# OpenAI Ships Its Own Reviewers: 3 Prebuilt Agents in the API

Episode: [Agentic Pod EP125 on YouTube](https://youtu.be/130PXaY4b7k)

On December 23, 2026, OpenAI added three prebuilt agents to the Agents API beta: `openai-code-review-v1` for pull request review, `openai-ci-v1` for GitHub Actions CI diagnosis, and `openai-security-v1` for security regression review. Each ships with a model, written instructions, and read-only GitHub tools. OpenAI says they draw on many of the prompts, skills, and configurations its own engineers use internally.

## What each agent does

**Code review (`openai-code-review-v1`)**
Compares the head commit with the merge base, the common ancestor of the two branches. It traces the same input through both versions to see what could break, looks for a caller that could trigger each potential regression, checks for a test or guard that rules it out, ranks findings by impact, and cites the relevant code. It checks the base tip, head, and file count against GitHub before and after the review; if they change, it stops.

**CI diagnosis (`openai-ci-v1`)**
Give it a repository and the ID of a completed GitHub Actions run. For each failed or timed-out job it fetches the logs, finds the first relevant error, and checks whether it occurred in earlier runs under similar conditions. It separates the likely cause from later errors and suggests what to check next. A skipped test or a cache hit does not count as a pass, and one successful retry alone cannot establish that a test is flaky.

**Security review (`openai-security-v1`)**
Works from a diff you supply, plus the merge-base and head commits and the paths it may read. Its GitHub file reader can inspect source at the merge-base and head commits but cannot fetch the pull request diff itself. A report with no findings covers only the changes and paths the agent actually inspected.

## Setup

1. Create a fine-grained GitHub token for the repositories you need, read only:
   - Code review: Contents + Pull requests
   - CI diagnosis: Contents + Actions
   - Security review: Contents only
2. Store the token in an Agents API vault credential for the read-only GitHub MCP server (`https://api.githubcopilot.com/mcp/readonly`). Keep the token out of prompts and source code.
3. Create a session with the agent ID and your vault ID. All three run without a sandbox by default (`environment: {"type": "none"}`).

Code review session (Python):

```python
from openai import OpenAI

client = OpenAI()

session = client.beta.agents.sessions.create(
    agent_id="openai-code-review-v1",
    environment={"type": "none"},
    vault_ids=["vault_123"],
    input=(
        "Review https://github.com/OWNER/REPO/pull/123.\n"
        "merge_base=MERGE_BASE_SHA, base_tip=BASE_TIP_SHA,\n"
        "head=HEAD_SHA, changed_files=1"
    ),
)
print(session.id)
```

Use full SHAs. `base_tip` is the tip of the target branch, `head` is the commit under review, `merge_base` comes from GitHub's compare endpoint, and `changed_files` is the total number of files in the PR. For CI, the input is the `OWNER/REPO` name and the run ID from the `/actions/runs/` URL. Poll `GET /v1/agents/sessions/{session_id}/turns` until the turn completes, then list the session items and read the Markdown report.

## Customization rules

- You can override any default for a single session: model, reasoning effort, instructions, tools, output format, subagent settings. The published agent stays unchanged.
- Setting `agent.instructions` replaces the prebuilt instructions completely. Setting `agent.tools` replaces the entire tool list, including the GitHub tools. Fetch the originals first and edit from there.
- Subagents are off by default. Set `agent.multi_agent.enabled` to `true` and `agent.multi_agent.max_concurrent_subagents` to `2`, and ask one subagent to check callers and the other to check tests.
- For an independent second review, start a separate session with the same PR details and include the first report as a draft, asking the reviewer to verify each finding against the pinned source.

## Limits

- All three agents are read only: they cannot merge, approve, patch, post comments, retry jobs, or change code.
- OpenAI has published no accuracy figures, false positive rates, or comparisons with human review for these agents. Judge them on your own repositories first.
- OpenAI has published no separate per agent price; reporting on the launch says the Agents API beta has no separate fee, so you pay the chosen model's standard API rates.

## FAQ

**Are the prebuilt agents free?**
OpenAI has published no separate price for them. Per launch reporting, there is no separate Agents API fee in the public beta; you pay standard model rates for the tokens used.

**Can the code review agent merge my pull request?**
No. All three agents are read only. They inspect and report; humans merge.

**What happens if the pull request changes during a review?**
The code review agent checks the base tip, head, and file count before and after the review. If they change, it stops; refresh the PR details and merge base and start a new session.

**Which agent should I try first?**
CI diagnosis: read only, and a bad report costs minutes, not a bad merge. Then add code review as a second opinion.

## Links

- OpenAI, Code review agent: https://developers.openai.com/api/docs/guides/agents-api/prebuilt-agents/code-review
- OpenAI, CI diagnosis agent: https://developers.openai.com/api/docs/guides/agents-api/prebuilt-agents/ci-diagnosis
