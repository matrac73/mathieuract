---
title: "Un VIX à 45, c'est 3 % par jour : la règle en √t du mouvement brownien"
summary: "Le 4 avril 2025, le S&P 500 perd 6 % et le VIX clôture à 45,31. Le mouvement brownien explique comment lire ce chiffre annuel à l'échelle d'une journée, et pourquoi deux séances pareilles contredisent une volatilité fixe."
hook: "Un indice de la peur à 45 n'annonce pas une Bourse en baisse de 45 % : il annonce des journées à environ 3 % de variation, deux fois plus agitées qu'avant l'annonce des droits de douane."
category: "perspective"
date: "2025-04-04"
written: "2025-04"
readingMinutes: 5
course: "Processus stochastiques groupe avancé (3A)"
courseSlug: "processus-stochastiques-groupe-avance-3a"
news:
  title: "Markets tumble with S&P and Dow down for second day after China matches Trump tariffs"
  source: "PBS NewsHour (Associated Press)"
  url: "https://www.pbs.org/newshour/politics/markets-tumble-with-sp-and-dow-down-for-second-day-after-china-matches-trump-tariffs"
  date: "2025-04-04"
---

Vendredi 4 avril 2025, le S&P 500, l'indice qui regroupe 500 grandes entreprises américaines, a perdu 6 % en une séance et termine à 5 074 points. La veille, il avait déjà cédé 4,8 %, après l'annonce par Donald Trump, mercredi soir, de droits de douane d'au moins 10 % sur toutes les importations. La Chine a répondu vendredi par une taxe de 34 % sur les produits américains. Le même soir, le VIX, que l'on surnomme l'indice de la peur, clôture à 45,31. Il était à 21,51 deux jours plus tôt.

## Ce que mesure le VIX

Le VIX est calculé par la Bourse d'options de Chicago, le Cboe, à partir du prix des options sur le S&P 500. Une option est une assurance contre un mouvement de l'indice : plus les investisseurs craignent de grands écarts, plus elle coûte cher. Du prix de ces assurances, on déduit l'écart-type que le marché attend pour la variation de l'indice sur les trente prochains jours. L'écart-type est la taille typique d'un écart autour de la moyenne.

Le piège est dans l'unité. Le VIX est exprimé en rythme annuel : 45 signifie « 45 % sur un an », alors que personne ne raisonne sur un an un soir de panique. Pour savoir ce que cela représente sur une journée, il faut un modèle qui dise comment l'incertitude grandit avec le temps. C'est là que le cours intervient.

## La règle en √t

Le cours définit le mouvement brownien standard comme un processus B à trajectoires continues, nul au départ, dont les accroissements sont indépendants et vérifient B(t) − B(s) ∼ N(0, t − s). En clair : ce qui se passe entre deux instants ne dépend pas de ce qui s'est passé avant, et suit une loi normale (la courbe en cloche) dont la variance est égale à la durée écoulée.

Tout est dans ce dernier point. La variance est le carré de l'écart-type. Si la variance est proportionnelle à la durée, l'écart-type, lui, croît comme sa racine carrée. Le cours le résume en une remarque : le comportement du mouvement brownien « est en √t ».

Pour un cours de Bourse, le cours donne l'équation différentielle stochastique dX = a X dt + σ X dB : à chaque instant, le prix X reçoit un choc aléatoire proportionnel à sa valeur, d'intensité σ, que l'on appelle la volatilité. La formule d'Itô montre alors que le logarithme du prix est un mouvement brownien multiplié par σ, plus une dérive. Le rendement sur une durée t a donc pour écart-type σ√t.

Une année compte environ 252 séances, et √252 ≈ 15,9. Un VIX de 45,31 correspond donc à 45,31 ÷ 15,9 ≈ 2,9 % par jour, et à 45,31 ÷ √12 ≈ 13 % sur un mois. Diviser par 252 donnerait 0,18 % par jour, seize fois trop peu.

```figure
file: fig-1.svg
caption: Un écart-type de 45 % sur un an correspond à 2,9 % sur un jour, parce que l'incertitude brownienne croît comme √t
scroll: Un point isolé à un an est relié à l'origine par une droite grise, puis par une courbe orange en racine carrée sur laquelle apparaissent les valeurs à un mois et à un jour.
steps:
- Le VIX donne un seul point. Vendredi soir, il vaut 45 : c'est un écart-type de 45 % sur un an, soit 252 séances.
- Diviser par 252 est tentant et faux. On obtiendrait 0,18 % par jour, comme si l'incertitude s'accumulait en ligne droite.
- Les accroissements browniens sont indépendants, donc leurs variances s'ajoutent. L'écart-type grandit comme √t, très vite au début puis de plus en plus lentement.
- On lit la courbe à la bonne échelle. 45 % par an, c'est 13 % sur un mois et 2,9 % sur une seule journée.
```

## Deux séances que le modèle n'attendait pas

