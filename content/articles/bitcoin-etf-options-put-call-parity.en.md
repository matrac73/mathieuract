---
title: "Bitcoin ETF options: four calls for every put, but prices that stay tied"
summary: "On the first day of options on BlackRock's bitcoin fund, upside bets swamped downside bets in volume. Put-call parity explains why their prices cannot drift apart."
hook: "On day one of options on BlackRock's bitcoin fund, four upside bets traded for every downside bet, yet arbitrage stops the price of one from drifting away from the price of the other."
category: "perspective"
date: "2024-11-19"
written: "2024-11"
readingMinutes: 5
course: "Marchés financiers (2A)"
courseSlug: "marches-financiers-2a"
news:
  title: "BlackRock Bitcoin ETF's 'unheard of' first-day options trading volume pushes BTC to new all-time high"
  source: "The Block"
  url: "https://www.theblock.co/post/327357/blackrock-bitcoin-etfs-unheard-of-first-day-options-trading-volume-pushes-btc-to-new-all-time-high"
  date: "2024-11-19"
---

## What happened

On Tuesday 19 November 2024, the first options on IBIT started trading in the United States. IBIT is BlackRock's exchange-traded fund that holds bitcoins: buying a share amounts to owning a small piece of bitcoin through an ordinary brokerage account. The US regulator, the SEC, had approved these options on 20 September.

On the first day, 354,000 contracts changed hands, for just under 1.9 billion dollars of exposure, according to the tally of James Seyffart, an analyst at Bloomberg. His colleague Eric Balchunas calls the figure "unheard of for day one". Above all, 289,000 of those contracts were calls, against 65,000 puts: 4.4 upside bets for every downside bet. That same afternoon, bitcoin touched 93,900 dollars, a record.

## What the course says: two baskets worth the same

An option is a right, not an obligation. A call gives the right to buy a share at a price fixed in advance, the strike price K, until a given date, the expiry. A put gives the right to sell at that price. The call pays off if the share rises above K, the put if it falls below.

The financial markets course rests on one assumption: the absence of arbitrage opportunities. An arbitrage is a certain gain, with no stake and no risk. If two baskets of assets pay exactly the same thing in every scenario, they must cost the same today. Otherwise, you sell the dearer one, buy the cheaper one and pocket the difference.

Put-call parity, which the exam papers ask students to use as a basic tool, applies this idea to two baskets. The first: buy a call and sell a put with the same strike and the same expiry. At expiry, if the share is worth S, this basket always pays S − K, whether the share went up or down. The second: buy the share and borrow enough to owe K at expiry. It also pays S − K. So the two baskets have the same price today:

C − P = S − discounted K

where C is the price of the call, P the price of the put, S the price of the share, and "discounted K" the amount to borrow today in order to owe K at expiry.

```figure
file: fig-1.en.svg
caption: A long call and a short put together pay the same as the share financed by a loan
scroll: The payoffs of the call and then of the short put are drawn, then their sum appears as a single orange line.
steps:
- The long call pays nothing while the share stays below the 50 dollar strike, then gains one dollar per dollar of rise.
- The short put costs nothing above 50 dollars, and loses one dollar per dollar of fall below it.
- Added together, the two form a straight line: the payoff is always the share price minus 50 dollars, as if you owned the share while owing 50 dollars.
```

I take round numbers, chosen for illustration and not read off the market. The share is worth 50 dollars, the strike is 50 dollars, expiry is in one month, and you need to borrow 49.80 dollars today to owe 50 dollars in a month. Parity requires C − P = 50 − 49.80 = 0.20 dollar. If the call is worth 4.00 dollars, the put is therefore worth 3.80 dollars.

Suppose a crowd of buyers pushes the call to 4.50 dollars while the put does not move. I sell the call (+4.50), buy the put (−3.80), buy the share (−50) and borrow 49.80 dollars. I am left with 0.50 dollar in my pocket. At expiry, the share, the put and the short call are together worth 50 dollars whatever happens, just enough to repay the loan. The 0.50 dollar is earned without risk. As long as that gap exists, professionals repeat the trade, which pushes the call down, the put up or the share up, until the equality returns.

