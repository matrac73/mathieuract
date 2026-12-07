---
title: "S3 Vectors adds hybrid search: what RRF fusion actually computes"
summary: "Amazon S3 Vectors now combines vector search and BM25, fused with RRF. The fusion formula, a threshold worked out by hand, and a method to diagnose a RAG that answers wrong."
hook: "An AI assistant finds the right document more often when it searches by meaning and by exact words at once, then merges the two rankings: Amazon has just built that method into its S3 storage."
category: "perspective"
date: "2026-11-16"
written: "2026-11"
readingMinutes: 6
course: "RAG en production"
courseSlug: "rag-en-production"
news:
  title: "Amazon S3 Vectors now supports hybrid search combining vector and full text for more relevant search results"
  source: "Amazon Web Services"
  url: "https://aws.amazon.com/about-aws/whats-new/2026/11/s3-vectors-hybrid-search"
  date: "2026-11-16"
---

## What happened

On 16 November 2026, AWS added hybrid search to S3 Vectors, its vector storage service. You write a passage's text as a metadata field next to its vector, the service indexes it for full-text search, and a single `QueryVectors` request can carry both a vector and a text. The service then runs both searches, fuses the two rankings and returns one list of K results. AWS states under a second for an occasional query and around 100 ms for frequent ones.

This is exactly the retrieval stage of a RAG (retrieval-augmented generation) system: before answering, the model receives the passages that were found for it. It is a notion I am studying at the moment, and the announcement matches the setup described in the FDE 101 guide (GitHub repository by ajaypv, 2026), in its RAG lesson and its "Production RAG handbook".

## Two rankings, one fusion on ranks

The guide introduces two librarians. The first searches for the words you used: this is BM25 (Best Matching 25). At ingestion, the engine splits the text into terms and builds an inverted index, which maps each term to the passages that contain it. The score of a passage D for a query q is a sum over the query terms:

BM25(q, D) = Σ IDF(term) × f × (k1 + 1) / (f + k1 × (1 − b + b × length / average length))

where f is the number of occurrences of the term in the passage, IDF gives more weight to rare terms, k1 controls how quickly repetitions stop counting and b corrects for length. A code such as `ERR-1047`, present in a single passage, therefore weighs far more than the word "error".

The second librarian searches by meaning: an embedding model turns each passage into a vector, and we look for the vectors closest to the question's. It connects "pay for my room" with "hotel accommodation", but it can weaken an exact identifier.

The two scores are not on the same scale. Reciprocal Rank Fusion (RRF) ignores them and keeps only the positions:

RRF(document) = Σ over the lists of 1 / (constant + rank), with a usual constant of 60.

In the guide's example, the hotel eligibility rule is second in BM25 and first in vector search: 1/62 + 1/61 ≈ 0.0325. The reimbursement form, first in one list only, gets 1/61 ≈ 0.0164. The rule moves ahead.

```figure
file: fig-1.en.svg
caption: RRF fusion adds shares computed from ranks, not from scores
scroll: The two rankings appear one after the other, each rank receives its share, then the fused list forms on the right.
steps:
- BM25 ranks passages by the words of the question. The claim form comes first, the hotel rule second.
- Vector search ranks by meaning. Here the hotel rule comes first.
- Each position receives a share equal to 1 / (60 + rank). The original scores, which are not comparable, are no longer used.
- The shares are added. The rule, present in both lists, gets 1/62 + 1/61 ≈ 0.0325 and moves ahead of the form at 0.0164.
```

## What the constant 60 implies

The curve 1 / (60 + r) is very flat: the first rank is worth 0.0164, the fiftieth still 0.0091. The consequence can be computed. A passage ranked at the same position r in both lists gets 2 / (60 + r). It overtakes a passage that is first in one list only as soon as 2 / (60 + r) > 1/61, that is 60 + r < 122, that is r < 62. Tenth on both sides gives 2/70 ≈ 0.0286, almost twice 0.0164.

```figure
file: fig-2.en.svg
caption: With a constant of 60, being average in both lists beats being first in one
scroll: The single-list curve is drawn, a line marks the score of the top result, then the two-list curve crosses it at rank 62.
steps:
- In one list, a passage at rank r receives 1 / (60 + r). The curve falls slowly, from 0.0164 at rank 1 to 0.0063 at rank 100.
- A passage that is first in one list and absent from the other therefore stops at 1/61 ≈ 0.0164.
- A passage at the same rank r in both lists receives twice as much, 2 / (60 + r).
- The two values cross at r = 62. Any passage ranked better than 62nd on both sides moves ahead of the top result of a single list.
```

For a RAG system, this outlines a precise failure case. I ask for "controller error code E1234". BM25 puts the only passage containing `E1234` at the top. If vector search does not see it, it stays at 0.0164. Yet many passages talk about controllers and errors without containing the code: they appear in both lists. If ten of them rank better than 62nd on both sides, the right passage drops out of a top 10. RRF rewards agreement, it does not read the texts; the guide says it in one sentence: "RRF does not understand the passages."

There are three remedies. Ask for more candidates and hand them to a reranker (a model that reads the question and each passage together), which still cannot recover a passage that was never retrieved. Apply your own fusion: the AWS documentation allows running the two queries separately and getting the scores back. Finally, check the analyzer: the default one splits at word boundaries, drops most punctuation and lowercases, which can change how a hyphenated identifier is split. The AWS pages I read give neither the RRF constant nor the number of candidates drawn from each branch.

Nor does the announcement say whether hybrid search improves a given corpus. AWS states over 90% average recall for its approximate vector search, and recommends testing on your own data. The guide says the same: keep the stage only if a labeled set shows a gain.

## The question to ask

*The RAG answers wrong although the right passage exists: how do you diagnose it?*

I start from the source and move forward stage by stage, because the first broken artifact points to the component to fix. I first measure recall@k on labeled questions: if two passages are relevant and only one is in the top 3, recall@3 = 1/2 = 0.5. If the right passage is not among the candidates, it is not a prompt problem: I compare BM25 alone, vector alone and hybrid, by segment (exact identifier, paraphrase), and I look at its rank in each branch. A passage that is first in BM25 but absent from the vector list is capped at 1/61 ≈ 0.0164 and can be pushed out by passages ranked in both lists before rank 62. If it is among the candidates, I check that the reranker or context truncation did not remove it. If it is in the final context, the fault is in generation, and I measure the faithfulness of the answer to the context.

```figure
file: fig-3.en.svg
caption: Diagnosing a wrong answer, starting with retrieval
scroll: The RAG chain stays at the top, then the question about the retrieved passage appears and its two outcomes unfold.
steps:
- The chain goes from the question to the candidates, the final context, then the answer. The answer is wrong although the right passage exists.
- First check, is the right passage among the candidates? This is what recall@k measures on labeled questions.
- If it is not, the fault is in the search. Test BM25 alone, vectors alone, then hybrid, and look at its rank in each.
- If it is, look downstream. Was the context truncated, and is the answer faithful to the context it was given?
```

## Sources

- [AWS, "Amazon S3 Vectors now supports hybrid search" (16 November 2026)](https://aws.amazon.com/about-aws/whats-new/2026/11/s3-vectors-hybrid-search)
- [AWS, documentation "Hybrid search with Amazon S3 Vectors"](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-hybrid-search.html)
- [AWS, documentation "Querying with full-text and vector search"](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-querying-full-text-and-vector-search.html)
- [AWS, documentation "Configuring full-text search"](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-configuring-full-text-search.html)
- [FDE 101, RAG lesson and "Production RAG handbook" (ajaypv, 2026)](https://github.com/ajaypv/fde101)
