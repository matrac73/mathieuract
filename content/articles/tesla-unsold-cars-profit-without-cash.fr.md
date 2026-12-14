---
title: "Tesla gagne 1,1 milliard et en brûle 2,5 : le rôle des voitures invendues"
summary: "Au premier trimestre 2024, Tesla affiche un bénéfice mais une trésorerie en recul. La différence tient à une règle du compte de résultat : un produit en stock n'est pas encore une charge."
hook: "Tesla a gagné de l'argent début 2024 tout en voyant sa caisse fondre de plus de 2 milliards, parce qu'une voiture fabriquée mais pas encore vendue se paie tout de suite sans compter comme une dépense."
category: "perspective"
date: "2024-04-23"
written: "2024-04"
readingMinutes: 5
course: "Finance d_Entreprise (1A)"
courseSlug: "finance-d-entreprise-1a"
news:
  title: "Tesla First Quarter 2024 Update"
  source: "Tesla (document déposé à la SEC)"
  url: "https://www.sec.gov/Archives/edgar/data/1318605/000095017024046895/tsla-ex99_1.htm"
  date: "2024-04-23"
---

## Ce que Tesla a publié

Le 23 avril 2024, Tesla présente ses comptes du premier trimestre. Le chiffre d'affaires atteint 21,3 milliards de dollars et le bénéfice net 1,14 milliard (1,13 milliard pour la part qui revient à ses actionnaires). Pourtant, la trésorerie et les placements du groupe reculent de 2,2 milliards en trois mois, à 26,9 milliards. Le flux de trésorerie libre, c'est-à-dire l'argent produit par l'activité une fois les investissements payés, est négatif de 2,53 milliards.

Tesla donne elle-même les deux causes : une hausse des stocks de 2,7 milliards et 1,0 milliard d'investissements dans des infrastructures d'intelligence artificielle. La première se lit directement dans les volumes. Sur le trimestre, le groupe a produit 433 371 voitures et en a livré 386 810. Il en reste 46 561 quelque part entre l'usine et le client.

```figure
file: fig-1.svg
caption: Tesla a produit 46 561 voitures de plus qu'elle n'en a livré, et ses stocks ont gonflé.
scroll: Les deux barres de volumes apparaissent l'une après l'autre, puis l'écart s'allume en orange et se retrouve dans les stocks du bilan.
steps:
- De janvier à mars 2024, les usines de Tesla sortent 433 371 voitures.
- Sur la même période, 386 810 voitures seulement sont livrées à des clients.
- L'écart est de 46 561 voitures. Elles ont été fabriquées, donc payées, mais elles n'ont encore rien rapporté.
- Au bilan, les stocks passent de 13,6 à 16,0 milliards de dollars en trois mois.
```

## Ce que dit le cours : un produit en stock n'est pas une charge

Mon cours de finance d'entreprise de première année reposait sur un jeu de gestion et sur des QCM. L'un d'eux posait la situation suivante : « vous avez fabriqué 400 produits et vous en avez vendu 350 à 500 € HT ». La réponse attendue était que le chiffre d'affaires vaut 350 × 500 = 175 000 €. Seuls les produits vendus comptent.

Que deviennent les 50 autres ? Le cours répond en deux temps. D'abord, les stocks de produits finis sont valorisés à leur coût de production, pas à leur prix de vente. Ensuite, le compte de résultat (le tableau qui mesure l'enrichissement sur une période) ajoute aux ventes une ligne « production stockée », qui annule la dépense de fabrication des produits pas encore vendus.

Je prolonge l'exemple avec une hypothèse à moi : chaque produit coûte 300 € à fabriquer, et tout se paie comptant. L'entreprise a dépensé 400 × 300 = 120 000 €. Elle a encaissé 175 000 €. Sa trésorerie augmente donc de 55 000 €. Son résultat, lui, vaut 175 000 + 15 000 de production stockée − 120 000 = 70 000 €. Les 15 000 € d'écart sont exactement les 50 produits en stock, à 300 € pièce.

