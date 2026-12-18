---
title: "Guth et Maynard : une somme d'ondes a un budget de pics"
summary: "L'identité de Parseval limite le nombre de fois où une somme d'ondes peut être grande ; Guth et Maynard font mieux que cette borne au point critique, et les nombres premiers se comptent sur des intervalles plus courts."
hook: "Une somme d'ondes a une énergie fixée, donc peu de pics ; Guth et Maynard en comptent encore moins qu'Ingham en 1940, ce qui permet de compter les nombres premiers sur des intervalles plus courts."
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

Le 31 mai 2024, Larry Guth (MIT) et James Maynard (Oxford) déposent sur arXiv un article intitulé « New large value estimates for Dirichlet polynomials ». Ils y prouvent qu'une certaine somme d'ondes, liée aux nombres premiers, prend de grandes valeurs moins souvent qu'on ne savait le montrer jusqu'ici. Ils en tirent une meilleure borne sur les zéros de la fonction zêta de Riemann qui seraient situés hors de la droite où on les attend, et un résultat plus fin sur la répartition des nombres premiers. La référence qu'ils dépassent remonte à Albert Ingham, en 1940.

## Une somme d'ondes et ses pics

L'objet central s'appelle un polynôme de Dirichlet. De longueur N, c'est une somme D(t) = Σ bₙ n^(it), pour n allant de N à 2N, avec des coefficients bₙ de module au plus 1. Comme n^(it) = e^(it·log n), chaque terme est une onde de taille 1 qui tourne à la fréquence log n. D(t) superpose donc environ N ondes. Si elles s'alignent toutes, |D(t)| vaut environ N ; le plus souvent elles se compensent en partie et |D(t)| reste de l'ordre de √N.

La question des « grandes valeurs » est la suivante : sur une durée T, combien de fois, à des instants séparés d'au moins 1, la somme peut-elle dépasser un seuil V situé entre √N et N ?

## Parseval : un budget d'énergie

Dans le cours d'analyse harmonique, l'identité de Parseval dit que pour une fonction u de L²(T), ∫|u|² = Σ|û(k)|² : l'énergie de la fonction est la somme des énergies de ses coefficients de Fourier. Elle vient de ce que les ondes e^(2ikπt) forment une famille orthonormée (chacune a une énergie 1, deux ondes différentes ont un produit scalaire nul), et du théorème de Pythagore. Le cours utilise aussi souvent l'inégalité de Markov : la mesure de l'ensemble où |u| dépasse µ est au plus (1/µ)·∫|u|.

Mises bout à bout, ces deux idées bornent les pics. Pour D, les fréquences log n ne sont pas des entiers, donc l'orthogonalité n'est qu'approchée : deux fréquences voisines diffèrent de log(n+1) − log n ≈ 1/N, et il faut observer pendant un temps de l'ordre de N pour les séparer. Dès que T ≥ N, la moyenne de |D(t)|² est donc de l'ordre de Σ|bₙ|², au plus N environ. L'énergie totale vaut à peu près T × N, chaque pic au-dessus de V en consomme au moins V², et il y a au plus de l'ordre de T × N / V² pics. Guth et Maynard rappellent cet « argument d'orthogonalité simple » en tête de leur article, et notent que la borne d'Ingham repose au bout du compte sur lui.

```figure
file: fig-1.svg
caption: L'énergie moyenne fixée par Parseval limite le nombre de pics (N = 100, T = 1 000)
scroll: Le rectangle d'énergie moyenne se réempile en une colonne qui monte jusqu'au seuil, et sa largeur donne le nombre maximal de pics.
steps:
- D(t) additionne 100 ondes de taille 1. Sa taille typique est √100 = 10, son maximum 100 si toutes s'alignent.
- Parseval : en moyenne, |D(t)|² vaut environ 100. Sur une durée T = 1 000, l'énergie totale est d'environ 100 000.
- On compte les pics où |D| dépasse V ≈ 32, c'est-à-dire |D|² au-dessus de 1 000. Chaque pic de largeur 1 coûte au moins 1 000.
- Le budget paie au plus 100 000 / 1 000 = 100 pics. C'est la borne T × N / V² que Markov tire de Parseval.
```

## Le coin à V = N^(3/4)

Pour les pics très hauts, une autre estimation, attribuée à Montgomery, Halász et Huxley, fait mieux que Parseval. L'article de Guth et Maynard identifie la situation qui bloque : des sommes de longueur N = T^(4/5) et des pics de taille V = N^(3/4). Là, les deux bornes classiques donnent exactement le même résultat, T^(3/5) pics au plus, et aucune ne passe en dessous. Leur théorème donne T^(13/25), soit un exposant de 0,52 au lieu de 0,60.

