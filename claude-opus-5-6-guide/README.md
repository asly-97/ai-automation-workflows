# Claude Opus 5.6 and Sonnet 5.6: What Shipped, the Numbers, and the New Refusals

Episode: [Agentic Pod EP120 on YouTube](https://youtu.be/cehtzp4JAts)

On December 21, 2026, Anthropic launched Claude Opus 5.6 and Claude Sonnet 5.6 at the exact same prices as the models they replace. All scores and figures below are Anthropic reported, at highest effort settings unless noted.

## What shipped

- **Opus 5.6**: built for long agentic coding runs and knowledge work that takes hours, not minutes. $4 per million input tokens, $20 per million output tokens.
- **Sonnet 5.6**: the well scoped workhorse for coding, agents, and high volume work. $2 in, $10 out. Free users get Sonnet 5.6 by default, no settings change and no upgrade needed.
- **Claude 3D Builds**: a new artifact type. Describe an object, refine it in chat, then export it, even for 3D printing.
- **Claude Duet**: both models roll into Anthropic's proactive everyday agent.

## The numbers Anthropic reports

- FrontierCode 2.0: Opus 5.6 scores 57.6 percent, Sonnet 5.6 scores 52.1 percent, GPT-6.3 Astra sits at 44.1 percent.
- Terminal-Bench 4.1: Opus 73, Sonnet 67.9.
- A 540 page audit: Sonnet 5.6 found 94 percent of planted errors. Sonnet 5.5 found only 65 percent.
- A slide deck with 1,048 red pen edits: Sonnet 5.6 got every single edit right. Sonnet 5.5 missed 44 of them.
- AutomationBench: Gemini 4 Neon scored 71, Opus 5.6 scored 63. Anthropic printed the loss.
- Vision: a jigsaw puzzle solved by computer use alone, no guide image, five runs all finished in thirteen to seventeen minutes each. Opus 5.5 finished none of them.
- A circuit board that is also a motor: Opus 5.6 passed every check in 3 of 5 attempts. Opus 5.5 never passed them all.

## How to try it step by step

1. Open Claude on a free account. Sonnet 5.6 is already your default model.
2. Update Claude Code. The 5.6 models become the defaults there. Enterprise teams: check with your admin first, some stay on Opus 5.5 until it is enabled.
3. Set your effort level on purpose. Low effort Sonnet still beats Sonnet 5.5, reported, and costs less per task. Save Xhigh for the hardest Opus jobs only.
4. Hand it one real job (below) and judge the output yourself.

## A workflow to hand it

A merge ready audit of a whole repository:

```
Audit this whole repository as if you were approving it for merge.
For each issue: give the file, the line, and why it breaks.
Then give the smallest fix for each issue.
Then apply the fixes and run the tests.
Show the final diff at the end.
```

That is the workflow these scores point at: long, careful, and checked at the end.

## The new refusals

Anthropic added classifiers that reroute requests on Opus 5.6:

- Biology requests go to Opus 5.
- Cryptography and quantum algorithms go to 5.5 models.
- A first of its kind classifier blocks LLM pretraining research on Opus 5.6: tokenizers, architectures, optimizers, scaling laws. Those requests get rerouted to Opus 5.5. Anthropic estimates under 0.1 percent of sessions and says general coding is not the target.
- Why: Anthropic says unguarded Opus 5.6 crossed its CB-2 threshold, about weapons expertise, so the safeguards shipped with the model.

Two more catches:

- Thinking is always on, on the Claude Platform. Turning it off now returns an error.
- Self serve API use keeps data 30 days, then it is deleted, Anthropic says.

## FAQ

**Did prices change?**
No. Opus 5.6 is $4 in and $20 out per million tokens, Sonnet 5.6 is $2 in and $10 out, the same as the models they replace.

**I am on a free account. What do I get?**
Sonnet 5.6 by default, with no settings change and no upgrade needed.

**Which model should I pick?**
Opus 5.6 for long agentic coding runs and hours long knowledge work. Sonnet 5.6 for well scoped coding, agents, and high volume work.

**My research request got rerouted. What happened?**
On Opus 5.6, classifiers reroute biology to Opus 5, cryptography and quantum algorithms to 5.5 models, and LLM pretraining research to Opus 5.5. Anthropic estimates this touches under 0.1 percent of sessions.

## Links

- Source: Anthropic, Introducing Claude Opus 5.6 and Claude Sonnet 5.6: https://anthropic.com/claude-opus-5-6-and-sonnet-5-6
