---
title: "Tempête de Noël : quand le froid arrête les centrales toutes ensemble"
summary: "Le 24 décembre 2022, 45 GW de centrales sont à l'arrêt sur le réseau PJM, près de trois fois ce que prévoyait le plan d'hiver : un modèle de fiabilité à pannes indépendantes explique pourquoi c'était jugé impossible, et la notion de cause commune explique pourquoi ça arrive."
hook: "Un réseau électrique supporte sans peine des pannes de centrales prises une à une ; ce qui le menace, c'est un froid extrême qui les fait tomber ensemble, comme ce 24 décembre dans l'est des États-Unis."
category: "perspective"
date: "2022-12-24"
written: "2022-12"
readingMinutes: 5
course: "Surveillance des Systèmes (1A)"
courseSlug: "surveillance-des-systemes-1a"
news:
  title: "Request for Emergency Order Under Section 202(c) of the Federal Power Act"
  source: "PJM Interconnection, lettre au ministère de l'Énergie des États-Unis"
  url: "https://www.energy.gov/sites/default/files/2022-12/PJM%20202%28c%29%20Request.pdf"
  date: "2022-12-24"
---

Ce 24 décembre, PJM, l'organisme qui pilote le réseau électrique d'une grande partie de l'est des États-Unis, demande en urgence au ministère de l'Énergie le droit de faire tourner ses centrales au-delà de leurs limites d'émissions. La veille au soir, une chute brutale des températures, avec des vents de plus de 60 km/h, a poussé la consommation au-delà de 135 000 MW. Au même moment, environ 45 000 MW de centrales, en majorité thermiques, sont arrêtées ou bridées, à cause du froid ou d'un manque de combustible, surtout de gaz. PJM a déclenché ses procédures d'urgence, demande aux habitants de baisser le chauffage jusqu'au matin de Noël et n'exclut pas des coupures.

## Ce que prévoyait le plan d'hiver

Mi-novembre, PJM présentait ses prévisions pour l'hiver : 186,1 GW de puissance installée (1 GW = 1 000 MW), dont 16,5 GW supposés à l'arrêt, et un scénario de forte demande qui laissait encore 14 GW de marge supplémentaire. Ce scénario retirait aussi la perte de la plus grosse installation, gaz et électricité confondus, soit 6,2 GW. Le 24 décembre, les arrêts atteignent près de trois fois les 16,5 GW prévus.

```figure
file: fig-1.svg
caption: Puissance installée, arrêts prévus et arrêts constatés sur le réseau PJM
scroll: La barre de la puissance installée se fait grignoter par la droite, d'abord par les arrêts prévus, puis par les arrêts du 24 décembre, jusqu'à toucher la ligne de la demande.
steps:
- Le réseau PJM dispose de 186 GW de centrales installées. C'est le stock dans lequel il puise pour suivre la demande.
- Le plan d'hiver suppose que 16,5 GW seront à l'arrêt. Il reste largement de quoi faire.
- Le 23 au soir, la demande dépasse 135 GW. Tant que la puissance disponible reste au-dessus de cette ligne, le réseau tient.
- Le 24, environ 45 GW sont arrêtés ou bridés. Si ces arrêts avaient coïncidé avec la pointe de la veille, il ne serait resté presque plus de marge.
```

## Un réseau, c'est un système « k sur n »

Dans le cours de surveillance des systèmes, on décrit un système par sa fonction de structure : chaque composant vaut 1 s'il fonctionne et 0 s'il est en panne, et la fonction dit si le système, lui, fonctionne. En série, il faut que tout marche. En parallèle, un seul composant suffit. Entre les deux, la structure « k sur n » fonctionne si au moins k composants sur n fonctionnent. Le cours donne l'exemple de « 2 sur 3 » : si chaque composant marche avec une probabilité r, le système marche avec la probabilité 3r² − 2r³. Avec r = 0,9, on obtient 0,972.

Un parc de centrales est un « k sur n » géant : il faut assez de groupes en marche pour couvrir la demande. Le cours précise une condition, écrite noir sur blanc dans les objectifs : ces formules valent pour des défaillances indépendantes, c'est-à-dire que la panne d'un composant ne change pas les chances de panne des autres.

Faisons le calcul avec un parc simplifié, qui n'est pas la liste réelle de PJM : 600 groupes de 310 MW, soit 186 GW. Chacun est en panne avec une probabilité d'environ 9 %, le rapport 16,5 / 186 du plan d'hiver. Le nombre de groupes en panne suit alors une loi binomiale : en moyenne 53 groupes, soit 16,5 GW, avec un écart-type (la dispersion typique autour de la moyenne) d'environ 7 groupes, soit 2,2 GW. Dans 95 % des cas, entre 12 et 21 GW sont à l'arrêt. Atteindre 45 GW demande 145 groupes en panne, à 13 écarts-types de la moyenne. La probabilité est inférieure à 10⁻²⁵ : en pratique, jamais.

