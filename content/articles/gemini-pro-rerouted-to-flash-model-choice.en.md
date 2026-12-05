---
title: "Same name, different model: Google reroutes Gemini 2.5 Pro to a Flash"
summary: "Since December 1, calls to gemini-2.5-pro are served and billed by Gemini 3.8 Flash. A good occasion to work through the choice between a small and a large model, with the cost arithmetic."
hook: "Since December 1, the same model name at Google leads to a model from a lighter range: choosing a model well means measuring it on your own cases, not trusting its label."
category: "perspective"
date: "2026-12-01"
written: "2026-12"
readingMinutes: 5
course: "API LLM et function calling"
courseSlug: "api-llm-et-function-calling"
news:
  title: "Gemini 2.5 Pro deprecated: requests route to Gemini 3.8 Flash"
  source: "Google, Gemini API changelog"
  url: "https://aistudio.google.com/docs/changelog"
  date: "2026-12-01"
---

The Gemini API changelog states it under December 1, 2026: requests sent to `gemini-2.5-pro` are now routed to `gemini-3.8-flash` and billed at that model's rates. Google had announced it on November 2. The model is not switched off: a program that calls it still gets answers, but they come from another model, from the Flash range, the one Google positions on speed and cost. `gemini-2.5-flash` meets the same fate and slides to `gemini-3.5-flash-lite`.

## A model name is a pointer

In an LLM API, the `model` field is a plain string. The provider decides what it points to. Here, three things change without a single line of my code moving: the price, the behaviour, and part of the technical contract. Google's migration guide asks you to replace `thinking_budget` (a budget of thinking tokens) with `thinking_level` (a level: low, medium or high, medium by default), to remove `temperature`, `top_p` and `top_k`, and to drop prefilled model turns. On the function calling side, every tool response must carry its `call_id` and its `name`.

```figure
file: fig-1.en.svg
caption: The same model name, before and after December 1, 2026 (price per million tokens)
scroll: The arrow leaving the code moves from Gemini 2.5 Pro to Gemini 3.8 Flash, then the list of affected settings appears.
steps:
- Until November 30, the string "gemini-2.5-pro" really means Gemini 2.5 Pro, at $1.25 per million input tokens and $10 per million output tokens.
- Since December 1, the same string is served by Gemini 3.8 Flash and billed at its rates. The code has not changed by a single line.
- The contract, however, has changed. The thinking budget becomes a level, sampling settings must be removed, prefilled turns are rejected.
```

The Mistral documentation, which I am studying at the moment, warns about this risk in its prompting guide: from one lab to another, and even after a simple update, a model's behaviour can change and a stable prompt can be affected.

## Small or large: the rule from the course

The syllabus of the course "Getting Started with Mistral" (DeepLearning.AI, Sophia Yang, updated in 2025) gives a short rule for choosing a model. First classify the task: simple (a classification), medium (writing an email) or advanced (writing code). Then look at the speed requirement. Mistral's model comparison page completes the list of criteria: pricing, general performance, features, context size, licensing.

The price can be computed. An API bills per token, the model's unit of text (a fragment of a word), with one rate for input and another, higher, for output:

cost of a request = (input tokens × input price + output tokens × output price) / 1,000,000

At Mistral today, Small 4 costs $0.15 and $0.60 per million tokens, Large 4 costs $0.70 and $2.10. For a request with 2,000 input tokens and 500 output tokens, that gives $0.0006 with the small one and $0.00245 with the large one, or $0.60 against $2.45 per 1,000 requests. The ratio is 4.

## The arithmetic, step by step, on the Gemini case

I take the same typical request with Google's rates. Gemini 2.5 Pro cost $1.25 and $10 per million tokens (prompts under 200,000 tokens). Gemini 3.8 Flash costs $0.75 and $3.75 through December 31, 2026, then $1.50 and $7.50 from January 1, 2027.

- 2.5 Pro: 2,000 × 1.25 + 500 × 10 = 7,500, divided by one million: $0.0075, or $7.50 per 1,000 requests.
- 3.8 Flash in December: 2,000 × 0.75 + 500 × 3.75 = 3,375, or $3.38 per 1,000 requests (−55%).
- 3.8 Flash in January: 2,000 × 1.50 + 500 × 7.50 = 6,750, or $6.75 per 1,000 requests (−10%).

