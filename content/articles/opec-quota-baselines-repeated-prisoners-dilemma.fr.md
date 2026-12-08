---
title: "Quotas de l'OPEP+ : un dilemme du prisonnier que l'on rejoue chaque année"
summary: "L'OPEP+ a reporté à juin 2027 la fixation de ses niveaux de production. Le dilemme du prisonnier répété explique pourquoi un cartel tient, et pourquoi la dispute sur les quotas de référence le fragilise."
hook: "Un cartel pétrolier ne tient que si chaque pays gagne plus à respecter son quota année après année qu'à tricher une fois, et c'est ce calcul que le report des quotas de l'OPEP+ laisse ouvert."
category: "perspective"
date: "2026-11-29"
written: "2026-11"
readingMinutes: 5
course: "Modélisation d_interactions stratégiques au travers des jeux (1A)"
courseSlug: "modelisation-d-interactions-strategiques-au-travers-des-jeux-1a"
news:
  title: "42nd OPEC and non-OPEC Ministerial Meeting"
  source: "OPEP"
  url: "https://www.opec.org/pr-detail/2063628-29-november-2026.html"
  date: "2026-11-29"
---

Le 29 novembre 2026, les ministres de l'OPEP+ (l'OPEP et ses alliés, dont la Russie) devaient fixer les niveaux de production de 2027. Ils ne l'ont pas fait. Leur communiqué retient une évaluation de la capacité maximale de chaque pays comme référence pour les quotas, mais précise que certains pays demandent des discussions supplémentaires jusqu'à fin mars 2027, et renvoie la décision au 6 juin 2027. D'après la presse, l'Irak et le Kazakhstan jugent leur capacité sous-évaluée : l'Irak dit pouvoir produire 5,2 millions de barils par jour et refuse une évaluation inférieure à 5 millions. Reuters, cité par MLQ.ai, rapporte que Bagdad a évoqué un départ du groupe, quelques mois après celui des Émirats arabes unis.

## Un tour du jeu : chacun a intérêt à tricher

Un cartel réduit sa production pour soutenir les prix. Chaque membre fait alors face au même choix : respecter son quota, ou produire un peu plus en profitant du prix élevé que les autres maintiennent. Le cours de théorie des jeux modélise cette situation par le dilemme du prisonnier, avec une matrice de gains que je reprends telle quelle. Si les deux joueurs coopèrent, chacun gagne 2. Si un seul triche, il gagne 3 et l'autre 0. Si les deux trichent, chacun gagne 1.

Dans ce jeu, tricher est une stratégie strictement dominante : quoi que fasse l'autre, je gagne plus en trichant (3 au lieu de 2 s'il respecte, 1 au lieu de 0 s'il triche). Le seul équilibre de Nash, c'est-à-dire la seule situation où personne n'a intérêt à changer seul de choix, est donc (tricher, tricher). Chacun y gagne 1, alors que l'accord respecté rapportait 2 à chacun.

```figure
file: fig-1.svg
caption: Le dilemme du prisonnier du cours, lu comme un tour du jeu des quotas entre deux pays
scroll: Les flèches montrent chaque pays glisser vers la tricherie, jusqu'à la case où les deux y perdent
steps:
- Deux pays, A et B, choisissent chacun de respecter leur quota ou de tricher. Si les deux respectent, chacun gagne 2.
- Si l'autre respecte, tricher fait passer mon gain de 2 à 3. La tentation existe pour A comme pour B.
- Si l'autre triche, tricher aussi fait passer mon gain de 0 à 1. Tricher est donc préférable dans tous les cas.
- Le seul équilibre de Nash est la case où les deux trichent, avec un gain de 1 chacun au lieu de 2.
```

## Le même jeu, répété sans fin connue

Joué une seule fois, ce jeu condamne le cartel. Mais les pays producteurs se retrouvent tous les ans. Le cours parle alors de jeu répété, et il introduit un facteur d'actualisation δ, compris entre 0 et 1 : un gain obtenu au tour suivant ne vaut que δ fois le même gain obtenu aujourd'hui. Un joueur patient a un δ proche de 1.

Le cours étudie la stratégie dite « déclencheur » : je coopère tant que l'autre coopère, et s'il triche une seule fois, je triche pour toujours. Face à elle, tricher rapporte 1 de plus au tour de la tricherie, puis coûte 1 à chaque tour suivant. La somme actualisée de ces pertes vaut δ + δ² + δ³ + ... = δ / (1 − δ). Tricher n'est donc rentable que si 1 > δ / (1 − δ), soit δ < 1/2. Le TD démontre le résultat correspondant : pour tout δ supérieur à 1/2, la coopération soutenue par la stratégie déclencheur est un équilibre de Nash du jeu répété indéfiniment.

