---
title: "Vaccin de Pfizer : regarder avant la fin, sans tricher"
summary: "Pfizer et BioNTech annoncent plus de 90 % d'efficacité après un regard anticipé sur leur essai. Le temps d'arrêt, notion du cours de probabilités, dit à quelles conditions ce regard est honnête."
hook: "Regarder les résultats d'un essai avant la fin augmente le risque de fausse alerte, mais avec moins de dix vaccinés parmi 94 malades, l'annonce de Pfizer ne peut pas venir du hasard."
category: "perspective"
date: "2020-11-09"
written: "2020-11"
readingMinutes: 5
course: "Probabilités Avancées (2A)"
courseSlug: "probabilites-avancees-2a"
news:
  title: "Covid-19 vaccine from Pfizer and BioNTech is strongly effective, early data from large trial indicate"
  source: "STAT"
  url: "https://www.statnews.com/2020/11/09/covid-19-vaccine-from-pfizer-and-biontech-is-strongly-effective-early-data-from-large-trial-indicate/"
  date: "2020-11-09"
---

Lundi 9 novembre, Pfizer et BioNTech annoncent que leur vaccin contre le Covid-19 réduit de plus de 90 % le nombre de malades. Ce chiffre vient d'une analyse faite avant la fin de l'essai. Regarder les résultats en cours de route n'est pas anodin, et le cours de probabilités avancées a un mot précis pour en parler : le temps d'arrêt.

## Ce qui a été annoncé

L'essai compte 43 538 volontaires, dont 38 955 ont reçu leurs deux doses, de vaccin ou de placebo (un produit sans effet). Ensuite on attend, et l'on compte ceux qui tombent malades. Le plan prévoyait un premier regard à 32 malades, puis une analyse finale à 164. Fin octobre, les laboratoires ont renoncé au regard à 32 et l'ont repoussé à 62, après discussion avec l'agence américaine du médicament. Ils ont aussi cessé de confirmer les cas au fil de l'eau et mis les prélèvements de côté. Quand les tests ont repris, il y avait déjà 94 malades confirmés.

Un comité indépendant, le seul à savoir qui a reçu quoi, s'est réuni le dimanche 8 novembre. Il n'a transmis que la conclusion : plus de 90 % d'efficacité. La répartition des 94 malades entre les deux groupes n'est pas publiée, et d'après STAT les laboratoires eux-mêmes ne la connaissent pas.

```figure
file: fig-2.svg
caption: Le calendrier de l'essai se compte en malades confirmés, pas en jours
scroll: Les regards prévus apparaissent sur l'axe des malades, le premier est barré puis repoussé, et le regard réel se pose à 94
steps:
- Le plan de départ fixe deux rendez-vous, comptés en malades. Un premier regard à 32 et l'analyse finale à 164.
- Fin octobre, le regard à 32 est abandonné et repoussé à 62. La décision est prise sans connaître les résultats.
- Les tests reprennent et le compteur est déjà à 94. C'est sur ces 94 malades que porte l'analyse du 8 novembre.
- Les laboratoires ne voient que le nombre de malades. Seul le comité indépendant sait qui était vacciné, et il ne communique que la conclusion.
```

## Le temps d'arrêt et ce qu'il interdit

Supposons que le vaccin ne serve à rien et que les deux groupes aient la même taille. Chaque nouveau malade tombe alors dans l'un ou l'autre groupe comme à pile ou face. Je note Xn l'écart, après n malades, entre le nombre de malades sous placebo et sous vaccin. Cet écart monte ou descend de 1 à chaque malade, sans tendance. C'est une martingale : un processus dont la meilleure prévision pour demain, connaissant tout le passé, est sa valeur d'aujourd'hui.

Le moment où l'on décide de conclure est lui-même aléatoire. Le polycopié appelle temps d'arrêt « un temps aléatoire dont la réalisation n'est fonction que de l'information connue jusqu'à sa valeur ». Son exemple : le premier instant où Xn dépasse 1 est un temps d'arrêt, car il suffit d'avoir observé le passé pour savoir qu'il est arrivé. Le dernier instant où Xn dépasse 1 n'en est pas un, car il faudrait connaître toute la suite.

Le théorème d'arrêt dit que si X est une martingale et T un temps d'arrêt borné, alors E[XT] = E[X0]. En moyenne, l'écart au moment où l'on s'arrête vaut zéro, quelle que soit la règle. Le cours en tire qu'il n'existe pas de stratégie gagnante en temps fini dans un jeu équitable.