```figure
file: fig-2.svg
caption: Sur l'exemple du cours, le résultat dépasse la trésorerie du coût des produits restés en stock.
scroll: Les carrés des produits se remplissent quand ils sont vendus, pendant que les deux tableaux se complètent ligne par ligne jusqu'à faire apparaître l'écart en orange.
steps:
- L'entreprise fabrique 400 produits à 300 € pièce. Elle paie 120 000 € tout de suite.
- Elle en vend 350 à 500 €. Elle encaisse 175 000 €.
- Le compte de résultat ajoute 15 000 € de production stockée, ce qui efface le coût des 50 invendus. Le résultat est de 70 000 €.
- La caisse, elle, n'a gagné que 55 000 €. Les 15 000 € manquants sont dans l'entrepôt, sous forme de 50 produits.
```

Le cours en tirait une règle, posée elle aussi en QCM : si le résultat du mois est positif, peut-on dire que la trésorerie le sera ? La bonne réponse est « je ne peux rien dire ». La fiche range les stocks dans le besoin en fonds de roulement (l'argent immobilisé par le cycle d'exploitation : stocks et créances clients, moins dettes fournisseurs) et demande d'en surveiller le niveau.

## La même mécanique à 2,7 milliards

Tesla suit cette logique à une autre échelle. Je pars du bénéfice net, 1,14 milliard. J'y ajoute 1,25 milliard d'amortissements : c'est une charge qui diminue le résultat mais, comme le dit le corrigé du cours, « on ne décaisse pas l'amortissement ». Sans autre mouvement, l'activité aurait donc dégagé environ 2,4 milliards.

Or le flux de trésorerie d'exploitation publié n'est que de 0,24 milliard. Entre les deux, il y a la hausse des stocks : 2,7 milliards sortis de la caisse pour des voitures et des composants qui n'apparaissent pas en charge. Les autres postes, que j'obtiens par différence, rendent environ 0,55 milliard. Il reste à payer 2,77 milliards d'investissements, et l'on arrive à −2,53 milliards.

```figure
file: fig-3.svg
caption: Du bénéfice net au flux de trésorerie libre de Tesla, poste par poste.
scroll: Les barres s'empilent en escalier depuis le bénéfice, montent avec les amortissements, chutent avec les stocks puis avec les investissements.
steps:
- Tesla affiche un bénéfice net de 1,14 milliard de dollars.
- Les amortissements, 1,25 milliard, réduisent le bénéfice sans faire sortir d'argent. On les rajoute.
- La hausse des stocks retire 2,7 milliards. Les autres postes en rendent 0,55. Il ne reste que 0,24 milliard venu de l'exploitation.
- Les investissements coûtent 2,77 milliards. Le flux de trésorerie libre tombe à −2,53 milliards.
```

Le calcul donne une lecture simple. La hausse des stocks, 2,7 milliards, est plus grande que le trou de 2,53 milliards. Si Tesla avait livré autant qu'elle a produit, toutes choses égales par ailleurs, son flux libre aurait été à peu près nul au lieu d'être fortement négatif, malgré le milliard consacré à l'intelligence artificielle.

## Ce que le stock ne dit pas

Un stock n'est pas une perte. Dans l'exemple du cours, les 50 produits seront vendus le mois suivant et l'écart se refermera. Pour Tesla, l'ensemble du stock de voitures représente, selon son propre indicateur, 28 jours de ventes. Avec 26,9 milliards en caisse, le groupe peut attendre.

Mais la règle comptable repose sur une hypothèse : le stock vaut ce qu'il a coûté parce qu'on le vendra plus cher. Le compte de résultat ne dit pas si ces voitures partiront au prix prévu, ni pourquoi elles n'ont pas été livrées. Tesla évoque la montée en cadence de la Model 3 mise à jour à Fremont et des arrêts d'usine à Berlin. Si une partie de l'écart vient d'une demande plus faible, il faudra baisser les prix, et c'est alors le résultat des trimestres suivants qui portera la trace.

Je retiens la consigne du cours : le bénéfice et la caisse répondent à deux questions différentes, et c'est la variation des stocks qui fait le pont entre les deux. Ce trimestre, elle disait plus de choses que le bénéfice.

## Sources

- [Tesla, First Quarter 2024 Update (pièce 99.1 déposée à la SEC)](https://www.sec.gov/Archives/edgar/data/1318605/000095017024046895/tsla-ex99_1.htm)
- [Electrek, « Tesla (TSLA) releases Q1 2024 results », 23 avril 2024](https://electrek.co/2024/04/23/tesla-tsla-q1-2024-results/)
