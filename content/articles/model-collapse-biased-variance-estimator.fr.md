---
title: "Une IA nourrie de textes d'IA oublie d'abord les cas rares"
summary: "Une étude de Nature montre que des modèles entraînés en chaîne sur leurs propres textes se dégradent. Le biais de la variance empirique, vu en cours de statistiques, explique pourquoi la diversité s'érode à chaque génération."
hook: "Un modèle d'IA entraîné sur les textes d'un autre modèle perd d'abord les cas rares, puis presque tout : chaque copie estime la diversité un peu trop bas, et l'erreur s'accumule."
category: "perspective"
date: "2024-07-24"
written: "2024-07"
readingMinutes: 5
course: "Statistiques et Apprentissage (1A)"
courseSlug: "statistiques-et-apprentissage-1a"
news:
  title: "AI models collapse when trained on recursively generated data"
  source: "Nature"
  url: "https://www.nature.com/articles/s41586-024-07566-y"
  date: "2024-07-24"
---

## Ce qui s'est passé

Le 24 juillet 2024, la revue Nature publie une étude d'Ilia Shumailov, de l'université d'Oxford, et de cinq coauteurs. Ils prennent un petit modèle de langue, OPT-125m, et l'ajustent sur des articles de Wikipédia. Ils lui font ensuite écrire des textes, entraînent un nouveau modèle sur ces seuls textes, et recommencent. À la neuvième génération, face à un passage qui parle de maîtres maçons, le modèle ne répond plus sur l'architecture : il énumère des lièvres à queue noire.

Les auteurs appellent ce phénomène l'effondrement du modèle. Il se déroule en deux temps : les événements rares disparaissent d'abord, puis le modèle converge vers une distribution qui ne ressemble plus à celle de départ. La question n'est pas théorique. Les modèles de langue apprennent sur des pages web, et le web se remplit de textes qu'ils ont eux-mêmes écrits.

```figure
file: fig-1.svg
caption: L'expérience de l'étude : chaque modèle apprend sur les textes du précédent
scroll: La chaîne de modèles s'allonge de gauche à droite, et la réponse du dernier sort du sujet
steps:
- Un premier modèle apprend sur des articles de Wikipédia, écrits par des humains. Face à un passage sur des maîtres maçons, il poursuit sur l'architecture.
- Le modèle 1 n'apprend que sur les textes produits par le modèle 0. Il parle encore d'architecture, mais place une basilique Saint-Pierre à Buenos Aires.
- On répète l'opération, chaque modèle n'étant nourri que par le précédent, jusqu'au modèle 9.
- Le modèle 9 répond par des lièvres à queue noire. Neuf copies de copie ont suffi à perdre le sujet.
```

## Un estimateur qui voit un peu trop étroit

Entraîner un modèle, c'est estimer une distribution à partir d'un échantillon. Le cours de statistiques appelle estimateur la règle de calcul qui transforme un échantillon en valeur approchée d'une grandeur inconnue, et biais l'écart entre la moyenne de cet estimateur et la vraie valeur.

Le polycopié traite un exemple qui tombe à pic. On observe N valeurs tirées d'une loi de moyenne µ et de variance σ², la variance mesurant la dispersion des valeurs autour de la moyenne. La moyenne empirique, c'est-à-dire la moyenne des N valeurs, est sans biais. La variance empirique S², moyenne des carrés des écarts à cette moyenne empirique, ne l'est pas : le cours montre que son espérance vaut (N − 1)/N × σ². La raison est simple. On mesure les écarts par rapport au centre de l'échantillon, qui est par construction au milieu des points observés, et non par rapport au vrai centre. Les écarts paraissent donc un peu plus petits qu'ils ne le sont.

Avec N = 10 observations, on retrouve en moyenne 90 % de la vraie variance. C'est pourtant ce S² que l'on obtient quand on ajuste une loi normale, la courbe en cloche, par maximum de vraisemblance, la méthode qui choisit les paramètres rendant les données observées les plus plausibles. Pour une seule estimation, ce défaut de 10 % est sans gravité, et le cours note qu'il s'efface quand N grandit.

## Quand l'estimation devient la donnée

Tout change si l'on enchaîne. Je tire 10 valeurs d'une courbe en cloche de variance 1, j'ajuste une nouvelle courbe, je tire 10 valeurs de celle-ci, et ainsi de suite. À chaque génération, la variance est multipliée en moyenne par 0,9. Après k générations, il en reste en moyenne 0,9 à la puissance k : 0,59 après 5 générations, 0,35 après 10, 0,12 après 20.

