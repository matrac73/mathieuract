---
title: "Wait two hours, pay 30% less: the price of delay in an LLM API"
summary: "OpenAI now sells answers deferred by two or eight hours at a 30 to 40% discount; batch processing as described in Mistral's documentation explains where that discount comes from and what it weighs in a bill."
hook: "When you accept that an AI answers in a few hours instead of right away, the provider can run it during quiet hours, and the bill drops by 30 to 50%."
category: "perspective"
date: "2026-11-17"
written: "2026-11"
readingMinutes: 5
course: "API LLM et function calling"
courseSlug: "api-llm-et-function-calling"
news:
  title: "Background completion windows: two-hour and eight-hour windows in the Responses API"
  source: "OpenAI"
  url: "https://developers.openai.com/api/docs/changelog"
  date: "2026-11-17"
---

## What happened

On 17 November 2026, OpenAI opened "completion windows" in public beta in its Responses API. The developer sends the request in the background and picks a delay: two hours or eight hours. In exchange, token prices drop by 30% for two hours and by 40% for eight hours compared with the standard rate. On the same day, OpenAI announced that its new models would no longer offer the older discounted mode, Flex.

In practice, you add `background: true` and `background_options.completion_window: "2h"` or `"8h"` to the request. The guide states that the answer cannot be streamed word by word, that you collect it through a webhook or by polling the API, and that the service retries the request by itself when capacity is short.

## The notion: batch processing

This is a variant of a notion I am studying at the moment: batch processing. I rely on the "Batch Processing" page of Mistral AI's documentation (2026). It defines it as asynchronous inference on large workloads, at a 50% discount. Asynchronous means that you do not wait for the answer while keeping the connection open.

The procedure takes three moves. You write a file in which each line is a complete request, with a `custom_id` identifier to find its answer later. You upload the file and create a job. You come back for the results file once the job is done. The documentation adds that processing speed "may be adjusted based on current demand", that a job expires after 24 hours by default (`timeout_hours`), and that batches do not count against real-time rate limits.

So the customer is not selling volume to the provider. They are selling flexibility: the right to choose when the computation happens.

```figure
file: fig-1.en.svg
caption: The longer the delay you accept, the cheaper the token.
scroll: The bars appear one by one, from the immediate answer to the batch processed within the day, each shorter than the last.
steps:
- An ordinary request gets its answer within seconds. It pays the standard rate, taken here as the 100% reference.
- At OpenAI, accepting an answer within two hours brings the token price down to 70% of the standard rate.
- With an eight-hour window, the price falls to 60%.
- Mistral's batch, which expires after 24 hours by default, costs 50%. The discount follows the delay you concede.
```

## The calculation for 100,000 documents

The bill of an LLM API follows a simple formula:

cost = N × (t_in × p_in + t_out × p_out) × (1 − discount)

where N is the number of requests, t the number of tokens read and written per request, and p the price per token.

Take mail sorting: 100,000 documents a day, to be filed into about ten categories. I assume 800 input tokens (300 of instructions, 500 of document) and 20 output tokens (a small JSON object). That makes 80 million tokens read and 2 million written per day.

Prices are those of Mistral's pricing page, read on 4 December 2026. With Mistral Large 4 ($0.70 and $2.10 per million input and output tokens): 80 × 0.70 + 2 × 2.10 = $60.20 per day. With Mistral Small 4 ($0.15 and $0.60): 80 × 0.15 + 2 × 0.60 = $13.20. In batch, at half price: $6.60. If you also cut the instructions from 300 to 100 tokens, input drops to 60 million tokens: (60 × 0.15 + 1.20) ÷ 2 = $5.10.

```figure
file: fig-2.en.svg
caption: Four successive decisions divide the daily bill by twelve.
scroll: Four horizontal bars stack up, each clearly shorter than the one before.
steps:
- With the large model and an immediate answer, the 100,000 documents cost $60.20 per day.
- The small model is often enough for classification. The price falls to $13.20, which is 4.6 times less. This is the strongest lever.
- Nobody is waiting for these answers to the second. Batch processing halves the cost again, to $6.60.
- Instructions cut from 300 to 100 tokens shrink the input by a quarter. We end up at $5.10 per day.
```

Throughput also shows why batch is the right tool. 100,000 documents a day is 100,000 ÷ 86,400 ≈ 1.2 requests per second on average, and 82 million ÷ 1,440 ≈ 57,000 tokens per minute. In real time, you have to smooth that flow to stay under both limits, which Mistral enforces independently. In batch, you upload a single file: the known limitations page sets the ceiling at precisely 100,000 requests per batch.

## Why delay is worth a discount

Neither OpenAI nor Mistral details its calculation. Here is my reading. A provider sizes its fleet of graphics processors (GPUs) for the peak of immediate requests. The rest of the time, part of those machines sits idle although they are already paid for. A request that tolerates a delay can be slipped into those troughs. Its marginal cost is low, and the provider can sell it for less without losing money.

```figure
file: fig-3.en.svg
caption: Deferred requests occupy the capacity that real time leaves free.
scroll: The load curve of a day is drawn, the unused capacity turns grey, then the night troughs fill in orange.
steps:
- Immediate requests follow the rhythm of users. Load rises during the day and falls at night. The fleet is sized for the peak.
- All the space between the curve and installed capacity corresponds to paid GPUs that compute nothing.
- A request that agrees to wait can be placed in the troughs. The longer the delay granted, the more troughs the provider has to fit it in.
- The fleet does not change, but it sells more tokens. Part of that gain is handed back to the customer as a discount.
```

This reading fits the price scale: two hours leave little room to move the computation, eight hours allow waiting for the night, twenty-four hours cover a full cycle. It also fits two details of OpenAI's guide: deferred requests share a separate rate limit with the Batch API, and they are retried automatically when capacity is short.

The discount has a price of its own. No streaming, so no use in front of a user. A targeted delay, not a latency guaranteed to the second. And, at OpenAI, standard requests cannot reuse the prompt cache created by these deferred requests. Finally, the formula says nothing about quality: a small model at $5 a day that picks the wrong category one time in five costs more than it seems.

## The question to ask

*How do you reduce the cost of classifying 100,000 documents a day?*

I start by writing the formula: cost = N × (input tokens × input price + output tokens × output price), then I pull the levers in order of effect. The first is model choice: at 800 tokens read and 20 written per document, moving from Mistral Large 4 to Mistral Small 4 brings the day down from $60.20 to $13.20, provided accuracy is checked on a set of labelled examples. The second is batch processing, since a classification does not need to answer within a second: a 50% discount at Mistral, so $6.60, and the batch does not consume real-time rate limits. The third is prompt length, because input accounts for 91% of the bill here: instructions of 100 tokens instead of 300 lead to $5.10, about $0.05 per 1,000 documents. If a batch delay is too long, OpenAI's two-hour and eight-hour windows offer a compromise at 30 and 40% off. In every case, I report cost per 1,000 documents, accuracy and delay together, because lowering one without looking at the other two proves nothing.

## Sources

- [OpenAI, API changelog, entry of 17 November 2026](https://developers.openai.com/api/docs/changelog)
- [OpenAI, "Background mode" guide, section on discounted completion windows](https://developers.openai.com/api/docs/guides/background)
- [Mistral AI, "Batch Processing" documentation](https://docs.mistral.ai/inference/batch-processing)
- [Mistral AI, pricing page](https://docs.mistral.ai/inference/pricing)
- [Mistral AI, documentation (known limitations, rate limits)](https://docs.mistral.ai/)
