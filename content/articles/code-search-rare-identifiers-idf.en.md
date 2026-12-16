---
title: "Code search: the embedding advantage comes from missing rare words"
summary: "A study posted on arXiv shows that embedding models only beat word search on code when the query contains no rare identifier. The IDF weight from the information retrieval course explains why."
hook: "To find the right file in a large program, a plain word search does as well as AI models as soon as the question contains a rare name that belongs to that program."
category: "perspective"
date: "2026-11-16"
written: "2026-11"
readingMinutes: 5
course: "Web data intelligence (1A)"
courseSlug: "web-data-intelligence-1a"
news:
  title: "Embeddings vs. Grep: Rethinking the Dense Advantage in Code Search"
  source: "arXiv"
  url: "https://arxiv.org/abs/2611.20455"
  date: "2026-11-16"
---

## What the study measured

On November 16, six researchers posted a study on arXiv called "Embeddings vs. Grep". It starts from a contradiction. In code search benchmarks, so-called dense models are well ahead of BM25, the classic word search formula. A dense model turns each text into a list of numbers, an embedding, and compares meanings rather than words. Yet coding agents do very well with grep, the command that looks for an exact string of characters.

The authors built their own test. The engine receives the description of a change to make, an issue or a pull request, and must rank the files of the repository so that the ones that were actually edited come first. The core of the test has 1,265 queries over ten Python repositories, or 10,200 files. Their conclusion: the lead of dense models comes partly from how it is measured, and for the rest from queries that contain none of the code's rare words.

## IDF, or the weight of a rare word

The information retrieval course explains this role of the rare word with a short formula. In the vector model, each word gets a weight called IDF: log(N / df), where N is the number of documents in the collection and df the number of documents that contain the word. A word found everywhere weighs nothing. A word found in a single document has the largest weight.

One of the course's exams does the calculation on five sentences about home sales. The words "home" and "sale" appear in all five: their IDF is log(5/5) = 0. "july" is in three sentences (0.22), "new" in two (0.40), "forecast" in only one (0.70, with base 10 logarithms). The answer key draws the consequence: the query "sales home" gives the same score to all five documents, so it ranks nothing. The query "july new" puts first the only document that contains both words.

```figure
file: fig-1.en.svg
caption: The IDF weight of a word against the number of documents that contain it, on the exam's collection of five sentences
scroll: The curve goes down from left to right, then the words of the example land on it one by one, from the most common to the rarest.
steps:
- The weight of a word is log(5 / df), where df is the number of documents that contain it. The more widespread the word, the lower its weight.
- "home" and "sale" are in all five documents. Their weight is zero: searching for them gives no reason to prefer any document.
- "july" is in three documents and "new" in two. They weigh 0.22 and 0.40: they start to sort.
- "forecast" is in only one document and weighs 0.70. It is the rare word that points to one document among the others.
```

BM25 descends directly from this idea. The score of a file is the sum of the IDFs of the query words it contains, adjusted for how often they occur and for the length of the file.

## In code, the rare word is an identifier

In a program, the rare words are identifiers: names of functions and variables, error messages. A name like simplify_regexp exists in only a handful of files, so its IDF is very high. The study gives two extreme queries, picked for illustration. The score used is nDCG@10, a measure covered in the course: between 0 and 1, it equals 1 when the right files are at the top of the first ten results, and a right file at rank 3 only counts for 0.63.

```figure
file: fig-2.en.svg
caption: Two extreme queries quoted by the study, and the average lead of the dense model depending on whether a rare word is present
scroll: Two queries appear one below the other with their scores, then the average over 604 queries shows up at the bottom.
steps:
- This query names a function. BM25 latches onto that rare word and finds the right file first (1.00). The dense model scores 0.33.
- This one describes the problem in everyday words, with no rare word in common with the right file. BM25 does not find it (0.00), the dense model puts it first (1.00).
- On average over 604 queries, the dense model's lead is 0.22 for the quarter that shares the least rare words with the right file, and 0.05 for the quarter that shares the rarest ones.
```

The authors then tested the remedy the formula suggests. A language model reads the query, without seeing the repository or the solution, and writes the likely identifiers: names of functions and modules, error terms. They are added to the query, and BM25 is run. On 472 curated issues, BM25 goes from 0.50 to 0.61, while the dense model is at 0.53.

```figure
file: fig-3.en.svg
caption: nDCG@10 score of BM25, of the dense model, then of BM25 with identifiers added to the query, on two sets of queries
scroll: The grey BM25 bars come first, the light bars of the dense model rise above them, then the orange bars move ahead.
steps:
- BM25 alone, applied to whole files, scores 0.50 on the curated issues and 0.45 on the 2022 pull requests.
- The dense model does better on both sets, 0.53 and 0.57. This is the lead that benchmarks show.
- Identifiers written by a language model are added to the query. BM25 rises to 0.61 and 0.64 and moves back ahead.
```

The addition helps the dense model little: 0.03 to 0.07 points, against 0.12 to 0.21 for BM25. On the curated issues, the enriched BM25 is clearly ahead of the dense model. On the other sets, the gap stays within the margin of error. Another experiment points the same way: when the five rarest words a query shares with the right file are replaced, both methods collapse, and the dense model loses between a third and almost half of its score. It relies on identifiers too.

## What IDF does not say

IDF explains the mechanism: a query with no rare word is the exam's "sales home" query, it leaves every file tied. It does not explain everything. A large part of the measured gap came from a setting: BM25 was applied to chunks of 1,000 characters, like the dense model, and not to whole files. With whole files, the dense model's lead on the curated issues drops from 0.12 to 0.03.

Query by query, the link between rarity and lead is weak (a correlation of −0.12): the rule holds for averages. The test mostly covers ten Python repositories. And the remedy costs one call to a language model per query. The authors recommend keeping both methods and merging their rankings: on repositories set aside for the final check, the merge reaches 0.55, against 0.53 for the dense model alone and 0.43 for BM25 alone. What I take from it is that before comparing two search engines, one should look at which words the queries contain.

## Sources

- [Embeddings vs. Grep: Rethinking the Dense Advantage in Code Search, arXiv:2611.20455, November 16, 2026](https://arxiv.org/abs/2611.20455)
- [Full text of the study (HTML version)](https://arxiv.org/html/2611.20455v1)
