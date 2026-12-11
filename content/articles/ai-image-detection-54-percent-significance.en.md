---
title: "AI images spotted 54% of the time: almost chance, but not chance"
summary: "An Epoch AI study finds that people identify recent AI images 54 times out of 100. The hypothesis test and the confidence interval say what this number proves, and what it cannot tell us model by model."
hook: "Spotting a recent AI image 54 times out of 100 is certainly better than a coin flip, but by so little that it is of no practical use."
category: "perspective"
date: "2026-12-03"
written: "2026-12"
readingMinutes: 5
course: "Statistiques et Apprentissage (1A)"
courseSlug: "statistiques-et-apprentissage-1a"
news:
  title: "People spot AI-generated images from recent models 54% of the time, close to chance"
  source: "Epoch AI"
  url: "https://epoch.ai/data-insights/ai-image-detection-accuracy"
  date: "2026-12-03"
---

## What was measured

On December 3, the research institute Epoch AI published a simple experiment. US adults recruited online each looked at ten images and answered one question: real photo, or image made by an AI? Out of the 7,610 judgments collected, those about the nine image generators released since 2025 are right 54 times out of 100 (1,592 correct answers out of 2,922). For the first Midjourney versions, from 2022 and 2023, the score was above 70%.

The title of the study says "close to chance". Answering at random would indeed give 50%. Two questions follow, and the statistics course teaches not to mix them up. Is 54% really different from 50%? And is that difference large?

## The hypothesis test, as the course sets it up

The course starts from a laboratory example: a drug is given to N patients and the recoveries are counted. The null hypothesis, written H0, is the one assumed true "until proven otherwise": the drug does nothing beyond the usual effect. A type I risk α is fixed in advance, meaning the accepted probability of rejecting H0 when it is true, and a threshold follows from it. If the number of recoveries exceeds the threshold, H0 is rejected.

Here, H0 is: "participants are guessing". Each judgment is then a coin flip, and the number of correct answers out of n judgments follows a binomial distribution with mean n/2 and standard deviation √n/2. With n = 2,922, the mean is 1,461 and the standard deviation is 27. For α = 5%, the threshold sits at 1,461 + 1.645 × 27 ≈ 1,505 correct answers, or 51.5%.

Participants gave 1,592. That is 131 more than the mean under chance, or 4.8 standard deviations. Under H0, such a gap happens less than once in a million. So H0 is rejected without hesitation: people are not quite guessing.

```figure
file: fig-1.en.svg
caption: The observed score compared with what chance would give over 2,922 judgments
scroll: The chance curve sits around 50%, then the threshold and the observed score appear to its right, far from the curve.
steps:
- If all participants were guessing, the share of correct answers over 2,922 judgments would land near 50%, almost always between 48 and 52%.
- The risk is set to 5% before looking at the data. The threshold is then 51.5%: beyond it, we reject the idea that people are guessing.
- The observed score is 54.5%. It is 4.8 standard deviations away from chance, far beyond the threshold.
- The 90% confidence interval runs from 53 to 56%. It does not contain 50%: the gap is real, but it is only four points.
```

## The confidence interval gives the size of the effect

The test answers yes or no. The confidence interval gives a range for the true proportion p. The course insists on one point: p is fixed, it is the interval that is random, and it is built to contain p in 90% of experiments. For a proportion, the half-width is about 1.645 × √(p(1−p)/n). With n = 2,922, this gives ± 1.5 points, so 53 to 56%. That is exactly the range published by Epoch.

So we have both answers. The gap from chance is certain, and it is small: four points. Someone sorting a hundred recent images gets 54 or 55 right. The result is "statistically significant", in the words of the course, and of no practical use. Both statements are true at the same time.

## Model by model, almost nothing can be said

The study also gives a score per generator, and there the sample shrinks. Google's Nano Banana Pro received only 315 judgments, 154 of them correct (48.9%). The same formula gives a margin of ± 4.6 points. The interval, from 44 to 54%, contains 50%: chance cannot be rejected.

```figure
file: fig-2.en.svg
caption: Share of images identified for each of the twelve generators, with its 90% confidence interval
scroll: The intervals are added row by row, from the older models on the right to the recent ones crowding around the 50% line.
steps:
- Each row is an image generator, from oldest to newest. The vertical line marks 50%, the score of someone who guesses.
- The three models from 2022 to 2024 are clearly to the right: their images were identified 60 to 72 times out of 100.
- The nine models released since 2025 sit between 46 and 60%, each with a margin of 4 to 5 points. Almost all their intervals overlap.
- For four of them, the interval contains 50%. With about 300 judgments per model, we cannot say their images are identified better than by chance.
```

The intervals of the nine recent models almost all overlap. Ranking these generators from most to least realistic from this table would therefore be reading noise, and the authors say so themselves. The reason is in the formula: the margin shrinks like 1/√n. Pooling the nine models gives 9 times more judgments and a margin only 3 times smaller.

```figure
file: fig-3.en.svg
caption: The margin of error of a proportion near 50% as a function of the number of judgments
scroll: The curve drops fast then flattens, and two points land on it: one model alone, then the nine models together.
steps:
- For a proportion near 50%, the 90% margin is about 82 / √n points. It falls fast at first, then more and more slowly.
- A single generator received about 315 judgments. Its margin is ± 4.6 points, larger than the gap from chance we are trying to see.
- The nine recent generators together add up to 2,922 judgments. The margin falls to ± 1.5 points, and the four-point gap becomes visible.
- Between the two, it took 9 times more judgments for a margin 3 times smaller. Halving the margin again would take four times more.
```

## What this calculation does not say

My formula assumes independent judgments. Yet each participant gave ten of them, and someone skilled gets them right together. Epoch computes its intervals by bootstrap, a method that redraws the observed data at random a large number of times. The two approaches agree here, which is reassuring, though it is not guaranteed.

The course also recalls that the p-value "is not the probability that H0 is true". And with twelve 90% intervals, it is normal for one of them, on average, to miss the true value. Finally, the sample is not representative, and each image comes from a single prompt, with no retouching. What I mostly keep is another figure from the study: participants said they were 80% sure on average, for 55% of correct answers.

## Sources

- [People spot AI-generated images from recent models 54% of the time, close to chance, Epoch AI, December 3, 2026](https://epoch.ai/data-insights/ai-image-detection-accuracy)
- [Epoch AI Data Insights list](https://epoch.ai/data-insights)
