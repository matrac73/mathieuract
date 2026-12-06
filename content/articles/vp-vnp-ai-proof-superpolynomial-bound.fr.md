---
title: "VP ≠ VNP : ce que la preuve annoncée par une IA dit, et ce qu'elle ne dit pas"
summary: "Anthropic et OpenAI annoncent avoir prouvé la conjecture de Valiant. La frontière entre polynomial et non polynomial, vue en cours d'algorithmique, permet de lire la borne obtenue et de voir pourquoi P contre NP reste ouvert."
hook: "Une IA dit avoir prouvé qu'un calcul presque identique à un calcul facile ne peut pas être rendu rapide avec des additions et des multiplications seules ; cela ne règle pas P contre NP."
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

Le 23 novembre, Anthropic a mis en ligne un article de 70 pages, signé de son modèle Claude, qui affirme démontrer une conjecture posée par Valiant en 1979 et notée VP ≠ VNP. Le même jour, OpenAI a publié sa propre preuve du même énoncé. Les deux textes sont accompagnés d'une version écrite pour Lean, un logiciel qui vérifie une démonstration étape par étape. Le dépôt d'Anthropic précise deux choses : aucun mathématicien n'a encore relu la preuve, et le résultat ne règle pas la question P contre NP.

Pour comprendre ce qui est affirmé, il suffit d'une idée du cours d'algorithmique de première année : la frontière entre ce qui est polynomial et ce qui ne l'est pas.

## La frontière du cours : polynomial ou non

Le cours range les problèmes selon la façon dont le nombre d'opérations grandit avec la taille n de l'entrée. Un problème est dans la classe P s'il peut être résolu par un algorithme de complexité polynomiale, c'est-à-dire en n², n³ ou n à une puissance fixe. Il est dans la classe NP si ses solutions peuvent être vérifiées en temps polynomial. Mes notes le disent ainsi : parfois, vérifier qu'une proposition est bien solution est beaucoup plus facile que de la trouver. Personne ne sait si P = NP.

La conjecture de Valiant transpose cette question à un cadre plus étroit. On ne s'autorise que des additions et des multiplications, et l'on compte combien il en faut pour calculer une formule. VP regroupe les formules calculables avec un nombre polynomial d'opérations. VNP regroupe celles qui s'écrivent comme une somme, sur un très grand nombre de candidats, de termes faciles à calculer un par un.

Deux formules sur un tableau carré de nombres (une matrice) servent d'exemple. Le déterminant et le permanent additionnent exactement les mêmes produits. Le déterminant met un signe moins devant la moitié d'entre eux, le permanent n'en met aucun.

```figure
file: fig-1.svg
caption: Déterminant et permanent : les mêmes produits, un signe de différence, et des coûts sans rapport
scroll: Les deux produits de la matrice apparaissent, puis le déterminant, puis le permanent, et enfin le coût de chacun pour une grande matrice
steps:
- Dans une matrice 2 × 2, on forme deux produits, un par diagonale. Ici 1 × 4 = 4 et 2 × 3 = 6.
- Le déterminant soustrait le second produit du premier. On obtient 4 − 6 = −2.
- Le permanent additionne les deux produits. On obtient 4 + 6 = 10. La recette est la même, seul le signe change.
- Pour une matrice 100 × 100, on sait calculer le déterminant en un million d'opérations environ (n³). Pour le permanent, la meilleure méthode connue en demande de l'ordre de 2ⁿ, soit environ 10³⁰.
```

Le déterminant est dans VP. Le permanent joue dans VNP le rôle que le problème SAT joue dans NP selon le cours : toute formule de VNP se ramène à lui. Montrer que le permanent n'admet aucun calcul polynomial suffit donc à séparer les deux classes. C'est le principe de la réduction, qui traduit l'idée qu'un problème est plus dur qu'un autre.

## Ce que la borne dit exactement

Le théorème annoncé par Anthropic est une borne inférieure, un plancher. Pour une matrice assez grande, de taille n, tout calcul du permanent par additions et multiplications demande plus de n^(c × (log n)^(1/3)) opérations, où c est une constante positive. OpenAI obtient un plancher de forme voisine.

