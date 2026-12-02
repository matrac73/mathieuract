---
title: "Amazon emprunte à 0,75 % : ce que le taux ne dit pas"
summary: "Amazon lève 13 milliards de dollars en obligations convertibles à 0,75 %. En découpant le montage en obligation et en options, comme dans l'exercice de réplication statique du cours, on retrouve son coût réel."
hook: "Amazon emprunte 13 milliards à 0,75 % parce que le prêteur reçoit aussi un droit sur l'action ; une fois ce droit compté, l'emprunt coûte au moins 4,6 % par an."
category: "perspective"
date: "2026-12-01"
written: "2026-12"
readingMinutes: 5
course: "Marchés financiers (2A)"
courseSlug: "marches-financiers-2a"
news:
  title: "Amazon.com, Inc. Announces Pricing of $13 Billion 0.75% Convertible Senior Notes"
  source: "Amazon"
  url: "https://press.aboutamazon.com/2026/12/amazon-com-inc-announces-pricing-of-13-billion-0-75-convertible-senior-notes"
  date: "2026-12-01"
---

Le 1er décembre 2026, Amazon a fixé les conditions d'un emprunt de 13 milliards de dollars. Les titres rapportent 0,75 % d'intérêt par an et seront remboursés le 15 janvier 2030. Ce sont des obligations convertibles : si l'action dépasse 341,23 $, soit 30 % de plus que son cours du jour (262,48 $), le prêteur touche en plus la hausse au-delà de ce seuil. Le même jour, Amazon a acheté à des banques, pour 1,385 milliard de dollars, des options appelées « capped calls », plafonnées à 524,96 $.

Un taux de 0,75 % paraît très bas. Le cours de marchés financiers donne la méthode pour voir ce qu'il cache : découper le montage en morceaux simples, puis additionner leurs prix.

## Un titre, deux morceaux

Une obligation est un prêt : on verse 1 000 $, on reçoit des intérêts, puis on récupère 1 000 $ à l'échéance. Un call est une option d'achat : le droit d'acheter une action à un prix fixé d'avance, le prix d'exercice. Si l'action finit à S et que le prix d'exercice est K, le call rapporte S − K quand S dépasse K, et rien sinon. Le cours note ce gain (S − K)+ et l'appelle le payoff.

Le communiqué d'Amazon dit que chaque titre de 1 000 $ se convertit sur la base de 2,9306 actions. Or 1 000 ÷ 2,9306 = 341,23 $. Tant que l'action reste sous ce seuil, le prêteur récupère ses 1 000 $. Au-dessus, il reçoit la valeur de 2,9306 actions. Si l'action finit à 400 $, cela fait 2,9306 × 400 = 1 172 $. Le titre vaut donc exactement une obligation plus 2,9306 calls de prix d'exercice 341,23 $.

```figure
file: fig-1.svg
caption: Ce que reçoit le prêteur à l'échéance, selon le cours de l'action Amazon
scroll: La ligne plate de l'obligation apparaît, puis la pente du call s'y ajoute au-delà de 341 $
steps:
- L'action Amazon vaut 262 $ le jour de l'émission. On regarde ce que touchera le prêteur en 2030, pour 1 000 $ prêtés, selon le cours atteint.
- Une obligation classique rend 1 000 $ quel que soit le cours. C'est une ligne plate.
- Le titre convertible ajoute un call. Au-delà de 341 $, le prêteur reçoit la valeur de 2,9306 actions et la ligne monte.
- Exemple. Si l'action finit à 400 $, le prêteur reçoit 2,9306 × 400 = 1 172 $ au lieu de 1 000 $.
```

## La règle du cours : les prix s'additionnent

Un exercice d'examen du cours, intitulé « Static Replication », demande de montrer ceci. Si un payoff X s'écrit comme une somme de calls, X = a1 × (S − K1)+ + a2 × (S − K2)+ + …, alors son prix est la même somme appliquée aux prix des calls : P(X) = a1 × C(K1) + a2 × C(K2) + …, où C(K) est le prix du call de prix d'exercice K. Les coefficients peuvent être négatifs : vendre un call compte pour −1.

La raison est l'absence d'opportunité d'arbitrage, l'hypothèse de base du cours : on ne peut pas gagner de l'argent à coup sûr sans rien risquer. Si le paquet coûtait plus cher que la somme de ses morceaux, il suffirait de vendre le paquet et d'acheter les morceaux pour empocher la différence sans risque. Des acheteurs se précipiteraient et l'écart se refermerait.