Avec T = 10^25, cela fait des sommes de N = 10^20 ondes, un seuil V = 10^15, et une borne qui passe d'environ 10^15 pics à environ 10^13, à des facteurs près qui croissent moins vite que toute puissance de T. Les auteurs précisent que leur estimation n'est la meilleure que pour des pics entre environ N^(7/10) et N^(8/10) : ailleurs, les anciennes bornes restent plus fortes.

```figure
file: fig-2.svg
caption: Exposant du nombre maximal de pics selon leur hauteur, pour N = T^(4/5)
scroll: Deux droites classiques se croisent en formant un coin, puis une troisième droite passe sous ce coin.
steps:
- Borne d'orthogonalité (Parseval et Markov) : plus le seuil V = N^σ est haut, moins il peut y avoir de pics.
- La borne de Huxley fait mieux pour les pics très hauts. Les deux se croisent à σ = 3/4, où elles donnent T^0,6.
- La borne de Guth et Maynard passe sous ce coin entre σ = 0,70 et σ = 0,80.
- Au point critique, l'exposant tombe de 0,60 à 0,52 : pour T = 10^25, de 10^15 à 10^13 pics.
```

## Des pics aux nombres premiers

Le lien avec les nombres premiers passe par les zéros de zêta. L'hypothèse de Riemann affirme qu'ils ont tous une partie réelle égale à 1/2. Un zéro de partie réelle plus grande forcerait un polynôme de Dirichlet associé à prendre une très grande valeur. Moins de pics possibles, c'est donc moins de tels zéros possibles : dans l'estimation de densité des zéros, l'exposant passe de 12/5, dû à Huxley, à 30/13.

Ces zéros sont ce qui rend le compte des nombres premiers irrégulier. En avoir moins permet de garantir que l'intervalle [x, x + y] contient le nombre de premiers attendu dès que y dépasse x^(17/30 + ε), là où l'on savait le faire depuis x^(7/12). Pour x = 10^60, on passe de fenêtres d'environ 10^35 à des fenêtres d'environ 10^34. Pour presque tous les x, l'exposant passe de 1/6 à 2/15.

```figure
file: fig-3.svg
caption: La chaîne qui relie la borne sur les pics à la répartition des nombres premiers
scroll: Quatre blocs apparaissent l'un sous l'autre, du zéro hypothétique jusqu'aux intervalles de nombres premiers.
steps:
- On s'intéresse aux zéros de zêta qui seraient hors de la droite de partie réelle 1/2.
- Chacun de ces zéros forcerait un grand pic d'un polynôme de Dirichlet.
- Borner le nombre de pics borne donc le nombre de ces zéros : l'exposant passe de 12/5 à 30/13.
- Avec moins de zéros possibles, les premiers se comptent sur des intervalles de longueur x^(17/30) au lieu de x^(7/12).
```

## Ce qu'il faut en retenir

Parseval donne un budget, et ce budget ne regarde que l'énergie totale : il accepte que cette énergie soit concentrée en pics dispersés, sans se demander si des ondes de fréquences log n peuvent vraiment s'aligner aussi souvent. Pour descendre sous T^(3/5), il faut utiliser la structure particulière de ces fréquences, ce que fait l'article. Ce que je retiens du cours, c'est que l'identité de Parseval fixe la limite de départ et que la difficulté du problème commence au-delà d'elle.

Le résultat ne dit rien de l'hypothèse de Riemann elle-même. Il n'exclut aucun zéro hors de la droite : il en limite le nombre. Les gains se lisent dans des exposants, avec des termes en ε et en o(1), et ils sont modestes à l'échelle des nombres : un facteur 10 sur la longueur des fenêtres pour x = 10^60.

## Sources

- [Larry Guth, James Maynard, « New large value estimates for Dirichlet polynomials », arXiv:2405.20552, 31 mai 2024 (résumé)](https://arxiv.org/abs/2405.20552)
- [Même article, version HTML v1 (introduction, théorèmes 1.1 et 1.2, corollaires 1.3 et 1.4)](https://arxiv.org/html/2405.20552v1)
- [Quanta Magazine, « Sensational Proof Delivers New Insights Into Prime Numbers »](https://www.quantamagazine.org/sensational-proof-delivers-new-insights-into-prime-numbers-20240715/)
