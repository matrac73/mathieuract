---
title: "Une sphère exotique en dimension 4 : même forme, autre atlas"
summary: "OpenAI dit avoir réfuté la conjecture de Poincaré lisse en dimension 4 ; la notion d'atlas lisse explique ce qui sépare une sphère « continue » d'une sphère « lisse »."
hook: "OpenAI annonce une forme à quatre dimensions identique à une sphère tant qu'on la déforme sans précaution, mais différente dès qu'on exige des déformations lisses ; les mathématiciens n'ont pas fini de vérifier."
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

Le 4 décembre 2026, OpenAI a publié sur son dépôt de mathématiques six manuscrits, écrits par un modèle interne, qui affirment réfuter la conjecture de Poincaré lisse en dimension 4. L'article principal, long de 177 pages, construit des « sphères exotiques » : des objets à quatre dimensions que l'on peut déformer continûment en la sphère ordinaire, mais pas de manière lisse. Les topologues qui ont commencé à lire, comme Paul Wedrich à Hambourg ou Qiuyu Ren, disent n'en être qu'au début.

Pour comprendre ce que « continûment mais pas de manière lisse » veut dire, il faut la notion d'atlas, au centre du cours de variétés différentielles que j'ai suivi en troisième année.

## Des cartes, un atlas, et la question des raccords

Une variété topologique de dimension n est un espace qui, vu de près, ressemble à Rⁿ : chaque point a un voisinage qu'une « carte locale » envoie sur un morceau de Rⁿ, de façon continue et réversible (on parle d'homéomorphisme). La surface de la Terre est une variété de dimension 2, et le cours la montre couverte par trois cartes. Une telle famille de cartes qui recouvrent tout l'objet s'appelle un atlas.

Là où deux cartes φ et ψ se recouvrent, on passe de l'une à l'autre par l'application de changement de cartes φ ∘ ψ⁻¹. Le cours dit que deux cartes sont compatibles si ce changement est dérivable autant de fois qu'on veut, ainsi que sa réciproque. Un atlas dont toutes les cartes sont compatibles est dit lisse. C'est lui qui permet de parler de dérivée, de vitesse ou d'espace tangent sur la variété : on « lit une fonction dans les cartes » et on la dérive comme dans Rⁿ. Une variété différentielle, c'est l'espace muni d'un tel atlas.

Le cours ajoute une remarque d'une ligne : une variété topologique peut admettre plusieurs structures différentielles différentes, ou n'en admettre aucune. C'est exactement de cela qu'il s'agit.

## Incompatible ne veut pas dire différent

Prenons la droite réelle. Première carte : x ↦ x. Seconde carte : x ↦ x³. Les deux sont continues et réversibles, donc acceptables pour la topologie. Mais le changement de cartes est y ↦ ∛y, dont la pente devient infinie en 0 : pour y = 0,001, on a ∛y = 0,1 et une pente d'environ 33 ; pour y = 0,000001, ∛y = 0,01 et la pente vaut environ 3 300. Les deux atlas ne sont pas compatibles.

Ils ne définissent pourtant pas deux droites différentes. L'application F(x) = ∛x, lue dans les cartes, devient (∛x)³ = x : elle est lisse dans les deux sens. C'est un difféomorphisme, c'est-à-dire une bijection lisse dont la réciproque est lisse. Deux atlas incompatibles peuvent donc décrire la même variété, à un changement de nom près.

```figure
file: fig-1.svg
caption: Deux cartes de la droite, incompatibles mais équivalentes
scroll: Les courbes des deux cartes apparaissent, puis le raccord entre elles se redresse à la verticale en 0, avant qu'un encadré ne montre qu'un changement de variable efface le problème.
steps:
- Première carte de la droite réelle : x ↦ x, la droite diagonale. Elle est continue et réversible.
- Seconde carte : x ↦ x³. Elle aussi est continue et réversible, donc parfaitement valable pour la topologie.
- Pour passer de la seconde à la première, il faut y ↦ ∛y. Sa pente est infinie en 0 : les deux cartes ne sont pas compatibles, l'atlas qu'elles forment n'est pas lisse.
- Pourtant F(x) = ∛x, lue dans les cartes, devient x ↦ x. Les deux droites sont difféomorphes : une incompatibilité ne suffit pas à faire une structure exotique.
```

Une structure exotique est bien plus forte : un atlas lisse pour lequel aucun difféomorphisme vers la structure habituelle n'existe, quelle que soit la façon de s'y prendre. Pour Rⁿ, cela n'arrive dans aucune dimension sauf 4, où Clifford Taubes a montré qu'il existe un continuum de structures différentes.
## Ce que prétend la preuve

La conjecture se décline en trois niveaux de « même forme ». Un objet a le même type d'homotopie que la sphère S⁴ s'il a, en gros, les mêmes trous, c'est-à-dire aucun. Il lui est homéomorphe s'il s'en déduit par une déformation continue. Il lui est difféomorphe si cette déformation est lisse quand on la lit dans les cartes. Michael Freedman a montré en 1982 qu'en dimension 4 le premier niveau entraîne le deuxième. La version lisse demandait s'il entraîne aussi le troisième. La réponse proposée par OpenAI est non.

