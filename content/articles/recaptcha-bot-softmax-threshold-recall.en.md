---
title: "A bot passes every reCAPTCHA with a classifier that makes mistakes"
summary: "A neural network that is right 82 times out of 100 is enough to get through all of Google's image tests: softmax, the decision threshold and the confusion matrix explain why."
hook: "A program now passes every one of Google's \"I'm not a robot\" tests without being flawless: the test gives humans several tries, so it gives the program several too."
category: "perspective"
date: "2024-09-13"
written: "2024-09"
readingMinutes: 5
course: "Data Analysis and Machine Learning (3A)"
courseSlug: "data-analysis-and-machine-learning-3a"
news:
  title: "Breaking reCAPTCHAv2"
  source: "arXiv (Plesner, Vontobel, Wattenhofer)"
  url: "https://arxiv.org/abs/2409.08831"
  date: "2024-09-13"
---

On 13 September 2024, three researchers, Andreas Plesner, Tobias Vontobel and Roger Wattenhofer, post a paper on arXiv titled "Breaking reCAPTCHAv2". Their program solves 100% of the Google image captchas they give it, those grids where you tick the buses, the bicycles or the fire hydrants, whereas earlier work topped out between 68 and 71%. The detail that interests me lies elsewhere: the neural network they use gives the right class for only 82.4% of images.

## What the network really answers

The program relies on YOLOv8, a vision neural network, which the authors retrained on about 14,000 labelled images spread over 13 object classes. This is supervised learning: the model is shown examples together with the right answer, and it adjusts its parameters to recover that answer.

Such a network does not answer "bus" or "car". My third-year machine learning course recalls that multi-class classification usually puts the softmax function at the output. The network computes one score per class, then softmax turns these K scores into K positive numbers that add up to 1: each score goes through an exponential, and the result is divided by the total. Each output can then be read as the probability of belonging to the class.

Here is an example I am making up for the occasion. A tile shows a bus half hidden by a car. The network gives a score of 3 to "car", 2.5 to "bus" and 0 to the eleven other classes. The exponentials are 20.1, 12.2 and 1 for each of the eleven others, which makes 43.3 in total. Softmax therefore returns 0.46 for "car", 0.28 for "bus" and 0.02 for each of the others.

```figure
file: fig-1.en.svg
caption: One network output, two decision rules, two opposite answers
scroll: The probability bars appear, then the most-likely-class rule, then the 0.2 threshold line that gets the tile ticked
steps:
- The prompt asks for the buses. The network looks at one tile of the grid, without knowing the prompt.
- It returns 13 probabilities that add up to 1. Here 0.46 for "car", 0.28 for "bus", 0.02 for each of the eleven other classes.
- If we keep only the most likely class, the tile is filed under "car" and the bus is missed.
- The researchers' program ticks the tile as soon as the requested class exceeds 0.2. The bus at 0.28 is therefore ticked.
```

## From score to decision

The 82.4% figure measures the first rule: is the most likely class the right one? But the captcha asks a different, simpler question: is there a bus in this tile, yes or no? The authors answer it with a threshold. If the probability of the requested class exceeds 0.2, the tile is ticked. They do not justify that value. I only note that it is well above what chance among 13 classes would give (1/13 ≈ 0.08) and clearly below 0.5.

The course provides the tool for judging a threshold: the confusion matrix, which sorts the answers into true positives (TP), false positives (FP), false negatives (FN) and true negatives. Two ratios come out of it. Recall, TP / (TP + FN), is the share of the real buses that were ticked. Precision, TP / (TP + FP), is the share of ticked tiles that really contain a bus. The course's example is a medical screening: 190 sick people detected, 10 missed, 210 false alarms. Recall is 190 / 200 = 95%, precision is 190 / 400 = 47.5%, and the course concludes that it is a good screening tool but not a diagnostic one.

Lowering the threshold pushes in that direction: more tiles get ticked, fewer buses are missed, a few extra tiles are accepted.

```figure
file: fig-2.en.svg
caption: On an example grid, lowering the threshold from 0.5 to 0.2 raises recall from 2/3 to 3/3
scroll: The ticked tiles get framed on the grid, first two with the threshold at 0.5, then four with the threshold at 0.2
steps:
- An example grid of nine tiles, with the "bus" probability computed for each. Three tiles really contain a bus.
- With a threshold at 0.5, two tiles are ticked. Both are correct, but the bus scored 0.28 is missed. Recall is 2/3.
- With a threshold at 0.2, four tiles are ticked. All three buses are in, plus a tile at 0.24 that contains none.
- Recall rises to 3/3 and precision falls to 3/4. This is the screening trade-off, applied to buses.
```

## What this says about the test

An order of magnitude helps to see that the network's accuracy does not explain everything. If each tile were judged correctly with probability 0.824, independently of the others, a nine-tile grid would be perfect with probability 0.824⁹ ≈ 0.17, or one time in six. The yes-or-no question is probably easier than this calculation assumes: the right class is among the five most likely in 99.5% of cases. But a program that gets through every time is not explained by grids that are always perfect.

The explanation lies in what the "100%" measures. A captcha is not one grid, it is a series of grids, which the authors call challenges. The system serves as many as it sees fit, and the program always ends up getting through. Humans are treated the same way: the person tested by the researchers always had to solve at least two challenges, 3.5 on average, and up to 15.

The number of challenges depends mostly on what surrounds the images. With a mouse that does not move, the program has to solve 19.2 on average. With simulated mouse movements, 8.4. With cookies and a browsing history, 2.7. The gap with the human is then no longer statistically significant (p = 0.11).

```figure
file: fig-3.en.svg
caption: Mean number of challenges before getting through, according to the paper (bot measurements taken behind a VPN)
scroll: The bars appear one by one and get shorter, until the bot's bar meets the human's
steps:
- The bot answers the images but does not move the mouse. It has to solve 19.2 challenges on average to get through.
- The same bot, with simulated mouse movements, solves only 8.4.
- Cookies and a browsing history are added. It gets through in 2.7 challenges, with the same neural network.
- A human solves 3.5 on average. The gap with the bot is not statistically significant.
```

## What to take away

A rate of correct answers only means something together with the decision rule and with what the system does about errors. An imperfect classifier is enough once the threshold is set to miss nothing and another try is allowed. A test meant for humans has to tolerate their mistakes, and by the same token it tolerates those of a machine that sees about as well as they do.

The notion does not say everything. The paper does not describe how many errors reCAPTCHA accepts per grid, nor how it decides to serve one more challenge. The comparison with the human rests on a single person, with 50 to 100 runs per configuration. What the measurements do show is that the decision now hinges on cookies, history and mouse movements far more than on the images.

## Sources

- [Breaking reCAPTCHAv2, abstract on arXiv (13 September 2024)](https://arxiv.org/abs/2409.08831)
- [Breaking reCAPTCHAv2, full text](https://arxiv.org/html/2409.08831)
