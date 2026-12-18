---
title: "Attaque quantique contre ML-KEM : rapide, mais selon quel paramètre ?"
summary: "Anthropic a publié un algorithme quantique quasi polynomial contre le problème sous ML-KEM ; la complexité paramétrée explique pourquoi il reste sans portée pratique."
hook: "L'attaque quantique publiée par Anthropic n'est rapide que selon un réglage que les standards ont figé ; selon celui qu'ils augmentent pour se protéger, son coût explose, d'où son absence de danger pratique."
category: "perspective"
date: "2026-11-30"
written: "2026-11"
readingMinutes: 5
course: "ALGO+ (3A)"
courseSlug: "algo-3a"
news:
  title: "Galactic quasi-polynomial quantum algorithms for integral and module lattices, et trois autres articles sur les réseaux euclidiens"
  source: "Anthropic (dépôt formal-math sur GitHub)"
  url: "https://github.com/anthropics/formal-math/tree/main/lattices"
  date: "2026-11-30"
---

Le 30 novembre, Anthropic a publié quatre articles de mathématiques sur la cryptographie fondée sur les réseaux euclidiens, accompagnés d'une vérification formelle en Lean, un logiciel qui contrôle les preuves pas à pas. Le résultat principal est un algorithme quantique pour Module-LWE, le problème sur lequel repose ML-KEM, le mécanisme d'échange de clés conçu pour résister aux futurs ordinateurs quantiques. Chez Cloudflare, 73 % du trafic humain est déjà chiffré de cette façon.

Le mot qui a circulé est « quasi polynomial », qui sonne comme « presque facile ». Pourtant le dépôt d'Anthropic écrit que ses algorithmes « ne sont pas pratiques pour les paramètres de ML-KEM et ML-DSA », et Cloudflare estime que les exécuter sur ces paramètres demanderait plus de ressources qu'il n'en existe dans notre galaxie. Les deux affirmations sont vraies en même temps. Pour le voir, il suffit d'une idée du cours d'algorithmique avancée (ALGO+) que j'ai suivi en troisième année : une complexité se lit paramètre par paramètre.

## Une complexité se lit paramètre par paramètre

Le cours prend l'exemple de la couverture de sommets. On a un graphe, par exemple des carrefours reliés par des rues, et l'on cherche k carrefours tels que chaque rue touche au moins l'un d'eux. La méthode naïve énumère tous les groupes de k sommets parmi n et teste chacun : son coût est en O(n^(k+1)), et le cours note que « rapidement avec k et n cet algorithme devient inefficace ». Un algorithme récursif, qui pour chaque rue essaie l'une puis l'autre de ses extrémités, coûte O(n · 2^k).

Avec n = 1 000 et k = 10, la première méthode demande de l'ordre de 10³³ opérations, la seconde environ un million. La différence ne tient pas à n mais à l'endroit où se trouve k : en exposant de n dans le premier cas, dans un facteur séparé dans le second. Le cours appelle FPT (« fixed-parameter tractable ») un algorithme dont le coût s'écrit f(κ) · poly(n) : toute l'explosion est confinée dans une fonction du paramètre κ, et la taille n n'intervient que de façon polynomiale. Il range dans une classe plus large, XP, les problèmes résolus en temps |I|^f(κ), où le paramètre monte dans l'exposant.

La leçon : dire qu'un algorithme est « polynomial » ou « quasi polynomial » n'a de sens que si l'on précise quelle quantité grandit et laquelle reste fixe.

```figure
file: fig-1.svg
caption: Deux algorithmes pour le même problème, selon que k est en exposant ou à part
scroll: Deux droites partent du même point ; l'une grimpe jusqu'à 10⁶³, l'autre reste presque à plat.
steps:
- La recherche exhaustive coûte n^(k+1). Sur une échelle logarithmique, son coût monte en ligne droite, d'un facteur 1 000 à chaque fois que k augmente de 1.
- L'algorithme récursif coûte n · 2^k. Le paramètre k est sorti de l'exposant de n : le coût ne double qu'à chaque cran de k.
- À k = 10, l'écart est de 10³³ contre 10⁶ opérations, alors que n est le même. C'est la place du paramètre qui fait la différence.
```

## Quasi polynomial en n, explosif en k

Un réseau « modulaire » comme celui de ML-KEM se décrit par deux nombres : le degré n d'un polynôme, et le rang k, le nombre de blocs empilés. Le standard fixe n = 256 pour toutes ses versions et règle la sécurité avec le rang : k = 2 pour ML-KEM-512, 3 pour ML-KEM-768, 4 pour ML-KEM-1024.

Le dépôt d'Anthropic énonce la borne prouvée pour Module-LWE sous la forme d'un temps 2^(c · k⁸ · (log₂ n)²), où c est une constante. À rang fixé, c'est quasi polynomial en n : on peut la réécrire n^(c · k⁸ · log₂ n), un exposant qui ne croît qu'avec le logarithme de n. C'est la nouveauté, et l'analyse de PostQuantum.com note que cette dépendance en n est bien meilleure que ce que l'on attendait.