## Ce que le capped call change

Le capped call qu'achète Amazon rapporte la hausse de l'action entre 341,23 $ et 524,96 $, et rien de plus au-delà. C'est un call acheté à 341,23 $ moins un call vendu à 524,96 $. Additionnons les positions d'Amazon : un call vendu à 341,23 $ (celui logé dans le titre), un call acheté à 341,23 $, un call vendu à 524,96 $. Les deux premiers s'annulent. Il reste un call vendu à 524,96 $, le double du cours actuel.

```figure
file: fig-2.svg
caption: Ce qu'Amazon doit, reçoit et supporte vraiment, par action, selon le cours à l'échéance
scroll: Trois courbes se superposent, celle due aux prêteurs, celle reçue des banques, puis leur différence en orange
steps:
- Amazon doit aux porteurs la hausse de l'action au-delà de 341 $. C'est le payoff d'un call vendu.
- Le capped call acheté aux banques rembourse cette hausse, mais seulement jusqu'à 525 $. Au-delà, le montant reçu plafonne à 184 $ par action.
- La différence est ce qui reste à la charge d'Amazon. Elle est nulle jusqu'à 525 $, puis elle monte. C'est le payoff d'un call à 525 $.
- Exemple à 600 $. Amazon doit 259 $ par action, reçoit 184 $ des banques et supporte 75 $.
```

La règle d'addition donne alors le coût réel. Les 1,385 milliard payés pour le capped call représentent 106,5 $ par titre de 1 000 $. Après les frais, le communiqué annonce 12,96 milliards de produit net. Il reste donc à Amazon environ 890 $ par titre. En face, Amazon a vendu deux choses : une obligation à 0,75 % et un call à 524,96 $. Un call ne peut pas valoir moins que zéro, donc l'obligation seule vaut au plus 890 $.

Recevoir 890 $ aujourd'hui, payer 7,50 $ d'intérêt par an et rendre 1 000 $ un peu plus de trois ans plus tard revient, d'après mon calcul, à emprunter à environ 4,6 % par an. C'est un minimum, puisque le call à 524,96 $ vaut quelque chose.

```figure
file: fig-3.svg
caption: Le bilan de l'opération pour 1 000 $ de titre émis
scroll: La barre des 1 000 $ reçus se découpe pendant que la liste des engagements d'Amazon se simplifie
steps:
- Pour chaque titre, les investisseurs versent 1 000 $ à Amazon.
- En échange, Amazon promet de rendre 1 000 $ en 2030, de verser 0,75 % par an, et cède un call à 341 $.
- Amazon paie 106,5 $ aux banques pour le capped call. Le call à 341 $ est annulé, il reste un call vendu à 525 $.
- Amazon garde environ 890 $. L'obligation seule vaut donc au plus 890 $, ce qui correspond à un taux d'au moins 4,6 % par an.
```

## Ce qu'il faut en retenir

Le 0,75 % affiché n'est pas le prix de l'argent. Les prêteurs acceptent un intérêt faible parce qu'ils reçoivent un call en plus, et Amazon dépense tout de suite une partie de la somme pour racheter l'essentiel de ce call. Une fois les morceaux séparés, on retrouve le taux d'un emprunt ordinaire, plus un pari limité : Amazon ne cède de la valeur à ses prêteurs que si l'action double.

La méthode a ses limites. Elle dit comment les prix des morceaux sont liés, pas ce que vaut chaque call : pour cela, il faut un modèle des mouvements de l'action, comme le modèle binomial du cours. Mon calcul ignore aussi la fiscalité et les clauses de remboursement anticipé. Enfin, le communiqué prévient que les banques qui ont vendu le capped call se couvrent en traitant l'action Amazon, ce qui peut en faire bouger le cours. Le raisonnement du cours suppose au contraire que l'on achète et vend sans déplacer les prix.

## Sources

- [Amazon.com, Inc. Announces Pricing of $13 Billion 0.75% Convertible Senior Notes, communiqué d'Amazon, 1er décembre 2026](https://press.aboutamazon.com/2026/12/amazon-com-inc-announces-pricing-of-13-billion-0-75-convertible-senior-notes)
