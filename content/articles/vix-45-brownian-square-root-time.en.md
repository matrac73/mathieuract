---
title: "A VIX of 45 means 3% a day: the √t rule of Brownian motion"
summary: "On 4 April 2025 the S&P 500 lost 6% and the VIX closed at 45.31. Brownian motion explains how to read that yearly figure at the scale of one day, and why two such sessions contradict a fixed volatility."
hook: "A fear index at 45 does not announce a stock market down 45%: it announces days that move about 3%, twice as rough as before the tariff announcement."
category: "perspective"
date: "2025-04-04"
written: "2025-04"
readingMinutes: 5
course: "Processus stochastiques groupe avancé (3A)"
courseSlug: "processus-stochastiques-groupe-avance-3a"
news:
  title: "Markets tumble with S&P and Dow down for second day after China matches Trump tariffs"
  source: "PBS NewsHour (Associated Press)"
  url: "https://www.pbs.org/newshour/politics/markets-tumble-with-sp-and-dow-down-for-second-day-after-china-matches-trump-tariffs"
  date: "2025-04-04"
---

On Friday 4 April 2025, the S&P 500, the index of 500 large American companies, lost 6% in one session and closed at 5,074 points. The day before, it had already dropped 4.8%, after Donald Trump announced on Wednesday evening tariffs of at least 10% on all imports. China answered on Friday with a 34% tax on American products. That same evening the VIX, nicknamed the fear index, closed at 45.31. It stood at 21.51 two days earlier.

## What the VIX measures

The VIX is computed by the Chicago options exchange, Cboe, from the prices of options on the S&P 500. An option is an insurance policy against a move of the index: the more investors fear large swings, the more it costs. From the price of these policies, one deduces the standard deviation the market expects for the change of the index over the next thirty days. The standard deviation is the typical size of a gap around the average.

The trap lies in the unit. The VIX is quoted at a yearly rate: 45 means "45% over one year", and nobody thinks in years on an evening of panic. To know what this represents over one day, we need a model that says how uncertainty grows with time. This is where the course comes in.

## The √t rule

The course defines standard Brownian motion as a process B with continuous paths, starting at zero, whose increments are independent and satisfy B(t) − B(s) ∼ N(0, t − s). In plain words: what happens between two instants does not depend on what happened before, and follows a normal law (the bell curve) whose variance equals the elapsed time.

Everything is in that last point. Variance is the square of the standard deviation. If the variance is proportional to the duration, the standard deviation grows like its square root. The course sums it up in one remark: the behaviour of Brownian motion "is in √t".

For a stock price, the course gives the stochastic differential equation dX = a X dt + σ X dB: at each instant, the price X receives a random shock proportional to its value, of intensity σ, which is called the volatility. Itô's formula then shows that the logarithm of the price is a Brownian motion multiplied by σ, plus a drift. The return over a duration t therefore has standard deviation σ√t.

A year has about 252 trading sessions, and √252 ≈ 15.9. A VIX of 45.31 thus corresponds to 45.31 ÷ 15.9 ≈ 2.9% per day, and to 45.31 ÷ √12 ≈ 13% over a month. Dividing by 252 would give 0.18% per day, sixteen times too little.

```figure
file: fig-1.en.svg
caption: A standard deviation of 45% over one year corresponds to 2.9% over one day, because Brownian uncertainty grows as √t
scroll: A single point at one year is joined to the origin by a grey straight line, then by an orange square-root curve on which the values at one month and one day appear.
steps:
- The VIX gives a single point. On Friday evening it reads 45: a standard deviation of 45% over one year, that is 252 sessions.
- Dividing by 252 is tempting and wrong. It would give 0.18% per day, as if uncertainty piled up in a straight line.
- Brownian increments are independent, so their variances add up. The standard deviation grows as √t, very fast at first and then more and more slowly.
- We read the curve at the right scale. 45% per year means 13% over a month and 2.9% over a single day.
```

## Two sessions the model did not expect

