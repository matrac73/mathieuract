---
title: "Pfizer's vaccine: looking before the end without cheating"
summary: "Pfizer and BioNTech report more than 90% efficacy after an early look at their trial. The stopping time, a notion from the probability course, says when such a look is honest."
hook: "Looking at a trial's results before the end raises the risk of a false alarm, but with fewer than ten vaccinated people among 94 cases, Pfizer's announcement cannot be a fluke."
category: "perspective"
date: "2020-11-09"
written: "2020-11"
readingMinutes: 5
course: "Probabilités Avancées (2A)"
courseSlug: "probabilites-avancees-2a"
news:
  title: "Covid-19 vaccine from Pfizer and BioNTech is strongly effective, early data from large trial indicate"
  source: "STAT"
  url: "https://www.statnews.com/2020/11/09/covid-19-vaccine-from-pfizer-and-biontech-is-strongly-effective-early-data-from-large-trial-indicate/"
  date: "2020-11-09"
---

On Monday 9 November, Pfizer and BioNTech announce that their Covid-19 vaccine cuts the number of cases by more than 90%. The figure comes from an analysis run before the end of the trial. Looking at results along the way is not harmless, and the advanced probability course has a precise word for it: the stopping time.

## What was announced

The trial has 43,538 volunteers, of whom 38,955 have received both doses, of vaccine or of placebo (a product with no effect). Then one waits, and counts those who fall ill. The plan called for a first look at 32 cases, then a final analysis at 164. In late October, the companies gave up the look at 32 and pushed it back to 62, after a discussion with the US drug regulator. They also stopped confirming cases as they came in and stored the samples. When testing resumed, there were already 94 confirmed cases.

An independent committee, the only one that knows who received what, met on Sunday 8 November. It passed on only the conclusion: more than 90% efficacy. The split of the 94 cases between the two groups is not published, and according to STAT the companies themselves do not know it.

```figure
file: fig-2.en.svg
caption: The trial's calendar is counted in confirmed cases, not in days
scroll: The planned looks appear on the axis of cases, the first one is crossed out then pushed back, and the actual look lands at 94
steps:
- The initial plan sets two appointments, counted in cases. A first look at 32 and the final analysis at 164.
- In late October, the look at 32 is dropped and pushed back to 62. The decision is made without knowing the results.
- Testing resumes and the counter is already at 94. The analysis of 8 November covers these 94 cases.
- The companies see only the number of cases. Only the independent committee knows who was vaccinated, and it reports only the conclusion.
```

## The stopping time and what it forbids

Suppose the vaccine does nothing and the two groups have the same size. Each new case then falls in one group or the other like a coin toss. I write Xn for the gap, after n cases, between the number of cases under placebo and under vaccine. This gap goes up or down by 1 with each case, with no trend. It is a martingale: a process whose best forecast for tomorrow, knowing the whole past, is its value today.

The moment when one decides to conclude is itself random. The course notes call a stopping time "a random time whose realisation depends only on the information known up to its value". Their example: the first time Xn exceeds 1 is a stopping time, because having observed the past is enough to know it has happened. The last time Xn exceeds 1 is not one, because you would need to know everything that follows.

The stopping theorem says that if X is a martingale and T a bounded stopping time, then E[XT] = E[X0]. On average, the gap at the moment one stops is zero, whatever the rule. The course concludes that there is no winning strategy in finite time in a fair game.

But the theorem speaks of an average, not of the probability of crossing a threshold. Take 100 cases and declare the vaccine effective if the gap reaches 20, that is 60 against 40. If one looks only at the end, chance alone gives this result 2.8% of the time. If one looks after every case and stops as soon as the gap reaches 20, the figure becomes 4.6%. The theorem still holds, because the stories that do not stop end at about −1 on average. Only, nobody announces those.

```figure
file: fig-1.en.svg
caption: With a useless vaccine, watching the gap all the time multiplies false alarms
scroll: Trajectories of the gap are drawn from left to right, a threshold appears, then one trajectory crosses it before falling back
steps:
- Useless vaccine, equal groups. Each case moves the gap up or down by 1, like a coin toss. The gap wanders around zero.
- Set a threshold of 20, that is 60 cases against 40. If one looks only at the hundredth case, chance alone exceeds it 2.8% of the time.
- This trajectory touches the threshold at the sixtieth case, then falls back. Whoever watches continuously stops there and claims victory.
- By stopping at the first crossing, the false alarm rises to 4.6%. Looking more often means giving yourself more chances to be wrong.
```

## What this says about the announcement

A serious trial answers this problem in two ways. It writes the stopping rule before starting, in number of cases and not in dates. And it makes early looks more demanding: according to STAT, at 32 cases, fewer than six of them had to be vaccinated to announce a success.

The October change of schedule then raises a precise question. A stopping time may depend on the past, but only on the information available to whoever decides. The companies do not see the gap, only the total. Their decision to push back the look therefore could not rely on a favourable trajectory. That is the role of the independent committee: to separate the one who sees the gap from the one who chooses when to look.

There remains the size of the effect. An efficacy above 90% with equal groups means at most 8 vaccinated people among the 94 cases. With a coin toss, one would expect 47, give or take 5. Eight or fewer has less than one chance in 100 million billion. An early look can double the probability of a false alarm, it cannot manufacture a gap like this one.

```figure
file: fig-3.en.svg
caption: The announced result is out of reach of chance, early look or not
scroll: The bell curve of chance is drawn around 47, then the trial's result appears on the far left, away from the curve
steps:
- If the vaccine is useless, the number of vaccinated people among 94 cases follows a bell curve centred on 47.
- In 95% of draws, this number falls between 38 and 56. The standard deviation, which measures the width of the bell, is about 5.
- More than 90% efficacy means at most 8 vaccinated people among the 94 cases.
- This point lies 8 standard deviations from the centre. Chance produces it less than once in 100 million billion.
```

## What the notion does not say

My calculation simplifies. I assume equal groups and a vaccine with no effect at all, whereas the real analysis plan has its own thresholds, which the press release does not detail.

Above all, the stopping time protects against one error only: taking a lucky streak for an effect. It says nothing about how long protection lasts, about severe forms or about transmission without symptoms, three unknowns that STAT points out. And the results are for now neither published nor reviewed by other researchers. The trial continues until 164 cases.

## Sources

- [STAT, "Covid-19 vaccine from Pfizer and BioNTech is strongly effective, early data from large trial indicate", 9 November 2020](https://www.statnews.com/2020/11/09/covid-19-vaccine-from-pfizer-and-biontech-is-strongly-effective-early-data-from-large-trial-indicate/)
- [Science News, "Pfizer's COVID-19 vaccine is 90% effective, preliminary trial data show", 9 November 2020](https://www.sciencenews.org/article/coronavirus-covid-19-vaccine-pfizer-effective-early-trial-data)
- Advanced Probability course notes, CentraleSupélec: chapter 1.3 (stopping times) and chapter 2.3 (stopping theorem)
