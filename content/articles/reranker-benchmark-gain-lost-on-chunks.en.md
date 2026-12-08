---
title: "A reranker gains 21 points on the benchmark and loses 12 inside a full RAG system"
summary: "A study posted on 30 November 2026 measures two rerankers on a public benchmark and then inside a full RAG system, where the cross-encoder does worse than the initial order. The mechanism, the cost per pair, and what to measure."
hook: "Having a second model re-read the passages an AI has retrieved often improves their order, but a study shows it can also make it worse: you have to check it on your own documents."
category: "perspective"
date: "2026-11-30"
written: "2026-11"
readingMinutes: 6
course: "RAG en production"
courseSlug: "rag-en-production"
news:
  title: "Conflict-Aware Retrieval-Augmented Generation: Knowledge Conflict Detection, Reranking, and Adaptive Context Selection"
  source: "arXiv"
  url: "https://arxiv.org/abs/2611.41367"
  date: "2026-11-30"
---

## What happened

On 30 November 2026, Alaa Zahweh, Hadi Hasan and Ali Chehab posted on arXiv the description of a RAG system (retrieval-augmented generation): before answering, the model receives passages retrieved from a base of PDF documents. Among other things, they add two rerankers, that is, two models whose job is to reorder the retrieved passages before they are handed to the model that writes the answer.

They measure them twice. On a public ranking benchmark, TREC-DL, both rerankers gain about 21 points. Inside their own system, one of the two does worse than having no reranker at all. Reranking is a notion I am studying at the moment, and this gap is exactly what the RAG lesson of the FDE 101 guide (ajaypv's GitHub repository, 2026) asks you to watch for.

## Two ways of reading, two costs

The guide contrasts two ways of reading. An embedding model reads the query and the document separately: each passage is turned into a vector once and for all, at ingestion, and at query time all that remains is to encode the query and compare vectors. This is the bi-encoder. A cross-encoder reranker reads the query and the candidate together:

question + candidate passage → relevance score

It can therefore look at how the words of one answer the words of the other, which a single vector per passage has flattened. The price is that nothing can be computed in advance: it takes one pass of the model per (query, passage) pair, so N passes for N candidates.

The study lets us put a number on that price. Its cross-encoder, bge-reranker-base, runs on a laptop processor, with no graphics card. Reranking 100 passages takes a median of 14.5 s, that is 14.5 / 100 = 0.145 s per pair. The benchmark collection holds 8.8 million passages. Re-reading all of it for a single question would take 8.8 M × 0.145 s ≈ 1.28 million seconds, about 15 days. The guide puts it this way: "A cross-encoder cannot economically search the entire corpus one passage at a time." Hence the two-stage design: a fast search selects a few dozen candidates, and the reranker re-reads only those.

```figure
file: fig-1.en.svg
caption: The reranker reads every query-passage pair, so it can only re-read a short list
scroll: The collection appears on the left, then the candidate list, then the reranker and its cost, and finally the cost of re-reading the whole collection.
steps:
- The TREC-DL benchmark collection holds 8.8 million passages. No model can read them one by one for every question.
- A fast first stage, here BM25, keeps 100 of them. It compares words or vectors computed in advance.
- The reranker reads the question with each of the 100 candidates. At 0.145 s per pair on a laptop, that is 14.5 s, and only the best remain.
- Applied to the whole collection, the same reranker would take 8.8 M × 0.145 s, about 15 days for a single question.
```

This design has a limit the guide repeats: the reranker cannot bring back a passage the first stage did not keep. If the right passage ranks 83rd and 40 candidates are passed on, it will never see it.

## What the benchmark measures, and what it does not

On TREC-DL (97 queries), the first stage is BM25, a word-based search. The metric is nDCG@10, a score out of 100 that rewards relevant passages placed high in the first ten. BM25 alone scores 49.1. With 100 candidates reranked, the cross-encoder reaches 70.6 and so does the second reranker. That second reranker is an LLM, gpt-4o-mini, which is given the whole list and returns an order (list-wise reranking). MRR (mean reciprocal rank) tells the same story: the guide defines it as the average of 1 / rank of the first relevant result, and it goes from 67.5 to 85.2 out of 100.

The size of the list matters. With 20 candidates instead of 100, the cross-encoder stops at 62.3, but it answers in 3.7 s instead of 14.5 s. This is the trade-off the guide describes: a list that is too short costs recall, a list that is too long costs latency.

Then comes the full system: 200 synthetic PDFs split into 860 chunks of at most 1,000 characters, a vector search that keeps 20 of them, then the first 5 given to the model, over 500 questions. Without a reranker, the chunk that holds the answer is among those 5 for 89.0% of questions. After the cross-encoder, 76.8%. After the list-wise reranker, 96.0%. The cross-encoder therefore loses 12.2 points where it gained 21 on the benchmark, and answer accuracy follows. On the base where the three orders are compared, the one that holds contradictory versions of the documents, it is 62.8% without a reranker, 54.0% with the cross-encoder, 65.6% with the list-wise reranker.

```figure
file: fig-2.en.svg
caption: The same cross-encoder wins on the public benchmark and loses on chunked documents
scroll: The benchmark bars rise on the left, then those of the full system on the right, where the cross-encoder bar drops below the initial order.
steps:
- On the TREC-DL benchmark, the word-based search BM25 scores 49.1 out of 100 on nDCG@10.
- Both rerankers, applied to 100 candidates, rise to 70.6. The gain is about 21 points.
- In the full system, vector search alone puts the right chunk in the first 5 for 89.0% of questions.
- The cross-encoder brings that rate down to 76.8%, whereas the list-wise reranker raises it to 96.0%.
```

The authors do not give a definite cause. Chunks that straddle two topics contribute, but the gap remains when the chunk is at least 80% on the question's topic (82.0% against 99.2%). They also note that the benchmark starts from BM25 whereas their system starts from an already strong vector search: there is less left to fix, and more to damage. The list-wise reranker is not free either: 0.37 dollar per 1,000 questions, and at 100 candidates 3.1% of its calls return an unusable list.

## The question to ask

*Why a reranker after vector search?*

Because vector search compares vectors computed separately for the query and for the passage, which is fast but coarse, whereas a cross-encoder reads both texts together and judges relevance better. It costs one model pass per pair, about 0.145 s on a laptop processor in the study, that is 15 days for 8.8 million passages: so it can only be applied to a short list, of 20 to 100 candidates. On TREC-DL, this second look takes nDCG@10 from 49.1 to 70.6. It does not repair recall: a passage missing from the candidates stays missing. And its gain is not guaranteed: in the same study, on chunked documents and after a vector search, it brings the share of questions whose right chunk reaches the context down from 89.0% to 76.8%. So I add it alone, on a set of labeled questions, and I keep it only if recall in the final context and answer accuracy go up within the latency budget.

## Sources

- [Zahweh, Hasan and Chehab, "Conflict-Aware Retrieval-Augmented Generation", arXiv:2611.41367 (30 November 2026)](https://arxiv.org/abs/2611.41367)
- [Full text of the paper (HTML version)](https://arxiv.org/html/2611.41367v1)
- [FDE 101, RAG lesson (ajaypv, 2026)](https://github.com/ajaypv/fde101)
