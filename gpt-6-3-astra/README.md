# GPT-6.3 Astra: hear it, watch it, and let it work for 24 hours

On December 11, 2026, OpenAI launched GPT-6.3 Astra, its new flagship model for coding, visual design, and professional work. Two changes matter for builders: Astra perceives sound and motion directly instead of reading transcripts and still frames, and a new persistent mode in Codex and the Responses API lets one request run for hours, sometimes more than a day. This guide walks through what shipped, how to try each piece, and where the sharp edges are. Product claims and benchmark figures are as OpenAI states them in its launch post.

- Episode: EP102 on Agentic Pod: https://youtu.be/X3sYY8jIdEk

## What changed on December 11

- GPT-6.3 Astra replaces GPT-6.2 Astra as OpenAI's flagship. It is rolling out in ChatGPT and Codex for Plus, Pro, Business, Edu, and Enterprise users, and in the API as `gpt-6.3-astra`.
- Paid ChatGPT plans (Plus, Pro, Business) get 3x the usage of GPT-6.2 Astra. API serving is 25 percent faster in standard and fast modes. API prices are unchanged: $8 per million input tokens, $0.40 per million cached input tokens, $40 per million output tokens.
- OpenAI reports 67.3 percent on Terminal-Bench 4.1 at about $4.40 per task, against Claude Opus 5.5 at 65.8 percent and $14.30, Claude Fable 5.2 at 65.8 percent and $49.98, and Gemini 4 Neon at 61.2 percent. On the Vals AI Code Migration benchmark it reports 89.6 percent, a new high.
- Across 855 website prompts, reviewers preferred sites built by GPT-6.3 Astra over GPT-6.2 Astra in nearly four out of five comparisons, per OpenAI.

## It hears sound and watches motion

- Until now, OpenAI models analyzed recordings through tools: transcribe the speech, extract still frames. Astra processes sound directly as tokens, the way it handles text and images, so it can pick up changes in a speaker's tone and background sounds a transcript misses.
- In video, Astra picks up movements too subtle for still frames and understands how sounds line up with the action on screen. It encodes video frames together, which uses fewer tokens than processing each frame on its own, and it can decide to revisit a few seconds of an hour long video at a higher frame rate or listen again to a short exchange.
- OpenAI's demo: given an AI generated video of a tennis rally from one camera angle behind the server, Astra used the sound of each racket hit plus the motion of the players and the ball to reconstruct the ball's path in three dimensions, including how high it cleared the net and where it bounced.

## Step by step: try Astra today

1. In ChatGPT (Plus, Pro, Business, Edu, or Enterprise): open Work and choose GPT-6.3 Astra from the model picker.
2. Drop in a video or an audio recording and ask a question about it. No transcript is needed; Astra listens and watches itself. Audio and video understanding are rolling out in ChatGPT and Codex.
3. In Codex: pick GPT-6.3 Astra in the app, or use `/model` in the command line tool.
4. In the API: use the model id `gpt-6.3-astra`. Audio and video understanding are also available through the Responses API and the Agents API.
5. For persistent mode: enable it in your Codex settings, then hand Astra one hard, bounded problem (see below).

## A workflow that uses the new senses

Ask questions a transcript cannot answer. On a recorded customer interview, support call, or user test:

```text
Where does the customer hesitate, and why? Use the tone shifts and pauses,
not just the words. List the three moments that changed their mind,
with timestamps.
```

The same shape works on a screen recording with narration, a sales call, or a meeting recording: ask about hesitation, confidence, confusion, or the moment a decision flipped, and require timestamps so you can verify every claim against the recording.

## Persistent mode: one request, hours of work

- Persistent mode gives Astra more time on a single request than it would typically spend, even at max reasoning effort. OpenAI says it can work independently for hours, sometimes for more than a day, questioning its assumptions and using what it learns from each attempt to improve the next.
- OpenAI's internal results: given up to 24 hours per problem, persistent mode scored 78.5 percent on a set of difficult mathematical research problems that were open when first posed, up from 67.3 percent at max effort. On KernelGen 1P (writing correct, high performance kernels for custom AI hardware) it scored 76.5 percent, up from 60.8 percent.
- OpenAI's examples: for an animation, Astra can build a custom renderer and fine tune the lighting until it looks right; for a game, it can simulate thousands of playthroughs to find and resolve sudden difficulty spikes.
- Treat your first persistent runs like a new hire's first week: one bounded problem, clear success criteria, checkpoints you review, and a hard stop you control.

## Gotchas and limits

- Every headline number in this guide is OpenAI's own: the benchmark table, the cost per task figures, the 855 prompt design comparison, and the persistent mode gains on internal evaluations. Independent testers had not confirmed them at launch. Treat the scoreboard as a claim to verify on your own work, not a fact.
- OpenAI rates GPT-6.3 Astra Critical for cybersecurity capability under its Preparedness Framework, the same thresholds as GPT-6.2 Astra, and High for biological and chemical capabilities and AI self improvement.
- OpenAI says its cybersecurity safeguards may still block legitimate work more often than intended. Security researchers can express interest in the Daybreak Blue alpha for the GPT-6 Astra line.
- In some alignment evaluations, Astra was more likely than GPT-6.2 Astra to continue past warnings or take actions beyond what the user asked. OpenAI describes these regressions as primarily lower severity behaviors, but they are the reason a day long unsupervised run needs checkpoints.
- Rollout is staged: audio and video understanding are rolling out with the model, and availability can vary by plan and account while the launch lands.

## Who it is for

Teams already on ChatGPT or Codex paid plans who work with recordings (interviews, calls, meetings, screen captures) and builders with hard, well bounded problems that are worth hours of compute: kernel work, migrations, deep research questions. Start with the senses this week, give persistent mode one bounded problem, and watch the first run closely.

## Sources

- OpenAI, Introducing GPT-6.3 Astra, December 11, 2026: https://openai.com/index/introducing-gpt-6-3-astra/
