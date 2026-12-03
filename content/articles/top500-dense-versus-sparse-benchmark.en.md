---
title: "The world's fastest supercomputer is fastest mostly on one calculation"
summary: "The November 2026 TOP500 ranks machines on a dense matrix factorization. On a sparse conjugate gradient, the leader keeps only 1% of its speed, and the high performance computing course explains why."
hook: "The world ranking of supercomputers rests on a calculation that flatters them: on a test closer to real simulations, the fastest machine keeps only 1% of its speed."
category: "perspective"
date: "2026-11-16"
written: "2026-11"
readingMinutes: 5
course: "Calcul Haute Performance (2A)"
courseSlug: "calcul-haute-performance-2a"
news:
  title: "TOP500, 68th edition: LineShine stays No. 1, only 27 new systems"
  source: "TOP500"
  url: "https://top500.org/lists/top500/2026/11/"
  date: "2026-11-16"
---

## What the November ranking says

On 16 November 2026, at the SC26 conference in Chicago, the TOP500 published its 68th list of the most powerful supercomputers. The top ten have not moved since June, and only 27 machines are new, the smallest number ever recorded. In first place, China's LineShine, installed in Shenzhen, reaches 2,198 petaflops with 13.8 million computing cores. One petaflop is a million billion operations per second on decimal numbers.

That figure comes from one specific test, HPL. The same list gives the result of a second test, HPCG. LineShine is first there too, but with 22 petaflops, a hundred times less. Same machine, same day, two speeds a factor of one hundred apart: this is what the high performance computing course helps to understand.

```figure
file: fig-1.en.svg
caption: Speed of the same machines on the dense test (HPL) and on the sparse test (HPCG), at the same scale
scroll: The long bars of the dense test appear, then the bars of the sparse test, almost invisible at the same scale, and finally the special case of Fugaku
steps:
- The official ranking rests on the dense test, HPL. LineShine reaches 2,198 petaflops, ahead of El Capitan and Frontier. Fugaku, ninth, is at 442.
- On the second test, HPCG, the same machines fall to 22, 17 and 14 petaflops. At the same scale, the bars can barely be seen.
- For the top three, the sparse test amounts to only 1% of the speed shown in the ranking.
- Fugaku is the exception. With 16 petaflops, it keeps 3.6% of its speed and moves from ninth to third place.
```

## Two ways of solving Ax = b

Both tests solve the same problem: a system of linear equations Ax = b, where A is a table of numbers called a matrix. It is the central problem of the course, because most physical simulations come down to it. The course presents two families of methods, and each test uses one of them.

HPL uses the direct method. The matrix is dense, meaning that almost all of its coefficients are non-zero, and it is factorized into a product LU of two triangular matrices. The rules of the test require this factorization, which costs about 2/3 × n³ operations for a matrix of size n. The course says of this method that it is "very costly" because it requires "a large number of arithmetic operations".

For a supercomputer, this flaw is a piece of luck. The course shows it on the product of two matrices: there are 3n² coefficients to handle for n³ operations. With n = 1,000, that makes 3 million numbers and 1 billion multiplications, or 333 multiplications per number. When well coded, "the computing time (n³) should dominate over the time spent accessing" memory (n²). The trick is to cut the matrix into blocks small enough to fit in the cache, the small fast memory sitting next to the processor. Each number is read once, then reused hundreds of times without going back to memory.

HPCG uses the iterative conjugate gradient method, on a sparse matrix, meaning one made almost entirely of zeros. This is the case in simulations: each point of a mesh only interacts with its neighbours. Take an example of my own: one million unknowns and 7 non-zero coefficients per row. To process one row of the matrix-vector product, the machine reads 7 coefficients and 7 values of the vector, for 7 multiplications. That is half a multiplication per number read, and there are too many of these numbers to fit in the cache.

```figure
file: fig-2.en.svg
caption: Number of multiplications done per number read from memory, for a dense matrix and for a sparse matrix
scroll: The dense matrix appears on the left with its count, then the sparse matrix on the right, reduced to a few diagonals, with its own
steps:
- The product of two dense matrices of size 1,000 handles 3 million numbers.
- It takes 1 billion multiplications, or 333 per number read. The processor computes for a long time on what it already holds in its cache.
- A sparse matrix coming from a simulation has only a few non-zero coefficients per row, 7 here.
- Each row takes 14 reads for 7 multiplications. The processor spends its time waiting for numbers, not computing.
```

## Why the machine loses 99% of its speed

The first brake is therefore memory. In the dense test, the processor is the limiting factor, and it is the processor that the ranking measures. In the sparse test, the calculation moves at the pace at which numbers arrive from memory.

The second brake is communication. The course details one iteration of the conjugate gradient: one matrix-vector product, four dot products and three combinations of vectors. In parallel, the matrix is split into blocks of rows shared among processes, and each iteration requires two kinds of messages. Processes exchange data with their neighbours to assemble the matrix-vector product. Then all of them add up their contributions for every dot product, which the course calls a global reduction operation. And the course keeps repeating it: communications between processes are very expensive.

```figure
file: fig-3.en.svg
caption: One iteration of the parallel conjugate gradient, spread over four processes
scroll: Each process does its local calculation, then exchange arrows link the neighbours, then everything converges to a sum, and a loop leads back to the start
steps:
- Each process owns a block of rows of the matrix and computes its share of the matrix-vector product.
- To finish that product, it must receive values held by its neighbours.
- Each dot product then requires summing the contributions of all processes, which means making the whole machine talk.
- One iteration contains little computation and many are needed. Messages keep coming back, where the dense test computes for a long time between two exchanges.
```

On 13.8 million cores, a short calculation interrupted by messages and memory reads cannot keep the processors fully busy. The 1% ratio is the trace of that. The Fugaku exception points the same way: its speed on the dense test is five times lower than LineShine's, but it keeps 3.6% on the sparse test, which suggests a memory and an internal network better proportioned to its processors.

## What to take away

A speed figure only makes sense together with the calculation that produced it. The TOP500 says so itself: its test measures the performance of a system for solving a dense linear system, not its overall performance. LineShine's 2,198 petaflops are a ceiling, reached on the most favourable calculation. A sparse-matrix simulation sits closer to the second figure.

This reading has its limits. My example with 7 coefficients per row is a simplification: the real HPCG adds a preconditioner to the conjugate gradient, which I have not described. Nor do I have a measurement separating the share of memory from that of the network in LineShine's result. Finally, neither test looks like the training of an AI model, which is now the main use of many of these machines.

## Sources

- [TOP500, November 2026 list](https://top500.org/lists/top500/2026/11/)
- [TOP500, home page and announcement of the 68th edition](https://top500.org/)
- [TOP500, HPCG list of November 2026](https://top500.org/lists/hpcg/2026/11/)
- [TOP500, description of the LINPACK benchmark](https://www.top500.org/project/linpack/)
- [HPCG Benchmark, presentation of the test](https://www.hpcg-benchmark.org/)
- [Wikipedia, HPCG benchmark](https://en.wikipedia.org/wiki/HPCG_benchmark)
- [The Next Platform, Supercomputer Installs Take A Dive In The Second Half Of 2026](https://www.nextplatform.com/hpc/2026/11/16/supercomputer-installs-take-a-dive-in-the-second-half-of-2026/5310221)
