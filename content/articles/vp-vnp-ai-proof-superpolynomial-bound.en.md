---
title: "VP ≠ VNP: what the AI-announced proof says, and what it does not"
summary: "Anthropic and OpenAI say they have proved Valiant's conjecture. The line between polynomial and non-polynomial, from my first-year algorithms course, is enough to read the bound and to see why P versus NP is still open."
hook: "An AI says it has proved that a calculation nearly identical to an easy one cannot be made fast using additions and multiplications alone; this does not settle P versus NP."
category: "perspective"
date: "2026-11-23"
written: "2026-11"
readingMinutes: 5
course: "Algorithmique et Complexité (1A)"
courseSlug: "algorithmique-et-complexite-1a"
news:
  title: "VP ≠ VNP over every field"
  source: "Anthropic"
  url: "https://github.com/anthropics/formal-math/tree/main/vp-vnp"
  date: "2026-11-23"
---

On 23 November, Anthropic posted a 70-page paper, signed by its Claude model, that claims to prove a conjecture stated by Valiant in 1979 and written VP ≠ VNP. On the same day, OpenAI published its own proof of the same statement. Both texts come with a version written for Lean, a piece of software that checks a proof step by step. Anthropic's repository states two things: no mathematician has checked the proof yet, and the result does not settle the P versus NP question.

To understand what is being claimed, one idea from the first-year algorithms course is enough: the line between what is polynomial and what is not.

## The line drawn in the course: polynomial or not

The course sorts problems by how the number of operations grows with the size n of the input. A problem is in the class P if it can be solved by an algorithm of polynomial complexity, meaning n², n³ or n to some fixed power. It is in the class NP if its solutions can be verified in polynomial time. My notes put it this way: sometimes, checking that a proposal is indeed a solution is much easier than finding it. Nobody knows whether P = NP.

Valiant's conjecture moves this question into a narrower setting. Only additions and multiplications are allowed, and we count how many are needed to compute a formula. VP gathers the formulas that can be computed with a polynomial number of operations. VNP gathers those that can be written as a sum, over a very large number of candidates, of terms that are each easy to compute.

Two formulas on a square table of numbers (a matrix) serve as the example. The determinant and the permanent add up exactly the same products. The determinant puts a minus sign in front of half of them, the permanent puts none.

```figure
file: fig-1.en.svg
caption: Determinant and permanent: the same products, one sign apart, and costs that have nothing in common
scroll: The two products of the matrix appear, then the determinant, then the permanent, and finally the cost of each for a large matrix
steps:
- In a 2 × 2 matrix, we form two products, one per diagonal. Here 1 × 4 = 4 and 2 × 3 = 6.
- The determinant subtracts the second product from the first. We get 4 − 6 = −2.
- The permanent adds the two products. We get 4 + 6 = 10. The recipe is the same, only the sign changes.
- For a 100 × 100 matrix, we know how to compute the determinant in about one million operations (n³). For the permanent, the best known method needs on the order of 2ⁿ, about 10³⁰.
```

The determinant is in VP. The permanent plays in VNP the role that the SAT problem plays in NP in the course: every formula in VNP can be brought back to it. Showing that the permanent has no polynomial computation is therefore enough to separate the two classes. This is the principle of reduction, which expresses the idea that one problem is harder than another.

## What the bound says exactly

The theorem announced by Anthropic is a lower bound, a floor. For a large enough matrix of size n, any computation of the permanent by additions and multiplications needs more than n^(c × (log n)^(1/3)) operations, where c is a positive constant. OpenAI obtains a floor of a similar shape.

The exponent is not fixed: it grows with n, very slowly. To make this concrete, I take c = 1 and the logarithm in base 2, which the paper does not guarantee. For n = 2²⁷, about 134 million, the exponent is 3 and the floor equals n³. For n = 2⁶⁴, the exponent is 4. It takes n = 2¹⁰⁰⁰ to reach 10. This is slow, but unbounded: whatever polynomial n^k you pick, the floor ends up above it. That is exactly what "non-polynomial" means.

```figure
file: fig-2.en.svg
caption: The proven floor overtakes every polynomial, but stays very far from 2ⁿ (constant taken equal to 1)
scroll: The straight lines of the polynomials are drawn, then the nearly vertical 2ⁿ curve, then the proven floor, which ends up crossing n³
steps:
- On logarithmic scales, a polynomial is a straight line. The higher the power, the steeper the line.
- The best known method for the permanent costs about 2ⁿ operations. On this chart, its curve rises almost vertically.
- The proven floor is a curve that bends upward little by little. The true cost of the permanent lies between this floor and the 2ⁿ curve.
- The floor starts below the n³ line and crosses it around n = 2²⁷. It will cross any other line in the same way. So the permanent is not in VP.
```

The chart also shows how modest the result is. Between the floor and the 2ⁿ ceiling, the gap remains huge. The proof says the permanent is not polynomial; it does not say it is exponential.

## What this does not say

The course points out that a polynomial algorithm is not necessarily fast. The line should be read in the other direction with the same care: a non-polynomial floor only starts to hurt at very large sizes.

Above all, the floor holds for a restricted model of computation. A computer does much more than add and multiply: it tests, compares, manipulates bits. Lance Fortnow, a complexity theorist, stresses this in his post of 24 November: algebraic circuits can be much weaker than general computation, and VP ≠ VNP does not imply a separation for the latter. P versus NP remains, in his words, out of reach.

```figure
file: fig-3.en.svg
caption: A separation proved in algebraic computation does not carry over to general computation
scroll: The algebraic world receives its result, then the world of general computation appears on the right, and the passage from one to the other is crossed out
steps:
- In algebraic computation, only addition and multiplication are allowed. VP holds the formulas with polynomial cost, VNP is larger.
- The announced result places the permanent inside VNP but outside VP. The two classes are therefore different.
- General computation also allows tests and bit manipulation. The analogous question there sets P against NP, and it remains unanswered.
- A floor established for a reduced toolbox says nothing about a richer one. P versus NP stays open.
```

Two reservations to finish. A lower bound shows that a computation is hard; it provides no fast method and therefore weakens no encryption. And the Lean check has a limit that Anthropic's repository states itself: the software checks the steps of the proof, but no machine checks that the formal statement says what is claimed. That reading falls to mathematicians, and it is under way.

## Sources

- [Anthropic, formal-math repository: "VP ≠ VNP over every field"](https://github.com/anthropics/formal-math/tree/main/vp-vnp)
- [Lance Fortnow, Computational Complexity, 24 November 2026](https://blog.computationalcomplexity.org/2026/11/vp-vnp.html)
- [Scott Aaronson, Shtetl-Optimized, 24 November 2026](https://scottaaronson.blog/?p=10362)
- [Interesting Engineering, 23 November 2026](https://interestingengineering.com/ai-robotics/claude-proves-vp-not-vnp-valiant-conjecture)
- [DataCamp, status of the announcements as of 1 December 2026](https://www.datacamp.com/blog/p-vs-np-ai-rumor)
- [Kingy AI, tracker of the announcements and checks](https://kingy.ai/blog/p-vs-np-race-tracker/)