```figure
file: fig-2.svg
caption: Les trois épreuves de « même forme » que l'objet X passe ou non
scroll: L'objet X franchit une à une les épreuves de gauche à droite, et la dernière se ferme sur une croix.
steps:
- Trois façons de dire qu'un objet X « est » la sphère S⁴, de la plus souple à la plus exigeante.
- X a les mêmes trous que la sphère (aucun) : c'est vrai par construction.
- Le théorème de Freedman (1982) garantit qu'en dimension 4, cela suffit pour une déformation continue. X est donc une sphère topologique.
- Selon les manuscrits d'OpenAI, aucune déformation lisse ne relie X à S⁴ : même sphère topologique, autre structure lisse.
```

Pourquoi est-ce si difficile ? Pour montrer que deux objets sont difféomorphes, il suffit d'exhiber une application. Pour montrer qu'ils ne le sont pas, il faut exclure toutes les applications possibles. On s'en sort avec un invariant : une quantité calculée à partir de l'atlas lisse et qui ne change pas par difféomorphisme. Si deux objets donnent des invariants différents, aucun difféomorphisme ne peut les relier. L'obstacle est que les invariants classiques, comme le nombre de trous ou la caractéristique d'Euler, sont topologiques : ils ne voient pas l'atlas et ne peuvent rien distinguer ici.

L'invariant utilisé vient de la théorie des nœuds : le module « skein lasagna » tiré de l'homologie de Khovanov, dont Qiuyu Ren et Michael Willis avaient montré en 2024 qu'il sépare certaines formes exotiques. Sur la sphère standard, tout ce module est engendré par la surface vide : une seule direction. Sur l'objet X du manuscrit, des surfaces faites de j paires de copies d'un même tore donneraient, pour chaque j, des classes linéairement indépendantes : une infinité de directions. Les invariants diffèrent, donc X et S⁴ ne seraient pas difféomorphes, alors que Freedman garantit qu'ils sont homéomorphes.

```figure
file: fig-3.svg
caption: Un invariant lisse qui sépare la sphère standard de X
scroll: À gauche, tous les vecteurs tombent sur une même droite ; à droite, ils partent dans des directions différentes, puis la conclusion s'affiche en bas.
steps:
- Un invariant se calcule à partir de la structure lisse et ne change pas par difféomorphisme. Ici, c'est un espace de vecteurs associé à des surfaces.
- Sur la sphère standard, toutes les surfaces C₁, C₂… se ramènent à la surface vide ∅ : tout tient sur une seule droite.
- Sur X, les surfaces C₁, C₂, C₃ et les suivantes pointent dans des directions indépendantes, sans fin.
- Les invariants diffèrent, donc aucun difféomorphisme ne relie X à S⁴ : c'est une sphère exotique, si le calcul est juste.
```

## Ce qu'il faut en retenir

La notion d'atlas dit précisément où se loge la différence : pas dans la forme, qui est celle d'une sphère, mais dans la manière de raccorder les cartes, donc dans ce qu'on a le droit d'appeler une fonction dérivable sur l'objet.

Elle ne dit pas si la preuve est juste. La formalisation en Lean, un langage où chaque étape est vérifiée par ordinateur, ne porte que sur l'énoncé principal, par une seconde route (les monopôles non abéliens) ; la demande d'ajout précisait que le vérificateur n'avait pas été lancé pendant sa préparation, et un site de suivi l'a depuis compilée sans trouver d'étape manquante, sans relecture humaine de ce contrôle. L'infinité de sphères n'est pas formalisée. Qiuyu Ren, après deux jours de lecture, note que le calcul central repose sur 90 pages annexes dont la partie qui l'inquiète le plus est la bonne définition des modules dérivés. Pour l'instant, c'est une annonce sérieuse, pas un résultat établi.

## Sources

- [OpenAI, « Exotic four-spheres detected by Khovanov homology », dépôt openai/math, 4 décembre 2026](https://github.com/openai/math/tree/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026)
- [Quanta Magazine, « The AI Avalanche Continues to Sweep Over Math », 11 décembre 2026](https://www.quantamagazine.org/the-ai-avalanche-continues-to-sweep-over-math-20261211/)
- [The Next Web, « OpenAI says its AI disproved the smooth 4D Poincaré conjecture », 7 décembre 2026](https://thenextweb.com/news/openai-smooth-4d-poincare-conjecture-disproof)
- [OfficeChai, « OpenAI Says It Has Disproved The Smooth 4D Poincaré Conjecture », 5 décembre 2026](https://officechai.com/ai/openai-says-it-has-disproved-the-smooth-4d-poincare-conjecture-the-last-open-piece-of-maths-most-famous-shape-problem/)
- [Qiuyu Ren, « OpenAI's disproof of S4PC via Khovanov skein lasagna modules », journal de lecture, 6 décembre 2026](https://web.stanford.edu/~qren18/blog/s4pc/2026-12-06-fragments.html)
- [Wikipedia, « Exotic R4 »](https://en.wikipedia.org/wiki/Exotic_R4)
