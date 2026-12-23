---
title: "A four-minute stall, and the health probe says all is well"
summary: "A flaw fixed in vLLM 0.35.0 stalled embeddings for 240 seconds while /health kept giving the same answer. The case shows what to monitor on a model server: the service delivered, route by route, and not only the process."
hook: "An AI server can keep its users waiting for four minutes while its health check says all is well: you have to monitor the service delivered, not only the machine."
category: "perspective"
date: "2026-12-08"
written: "2026-12"
readingMinutes: 6
course: "Déploiement on-prem et souveraineté"
courseSlug: "deploiement-on-prem-et-souverainete"
news:
  title: "One slow image URL sent to /pooling, no key, stalls every embedding request for minutes"
  source: "vLLM, GitHub security advisory"
  url: "https://github.com/vllm-project/vllm/security/advisories/GHSA-fvgp-xmvm-6fr7"
  date: "2026-12-08"
---

On 8 December 2026 the vLLM project, an open-source engine widely used to serve language models on one's own machines, released version 0.35.0 and a series of security advisories. One of them concerns servers for embeddings, the vectors that represent the meaning of a text and are used for document search. A single request, with no API key, pointing to an image hosted on a very slow server, was enough to block every other user. In the published test on version 0.34.0, two honest requests waited 240.6 s and 202.6 s. During all that time the health check answered 200, the code that means "all is well".

## A single worker in front of the GPU

Before reaching the model, an embedding request is prepared by a small thread pool, which holds only one thread by default. That thread was the one downloading the image, before even checking that the model accepts images. The 5 s timeout applied to each read, not to the total: a server that sends one byte every 4 s never triggers it. A silent server costs less, but it still costs: three attempts of 5, 20 and 80 s and two pauses of 1 and 4 s, so 5 + 20 + 80 + 1 + 4 = 110 s per request.

```figure
file: fig-1.en.svg
caption: Where embedding requests get stuck, and why the probe does not see it
scroll: The single worker becomes busy, the queue forms in front of it, and the probe goes past by another path.
steps:
- In normal conditions, each request goes through the preparation stage and then the GPU. An honest request takes a few hundredths of a second.
- One request points to a very slow image. The only worker waits for the download, and nothing reaches the GPU any more.
- The following requests pile up in front of it. One of them waited 240.6 s in the published test.
- The health probe queries /health, which does not go through this worker. It receives 200 for the whole duration of the stall.
```

## What a probe really measures

I am currently studying how to monitor a model deployed at a client's site. The chapter "LLMOps, from one trace to a safer release" of the FDE 101 guide (ajaypv, 2026) defines a metric by the question it answers: how does the system behave over time? It sorts signals into five groups: quality, reliability, performance, cost, safety. It asks for latencies per stage, at p50, p95 and p99 (p95 is the duration that 95% of requests do not exceed), and for a breakdown by route, because a global average can hide a part that is broken.

The `/health` probe does none of this. The vLLM documentation says so: it only checks that the server processes are alive. Yet Kubernetes, which manages the containers, uses it to decide on a restart (the liveness probe). By default it queries every 10 s, waits 1 s at most and restarts the container after 3 failures in a row.

A second advisory from the same day shows the opposite error. A request of about 1 MiB sent to certain rerankers, the models that reorder search results, blocked the event loop, the single thread that answers every HTTP request. This time `/health` waited 36.46 s, then the server recovered on its own. With the default settings, I calculate that the third failure falls at 3 × 10 + 1 = 31 s at the latest: Kubernetes would kill the container a few seconds before it recovered, and the model would have to be reloaded.

```figure
file: fig-2.en.svg
caption: Two stalls, and what a probe queried every 10 seconds sees
scroll: The long stall appears with a row of normal answers, then the short stall with three failures in a row.
steps:
- First advisory, embeddings are stalled for 240.6 s.
- The probe answers 200 every time. Kubernetes does nothing, and nobody is warned.
- Second advisory, the reranker is stalled for 36.5 s, 6.6 times less.
- Here the probe fails three times in a row. With the default settings, the container is restarted at 31 s at the latest, just before recovering on its own.
```

