---
title: "The insulin pump that stops asking about meals, and the delay that holds it back"
summary: "MiniMed wants to drop meal announcements on its insulin pumps. The delay margin from my control course explains why the announcement existed, and why it stays available as an option."
hook: "An insulin pump can do without meal announcements, but not without the quarter of an hour insulin takes to act: that delay forces it to correct slowly, or blood sugar starts to swing."
category: "perspective"
date: "2026-11-25"
written: "2026-11"
readingMinutes: 5
course: "Automatique (2A)"
courseSlug: "automatique-2a"
news:
  title: "MiniMed reports 9% sales growth, citing strong pump demand"
  source: "Drug Delivery Business News"
  url: "https://www.drugdeliverybusiness.com/minimed-reports-9-sales-growth-citing-strong-pump-demand/"
  date: "2026-11-25"
---

## What happened

On 24 November, the insulin pump maker MiniMed presented its quarterly results. It confirmed that the pivotal clinical trial of Vivera is fully enrolled, that the file will go to the FDA, the US drug and device regulator, in the first half of 2027, and that a US launch is planned for the second half. Vivera is a so-called fully closed-loop algorithm: it sets the insulin flow on its own, without the person with diabetes counting carbohydrates or announcing meals.

The chief executive, Que Dallara, put it this way: carb counting is the last manual task, and Vivera turns it into a dial. Those who want the best result can still flag their meals, and those who do not want to deal with it can skip it. The stated goal is to spend more than 70% of the time in the target glucose range without entering anything.

## A closed loop with a delay

In control engineering, a closed loop is a system that measures its own output in order to correct itself. Here, a sensor reads blood glucose (the sugar level in the blood), the algorithm compares it with the target, and the pump injects more or less insulin. My course covered a close cousin in a tutorial: regulating the blood pressure of a patient in surgery with a drug pump, knowing that the drug takes 60 seconds to reach its target.

```figure
file: fig-1.en.svg
caption: The loop of an automated insulin pump, its delay, and the shortcut of the meal announcement
scroll: The loop diagram fills in: the insulin delay lights up, then the meal arrives, then the announcement shortcut appears as a dashed line
steps:
- The sensor measures glucose, the algorithm compares it with the target and drives the pump. This is a closed loop, it corrects itself by watching its own result.
- The weak point is the body itself. A rapid-acting insulin only starts to work after about a quarter of an hour.
- A meal pushes glucose up. The loop only finds out once the rise has been measured, and then still waits for the insulin to act.
- Announcing the meal warns the algorithm before the rise. Vivera makes this shortcut optional, it does not remove it.
```

That delay is the whole problem. A rapid-acting insulin starts to work about 15 minutes after injection, and its effect peaks after one to two hours. The course calls this a pure delay: the command arrives intact, only later. A delay τ does not change the size of the reaction, it shifts its phase by ω × τ, where ω is how fast the signal varies. A loop stays stable as long as it has phase margin left, meaning some distance before the point where the correction arrives out of step and amplifies the error instead of reducing it. The course notes derive the delay margin from it, Mτ = Mφ / ωc: the phase margin divided by the crossover frequency ωc, which measures how fast the loop is. It is the largest delay the loop can absorb before it oscillates.

## A worked example

I take a deliberately simple model, which is mine and not MiniMed's. Every minute the pump corrects a fraction K of the gap to the target, and the effect arrives 15 minutes later. The phase margin is then 90° − K × τ × 57.3 (the factor 57.3 converts radians to degrees).

With K = 3.5% per minute, the margin is 60°, the value the course aims for in several exercises. The delay margin is 1.05 / 0.035 ≈ 30 minutes: the loop could take an extra delay of that order. If I triple the gain, to 10.5% per minute, the margin falls to zero and glucose oscillates forever, with a period of 4 × τ = 60 minutes.

```figure
file: fig-2.en.svg
caption: Response of the simple model to a glucose gap, for two gain settings (15-minute delay)
scroll: A 15-minute plateau, then a light curve that settles on the target, then an orange curve that crosses it and oscillates
steps:
- At the start, glucose is above the target. The pump reacts at once, but nothing moves for 15 minutes.
- With a gain of 3.5% per minute, the gap closes in about fifty minutes and barely overshoots the target.
- With a gain three times stronger, the pump injects too much before it sees the effect. Glucose dives below the target, then climbs back.
- The oscillation no longer dies out, with a trough every 60 minutes. Below the target lies hypoglycaemia, the risk everyone wants to avoid.
```

## What this says about the announcement

So the delay puts a ceiling on how fast the loop can be. In my example, the safe setting takes close to an hour to erase a gap. A meal does not wait. The loop alone always arrives after it, and it cannot make up that time by hitting harder.

```figure
file: fig-3.en.svg
caption: Phase margin of the simple model against gain, for a 15-minute delay and then a 5-minute delay
scroll: A straight line falls as the gain rises, two points land on it, then a second, shallower line appears
steps:
- The faster the pump corrects, the more the phase margin melts. With a 15-minute delay, it loses about 8.6° per point of gain.
- To keep a 60° margin, the gain has to stay at 3.5% of the gap per minute.
- At 10.5% per minute, the margin is zero. This is the oscillation of the previous figure.
- With a 5-minute delay, the same margin would allow a gain three times stronger. The delay, not the computing, is the limit.
```

The meal announcement goes around that ceiling. It delivers the information before the error exists, and the insulin leaves early. That path does not go through the loop, so it uses up no stability margin. This is why current systems ask for it, and why removing it has a cost. In June, MedTech Dive reported the early tests of the algorithm: about 82% of the time in the target range with announced meals, about 74% without. Que Dallara's "dial" describes exactly this trade-off.

## What the notion does not say

My model is a caricature. The real action of insulin is not a plain shift, it spreads over two to four hours, and, as with the drug in my tutorial, sensitivity depends on the patient. Margins exist precisely, the course says, to account for modelling errors. According to MedTech Dive, MiniMed first designed its algorithm on a simulator of about 20,000 virtual patients.

Nor do I know what is inside Vivera, which is surely more than a plain gain. A smarter algorithm can anticipate, but it cannot shorten the delay. The pivotal trial data are not published, and they are what the system should be judged on. What I take away: dropping the announcement is a deliberate trade between comfort and precision, and its limit sits in the body more than in the software.

## Sources

- [MiniMed reports 9% sales growth, citing strong pump demand, Drug Delivery Business News, 25 November 2026](https://www.drugdeliverybusiness.com/minimed-reports-9-sales-growth-citing-strong-pump-demand/)
- [MiniMed Group, Q2 fiscal 2027 earnings call transcript, 24 November 2026](https://stockanalysis.com/stocks/mmed/transcripts/742186-q2-2027/)
- [MiniMed is in the lead as diabetes tech firms focus on fully closed loop, MedTech Dive, 9 June 2026](https://www.medtechdive.com/news/minimed-is-in-the-lead-as-diabetes-tech-firms-focus-on-fully-closed-loop/822446/)
- [Rapid-acting insulin among therapies to help control diabetes, UCLA Health, 9 August 2020](https://www.uclahealth.org/news/article/rapid-acting-insulin-among-therapies-to-help-control-diabetes)
