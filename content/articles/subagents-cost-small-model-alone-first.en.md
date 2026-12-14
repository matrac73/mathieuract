---
title: "Subagents: the small model alone costs twenty times less"
summary: "OpenRouter measures what an orchestrator gains by delegating reading to cheaper models: 77% saved, yet a small model alone does just as well for twenty times less."
hook: "Having a large AI direct small ones cuts the bill by four, but in OpenRouter's test the small AI on its own answers just as well, for twenty times less money."
category: "perspective"
date: "2026-12-09"
written: "2026-12"
readingMinutes: 5
course: "Agents et évaluation"
courseSlug: "agents-et-evaluation"
news:
  title: "Subagents: How They Work and When They Save Money"
  source: "OpenRouter"
  url: "https://openrouter.ai/blog/tutorials/subagents/"
  date: "2026-12-09"
---

On December 9, OpenRouter, a service that gives access to models from several providers through one interface, published a tutorial on a tool still in beta: subagents. A large model, the orchestrator, hands the reading of web pages to cheaper models, then writes the answer. The post puts numbers on the gain for one specific task, and its last row of results is the most instructive: the small model, with no orchestrator, completes the same task for twenty times less.

## What was measured

The task is to answer ten questions with exact answers, drawn from five documentation pages, and a script grades the answers. Four setups are compared, three runs each, on November 19, 2026:

- Claude Sonnet 5.5 alone: $0.087 per task, 6.8 s;
- Sonnet 5.5 delegating to Claude Haiku 5.5 workers: $0.020, 14.4 s;
- Sonnet 5.5 delegating to DeepSeek V4.1 Flash workers: $0.017, 13.7 s;
- Haiku 5.5 alone: $0.0044, 6.3 s.

All four score ten out of ten on every run.

```figure
file: fig-1.en.svg
caption: A single model reading all five pages, or an orchestrator reading only the answers of five workers
scroll: On the left, one model receives the five pages; on the right the orchestrator and its five readers appear, then the answers travel up in orange.
steps:
- Simple setup. Sonnet 5.5 fetches the five pages and reads them itself. All that text enters its context, 33,791 input tokens.
- Delegated setup. Sonnet becomes the orchestrator. It writes five task descriptions, one per page, and each Haiku 5.5 reads its page in a fresh context.
- Only each worker's final text travels back. The orchestrator now reads just 4,118 tokens, 88% less.
- The bill drops from $0.087 to $0.020, but the duration doubles, from 6.8 s to 14.4 s, because the orchestrator waits for its workers.
```

## The notion: orchestrator and workers

This setup is one of the five patterns Anthropic describes in "Building effective agents" (2024), a text I am studying at the moment. It separates two families. A workflow is a system where calls to the model and to tools follow a path written in code. An agent is a system where the model directs its own process and its own tool usage. The orchestrator-workers pattern sits between the two: a central model breaks the task down, delegates the pieces and synthesizes the results. The text reserves it for tasks whose subtasks cannot be predicted. That is what sets it apart from parallelization, where the split is fixed in advance.

Above all, the text sets a starting rule: look for the simplest solution possible, and add complexity only when it demonstrably improves the outcome. It gives the reason: an agentic system trades latency and cost for better task performance. That trade is to be measured, not assumed.

## The arithmetic, step by step

The cost of a call is, to first order, a number of tokens times a price. Sonnet 5.5 charges $2 per million input tokens, Haiku 5.5 charges $0.10.

Sonnet alone reads 33,791 tokens: 33,791 × $2 / 1,000,000 ≈ $0.068. Reading therefore accounts for 78% of the $0.087 task.

With delegation, reading moves to Haiku's rate: OpenRouter puts the workers' share at about $0.0045. The orchestrator remains. It now reads only 4,118 tokens ($0.008), but it has to write five task descriptions and the final answer, and its share reaches about $0.015. Total: $0.020, which is 77% less. The duration, however, doubles.

Haiku alone reads the same 33,791 tokens: 33,791 × $0.10 / 1,000,000 ≈ $0.0034, and $0.0044 in total. The ratio is 0.087 / 0.0044 ≈ 20 against Sonnet alone, and 0.020 / 0.0044 ≈ 4.5 against the delegated setup. At 10,000 tasks a day, that is $870, $200 or $44.

```figure
file: fig-2.en.svg
caption: Cost per task of the three setups, at equal score
scroll: The cost bars appear one by one, from longest to shortest, the last one in orange.
steps:
- Sonnet alone costs $0.087 per task. Reading 33,791 tokens at $2 per million makes up $0.068 of it, close to four fifths.
- With delegation, reading drops to $0.10 per million. The five Haiku workers cost about $0.0045 altogether.
- The orchestrator still has to be paid. Writing five briefs and the final answer costs it $0.015, three quarters of the $0.020.
- Haiku alone does the whole task for $0.0044 in 6.3 s. The score is the same, ten out of ten.
```

Anthropic's rule applies word for word. The added complexity was supposed to buy performance, yet the score is identical everywhere: it buys nothing, and costs 4.5 times more money and twice the time of the simplest solution. Besides, the subtasks were predictable: five known pages, one reading per page. A loop written in code would have been enough. OpenRouter shows it without meaning to: given no instructions, Sonnet sent everything to a single worker (ten questions, five addresses), for $0.016 and 15.0 s. When the model decides the split, the path changes with the prompt.

## What the test does not say

Thirty right answers out of thirty do not prove the setups are equal. With zero failures in n trials, the 95% upper bound on the error rate is about 3/n, 10% here, and even then these are the same ten questions repeated three times. The questions are value lookups in a text, an easy task for a small model. OpenRouter says so: delegation pays when the main model has to be large for planning or reasoning, and a large volume of reading sits underneath.

The post also flags a trap that weighs more than the architecture. One documentation page in raw HTML was about 250,000 tokens, or $0.17 for a single question. The same page in Markdown was read for less than $0.001. What a tool returns to the model matters as much as the model reading it.

## The question to ask

*When is an agent justified rather than a workflow?*

An agent is justified when you cannot predict the number of steps or write the path in code, and when a test shows it does better than the simpler solution. So I start with a single call, using the smallest plausible model, on a set of automatically graded cases. In OpenRouter's test, that starting point gives ten out of ten for $0.0044 and 6.3 s: there is nothing to improve, so nothing to complicate. If the small model failed and the split were still known in advance, as here with one page per reader, I would write a workflow: chaining or parallelization, with a fixed path and a predictable cost. I would let the model decide the split only if the subtasks depend on the input, accepting the measured price: here 4.5 times the cost and twice the latency of the model alone. And I would set a step budget, because a path decided by the model varies from one run to the next.

## Sources

- [OpenRouter, "Subagents: How They Work and When They Save Money", December 9, 2026](https://openrouter.ai/blog/tutorials/subagents/)
- [Anthropic, "Building effective agents", 2024](https://www.anthropic.com/engineering/building-effective-agents)
- [Releasebot, OpenRouter release notes](https://releasebot.io/updates/openrouter)
