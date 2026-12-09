---
title: "Without the right source, a RAG loses 15 points: making it say \"I don't know\""
summary: "A study dated 8 December 2026 measures what a RAG loses when it reads without the right source, then a word-for-word quote check that accepts 74% of supported answers and 7% of the others. The mechanism, its cost and its limit."
hook: "An AI given documents that lack the right page answers worse than if it had read nothing; requiring a second model to produce the exact sentence that backs the answer lets you spot those cases."
category: "perspective"
date: "2026-12-08"
written: "2026-12"
readingMinutes: 6
course: "RAG en production"
courseSlug: "rag-en-production"
news:
  title: "Influence Is Not Support: Detect Disagreement, Verify Support in Retrieval-Gated Medical QA"
  source: "arXiv"
  url: "https://arxiv.org/abs/2612.12552"
  date: "2026-12-08"
---

## What happened

On 8 December 2026, Prashanth Kumar Murali, an independent researcher, posted on arXiv a study of a medical RAG (retrieval-augmented generation) system: before answering, the model receives passages from documents. On 350 questions from the PubMedQA set, whose answer is yes, no or maybe, he compares what gpt-4.1 answers from memory with what it answers after reading 17 passages, depending on whether the abstract of the study that holds the answer is among them or not.

When the source is missing, reading the passages brings the share of correct answers down from 57.7% to 42.9%. The author then tests a check that rejects answers nothing supports. This is the problem of abstention, a notion I am studying at the moment: how does a system stop when the evidence is missing?

## Reading without the source costs more than reading nothing

