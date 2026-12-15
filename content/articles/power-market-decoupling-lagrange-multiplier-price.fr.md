---
title: "492 € en Allemagne, 3 € en France : le prix d'une frontière fermée par une panne"
summary: "Le 25 juin 2024, une panne chez EPEX SPOT oblige à calculer les prix de l'électricité pays par pays. Les multiplicateurs de Lagrange expliquent pourquoi le prix allemand s'envole sans qu'aucune centrale ne manque."
hook: "Le 26 juin 2024, l'électricité de gros vaut 492 € en Allemagne et 3 € en France : aucune centrale ne manque, la Bourse a seulement calculé ses prix comme si les lignes entre pays n'existaient pas."
category: "perspective"
date: "2024-06-26"
written: "2024-06"
readingMinutes: 5
course: "Optimisation (2A)"
courseSlug: "optimisation-2a"
news:
  title: "Decoupling Session was run according to procedures of Single Day-Ahead Coupling"
  source: "EPEX SPOT"
  url: "https://www.epexspot.com/sites/default/files/download_center_files/2024-06-26_EPEXSPOT_Statement%20on%20partial%20decoupling_Final_0.pdf"
  date: "2024-06-26"
---

Mardi 25 juin 2024, EPEX SPOT, la Bourse où se vend chaque jour l'électricité du lendemain en Europe de l'Ouest, subit un problème technique sur son système de négociation. Elle ne peut pas remettre ses carnets d'ordres à temps au calcul commun européen et déclare un « découplage partiel ». Ses enchères pour la France, l'Allemagne, le Benelux, l'Autriche et la Pologne sont alors calculées pays par pays, sans aucune capacité d'échange aux frontières. Pour la livraison du mercredi 26 juin, le prix moyen ressort à 492,04 €/MWh en Allemagne et à 2,96 €/MWh en France. Entre 6 h et 7 h, le prix allemand atteint 2 325,83 €/MWh.

## Un marché qui est un problème d'optimisation

En temps normal, les ordres d'achat et de vente de tous les pays sont réunis dans un seul calcul, qui tire le meilleur parti des centrales de chacun compte tenu des lignes qui les relient. J'en garde ici la version la plus simple, que le cours appelle un programme linéaire : minimiser le coût total de production, sous trois familles de contraintes. Chaque pays doit recevoir exactement ce qu'il consomme. Chaque centrale est limitée par sa puissance. Chaque ligne entre deux pays est limitée par sa capacité.

Prenons un exemple inventé. Le pays A consomme 60 GW. Il dispose de 40 GW de centrales à 20 €/MWh, de 15 GW à 90 € et de 10 GW de secours à 500 €. Le pays B consomme 50 GW et dispose de 60 GW à 10 €. Une ligne de 8 GW les relie. La solution se trouve à la main : B produit 58 GW et en envoie 8 à A, qui produit le reste, soit 52 GW. La dernière centrale appelée en A coûte 90 €. Le tout revient à 2,46 millions d'euros par heure.

## Les prix sont des multiplicateurs de Lagrange

Pour traiter les contraintes, le cours construit le lagrangien : la fonction à minimiser, à laquelle on ajoute chaque contrainte multipliée par un coefficient. Ces coefficients, ν pour les égalités et λ ≥ 0 pour les inégalités, sont les multiplicateurs de Lagrange. On peut les lire comme des prix : un multiplicateur dit de combien le coût optimal varie quand on déplace sa contrainte d'une unité.

Le multiplicateur de l'équilibre du pays A vaut 90 €/MWh, car un MWh consommé en plus y serait produit par la centrale à 90 €. Celui du pays B vaut 10 €/MWh. Ce sont les prix de marché des deux pays.

La ligne a aussi son multiplicateur λ. La condition d'optimalité sur le flux échangé donne λ = prix de A − prix de B = 80 €/MWh : c'est ce que rapporterait un MW de ligne en plus, puisqu'il remplacerait de la production à 90 € par de la production à 10 €. Le cours ajoute la condition de complémentarité : λ × (flux − capacité) = 0. Si la ligne n'est pas saturée, λ est nul et les deux pays ont le même prix. Si les prix diffèrent, c'est que la ligne est pleine.

```figure
file: fig-1.svg
caption: Dans chaque pays, le prix est le coût de la dernière centrale appelée ; l'écart entre les deux prix est le multiplicateur de la ligne
scroll: Deux barres de centrales classées par coût sont d'abord utilisées séparément, puis une flèche de 8 GW relie les deux pays, la production se déplace et l'écart de prix s'affiche en orange sur la ligne.
steps:
- Sans ligne, chaque pays se débrouille seul. A doit appeler ses centrales de secours à 500 €, alors que B laisse 10 GW bon marché inutilisés.
- Avec une ligne de 8 GW, B produit 58 GW et en envoie 8. A n'a plus besoin de ses centrales à 500 € et son prix tombe à 90 €.
- Le prix d'un pays est le multiplicateur de sa contrainte d'équilibre. C'est le coût de la dernière centrale appelée, encadrée ici.
- La ligne est pleine, donc son multiplicateur n'est pas nul. Il vaut l'écart de prix, 90 − 10 = 80 €/MWh.
```

## Le découplage : une capacité forcée à zéro

