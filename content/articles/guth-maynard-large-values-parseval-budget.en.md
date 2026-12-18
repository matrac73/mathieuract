---
title: "Guth and Maynard: a sum of waves has a budget of peaks"
summary: "Parseval's identity limits how often a sum of waves can be large; Guth and Maynard beat that bound at the critical point, and primes can now be counted over shorter intervals."
hook: "A sum of waves has a fixed energy, so it has few peaks; Guth and Maynard count even fewer than Ingham did in 1940, which lets primes be counted over shorter intervals."
category: "perspective"
date: "2024-05-31"
written: "2024-05"
readingMinutes: 5
course: "Analyse Harmonique (3A)"
courseSlug: "analyse-harmonique-3a"
news:
  title: "New large value estimates for Dirichlet polynomials"
  source: "arXiv (Larry Guth, James Maynard)"
  url: "https://arxiv.org/abs/2405.20552"
  date: "2024-05-31"
---

On 31 May 2024, Larry Guth (MIT) and James Maynard (Oxford) post a paper on arXiv titled "New large value estimates for Dirichlet polynomials". They prove that a certain sum of waves, tied to the prime numbers, takes large values less often than anyone could show until now. From this they derive a better bound on the zeros of the Riemann zeta function that would lie off the line where they are expected, and a sharper result on how primes are distributed. The benchmark they beat goes back to Albert Ingham, in 1940.

## A sum of waves and its peaks

The central object is called a Dirichlet polynomial. Of length N, it is a sum D(t) = Σ bₙ n^(it), for n running from N to 2N, with coefficients bₙ of modulus at most 1. Since n^(it) = e^(it·log n), each term is a wave of size 1 turning at frequency log n. D(t) therefore stacks about N waves. If they all line up, |D(t)| is about N; most of the time they partly cancel and |D(t)| stays of order √N.

The "large values" question is this: over a time span T, how many times, at instants at least 1 apart, can the sum exceed a threshold V lying between √N and N?

## Parseval: an energy budget

In the harmonic analysis course, Parseval's identity says that for a function u in L²(T), ∫|u|² = Σ|û(k)|²: the energy of the function is the sum of the energies of its Fourier coefficients. It follows from the fact that the waves e^(2ikπt) form an orthonormal family (each has energy 1, two different waves have zero inner product), and from Pythagoras' theorem. The course also often uses Markov's inequality: the measure of the set where |u| exceeds µ is at most (1/µ)·∫|u|.

Put together, these two ideas bound the peaks. For D, the frequencies log n are not integers, so orthogonality is only approximate: two neighbouring frequencies differ by log(n+1) − log n ≈ 1/N, and one has to observe for a time of order N to tell them apart. As soon as T ≥ N, the mean of |D(t)|² is therefore of order Σ|bₙ|², about N at most. The total energy is roughly T × N, each peak above V uses at least V² of it, and there are at most about T × N / V² peaks. Guth and Maynard recall this "simple orthogonality argument" at the start of their paper, and note that Ingham's bound ultimately rests on it.

```figure
file: fig-1.en.svg
caption: The mean energy fixed by Parseval limits the number of peaks (N = 100, T = 1,000)
scroll: The rectangle of mean energy is restacked into a column that rises to the threshold, and its width gives the maximum number of peaks.
steps:
- D(t) adds up 100 waves of size 1. Its typical size is √100 = 10, its maximum 100 if they all line up.
- Parseval: on average, |D(t)|² is about 100. Over a span T = 1,000, the total energy is about 100,000.
- We count the peaks where |D| exceeds V ≈ 32, that is |D|² above 1,000. Each peak of width 1 costs at least 1,000.
- The budget pays for at most 100,000 / 1,000 = 100 peaks. This is the bound T × N / V² that Markov draws from Parseval.
```

## The corner at V = N^(3/4)

For very high peaks, another estimate, credited to Montgomery, Halász and Huxley, does better than Parseval. Guth and Maynard's paper pinpoints the situation that blocks progress: sums of length N = T^(4/5) and peaks of size V = N^(3/4). There, both classical bounds give exactly the same result, at most T^(3/5) peaks, and neither goes lower. Their theorem gives T^(13/25), an exponent of 0.52 instead of 0.60.

With T = 10^25, that means sums of N = 10^20 waves, a threshold V = 10^15, and a bound that drops from about 10^15 peaks to about 10^13, up to factors that grow more slowly than any power of T. The authors point out that their estimate is the best one only for peaks between about N^(7/10) and N^(8/10): elsewhere, the older bounds remain stronger.

```figure
file: fig-2.en.svg
caption: Exponent of the maximum number of peaks as a function of their height, for N = T^(4/5)
scroll: Two classical lines cross and form a corner, then a third line passes below that corner.
steps:
- Orthogonality bound (Parseval and Markov): the higher the threshold V = N^σ, the fewer peaks there can be.
- Huxley's bound does better for very high peaks. The two cross at σ = 3/4, where both give T^0.6.
- Guth and Maynard's bound passes below this corner between σ = 0.70 and σ = 0.80.
- At the critical point, the exponent falls from 0.60 to 0.52: for T = 10^25, from 10^15 to 10^13 peaks.
```

## From peaks to primes

The link with the primes goes through the zeros of zeta. The Riemann hypothesis states that they all have real part equal to 1/2. A zero with a larger real part would force an associated Dirichlet polynomial to take a very large value. Fewer possible peaks therefore means fewer possible such zeros: in the zero density estimate, the exponent goes from 12/5, due to Huxley, to 30/13.

These zeros are what makes the count of primes irregular. Having fewer of them guarantees that the interval [x, x + y] contains the expected number of primes as soon as y exceeds x^(17/30 + ε), where this was known from x^(7/12). For x = 10^60, windows shrink from about 10^35 to about 10^34. For almost all x, the exponent goes from 1/6 to 2/15.

```figure
file: fig-3.en.svg
caption: The chain linking the bound on peaks to the distribution of primes
scroll: Four blocks appear one below the other, from the hypothetical zero down to the prime intervals.
steps:
- We look at zeros of zeta that would lie off the line of real part 1/2.
- Each of these zeros would force a large peak of a Dirichlet polynomial.
- Bounding the number of peaks therefore bounds the number of such zeros: the exponent goes from 12/5 to 30/13.
- With fewer possible zeros, primes can be counted over intervals of length x^(17/30) instead of x^(7/12).
```

## What to take away

Parseval gives a budget, and that budget only looks at the total energy: it accepts that the energy could be concentrated in scattered peaks, without asking whether waves of frequencies log n can really line up that often. To go below T^(3/5), one has to use the particular structure of these frequencies, which is what the paper does. What I take from the course is that Parseval's identity sets the starting limit, and that the difficulty of the problem begins beyond it.

The result says nothing about the Riemann hypothesis itself. It rules out no zero off the line: it limits how many there can be. The gains show up in exponents, with ε and o(1) terms, and they are modest on the scale of the numbers: a factor of 10 on the window length for x = 10^60.

## Sources

- [Larry Guth, James Maynard, "New large value estimates for Dirichlet polynomials", arXiv:2405.20552, 31 May 2024 (abstract)](https://arxiv.org/abs/2405.20552)
- [Same paper, HTML version v1 (introduction, Theorems 1.1 and 1.2, Corollaries 1.3 and 1.4)](https://arxiv.org/html/2405.20552v1)
- [Quanta Magazine, "Sensational Proof Delivers New Insights Into Prime Numbers"](https://www.quantamagazine.org/sensational-proof-delivers-new-insights-into-prime-numbers-20240715/)