```figure
file: fig-2.en.svg
caption: Cost of 1,000 requests with 2,000 input tokens and 500 output tokens, depending on which model answers
scroll: Three bars appear in turn, the old bill, the December one, then the January one, which climbs back almost to the starting level.
steps:
- With Gemini 2.5 Pro, 1,000 requests cost $7.50. The 500 output tokens weigh twice as much as the 2,000 input tokens.
- In December, Gemini 3.8 Flash is at an introductory rate. The same load costs $3.38, which is 55% less.
- In January, Flash prices double. The bill climbs back to $6.75 and the lasting saving is only 10%.
```

This calculation assumes that the new model produces as many tokens as the old one. But thinking tokens, the ones the model writes to reason before answering, are billed as output, and Google states that 3.8 Flash can use more of them on long tasks: it moves in small steps and checks its work. The threshold can be computed. At the January rate, the bill is back at $0.0075 when 0.003 + n × 0.0000075 = 0.0075, so n = 600 output tokens. It only takes 100 more tokens per request, or 20%, for the saving to vanish. At the December rate, it would take 1,600.

```figure
file: fig-3.en.svg
caption: Cost of 1,000 requests (2,000 input tokens) as a function of output tokens, thinking included
scroll: Two straight lines rise with the number of output tokens and end up crossing the dashed line of the old bill.
steps:
- The dashed line is the old bill, $7.50 per 1,000 requests with 500 output tokens. It is the level not to exceed.
- At the December rate, each output token costs little. At 500 tokens, the bill is $3.38, far below the line.
- At the January rate, the line starts higher and rises twice as fast. At 500 tokens, it is already at $6.75.
- The lines cross the old bill at 1,600 tokens in December and at 600 tokens in January. If the model thinks a little more, the saving is lost.
```

## What the price does not say

The price says nothing about quality. Google presents 3.8 Flash as its most capable Flash model, but the page I read gives no figure comparing it with 2.5 Pro. The measurement therefore falls to whoever calls the API: replay a set of labelled cases drawn from your own usage, before and after the switch, and compare accuracy, cost and latency. I also note that "small" and "large" are read within one generation: a recent light model can replace an older large one, and that is the bet Google is making here for all its customers at once.

## The question to ask

*How do you choose between a small and a large model?*

I start from the task, as the DeepLearning.AI course does: classification or extraction go to the small model, writing to the medium one, code and multi-step reasoning to the large one, and a speed constraint pushes towards the small one. I then put a number on the gap with the per-token cost formula: for 2,000 input tokens and 500 output tokens, Mistral Small 4 comes to $0.60 per 1,000 requests and Large 4 to $2.45, four times more. Finally I measure both models on the same set of labelled cases and keep the smallest one that clears the accuracy threshold I set, counting the real output tokens, thinking included. The right indicator is the cost per successful task, that is the cost of a request divided by the success rate, plus the cost of an error when it reaches production. And I redo the measurement at every model change, including when the name in my code stays the same, as with `gemini-2.5-pro` since December 1.

## Sources

- [Google, Gemini API changelog (entries of November 2 and December 1, 2026)](https://aistudio.google.com/docs/changelog)
- [Google, Gemini API deprecation schedule](https://aistudio.google.com/docs/deprecations)
- [Google, Gemini API pricing](https://aistudio.google.com/docs/pricing)
- [Google, what's new and migration to Gemini 3.8 Flash](https://aistudio.google.com/docs/whats-new-gemini-3.8?generate-content=true)
- [UsagePricing, record of Gemini 2.5 Pro rates before the switch](https://www.usagepricing.com/blueprint/activity/google-gemini-2026-11-02-gemini-25-pro-flash-deprecation)
- [DeepLearning.AI, Getting Started with Mistral (Sophia Yang)](https://www.deeplearning.ai/short-courses/getting-started-with-mistral/)
- [Mistral AI, documentation (prompting guide, limits)](https://docs.mistral.ai/)
- [Mistral AI, model comparison and pricing](https://docs.mistral.ai/inference/model-selection)
