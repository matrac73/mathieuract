---
title: "Épilepsie : un médicament qui relève le seuil des neurones"
summary: "La FDA examine l'azetukalner, qui ouvre des canaux potassium du neurone : la notion de bifurcation explique pourquoi un petit courant sortant peut faire taire une cellule peu excitée et changer à peine une cellule très sollicitée."
hook: "Le médicament contre l'épilepsie que les États-Unis examinent relève le seuil à partir duquel un neurone se déclenche : en théorie, il calme surtout les cellules faiblement excitées, sans éteindre les autres."
category: "perspective"
date: "2026-12-01"
written: "2026-12"
readingMinutes: 5
course: "Systèmes dynamiques en neuroscience (2A)"
courseSlug: "systemes-dynamiques-en-neuroscience-2a"
news:
  title: "Xenon Announces FDA Acceptance of New Drug Application for Azetukalner as a Treatment for Focal Seizures"
  source: "Xenon Pharmaceuticals, communiqué repris par Finviz"
  url: "https://finviz.com/news/428771/xenon-announces-fda-acceptance-of-new-drug-application-for-azetukalner-as-a-treatment-for-focal-seizures"
  date: "2026-12-01"
---

Le 1er décembre, le laboratoire Xenon a annoncé que la FDA, l'agence américaine du médicament, acceptait d'examiner son dossier sur l'azetukalner. Ce comprimé vise les crises focales, celles qui démarrent dans une région précise du cerveau. Ce n'est pas encore une autorisation : la décision est attendue pour le 17 septembre 2027. Le médicament ouvre un peu plus certains canaux des neurones, nommés Kv7, qui laissent sortir du potassium. Pourquoi une fuite aussi modeste peut-elle calmer une cellule ?

## Un neurone a un point de bascule

Un neurone reçoit du courant de ses voisins. S'il en reçoit assez, il émet des potentiels d'action, de brèves impulsions électriques. Leur nombre par seconde s'appelle le taux de décharge. Un exercice du cours montre une mesure de ce taux : il est nul sous 30 pA (un picoampère, pA, est un millionième de millionième d'ampère), puis il augmente progressivement avec le courant.

Le corrigé l'explique par une bifurcation, c'est-à-dire un changement de nature du comportement quand un paramètre franchit une valeur critique. Sous 30 pA, le neurone possède un état de repos stable, qui le retient. Au-dessus, cet état n'existe plus : le potentiel électrique de la cellule, noté V, monte, produit une impulsion, revient et recommence. Juste après le seuil, V ralentit encore à l'endroit où se trouvait le repos. Le cours parle d'un attracteur fantôme. C'est lui qui rend les premières décharges lentes.

```figure
file: fig-1.svg
caption: Vitesse de variation du potentiel V, pour trois courants reçus (modèle simplifié)
scroll: Une courbe en creux coupe la ligne du zéro en deux points, puis elle remonte quand le courant augmente, jusqu'à ne plus la toucher.
steps:
- La courbe donne la vitesse de V. Avec 20 pA, elle coupe zéro à gauche, et les flèches ramènent V vers ce point. C'est le repos.
- Elle coupe zéro une seconde fois, à droite. Au-delà de ce point de bascule, V s'échappe et une impulsion part.
- À 30 pA, la courbe est remontée. Le repos et le point de bascule se rejoignent. C'est la bifurcation.
- À 35 pA, la courbe ne touche plus zéro. V monte toujours, lentement dans le creux, et les impulsions se répètent.
```

## Ouvrir un canal, c'est faire redescendre la courbe

Le potassium qui sort emporte des charges positives. Ce courant sortant se retranche du courant reçu. Dans le schéma précédent, la courbe redescend, et un état de repos peut réapparaître. Il faut alors plus de courant d'entrée pour déclencher la cellule.

Prenons un exemple chiffré. Près de cette bifurcation, le taux de décharge suit une racine carrée de l'écart au seuil. Je choisis 4 × √(I − 30) impulsions par seconde, où I est le courant en pA. Seul le seuil de 30 vient du cours. Je suppose ensuite que le médicament déplace ce seuil à 40 pA, valeur prise pour l'illustration et non mesurée.

- Avec 34 pA, le neurone passe de 8 impulsions par seconde à 0.
- Avec 55 pA, il passe de 20 à 15,5, soit 23 % de moins.
- Avec 130 pA, il passe de 40 à 38, soit 5 % de moins.

