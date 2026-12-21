---
title: "Mistral 5 Nano fits on one GPU, but the API is still cheaper"
summary: "Mistral's new open-weight model fits on a single H100 thanks to the MXFP4 format. That makes on-premises hosting simple, but an API is still cheaper: you keep the weights in-house to control your data."
hook: "Mistral's new model fits on a single graphics card, so running it in-house becomes simple but not cheaper, and you do it to keep your data at home, not to save money."
category: "perspective"
date: "2026-12-17"
written: "2026-12"
readingMinutes: 6
course: "Déploiement on-prem et souveraineté"
courseSlug: "deploiement-on-prem-et-souverainete"
news:
  title: "Mistral 5: Nano and Flash, two open-weight models in preview"
  source: "Mistral AI"
  url: "https://mistral.ai/news/mistral-5"
  date: "2026-12-17"
---

On 17 December 2026, Mistral AI released previews of two models whose weights can be downloaded (*open-weight* models): Mistral 5 Flash and Mistral 5 Nano. Both are mixtures of experts, in which only part of the network works on each token. Nano has 95.2 billion parameters, 6.7 billion of them active per token, and Flash has 422 billion, with 24 billion active. According to the model card on Hugging Face, Nano can be served on a single NVIDIA H100 or H200 with a version of vLLM maintained by Mistral, while Flash needs eight H100s. Pierre Stock, at Mistral, summed up the demand to TechCrunch: most customers want the model on-premises, so that their data and intellectual property stay with them.

## What an API does not guarantee

I am currently studying the deployment of an open-weight model in an environment the customer controls, as opposed to a hosted API. Mistral's documentation (*Deployment*, *Regional inference*, *Output marking*, docs.mistral.ai, 2026) spells out what separates the two. Its regional inference runs requests in data centres within the European Union, at 1.1 times the list price. The same page states that this option "does not provide regional storage for all control-plane data": account configuration, API keys, billing and access management may be handled elsewhere. Features that keep state (agents, batch processing, the Files API) are not available there.

Self-deployment moves the boundary. The weights are downloaded once, inference runs on vLLM, and keys and audit logs stay inside the customer's network. In exchange, everything the API used to do becomes the customer's job. The documentation gives a clear example: the marking of generated text required by Article 50(2) of the AI Act is "a property of the inference engine that runs a model, not of the model itself". When self-hosting, you have to switch it on in vLLM and sign with a certificate from your own authority.

```figure
file: fig-1.en.svg
caption: Where the computation and the control plane run, depending on the access mode
scroll: The three columns fill one after the other, and what leaves the customer's network shrinks.
steps:
- Through the global API, the application sends its requests to Mistral, which does not commit to where the computation runs.
- The EU endpoint, billed at 1.1 times the list price, computes in the EU. But keys, billing and access management are not necessarily stored in the region.
- When self-hosting, the weights are downloaded only once. Inference, keys and the audit log stay inside the customer's network, which must also operate them.
```

## Why a single card is enough

What makes Nano interesting on-premises is its memory footprint. In BF16, each parameter takes 2 bytes: 95.2 × 2 = 190.4 GB, so at least three 80 GB H100s. The weights are published in MXFP4, a format the Hugging Face Transformers documentation lists among the *microscaling* formats: blocks of 32 values coded on 4 bits, with one 8-bit scale per block, restricted to powers of two. That makes 4 + 8/32 = 4.25 bits per weight, so 95.2 × 4.25 / 8 ≈ 50.6 GB. The published file weighs 63.3 GB according to VentureBeat, because part of the model stays at a higher precision. On one H100, that leaves 80 − 63.3 = 16.7 GB for the key-value cache (*KV cache*) and the activations.

```figure
file: fig-2.en.svg
caption: Memory taken by Nano's weights, compared with H100 capacity
scroll: The bars grow or shrink with the format, and the last one leaves free room below the limit of one card.
steps:
- In BF16, 2 bytes per parameter give 95.2 × 2 = 190.4 GB, so at least three 80 GB H100s.
- In MXFP4, each weight takes 4 bits, plus an 8-bit scale shared by 32 values: 4.25 bits, or about 50.6 GB.
- The published file weighs 63.3 GB, because part of it stays at higher precision. It fits on one H100 and leaves 16.7 GB for the cache and activations.
```

