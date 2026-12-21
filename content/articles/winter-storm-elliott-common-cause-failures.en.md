---
title: "Christmas storm: when the cold takes power plants down all at once"
summary: "On December 24, 2022, 45 GW of power plants are offline on the PJM grid, nearly three times what the winter plan assumed: a reliability model with independent failures explains why this looked impossible, and the notion of common cause explains why it happens."
hook: "A power grid easily absorbs power plant failures taken one at a time; what threatens it is extreme cold that knocks them out together, as on this December 24 in the eastern United States."
category: "perspective"
date: "2022-12-24"
written: "2022-12"
readingMinutes: 5
course: "Surveillance des Systèmes (1A)"
courseSlug: "surveillance-des-systemes-1a"
news:
  title: "Request for Emergency Order Under Section 202(c) of the Federal Power Act"
  source: "PJM Interconnection, letter to the US Department of Energy"
  url: "https://www.energy.gov/sites/default/files/2022-12/PJM%20202%28c%29%20Request.pdf"
  date: "2022-12-24"
---

On this December 24, PJM, the organization that runs the power grid across a large part of the eastern United States, urgently asks the Department of Energy for permission to run its power plants beyond their emission limits. The previous evening, a sharp drop in temperatures, with winds above 40 mph, pushed demand past 135,000 MW. At the same time, about 45,000 MW of power plants, mostly thermal, are shut down or running below capacity, because of the cold or a lack of fuel, mainly gas. PJM has triggered its emergency procedures, is asking residents to turn down the heating until Christmas morning, and does not rule out power cuts.

## What the winter plan assumed

In mid-November, PJM presented its forecasts for the winter: 186.1 GW of installed capacity (1 GW = 1,000 MW), of which 16.5 GW was assumed to be offline, and a high-demand scenario that still left 14 GW of extra margin. That scenario also subtracted the loss of the largest single facility, gas and electric combined, or 6.2 GW. On December 24, outages reach nearly three times the 16.5 GW assumed.

```figure
file: fig-1.en.svg
caption: Installed capacity, assumed outages and actual outages on the PJM grid
scroll: The installed capacity bar gets eaten away from the right, first by the assumed outages, then by the December 24 outages, until it nearly reaches the demand line.
steps:
- The PJM grid has 186 GW of installed power plants. This is the stock it draws on to follow demand.
- The winter plan assumes that 16.5 GW will be offline. There is plenty left.
- On the evening of the 23rd, demand exceeds 135 GW. As long as available capacity stays above this line, the grid holds.
- On the 24th, about 45 GW are shut down or running below capacity. Had these outages coincided with the previous evening's peak, almost no margin would have been left.
```

## A grid is a "k out of n" system

In the systems monitoring course, a system is described by its structure function: each component is 1 if it works and 0 if it has failed, and the function says whether the system as a whole works. In series, everything must work. In parallel, a single component is enough. In between, a "k out of n" structure works if at least k of its n components work. The course gives the example of "2 out of 3": if each component works with probability r, the system works with probability 3r² − 2r³. With r = 0.9, this gives 0.972.

A fleet of power plants is a giant "k out of n": enough units must be running to cover demand. The course states one condition, written plainly in its objectives: these formulas hold for independent failures, meaning that one component failing does not change the chances that the others fail.

Let us run the numbers on a simplified fleet, which is not PJM's actual list: 600 units of 310 MW, or 186 GW. Each is down with a probability of about 9%, the 16.5 / 186 ratio from the winter plan. The number of units down then follows a binomial distribution: 53 units on average, or 16.5 GW, with a standard deviation (the typical spread around the average) of about 7 units, or 2.2 GW. In 95% of cases, between 12 and 21 GW are offline. Reaching 45 GW takes 145 units down, 13 standard deviations above the average. The probability is below 10⁻²⁵: in practice, never.

```figure
file: fig-2.en.svg
caption: Lost generation if each plant fails independently of the others (simplified fleet)
scroll: A narrow bell curve takes shape around 16.5 GW, then the 45 GW line appears far to the right, where the curve is at zero.
steps:
- If each unit fails on its own, with a 9% chance, the lost capacity clusters around 16.5 GW.
- The bell is narrow: 95% of cases fall between 12 and 21 GW. The more units there are, the more failures average out.
- On December 24, about 45 GW are offline, far to the right of the bell.
- With independent failures, this level would sit 13 standard deviations above the average: a probability below 10⁻²⁵.
```

## The cold is a common cause

The arithmetic is right; it is the assumption that breaks. The course defines the failure rate as the instantaneous risk of failure for a component that has worked until now. This rate is not a constant of the machine: it depends on the conditions the machine goes through. When it is very cold everywhere at the same time, it rises for every plant at once: equipment suffers from freezing, and gas, which many plants depend on, becomes hard to get. This is what is called a common cause of failure.

The model then becomes a mixture of two situations. On an ordinary day, each unit has a 9% chance of being down. On a day of deep cold, this figure rises for all of them, for instance to 24%, the 45 / 186 ratio seen on December 24. The probability of losing 45 GW is then roughly the probability of such a cold spell, multiplied by about one chance in two. If this cold came, as an assumption for the example, on one winter day in a hundred, the risk would be about 0.5% per day, no longer 10⁻²⁵. The large number of plants no longer protects: failures only average out if they are independent.

```figure
file: fig-3.en.svg
caption: With a common cause, a second bump appears around 45 GW
scroll: Next to the bell of ordinary days, a second orange bell takes shape around 45 GW, linked to the first by an arrow.
steps:
- On an ordinary day, each unit has about a 9% chance of being down: the bell stays around 16.5 GW.
- Deep cold raises the failure rate of every unit at once, here to 24%: the whole bell moves to 45 GW.
- The weight of this second bump is the probability of such a cold spell. That, and not the number of plants, sets the risk.
- The risk of a large loss does not come from isolated failures piling up, but from one cause that hits everyone.
```

## What to take away

Redundancy, meaning having more components than needed, protects against independent failures. It protects poorly against a common cause. The course's "N-1" rule, which requires the system to keep working after losing one component, belongs to the same family: the 6.2 GW margin for the largest single loss covers one incident, not a cold spell that hits dozens of plants. For this kind of risk, an average is not enough. The course offers the CVaR, the average loss over the worst cases, for instance the worst 5% of days: it is the measure that sees the second bump.

The notion has its limits. It says why a figure deemed impossible happens, not why each plant gave out: a frozen sensor, insufficient gas pressure or a failed start, the outages will have to be examined one by one. Nor does it say how much protection against the cold would cost, or who should pay for it.

## Sources

- [PJM, letter to the US Department of Energy, December 24, 2022 (emergency order request)](https://www.energy.gov/sites/default/files/2022-12/PJM%20202%28c%29%20Request.pdf)
- [PJM Inside Lines, "PJM Asks Consumers To Conserve Electricity", December 24, 2022](https://insidelines.pjm.com/pjm-asks-consumers-to-conserve-electricity/)
- [PJM, "2022 Winter Reliability Forum", presentation of November 17, 2022](https://secure.in.gov/iurc/files/1.-PJM_2022-2023-Winter-Readiness_for-IURC_Nov-17.pdf)