The FDE 101 guide (ajaypv's GitHub repository, 2026) sets the starting point in its RAG lesson: "Every query has a nearest vector, even when the collection contains no useful answer." A search engine always returns its best candidates, even when none of them answers. In the study, these are passages from medical textbooks, close to the topic, without the answer.

The numbers can be redone by hand. From memory, gpt-4.1 gets 57.7% of answers right. With 17 passages including the source, 75.1%. With 17 passages and no source, 42.9%. In that last case, the answer changes for 117 questions out of 350, one in three: 74 correct answers become wrong, 22 wrong ones become correct, 21 stay wrong. The balance is 22 − 74 = −52 questions, and 52 / 350 ≈ 15 points lost. When the source is present, 111 answers change, 77 for the better and 16 for the worse: +61 questions, or +17 points.

A threshold follows. If retrieval brings back the source with probability p, the unchecked RAG beats memory only if

p × 75.1 + (1 − p) × 42.9 > 57.7, that is p > 14.8 / 32.2 ≈ 46%.

The author gives the same threshold. It holds for this question set and this model, not elsewhere, but the order of magnitude is surprising: below one question in two well served, it was better not to search at all.

```figure
file: fig-1.en.svg
caption: Passages without the right source make the model answer worse than memory alone
scroll: Three bars rise one after the other, then a dashed line carries the memory-only level above the last bar.
steps:
- From memory, with no document at all, gpt-4.1 answers 57.7% of the 350 medical questions correctly.
- With 17 passages including the abstract of the source study, it rises to 75.1%. This is what one expects from a RAG.
- With 17 textbook passages but no source, it falls to 42.9%. One answer in three changes, most often for the worse.
- The gap with memory alone is 14.8 points. The system therefore has to recognise the case where the evidence is missing.
```

## The check: a quote, then a string test

The "Production RAG handbook" of the same FDE 101 guide handles this in two steps. First an answer contract placed in the prompt: "Answer only from the passages", cite the passages, and "If a required fact is missing, name it and do not guess." Then a warning: "Prompt wording helps, but it is not the only control." The guide lists five checks after generation, among them this one: the cited passage does support the attached claim.

The study implements that check. A second model, claude-sonnet-5.5, from a different family than the one that answers, receives the question, the proposed answer and the passages. It returns three fields: supported (backed or not), doc (which passage) and quote. The verdict counts only if the quote is not empty and its first 120 characters are found word for word in a passage, once case, whitespace and punctuation are normalised. This last test is a plain string search, with no model. Everything else is a rejection.

```figure
file: fig-2.en.svg
caption: A second model must quote the passage, then a string test checks the quote
scroll: The blocks chain from left to right and then downwards, to the two outcomes, the quoted answer or the rejection.
steps:
- The model reads the question and the 17 passages, then proposes an answer.
- A second model, from another family, must say whether a passage supports that answer and quote it.
- A string test, with no model, checks that the first 120 characters of the quote appear word for word in a passage.
- If so, the answer goes out with its quote. Otherwise it is rejected, and this is where the system can say "I don't know".
```

The verifier accepts 74% of answers when the source is present and 7% when it is absent. In the study, a rejected answer is replaced by the answer from memory: without the source, the share of correct answers goes back up from 42.9% to 57.4%, and it stays at 75.4% with it. In an enterprise RAG, where the model's memory is not an accepted source, the rejection is the place to answer "I don't know". This is my reading, the study does not measure that setup.

The cost can be put in numbers too. Verifying every answer costs 403% of the plain RAG. Verifying only those that differ from the memory answer, about a third, costs 199% for the same accuracy: if the passages changed nothing, the rejection would return the same answer.

## What the check does not see

Two results set the limits. If the same model is asked to answer and quote in a single call, it provides an exact quote in 99% of cases with the source, and still in 52% of cases without it. The sentence exists, it supports nothing. And gpt-4.1 asked to verify itself accepts 16% of answers without the source, against 7% for the separate model.

Then, on 200 questions, the author has the source abstract rewritten so that it argues for a different answer. The plain RAG falls to 12% of correct answers, and the verifier accepts 70% of those answers. The guide puts it this way: "Do not describe citations as proof. A citation can point to the wrong passage."

```figure
file: fig-3.en.svg
caption: The separate verifier tells an absent source apart, but not a false one
scroll: Two pairs of bars appear, then a single orange bar on the right for the falsified source.
steps:
- The separate verifier accepts 74% of answers when the source is there and 7% when it is missing. That gap is what makes abstention possible.
- If the same model answers and quotes in one call, it finds an exact quote in 99% and 52% of cases. The gap is no longer enough to sort.
- When the source has been rewritten to argue for a wrong answer, the verifier accepts 70% of answers. It checks support, not whether the passage is true.
```

So the check verifies that the passage says what the answer says, not that the passage is true: that belongs to the preparation of sources, their versions and their dates. The author also notes that the study covers a single question set and a single pair of models, and that the verifier's verdicts were not validated by independent experts.

## The question to ask

*How do you make the system say "I don't know"?*

In three layers. First the answer contract: answer only from the passages, cite, and name the missing fact rather than guess. Then a check after generation, because the instruction is not enough: a second model must quote word for word the passage that supports the answer, a string test checks that the quote exists, and every rejection becomes an "I don't know". In the study of 8 December 2026, this check accepts 74% of answers when the source is there and 7% when it is missing, for a cost multiplied by 2 to 4. I do not rely on a universal similarity-score threshold: every question has a nearest neighbour, that score is not a probability, and a stopping rule is calibrated on one's own questions. Finally I measure: the test set contains questions with no answer in the corpus, and I track both the justified abstentions and the rejections made while the source was there, 26% here. This check does not protect against a false passage, accepted in 70% of cases: the quality of sources is handled at ingestion.

## Sources

- [Murali, "Influence Is Not Support: Detect Disagreement, Verify Support in Retrieval-Gated Medical QA", arXiv:2612.12552 (8 December 2026)](https://arxiv.org/abs/2612.12552)
- [Full text of the paper (HTML version)](https://arxiv.org/html/2612.12552v1)
- [FDE 101, Production RAG handbook and RAG lesson (ajaypv, 2026)](https://github.com/ajaypv/fde101)