Le cours ajoute une condition qui compte ici. Si le jeu est répété un nombre fini et connu de fois, rien ne change : au dernier tour, tricher domine, donc à l'avant-dernier aussi, et ainsi de suite en remontant. La coopération a besoin d'un avenir sans fin annoncée.

```figure
file: fig-2.svg
caption: Gains par tour d'un pays qui triche au tour 4 face à la stratégie déclencheur
scroll: Une barre dépasse au tour de la tricherie, puis toutes les suivantes sont coupées de moitié
steps:
- Tant que tout le monde respecte l'accord, chaque pays gagne 2 à chaque tour.
- Au tour 4, le pays triche. Il gagne 3 au lieu de 2, soit 1 de plus, une seule fois.
- Les autres réagissent en trichant pour toujours. Le pays ne gagne plus que 1 par tour, soit 1 de moins à chaque tour suivant.
- La perte totale dépasse le gain immédiat dès que δ, le poids accordé au tour suivant, est supérieur à 1/2.
```

## Ce que la dispute sur les quotas change au calcul

Le seuil de 1/2 vient des nombres de la matrice. En refaisant le calcul avec un gain R quand on respecte l'accord, 3 quand on triche seul et 1 quand tout le monde triche, la coopération tient si δ ≥ (3 − R) / 2. Ce prolongement est de moi, pas du cours, mais il suit la même démonstration.

Or le quota de référence d'un pays fixe précisément son R : c'est la part de la production commune qu'il a le droit de vendre. Si un pays se voit attribuer une référence plus basse que ce qu'il pense pouvoir produire, son gain à respecter l'accord baisse. Avec R = 1,5 au lieu de 2, le seuil passe de 0,5 à 0,75 : il faut un pays bien plus patient pour que l'accord reste dans son intérêt. C'est ainsi que je lis la position irakienne. Le ministre du pétrole, cité par MLQ.ai, dit négocier pour relever le plafond de production, et l'Irak produisait en octobre 4,49 millions de barils par jour pour une cible d'environ 4,43.

La menace de départ joue sur l'autre condition. Un pays qui envisage de sortir donne une fin à son propre jeu répété, et le raisonnement en remontant depuis le dernier tour s'applique : la sanction future ne le retient plus.

```figure
file: fig-3.svg
caption: Patience minimale pour que l'accord tienne, selon ce que rapporte le respect du quota, δ = (3 − R) / 2
scroll: La droite du seuil se trace, puis un point orange montre le seuil qui monte quand le quota baisse
steps:
- Avec les gains du cours, respecter l'accord rapporte 2 par tour et la coopération tient dès que δ dépasse 0,5.
- Si ce gain change, le seuil suit une droite. Au-dessus, l'accord tient. En dessous, tricher paie.
- Un quota jugé trop bas réduit le gain du respect. À 1,5 au lieu de 2, il faut δ supérieur à 0,75.
```

## Ce que le modèle ne dit pas

Le cours suppose une observation parfaite : chacun voit ce que les autres ont joué. Ce n'est pas le cas ici. L'Arabie saoudite a déclaré 10,56 millions de barils par jour en octobre, quand les sources indépendantes retenues par le groupe l'estiment à 9,19. On ne peut pas déclencher une sanction sur une tricherie que l'on ne sait pas mesurer, et c'est l'intérêt d'un audit des capacités.

Le modèle a deux joueurs identiques, l'OPEP+ en compte une vingtaine, de tailles très différentes. La sanction a aussi un coût pour celui qui l'applique : dans la matrice, il passe lui aussi de 2 à 1. Enfin, la tentation n'est pas le problème du moment. La plupart des membres produisent sous leur cible à cause de la guerre dans le Golfe. Le dilemme redeviendra concret quand les volumes reviendront, avec un excédent mondial que le cabinet Rystad chiffre à 5 millions de barils par jour pour 2027.

Je retiens que le report au 6 juin n'est pas un simple délai de calendrier. Les quotas de référence sont les gains du jeu, et tant qu'ils ne sont pas acceptés par tous, on ne sait pas si l'accord est un équilibre.

## Sources

- [OPEP, communiqué de la 42e réunion ministérielle OPEP et non-OPEP, 29 novembre 2026](https://www.opec.org/pr-detail/2063628-29-november-2026.html)
- [MLQ.ai, « OPEC+ puts off 2027 quota baselines until June as capacity row drags on », 29 novembre 2026](https://mlq.ai/news/opec-puts-off-2027-quota-baselines-until-june-as-capacity-row-drags-on/)
- [The Boston Report, « OPEC+ Delays Baselines, Oil Falls 20% », 30 novembre 2026](https://thebostonreport.com/2026/11/30/opec-fails-to-settle-production-baselines-until-june-as-oil-heads-for-a-20-november-drop)
