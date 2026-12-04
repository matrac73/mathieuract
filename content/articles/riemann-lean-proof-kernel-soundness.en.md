---
title: "Riemann Hypothesis: 17 million lines checked without being read"
summary: "The Lean community certifies a proof of the Riemann Hypothesis written with an AI and 17 million lines long. The soundness of a formal system explains why a text nobody has read can be trusted, and what that trust does not cover."
hook: "A 17-million-line proof that nobody has read can be held to be right, because a small program checks every line against a few fixed rules."
category: "perspective"
date: "2026-11-21"
written: "2026-11"
readingMinutes: 5
course: "Modélisation Logique (3A)"
courseSlug: "modelisation-logique-3a"
news:
  title: "Lean verification of the Riemann Hypothesis"
  source: "Lean community blog (Lean FRO and Mathlib Initiative)"
  url: "https://leanprover-community.github.io/blog/posts/riemann-hypothesis/"
  date: "2026-11-21"
---

On 20 November 2026, the mathematician Levent Alpöge released a proof of the Riemann Hypothesis, a famous conjecture about the zeros of the Riemann zeta function. He says he found it and wrote it down while working with Claude, Anthropic's AI model. The proof is not a paper: it is a library of 17 million lines written in Lean, a language in which a program can check a demonstration. The next day, the two organisations that maintain Lean and its mathematical library Mathlib stated that both the statement and the proof are correct.

Nobody has read those 17,374,215 lines. At one line per second, without sleeping, it would take 201 days. So the question is simple: what does this trust rest on?

## In the course, a proof is a sequence of lines

The Modélisation Logique course defines a formal system by three things: a set of formulas, axioms (the formulas accepted without proof) and inference rules (the only allowed ways to go from one line to the next). A deduction is "a finite sequence of statements", each obtained "by applying the rules to statements that precede it in the sequence".

I take the sequent calculus from the course. A sequent is written Γ ⊢ φ and reads "under the hypotheses Γ, φ holds". To prove that p implies (q implies p), four lines and three rules from the lecture notes are enough: use a hypothesis, add one, remove one.

```figure
file: fig-1.en.svg
caption: A proof in sequent calculus: four lines, each justified by a rule
scroll: The lines of the proof stack up one by one above the statement, then an orange tick validates each of them
steps:
- The statement to prove: with no hypothesis at all, p implies (q implies p). The sign ⊢ separates the hypotheses, on the left, from the conclusion, on the right.
- We start from the obvious "under the hypothesis p, p holds". Then we add a hypothesis q that serves no purpose: the conclusion still holds.
- We remove the hypotheses one by one. Each removed hypothesis moves to the right as an "implies". The last line is the statement we wanted.
- Checking requires no idea. For each line, we look at whether it follows by one rule from the previous lines. Four lines, four checks.
```

Two results from the course matter here. The first is the soundness theorem: if Γ ⊢ φ, then φ is true in every situation where Γ is. The course points out that this property is proved by induction on the length of the proof, because each rule, by construction, preserves truth. The second is an asymmetry. Finding a proof means searching a huge space, and the course recalls that in general no procedure decides whether a formula is a theorem. Checking a proof that is already written, on the other hand, is done line by line, in a time proportional to its length.

## Why a text nobody has read can be trusted

Lean applies this principle at scale. Its logic is richer than the sequent calculus of the course, but the mechanism is the same: a small program, the kernel, rereads the proof and rejects any step that does not match a rule. It does not need to understand the strategy, nor to know whether it comes from a human or an AI.

```figure
file: fig-2.en.svg
caption: The verification chain of the proof, from the library to the verdict
scroll: The library is exported into a raw proof, reread by three checkers, then what is left to trust appears in orange
steps:
- The starting point: 175,187 Lean files and 17 million lines. No human reader can vouch for their content.
- The library is exported into a raw proof of 61.6 GB. It is an inert file: none of the author's code runs during the check.
- Several independent checkers reread this file. Lean's official kernel takes 48 hours, nanoda, written in Rust, 28 minutes. All accept.
- What is left to trust is short: the rules of the kernel, three standard axioms and the statement itself.
```

The record kept by Andrew Sutherland at MIT gives the orders of magnitude. The nanoda checker reread the 61.6 GB in 27 minutes and 42 seconds, about 37 MB of proof per second. The official kernel took 48 hours. Several programs, written by different people in different languages, reach the same verdict: a bug in one of them would have to be reproduced identically in all the others.

The soundness theorem is what makes the operation useful. Trust no longer bears on 17 million lines, but on the few rules the kernel applies. Two of the checkers used even come with a formal proof that they cannot accept a false proof: this is the soundness of the course, demonstrated for the program itself.

## What the verification does not say

```figure
file: fig-3.en.svg
caption: Soundness of a formal system: everything provable is true
scroll: Three sets nest inside one another, then an orange dot marks the proved statement
steps:
- The set of all formulas the language allows us to write, true or false.
- Among them, the true formulas. This is what the course calls the interpretation, the reference the system tries to capture.
- The provable formulas form a third set. The system is sound if it is contained in the set of true formulas.
- A statement accepted by the kernel is in the provable set, hence in the true one. It still has to say what we meant it to say.
```

Soundness guarantees that the proved formula is true. It does not guarantee that this formula is the right one. If the definition of the zeta function were badly written, the kernel would happily validate a theorem of no interest. That is why the community handled this point separately: the proved statement was compared by two tools with the definition already present in Mathlib, which specialists had reviewed before the announcement. That review remains human, but it bears on a few lines.

The MIT record also states that the theorems depend only on three standard Lean axioms, and recalls that a passing check holds "according to the kernels used" and according to Mathlib's definitions.

Finally, checking is not understanding. Alpöge himself describes a conventional write-up of his argument as a huge, unreadable document at this stage. The kernel says the proof exists. It does not say why the hypothesis is true, and that work of explanation is still to be done by mathematicians.

What I take away is that formal logic moves trust more than it removes it: from a text too long to be read to a statement, a few axioms and a set of rules short enough to be.

## Sources

- [Lean verification of the Riemann Hypothesis, Lean community blog, 21 November 2026](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/)
- [Verification record kept by Andrew Sutherland, MIT](https://math.mit.edu/~drew/grh/)
- [Lean and Mathlib communities certify Claude-assisted Riemann proof, Unite.AI, 21 November 2026](https://unite.ai/lean-and-mathlib-communities-certify-claude-assisted-riemann-proof)
- Modélisation Logique lecture notes (CentraleSupélec, 3A): formal systems, sequent calculus, soundness theorem