```figure
file: fig-2.svg
caption: La courbe ajustée se resserre de génération en génération (10 exemples à chaque fois, largeur moyenne)
scroll: Les courbes en cloche deviennent de plus en plus étroites et hautes, et les bords se vident
steps:
- La distribution de départ, de variance 1. Les zones grises, au-delà de deux écarts-types, portent les valeurs rares.
- Après 5 générations de 10 exemples, la variance moyenne n'est plus que 0,9 × 0,9 × 0,9 × 0,9 × 0,9 ≈ 0,59.
- Après 10 générations, elle tombe à 0,35. La courbe monte au centre parce qu'elle se vide sur les bords.
- Après 20 générations, il reste 0,12. Les valeurs rares de départ ont moins d'une chance sur un million d'être produites.
```

Un échantillon plus grand ralentit la perte sans l'arrêter. Avec 100 exemples, le facteur est 0,99, et il reste 37 % de la variance après 100 générations. De façon générale, la moitié est perdue au bout d'environ 0,69 × N générations.

```figure
file: fig-3.svg
caption: Part moyenne de la variance d'origine conservée, selon la taille de l'échantillon, d'après (N − 1)/N à la puissance k
scroll: Trois courbes descendent plus ou moins vite, puis une ligne marque le moment où la moitié est perdue
steps:
- Avec 10 exemples par génération, chaque passage garde 90 % de la variance. La courbe plonge.
- Avec 100 exemples, chaque passage garde 99 %. Il reste 37 % après 100 générations.
- Avec 1 000 exemples, il reste encore 90 % après 100 générations. La pente est faible, mais elle ne s'annule pas.
- La moitié de la variance est perdue en 7 générations pour 10 exemples, en 69 pour 100, et en 693 pour 1 000. Grossir l'échantillon retarde l'échéance.
```

On pourrait croire qu'il suffit de corriger le biais, en divisant par N − 1 comme le propose le cours. Le théorème de l'étude dit que non : avec des estimateurs sans biais et un échantillon de taille fixe, la variance tend quand même vers zéro, avec probabilité 1. Sans biais ne veut pas dire sans erreur. Chaque estimation garde une part de hasard, et la génération suivante prend cette estimation, hasard compris, pour la vérité. La variance est alors multipliée à chaque tour par un facteur aléatoire, et ces produits tirent vers le bas : gagner 50 % puis perdre 50 % laisse 75 %.

Surtout, rien ne ramène vers l'origine, et zéro est un piège. Prenons un mot qui apparaît une fois sur mille. Dans un échantillon de 1 000 mots, il est absent avec une probabilité de (1 − 1/1000) à la puissance 1000, soit 37 %. Sa fréquence estimée vaut alors zéro, et aucune génération suivante ne pourra l'écrire. C'est pour cela que les cas rares partent les premiers.

## Ce qu'il faut en retenir

La courbe en cloche est un modèle jouet. Pour un vrai modèle de langue, l'étude ajoute deux autres sources d'erreur, liées à ce que le réseau peut représenter et à la façon dont on l'entraîne, que ce calcul ignore. Il ne dit pas non plus à quelle vitesse le web réel se contamine.

L'étude indique aussi une sortie. Quand chaque génération conserve 10 % des données d'origine, la dégradation reste faible. Matthias Gerstgrasser, chercheur à Stanford cité par la MIT Technology Review, observe de son côté qu'ajouter des données synthétiques à des données réelles ne pose pas de problème majeur. Ce que je retiens, c'est que le danger vient de la boucle fermée : un estimateur acceptable une fois devient destructeur quand on le réapplique à sa propre sortie. Les textes écrits par des humains, et la possibilité de les reconnaître, prennent donc de la valeur.

## Sources

- [AI models collapse when trained on recursively generated data, Nature, 24 juillet 2024](https://www.nature.com/articles/s41586-024-07566-y)
- [Texte intégral de l'étude sur PubMed Central](https://pmc.ncbi.nlm.nih.gov/articles/PMC11269175/)
- [Article de la MIT Technology Review sur l'étude, 24 juillet 2024](https://www.technologyreview.com/2024/07/24/1095263/ai-that-feeds-on-a-diet-of-ai-garbage-ends-up-spitting-out-nonsense/amp/)