Le 25 juin, aucune centrale n'est tombée en panne et aucune ligne n'a été coupée. EPEX SPOT a résolu le même problème avec une seule donnée changée : la capacité aux frontières, mise à zéro. Dans l'exemple, A doit alors appeler 5 GW à 500 €, son prix passe de 90 à 500 €, celui de B reste à 10 € et le coût total monte de 2,46 à 5,15 millions d'euros par heure. Le multiplicateur de la ligne vaut maintenant 490 €/MWh.

```figure
file: fig-2.svg
caption: Le coût total de l'exemple en fonction de la capacité de la ligne ; la pente de la courbe, au signe près, est le multiplicateur de la ligne
scroll: Un point apparaît pour une ligne de 8 GW, puis une courbe brisée descendante se trace de gauche à droite, et son premier tronçon, très raide, passe en orange.
steps:
- Avec la ligne de 8 GW, produire pour les deux pays coûte 2,46 millions d'euros par heure.
- On refait le calcul pour chaque capacité. Le coût baisse quand la ligne grandit, par tronçons droits de moins en moins raides.
- Autour de 8 GW, chaque MWh de ligne en plus économise 80 €. Au-delà de 10 GW, B n'a plus rien à vendre et la pente est nulle.
- Sans ligne, le coût est de 5,15 millions et la pente de 490 €/MWh. Le découplage ramène le marché à ce point.
```

Les prix réels se lisent de la même façon. Avec un échange interdit, l'écart de 489 €/MWh entre l'Allemagne et la France est le multiplicateur de cette contrainte : ce qu'aurait rapporté le premier MWh passé d'un carnet d'ordres à l'autre. EPEX SPOT affirme que ses prix ont été « correctement calculés » à partir des ordres reçus. C'est exact, et c'est tout le sujet : le calcul a bien trouvé l'optimum, mais celui d'un autre problème.

```figure
file: fig-3.svg
caption: Les prix publiés par EPEX SPOT pour le 26 juin 2024, comparés au prix moyen allemand de mai
scroll: Quatre barres horizontales apparaissent l'une après l'autre, d'abord minuscules puis de plus en plus longues, jusqu'à une barre orange qui traverse presque tout le schéma.
steps:
- En mai 2024, le prix moyen de l'électricité de gros en Allemagne était d'environ 63 €/MWh.
- Pour le 26 juin, l'enchère française calculée seule donne 2,96 €/MWh en moyenne. La barre est à peine visible.
- Le même jour, l'enchère allemande calculée seule donne 492 €/MWh en moyenne, près de huit fois le niveau de mai.
- Entre 6 h et 7 h, le prix allemand atteint 2 326 €/MWh. Aucun échange ne pouvait venir le faire baisser.
```

## Ce que le multiplicateur ne dit pas

Un multiplicateur est une valeur à la marge. Dans l'exemple, la ligne rapporte 490 € par MWh pour ses 5 premiers GW, 80 € ensuite, puis rien. Multiplier l'écart de prix par toute la capacité des frontières surestimerait donc ce qui a été perdu.

Il est aussi calculé sur les ordres déposés, pas sur le réseau physique. Ces ordres avaient été préparés pour un marché couplé, et les autres Bourses, Nord Pool et EXAA, n'ont pas été touchées. Leonhard Probst, de l'institut Fraunhofer ISE, souligne dans pv magazine qu'il n'y a pas eu de manque de capacité de production. Le prix de 2 326 € décrit un carnet d'ordres isolé, pas une pénurie.

Les conséquences sont pourtant réelles : EPEX SPOT a apparié 1 271 002 MWh à ces prix dans la zone, et l'aciérie Feralpi de Riesa a arrêté sa production le mercredi pour éviter les heures chères. Je retiens qu'un prix de marché est la réponse à un problème d'optimisation, et qu'il suffit d'en modifier une contrainte pour le déplacer.

## Sources

- [EPEX SPOT, « Decoupling Session was run according to procedures of Single Day-Ahead Coupling », communiqué du 26 juin 2024](https://www.epexspot.com/sites/default/files/download_center_files/2024-06-26_EPEXSPOT_Statement%20on%20partial%20decoupling_Final_0.pdf)
- [MNI, « End of Day Power Summary: Spot Prices Diverge on Decoupling », 25 juin 2024](https://mnimarkets.com/end-of-day-power-summary-spot-prices-diverge-on-decoupling)
- [pv magazine Deutschland, « Technische Panne an der Strombörse: Preis im Day-ahead-Markt steigt auf bis zu 2,33 Euro pro Kilowattstunde », 28 juin 2024](https://www.pv-magazine.de/2024/06/28/technische-panne-an-der-stromboerse-preis-im-day-ahead-markt-steigt-auf-bis-zu-233-euro-pro-kilowattstunde/)
- [OTE, « Information on the partial decoupling of the Single Day-Ahead Market Coupling », 28 juin 2024](https://www.ote-cr.cz/about-ote/ote-news/information-on-the-partial-decoupling-of-the-single-day-ahead-market-coupling-and-the-cancellation-of-the-3rd-intraday-auction-on-june-25)
- [ZfK, « 2300 Euro pro MWh: Börsenfehler lässt Strompreise hochschießen », 26 juin 2024](https://www.zfk.de/energie/strom/2300-euro-pro-mwh-boersenfehler-laesst-strompreise-hochschiessen)
- Cours « Optimisation », CentraleSupélec, 2020 : partie V (programmation linéaire, dualité et complémentarité) et partie VII (méthode des multiplicateurs de Lagrange, condition de complémentarité, théorème KKT).
