# Qwen4-35B-A3B: run the new open multimodal model locally and for a team, step by step

On December 4, 2026, the Alibaba Qwen team released **Qwen4-35B-A3B**, reported in the Hugging Face blog post "Welcome Qwen 4: Cutting-edge intelligence on-device". It is a natively multimodal mixture of experts model with about 35 billion main parameters, about 3.8 billion active per token, and about 20.5 billion per layer embedding parameters, for about 56 billion total, as the release reports. It takes text, image, and video in and answers in text, with a native one million token context window, under Apache 2.0. This guide shows what the release reports, how to run it on your desk, and how to serve it for a team.

Watch the episode: https://youtu.be/HzvkAJTSYOk

## What the release reports

All figures below are as the Qwen team and the Hugging Face release report them. They are the makers' measurements, not independent tests, so check them on your own tasks and hardware.

- **Architecture:** 256 routed experts, eight routed plus one shared expert selected per token, 40 layers in ten repeats of three Gated DeltaNet layers plus one sparse attention layer.
- **Context and modalities:** native text, image, and video inputs to text output, one million token context window.
- **Checkpoints:** BF16, FP8, OMLX, and GGUF quantized builds (Q4_K_M, Q6_K, Q8_0).
- **Reasoning control:** reasoning effort levels xhigh, high, low, or off, with high as the default, plus tool calling support.
- **Local speed trick:** multi token prediction drafting gave a 22 percent generation speed gain on an Apple Silicon M5 with the Q4 build and three draft tokens, as reported.
- **Serving speed:** the release reports vLLM at about 330 tokens per second for one request and about 2,660 across 64 concurrent requests on a single H200, and SGLang at about 260 and about 2,180 in the same style of test.

## Option 1: run it on your desk with llama.cpp

1. Install llama.cpp and make sure the `llama` command works.
2. Serve the GGUF build: `llama serve -hf ggml-org/Qwen4-35B-A3B-GGUF:Q6_K`
3. Or use the smaller Q4 build: `llama cli -hf ggml-org/Qwen4-35B-A3B-GGUF:Q4_K_M`
4. Turn on multi token prediction drafting for extra speed: `llama serve -hf ggml-org/Qwen4-35B-A3B-GGUF:Q4_K_M --spec-type draft-mtp --spec-draft-n-max 3`
5. Test it on a real task first: a long document plus a screenshot, with reasoning effort set to low for speed, then high for quality, and compare.

## Option 2: run it with Transformers

Use the `image-text-to-text` pipeline with model `Qwen/Qwen4-35B-A3B` and processor `huggingface/Qwen4-35B-A3B-processor`, or load it with `AutoModelForMultimodalLM` and `AutoProcessor`. Set `reasoning_effort` to xhigh, high, low, or off in the chat template call. The same message format accepts text only, image plus text, video plus text, and tool definitions.

## Option 3: serve a team with vLLM or SGLang

Use the dedicated `qwen4` images the release ships for vLLM and SGLang. Both expose an OpenAI compatible API, so existing agent clients can point at your server and swap only the model name. Enable the qwen4 tool call parser and reasoning parser, and turn on multi token prediction speculative decoding as in the release recipes. Measure tokens per second and time to first token on your own hardware before quoting the release numbers to anyone.

## A first agent workflow to test

1. Serve the model locally or with vLLM.
2. Point your agent client at the OpenAI compatible endpoint.
3. Give it one long context task: a whole repo or a long report, plus screenshots, and ask for a triage list with evidence for each item.
4. Run the same task at reasoning effort low and high, and compare quality, latency, and cost per task.
5. Only then decide whether it replaces a hosted model for that workflow.

## Fine tuning warning from the release itself

The release trains a LoRA adapter for security alert triage with TRL and evaluates it on 12 held out CyberDefense Bench tasks. As reported: the base model passed 4 of 12, an update 50 adapter passed 6 of 12, and an update 100 adapter passed only 3 of 12. More training made the later checkpoint worse on that sample. Evaluate every checkpoint on held out tasks and keep the best one, not the last one.

## Catches to check before you ship

- **Total size is about 56 billion parameters, not 35.** Budget disk and memory for the full checkpoint and its KV cache at long context.
- **Benchmarks are reported, not independent.** Run your own eval on your real prompts before switching a production workflow.
- **Long context is not free.** A one million token window needs memory and time. Test at the context length you will actually use.
- **Quantization trades quality for size.** Compare Q4_K_M against Q6_K and Q8_0 on your hardest task before choosing the desk build.

## Sources

- Hugging Face blog, Welcome Qwen 4, by the Alibaba Qwen Team, December 4, 2026: https://huggingface.co/blog/qwen4
