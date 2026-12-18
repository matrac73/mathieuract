---
title: "A quantum attack on ML-KEM: fast, but along which parameter?"
summary: "Anthropic published a quasi-polynomial quantum algorithm against the problem behind ML-KEM; parameterized complexity explains why it has no practical reach."
hook: "Anthropic's quantum attack is only fast along a setting that the standards keep fixed; along the one they raise for security, its cost explodes, which is why it poses no practical threat."
category: "perspective"
date: "2026-11-30"
written: "2026-11"
readingMinutes: 5
course: "ALGO+ (3A)"
courseSlug: "algo-3a"
news:
  title: "Galactic quasi-polynomial quantum algorithms for integral and module lattices, and three other lattice papers"
  source: "Anthropic (formal-math repository on GitHub)"
  url: "https://github.com/anthropics/formal-math/tree/main/lattices"
  date: "2026-11-30"
---

On 30 November, Anthropic published four mathematics papers on lattice-based cryptography, together with a formal verification in Lean, a program that checks proofs step by step. The main result is a quantum algorithm for Module-LWE, the problem underneath ML-KEM, the key-exchange mechanism designed to withstand future quantum computers. At Cloudflare, 73% of human traffic is already encrypted this way.

The phrase that went around was "quasi-polynomial", which sounds like "almost easy". Yet Anthropic's repository says its algorithms "are not practical for the parameter sets of ML-KEM and ML-DSA", and Cloudflare estimates that running them on those parameters would take more resources than exist in our galaxy. Both statements are true at once. Seeing why takes one idea from the advanced algorithms course (ALGO+) I took in my third year: a complexity has to be read parameter by parameter.

## A complexity is read parameter by parameter

The course uses the example of vertex cover. You have a graph, say crossroads joined by streets, and you look for k crossroads such that every street touches at least one of them. The naive method lists every group of k vertices out of n and tests each one: its cost is O(n^(k+1)), and the course notes that "with k and n this algorithm quickly becomes inefficient". A recursive algorithm, which for each street tries one end and then the other, costs O(n · 2^k).

With n = 1,000 and k = 10, the first method needs around 10³³ operations, the second about a million. The difference does not come from n but from where k sits: in the exponent of n in the first case, in a separate factor in the second. The course calls an algorithm FPT ("fixed-parameter tractable") when its cost can be written f(κ) · poly(n): all the blow-up is confined to a function of the parameter κ, and the size n only enters polynomially. It puts in a broader class, XP, the problems solved in time |I|^f(κ), where the parameter climbs into the exponent.

The lesson: saying an algorithm is "polynomial" or "quasi-polynomial" only means something once you say which quantity grows and which one stays fixed.

```figure
file: fig-1.en.svg
caption: Two algorithms for the same problem, depending on whether k is in the exponent or set apart
scroll: Two lines start from the same point; one climbs to 10⁶³, the other stays almost flat.
steps:
- Exhaustive search costs n^(k+1). On a logarithmic scale its cost rises in a straight line, by a factor of 1,000 each time k grows by 1.
- The recursive algorithm costs n · 2^k. The parameter k has been taken out of the exponent of n: the cost only doubles with each step of k.
- At k = 10 the gap is 10³³ against 10⁶ operations, with the same n. Where the parameter sits makes the difference.
```

## Quasi-polynomial in n, explosive in k

A "module" lattice such as the one in ML-KEM is described by two numbers: the degree n of a polynomial, and the rank k, the number of stacked blocks. The standard fixes n = 256 for all its versions and sets the security level with the rank: k = 2 for ML-KEM-512, 3 for ML-KEM-768, 4 for ML-KEM-1024.

Anthropic's repository states the proven bound for Module-LWE as a running time of 2^(c · k⁸ · (log₂ n)²), where c is a constant. For a fixed rank this is quasi-polynomial in n: it can be rewritten n^(c · k⁸ · log₂ n), an exponent that only grows with the logarithm of n. That is the new part, and PostQuantum.com's analysis notes that this dependence on n is much better than anyone expected.

But in ML-KEM, n does not move. The rank k does, and k sits at the eighth power in the exponent. With log₂ 256 = 8, so (log₂ n)² = 64, the exponent is, in units of c:

