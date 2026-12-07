---
title: "Being right at each date is not enough: what the score of forecasting AIs does not see"
summary: "A benchmark published on 4 December shows that AI forecasting models halve the error without being more usable. The autocovariance function explains what their score does not measure."
hook: "A forecast can be right date by date and still be unusable: it lacks the link between two neighbouring dates, and the usual score of forecasting AIs does not look at it."
category: "perspective"
date: "2026-12-04"
written: "2026-12"
readingMinutes: 5
course: "Séries Chronologiques (3A)"
courseSlug: "series-chronologiques-3a"
news:
  title: "Are Time Series Foundation Models Ready for Real-World Deployment? A Benchmark of Real-World Laws, Paths and Events"
  source: "arXiv"
  url: "https://arxiv.org/abs/2612.07139"
  date: "2026-12-04"
---

On 4 December 2026, four researchers (Xihao Piao, Zheng Chen, Yasuko Matsubara and Yasushi Sakurai) posted on arXiv a benchmark called UseCast. It deals with time series foundation models, that is, AI models trained once on a very large number of series and then used as they are to forecast a series they have never seen: a river flow, electricity demand, road traffic. On the usual leaderboards, these models make about half the error of a very simple method, the seasonal naive forecast, which copies the previous season. UseCast asks a different question: is the forecast usable as delivered? On 55 tasks built from public data and evaluated over periods in 2026, five of these models succeed on 15 to 21% of forecast windows, against 21% for the naive method.

Part of this gap is explained by a notion from my time series course: the autocovariance function.

## What the usual score looks at

These models do not give a single number per date, but quantiles. The 95% quantile is the value that the series has a 95% chance of not exceeding. The leaderboard score, called WQL (weighted quantile loss), compares these quantiles with the observed value, date by date, then averages. So it judges the distribution of the series at each date, taken in isolation.

Yet a decision rarely depends on an isolated date. The questions asked by UseCast are of this kind: will the series exceed a threshold before the end of the horizon? Do the simulated paths move like the real series? To answer, one needs to know how the values at neighbouring dates are linked to each other.

```figure
file: fig-1.en.svg
caption: Two paths with the same distribution at each date, hence the same score, but not the same movement
scroll: The quantile band appears, then a smooth path, then a sawtooth path inside the same band
steps:
- This is what the score evaluates. At each date, the forecast gives a range, here between the 5% quantile and the 95% quantile.
- A real series stays in this range while moving in small steps. Its value tomorrow resembles its value today.
- One can draw a path in the same range, date after date, without taking the previous day into account. It follows the same distribution at each date.
- The score, computed date by date, does not tell them apart. Yet the second one moves about seven times more from one step to the next.
```

## Autocovariance, the memory of a series

My course works on series called stationary: their mean does not change over time, and the link between two values depends only on the lag h between them. It then defines the autocovariance function γ(h) = Cov(X_h, X_0). For h = 0, it is the variance of the series, γ(0) = σ². For h = 1, it measures how much two neighbouring values vary together. Dividing by γ(0) brings it between −1 and 1: this is the autocorrelation ρ(h).

This function sets the size of the steps. The variance of the gap between two neighbouring values is Var(X_1 − X_0) = 2 γ(0) − 2 γ(1) = 2 σ² × (1 − ρ(1)). Take a very persistent series, with ρ(1) = 0.98, for example the autoregressive series X_t = φ × X_(t−1) + ε_t studied in the course, with φ = 0.98. Its typical step is √(2 × 0.02) × σ = 0.20 σ. If each date is now drawn independently from the same distribution, ρ(1) = 0 and the typical step is √2 × σ = 1.41 σ. The ratio is about 7, while the distribution at each date has not changed.

```figure
file: fig-2.en.svg
caption: The typical size of a step depends only on the correlation between neighbouring values
scroll: The curve is drawn, then two points appear at its ends and an orange line measures the gap between them
steps:
- For a series with variance σ², the standard deviation of the step between two neighbouring dates is σ × √(2 × (1 − ρ(1))). The more the neighbours are linked, the smaller the step.
- With no link at all, ρ(1) = 0. This is the case of independent draws. The typical step is 1.41 σ.
- With ρ(1) = 0.98, the typical step falls to 0.20 σ. The series glides instead of jumping.
- Between the two, the movement is multiplied by 7. The score computed date by date does not see this difference.
```

The same reason applies to thresholds. Suppose that at each of the 10 dates of the horizon, the series has a 5% chance of exceeding a threshold. If the dates are independent, the probability of exceeding it at least once is 1 − 0.95¹⁰ ≈ 40%. If they are perfectly linked, it stays at 5%. The right answer lies between the two, and only the autocovariance says where.

## What this explains in UseCast

The authors run this experiment on simulated series, for which they know the exact forecast. This exact forecast succeeds on 78% of windows. They then build "impostors": forecasts that have exactly the same distribution at each date, hence the same WQL, but whose paths are rearranged. Their success rate falls to 7% and 2%. The score is identical, only the dependence between dates has changed.

The same flaw shows up on a real model. On a river flow, the paths of the Toto model vary from one day to the next eight times as much as the river does, while its median error is almost that of the Chronos-2 model (26.8 against 27.3 cubic feet per second). My calculation with ρ(1) = 0.98 gives a ratio of the same order, but it is an illustration: the paper does not say that Toto draws its dates independently.

```figure
file: fig-3.en.svg
caption: Success rates measured by UseCast, on simulated series then on real series
scroll: The bars appear one by one, from the exact forecast down to the corrected models
steps:
- On simulated series, the exact forecast succeeds on 78% of windows. It is not 100%, because a decision remains a bet.
- Copies with the same distribution at each date, but with shuffled paths, get the same score and succeed on only 7% and 2% of windows.
- On the real series from 2026, five foundation models make half the error of the naive method, but succeed on 15 to 21% of windows against 21%.
- After simple corrections, such as rounding or clipping the values, they rise to 33 to 41%. The corrected naive method stays at 22%.
```

## What the notion does not say

Autocovariance does not explain the whole result. The first cause of failure, in 54% of windows, is more down to earth: the forecast breaks a known rule of the series, for example a negative count or parts that do not add up to the total. This is what the simple corrections repair. Moreover, the realism check of UseCast does not compute an autocorrelation: it compares the roughness of the paths (the mean step) and the size of their spikes with those of the recent past. Roughness is linked to ρ(1) by the formula above, spikes are not. Finally, real series are not always stationary, whereas my calculation assumes it.

What I take away is that a score computed date by date compares distributions, not paths. Before using a forecast for an alert or for sizing a system, one must also check what happens from one date to the next. This is what the authors recommend: reporting the success rate next to WQL.

## Sources

- [Piao, Chen, Matsubara, Sakurai, "Are Time Series Foundation Models Ready for Real-World Deployment? A Benchmark of Real-World Laws, Paths and Events", arXiv:2612.07139, 4 December 2026 (abstract)](https://arxiv.org/abs/2612.07139)
- [Full text of the same paper](https://arxiv.org/html/2612.07139)
