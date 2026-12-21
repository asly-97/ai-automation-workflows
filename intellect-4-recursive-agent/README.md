# An Open Model Built to Run Agents for Days: INTELLECT-4 Step by Step

Prime Intellect has released INTELLECT-4, a 284 billion parameter mixture of experts model with 13 billion active parameters and a one million token context window, post-trained from the DeepSeek-V4-Flash base model and trained natively as a recursive language model for long-running agentic work. The weights are on Hugging Face under the MIT licence, together with the open-source stack that produced them. This guide covers what shipped, what recursive actually means, the reported scores, how to try it step by step, and the catches.

Episode: [Agentic Pod EP118 on YouTube](https://youtu.be/9jGSie2y2A4)
Sources: Prime Intellect, INTELLECT-4 announcement, primeintellect.ai/blog/intellect-4 (released December 18, 2026, read in full December 21, 2026), the INTELLECT-4 technical report and Hugging Face model card as linked from the announcement, and OpenRouter pricing as reported in launch coverage December 19, 2026. All benchmark scores are Prime Intellect reported.

## What shipped

- INTELLECT-4: 284B total parameters, 13B active per token, 1M token context window, text only, weights in MXFP8 with a BF16 copy.
- Post-trained by Prime Intellect itself from DeepSeek-V4-Flash-Base: data generation, supervised fine-tuning, asynchronous reinforcement learning, and evaluation, all on its Model Factory stack.
- Co-designed and trained for Prime Agent, Prime Intellect's open harness for multi-agent and long-horizon work.
- Weights on Hugging Face under the MIT licence, plus the open-source stack that produced them: prime-rl, verifiers, and Prime Agent.
- Also served through Prime Inference and OpenRouter, with launch coverage reporting OpenRouter pricing of $0.10 per million input tokens and $0.40 per million output tokens.

## What recursive actually means here

- Inside Prime Agent, the model writes Python in a persistent kernel, calls tools from code, hands subtasks to sub-agents, and compacts its own context to keep working past the end of the context window.
- A normal agent fills its context window and stops. A recursive setup compresses its own working state and continues, which is the design bet behind the model: duration, not just intelligence per token.
- The training matched the design: individual rollouts could run for up to 48 hours, each in its own sandbox microVM, with more than 60,000 running at peak and over 20,000 in flight at once.

## The training run, as reported

| Item | Prime Intellect reported |
| --- | --- |
| RL steps | 1,130 |
| RL duration | 9.5 days on 456 B200 GPUs |
| Rollouts | More than 5 million |
| SFT sequences | 5.2 million, built in-house by Data Factory |
| RL tasks | About 21,400 |
| DeepSWE during RL | Max effort rose from 38.0% to 56.6%; low effort ended above the starting max score while using 33% fewer tokens |

## Reported scores (Prime Intellect's own table)

| Benchmark | INTELLECT-4 |
| --- | --- |
| Overall mean | 54.3% |
| Coding mean | 43.2% |
| Knowledge work mean | 62.0% |
| APEX-Agents 1.1 (pass@1) | 64.3 |
| Terminal-Bench 2.1 | 81.0 |
| DeepSWE 1.1 | 58.0 |
| AutomationBench v1.0.6 | 74.5 |
| HLE-Diamond (text only) | 68.3 |

Read these with the caveats below: Prime Intellect ran the evaluations itself, reports the higher of the published score and its own run for each rival, and evaluated INTELLECT-4 in its own recursive harness while rivals ran in production harnesses such as Claude Code, Pi, and DeepSeek Harness.

## How to try it step by step

1. Fastest test: OpenRouter. Pick prime-intellect/intellect-4 and send a genuinely long task, a codebase sweep rather than a one-line question.
2. Hosted by the maker: Prime Inference, linked from the announcement.
3. Run the weights yourself: download from Hugging Face (MXFP8, or the BF16 copy) and serve through vLLM.
4. Use the harness it was trained for: install Prime Agent from GitHub, point it at the model, and give it a multi-hour task.
5. Watch the two behaviors that define the design: whether it delegates subtasks to sub-agents, and when it compacts its own context.

## The catches

- Every score is self-reported by Prime Intellect; outside replication is still pending.
- The comparison mixes model and harness: INTELLECT-4 ran in its co-designed recursive harness, rivals in other harnesses.
- The model is text only. No image or video input.
- Launch coverage flags that free use inside Prime Agent collects traces for the next version. Keep private work off the free tier.

## FAQ

**What is INTELLECT-4?**
Prime Intellect's open-weight model released December 18, 2026: a 284B parameter mixture of experts model with 13B active parameters and a 1M token context window, post-trained from DeepSeek-V4-Flash-Base for long-running agentic work, under the MIT licence.

**What makes it recursive?**
It was trained natively as a recursive language model for the Prime Agent harness: it writes Python in a persistent kernel, calls tools from code, delegates subtasks to sub-agents, and compacts its own context to keep working past the end of the context window.

**How much does it cost on OpenRouter?**
Launch coverage reports $0.10 per million input tokens and $0.40 per million output tokens, with cache reads at $0.01 per million. Check the live OpenRouter listing before budgeting.

**Can I run it locally?**
The weights are downloadable from Hugging Face in MXFP8 with a BF16 copy, and serving runs through vLLM. It is a 284B parameter model, so local runs need serious hardware; most people will start with OpenRouter or Prime Inference.