One card means one server, not a cluster. There is no need to split the model across several GPUs (*tensor parallelism*). On Kubernetes, you get one vLLM pod per card, and high availability starts with a second card.

## One card, but no saving

That leaves cost. Through the API, Nano costs $0.105 per million input tokens and $0.30 per million output tokens (VentureBeat). With four tokens read for every token written, the average price is (4 × 0.105 + 0.30) / 5 = $0.144 per million. For the hardware, I take as an order of magnitude the rental of an H100 SXM at Lambda, $4.89 an hour, or 4.89 × 730 ≈ $3,570 a month. The API only costs more than the card beyond 3,570 / 0.144 ≈ 24.8 billion tokens a month. A month has 2.63 million seconds, so that is about 9,400 tokens per second, day and night. With a second card for high availability, the threshold doubles to 49.6 billion. Now take 2,000 users who each send 50 requests of 3,000 tokens a day: 2,000 × 50 × 3,000 × 30 = 9 billion tokens a month, or $1,296 through the API. That is 2.8 times less than one card, and 5.5 times less than two.

```figure
file: fig-3.en.svg
caption: Monthly cost of Nano through the API and on rented H100s, by volume
scroll: The API line rises with volume, the card levels stay flat, and the crossing points appear one after the other.
steps:
- Through the API, cost follows volume: $0.144 per million tokens, with four tokens read for every token written.
- One H100 rented at $4.89 an hour costs $3,570 a month, whatever the traffic. The API only overtakes it beyond 24.8 billion tokens a month, or 9,400 tokens per second around the clock.
- With a second card for high availability, the level rises to $7,140 and the threshold to 49.6 billion tokens.
- With 2,000 users sending 50 requests of 3,000 tokens a day, volume stays at 9 billion tokens a month, or $1,296 through the API.
```

## The question to ask

*Why an open-weight model rather than an API, for this customer?*

Not for the price: at $0.144 per million tokens, Nano through the API stays cheaper than a single rented H100 as long as traffic stays below 24.8 billion tokens a month, about 9,400 tokens per second around the clock. The real reason is the boundary. Even through the EU endpoint billed at 1.1 times, the control plane (keys, billing, access) is not guaranteed to stay in the region, and stateful features are not available there. With the weights in-house, the customer lets no request leave its network, changes model version only when it decides to, and no provider can cut off access. Nano makes this choice realistic: 63.3 GB of weights fit on an 80 GB card, and two cards are enough for high availability. In return, operations (monitoring, audit log, content marking under the AI Act) fall to the customer, and a company with more than a billion dollars in annual revenue has to negotiate a commercial licence.

## What to take away

Nano does not make self-hosting cheaper, it makes it simpler: one server instead of a cluster. My calculation leaves out buying the hardware, staff time and the actual throughput of an H100 on this model, which I found in no source. These models are also previews. Finally, their licence (*Mistral 5 Ecosystem Open-Weight License*) is a modified MIT licence and not an open-source licence in the strict sense: hosts that sell the model as a service and large companies need a separate agreement. A customer who picks open weights to be independent therefore remains bound to Mistral by a contract.

## Sources

- [Mistral AI, Mistral 5 announcement (17 December 2026)](https://mistral.ai/news/mistral-5)
- [NemoChonk-Nano-95B-A7B-Preview model card, Hugging Face](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)
- [Mistral AI documentation: Mistral 5 Nano model](https://docs.mistral.ai/models/mistral-5-nano)
- [VentureBeat, "Mistral 5 surprises with Nano and Flash models…" (17 December 2026)](https://venturebeat.com/technology/mistral-5-surprises-with-nano-and-flash-models-that-outperform-its-prior-flagship-at-1-11-to-2-5-the-size-and-nano-runs-on-a-single-gpu)
- [TechCrunch, "Mistral takes aim at China's open AI dominance with two new models" (17 December 2026)](https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/)
- [Mistral AI documentation: deployment and self-deployment](https://docs.mistral.ai/inference/deployment)
- [Mistral AI documentation: regional inference](https://docs.mistral.ai/inference/regional-inference)
- [Mistral AI documentation: output marking and the AI Act](https://docs.mistral.ai/resources/ai-act-output-marking)
- [Hugging Face Transformers, quantization documentation](https://huggingface.co/docs/transformers/quantization/overview)
- [Lambda, on-demand GPU pricing](https://lambda.com/pricing)
