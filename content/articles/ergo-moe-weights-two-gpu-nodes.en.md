---
title: "Ergo, Amazon's open model, does not fit on eight GPUs"
summary: "Amazon releases Ergo, 1.1 trillion parameters of which 55 billion are active per token. The memory and bandwidth arithmetic of Stanford's CS336 and the method in the vLLM documentation show why serving it takes two nodes of eight GPUs."
hook: "Amazon's open model uses only a twentieth of itself for each word, yet the whole of it must stay in memory: at least sixteen graphics cards wired together are needed to run it."
category: "perspective"
date: "2026-12-01"
written: "2026-12"
readingMinutes: 6
course: "Inférence et serving de LLM"
courseSlug: "inference-et-serving-de-llm"
news:
  title: "Introducing Amazon Ergo"
  source: "Amazon"
  url: "https://aboutamazon.com/amazon-ergo"
  date: "2026-12-01"
---

## What happened

On 1 December 2026, Amazon released Ergo 1.0, a language model built for programming and agents. Its weights, that is all the numbers learned during training, can be downloaded from Hugging Face under a licence that allows commercial use. The model card lists 1.1 trillion parameters in total, but only 55 billion are used for each token, thanks to a mixture of experts (MoE) architecture: each layer holds 256 sub-networks called experts, 8 of which are picked for each token, plus one shared expert. The weights come in three precisions, a technique called quantization that stores each number on fewer bits: 2.22 TB in BF16, 1.17 TB in MXFP8 and 626 GB in MXFP4.

The card gives a one-line command, `vllm serve "Amazon-FMR/Ergo"`, without saying what machine to run it on. That is the question I asked myself, because GPU sizing is a topic I am studying at the moment.

## The concept: memory follows the total, time follows the bytes read

Two documents provide the tools. Lecture 10 of Stanford's CS336 course (2026), on inference, shows that token-by-token generation, the decode phase, is memory-bound. At every step the GPU rereads the weights and the KV cache (the keys and values kept for the tokens already seen), and does very little computation per byte read. The course turns this into a formula: latency of one step ≈ bytes read ÷ memory bandwidth. Its reference hardware is the H100: 80 GB of memory, 3.35 TB/s of bandwidth.

The documentation of vLLM, the serving engine named on Ergo's card, gives the procedure when a model does not fit. A single GPU if the model fits on it. Otherwise, tensor parallelism, which cuts each layer into slices spread over the GPUs of one node (one server). If one node is not enough, add pipeline parallelism, which spreads the layers across nodes; its example is tensor_parallel_size=8 and pipeline_parallel_size=2 for two nodes of eight GPUs. For MoE models it also offers expert parallelism, which places different experts on different GPUs.

## What this explains about Ergo

Weight memory equals the total number of parameters times the bytes per parameter: 1.1 trillion × 2 bytes = 2.2 TB in BF16, × 1 byte = 1.1 TB on 8 bits, × 0.5 byte = 550 GB on 4 bits. The published files are slightly larger. Even the lightest, 626 GB, amounts to 626 ÷ 80 ≈ 7.8 H100s. A node of eight offers 640 GB: 14 GB would be left, under 2 GB per GPU for the KV cache and intermediate computations. So Ergo does not run on one node of eight H100s; it needs two.

```figure
file: fig-1.en.svg
caption: Ergo's weight memory in its three precisions, compared with one and two nodes of eight 80 GB GPUs
scroll: The memory bars appear from longest to shortest, then two vertical thresholds mark the capacity of one and two nodes.
steps:
- In BF16, two bytes per parameter, Ergo's 1.1 trillion parameters weigh 2,220 GB, or 28 GPUs of 80 GB (the orange cell).
- On 8 then 4 bits they drop to 1,170 GB then 626 GB. That still takes 15 then 8 GPUs for the weights alone.
- A node of eight GPUs offers 640 GB. In MXFP4, 14 GB would be left for everything else: the model does not run.
- With two nodes, 1,280 GB, 654 GB remain for the KV cache of ongoing conversations.
```

Why count the 1.1 trillion and not the 55 billion? Because the chosen experts change from one token to the next. Assume routing is uniform and independent (my assumption; the card says nothing about it). A given token skips a given expert with probability 1 − 8/256 = 31/32, and a batch of B tokens decoded together skips it with probability (31/32)^B. The share of experts read at each step is therefore f(B) = 1 − (31/32)^B. For a single user, f ≈ 3%. For 64 requests served together, (31/32)^64 ≈ e^(−2.03) ≈ 0.13, so f ≈ 87%.

