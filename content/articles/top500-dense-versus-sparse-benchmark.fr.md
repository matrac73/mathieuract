---
title: "Le supercalculateur le plus rapide du monde l'est surtout sur un calcul"
summary: "Le TOP500 de novembre 2026 classe les machines sur une factorisation de matrice pleine. Sur un gradient conjugué à matrice creuse, la première ne garde que 1 % de sa vitesse, et le cours de calcul haute performance explique pourquoi."
hook: "Le classement mondial des supercalculateurs repose sur un calcul qui les avantage : sur un test plus proche des simulations réelles, la machine la plus rapide ne garde que 1 % de sa vitesse."
category: "perspective"
date: "2026-11-16"
written: "2026-11"
readingMinutes: 5
course: "Calcul Haute Performance (2A)"
courseSlug: "calcul-haute-performance-2a"
news:
  title: "TOP500, 68e édition : LineShine reste numéro 1, seulement 27 nouveaux systèmes"
  source: "TOP500"
  url: "https://top500.org/lists/top500/2026/11/"
  date: "2026-11-16"
---

## Ce que dit le classement de novembre

Le 16 novembre 2026, à la conférence SC26 de Chicago, le TOP500 a publié sa 68e liste des supercalculateurs les plus puissants. Les dix premiers n'ont pas bougé depuis juin, et seules 27 machines sont nouvelles, le plus petit nombre jamais relevé. En tête, le chinois LineShine, installé à Shenzhen, affiche 2 198 pétaflops avec 13,8 millions de cœurs de calcul. Un pétaflop vaut un million de milliards d'opérations sur des nombres à virgule par seconde.

Ce chiffre vient d'un test précis, le HPL. La même liste donne le résultat d'un second test, le HPCG. LineShine y est aussi premier, mais avec 22 pétaflops, soit cent fois moins. Même machine, même jour, deux vitesses séparées par un facteur cent : c'est ce que le cours de calcul haute performance permet de comprendre.

```figure
file: fig-1.svg
caption: Vitesse des mêmes machines sur le test dense (HPL) et sur le test creux (HPCG), à la même échelle
scroll: Les grandes barres du test dense apparaissent, puis les barres du test creux, presque invisibles à la même échelle, et enfin le cas à part de Fugaku
steps:
- Le classement officiel repose sur le test dense, HPL. LineShine atteint 2 198 pétaflops, devant El Capitan et Frontier. Fugaku, neuvième, est à 442.
- Sur le second test, HPCG, les mêmes machines tombent à 22, 17 et 14 pétaflops. À la même échelle, les barres se voient à peine.
- Pour les trois premières, le test creux ne représente que 1 % de la vitesse affichée au classement.
- Fugaku fait exception. Avec 16 pétaflops, il garde 3,6 % de sa vitesse et passe de la neuvième à la troisième place.
```

## Deux façons de résoudre Ax = b

Les deux tests résolvent le même problème : un système d'équations linéaires Ax = b, où A est un tableau de nombres appelé matrice. C'est le problème central du cours, parce que la plupart des simulations physiques s'y ramènent. Le cours présente deux familles de méthodes, et chaque test en utilise une.

Le HPL utilise la méthode directe. La matrice est pleine, c'est-à-dire que presque tous ses coefficients sont non nuls, et on la factorise en un produit LU de deux matrices triangulaires. Les règles du test imposent cette factorisation, qui coûte environ 2/3 × n³ opérations pour une matrice de taille n. Le cours dit de cette méthode qu'elle est « très coûteuse » car elle demande « un grand nombre d'opérations arithmétiques ».

Pour un supercalculateur, ce défaut est une chance. Le cours le montre sur le produit de deux matrices : il y a 3n² coefficients à manipuler pour n³ opérations. Avec n = 1 000, cela fait 3 millions de nombres et 1 milliard de multiplications, soit 333 multiplications par nombre. Bien codé, « le temps de calcul (n³) devrait dominer sur celui des accès » à la mémoire (n²). L'astuce est de découper la matrice en blocs assez petits pour tenir dans le cache, la petite mémoire rapide placée contre le processeur. Chaque nombre est lu une fois, puis réutilisé des centaines de fois sans retourner en mémoire.

Le HPCG utilise la méthode itérative du gradient conjugué, sur une matrice creuse, c'est-à-dire presque entièrement faite de zéros. C'est le cas des simulations : chaque point d'un maillage n'interagit qu'avec ses voisins. Prenons un exemple à moi : un million d'inconnues et 7 coefficients non nuls par ligne. Pour traiter une ligne du produit matrice-vecteur, il faut lire 7 coefficients et 7 valeurs du vecteur, pour 7 multiplications. Cela fait une demi-multiplication par nombre lu, et ces nombres sont trop nombreux pour tenir dans le cache.