```figure
file: fig-2.svg
caption: Effet d'un seuil relevé de 30 à 40 pA sur le taux de décharge (exemple calculé)
scroll: Une seconde courbe se dessine à droite de la première, puis des traits orange mesurent l'écart entre les deux, grand près du seuil et petit loin de lui.
steps:
- Sans médicament, le neurone est muet sous 30 pA. Ensuite, son taux de décharge grimpe vite, puis de moins en moins vite.
- Avec des canaux Kv7 plus ouverts, la même courbe commence plus loin, ici à 40 pA.
- Une cellule qui reçoit 34 pA était active. Elle se trouve maintenant sous le seuil et se tait complètement.
- Plus l'entrée est forte, moins l'effet se voit, avec 23 % de baisse à 55 pA et 5 % à 130 pA.
```

Le même déplacement a donc des effets très différents selon la distance au seuil. Des modèles plus détaillés vont dans le même sens. Dans une étude de Al-Darabsah et Campbell, ajouter à un neurone simulé un courant potassium de cette famille, appelé courant M, fait passer le début des décharges soutenues d'environ 0,16 à environ 1,0, dans les unités du modèle.

## Ce que disent les patients

Un modèle de neurone ne prouve pas qu'un médicament marche. C'est le rôle de l'essai clinique. L'essai de phase 3 a suivi 374 adultes pendant 12 semaines, en ajoutant l'azetukalner ou un placebo à leur traitement habituel. Ils avaient déjà essayé puis arrêté cinq antiépileptiques, en valeur médiane (la moitié en avait arrêté au moins autant).

La baisse médiane des crises mensuelles est de 53,2 % à la dose de 25 mg, contre 10,4 % avec le placebo. Mais à cette dose, 14,5 % des patients ont arrêté à cause d'effets indésirables, dont le plus fréquent est le vertige.

```figure
file: fig-3.svg
caption: Résultats de l'essai de phase 3, par dose quotidienne
scroll: Les barres claires de la baisse des crises montent avec la dose, puis des barres orange plus petites montrent que les arrêts de traitement montent aussi.
steps:
- Avec le placebo, les crises mensuelles baissent déjà de 10,4 % en médiane. C'est le point de comparaison.
- La baisse atteint 34,5 % avec 15 mg et 53,2 % avec 25 mg. L'effet augmente avec la dose.
- Les arrêts pour effets indésirables augmentent aussi, de 3,2 % avec le placebo à 14,5 % avec 25 mg.
```

La notion de seuil suggère une lecture de ce compromis. Le médicament ne reconnaît pas les neurones responsables des crises : il peut agir sur toute cellule qui porte ces canaux. Relever davantage le seuil calme plus de cellules, y compris saines. C'est une interprétation plausible, pas un résultat de l'essai.

## Ce que la notion ne dit pas

Une crise n'est pas l'affaire d'un neurone isolé, mais d'un grand nombre de cellules qui s'entraînent. Le même examen étudie d'ailleurs deux populations de neurones reliées entre elles : quand l'excitation interne dépasse une valeur critique, l'équilibre devient instable, avec un rythme d'environ 25 Hz. Le seuil d'une seule cellule ne permet pas de prédire ce comportement collectif.

Mon calcul suppose aussi que la courbe se déplace sans se déformer. Or l'étude citée montre qu'un courant M assez fort change le type de bifurcation : les décharges commencent alors d'un coup, à une fréquence déjà nettement au-dessus de zéro, au lieu de partir de zéro.

Je retiens une idée simple : près d'un seuil, une petite poussée suffit à changer le comportement d'un système ; loin de lui, elle se remarque à peine.

## Sources

- [Xenon Pharmaceuticals, communiqué du 1er décembre 2026, repris par Finviz](https://finviz.com/news/428771/xenon-announces-fda-acceptance-of-new-drug-application-for-azetukalner-as-a-treatment-for-focal-seizures)
- [NeurologyLive, « FDA Accepts Azetukalner NDA for Focal Seizures, Sets 2027 Date », 1er décembre 2026](https://www.neurologylive.com/view/fda-accepts-azetukalner-nda-for-focal-seizures-sets-2027-date)
- [JAMA Neurology, essai de phase 3 X-TOLE2](https://jamanetwork.com/journals/jamaneurology/fullarticle/2856389)
- [Al-Darabsah et Campbell, « M-current Induced Bogdanov-Takens Bifurcation and Switching of Neuron Excitability Class »](https://ar5iv.labs.arxiv.org/html/2008.01845)
- [Wikipédia (en anglais), « M current »](https://en.wikipedia.org/wiki/M_current)
