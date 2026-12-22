---
title: "An exotic sphere in dimension 4: same shape, another atlas"
summary: "OpenAI says it has disproved the smooth Poincaré conjecture in dimension 4; the notion of a smooth atlas explains what separates a “continuous” sphere from a “smooth” one."
hook: "OpenAI announces a four-dimensional shape that matches a sphere as long as you deform it carelessly, but differs once you demand smooth deformations; mathematicians have not finished checking."
category: "perspective"
date: "2026-12-04"
written: "2026-12"
readingMinutes: 6
course: "Variétés Différentielles (3A)"
courseSlug: "varietes-differentielles-3a"
news:
  title: "Exotic four-spheres detected by Khovanov homology"
  source: "OpenAI"
  url: "https://github.com/openai/math/tree/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026"
  date: "2026-12-04"
---

On December 4, 2026, OpenAI posted six manuscripts to its mathematics repository, written by an internal model, which claim to disprove the smooth Poincaré conjecture in dimension 4. The lead paper, 177 pages long, builds “exotic spheres”: four-dimensional objects that can be deformed continuously into the ordinary sphere, but not smoothly. The topologists who have started reading, such as Paul Wedrich in Hamburg or Qiuyu Ren, say they are only at the beginning.

To understand what “continuously but not smoothly” means, you need the notion of an atlas, which sits at the center of the differential manifolds course I took in my third year.

## Charts, an atlas, and how they join

A topological manifold of dimension n is a space that, seen up close, looks like Rⁿ: every point has a neighborhood that a “local chart” sends onto a piece of Rⁿ, continuously and reversibly (this is called a homeomorphism). The surface of the Earth is a manifold of dimension 2, and the course shows it covered by three charts. Such a family of charts covering the whole object is called an atlas.

Where two charts φ and ψ overlap, you go from one to the other through the transition map φ ∘ ψ⁻¹. The course says that two charts are compatible if this transition can be differentiated as many times as you like, and so can its inverse. An atlas whose charts are all compatible is called smooth. It is what lets you talk about derivatives, velocity or tangent spaces on the manifold: you “read a function in the charts” and differentiate it as in Rⁿ. A differentiable manifold is the space equipped with such an atlas.

The course adds a one-line remark: a topological manifold may admit several different differentiable structures, or none at all. That is exactly what this is about.

## Incompatible does not mean different

Take the real line. First chart: x ↦ x. Second chart: x ↦ x³. Both are continuous and reversible, so both are fine for topology. But the transition map is y ↦ ∛y, whose slope becomes infinite at 0: for y = 0.001, ∛y = 0.1 and the slope is about 33; for y = 0.000001, ∛y = 0.01 and the slope is about 3,300. The two atlases are not compatible.

Yet they do not define two different lines. The map F(x) = ∛x, read in the charts, becomes (∛x)³ = x: it is smooth both ways. It is a diffeomorphism, that is, a smooth bijection whose inverse is smooth. Two incompatible atlases can therefore describe the same manifold, up to a renaming.

```figure
file: fig-1.en.svg
caption: Two charts of the line, incompatible yet equivalent
scroll: The curves of the two charts appear, then the junction between them turns vertical at 0, before a box shows that a change of variable removes the problem.
steps:
- First chart of the real line: x ↦ x, the diagonal line. It is continuous and reversible.
- Second chart: x ↦ x³. It is also continuous and reversible, so perfectly valid for topology.
- Going from the second chart to the first takes y ↦ ∛y. Its slope is infinite at 0: the two charts are not compatible, and the atlas they form is not smooth.
- Yet F(x) = ∛x, read in the charts, becomes x ↦ x. The two lines are diffeomorphic: an incompatibility is not enough to make an exotic structure.
```

An exotic structure is much stronger: a smooth atlas for which no diffeomorphism to the usual structure exists, however you go about it. For Rⁿ, this happens in no dimension except 4, where Clifford Taubes showed that there is a continuum of different structures.

## What the proof claims

The conjecture comes in three levels of “same shape”. An object has the same homotopy type as the sphere S⁴ if, roughly, it has the same holes, that is, none. It is homeomorphic to it if it can be obtained by a continuous deformation. It is diffeomorphic to it if that deformation is smooth when read in the charts. Michael Freedman showed in 1982 that in dimension 4 the first level implies the second. The smooth version asked whether it also implies the third. OpenAI's proposed answer is no.