```figure
file: fig-2.svg
caption: Pertes de production si chaque centrale tombe en panne indépendamment des autres (parc simplifié)
scroll: Une courbe en cloche étroite se dessine autour de 16,5 GW, puis la ligne des 45 GW apparaît très loin à droite, là où la courbe est à zéro.
steps:
- Si chaque groupe tombe en panne seul, avec 9 % de chances, la puissance perdue se concentre autour de 16,5 GW.
- La cloche est étroite : 95 % des cas tombent entre 12 et 21 GW. Plus il y a de groupes, plus les pannes se compensent.
- Le 24 décembre, environ 45 GW sont à l'arrêt, très loin à droite de la cloche.
- Avec des pannes indépendantes, ce niveau serait à 13 écarts-types de la moyenne : une probabilité inférieure à 10⁻²⁵.
```

## Le froid est une cause commune

Le calcul est juste ; c'est l'hypothèse qui ne tient pas. Le cours définit le taux de défaillance comme le risque instantané de panne d'un composant qui a fonctionné jusque-là. Ce taux n'est pas une constante de la machine : il dépend des conditions qu'elle subit. Quand il fait très froid partout en même temps, il augmente pour toutes les centrales à la fois : les équipements souffrent du gel, et le gaz, dont beaucoup de centrales dépendent, devient difficile à obtenir. C'est ce que l'on appelle une cause commune de défaillance.

Le modèle devient alors un mélange de deux situations. Un jour ordinaire, chaque groupe a 9 % de chances d'être en panne. Un jour de grand froid, ce chiffre monte pour tous, par exemple à 24 %, le rapport 45 / 186 constaté le 24 décembre. La probabilité de perdre 45 GW vaut à peu près la probabilité d'un tel froid, multipliée par environ une chance sur deux. Si ce froid survenait, hypothèse pour l'exemple, un jour d'hiver sur cent, le risque serait d'environ 0,5 % par jour, et non plus 10⁻²⁵. Le grand nombre de centrales ne protège plus : la compensation entre pannes ne marche que si elles sont indépendantes.

```figure
file: fig-3.svg
caption: Avec une cause commune, une seconde bosse apparaît autour de 45 GW
scroll: À côté de la cloche des jours ordinaires, une seconde cloche orange se dessine autour de 45 GW, reliée à la première par une flèche.
steps:
- Un jour ordinaire, chaque groupe a environ 9 % de chances d'être en panne : la cloche reste autour de 16,5 GW.
- Un grand froid relève le taux de panne de tous les groupes à la fois, ici à 24 % : la cloche entière se déplace vers 45 GW.
- Le poids de cette seconde bosse est la probabilité d'un tel froid. C'est elle, et non le nombre de centrales, qui fixe le risque.
- Le risque de grosse perte ne vient pas de l'accumulation de pannes isolées, mais d'une cause qui touche tout le monde.
```

## Ce qu'il faut en retenir

La redondance, c'est-à-dire avoir plus de composants que nécessaire, protège contre des pannes indépendantes. Elle protège mal contre une cause commune. La règle « N-1 » du cours, qui exige que le système tienne après la perte d'un composant, est de la même famille : la marge de 6,2 GW pour la plus grosse perte unique couvre un incident, pas un froid qui touche des dizaines de centrales. Pour ce type de risque, une moyenne ne suffit pas. Le cours propose la CVaR, la moyenne des pertes dans les pires cas, par exemple les 5 % pires jours : c'est elle qui voit la seconde bosse.

La notion a ses limites. Elle dit pourquoi un chiffre jugé impossible arrive, pas pourquoi chaque centrale a lâché : gel d'un capteur, pression de gaz insuffisante ou démarrage raté, il faudra examiner les arrêts un par un. Elle ne dit pas non plus combien coûterait la protection contre le froid, ni qui devrait la payer.

## Sources

- [PJM, lettre au ministère de l'Énergie des États-Unis, 24 décembre 2022 (demande d'ordre d'urgence)](https://www.energy.gov/sites/default/files/2022-12/PJM%20202%28c%29%20Request.pdf)
- [PJM Inside Lines, « PJM Asks Consumers To Conserve Electricity », 24 décembre 2022](https://insidelines.pjm.com/pjm-asks-consumers-to-conserve-electricity/)
- [PJM, « 2022 Winter Reliability Forum », présentation du 17 novembre 2022](https://secure.in.gov/iurc/files/1.-PJM_2022-2023-Winter-Readiness_for-IURC_Nov-17.pdf)
