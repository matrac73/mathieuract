---
title: "Prévoir juste à chaque date ne suffit pas : ce que le score des IA de prévision ne voit pas"
summary: "Un banc d'essai publié le 4 décembre montre que les modèles d'IA de prévision divisent l'erreur par deux sans être plus utilisables. La fonction d'autocovariance explique ce que leur score ne mesure pas."
hook: "Une prévision peut être juste date par date et rester inutilisable : il lui manque le lien entre deux dates voisines, et le score habituel des IA de prévision ne le regarde pas."
category: "perspective"
date: "2026-12-04"
written: "2026-12"
readingMinutes: 5
course: "Séries Chronologiques (3A)"
courseSlug: "series-chronologiques-3a"
news:
  title: "Are Time Series Foundation Models Ready for Real-World Deployment? A Benchmark of Real-World Laws, Paths and Events"
  source: "arXiv"
  url: "https://arxiv.org/abs/2612.07139"
  date: "2026-12-04"
---

Le 4 décembre 2026, quatre chercheurs (Xihao Piao, Zheng Chen, Yasuko Matsubara et Yasushi Sakurai) ont déposé sur arXiv un banc d'essai nommé UseCast. Il porte sur les modèles de fondation pour séries temporelles, c'est-à-dire des modèles d'IA entraînés une fois sur de très nombreuses séries, puis utilisés tels quels pour prévoir une série qu'ils n'ont jamais vue : débit d'une rivière, demande d'électricité, trafic routier. Dans les classements habituels, ces modèles font environ deux fois moins d'erreur qu'une méthode très simple, la prévision naïve saisonnière, qui recopie la saison précédente. UseCast pose une autre question : la prévision est-elle utilisable telle qu'elle est livrée ? Sur 55 tâches construites à partir de données publiques et évaluées sur des périodes de 2026, cinq de ces modèles réussissent 15 à 21 % des fenêtres de prévision, contre 21 % pour la méthode naïve.

Une partie de cet écart s'explique par une notion de mon cours de séries chronologiques : la fonction d'autocovariance.

## Ce que le score habituel regarde

Ces modèles ne donnent pas un seul chiffre par date, mais des quantiles. Le quantile 95 % est la valeur que la série a 95 % de chances de ne pas dépasser. Le score des classements, appelé WQL (weighted quantile loss), compare ces quantiles à la valeur observée, date par date, puis fait la moyenne. Il juge donc la loi de la série à chaque date, prise isolément.

Or une décision dépend rarement d'une date isolée. Les questions posées par UseCast sont de ce type : la série dépassera-t-elle un seuil d'ici la fin de l'horizon ? Les trajectoires simulées bougent-elles comme la vraie série ? Pour y répondre, il faut savoir comment les valeurs de dates voisines sont liées entre elles.

```figure
file: fig-1.svg
caption: Deux trajectoires qui ont la même loi à chaque date, donc le même score, mais pas le même mouvement
scroll: La bande des quantiles apparaît, puis une trajectoire lisse, puis une trajectoire en dents de scie dans la même bande
steps:
- Voici ce que le score évalue. À chaque date, la prévision donne une fourchette, ici entre le quantile 5 % et le quantile 95 %.
- Une vraie série reste dans cette fourchette en avançant par petits pas. Sa valeur de demain ressemble à celle d'aujourd'hui.
- On peut tirer une trajectoire dans la même fourchette, date après date, sans tenir compte de la veille. Elle respecte la même loi à chaque date.
- Le score, calculé date par date, ne les distingue pas. Pourtant, la seconde bouge environ sept fois plus d'un pas au suivant.
```

## L'autocovariance, la mémoire d'une série

Mon cours travaille sur des séries dites stationnaires : leur moyenne ne change pas au cours du temps, et le lien entre deux valeurs ne dépend que de l'écart h qui les sépare. Il définit alors la fonction d'autocovariance γ(h) = Cov(X_h, X_0). Pour h = 0, c'est la variance de la série, γ(0) = σ². Pour h = 1, elle mesure à quel point deux valeurs voisines varient ensemble. On la ramène entre −1 et 1 en divisant par γ(0) : c'est l'autocorrélation ρ(h).

Cette fonction fixe la taille des pas. La variance de l'écart entre deux valeurs voisines vaut Var(X_1 − X_0) = 2 γ(0) − 2 γ(1) = 2 σ² × (1 − ρ(1)). Prenons une série très persistante, avec ρ(1) = 0,98, par exemple la série autorégressive X_t = φ × X_(t−1) + ε_t étudiée dans le cours, avec φ = 0,98. Son pas typique vaut √(2 × 0,02) × σ = 0,20 σ. Si l'on tire maintenant chaque date indépendamment dans la même loi, ρ(1) = 0 et le pas typique vaut √2 × σ = 1,41 σ. Le rapport est d'environ 7, alors que la loi à chaque date n'a pas changé.

