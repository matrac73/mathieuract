---
title: "A neural network puts mathematicians on the trail of a theorem"
summary: "DeepMind publishes in Nature a method where a neural network spots a link between two families of numbers attached to knots; the theorem itself rests on a variable built by hand."
hook: "A neural network showed mathematicians where to look, but the theorem fits in a single hand-built variable, tied to the result by a plain straight line."
category: "perspective"
date: "2021-12-01"
written: "2021-12"
readingMinutes: 5
course: "Machine Learning (2A)"
courseSlug: "machine-learning-2a"
news:
  title: "Exploring the beauty of pure mathematics in novel ways"
  source: "DeepMind"
  url: "https://deepmind.google/discover/blog/exploring-the-beauty-of-pure-mathematics-in-novel-ways/"
  date: "2021-12-01"
---

## What happened

On 1 December 2021, DeepMind publishes a paper in Nature written with mathematicians from Oxford (Marc Lackenby, András Juhász) and Sydney (Geordie Williamson). The team uses machine learning to spot regularities in large tables of mathematical objects, then lets the mathematicians turn them into statements and prove them. Two results come out of it: a new lead on a conjecture in representation theory that has been open for nearly forty years, and a theorem in knot theory.

I focus on the second. A knot, for a mathematician, is a closed loop in space. It comes with invariants, meaning numbers that do not change when the loop is deformed without being cut. Some come from algebra, such as the signature, which is an integer. Others come from geometry, such as the volume. Nobody had connected the signature to the geometric measurements. The paper shows that this connection exists.

## The notion: building the right variable

Supervised learning means learning a function that predicts a label from input variables, on known examples, and then judging it on examples that were set aside. The course stresses a point that is easy to forget: the choice of variables matters as much as the choice of model.

One of the course assignments shows it with numbers. The task is to predict the star rating of an Amazon review with a linear regression, from four numbers: verified purchase or not, length of the review, number of "helpful" votes, total number of votes. With these four variables and their pairwise products, the mean squared error on the test data is 0.649. The solution then adds a fifth variable, the ratio helpful votes / (total votes + 1). The test error drops to 0.585. The model has not changed. It simply could not produce a quotient on its own: a linear regression adds and weights, it does not divide. This is what the course calls the bias of a model, the error that comes from its shape being unable to follow the real relationship.

A neural network, with its successive layers, has far less bias: it can approximate a quotient without being told. In return, it does not say what it has found. It gives a prediction, not a formula.

## What this sheds light on

The team works in three stages, and each matches a move from the course.

First stage: a network with three hidden layers of 300 neurons receives the geometric measurements of a knot and must predict its signature. On knots it has never seen, it is right 78% of the time, where chance would give 25%. This is the test on held-out data, used here as a detection instrument: if the model generalises, there is a relationship to find. The paper notes that the converse is false. A model that fails does not prove there is nothing there.

```figure
file: fig-1.en.svg
caption: Accuracy of four predictors of the signature on held-out knots
scroll: The bars appear one by one, from chance to the straight line on a single variable, which reaches the same height as the network.
steps:
- Answering at random gives the right signature one time in four.
- A neural network fed all the geometric measurements of the knot reaches 78%. So there is a link between geometry and signature.
- A second network, restricted to the three most influential measurements, does about as well. The link goes through them.
- A plain straight line drawn on a single variable, built from these three measurements, also reaches 78%. The network is no longer needed.
```

Second stage: knowing where to look. To train a network, one computes the derivative of the error with respect to each weight, by backpropagation. The authors do the same computation, but with respect to each input, and average its absolute value over all the knots. An input with a large derivative is one the prediction is sensitive to. Three measurements stand out, all tied to the shape of the knot seen from very close: the real and imaginary parts of a complex number μ, and a real number λ.

```figure
file: fig-2.en.svg
caption: Sensitivity of the prediction to each input measurement (indicative heights)
scroll: The sensitivity bars fill in, three of them clearly exceed the others, then they merge into a single variable.
steps:
- The network receives several geometric measurements for each knot. The question is which ones matter in its prediction.
- Each input is nudged slightly and one looks at how much the error moves. For most measurements, it moves little.
- Three measurements dominate: the real and imaginary parts of μ, and λ.
- Marc Lackenby combines them into one variable, the natural slope, defined as the real part of the quotient λ/μ.
```

Third stage: the move from the Amazon review assignment. Lackenby builds a new variable by hand, the natural slope, equal to Re(λ/μ). It is a quotient, like the vote ratio. Once this variable is in place, a straight line is enough: a linear model on the slope alone reaches 78% on the test set, as much as the network. The authors conclude that the slope holds all the information the network was using.

A linear relationship in one variable is something a mathematician can write down and attack. The theorem they prove says that the gap between twice the signature and the slope is bounded by a constant multiplied by the volume of the knot and divided by the cube of its injectivity radius, another geometric measurement.

```figure
file: fig-3.en.svg
caption: Signature and natural slope, schematic points; the band stands for the bound in the theorem
scroll: The knots appear as points, a straight line runs through them, then a band frames the gaps.
steps:
- Each point is a knot. The signature only takes even integer values, the slope varies continuously.
- The points line up around a straight line: the signature is roughly half the slope.
- The theorem bounds the gap to this line. The width of the band depends on the volume of the knot and on its injectivity radius.
```

## What the notion does not say

The network proved nothing. A first conjecture inspired by the data, with a bound depending on the volume alone, was in fact refuted by counterexamples built on purpose. The final statement and its proof are the work of mathematicians.

An accuracy of 78% does not say that a statement is true either. It says that it is worth looking. And a sensitivity measure tells which inputs matter, not how to combine them: going from three bars taller than the others to Re(λ/μ) took someone who knew the geometric meaning of these numbers.

Finally, the authors acknowledge that the method requires being able to produce large numbers of examples, here more than a million knots, and that some relationships will remain hard to learn this way. What I mostly take away is the unusual use of the model: it is not trained to be used, it is trained to learn which variable to build, and then it is set aside.

## Sources

- [Exploring the beauty of pure mathematics in novel ways, DeepMind, 1 December 2021](https://deepmind.google/discover/blog/exploring-the-beauty-of-pure-mathematics-in-novel-ways/)
- [Advancing mathematics by guiding human intuition with AI, Nature 600, 70-74, 1 December 2021 (full text on PubMed Central)](https://pmc.ncbi.nlm.nih.gov/articles/PMC8636249/)
- [The signature and cusp geometry of hyperbolic knots, arXiv:2111.15323, 30 November 2021](https://arxiv.org/abs/2111.15323)
