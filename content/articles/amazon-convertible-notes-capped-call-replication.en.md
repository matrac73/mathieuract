---
title: "Amazon borrows at 0.75%: what the rate leaves out"
summary: "Amazon is raising $13 billion in convertible notes at 0.75%. Splitting the deal into a bond and options, as in the course's static replication exercise, recovers its real cost."
hook: "Amazon borrows $13 billion at 0.75% because the lender also gets a right on the share; once that right is counted, the loan costs at least 4.6% a year."
category: "perspective"
date: "2026-12-01"
written: "2026-12"
readingMinutes: 5
course: "Marchés financiers (2A)"
courseSlug: "marches-financiers-2a"
news:
  title: "Amazon.com, Inc. Announces Pricing of $13 Billion 0.75% Convertible Senior Notes"
  source: "Amazon"
  url: "https://press.aboutamazon.com/2026/12/amazon-com-inc-announces-pricing-of-13-billion-0-75-convertible-senior-notes"
  date: "2026-12-01"
---

On December 1, 2026, Amazon set the terms of a $13 billion loan. The notes pay 0.75% interest a year and will be repaid on January 15, 2030. They are convertible notes: if the share rises above $341.23, which is 30% more than its price that day ($262.48), the lender also collects the rise beyond that threshold. On the same day, Amazon bought options called "capped calls" from banks for $1.385 billion, with a cap at $524.96.

A rate of 0.75% looks very low. The financial markets course gives the method to see what it hides: cut the deal into simple pieces, then add up their prices.

## One note, two pieces

A bond is a loan: you pay $1,000, you receive interest, then you get $1,000 back at maturity. A call is an option to buy: the right to buy a share at a price fixed in advance, the strike price. If the share ends at S and the strike price is K, the call pays S − K when S is above K, and nothing otherwise. The course writes this gain (S − K)+ and calls it the payoff.

Amazon's release says each $1,000 note converts on the basis of 2.9306 shares. And 1,000 ÷ 2.9306 = $341.23. As long as the share stays below that threshold, the lender gets the $1,000 back. Above it, the lender receives the value of 2.9306 shares. If the share ends at $400, that is 2.9306 × 400 = $1,172. So the note is worth exactly one bond plus 2.9306 calls with a strike price of $341.23.

```figure
file: fig-1.en.svg
caption: What the lender receives at maturity, depending on Amazon's share price
scroll: The flat line of the bond appears, then the slope of the call is added beyond $341
steps:
- Amazon's share is worth $262 on the day of the issue. We look at what the lender will collect in 2030, per $1,000 lent, depending on the price reached.
- A plain bond pays back $1,000 whatever the share price. It is a flat line.
- The convertible note adds a call. Beyond $341, the lender receives the value of 2.9306 shares and the line rises.
- Example. If the share ends at $400, the lender receives 2.9306 × 400 = $1,172 instead of $1,000.
```

## The course's rule: prices add up

An exam exercise from the course, titled "Static Replication", asks you to show the following. If a payoff X can be written as a sum of calls, X = a1 × (S − K1)+ + a2 × (S − K2)+ + …, then its price is the same sum applied to the prices of the calls: P(X) = a1 × C(K1) + a2 × C(K2) + …, where C(K) is the price of the call with strike price K. The coefficients can be negative: selling a call counts as −1.

The reason is the absence of arbitrage opportunity, the course's basic assumption: you cannot make money for sure without taking any risk. If the package cost more than the sum of its pieces, you would only need to sell the package and buy the pieces to pocket the difference without risk. Buyers would rush in and the gap would close.

## What the capped call changes

The capped call Amazon buys pays the rise of the share between $341.23 and $524.96, and nothing more beyond. It is a call bought at $341.23 minus a call sold at $524.96. Let us add up Amazon's positions: a call sold at $341.23 (the one inside the note), a call bought at $341.23, a call sold at $524.96. The first two cancel out. What remains is a call sold at $524.96, twice the current share price.

```figure
file: fig-2.en.svg
caption: What Amazon owes, receives and really bears, per share, depending on the price at maturity
scroll: Three curves stack up, the one owed to lenders, the one received from banks, then their difference in orange
steps:
- Amazon owes the holders the rise of the share beyond $341. This is the payoff of a call sold.
- The capped call bought from the banks pays that rise back, but only up to $525. Beyond that, the amount received is capped at $184 per share.
- The difference is what Amazon still bears. It is zero up to $525, then it rises. This is the payoff of a call at $525.
- Example at $600. Amazon owes $259 per share, receives $184 from the banks and bears $75.
```

The addition rule then gives the real cost. The $1.385 billion paid for the capped call amounts to $106.5 per $1,000 note. After fees, the release reports net proceeds of $12.96 billion. So Amazon is left with about $890 per note. In return, Amazon has sold two things: a bond at 0.75% and a call at $524.96. A call cannot be worth less than zero, so the bond alone is worth at most $890.

Receiving $890 today, paying $7.50 of interest a year and handing back $1,000 a little more than three years later amounts, by my calculation, to borrowing at about 4.6% a year. That is a minimum, since the call at $524.96 is worth something.

```figure
file: fig-3.en.svg
caption: The balance of the deal for each $1,000 note issued
scroll: The bar of $1,000 received splits up while the list of Amazon's commitments gets simpler
steps:
- For each note, investors pay Amazon $1,000.
- In return, Amazon promises to pay back $1,000 in 2030, to pay 0.75% a year, and gives away a call at $341.
- Amazon pays $106.5 to the banks for the capped call. The call at $341 is cancelled, and a call sold at $525 remains.
- Amazon keeps about $890. So the bond alone is worth at most $890, which corresponds to a rate of at least 4.6% a year.
```

## What to take away

The headline 0.75% is not the price of money. Lenders accept low interest because they receive a call on top, and Amazon immediately spends part of the sum to buy back most of that call. Once the pieces are separated, we find the rate of an ordinary loan again, plus a limited bet: Amazon only hands value to its lenders if the share doubles.

The method has its limits. It says how the prices of the pieces are linked, not what each call is worth: for that, you need a model of how the share moves, such as the binomial model of the course. My calculation also ignores taxes and the early redemption clauses. Finally, the release warns that the banks that sold the capped call hedge themselves by trading Amazon shares, which can move the price. The course's reasoning assumes, on the contrary, that you can buy and sell without moving prices.

## Sources

- [Amazon.com, Inc. Announces Pricing of $13 Billion 0.75% Convertible Senior Notes, Amazon press release, December 1, 2026](https://press.aboutamazon.com/2026/12/amazon-com-inc-announces-pricing-of-13-billion-0-75-convertible-senior-notes)
