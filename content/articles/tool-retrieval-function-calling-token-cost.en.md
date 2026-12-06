---
title: "A hundred tools in every request: Gemini now loads only the one it uses"
summary: "Google lets Gemini search a tool library instead of receiving every schema on every request. Counting tokens shows what function calling costs, and when a plain structured output is enough."
hook: "Every tool handed to an AI is an instruction sheet re-read and billed on each request; since November, Google loads only the one in use, which can halve the bill when tools are many."
category: "perspective"
date: "2026-11-19"
written: "2026-11"
readingMinutes: 5
course: "API LLM et function calling"
courseSlug: "api-llm-et-function-calling"
news:
  title: "Tool retrieval (Preview): the Interactions API loads function schemas on demand"
  source: "Google, Gemini API documentation"
  url: "https://aistudio.google.com/docs/tool-retrieval"
  date: "2026-11-19"
---

On 19 November 2026, Google added a preview feature called tool retrieval to its Gemini API. Until then, a program that gave a model a hundred tools sent the full description of all hundred on every request. Now a tool can be marked `defer_loading: true`: the model sees only its name and a summary, and loads the full description only when it decides to use it. Google gives two reasons: large tool libraries use tens of thousands of tokens per request, and the model picks less accurately as the list of candidates grows.

## What a function call is

Function calling is a notion I am currently studying in the Mistral AI documentation ("Function Calling" guide, 2026). The guide splits it into five steps. The developer declares the tools. The user asks a question. The model produces a function name and its arguments. The developer runs the function. The model writes the answer from the result. The guide stresses one point: the model runs nothing. Its job is to determine the right function, spot any missing information and generate the arguments.

For the model to know a function, we describe it with a JSON schema: its name, its description, its parameters and which ones are required. That schema is text placed in the request, so it is counted in tokens, the unit of text the model reads and the API bills. In Mistral's example, a short system message, a one-line question and two single-parameter tools already add up to 94 input tokens, then 30 output tokens for the `retrieve_payment_status` call with the argument `T1001`. Mistral's limits page says it plainly: tool descriptions are included in the token count, and a request accepts at most 128 tools.

Structured output is a different matter. We supply the schema of the expected answer in `response_format`, and the model returns a JSON object that matches it. There is no choice of action, no execution and no second call.

```figure
file: fig-1.en.svg
caption: A structured output takes one call, a function call takes at least two
scroll: The loop at the bottom fills in arrow by arrow, down to the final answer in orange.
steps:
- For a structured output, the code sends the text and the schema of the answer. The model returns a matching JSON object. One round trip.
- For a function call, the code sends the question and the schemas of every tool. The model replies with a function name and arguments, not with an answer.
- The code runs the function itself, then sends the result back to the model, along with the tool schemas once more.
- The model then writes the final answer. It took at least two calls, and the schemas were read and billed on each.
```

## The cost, step by step

Let B be the context outside tools (instructions and conversation), N the number of tools and s the average size of a schema. With static loading, each call to the model reads:

input = B + N × s

I take B = 2,000 tokens and s = 150 tokens for a realistic tool with several described parameters. These are my assumptions, not Google's figures. With N = 128, Mistral's maximum: 2,000 + 128 × 150 = 21,200 tokens. Nine tenths of the request are instruction sheets, only one of which will be used.

With deferred loading, Google's documentation spells out the billing. A deferred tool weighs only its name and summary, which I estimate at d = 20 tokens. Each search triggers one extra model call, billed at the input rate. If the model loads k schemas:

input = 2 × (B + N × d) + k × s

With k = 1: 2 × (2,000 + 2,560) + 150 = 9,270 tokens, which is 56% less. At the `gemini-4-hydrogen` rate of $1.50 per million input tokens, 1,000 requests go from $31.80 to $13.91.

```figure
file: fig-2.en.svg
caption: Tokens read by the model for one request, with 128 tools of 150 tokens each
scroll: Under the long bar of static loading, the two short bars of deferred loading appear, then the total in orange.
steps:
- When everything is sent, the model reads 2,000 tokens of context and 19,200 tokens of schemas. The request is 21,200 tokens, almost all of it instruction sheets.
- With deferred loading, a first call holds only the names and summaries of the 128 tools, 2,560 tokens. The model searches it for the useful tool.
- A second call adds the single loaded schema, 150 tokens. The two calls total 9,270 tokens, 56% less.
```

The extra call has a fixed price: the context is read twice. The two formulas cross when N × (s − 2d) = B + k × s, so N = 2,150 / 110, about 20 tools. With 10 tools, static costs 3,500 tokens and deferred 4,550. My calculation lands on the threshold Google gives in its documentation, which keeps static loading for "fewer than 20 stable tools".

```figure
file: fig-3.en.svg
caption: Input tokens per request against the number of declared tools (B = 2,000, s = 150, d = 20, k = 1)
scroll: A steep line climbs with the number of tools, a flatter one starts higher, and an orange dot marks where they cross.
steps:
- With static loading, each tool adds 150 tokens to every call. At 128 tools, the request reaches 21,200 tokens.
- With deferred loading, each tool adds only 40 tokens, but the line starts higher because the context is read twice. At 128 tools, it reaches 9,270 tokens.
- The two lines cross at about 20 tools. Below that, sending everything is cheaper. Above it, the gap widens with each tool added.
```

## What the calculation leaves out

This count ignores caching. Google bills tokens it has already seen at $0.075 per million on this model, twenty times less than the normal rate. A block of 19,200 tokens of schemas that is identical from one request to the next can therefore cost very little in dollars when it is served from the cache. It still takes up room in the context window, and Google's second argument, the drop in selection accuracy as the list grows, does not depend on price. Google gives no figure on that point: it has to be measured on one's own tools. Another limit noted in the documentation: a loaded schema stays in the context until the end of the conversation.

What I take away above all is that giving a model a tool is not free. Each declared tool is text the model re-reads on every turn.

## The question to ask

*When should you use function calling rather than a structured output?*

I use function calling when the model has to decide on an action and its result has to come back to the model: querying a database it cannot reach, choosing between several functions, chaining calls. That is a loop of at least two calls, and the tool schemas are re-read on each: with 128 tools of 150 tokens, 19,200 tokens per call. I use a structured output when the answer itself is the data, for instance a classification or an extraction: a single call, a schema in `response_format`, and my own code decides what happens next. Mistral then recommends a custom schema over JSON mode, because JSON mode guarantees valid JSON but not adherence to a specific schema. Forcing a tool to get JSON is still possible, but `tool_choice: "any"` forces a call without guaranteeing which one, so I only do it with a single declared tool. And if function calling is required with more than about twenty tools, I defer the loading of the schemas.

## Sources

- [Google, Gemini API documentation: Tool retrieval](https://aistudio.google.com/docs/tool-retrieval)
- [Google, Gemini API changelog (19 November 2026 entry)](https://aistudio.google.com/docs/changelog)
- [Google, Gemini API pricing](https://aistudio.google.com/docs/pricing)
- [Mistral AI, documentation](https://docs.mistral.ai/)
- [Mistral AI, Function Calling guide](https://docs.mistral.ai/inference/conversations/function-calling)
- [Mistral AI, known limitations (function calling, JSON mode)](https://docs.mistral.ai/resources/known-limitations)