Reprenons la même conversion mercredi soir, avant la chute. Le VIX vaut 21,51, soit 1,4 % par jour. Une baisse de 4,8 % représente alors 3,5 écarts-types. Sous une loi normale, cela arrive une séance sur 4 000 environ, une fois tous les dix-sept ans. La baisse de 6 % du vendredi, mesurée avec ce même écart-type, vaut 4,4 écarts-types : une séance sur 190 000, soit plus de sept siècles de Bourse.

L'indépendance des accroissements aggrave le constat. Si jeudi ne dit rien sur vendredi, la probabilité d'observer les deux à la suite est le produit des deux, de l'ordre d'une chance sur un milliard. Quand un modèle déclare presque impossible ce que l'on vient de voir, c'est le modèle qu'il faut corriger, et ici la pièce fautive est connue : la volatilité σ n'est pas restée la même.

```figure
file: fig-2.svg
caption: La même baisse de 6 % est invraisemblable avec la volatilité de mercredi et presque banale avec celle de vendredi soir
scroll: Une cloche étroite apparaît, puis deux traits verticaux loin dans sa queue gauche, puis une cloche orange deux fois plus large qui englobe ces deux traits.
steps:
- Mercredi soir, le VIX à 21,5 décrit une cloche étroite. L'indice bouge typiquement de 1,4 % par séance.
- Jeudi, il perd 4,8 %. C'est à 3,5 écarts-types du centre, un écart attendu une séance sur 4 000.
- Vendredi, il perd encore 6 %. Avec la même cloche, ce serait une séance sur 190 000.
- Vendredi soir, le VIX à 45 décrit une cloche deux fois plus large. Une baisse de 6 % ou plus y pèse une séance sur 55.
```

Le marché a fait cette correction lui-même. Jeudi soir, le VIX est monté à 30,02, soit 1,9 % par jour. Vendredi soir, à 45,31, il annonce 2,9 % par jour. Avec cet écart-type, une baisse de 6 % ne vaut plus que 2,1 écarts-types, ce qui arrive une séance sur 55. Chaque soir, le prix des options a été réajusté pour que la veille redevienne plausible.

```figure
file: fig-3.svg
caption: Chaque soir, la variation quotidienne annoncée par le VIX est relevée, après avoir été largement dépassée
scroll: Des paires de barres se remplissent de gauche à droite, une barre grise basse pour l'écart-type annoncé et une barre claire haute pour la baisse réalisée, jusqu'à une dernière barre orange suivie d'un point d'interrogation.
steps:
- Mercredi soir, le VIX annonce pour jeudi un écart-type de 1,4 %.
- Jeudi, la baisse réalisée est de 4,8 %, plus de trois fois ce chiffre.
- Jeudi soir, l'annonce monte à 1,9 %. Vendredi, l'indice perd 6,0 %.
- Vendredi soir, l'annonce passe à 2,9 % par jour. C'est avec cette valeur qu'il faut aborder la séance de lundi.
```

## Ce que la notion ne dit pas

La règle en √t donne une taille, pas un sens. Un écart-type de 2,9 % par jour décrit aussi bien une hausse qu'une baisse.

Elle repose aussi sur deux hypothèses que ces deux jours malmènent. Dans l'exemple du cours, σ est une fonction du temps connue à l'avance. Ici, elle a doublé en deux séances à la suite de décisions politiques que personne ne pouvait dater : la volatilité est elle-même aléatoire, et il faudrait une seconde équation pour la décrire. Et les grandes variations se suivent, ce que l'indépendance des accroissements ne prévoit pas.

Enfin, le VIX est un prix d'assurance, pas une prévision. Je retiens surtout le geste de lecture : diviser par 16 pour passer de l'année à la journée, et garder en tête que le chiffre obtenu n'est valable que jusqu'à la prochaine annonce.

## Sources

- [PBS NewsHour / Associated Press, « Markets tumble with S&P and Dow down for second day after China matches Trump tariffs », 4 avril 2025](https://www.pbs.org/newshour/politics/markets-tumble-with-sp-and-dow-down-for-second-day-after-china-matches-trump-tariffs)
- [BNN Bloomberg / Associated Press, « Dow drops nearly 1,680 in biggest wipeout since 2020 as fears of fallout from tariffs shake markets », 3 avril 2025](https://www.bnnbloomberg.ca/tariffs/2025/04/03/dow-drops-nearly-1680-in-biggest-wipeout-since-2020-as-fears-of-fallout-from-tariffs-shake-markets/)
- [Cboe, historique quotidien de l'indice VIX (clôtures des 2, 3 et 4 avril 2025)](https://cdn.cboe.com/api/global/us_indices/daily_prices/VIX_History.csv)
- [Cboe, présentation de l'indice VIX](https://www.cboe.com/tradable_products/vix/)
- [Macroption, « VIX All-Time Highs and Biggest Spikes »](https://macroption.com/vix-all-time-high)
- [Wikipédia (en anglais), « VIX »](https://en.wikipedia.org/wiki/VIX)
- Cours « Calcul stochastique avancé », CentraleSupélec, 2022 : définition du mouvement brownien, remarque sur le comportement en √t, exemple de l'équation linéaire à bruit multiplicatif.