Mais le théorème parle d'une moyenne, pas de la probabilité de franchir un seuil. Prenons 100 malades et déclarons le vaccin efficace si l'écart atteint 20, soit 60 contre 40. Si l'on ne regarde qu'à la fin, le hasard seul donne ce résultat dans 2,8 % des cas. Si l'on regarde après chaque malade et que l'on s'arrête dès que l'écart atteint 20, on arrive à 4,6 %. Le théorème reste vrai, car les histoires qui ne s'arrêtent pas finissent en moyenne vers −1. Seulement, personne n'annonce celles-là.

```figure
file: fig-1.svg
caption: Avec un vaccin inutile, surveiller l'écart en permanence multiplie les fausses alertes
scroll: Des trajectoires de l'écart se dessinent de gauche à droite, un seuil apparaît, puis une trajectoire le franchit avant de redescendre
steps:
- Vaccin inutile, groupes égaux. Chaque malade fait monter ou descendre l'écart de 1, à pile ou face. L'écart erre autour de zéro.
- On fixe un seuil de 20, soit 60 malades contre 40. Si l'on ne regarde qu'au centième malade, le hasard seul le dépasse dans 2,8 % des cas.
- Cette trajectoire touche le seuil au soixantième malade, puis redescend. Celui qui surveille en continu s'arrête là et crie victoire.
- En s'arrêtant au premier franchissement, la fausse alerte passe à 4,6 %. Regarder plus souvent, c'est se donner plus de chances de se tromper.
```

## Ce que cela dit de l'annonce

Un essai sérieux répond à ce problème de deux façons. Il écrit la règle d'arrêt avant de commencer, en nombre de malades et non en dates. Et il rend les regards anticipés plus exigeants : d'après STAT, à 32 malades, il aurait fallu moins de six vaccinés parmi eux pour annoncer un succès.

Le changement de calendrier d'octobre pose alors une question précise. Un temps d'arrêt peut dépendre du passé, mais seulement de l'information dont dispose celui qui décide. Les laboratoires ne voient pas l'écart, seulement le total. Leur décision de repousser le regard n'a donc pas pu s'appuyer sur une trajectoire favorable. C'est le rôle du comité indépendant : séparer celui qui voit l'écart de celui qui choisit quand regarder.

Reste l'ampleur. Une efficacité supérieure à 90 % avec des groupes égaux signifie au plus 8 vaccinés parmi les 94 malades. À pile ou face, on en attendrait 47, à 5 près. Huit ou moins, c'est moins d'une chance sur cent millions de milliards. Un regard anticipé peut doubler une probabilité de fausse alerte, il ne peut pas fabriquer un écart pareil.

```figure
file: fig-3.svg
caption: Le résultat annoncé est hors de portée du hasard, regard anticipé ou non
scroll: La courbe en cloche du hasard se dessine autour de 47, puis le résultat de l'essai apparaît tout à gauche, loin de la courbe
steps:
- Si le vaccin est inutile, le nombre de vaccinés parmi 94 malades suit une courbe en cloche centrée sur 47.
- Dans 95 % des cas, ce nombre tombe entre 38 et 56. L'écart-type, qui mesure la largeur de la cloche, vaut environ 5.
- Plus de 90 % d'efficacité, c'est au plus 8 vaccinés parmi les 94 malades.
- Ce point est à 8 écarts-types du centre. Le hasard le produit moins d'une fois sur cent millions de milliards.
```

## Ce que la notion ne dit pas

Mon calcul simplifie. Je suppose des groupes égaux et un vaccin sans aucun effet, alors que le vrai plan d'analyse a ses propres seuils, que le communiqué ne détaille pas.

Surtout, le temps d'arrêt ne protège que contre une erreur : prendre un coup de chance pour un effet. Il ne dit rien de la durée de la protection, des formes graves ou de la transmission sans symptômes, trois inconnues que relève STAT. Et les résultats ne sont pour l'instant ni publiés ni relus par d'autres chercheurs. L'essai continue jusqu'à 164 malades.

## Sources

- [STAT, « Covid-19 vaccine from Pfizer and BioNTech is strongly effective, early data from large trial indicate », 9 novembre 2020](https://www.statnews.com/2020/11/09/covid-19-vaccine-from-pfizer-and-biontech-is-strongly-effective-early-data-from-large-trial-indicate/)
- [Science News, « Pfizer's COVID-19 vaccine is 90% effective, preliminary trial data show », 9 novembre 2020](https://www.sciencenews.org/article/coronavirus-covid-19-vaccine-pfizer-effective-early-trial-data)
- Polycopié de Probabilités Avancées, CentraleSupélec : chapitre 1.3 (temps d'arrêt) et chapitre 2.3 (théorème d'arrêt)
