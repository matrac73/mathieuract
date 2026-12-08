---
title: "OPEC+ quotas: a prisoner's dilemma replayed every year"
summary: "OPEC+ postponed its decision on production levels to June 2027. The repeated prisoner's dilemma explains why a cartel holds, and why the dispute over reference quotas weakens it."
hook: "An oil cartel only holds if each country gains more by keeping to its quota year after year than by cheating once, and the postponed OPEC+ quotas leave exactly that calculation open."
category: "perspective"
date: "2026-11-29"
written: "2026-11"
readingMinutes: 5
course: "Modélisation d_interactions stratégiques au travers des jeux (1A)"
courseSlug: "modelisation-d-interactions-strategiques-au-travers-des-jeux-1a"
news:
  title: "42nd OPEC and non-OPEC Ministerial Meeting"
  source: "OPEC"
  url: "https://www.opec.org/pr-detail/2063628-29-november-2026.html"
  date: "2026-11-29"
---

On 29 November 2026, the ministers of OPEC+ (OPEC and its allies, including Russia) were due to set production levels for 2027. They did not. Their statement adopts an assessment of each country's maximum capacity as the reference for quotas, but notes that some countries asked for further discussions until the end of March 2027, and pushes the decision to 6 June 2027. According to press reports, Iraq and Kazakhstan consider their capacity underestimated: Iraq says it can produce 5.2 million barrels per day and rejects an assessment below 5 million. Reuters, quoted by MLQ.ai, reports that Baghdad has raised the possibility of leaving the group, a few months after the United Arab Emirates did.

## One round of the game: everyone gains by cheating

A cartel cuts its output to support prices. Each member then faces the same choice: keep to its quota, or produce a little more while enjoying the high price the others maintain. The game theory course models this situation with the prisoner's dilemma, using a payoff matrix that I reuse as is. If both players cooperate, each gains 2. If only one cheats, it gains 3 and the other 0. If both cheat, each gains 1.

In this game, cheating is a strictly dominant strategy: whatever the other does, I gain more by cheating (3 instead of 2 if it complies, 1 instead of 0 if it cheats). The only Nash equilibrium, meaning the only situation where nobody gains by changing their choice alone, is therefore (cheat, cheat). Each gains 1 there, whereas the honoured deal paid 2 to each.

```figure
file: fig-1.en.svg
caption: The course's prisoner's dilemma, read as one round of the quota game between two countries
scroll: The arrows show each country sliding towards cheating, down to the cell where both lose
steps:
- Two countries, A and B, each choose to comply with their quota or to cheat. If both comply, each gains 2.
- If the other complies, cheating raises my gain from 2 to 3. The temptation exists for A and for B alike.
- If the other cheats, cheating too raises my gain from 0 to 1. Cheating is therefore better in every case.
- The only Nash equilibrium is the cell where both cheat, with a gain of 1 each instead of 2.
```

## The same game, repeated with no known end

Played once, this game dooms the cartel. But producing countries meet again every year. The course then speaks of a repeated game, and introduces a discount factor δ, between 0 and 1: a gain obtained in the next round is worth only δ times the same gain obtained today. A patient player has a δ close to 1.

The course studies the so-called "grim trigger" strategy: I cooperate as long as the other cooperates, and if it cheats once, I cheat forever. Against it, cheating brings 1 more in the round of the cheating, then costs 1 in every later round. The discounted sum of these losses is δ + δ² + δ³ + ... = δ / (1 − δ). Cheating is therefore only worthwhile if 1 > δ / (1 − δ), that is δ < 1/2. The tutorial proves the matching result: for any δ above 1/2, cooperation backed by the grim trigger strategy is a Nash equilibrium of the indefinitely repeated game.

The course adds a condition that matters here. If the game is repeated a finite and known number of times, nothing changes: in the last round cheating dominates, so it does in the one before, and so on backwards. Cooperation needs a future with no announced end.

```figure
file: fig-2.en.svg
caption: Gains per round of a country that cheats in round 4 against the grim trigger strategy
scroll: One bar sticks out in the round of the cheating, then all the following ones are cut in half
steps:
- As long as everyone honours the deal, each country gains 2 in every round.
- In round 4, the country cheats. It gains 3 instead of 2, which is 1 more, once only.
- The others respond by cheating forever. The country now gains only 1 per round, which is 1 less in every later round.
- The total loss exceeds the immediate gain as soon as δ, the weight given to the next round, is above 1/2.
```

## What the quota dispute changes in the calculation

The threshold of 1/2 comes from the numbers in the matrix. Redoing the calculation with a gain R when complying, 3 when cheating alone and 1 when everyone cheats, cooperation holds if δ ≥ (3 − R) / 2. This extension is mine, not the course's, but it follows the same proof.

A country's reference quota sets precisely its R: it is the share of the common output that it is allowed to sell. If a country is given a reference lower than what it believes it can produce, its gain from honouring the deal falls. With R = 1.5 instead of 2, the threshold rises from 0.5 to 0.75: the country must be far more patient for the deal to remain in its interest. That is how I read the Iraqi position. The oil minister, quoted by MLQ.ai, says he is negotiating to raise the production ceiling, and Iraq produced 4.49 million barrels per day in October against a target of about 4.43.

The threat of leaving acts on the other condition. A country that considers an exit gives its own repeated game an end, and the reasoning backwards from the last round applies: future punishment no longer holds it back.

```figure
file: fig-3.en.svg
caption: Minimum patience for the deal to hold, depending on what complying pays, δ = (3 − R) / 2
scroll: The threshold line is drawn, then an orange point shows the threshold rising when the quota falls
steps:
- With the course's payoffs, complying pays 2 per round and cooperation holds as soon as δ exceeds 0.5.
- If that gain changes, the threshold follows a straight line. Above it, the deal holds. Below it, cheating pays.
- A quota judged too low reduces the gain from complying. At 1.5 instead of 2, δ must be above 0.75.
```

## What the model does not say

The course assumes perfect observation: everyone sees what the others played. That is not the case here. Saudi Arabia declared 10.56 million barrels per day in October, while the independent sources used by the group estimate it at 9.19. A punishment cannot be triggered by cheating that nobody knows how to measure, and that is the point of a capacity audit.

The model has two identical players, whereas OPEC+ has about twenty, of very different sizes. Punishment also has a cost for whoever applies it: in the matrix, that player too goes from 2 to 1. Finally, temptation is not the current problem. Most members produce below their target because of the war in the Gulf. The dilemma will become concrete again when volumes return, with a global surplus that the consultancy Rystad puts at 5 million barrels per day for 2027.

My takeaway is that the postponement to 6 June is not just a calendar delay. Reference quotas are the payoffs of the game, and as long as they are not accepted by all, nobody knows whether the deal is an equilibrium.

## Sources

- [OPEC, press statement of the 42nd OPEC and non-OPEC Ministerial Meeting, 29 November 2026](https://www.opec.org/pr-detail/2063628-29-november-2026.html)
- [MLQ.ai, "OPEC+ puts off 2027 quota baselines until June as capacity row drags on", 29 November 2026](https://mlq.ai/news/opec-puts-off-2027-quota-baselines-until-june-as-capacity-row-drags-on/)
- [The Boston Report, "OPEC+ Delays Baselines, Oil Falls 20%", 30 November 2026](https://thebostonreport.com/2026/11/30/opec-fails-to-settle-production-baselines-until-june-as-oil-heads-for-a-20-november-drop)