```figure
file: fig-2.en.svg
caption: The three tests of “same shape” that the object X passes or fails
scroll: The object X clears the tests one by one from left to right, and the last one closes with a cross.
steps:
- Three ways of saying that an object X “is” the sphere S⁴, from the loosest to the strictest.
- X has the same holes as the sphere (none): this holds by construction.
- Freedman's theorem (1982) guarantees that in dimension 4 this is enough for a continuous deformation. X is therefore a topological sphere.
- According to OpenAI's manuscripts, no smooth deformation links X to S⁴: same topological sphere, another smooth structure.
```

Why is this so hard? To show that two objects are diffeomorphic, it is enough to exhibit one map. To show that they are not, you must rule out every possible map. The way out is an invariant: a quantity computed from the smooth atlas that does not change under diffeomorphism. If two objects give different invariants, no diffeomorphism can link them. The obstacle is that classical invariants, such as the number of holes or the Euler characteristic, are topological: they do not see the atlas and cannot tell anything apart here.

The invariant used comes from knot theory: the “skein lasagna” module built from Khovanov homology, which Qiuyu Ren and Michael Willis showed in 2024 can separate some exotic shapes. On the standard sphere, this whole module is spanned by the empty surface: a single direction. On the manuscript's object X, surfaces made of j pairs of copies of one torus would give, for each j, linearly independent classes: infinitely many directions. The invariants differ, so X and S⁴ would not be diffeomorphic, while Freedman guarantees that they are homeomorphic.

```figure
file: fig-3.en.svg
caption: A smooth invariant that separates the standard sphere from X
scroll: On the left, every vector falls on one line; on the right, they point in different directions, then the conclusion appears at the bottom.
steps:
- An invariant is computed from the smooth structure and does not change under diffeomorphism. Here, it is a space of vectors attached to surfaces.
- On the standard sphere, all surfaces C₁, C₂… reduce to the empty surface ∅: everything fits on a single line.
- On X, the surfaces C₁, C₂, C₃ and the next ones point in independent directions, without end.
- The invariants differ, so no diffeomorphism links X to S⁴: it is an exotic sphere, if the computation is right.
```

## What to take away

The notion of an atlas says exactly where the difference lies: not in the shape, which is that of a sphere, but in how the charts are joined, and therefore in what you are allowed to call a differentiable function on the object.

It does not say whether the proof is right. The formalization in Lean, a language in which every step is checked by computer, covers only the main statement, through a second route (nonabelian monopoles); the pull request stated that the checker had not been run while preparing it, and a tracking site has since built it without finding a missing step, with no human review of that check. The infinitely many spheres are not formalized. Qiuyu Ren, after two days of reading, notes that the central computation rests on 90 pages of companion material, and that the part worrying them most is whether the derived modules are well defined. For now, this is a serious announcement, not an established result.

## Sources

- [OpenAI, “Exotic four-spheres detected by Khovanov homology”, openai/math repository, December 4, 2026](https://github.com/openai/math/tree/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026)
- [Quanta Magazine, “The AI Avalanche Continues to Sweep Over Math”, December 11, 2026](https://www.quantamagazine.org/the-ai-avalanche-continues-to-sweep-over-math-20261211/)
- [The Next Web, “OpenAI says its AI disproved the smooth 4D Poincaré conjecture”, December 7, 2026](https://thenextweb.com/news/openai-smooth-4d-poincare-conjecture-disproof)
- [OfficeChai, “OpenAI Says It Has Disproved The Smooth 4D Poincaré Conjecture”, December 5, 2026](https://officechai.com/ai/openai-says-it-has-disproved-the-smooth-4d-poincare-conjecture-the-last-open-piece-of-maths-most-famous-shape-problem/)
- [Qiuyu Ren, “OpenAI's disproof of S4PC via Khovanov skein lasagna modules”, reading diary, December 6, 2026](https://web.stanford.edu/~qren18/blog/s4pc/2026-12-06-fragments.html)
- [Wikipedia, “Exotic R4”](https://en.wikipedia.org/wiki/Exotic_R4)
