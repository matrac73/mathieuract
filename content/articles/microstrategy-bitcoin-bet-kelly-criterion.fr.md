---
title: "MicroStrategy et ses bitcoins : combien miser sur un bon pari"
summary: "L'éditeur de logiciels MicroStrategy déprécie ses bitcoins de 917,8 millions de dollars et change de directeur général. Le critère de Kelly explique pourquoi la taille d'un pari compte autant que le pari lui-même."
hook: "Même un pari gagnant en moyenne appauvrit celui qui mise trop gros : l'éditeur de logiciels MicroStrategy, qui a acheté pour 4 milliards de dollars de bitcoins en partie à crédit, en donne la mesure."
category: "perspective"
date: "2022-08-02"
written: "2022-08"
readingMinutes: 5
course: "Séries temporelles et modèles à agents (1A)"
courseSlug: "series-temporelles-et-modeles-a-agents-1a"
news:
  title: "MicroStrategy Announces Second Quarter 2022 Financial Results and Separation of Chairman and CEO Roles"
  source: "MicroStrategy"
  url: "https://www.sec.gov/Archives/edgar/data/1050446/000156459022027479/mstr-ex991_8.htm"
  date: "2022-08-02"
---

Le 2 août 2022, MicroStrategy publie ses comptes du deuxième trimestre. Cet éditeur américain de logiciels d'analyse de données vend pour 122,1 millions de dollars sur le trimestre et annonce une perte nette de 1,062 milliard. La cause est une dépréciation de 917,8 millions sur ses bitcoins : l'entreprise en détient environ 129 699, payés 3,977 milliards, soit 30 664 dollars pièce en moyenne, alors que le cours était de 18 895 dollars au 30 juin. Le même communiqué annonce que Michael Saylor, à l'origine de ces achats, cède la direction générale à Phong Le à partir du 8 août et devient président exécutif, chargé notamment de la stratégie bitcoin.

Je ne sais pas si le bitcoin est un bon placement, et cet article ne tranche pas. La question que je trouve intéressante est autre : en supposant que le pari soit bon, quelle part de ses moyens faut-il y mettre ? Le cours de séries temporelles que j'ai suivi à CentraleSupélec y répond dès son premier chapitre, avec le critère de Kelly.

## Un jeu gagnant en moyenne, et pourtant

Le cours part d'un jeu très simple. À chaque tour, une pièce est lancée : face, le capital misé est multiplié par 2 ; pile, il est divisé par 2. En moyenne, ce jeu rapporte. Avec 100 euros, on obtient 200 ou 50, soit 125 en moyenne, un gain de 25 % par tour.

Pourtant, celui qui mise tout à chaque tour ne s'enrichit pas. Un gain suivi d'une perte le ramène à son point de départ : 100, puis 200, puis 100. Les gains et les pertes ne s'ajoutent pas, ils se multiplient, et une baisse de 50 % efface une hausse de 100 %. Le cours en tire une règle : quand les paris sont multiplicatifs, ce qui compte à long terme n'est pas le gain moyen, mais la moyenne du logarithme du gain, c'est-à-dire le taux de croissance d'un joueur ordinaire sur un grand nombre de tours.

```figure
file: fig-1.svg
caption: Le même jeu, un gain puis une perte, avec trois tailles de mise
scroll: Trois lignes partent de 100 ; elles montent d'autant plus haut que la mise est grosse, puis retombent d'autant plus bas.
steps:
- Mise entière. Le capital double, puis il est divisé par deux. Retour à 100 : le joueur n'a rien gagné, alors que le jeu rapporte 25 % par tour en moyenne.
- Mise de moitié. La moitié gardée de côté amortit la perte : 100 devient 150, puis 112,5. Le joueur prudent finit devant.
- Mise de 150 %, en empruntant la moitié de son capital. Le gain est plus fort, 250, mais la perte qui suit laisse 62,5. La plus grosse mise finit dernière.
```

## La fraction de Kelly

Si l'on ne mise qu'une fraction k de son capital à chaque tour, le capital est multiplié par (1 − k + 2k) quand on gagne et par (1 − k + k/2) quand on perd. Le taux de croissance moyen par tour vaut ½ ln(1 + k) + ½ ln(1 − k/2). Le cours montre que cette expression a un maximum unique, la fraction de Kelly, notée k*. Ici, k* = 1/2 : en misant la moitié, le capital est multiplié par 1,125 tous les deux tours, soit environ +6,1 % par tour. Après vingt tours, 100 euros en valent typiquement 325.