```figure
file: fig-2.svg
caption: Nombre de multiplications faites par nombre lu en mémoire, pour une matrice pleine et pour une matrice creuse
scroll: La matrice pleine apparaît à gauche avec son décompte, puis la matrice creuse à droite, réduite à quelques diagonales, avec le sien
steps:
- Le produit de deux matrices pleines de taille 1 000 manipule 3 millions de nombres.
- Il demande 1 milliard de multiplications, soit 333 par nombre lu. Le processeur calcule longtemps sur ce qu'il a déjà dans son cache.
- Une matrice creuse issue d'une simulation n'a que quelques coefficients non nuls par ligne, ici 7.
- Chaque ligne demande 14 lectures pour 7 multiplications. Le processeur passe son temps à attendre les nombres, pas à calculer.
```

## Pourquoi la machine perd 99 % de sa vitesse

Le premier frein est donc la mémoire. Dans le test dense, le processeur est le facteur limitant, et c'est lui que mesure le classement. Dans le test creux, le calcul va au rythme auquel les nombres arrivent de la mémoire.

Le second frein est la communication. Le cours détaille une itération du gradient conjugué : un produit matrice-vecteur, quatre produits scalaires et trois combinaisons de vecteurs. En parallèle, la matrice est répartie par blocs de lignes entre des processus, et chaque itération impose deux types de messages. Les processus échangent des données avec leurs voisins pour assembler le produit matrice-vecteur. Puis tous additionnent leurs contributions pour chaque produit scalaire, ce que le cours appelle une opération de réduction globale. Or le cours le répète : les communications entre processus coûtent très cher.

```figure
file: fig-3.svg
caption: Une itération du gradient conjugué parallèle, répartie sur quatre processus
scroll: Chaque processus fait son calcul local, puis des flèches d'échange relient les voisins, puis tout converge vers une somme, et une boucle ramène au début
steps:
- Chaque processus possède un bloc de lignes de la matrice et calcule sa part du produit matrice-vecteur.
- Pour finir ce produit, il doit recevoir des valeurs détenues par ses voisins.
- Chaque produit scalaire exige ensuite de sommer les contributions de tous les processus, donc de faire parler toute la machine.
- Une itération contient peu de calcul et il en faut beaucoup. Les messages reviennent sans cesse, là où le test dense calcule longtemps entre deux échanges.
```

Sur 13,8 millions de cœurs, un calcul court entrecoupé de messages et de lectures en mémoire ne peut pas occuper les processeurs à plein. Le rapport de 1 % en est la trace. L'exception de Fugaku va dans le même sens : sa vitesse au test dense est cinq fois plus faible que celle de LineShine, mais il garde 3,6 % au test creux, ce qui suggère une mémoire et un réseau interne mieux proportionnés à ses processeurs.

## Ce qu'il faut en retenir

Un chiffre de vitesse n'a de sens qu'avec le calcul qui l'a produit. Le TOP500 le dit lui-même : son test mesure la performance d'un système pour résoudre un système linéaire dense, pas sa performance globale. Les 2 198 pétaflops de LineShine sont un plafond, atteint sur le calcul le plus favorable. Une simulation à matrice creuse se situe plus près du second chiffre.

Cette lecture a ses limites. Mon exemple à 7 coefficients par ligne est une simplification : le vrai HPCG ajoute au gradient conjugué un préconditionneur, que je n'ai pas décrit. Je n'ai pas non plus de mesure séparant la part de la mémoire de celle du réseau dans le résultat de LineShine. Enfin, aucun des deux tests ne ressemble à l'entraînement d'un modèle d'IA, qui est aujourd'hui l'usage principal de beaucoup de ces machines.

## Sources

- [TOP500, liste de novembre 2026](https://top500.org/lists/top500/2026/11/)
- [TOP500, page d'accueil et annonce de la 68e édition](https://top500.org/)
- [TOP500, liste HPCG de novembre 2026](https://top500.org/lists/hpcg/2026/11/)
- [TOP500, description du test LINPACK](https://www.top500.org/project/linpack/)
- [HPCG Benchmark, présentation du test](https://www.hpcg-benchmark.org/)
- [Wikipédia (en), HPCG benchmark](https://en.wikipedia.org/wiki/HPCG_benchmark)
- [The Next Platform, Supercomputer Installs Take A Dive In The Second Half Of 2026](https://www.nextplatform.com/hpc/2026/11/16/supercomputer-installs-take-a-dive-in-the-second-half-of-2026/5310221)
