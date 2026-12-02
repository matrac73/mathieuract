---
title: "An AI fed on AI text forgets the rare cases first"
summary: "A Nature study shows that models trained in a chain on their own output degrade. The bias of the sample variance, covered in my statistics course, explains why diversity erodes at every generation."
hook: "An AI model trained on another model's text loses the rare cases first, then almost everything: each copy estimates diversity slightly too low, and the error piles up."
category: "perspective"
date: "2024-07-24"
written: "2024-07"
readingMinutes: 5
course: "Statistiques et Apprentissage (1A)"
courseSlug: "statistiques-et-apprentissage-1a"
news:
  title: "AI models collapse when trained on recursively generated data"
  source: "Nature"
  url: "https://www.nature.com/articles/s41586-024-07566-y"
  date: "2024-07-24"
---

## What happened

On 24 July 2024, the journal Nature publishes a study by Ilia Shumailov, of the University of Oxford, and five co-authors. They take a small language model, OPT-125m, and fine-tune it on Wikipedia articles. They then have it write text, train a new model on that text alone, and repeat. By the ninth generation, given a passage about master masons, the model no longer answers about architecture: it lists black-tailed jackrabbits.

The authors call this model collapse. It unfolds in two stages: rare events disappear first, then the model converges to a distribution that no longer resembles the original one. The question is not theoretical. Language models learn from web pages, and the web is filling up with text they wrote themselves.

```figure
file: fig-1.en.svg
caption: The study's experiment: each model learns from the previous model's text
scroll: The chain of models grows from left to right, and the last one's answer drifts off topic
steps:
- A first model learns from Wikipedia articles, written by humans. Given a passage about master masons, it continues on architecture.
- Model 1 learns only from text produced by model 0. It still talks about architecture, but puts a St. Peter's Basilica in Buenos Aires.
- The operation is repeated, each model fed only by the previous one, up to model 9.
- Model 9 answers with black-tailed jackrabbits. Nine copies of a copy were enough to lose the subject.
```

## An estimator that sees slightly too narrow

Training a model means estimating a distribution from a sample. The statistics course calls estimator the calculation rule that turns a sample into an approximate value of an unknown quantity, and bias the gap between the average of that estimator and the true value.

The course notes work through an example that fits well here. We observe N values drawn from a distribution with mean µ and variance σ², the variance measuring how spread out the values are around the mean. The sample mean, that is the average of the N values, is unbiased. The sample variance S², the average of the squared deviations from that sample mean, is not: the course shows that its expectation is (N − 1)/N × σ². The reason is simple. Deviations are measured from the centre of the sample, which by construction sits in the middle of the observed points, and not from the true centre. The deviations therefore look a little smaller than they are.

With N = 10 observations, we recover 90% of the true variance on average. Yet this S² is what we get when fitting a normal distribution, the bell curve, by maximum likelihood, the method that picks the parameters making the observed data most plausible. For a single estimate, this 10% shortfall is harmless, and the course notes that it fades as N grows.

## When the estimate becomes the data

Everything changes once we chain the step. I draw 10 values from a bell curve of variance 1, fit a new curve, draw 10 values from that one, and so on. At each generation, the variance is multiplied by 0.9 on average. After k generations, what remains on average is 0.9 to the power k: 0.59 after 5 generations, 0.35 after 10, 0.12 after 20.

```figure
file: fig-2.en.svg
caption: The fitted curve narrows from one generation to the next (10 examples each time, average width)
scroll: The bell curves become narrower and taller, and the edges empty out
steps:
- The starting distribution, with variance 1. The grey areas, beyond two standard deviations, hold the rare values.
- After 5 generations of 10 examples, the average variance is only 0.9 × 0.9 × 0.9 × 0.9 × 0.9 ≈ 0.59.
- After 10 generations, it falls to 0.35. The curve rises in the centre because it empties at the edges.
- After 20 generations, 0.12 is left. The original rare values have less than a one in a million chance of being produced.
```

A larger sample slows the loss without stopping it. With 100 examples, the factor is 0.99, and 37% of the variance is left after 100 generations. In general, half is lost after about 0.69 × N generations.

```figure
file: fig-3.en.svg
caption: Average share of the original variance that survives, by sample size, from (N − 1)/N to the power k
scroll: Three curves fall at different speeds, then a line marks the point where half is lost
steps:
- With 10 examples per generation, each pass keeps 90% of the variance. The curve plunges.
- With 100 examples, each pass keeps 99%. 37% is left after 100 generations.
- With 1,000 examples, 90% is still there after 100 generations. The slope is gentle, but it never reaches zero.
- Half the variance is lost in 7 generations for 10 examples, in 69 for 100, and in 693 for 1,000. A bigger sample only delays the deadline.
```

One might think that correcting the bias is enough, by dividing by N − 1 as the course suggests. The study's theorem says it is not: with unbiased estimators and a fixed sample size, the variance still tends to zero, with probability 1. Unbiased does not mean error-free. Each estimate keeps a share of randomness, and the next generation takes that estimate, randomness included, as the truth. The variance is then multiplied at each round by a random factor, and such products pull downward: gaining 50% then losing 50% leaves 75%.

Above all, nothing pulls back toward the origin, and zero is a trap. Take a word that appears once in a thousand. In a sample of 1,000 words, it is absent with a probability of (1 − 1/1000) to the power 1000, or 37%. Its estimated frequency is then zero, and no later generation will be able to write it. That is why the rare cases go first.

## What to take away

The bell curve is a toy model. For a real language model, the study adds two other sources of error, tied to what the network can represent and to how it is trained, which this calculation ignores. Nor does it say how fast the real web is being contaminated.

The study also points to a way out. When each generation keeps 10% of the original data, the degradation stays minor. Matthias Gerstgrasser, a Stanford researcher quoted by MIT Technology Review, observes for his part that adding synthetic data to real data does not cause major problems. What I take from this is that the danger comes from the closed loop: an estimator that is acceptable once becomes destructive when it is reapplied to its own output. Text written by humans, and the ability to recognise it, therefore gains value.

## Sources

- [AI models collapse when trained on recursively generated data, Nature, 24 July 2024](https://www.nature.com/articles/s41586-024-07566-y)
- [Full text of the study on PubMed Central](https://pmc.ncbi.nlm.nih.gov/articles/PMC11269175/)
- [MIT Technology Review article on the study, 24 July 2024](https://www.technologyreview.com/2024/07/24/1095263/ai-that-feeds-on-a-diet-of-ai-garbage-ends-up-spitting-out-nonsense/amp/)
