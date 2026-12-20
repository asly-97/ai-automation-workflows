# ChatGPT Can Now See You While It Talks: GPT-Live-1.2 Step by Step

On December 18, 2026, OpenAI released GPT-Live-1.2, its newest real-time voice model and the first in the GPT-Live family with native full-duplex video. It can listen, speak, and process live camera video or a shared phone screen at the same time, adjusting its response as the scene changes. This guide covers what shipped, how the two-part system works, the reported pricing, how to try it in ChatGPT and in the API step by step, and the catches OpenAI lists itself.

Episode: [Agentic Pod EP116 on YouTube](https://youtu.be/WMifw9eKfQM)
Sources: OpenAI GPT-Live-1.2 system card (2026-12-18), the OpenAI GPT-Live-1.2 announcement, OpenAI API documentation and pricing as reported December 19, 2026, and the Artificial Analysis speech-to-speech leaderboard read December 19, 2026.

## What shipped on December 18

- GPT-Live-1.2: full-duplex voice plus native full-duplex video (live camera and phone screen sharing). Default voice model in ChatGPT for Plus, Pro, Business, and Enterprise users, and the voice model in Codex. Live video and screen sharing run in the ChatGPT apps for iOS and Android.
- GPT-Live-1.2 Quip: audio only, no video. Default voice model for Free and Go users in ChatGPT. Not available through the API.
- Advanced Voice was retired earlier in December; GPT-Live now powers those live video and screen-sharing sessions.
- 15 new voices in ChatGPT (41 unique voices across 11 languages) and 10 new voices in the API (40 total), per OpenAI.

## How the two-part system works

- GPT-Live runs the live conversation: it listens and speaks at the same time (full duplex), and with video on it keeps processing what it sees while it speaks.
- Harder reasoning and tool use are delegated to a back-end Responses model. With video on, GPT-Live can send up to eight sampled camera frames per delegation.
- Developers open a live session over WebRTC (microphone audio, optional camera video, spoken replies, and a JSON event channel), WebSockets, or telephony/SIP.
- speech_eagerness (low, medium, high) controls how eagerly the model takes its turn: low gives callers more time, for example when reading out an order number; high suits quick yes/no exchanges.
- OpenAI says the model can tell speakers apart in a noisy room and recognise when it is being addressed.

## Reported pricing (OpenAI-reported)

| Mode | Price |
| --- | --- |
| Audio, active | $0.05 per minute |
| With video | $0.07 per minute |
| Standby | $0.02 per minute |

The back-end reasoning model is billed separately. Budget by the minute, not the token.

## Try it in ChatGPT, step by step

1. Open ChatGPT on iOS or Android with a Plus, Pro, Business, or Enterprise plan.
2. Start a voice conversation.
3. Tap the video icon in the top right corner. Your camera stays off until you tap it. To share your screen instead, use Share screen from the + menu.
4. Point the camera at something real: a furniture assembly step, a menu or street sign to translate, or a form on your screen.
5. Talk naturally. Interrupt it. It keeps listening and watching while it speaks, and it can react as the scene changes, for example the moment a yoga pose starts to waver.

## Build with the API, step by step

1. Create a live session for the model gpt-live-1.2 on the live sessions endpoint.
2. Connect over WebRTC with microphone audio and, if your use case needs eyes, camera video.
3. Choose the back-end Responses model that will handle delegated reasoning and tool calls.
4. Set speech_eagerness for your use case: low for callers reading out long numbers, high for quick confirmations.
5. Prototype on one real call first. Watch where it interrupts and where it waits, tune eagerness, then scale.
6. Budget with the per-minute rates above, plus the back-end model's own charges.

## The catches

- OpenAI lists the video limits itself: the model may miss quick movements, misread small text, or claim you completed a step you actually skipped. Verify physical steps yourself.
- Benchmarks are vendor-reported: OpenAI reports GPT-Live-1.2 scored higher than or tied every other evaluated model on 4 out of 5 video benchmarks. Independently, Artificial Analysis scored it 88.3 overall on its speech-to-speech leaderboard (read December 19, 2026), fifth place, behind Gemini Live Duplex at 90.9.
- Quip (Free and Go) is audio only, and Quip is not in the API.
- Live video in ChatGPT is mobile only at launch (iOS and Android apps).

## FAQ

**What is full-duplex video?**
Both sides can talk at once, like a phone call, and the model keeps listening and watching while it speaks, so it can adjust its answer as the scene changes instead of waiting for its turn.

**Who gets GPT-Live-1.2?**
Plus, Pro, Business, and Enterprise users get it as the default voice model in ChatGPT, plus voice in Codex. Free and Go users get the audio-only GPT-Live-1.2 Quip. Developers get GPT-Live-1.2, video included, through the OpenAI API.

**What does the API cost?**
OpenAI reports $0.05 per active minute for audio, $0.07 per minute with video, and $0.02 per minute on standby, with the back-end model billed separately.

**What should I test first?**
One real support or guidance call with the camera on: a repair step, a form, or an assembly. Check the three known failure modes (quick movements, small text, skipped steps claimed done) before trusting it with more.