## The alert that would have fired

vLLM's metrics have a blind spot too. Its documentation states that end-to-end latency is recorded when the request completes, and that queue time starts when the engine receives it. I infer, without having tested it, that a request stuck before the engine appears neither in the latency nor in the queue for as long as the stall lasts.

So we have to count what is not finished. Little's law links the number of requests in progress L, the arrival rate λ and the time spent W: L = λ × W. Take 5 requests per second (my assumption) and 0.05 s each: L = 0.25. If nothing comes out any more, L grows by 5 per second. A threshold of 50, 200 times the normal level, is crossed in 10 s. At 240 s, 1,200 requests are waiting.

```figure
file: fig-3.en.svg
caption: Requests in progress during the stall, for 5 arrivals per second, and the moment each signal reacts
scroll: The line of waiting requests climbs, then the signals appear, from the latest to the earliest.
steps:
- Nothing comes out and 5 requests arrive every second. After 240 s, about 1,200 requests are waiting.
- Latency is only recorded when the request ends. This metric shows the problem once it is over.
- A real test request every 15 s, with a 5 s timeout, fails twice in a row within 35 s at most.
- The number of requests in progress, counted at the gateway, crosses the threshold of 50 after 10 s.
```

## The question to ask

*What should be monitored in production, and with which alerts?*

First the service delivered, route by route: a real embedding request and a real generation every 15 s, with a 5 s timeout and an alert after two failures, which bounds detection at 15 + 15 + 5 = 35 s. Then saturation: requests in progress counted at the gateway, waiting requests and KV cache usage in vLLM, with a threshold derived from L = λ × W. Then performance, at p95 and per stage: time to first token (TTFT) and time between two tokens, compared with their usual level. I add errors and restarts, because another advisory of 8 December describes a 180-byte request that gets the server killed for lack of memory, in a 6 GiB container. Quality is tracked separately, on a graded sample, because no latency measurement reveals it. Finally, I set the urgency from an error budget: 99.9% availability over 30 days allows 43.2 minutes of downtime, and a single 240.6 s stall uses 9.3% of it.

## What monitoring does not fix

An alert shortens the outage, it does not prevent it. The fix is version 0.35.0, and a list of allowed domains for images, off by default, reduces exposure. A closed network is not an obvious guarantee: a firewall that drops packets without answering could look like the silent server at 110 s, which I have not checked. My thresholds also depend on assumed traffic, and must be recomputed with the real rate of each route. What I take away fits in one rule: a probe only proves the path it takes.

## Sources

- [vLLM, advisory GHSA-fvgp-xmvm-6fr7: embedding stall (8 December 2026)](https://github.com/vllm-project/vllm/security/advisories/GHSA-fvgp-xmvm-6fr7)
- [vLLM, advisory GHSA-jpvv-4c84-3hx8: Jina reranker stall (8 December 2026)](https://github.com/vllm-project/vllm/security/advisories/GHSA-jpvv-4c84-3hx8)
- [vLLM, advisory GHSA-6gwm-4grm-wq99: out-of-memory kill (8 December 2026)](https://github.com/vllm-project/vllm/security/advisories/GHSA-6gwm-4grm-wq99)
- [vLLM, release notes](https://github.com/vllm-project/vllm/releases)
- [ajaypv, FDE 101, chapter "LLMOps, from one trace to a safer release" (2026)](https://github.com/ajaypv/fde101)
- [vLLM, documentation: deployment on Kubernetes](https://docs.vllm.ai/en/latest/deployment/k8s.html)
- [vLLM, documentation: production metrics](https://docs.vllm.ai/en/latest/usage/metrics.html)
- [vLLM, documentation: metrics design](https://docs.vllm.ai/en/latest/design/metrics.html)
- [Kubernetes, documentation: probes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)