```figure
file: fig-2.en.svg
caption: Share of experts read at each decode step as a function of the number of requests served together, assuming uniform routing
scroll: A point appears near the origin, the curve rises fast then flattens, a marker settles at 64 requests, then the 100% line lights up.
steps:
- With a single request, a token activates 8 of the 256 experts per layer: 3% of the experts are read.
- With B requests decoded together, the share read follows f(B) = 1 − (31/32)^B if routing is uniform.
- At 64 requests, 87% of the experts are already read at each step.
- A mixture of experts saves computation, not memory: all 626 GB must stay loaded.
```

So a mixture of experts saves computation and bytes read when the batch is small, not memory. With a single user, a step reads at least 55 billion × 0.5 byte ≈ 27.5 GB. On the bandwidth of one H100, that takes 27.5 ÷ 3,350 ≈ 8.2 ms, about 120 tokens per second at best, against 550 ÷ 3.35 ≈ 164 ms per token if all 1.1 trillion parameters were active. Amazon announces over 400 tokens per second on Bedrock, its hosted service, which runs on its own Trainium3 chips: 2.5 ms per token, hence 27.5 GB ÷ 2.5 ms = 11 TB/s, the bandwidth of more than three H100s for a single conversation. With 64 requests, nearly the whole model is reread at each step: on sixteen H100s, 626 GB ÷ (16 × 3.35 TB/s) ≈ 11.7 ms per step, about 5,500 tokens per second in total and 85 per request, before counting the KV cache and the exchanges between GPUs.

```figure
file: fig-3.en.svg
caption: How vLLM spreads Ergo over sixteen GPUs by combining three forms of parallelism
scroll: A lone GPU fades out, a first node of eight GPUs appears, a second node is added below, then each GPU receives its share of experts.
steps:
- An 80 GB GPU cannot hold 626 GB of weights.
- Within a node, tensor parallelism cuts each layer into eight slices, one per GPU.
- A second node takes the other half of the layers: this is pipeline parallelism, and activations travel over the network.
- In the expert layers, vLLM spreads the 256 experts across the node's eight GPUs: 32 per GPU.
```

## What the concept does not say

Ergo's card gives neither the number of layers, nor the number of key and value heads, nor their dimension. Without these three figures I cannot say how many long conversations fit in the remaining 654 GB, although that is the real limit of the service: the card announces a one-million-token context. My throughputs are ceilings. CS336 assumes computation and transfers overlap perfectly, and the vLLM documentation warns that tensor parallelism adds costly synchronisation and that across nodes it needs a fast network such as InfiniBand. Finally, real routing is probably not uniform: if a few experts are in high demand, the share read rises more slowly, but the GPUs holding them become bottlenecks.

## The question to ask

*How do you serve a model that does not fit on a single GPU?*

I start by counting: weight memory = total parameters × bytes per parameter, plus the KV cache, and for an MoE the total is what counts, since at 64 requests 87% of the experts are already read at each step. Ergo in MXFP4 weighs 626 GB, or 7.8 GPUs of 80 GB before any cache. If the model fits in one node, I cut each layer across its GPUs with tensor parallelism, which needs fast links because the GPUs synchronise at every layer. Otherwise I add pipeline parallelism across nodes, as vLLM recommends with tensor_parallel_size=8 and pipeline_parallel_size=2 on two nodes of eight, which leaves 654 GB for the KV cache; for an MoE I also enable expert parallelism, 32 experts per GPU. Before adding machines I look at quantization, which takes Ergo from 2.22 TB and at least 28 GPUs in BF16 to 626 GB and 16 GPUs in MXFP4, and then I measure the real throughput, because my bandwidth figures are ceilings.

## Sources

- [Introducing Amazon Ergo, Amazon, 1 December 2026](https://aboutamazon.com/amazon-ergo)
- [Amazon-FMR/Ergo model card, Hugging Face, 1 December 2026](https://huggingface.co/Amazon-FMR/Ergo)
- [AWS AI Service Card: Amazon Ergo, Amazon Web Services, 2026](https://docs.aws.amazon.com/ai/responsible-ai/amazon-ergo/overview.html)
- [Amazon's open-weight 1.1T Ergo model beats GPT-5.5 by 18% in coding, Interesting Engineering, 1 December 2026](https://interestingengineering.com/ai-robotics/amazon-ergo-1-1-trillion-parameter-open-model)
- [vLLM documentation: quickstart, server, optimisation and parallelism, vLLM project](https://docs.vllm.ai/)
- [Stanford CS336, lecture 10: inference, 2026](https://cs336.stanford.edu/)