Le cours ajoute une remarque qui est le cœur du sujet : miser plus que k* réduit la croissance et peut mener à la ruine, même dans un jeu favorable. À k = 1, la croissance est nulle. Au-delà, il faut emprunter. À k = 1,5, le capital est multiplié par 0,625 tous les deux tours : après vingt tours, il reste moins d'un euro sur 100. À k = 2, une seule perte suffit à tout effacer.

```figure
file: fig-2.svg
caption: Croissance du capital par tour selon la part misée, dans le jeu « doublé ou divisé par deux »
scroll: La courbe monte jusqu'à la mise de moitié, revient à zéro pour la mise entière, puis plonge quand on emprunte.
steps:
- Entre une mise nulle et une mise entière, la croissance par tour dessine une bosse. Aux deux extrémités, le capital ne progresse pas.
- Le sommet est la fraction de Kelly. En misant la moitié, le capital gagne environ 6,1 % par tour.
- Au-delà de 100 %, on mise de l'argent emprunté, et la croissance devient négative. À 150 %, le capital perd environ 21 % par tour.
- À 200 %, une seule perte emporte tout le capital. Le jeu n'a pas changé, il est toujours gagnant en moyenne.
```

## Ce que cela dit de MicroStrategy

Le critère de Kelly dit que la taille de la mise est une décision aussi importante que le choix du pari. Regardons donc la taille.

Les bitcoins ont coûté 3,977 milliards de dollars à une entreprise dont l'activité de logiciels vend pour 122,1 millions par trimestre : au rythme actuel, cela représente environ huit ans de ventes. Une partie des achats a été faite à crédit. Le communiqué cite trois emprunts dont le produit a servi à acheter des bitcoins, pour 1,026 milliard, 487,2 millions et 190,5 millions, soit environ 1,7 milliard. Au 30 juin, la dette à long terme atteint 2,375 milliards, et les bitcoins valent 2,451 milliards au cours du marché.

```figure
file: fig-3.svg
caption: Les comptes de MicroStrategy au 30 juin 2022, en milliards de dollars
scroll: Quatre barres apparaissent l'une après l'autre : les ventes, le prix payé, la valeur des bitcoins, la dette.
steps:
- L'activité d'origine, le logiciel, vend pour 0,12 milliard de dollars par trimestre.
- L'entreprise a payé 3,98 milliards pour ses bitcoins, environ huit ans de ventes.
- Au cours du 30 juin, ces bitcoins valent 2,45 milliards, soit 38 % de moins que leur prix d'achat.
- La dette à long terme est de 2,37 milliards. La valeur des bitcoins est presque redescendue à ce niveau.
```

En langage de Kelly, l'entreprise est dans la partie droite de la courbe, celle où la mise dépasse ce que l'on possède. Dans cette zone, le résultat ne dépend plus seulement de la valeur finale du pari, mais du chemin parcouru : une baisse de 38 % sur une position financée par la dette pèse beaucoup plus qu'une baisse de 38 % sur une épargne que l'on peut laisser dormir. La direction dit ne pas avoir vendu un seul bitcoin et vouloir les conserver à long terme. Le critère rappelle que, pour profiter du long terme, il faut d'abord pouvoir traverser les pertes intermédiaires.

## Ce que la notion ne dit pas

Le critère de Kelly ne dit pas que le pari est mauvais. Il ne donne pas non plus la bonne fraction pour le bitcoin : il faudrait connaître les probabilités et l'ampleur des hausses et des baisses, ce qu'une pièce de monnaie fournit et qu'un marché ne fournit pas. Le reste du cours montre d'ailleurs que les rendements financiers ont des extrêmes plus fréquents que ceux d'une loi normale, ce qui plaide pour des mises plus petites que le calcul naïf.

La comparaison a aussi ses limites. Une dette d'entreprise n'est pas une mise de casino : l'essentiel de celle de MicroStrategy est remboursable dans plusieurs années, et la société n'est pas forcée de vendre parce que le cours baisse aujourd'hui. Ce que je retiens est plus simple : entre un bon pari et un bon résultat, il y a la taille de la mise.

## Sources

- [MicroStrategy, résultats du deuxième trimestre 2022 et séparation des fonctions de président et de directeur général (communiqué déposé à la SEC)](https://www.sec.gov/Archives/edgar/data/1050446/000156459022027479/mstr-ex991_8.htm)
- [Decrypt, « MicroStrategy Reports $917M Bitcoin Impairment Charge as Saylor Steps Aside », 2 août 2022](https://decrypt.co/106573/microstrategy-reports-917m-bitcoin-impairment-as-saylor-steps-aside)
- Cours « Séries temporelles et modèles à agents », CentraleSupélec : chapitre 1, section « Long-run growth: the Kelly criterion »