L'exposant n'est pas fixe : il grandit avec n, très lentement. Pour fixer les idées, je prends c = 1 et le logarithme en base 2, ce que l'article ne garantit pas. Pour n = 2²⁷, soit 134 millions, l'exposant vaut 3 et le plancher vaut n³. Pour n = 2⁶⁴, l'exposant vaut 4. Il faut n = 2¹⁰⁰⁰ pour atteindre 10. C'est lent, mais sans limite : quel que soit le polynôme n^k choisi, le plancher finit par passer au-dessus. C'est exactement ce que veut dire « non polynomial ».

```figure
file: fig-2.svg
caption: Le plancher prouvé dépasse tout polynôme, mais reste très loin de 2ⁿ (constante prise égale à 1)
scroll: Les droites des polynômes se tracent, puis la courbe 2ⁿ presque verticale, puis le plancher prouvé qui finit par croiser n³
steps:
- Sur des échelles logarithmiques, un polynôme est une droite. Plus la puissance est grande, plus la droite est raide.
- La meilleure méthode connue pour le permanent coûte environ 2ⁿ opérations. Sur ce graphique, sa courbe monte presque à la verticale.
- Le plancher prouvé est une courbe qui se redresse peu à peu. Le coût réel du permanent se situe entre ce plancher et la courbe 2ⁿ.
- Le plancher part sous la droite n³ et la croise vers n = 2²⁷. Il croisera de même toute autre droite. Le permanent n'est donc pas dans VP.
```

Le graphique montre aussi la modestie du résultat. Entre le plancher et le plafond en 2ⁿ, l'écart reste énorme. La preuve dit que le permanent n'est pas polynomial, elle ne dit pas qu'il est exponentiel.

## Ce que cela ne dit pas

Le cours rappelle qu'un algorithme polynomial n'est pas forcément rapide. Il faut lire la frontière dans l'autre sens avec la même prudence : un plancher non polynomial ne devient gênant que pour des tailles très grandes.

Surtout, le plancher vaut pour un modèle de calcul restreint. Un ordinateur fait bien plus qu'additionner et multiplier : il teste, compare, manipule des bits. Lance Fortnow, spécialiste de la complexité, le souligne dans son billet du 24 novembre : les circuits algébriques peuvent être beaucoup plus faibles que le calcul général, et VP ≠ VNP n'entraîne pas de séparation pour ce dernier. P contre NP reste, selon ses mots, hors de portée.

```figure
file: fig-3.svg
caption: Une séparation prouvée dans le calcul algébrique ne se transporte pas au calcul général
scroll: Le monde algébrique reçoit son résultat, puis le monde du calcul général apparaît à droite, et le passage de l'un à l'autre est barré
steps:
- Dans le calcul algébrique, seules l'addition et la multiplication sont permises. VP y contient les formules à coût polynomial, VNP est plus large.
- Le résultat annoncé place le permanent dans VNP mais hors de VP. Les deux classes sont donc différentes.
- Le calcul général autorise aussi les tests et la manipulation de bits. La question analogue y oppose P et NP, et elle reste sans réponse.
- Un plancher établi pour un outillage réduit ne dit rien d'un outillage plus riche. P contre NP reste ouvert.
```

Deux réserves pour finir. Une borne inférieure montre qu'un calcul est difficile ; elle ne fournit aucune méthode rapide et ne fragilise donc aucun chiffrement. Et la vérification par Lean a une limite que le dépôt d'Anthropic énonce lui-même : le logiciel contrôle les étapes de la preuve, mais aucune machine ne contrôle que l'énoncé formel dit bien ce que l'on prétend. Cette relecture revient aux mathématiciens, et elle est en cours.

## Sources

- [Anthropic, dépôt formal-math : « VP ≠ VNP over every field »](https://github.com/anthropics/formal-math/tree/main/vp-vnp)
- [Lance Fortnow, Computational Complexity, 24 novembre 2026](https://blog.computationalcomplexity.org/2026/11/vp-vnp.html)
- [Scott Aaronson, Shtetl-Optimized, 24 novembre 2026](https://scottaaronson.blog/?p=10362)
- [Interesting Engineering, 23 novembre 2026](https://interestingengineering.com/ai-robotics/claude-proves-vp-not-vnp-valiant-conjecture)
- [DataCamp, point sur les annonces au 1er décembre 2026](https://www.datacamp.com/blog/p-vs-np-ai-rumor)
- [Kingy AI, suivi des annonces et des vérifications](https://kingy.ai/blog/p-vs-np-race-tracker/)
