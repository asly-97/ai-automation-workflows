# How to Build a Frontier Model From Scratch

Episode: [Agentic Pod EP121 on YouTube](https://youtu.be/D3bKs9K67CU)

A frontier model is two things: a small program that defines a shape (the architecture), and a file of billions of numbers (the weights). The intelligence lives in the numbers. This guide follows the Agentic Pod long-form episode step by step, with the real numbers from public models and papers.

## The pipeline at a glance

1. Collect and clean trillions of tokens of text, and decide the mix (web, books, code, papers).
2. Build a tokenizer (byte pair encoding) with a vocabulary of roughly 100,000 to 250,000 chunks.
3. Choose the architecture: layers, width, attention heads, dense or mixture of experts.
4. Pretrain with next-token prediction: cross-entropy loss, backpropagation, Adam.
5. Fine tune on ideal conversations (SFT).
6. Align with preferences or verifiable rewards (RLHF, DPO, RLVR).
7. Evaluate, then serve: prefill, KV cache, decode, batching, streaming.

## The core math

- Attention score: dot product of a query vector and a key vector, divided by the square root of the vector size, then softmax into percentages. The token copies a weighted mix of value vectors.
- Worked example from the episode: scores 3 and 2 become softmax weights of about 73 percent and 27 percent (e^3 = 20.1, e^2 = 7.4, total 27.5).
- Loss: negative log of the probability given to the correct token. Truth at 69 percent gives a loss of about 0.37. Truth at 5 percent gives about 3.00.
- Training compute: roughly 6 x N x D operations, where N is parameters and D is training tokens. Llama 3 405B: 6 x 405B x 15.6T is about 4 x 10^25 operations, trained on 16,000+ H100 GPUs.
- Scaling: the Chinchilla paper (2022) found roughly 20 training tokens per parameter is compute-optimal for a single training run; labs now overtrain smaller models because serving savings repeat forever.

## Size and serving numbers

- 100B parameters at 2 bytes each is a 200 GB weights file. Training needs roughly 16 bytes per parameter (weights, gradients, optimizer state), about 1.6 TB for 100B, so the model is sliced across many GPUs (data, tensor, and pipeline parallelism).
- Serving has two phases. Prefill processes the whole prompt in parallel and fills the KV cache. Decode generates one token per pass and must re-read the active weights every token, so decode speed is limited by memory bandwidth, not arithmetic.
- Thinking tokens are real tokens: longer reasoning is more sequential compute spent before the answer.
- The weights do not change when you chat. Everything the model knows about your conversation lives in the context window. Long-term memory is a system built around the model, not a model feature.

## Build on top instead (the cheaper paths)

- Prompting and tools: zero training, start here.
- Retrieval (RAG): keep knowledge outside the model, embed documents, paste the nearest passages into the context.
- LoRA fine tuning: freeze an 8,000 x 8,000 matrix (64,000,000 numbers) and learn a patch of two 8,000 x 16 matrices (about 256,000 numbers), roughly 250x fewer numbers to train, stored as a small swappable file.
- Distillation: train a small student on a big teacher's outputs.
- Open weights: start from a pretrained base someone else spent tens of millions training, and spend your budget on post training that differentiates you.

## Where the design has openings

- Decode cost: every token re-reads the weights. State that persists instead of recomputing attacks the biggest serving cost.
- The context window is a desk, not a memory: everything is reloaded at full price every session.
- No continual learning: a deployed model does not learn from corrections without a new training run.
- Uniform compute: the token "the" costs the same giant pass as the hardest step of a proof. Adaptive compute is only partly solved (mixture of experts, reasoning budgets).

## FAQ

**Is a model a program?**
The program defines the shape and is small. The model you experience is the weights file loaded into GPU memory. Same program, random weights: gibberish. Same program, trained weights: a frontier assistant.

**Why does it stream word by word?**
Because generation is one token per full pass through the weights. The server detokenizes each token and sends it immediately instead of waiting for the full answer.

**What is the cheapest way to make a model behave like mine?**
Prompting first, then retrieval, then a LoRA fine tune on your examples. Full pretraining is the only stage with no shortcut.

**Do the weights learn from my chats?**
No. Deployed weights are frozen. Products that remember store your text outside the model and feed the relevant pieces back into the context next time.
