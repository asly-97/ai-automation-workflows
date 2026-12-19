# Muse Glimmer 1.5: Run a 30B Local Agent on One GPU, Step by Step

On December 18, 2026, Meta released Muse Glimmer 1.5, a 30 billion parameter dense multimodal model under the Apache 2.0 licence, built for agentic coding work on a Mac or PC with a single consumer GPU. This guide walks through what shipped, how the model fits on one GPU, how to try it step by step, and the limits to know before your first session.

## What Muse Glimmer 1.5 does

- Open weights 30B dense multimodal model: text, images, and video go in, text comes out. No audio in or out.
- Same architecture as Muse Glimmer 1.0. Meta says the gains came from training, not scale.
- Built for agents, not just chat: tool calling and multi session support through Meta's open sourced muse-inference package, which starts a local HTTP server.
- Also runs in llama.cpp, vLLM, and SGLang.
- Ships in full precision plus INT4 and NVFP4 quantized checkpoints, so you can pick the build that fits your hardware.

## Reported results

- DeepSWE v1.1: 74.1 at the xhigh reasoning setting, up from 4.4 for Glimmer 1.0. Meta's own table, December 18, 2026.
- Artificial Analysis Intelligence Index v5.1: 31, the highest of any open weights model under 40 billion parameters, up from 6 for Glimmer 1.0. Independent scoring by Artificial Analysis.
- Quantization cost: about 2.0 percent accuracy loss for INT4 and 1.3 percent for NVFP4 across 16 benchmarks, as reported.
- AA-Omniscience accuracy is 21 percent, and the model declines to answer 51 percent of questions, up from 5 percent. That caution cuts its hallucination rate from 84 percent to 34 percent.

## How a 30B model fits on one GPU

- The INT4 and NVFP4 checkpoints shrink the weights plus a 1 million token context to about 22 GiB.
- With 32 GB of system RAM, the full 1M context fits.
- On a 24 GB card (for example an RTX 4090), plan on a 512K context.
- Pick the quantized checkpoint first. Full precision weights need far more memory than a single consumer card has.

## Step by step

1. Check your hardware: a 24 GB GPU (RTX 4090 class) or an Apple Silicon Mac with at least 32 GB of unified memory is the comfortable starting point.
2. Download the INT4 or NVFP4 checkpoint of Muse Glimmer 1.5 from Hugging Face.
3. Install muse-inference, Meta's open source local inference package, and start its HTTP server. It takes three commands and gives you tool calling plus multi session support.
4. Or skip muse-inference and load the checkpoint in llama.cpp, vLLM, or SGLang if you already run one of those.
5. Give the agent a small, real first task in a throwaway repo, and review every change before it touches anything that matters.

## Starter prompt

```text
Read this repo and map the riskiest files. Change nothing until I approve your plan.
```

Then follow up in the same session: approve the plan, watch the tool calls, and review the diff before you merge.

## Gotchas

- Knowledge is the weak spot: AA-Omniscience accuracy is 21 percent, and the model declines 51 percent of questions. Verify facts it gives you, especially outside coding.
- The headline DeepSWE jump is Meta reporting its own table. The independent Artificial Analysis index score (31) is the number to lean on until more outside testing lands.
- No audio in or out, and at launch the model is not served on the Meta API. Local runtimes are the way in.
- A 24 GB card holds 512K context, not the full 1M. If your agent needs the whole context, use 32 GB of system RAM or a bigger card.

## Episode

Hear Liam and Stella break this down on Agentic Pod: https://youtu.be/6hvfZ_Doq-w

## Sources

- Meta blog, December 18, 2026, Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models: https://research.meta.ai/blog/muse-glimmer-1-5
- Artificial Analysis, December 18, 2026, Muse Glimmer 1.5 Intelligence Index v5.1 analysis (artificialanalysis.ai)