Mais dans ML-KEM, n ne bouge pas. C'est k qui bouge, et k est à la puissance 8 dans l'exposant. Avec log₂ 256 = 8, donc (log₂ n)² = 64, l'exposant vaut, en unités de c :

- ML-KEM-512 (k = 2) : 256 × 64 = 16 384 ;
- même rang, n doublé à 512 : 256 × 81 = 20 736, soit × 1,27 ;
- ML-KEM-768 (k = 3) : 6 561 × 64 = 419 904, soit × 25,6 ;
- ML-KEM-1024 (k = 4) : 65 536 × 64 = 4 194 304, soit × 256.

Ces rapports ne dépendent pas de c. Dans le vocabulaire du cours, le rang joue le rôle du paramètre κ, mais il est dans l'exposant, comme dans la recherche exhaustive, et en plus multiplié par le logarithme de n : on est encore plus loin d'un algorithme FPT. Cloudflare le dit à sa façon : quand on monte le niveau de sécurité de ML-KEM, le coût de l'attaque est exponentiel, pas quasi polynomial. PostQuantum.com en tire la conséquence pratique : ML-KEM-512, de rang le plus faible, a la marge la plus mince.

```figure
file: fig-2.svg
caption: L'exposant du coût de l'attaque, selon le réglage que l'on fait varier
scroll: Les barres s'allongent à peine quand n double, puis bondissent quand le rang passe de 2 à 3 puis 4.
steps:
- Pour ML-KEM-512, le rang vaut 2 et le degré 256 : l'exposant vaut 16 384 fois la constante c.
- Doubler le degré n ne multiplie l'exposant que par 1,27. C'est le sens de « quasi polynomial en n ».
- Passer au rang 3, comme ML-KEM-768, multiplie l'exposant par 25,6.
- Passer au rang 4, comme ML-KEM-1024, le multiplie par 256. Or c'est le rang que le standard augmente pour gagner en sécurité.
```

## Ce que cela donne en ordres de grandeur

Ces schémas visent un coût d'attaque d'au moins 2^128 opérations pour leur plus petite version ; c'est le chiffre que Cloudflare rappelle pour ML-DSA, l'algorithme de signature de la même famille. L'analyse de PostQuantum.com estime l'attaque complète contre ML-KEM-512 à bien plus de 2^1000 opérations quantiques. Elle rappelle, pour comparer, qu'une borne de Seth Lloyd (2001) évalue à environ 2^399 le nombre d'opérations élémentaires que l'univers a pu effectuer depuis son origine, et que l'algorithme de Shor contre les clés de Bitcoin est estimé à environ 2^26 portes. Si l'on suit la forme de la borne, passer à ML-KEM-1024 multiplie encore l'exposant par 256.

```figure
file: fig-3.svg
caption: Le coût estimé de l'attaque, placé parmi d'autres ordres de grandeur
scroll: Des repères s'allument de gauche à droite sur une échelle de puissances de 2, jusqu'à l'attaque qui sort du cadre.
steps:
- Une attaque quantique praticable, comme Shor contre les clés de Bitcoin, est estimée à environ 2^26 portes.
- Les schémas post-quantiques visent au moins 2^128 opérations pour casser leur plus petite version.
- Environ 2^399 : la borne de Seth Lloyd sur le nombre d'opérations effectuées par l'univers depuis son origine.
- L'attaque contre ML-KEM-512 dépasse largement 2^1000 ; pour ML-KEM-1024, la borne multiplie encore l'exposant par 256.
```

## Ce qu'il faut en retenir

L'étiquette « quasi polynomial » est exacte, mais elle décrit la croissance selon n, le réglage que les standards ont figé. Selon k, celui qu'ils augmentent, le coût explose. C'est pour cela que l'attaque ne menace aucun système déployé : Cloudflare la qualifie de « purement théorique ».

La notion ne dit pas tout. Une borne asymptotique ne dit pas si ses constantes baisseront, et PostQuantum.com s'attend à ce que l'attaque s'améliore. Elle ne dit pas non plus que de meilleurs algorithmes n'existent pas : elle classe celui que l'on a. Enfin, Cloudflare a avancé de 2029 à 2027 son objectif d'un trafic entièrement post-quantique, mais en invoquant sa propre analyse de risque et une déclaration conjointe des agences américaines, pas ces articles seuls. Je retiens surtout le réflexe que donne le cours : devant un « polynomial » ou un « quasi polynomial », demander d'abord en quoi.

## Sources

- [Anthropic, dépôt formal-math : articles et formalisation Lean sur les réseaux euclidiens](https://github.com/anthropics/formal-math/tree/main/lattices)
- [Cloudflare, « Post-quantum cryptography is still safe » (1er décembre 2026, mis à jour le 3 décembre)](https://blog.cloudflare.com/pq-is-still-safe/)
- [PostQuantum.com, « Anthropic Lattice Attack: What It Means for ML-KEM » (1er décembre 2026)](https://postquantum.com/post-quantum/anthropic-lattice-attack-ml-kem/)
- [DEV Community, « December 2026 PQC News »](https://dev.to/u11d/december-2026-pqc-news-accelerating-your-migration-strategy-jp8)
- Cours ALGO+ (3A), « Cours 3 : FPTAS, FPT (complexité paramétrée) »