Let us run the same conversion on Wednesday evening, before the fall. The VIX is at 21.51, or 1.4% per day. A drop of 4.8% then amounts to 3.5 standard deviations. Under a normal law, this happens about one session in 4,000, once every seventeen years. Friday's 6% drop, measured with that same standard deviation, is worth 4.4 standard deviations: one session in 190,000, more than seven centuries of trading.

The independence of increments makes things worse. If Thursday says nothing about Friday, the probability of seeing both in a row is the product of the two, on the order of one chance in a billion. When a model declares almost impossible what we have just seen, it is the model that must be corrected, and here the faulty part is known: the volatility σ did not stay the same.

```figure
file: fig-2.en.svg
caption: The same 6% drop is implausible with Wednesday's volatility and almost ordinary with Friday evening's
scroll: A narrow bell appears, then two vertical marks far in its left tail, then an orange bell twice as wide that takes in both marks.
steps:
- On Wednesday evening, the VIX at 21.5 describes a narrow bell. The index typically moves 1.4% per session.
- On Thursday it loses 4.8%. That is 3.5 standard deviations from the centre, a gap expected one session in 4,000.
- On Friday it loses another 6%. With the same bell, that would be one session in 190,000.
- On Friday evening, the VIX at 45 describes a bell twice as wide. A drop of 6% or more now weighs one session in 55.
```

The market made this correction itself. On Thursday evening the VIX rose to 30.02, or 1.9% per day. On Friday evening, at 45.31, it announces 2.9% per day. With that standard deviation, a 6% drop is only 2.1 standard deviations, which happens one session in 55. Each evening, option prices were adjusted so that the day before became plausible again.

```figure
file: fig-3.en.svg
caption: Each evening, the daily move implied by the VIX is raised, after having been widely exceeded
scroll: Pairs of bars fill in from left to right, a low grey bar for the implied standard deviation and a tall light bar for the actual fall, up to a last orange bar followed by a question mark.
steps:
- On Wednesday evening, the VIX implies a standard deviation of 1.4% for Thursday.
- On Thursday the actual fall is 4.8%, more than three times that figure.
- On Thursday evening the implied figure rises to 1.9%. On Friday the index loses 6.0%.
- On Friday evening the implied figure moves to 2.9% per day. That is the value to carry into Monday's session.
```

## What the notion does not say

The √t rule gives a size, not a direction. A standard deviation of 2.9% per day describes a rise just as well as a fall.

It also rests on two assumptions that these two days treat roughly. In the course's example, σ is a function of time known in advance. Here it doubled in two sessions following political decisions that nobody could date: volatility is itself random, and a second equation would be needed to describe it. And large moves follow one another, which the independence of increments does not provide for.

Finally, the VIX is an insurance price, not a forecast. What I keep above all is the reading habit: divide by 16 to go from the year to the day, and remember that the figure obtained only holds until the next announcement.

## Sources

- [PBS NewsHour / Associated Press, "Markets tumble with S&P and Dow down for second day after China matches Trump tariffs", 4 April 2025](https://www.pbs.org/newshour/politics/markets-tumble-with-sp-and-dow-down-for-second-day-after-china-matches-trump-tariffs)
- [BNN Bloomberg / Associated Press, "Dow drops nearly 1,680 in biggest wipeout since 2020 as fears of fallout from tariffs shake markets", 3 April 2025](https://www.bnnbloomberg.ca/tariffs/2025/04/03/dow-drops-nearly-1680-in-biggest-wipeout-since-2020-as-fears-of-fallout-from-tariffs-shake-markets/)
- [Cboe, daily history of the VIX index (closes of 2, 3 and 4 April 2025)](https://cdn.cboe.com/api/global/us_indices/daily_prices/VIX_History.csv)
- [Cboe, presentation of the VIX index](https://www.cboe.com/tradable_products/vix/)
- [Macroption, "VIX All-Time Highs and Biggest Spikes"](https://macroption.com/vix-all-time-high)
- [Wikipedia, "VIX"](https://en.wikipedia.org/wiki/VIX)
- Course "Calcul stochastique avancé", CentraleSupélec, 2022: definition of Brownian motion, remark on the √t behaviour, example of the linear equation with multiplicative noise.
