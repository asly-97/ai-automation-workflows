# Gemini 4 Live: real-time voice agents and live translation, step by step

On December 2, 2026, Google announced **Gemini 4 Live** and **Gemini 4 Live Translate**, two real-time audio models from the Gemini Audio Team, in a post by Bo Li and Evan Crew on the Google blog. Gemini 4 Live holds spoken conversations, reasons, and calls tools. Live Translate turns live speech in one language into speech in another, across more than 70 languages. This guide shows what Google reports, where each model is available, and how to test both this week.

Watch the episode: https://youtu.be/H3CIF9W2Bn8

## What Google reports

All figures below are Google's own reported numbers from the December 2, 2026 announcement. They are the maker's measurements, not independent tests, so treat them as the case to check on your own tasks and your own network.

- **Time to first audio:** Gemini 4 Live starts answering in **0.39 seconds**, down from over one second on Gemini 3.8 Live. Google calls that over 3x faster.
- **Task completion:** at high thinking, Gemini 4 Live scores **79.6 percent on Tau Voice v2**, up from 65.1 percent for Gemini 3.8 Live in Google's table.
- **Translation start:** Live Translate cuts the initial wait from **over three seconds to under two seconds**, nearly in half.
- **Translation quality:** Google reports higher overall accuracy, including on pairs with different sentence structures like English and Hindi, tested across 1,500 speech segments spanning 12 language pairs from FLORAS, ACL 60/60, and MCIF.
- **Voices:** more than **2,000 preset voices** for developers in Google AI Studio and the Gemini Live API. Custom voice replication is available to Tier 3 projects, with verbal consent verification and safety guardrails.
- **Watermarking:** Google says every audio stream carries an imperceptible **SynthID** watermark, so AI-generated speech stays detectable.

## How it stays fast on hard tasks

1. **Adjustable thinking levels.** Developers can keep responses fast for simple turns and raise the thinking level for harder tasks.
2. **Instant acknowledgment.** When a request needs multi-step tool calls, the model acknowledges the user right away instead of leaving silence.
3. **Parallel work.** The tool calls continue in parallel while the conversation keeps moving.

## Proactive video

Gemini 4 Live can analyze a live camera or screen feed and speak up when the scene changes, without waiting for a fresh prompt. Google says it is available via a toggle in Google AI Studio and in preview in the Gemini Live API. Aira, whose app connects people who are blind or have low vision with trained visual interpreters, is testing a proactive video prototype that calls out new details as they enter the frame.

## Option 1: try it as a user (no code)

1. Open the **Gemini app** and start Gemini Live. Test it in a noisy room, not a quiet desk.
2. Open the **Google Translate app** on Android or iOS, pair any headphones, and run a live conversation in your hardest language pair.
3. In **Google Meet**, if your account is eligible, turn on speech translation in a multilingual call and watch the start delay.

## Option 2: build with the Live API

1. Open **Google AI Studio** and pick Gemini 4 Live in preview.
2. Browse the preset voice library and pick a voice, or pass a voice id directly in the API.
3. Set a thinking level per turn type: low for short FAQ turns, high for multi-tool workflows.
4. Log your own time to first audio per session. Compare it with the 0.39 second figure Google reports for its setup.
5. If you localize, run Live Translate on your worst language pair first, and compare start delay and accuracy with your current speech stack.

## Option 3: hands-free coding in Antigravity

Gemini 4 Live powers native voice mode in the Antigravity desktop app and CLI. Google says developers can brainstorm, kick off multi-file tasks, and debug hands free, hear progress while agents work in the background, and interrupt mid-task to steer. High-impact actions still require a click.

## Where each model is rolling out

- **Gemini 4 Live:** Gemini app (Gemini Live), Search Live (rolling out globally over the coming weeks), Antigravity, Google AI Studio and the Gemini Live API in preview. Enterprise access through Gemini for business is listed as coming soon.
- **Gemini 4 Live Translate:** Google Translate app worldwide on Android and iOS, Google Meet speech translation for eligible Google AI subscribers, Google AI Studio and the Live API. Enterprise Meet translation for eligible Workspace subscribers is coming soon.
- **Intelligent eyewear:** both models power Google's new eyewear with Gemini built in, on shelves December 10, 2026. Live Translate on eyewear launches initially in the United States and Korea.

## Catches to check before you ship

- **Your network is not Google's lab.** Measure latency on your users' devices and regions before promising a response time.
- **Rollout is uneven.** A feature can be live in the Gemini app and still rolling out in Search or your Workspace edition.
- **Proactive video needs an interrupt budget.** Test how often it speaks up unprompted on your feeds. Too eager is as bad as too silent.
- **Voice cloning has a gate.** Custom voice replication needs Tier 3 access and verbal consent verification. Plan the consent flow before the demo, not after.

## Sources

- Google announcement, December 2, 2026: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/
- Google Workspace Updates, December 3, 2026: http://workspaceupdates.googleblog.com/2026/12/faster-more-accurate-real-time-speech-translation-in-Google-Meet-with-Gemini-4-Live-Translate.html
