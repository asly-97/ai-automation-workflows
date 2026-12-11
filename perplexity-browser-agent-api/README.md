# Perplexity Browser in the Agent API: a practical starter guide

Perplexity added a browser tool to its Agent API on December 10, 2026: a Chromium browser that runs in the agent sandbox so agents can click, type, fill forms, and read what changes, instead of stopping at search and fetch. This guide walks through what it does, how to try it safely, and where the limits are. All product claims below are as Perplexity reports them in its launch post.

- Episode: EP98 on Agentic Pod: https://youtu.be/ymiQ6xoLqtA

## What the browser does

- Runs Chromium inside the agent sandbox. With Code Mode, the model writes a short script to open a page, interact with it, and read the results.
- Reads pages text first, as a structured accessibility tree. A script can find a form, click Submit, and read only what changed. Re-reads return only changes.
- If a click fails, the browser reports why, so the script can respond without another model call.
- Screenshots are available on demand, plus clicking at screenshot coordinates.
- Exposes 23 functions: read tree, run JavaScript, page info, navigate, scroll, wait for an element, create, list, switch and close tabs, act inside an iframe, click by reference, fill inputs, type and paste text, press keys, select dropdown options, download and upload files, and send raw Chrome DevTools Protocol commands.

## A real run, as Perplexity reports it

- Task: list the top 20 trending repositories on GitHub, with name, language, total stars, stars today, and from each repo page the license and latest release, saved as a CSV.
- Result: 16 steps, 106 browser actions, 341 seconds, $0.14 cost.
- The agent tested its extraction code on one page, then looped the same code over all 20 pages: 40 browser actions in 35 seconds, with no model call between pages. It returned a license for all 20 repositories and a latest release for 19.

## Step by step: your first browser task

1. Get a Perplexity API key and store it as `PERPLEXITY_API_KEY`.
2. Send a request to the Agent API endpoint:

```bash
curl https://api.perplexity.ai/v1/agent \
  -H "Authorization: Bearer $PERPLEXITY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "effort": "high",
    "input": "Get prices of Travel books on books.toscrape.com."
  }'
```

3. Start with the high effort level. Perplexity says the latest high, xhigh, and ultra effort levels include the browser by default, with no extra configuration.
4. Use the launch post example task first (Travel book prices on books.toscrape.com, a safe test site) and watch the run before you point it at real work.
5. For a custom request, list `browser` in tools with `allowed_callers: ["programmatic"]`, next to `programmatic_tool_calling`, and set `max_steps`. Perplexity warns that a request that names a model gets one step by default.
6. Watch the agent live: request a live view for the run. It returns a short lived link scoped to that one run, which you can put in an iframe to stream the browser in real time. The viewing page needs no API key.

## Benchmarks, as Perplexity reports them

- BU Bench V2.1, 200 tasks on live websites. Each model ran the same tasks with its provider browser tools and with the Perplexity browser, on the same Chromium build and sandbox, scored by the same model judge.
- GPT model: 75.1% at $0.60 per task with Perplexity, versus 66.5% at $0.49 with the vendor harness.
- Claude model: 67.1% at $1.23, versus 54.3% at $0.86.
- Gemini model: 73.5% at $3.05, versus 49.5% at $2.60.
- Perplexity states its harness scored higher on every model and cost more per task on all three.
- DeepSearchQA, 500 questions at high effort: 84.2% without the browser at $0.084 per question, 86.0% with it at $0.097. The agent opened the browser on 53 of the 500 questions.

## Gotchas and limits

- These are Perplexity's own benchmarks, with the same model judging both runs. Treat the gaps as reported, not settled.
- Higher scores came with a higher cost per task on every model tested.
- The deep research gain was small: the browser helps most where an answer sits behind a click, a form, a dropdown, or a collapsed section, not on plain search questions.
- An agent that can click and submit can also click and submit the wrong thing. Start on a test site, watch runs live, and keep early tasks read only where you can.
- Do not forget `max_steps` on custom requests that name a model: the default is one step.

## Who it is for

Developers building research or task agents on the Perplexity Agent API whose work breaks at pages that need interaction first: price configurators, form gated records, collapsed detail sections, and multi page extraction jobs like the GitHub trending example.

## Sources

- Perplexity, December 10, 2026, "Introducing the browser in the Agent API": https://www.perplexity.ai/hub/blog/introducing-the-browser-in-the-agent-api
