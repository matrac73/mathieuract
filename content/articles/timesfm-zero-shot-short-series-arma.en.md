---
title: "TimesFM: forecasting a series it has never seen"
summary: "Google presents a forecasting model that extends a series with no retraining. The course explains why this works: a short series does not hold enough information to fit its own model alone."
hook: "Google's model forecasts series of numbers it has never seen because it learned elsewhere, on a hundred billion points, what a short series cannot reveal on its own."
category: "perspective"
date: "2024-02-02"
written: "2024-02"
readingMinutes: 5
course: "Séries temporelles et modèles à agents (1A)"
courseSlug: "series-temporelles-et-modeles-a-agents-1a"
news:
  title: "A decoder-only foundation model for time-series forecasting"
  source: "Google Research"
  url: "https://research.google/blog/a-decoder-only-foundation-model-for-time-series-forecasting/"
  date: "2024-02-02"
---

On 2 February 2024, two Google Research scientists, Rajat Sen and Yichen Zhou, present TimesFM, a model for time-series forecasting. A time series is a sequence of values recorded at regular intervals: sales per day, traffic per hour. The model has 200 million parameters and was trained on about 100 billion points, mostly Google Trends search-interest curves and Wikipedia page views. You hand it a series it has never seen, with no retraining at all, and it extends it. The authors call this "zero-shot" forecasting and report an accuracy close to that of models trained specifically on each dataset.

## The course method: one model per series

The course teaches the opposite approach. To forecast a series, you fit a model of its own, usually from the ARMA family. An ARMA writes today's value as a combination of past values (the AR part, the "memory") and of recent random shocks (the MA part). The Box-Jenkins method organises the work: check that the series is stationary, meaning its mean and variance do not change over time, read its autocorrelations to choose the shape of the model, then estimate the coefficients.

The autocorrelation at lag h measures how much the value on a given day resembles the value h days earlier. It is the raw material of any forecast: for an AR(1) with coefficient ρ, the course gives Corr(X_t, X_{t−h}) = ρ^h, and the best forecast for tomorrow is ρ times today's value.

Everything therefore rests on coefficients estimated from the series alone. The course devotes a section to what this costs when the series is short.

## The trouble with short series

The course puts it this way: with an ARMA(p, q), p + q parameters must be estimated, and when the number T of observations is small, the uncertainty on each one is large. It also gives an order of magnitude. An autocorrelation estimated on T points fluctuates by pure chance within a band of ±1.96/√T. For T = 100 the band is ±0.196, "wide enough to mask moderate correlations".

Take the course's example, an AR(2) with coefficients 0.5 and 0.3. The direct effect of the day before yesterday on today is 0.3. With T = 50 the band is ±0.28: the effect barely rises above the noise, and its estimate falls inside the band nearly one time in two. You then wrongly conclude that the series has only one day of memory. With T = 1000 the band drops to ±0.06 and the effect is plain to see.

```figure
file: fig-1.en.svg
caption: The chance band ±1.96/√T narrows slowly as the series gets longer
scroll: The curve is drawn, then markers appear at 50, 1000 and 512 points
steps:
- An autocorrelation estimated on T points drifts by chance within a band of ±1.96/√T. Dividing the band by 10 takes 100 times more points.
- With 50 points the band is ±0.28. A real effect of 0.3 barely rises above the noise, and you miss it nearly one time in two.
- With 1000 points the band drops to ±0.06 and the same effect becomes obvious.
- TimesFM reads at most 512 points of a series. In that zone, the series alone cannot pin down a model finely.
```

The course draws a limit of principle from this: the length of the series bounds the complexity of the model that can be identified. Fitting a rich model on a short series improves the match with the past and degrades the forecast.

## What a hundred billion points change

TimesFM reads only the last 512 points of a series, and only 64 for a monthly series, according to the paper. At 64 points the band is ±0.25. If the model had to deduce everything from that window, it would be in the position of the statistician fitting an ARMA on five years of monthly figures.

It is not, because its 200 million parameters are not estimated on the series to forecast. They were set once and for all on other series, including 3 million simulated series whose recipe the authors describe: ARMA processes, sine waves for seasons, piecewise trends. Faced with a new series, the model no longer has to estimate coefficients. It has to recognise which already-encountered shape the points it is shown resemble, then extend it. The lack of information in a short series is made up for by what millions of other series taught the model about what is plausible.

```figure
file: fig-2.en.svg
caption: Two ways to forecast, one model per series or one model for all
scroll: The classical chain appears at the top, then the TimesFM chain builds up below
steps:
- The course method. Each series gets its own ARMA, whose coefficients are estimated on its T points only.
- TimesFM is trained once on about 100 billion real points, mostly from Google Trends and Wikipedia.
- To these are added 3 million simulated series, built among other things from ARMA processes.
- A never-seen series comes in. The model reads at most 512 points of it and extends it, with no parameter re-estimated.
```

This explains the reported result. On the Monash archive, which gathers thousands of traffic, weather and demand series, TimesFM does better than ARIMA fitted series by series and is on a par with neural networks trained on the target data.

## What the notion does not say

Recognising a structure assumes there is one. The course recalls a fact observed on every market: stock returns have no measurable autocorrelation. For such a series ρ = 0 and the best forecast is the mean, whatever the model. A hundred billion training points change nothing here.

```figure
file: fig-3.en.svg
caption: The forecast of an AR(1) at horizon h is ρ^h times the last value
scroll: The observed point appears, then the forecast with memory, then the forecast without memory
steps:
- We start from the last observed value, here 1 above the mean.
- With a memory ρ = 0.7, the forecast is 0.7 then 0.49 then 0.34. It returns to the mean within a few steps.
- With no memory, ρ = 0, the forecast is the mean from the first step. No model, small or large, can do better.
```

I keep two other reservations, which the paper states itself. On the Darts benchmark, which holds only eight series, a hand-tuned ARIMA stays ahead of TimesFM. And an ARMA can be read: its coefficients say how long a shock lasts. TimesFM's 200 million parameters say nothing of the kind, and the model gives a forecast value with no error margin, probabilistic forecasting being left to future work.

## Sources

- [A decoder-only foundation model for time-series forecasting, Google Research blog, 2 February 2024](https://research.google/blog/a-decoder-only-foundation-model-for-time-series-forecasting/)
- [Das, Kong, Sen, Zhou, "A decoder-only foundation model for time-series forecasting", arXiv 2310.10688 (abstract and versions)](https://arxiv.org/abs/2310.10688)
- [Full text of the paper on arXiv](https://arxiv.org/html/2310.10688v4)
- Course "Séries temporelles et modèles à agents" (CentraleSupélec, first year), section "Model Complexity and Short Time Series" and the chapter on model selection.
