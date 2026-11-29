---
title: "MicroStrategy and its bitcoins: how much to stake on a good bet"
summary: "Software maker MicroStrategy writes down its bitcoins by $917.8 million and changes chief executive. The Kelly criterion explains why the size of a bet matters as much as the bet itself."
hook: "Even a bet that wins on average makes you poorer if you stake too much: software maker MicroStrategy, which bought $4 billion of bitcoin partly on credit, shows what that looks like."
category: "perspective"
date: "2022-08-02"
written: "2022-08"
readingMinutes: 5
course: "Séries temporelles et modèles à agents (1A)"
courseSlug: "series-temporelles-et-modeles-a-agents-1a"
news:
  title: "MicroStrategy Announces Second Quarter 2022 Financial Results and Separation of Chairman and CEO Roles"
  source: "MicroStrategy"
  url: "https://www.sec.gov/Archives/edgar/data/1050446/000156459022027479/mstr-ex991_8.htm"
  date: "2022-08-02"
---

On 2 August 2022, MicroStrategy publishes its second-quarter accounts. This American maker of data analytics software sells $122.1 million over the quarter and reports a net loss of $1.062 billion. The cause is a $917.8 million impairment on its bitcoins: the company holds about 129,699 of them, bought for $3.977 billion, or $30,664 each on average, while the price stood at $18,895 on 30 June. The same release announces that Michael Saylor, who started these purchases, hands the chief executive role to Phong Le from 8 August and becomes executive chairman, in charge of the bitcoin strategy among other things.

I do not know whether bitcoin is a good investment, and this article does not settle it. The question I find interesting is a different one: assuming the bet is good, what share of your means should go into it? The time series course I took at CentraleSupélec answers it in its very first chapter, with the Kelly criterion.

## A game that wins on average, and yet

The course starts from a very simple game. At each round a coin is tossed: heads, the capital staked is multiplied by 2; tails, it is divided by 2. On average, this game pays. With 100 euros you get 200 or 50, so 125 on average, a gain of 25% per round.

Yet a player who stakes everything at each round does not get richer. A win followed by a loss brings them back to where they started: 100, then 200, then 100. Gains and losses do not add up, they multiply, and a 50% drop wipes out a 100% rise. The course draws a rule from this: when bets are multiplicative, what matters in the long run is not the average gain but the average of the logarithm of the gain, that is, the growth rate of an ordinary player over a large number of rounds.

```figure
file: fig-1.en.svg
caption: The same game, one win then one loss, with three stake sizes
scroll: Three lines start from 100; the larger the stake, the higher they climb, and the lower they fall back.
steps:
- Full stake. The capital doubles, then it is halved. Back to 100: the player has gained nothing, although the game pays 25% per round on average.
- Half stake. The half kept aside cushions the loss: 100 becomes 150, then 112.5. The cautious player ends up ahead.
- A 150% stake, borrowing half of one's capital. The win is bigger, 250, but the loss that follows leaves 62.5. The largest stake finishes last.
```

## The Kelly fraction

If you stake only a fraction k of your capital at each round, the capital is multiplied by (1 − k + 2k) when you win and by (1 − k + k/2) when you lose. The average growth rate per round is ½ ln(1 + k) + ½ ln(1 − k/2). The course shows that this expression has a single maximum, the Kelly fraction, written k*. Here, k* = 1/2: staking half, the capital is multiplied by 1.125 every two rounds, about +6.1% per round. After twenty rounds, 100 euros are typically worth 325.

The course adds a remark that is the heart of the matter: staking more than k* reduces growth and can lead to ruin, even in a favourable game. At k = 1, growth is zero. Beyond that, you have to borrow. At k = 1.5, the capital is multiplied by 0.625 every two rounds: after twenty rounds, less than one euro is left out of 100. At k = 2, a single loss is enough to wipe out everything.

```figure
file: fig-2.en.svg
caption: Growth of capital per round against the share staked, in the "doubled or halved" game
scroll: The curve rises up to the half stake, returns to zero at the full stake, then plunges once you borrow.
steps:
- Between a zero stake and a full stake, growth per round draws a hump. At both ends, the capital does not grow.
- The top is the Kelly fraction. Staking half, the capital gains about 6.1% per round.
- Beyond 100%, you are staking borrowed money, and growth turns negative. At 150%, the capital loses about 21% per round.
- At 200%, a single loss takes the whole capital. The game has not changed, it still wins on average.
```

## What this says about MicroStrategy

The Kelly criterion says that the size of the stake is a decision as important as the choice of the bet. So let us look at the size.

The bitcoins cost $3.977 billion to a company whose software business sells $122.1 million per quarter: at the current pace, that is about eight years of sales. Part of the purchases was made on credit. The release names three borrowings whose proceeds were used to buy bitcoin, for $1.026 billion, $487.2 million and $190.5 million, about $1.7 billion in total. On 30 June, long-term debt stands at $2.375 billion, and the bitcoins are worth $2.451 billion at the market price.

```figure
file: fig-3.en.svg
caption: MicroStrategy's accounts on 30 June 2022, in billions of dollars
scroll: Four bars appear one after the other: sales, price paid, value of the bitcoins, debt.
steps:
- The original business, software, sells $0.12 billion per quarter.
- The company paid $3.98 billion for its bitcoins, about eight years of sales.
- At the 30 June price, these bitcoins are worth $2.45 billion, 38% less than their purchase price.
- Long-term debt is $2.37 billion. The value of the bitcoins has come down almost to that level.
```

In Kelly's terms, the company sits in the right-hand part of the curve, where the stake exceeds what you own. In that zone the outcome no longer depends only on the final value of the bet, but on the path taken: a 38% drop on a position financed by debt weighs much more than a 38% drop on savings you can leave untouched. Management says it has not sold a single bitcoin and intends to hold them for the long term. The criterion is a reminder that, to benefit from the long term, you first have to be able to get through the losses along the way.

## What the notion does not say

The Kelly criterion does not say that the bet is bad. Nor does it give the right fraction for bitcoin: you would need to know the probabilities and the size of the rises and falls, which a coin provides and a market does not. The rest of the course shows, besides, that financial returns have extremes more frequent than those of a normal distribution, which argues for stakes smaller than the naive calculation.

The comparison also has its limits. Corporate debt is not a casino stake: most of MicroStrategy's is repayable several years from now, and the company is not forced to sell because the price is falling today. What I take from it is simpler: between a good bet and a good outcome, there is the size of the stake.

## Sources

- [MicroStrategy, second quarter 2022 results and separation of Chairman and CEO roles (press release filed with the SEC)](https://www.sec.gov/Archives/edgar/data/1050446/000156459022027479/mstr-ex991_8.htm)
- [Decrypt, "MicroStrategy Reports $917M Bitcoin Impairment Charge as Saylor Steps Aside", 2 August 2022](https://decrypt.co/106573/microstrategy-reports-917m-bitcoin-impairment-as-saylor-steps-aside)
- Course "Séries temporelles et modèles à agents", CentraleSupélec: chapter 1, section "Long-run growth: the Kelly criterion"
