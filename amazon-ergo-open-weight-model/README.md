# Amazon Ergo: the free open-weight model for coding agents, step by step

On December 1, 2026, at re:Invent in Las Vegas, Amazon released **Amazon Ergo**, its first home-grown open-weight foundation model, and made the weights free to download. Ergo is built for software engineering and long, multi-step agent work. This guide shows what it is, what Amazon reports about it, and how to run it two ways: managed on Amazon Bedrock, or self-hosted from the Hugging Face weights.

Watch the episode: https://youtu.be/dQp39BuvsyY

## What Ergo is

- A mixture of experts model: **1.1 trillion parameters** in total, **55 billion active per token**.
- 256 routed experts, 8 active per token, plus 1 shared expert per layer (per the model card).
- **1 million token** context window, up to **128,000 tokens** of output.
- **Text only.** No image, audio, or video input.
- Built by Amazon Frontier Model Research. Training data cutoff: May 2026.
- License: the **Amazon Ergo Open Weight License** allows commercial use, fine-tuning, modification, and redistribution, subject to an acceptable use policy. Read the policy before you ship.

## The numbers, as Amazon reports them

All benchmark figures below are Amazon's own reported numbers from the launch. Independent verification was not available at launch, so treat them as the vendor's case and test on your own tasks.

- **DeepSWE** (real-world software engineering tasks): **74.2**, second among the models Amazon compared, behind Kimi K3.1 Pro at 77.9.
- **AutomationBench-AA**: **70.0**, reported first among open-weight models.
- Amazon reports Ergo finished its test tasks **50 percent faster** than Kimi K3.1 Pro at **10 percent lower cost**.
- Peter DeSantis, who leads Amazon's AI unit, said on stage that Ergo is "not quite as good as the latest generation of closed-weight models, but it's close."

## Option 1: run it on Amazon Bedrock (managed)

Ergo is generally available on Bedrock now.

- Model ID: `amazon.ergo-1.0`
- US cross-Region inference profile: `us.amazon.ergo-1.0`
- Global cross-Region inference profile: `global.amazon.ergo-1.0`
- Price: **$1 per million input tokens**, **$3 per million output tokens**, cached input **$0.03 per million**.
- Speed: over **400 output tokens per second** on Trainium3. A **Turbo mode** reaching **2,200 tokens per second** (Trainium3 plus the new Trainium3SR chip) is in limited preview with pricing to be announced.
- Privacy on Bedrock: zero data retention and zero operator access; prompts and outputs are not used to train models, and AWS offers IP indemnity coverage for outputs of generally available Amazon models, including Ergo.

Steps:

1. In the AWS console, open Amazon Bedrock and request access to Amazon Ergo in your Region (US cross-Region inference routes among US East (N. Virginia), US East (Ohio), US West (Oregon), and US West (N. California)).
2. Call the model through the Bedrock Converse API with the model ID or inference profile ID above.
3. Point your agent framework at it. The managed agent harness in Bedrock AgentCore supports Ergo as a harness default, or for a single invocation, and you can switch to it mid-session: set `amazon.ergo-1.0` in the harness model configuration and the conversation keeps its context with no change to your agent logic.
4. Using Kiro? Ergo is available in Kiro today, no setup beyond picking the model.
5. Want it tuned to your codebase and house style? Fine-tune Ergo with your data on SageMaker AI, using the ready-to-use recipes or your own.

## Option 2: download the weights and self-host

1. Download the weights from the Amazon-FMR collection on Hugging Face.
2. Serve them with the provided **vLLM** or **SGLang** containers.
3. Budget the hardware honestly: 55 billion active parameters (and 1.1 trillion on disk) needs serious GPU capacity. Free weights are not free to run.
4. You own the privacy story end to end: nothing leaves your infrastructure, which is the main reason teams self-host.

## A fair test before you swap

Do not swap your coding agent's model on launch-day benchmarks. Run this instead:

1. Pick 10 to 20 real tasks from your own backlog: a bug fix, a small feature, a refactor, a test-writing job.
2. Run each task twice, once with your current model and once with Ergo, same prompt, same repo state.
3. Score them the same way: tests pass or fail, diff size, wall-clock time, and cost per finished task.
4. Swap only if Ergo wins on your tasks, not on Amazon's.

## Gotchas and limits

- Every launch benchmark is Amazon grading Amazon's homework. Wait for independent runs before making big decisions.
- Text only: no screenshot-driven or multimodal agent flows.
- Turbo mode is limited preview and has no public price yet.
- Ergo is not available in China.
- The open-weight license has an acceptable use policy attached. Commercial use is allowed; the policy still applies.

## Who it is for

- Teams running coding agents at volume, where cost per finished task decides the budget.
- Companies that want a US open-weight model they can host inside their own boundary.
- AWS shops already on Bedrock that want a cheaper first pass for routine agent work, with frontier closed models kept for the hardest tasks.

## Sources

- AWS announcement: https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/
- SiliconANGLE, December 1, 2026: https://siliconangle.com/2026/12/01/aws-adds-open-weight-ai-model-ergo-for-agentic-coding-and-complex-workloads/
- CoinDesk, December 2, 2026: https://www.coindesk.com/markets/2026/12/02/amazon-releases-free-coding-ai-tool-ergo-that-takes-on-anthropic-a-company-it-backs