```figure
file: fig-2.svg
caption: La taille typique d'un pas ne dépend que de la corrélation entre valeurs voisines
scroll: La courbe se trace, puis deux points apparaissent à ses extrémités et un trait orange mesure leur écart
steps:
- Pour une série de variance σ², l'écart-type du pas entre deux dates voisines vaut σ × √(2 × (1 − ρ(1))). Plus les voisines sont liées, plus le pas est petit.
- Sans aucun lien, ρ(1) = 0. C'est le cas de tirages indépendants. Le pas typique vaut 1,41 σ.
- Avec ρ(1) = 0,98, le pas typique tombe à 0,20 σ. La série glisse au lieu de sauter.
- Entre les deux, le mouvement est multiplié par 7. Le score calculé date par date ne voit pas cette différence.
```

La même raison joue sur les seuils. Supposons qu'à chacune des 10 dates de l'horizon, la série ait 5 % de chances de dépasser un seuil. Si les dates sont indépendantes, la probabilité de le dépasser au moins une fois vaut 1 − 0,95¹⁰ ≈ 40 %. Si elles sont parfaitement liées, elle reste à 5 %. La bonne réponse est entre les deux, et seule l'autocovariance dit où.

## Ce que cela éclaire dans UseCast

Les auteurs font cette expérience sur des séries simulées, dont ils connaissent la prévision exacte. Cette prévision exacte réussit 78 % des fenêtres. Ils fabriquent ensuite des « imposteurs » : des prévisions qui ont exactement la même loi à chaque date, donc le même WQL, mais dont les trajectoires sont réarrangées. Leur taux de réussite tombe à 7 % et 2 %. Le score est identique, seule la dépendance entre dates a changé.

Le même défaut apparaît sur un vrai modèle. Sur un débit de rivière, les trajectoires du modèle Toto varient d'un jour à l'autre huit fois plus que la rivière, alors que son erreur médiane est presque celle du modèle Chronos-2 (26,8 contre 27,3 pieds cubes par seconde). Mon calcul avec ρ(1) = 0,98 donne un rapport du même ordre, mais c'est une illustration : l'article ne dit pas que Toto tire ses dates indépendamment.

```figure
file: fig-3.svg
caption: Taux de réussite mesurés par UseCast, sur séries simulées puis sur séries réelles
scroll: Les barres apparaissent une à une, de la prévision exacte jusqu'aux modèles corrigés
steps:
- Sur des séries simulées, la prévision exacte réussit 78 % des fenêtres. Ce n'est pas 100 %, car une décision reste un pari.
- Des copies de même loi à chaque date, mais aux trajectoires mélangées, obtiennent le même score et ne réussissent que 7 % et 2 % des fenêtres.
- Sur les séries réelles de 2026, cinq modèles de fondation font deux fois moins d'erreur que la méthode naïve, mais réussissent 15 à 21 % des fenêtres contre 21 %.
- Après des corrections simples, comme arrondir ou borner les valeurs, ils montent à 33 à 41 %. La méthode naïve corrigée reste à 22 %.
```

## Ce que la notion ne dit pas

L'autocovariance n'explique pas tout le résultat. La première cause d'échec, dans 54 % des fenêtres, est plus terre à terre : la prévision viole une règle connue de la série, par exemple un comptage négatif ou des parties dont la somme ne fait pas le total. C'est ce que réparent les corrections simples. De plus, le test de réalisme de UseCast ne calcule pas d'autocorrélation : il compare la rugosité des trajectoires (le pas moyen) et la taille de leurs pics à celles du passé récent. La rugosité est liée à ρ(1) par la formule ci-dessus, pas les pics. Enfin, les séries réelles ne sont pas toujours stationnaires, alors que mon calcul le suppose.

Je retiens qu'un score calculé date par date compare des lois, pas des trajectoires. Avant d'utiliser une prévision pour une alerte ou un dimensionnement, il faut vérifier aussi ce qui se passe d'une date à la suivante. C'est ce que recommandent les auteurs : publier le taux de réussite à côté du WQL.

## Sources

- [Piao, Chen, Matsubara, Sakurai, « Are Time Series Foundation Models Ready for Real-World Deployment? A Benchmark of Real-World Laws, Paths and Events », arXiv:2612.07139, 4 décembre 2026 (résumé)](https://arxiv.org/abs/2612.07139)
- [Texte intégral du même article](https://arxiv.org/html/2612.07139)