```figure
file: fig-2.en.svg
caption: When demand pushes the call alone, arbitrage restores the equality by lifting the put
scroll: The table fills in row by row, a 0.50 dollar gap is boxed, then a last row closes it.
steps:
- In balance, the call is worth 4.00 dollars and the put 3.80 dollars. Their difference, 0.20 dollar, equals the share price minus the loan.
- The crowd buys calls and pushes their price to 4.50 dollars. The difference becomes 0.70 dollar while the share and the loan have not moved.
- The two baskets pay the same thing but no longer cost the same. Selling the dearer one and buying the other earns 0.50 dollar without risk.
- Arbitrageurs act until the gap closes. Here the put rises to 4.30 dollars: it got dearer although almost nobody was asking for it.
```

## What this explains about 19 November

The figure of 4.4 calls for one put measures volumes, that is, who wants what. It does not say that calls became expensive relative to puts, because parity forbids it. The enthusiasm of call buyers can only go to two places. Either all options get dearer together, calls and puts with the same strike. Or the share itself goes up.

That second channel is concrete. Whoever sells a call to the crowd does not want to bet against it: they hedge by buying shares of the fund, and the fund then buys bitcoins. This is the mechanism described by the commentator Ran Neuner, quoted by Cointelegraph: net buying of the fund, which causes net buying of bitcoin. Parity explains why this pressure does not stay locked inside the options market.

```figure
file: fig-3.en.svg
caption: Call and put volumes can diverge, their prices cannot
scroll: Two volume bars appear, then their ratio, then the relation that ties the prices.
steps:
- On the first day, 289,000 calls traded against 65,000 puts.
- That is 4.4 calls for every put: buyers are mostly betting on a rise.
- Prices, however, stay tied by parity. The demand for calls shows up in the price of puts or in the price of the share.
```

## What parity does not say

The exact equality holds for European options, which can only be exercised at expiry. Options on IBIT are American: they can be exercised at any time. An exam exercise from the course shows that an American call is worth as much as a European call. That is not true of the put, which is worth a little more. The equality then becomes a bracket: in my example, C − P lies between 0 and 0.20 dollar. The tie is looser, but it still holds.

Parity also assumes that one can buy, sell and borrow with no fees and no limits. In practice there are fees, and a cap of 25,000 contracts per participant on these options. Finally, it says nothing about the level of prices. It does not know whether bitcoin is worth 93,900 dollars or half that: it only says that, given that price, the call and the put cannot tell two different stories.

## Sources

- [The Block, "BlackRock Bitcoin ETF's 'unheard of' first-day options trading volume pushes BTC to new all-time high", 19 November 2024](https://www.theblock.co/post/327357/blackrock-bitcoin-etfs-unheard-of-first-day-options-trading-volume-pushes-btc-to-new-all-time-high)
- [The Block, "Spot Bitcoin ETF options trading goes live: What traders need to know", 19 November 2024](https://www.theblock.co/post/327306/spot-bitcoin-etf-options-trading-goes-live-what-traders-need-to-know)
- [CoinDesk, article of 20 November 2024 on the first day of IBIT options](https://www.coindesk.com/markets/2024/11/20/bitcoin-etf-options-attract-2b-on-day-one-shifting-btcs-market-structure)
- [Cointelegraph, article of 20 November 2024 on the first day of IBIT options](https://cointelegraph.com/news/blackrock-bitcoin-etf-options-unheard-of-day-one-volume)
- [SEC, release no. 34-101128 of 20 September 2024 approving options on IBIT (summary read in search results)](https://sec.gov/files/rules/sro/ise/2024/34-101128.pdf)
- Marchés financiers (2A) course, CentraleSupélec: 2024-2025 final exam, exercises "Chooser option" and "American/European option".