- ML-KEM-512 (k = 2): 256 × 64 = 16,384;
- same rank, n doubled to 512: 256 × 81 = 20,736, i.e. × 1.27;
- ML-KEM-768 (k = 3): 6,561 × 64 = 419,904, i.e. × 25.6;
- ML-KEM-1024 (k = 4): 65,536 × 64 = 4,194,304, i.e. × 256.

These ratios do not depend on c. In the course's terms, the rank plays the role of the parameter κ, but it sits in the exponent, as in exhaustive search, and is moreover multiplied by the logarithm of n: this is even further from an FPT algorithm. Cloudflare puts it its own way: when you raise the security level of ML-KEM, the attack's cost is exponential, not quasi-polynomial. PostQuantum.com draws the practical consequence: ML-KEM-512, with the lowest rank, has the thinnest margin.

```figure
file: fig-2.en.svg
caption: The exponent of the attack's cost, depending on which setting varies
scroll: The bars barely lengthen when n doubles, then leap when the rank goes from 2 to 3 and then 4.
steps:
- For ML-KEM-512 the rank is 2 and the degree 256: the exponent is 16,384 times the constant c.
- Doubling the degree n only multiplies the exponent by 1.27. That is what "quasi-polynomial in n" means.
- Moving to rank 3, as in ML-KEM-768, multiplies the exponent by 25.6.
- Moving to rank 4, as in ML-KEM-1024, multiplies it by 256. And the rank is exactly what the standard raises to gain security.
```

## What this gives in orders of magnitude

These schemes aim for an attack cost of at least 2^128 operations for their smallest version; that is the figure Cloudflare recalls for ML-DSA, the signature algorithm of the same family. PostQuantum.com's analysis puts the full attack on ML-KEM-512 at far more than 2^1000 quantum operations. For comparison, it recalls that a bound by Seth Lloyd (2001) puts the number of elementary operations the universe could have performed since its beginning at about 2^399, and that Shor's algorithm against Bitcoin keys is estimated at about 2^26 gates. Following the shape of the bound, moving to ML-KEM-1024 multiplies the exponent by a further 256.

```figure
file: fig-3.en.svg
caption: The estimated cost of the attack, placed among other orders of magnitude
scroll: Markers light up from left to right on a scale of powers of 2, up to the attack that runs off the chart.
steps:
- A practical quantum attack, such as Shor against Bitcoin keys, is estimated at about 2^26 gates.
- Post-quantum schemes aim for at least 2^128 operations to break their smallest version.
- About 2^399: Seth Lloyd's bound on the number of operations performed by the universe since its beginning.
- The attack on ML-KEM-512 goes far beyond 2^1000; for ML-KEM-1024, the bound multiplies the exponent by a further 256.
```

## What to take away

The "quasi-polynomial" label is accurate, but it describes growth in n, the setting the standards have fixed. In k, the one they raise, the cost explodes. That is why the attack threatens no deployed system: Cloudflare calls it "purely theoretical".

The notion does not say everything. An asymptotic bound does not tell you whether its constants will come down, and PostQuantum.com expects the attack to improve. Nor does it say that better algorithms do not exist: it classifies the one we have. Finally, Cloudflare moved its target for fully post-quantum traffic from 2029 to 2027, but it cited its own risk analysis and a joint statement from US agencies, not these papers alone. What I mostly keep is the reflex the course teaches: faced with "polynomial" or "quasi-polynomial", first ask: in what?

## Sources

- [Anthropic, formal-math repository: lattice papers and Lean formalization](https://github.com/anthropics/formal-math/tree/main/lattices)
- [Cloudflare, "Post-quantum cryptography is still safe" (1 December 2026, updated 3 December)](https://blog.cloudflare.com/pq-is-still-safe/)
- [PostQuantum.com, "Anthropic Lattice Attack: What It Means for ML-KEM" (1 December 2026)](https://postquantum.com/post-quantum/anthropic-lattice-attack-ml-kem/)
- [DEV Community, "December 2026 PQC News"](https://dev.to/u11d/december-2026-pqc-news-accelerating-your-migration-strategy-jp8)
- ALGO+ (3A) course, "Cours 3: FPTAS, FPT (parameterized complexity)"
