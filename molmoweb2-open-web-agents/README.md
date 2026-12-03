# MolmoWeb 2: the open web agent from Ai2, step by step

On December 2, 2026, Ai2, the Allen Institute for AI, released **MolmoWeb 2**, a family of open visual web agents that browse real websites the way people do: by looking at the page and clicking, typing, and scrolling. Ai2 released the weights, the training data, the training code, and the evaluation harness, so you can run the agent yourself, inspect how it was trained, and rerun its benchmarks on your own tasks. This guide shows what it is, what Ai2 reports about it, and how to try it four ways.

Watch the episode: https://youtu.be/HCgYQtXQZU8

## What MolmoWeb 2 is

- Three sizes: **4B, 9B, and 27B** parameters, all built on Alibaba's **Qwen3.5** multimodal model.
- A visual agent: it takes a task in plain words, reads a **screenshot** of the current page, and outputs **one browser action at a time** (click, type, scroll) until the task is done.
- Built for long, multi-step errands across real sites. Ai2's own example: find two Capitol Hill restaurants in Seattle on Resy with a table for four on Saturday at 7 p.m., then compare their cuisines, price ranges, and ratings.
- License: **Apache 2.0** (per the model card). Weights, the MolmoWebMix 2 training data, the data generation pipeline, training code, and the evaluation harness are all public on Hugging Face and GitHub.
- Announcement: https://huggingface.co/blog/allenai/molmoweb2 and live demo: https://molmoweb.allen.ai

## How it was trained (the interesting part)

1. **Two stages of supervised training** on MolmoWebMix 2, about **34,000 recorded browsing trajectories**, including harder tasks, multi-website workflows, and safety refusal examples.
2. **Reinforcement learning on live websites.** The agent attempts real tasks itself and a model judge grades the whole attempt in a single call, instead of one call per screenshot. The RL setup is asynchronous, so the model learns from finished attempts while other browser sessions still run; Ai2 says this made each training step about three times faster.

## The numbers, as Ai2 reports them

All benchmark figures below are Ai2's own reported numbers from the launch announcement. The browsing scores were graded by a model judge (GPT-6 Luna), and Ai2 itself warns that judging methods change results, so treat these as the maker's case and test on your own tasks.

- **Online-Mind2Web** (tasks on live websites): the 27B rose from **64.8** after supervised training to **75.3** after RL. Ai2 places that ahead of GLM-5.3-Flash at 70.7 and Claude Opus 4.6 at 65.8 in its evaluations. The 4B reaches 60.3.
- **Odysseys** (longer, multi-site workflows): perfect completions rose from **37.8** to **46.0** percent, ahead of Claude Opus 4.6's reported 44.5.
- **WebVoyager** (everyday tasks on live sites): 27B scores **94.2**, just behind GLM-5.3-Flash at 95.4.
- **Refusals:** on WebTailBench-Refusals, the 27B refuses **95.5** percent of harmful requests, up from 61.9, after about 4,000 one-step refusal examples in supervised training. The refusal habit held through RL.

## Option 1: try the live demo (no install)

1. Open https://molmoweb.allen.ai
2. Give it a small, public, read-only task first: compare two products, gather prices from two sites, or summarize a listings page.
3. Watch where it hesitates or loops. That tells you more than any benchmark.

## Option 2: serve the weights yourself with vLLM

Per the model card (Ai2 evaluated the 27B on two H100 GPUs; it needs about 80 GB of GPU memory in BF16):

```bash
# 27B (2x H100 class hardware)
vllm serve allenai/molmoweb2_27B --dtype bfloat16 --max-model-len 65536 --tensor-parallel-size 2

# 9B (single large GPU)
vllm serve allenai/molmoweb2_9B --port 8005 --max-model-len 65536
```

Start with the 4B or 9B if your hardware is modest. The 27B is not a laptop model.

## Option 3: the Chrome extension

Ai2 published a Chrome side-panel extension with the release. It is designed to route your browsing data only to a GPU server you control, which is the right default for an agent that sees your screen. Read the model card's setup notes before connecting it to any account you care about.

## Option 4: rerun the benchmarks yourself

The evaluation harness ships with the release. Run it on the public benchmarks, then swap in 10 to 20 tasks from your own work: the sites you actually use, the errands you actually repeat. An agent that wins on your tasks beats an agent that wins on a leaderboard.

## Safety rules before you delegate real browsing

- **Sandbox first.** The model card frames MolmoWeb 2 as a single-instruction browsing agent. Run it in a sandboxed browser profile with no saved logins and no payment details.
- **Read-only tasks first.** Research, comparison, and gathering tasks before anything that submits, books, or buys.
- **Keep a human checkpoint** before any irreversible action, whatever the refusal score says.
- **Your data, your server.** Prefer the self-hosted route or the extension's own-server routing over sending screenshots to third parties.

## Gotchas and limits

- Every launch number is Ai2's own, graded by a model judge. Independent runs will move them.
- Live websites change, so web benchmarks are moving targets; a score from launch week decays.
- The 27B needs serious hardware (about 80 GB of GPU memory). Budget for the 4B or 9B, or use the demo.
- One action at a time means long tasks take many steps; cap steps and budget time for real errands.

## FAQ

**What is MolmoWeb 2?**
An open family of visual web agents from Ai2, released December 2, 2026 in 4B, 9B, and 27B sizes, built on Qwen3.5. The agents read screenshots of web pages and act one step at a time, and Ai2 released the weights, data, training code, and evaluation harness under Apache 2.0 (per the model card).

**Did MolmoWeb 2 really beat Claude Opus 4.6?**
On Ai2's own evaluations, yes on two measures: 75.3 versus 65.8 on Online-Mind2Web, and 46.0 versus a reported 44.5 percent perfect completions on Odysseys. Those scores were graded by a model judge and have not been independently verified, so treat the lead as reported, not settled.

**How much did reinforcement learning help?**
A lot, by Ai2's numbers: Online-Mind2Web rose from 64.8 to 75.3 and Odysseys perfect completions from 37.8 to 46.0 percent between the end of supervised training and the end of RL on live websites.

**What hardware do I need?**
The 27B was evaluated on two H100 GPUs and needs about 80 GB of GPU memory in BF16, per the model card. The 4B and 9B fit on far more modest hardware, and the hosted demo needs none.
