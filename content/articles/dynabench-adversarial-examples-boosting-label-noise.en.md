---
title: "Facebook asks humans to trick AIs: the idea behind boosting, and its weak spot"
summary: "Dynabench collects the sentences that fool language models in order to train the next ones. Boosting explains why this works, and why every trap has to be checked."
hook: "Having humans trick an AI helps improve it, provided every trap is checked: in an earlier trial, nearly half of the machine's apparent mistakes were not confirmed."
category: "perspective"
date: "2020-09-24"
written: "2020-09"
readingMinutes: 5
course: "Machine Learning (2A)"
courseSlug: "machine-learning-2a"
news:
  title: "Dynabench: Rethinking AI Benchmarking"
  source: "Facebook AI"
  url: "https://ai.meta.com/blog/dynabench-rethinking-ai-benchmarking/"
  date: "2020-09-24"
---

On 24 September 2020, Facebook opens Dynabench, a platform where anyone can write sentences meant to fool an artificial intelligence. The sentences that succeed form a new test set, which also serves to train better models, and then the process starts again against those. Facebook's starting point is that fixed tests wear out too fast. It took about 18 years to reach human level on MNIST, a test of reading handwritten digits, and about one year to beat it on GLUE, a test of English comprehension.

## Learning from mistakes, the course version

My second-year machine learning course describes a method built on the same intuition: boosting. Several weak models, meaning simple and often mediocre ones, are trained one after the other. At the start, all examples have the same weight. After each model, the weight of the misclassified examples is increased and that of the others is decreased, so that the next model deals first with what was missed. At the end, all the models vote, and the better ones count for more.

Take ten examples of weight 0.10, and a first model that misses three of them. With AdaBoost, the version of boosting studied in the course, the three missed ones go up to 0.17 and the seven others down to 0.07. Together, the missed examples then weigh exactly half of the total.

```figure
file: fig-1.en.svg
caption: One round of AdaBoost on ten examples, three of which the first model misses
scroll: Ten equal bars change shape, as the three missed examples grow and the seven others shrink
steps:
- At the start, the ten examples have the same weight, 0.10 each.
- The first model gets examples 3, 6 and 9 wrong.
- The weights are recomputed. Each missed example rises to 0.17, each correct one falls to 0.07.
- The three missed examples now weigh as much as the seven correct ones. The next model can no longer neglect them.
```

Dynabench does something similar at the scale of a research community. It does not change the weight of existing examples: it has new ones written where the current model fails. Nor does it make the successive models vote, since it replaces the old one with the new one. But the principle is shared: concentrate the effort on the previous model's mistakes.

## The weak spot: the mislabelled example

An exercise from the course asks which method to prefer when many examples carry a wrong answer. It compares AdaBoost with random forests, which let independently built decision trees vote. The answer key favours the forests.

The reason becomes clear when you follow a single example. Suppose an enthusiastic restaurant review has been labelled "negative" by mistake. A good model will answer "positive", and will be marked wrong. Boosting will therefore increase the weight of that example, round after round. If each model is wrong on 30% of the total weight, an example that is always missed has its weight multiplied by 1 / (2 × 0.3) ≈ 1.67 at each round. Starting from 1% of the total, it takes up almost 13% after five rounds.

```figure
file: fig-2.en.svg
caption: Weight of one example among a hundred, if each model is wrong on 30% of the total weight
scroll: The curve of the mislabelled example climbs round after round, while that of a well-classified example flattens towards zero
steps:
- A hundred examples of equal weight. One of them carries a wrong label and weighs 1% of the total.
- Good models contradict that label, so the example is counted as missed. After two rounds, it weighs 2.8%.
- After five rounds, it weighs 12.9%. The method spends a good share of its effort learning a mistake.
- An example that is always classified correctly goes the other way and drops to 0.2%.
```

A system that hunts for the model's mistakes therefore also picks up those of humans, because from a distance they look alike: in both cases, the machine and the label disagree.

## What the earlier trial shows

Facebook has already tested the process with Adversarial NLI, a dataset whose paper appeared on arXiv in October 2019. People write a sentence about a short text, and the model has to say whether it is true, false, or impossible to settle. When the model contradicts the writer, other people check the example.

In the first round, the model contradicts the writer in 29.7% of cases, but the checkers confirm its mistake in only 18.3%. In the second round, against a stronger model, the figures go from 16.6% to 8.1%: half of the apparent traps are not confirmed.

```figure
file: fig-3.en.svg
caption: Adversarial NLI, apparent and confirmed model errors in each round
scroll: The bars of apparent errors fill in grey for the confirmed share, then in orange for the unconfirmed share
steps:
- In round 1, out of 100 examples written, the model contradicts the writer in 29.7 cases.
- After other people have checked them, 18.3 of these errors are confirmed.
- In rounds 2 and 3, the models are sturdier. Apparent errors go down, and so do confirmed errors.
- The unconfirmed share goes from 38% to 51% of apparent errors. Without checking, it would enter the test as so many successful traps.
```

This makes sense: as the model improves, its real mistakes become rarer, while nothing forces the writers' mistakes to decrease at the same pace. The better the machine, the more the checking matters. Dynabench plans for it: other annotators validate the examples, and those whose label they dispute are thrown out.

The process does have an effect. Trained on standard datasets, the BERT model scores 0% on the first-round test, which is intended, since this test contains only examples that fooled it. Retrained with the examples of all three rounds, it climbs to 57.2%. On SNLI, a standard test of the same task, it loses almost nothing: 90.9% against 91.3%.

## What to remember

That 0% next to that 91.3% is a reminder of how to read future Dynabench scores. In the example with ten points, the first model is right seven times out of ten, but only one time out of two if you count with the new weights. It has not changed; the exam has been toughened against it. A score on traps measures resistance to traps, not everyday quality.

Boosting does not tell the whole story, though. Its examples are given in advance, whereas those of Dynabench depend on the imagination of the participants, for now in English only. Facebook says the process cannot saturate. The notion from the course prompts me to add a condition: the checking has to keep up.

## Sources

- [Dynabench: Rethinking AI Benchmarking, Facebook AI (24 September 2020)](https://ai.meta.com/blog/dynabench-rethinking-ai-benchmarking/)
- [Facebook's Dynabench aims to make AI models more robust through distributed human workers, VentureBeat (24 September 2020)](https://venturebeat.com/ai/facebooks-dynabench-aims-to-make-ai-models-more-robust-through-distributed-human-workers)
- [Facebook's new benchmarking system asks humans to interrogate AIs, Engadget (24 September 2020)](https://www.engadget.com/facebook-dynabench-ai-dynamic-benchmarking-160040897.html)
- [Facebook's Dynabench tool fools neural networks to advance AI research, SiliconANGLE (24 September 2020)](https://siliconangle.com/2020/09/24/facebooks-dynabench-tool-fools-neural-networks-advance-ai-research/)
- [Adversarial NLI: A New Benchmark for Natural Language Understanding, abstract on arXiv](https://arxiv.org/abs/1910.14599)
- [Adversarial NLI, full text](https://ar5iv.labs.arxiv.org/html/1910.14599)
