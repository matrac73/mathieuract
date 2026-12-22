---
title: "Facebook fait piéger les IA par des humains : l'idée du boosting, et son point faible"
summary: "Dynabench collecte les phrases qui trompent les modèles de langue pour entraîner les suivants. Le boosting explique pourquoi cela marche, et pourquoi chaque piège doit être relu."
hook: "Faire piéger une IA par des humains aide à l'améliorer, à condition de relire chaque piège : dans un essai précédent, près de la moitié des erreurs apparentes de la machine n'ont pas été confirmées."
category: "perspective"
date: "2020-09-24"
written: "2020-09"
readingMinutes: 5
course: "Machine Learning (2A)"
courseSlug: "machine-learning-2a"
news:
  title: "Dynabench: Rethinking AI Benchmarking"
  source: "Facebook AI"
  url: "https://ai.meta.com/blog/dynabench-rethinking-ai-benchmarking/"
  date: "2020-09-24"
---

Le 24 septembre 2020, Facebook ouvre Dynabench, une plateforme où chacun peut écrire des phrases pour tromper une intelligence artificielle. Les phrases qui réussissent forment un nouveau jeu de test, qui sert aussi à entraîner de meilleurs modèles, puis on recommence contre ces derniers. Facebook part d'un constat : les tests fixes s'usent trop vite. Il a fallu environ 18 ans pour atteindre le niveau humain sur MNIST, un test de lecture de chiffres manuscrits, et environ un an pour le dépasser sur GLUE, un test de compréhension de l'anglais.

## Apprendre de ses erreurs, version cours

Mon cours de machine learning de deuxième année décrit une méthode qui repose sur la même intuition : le boosting. On entraîne à la suite plusieurs modèles faibles, c'est-à-dire simples et souvent médiocres. Au départ, tous les exemples ont le même poids. Après chaque modèle, on augmente le poids des exemples mal classés et on diminue celui des autres, pour que le modèle suivant s'occupe d'abord de ce qui a été raté. À la fin, tous les modèles votent, et les meilleurs comptent davantage.

Prenons dix exemples de poids 0,10, et un premier modèle qui en rate trois. Avec AdaBoost, la version du boosting étudiée en cours, les trois ratés passent à 0,17 et les sept réussis à 0,07. Les ratés pèsent alors, ensemble, exactement la moitié du total.

```figure
file: fig-1.svg
caption: Un tour d'AdaBoost sur dix exemples, dont trois sont ratés par le premier modèle
scroll: Dix barres égales se déforment : les trois exemples ratés grandissent, les sept autres rapetissent
steps:
- Au départ, les dix exemples ont le même poids, 0,10 chacun.
- Le premier modèle se trompe sur les exemples 3, 6 et 9.
- On recalcule les poids. Chaque exemple raté monte à 0,17, chaque exemple réussi descend à 0,07.
- Les trois ratés pèsent maintenant autant que les sept réussis. Le modèle suivant ne peut plus les négliger.
```

Dynabench procède de façon voisine à l'échelle d'une communauté de recherche. Il ne change pas le poids d'exemples existants : il en fait écrire de nouveaux, là où le modèle du moment échoue. Il ne fait pas non plus voter les modèles successifs, il remplace l'ancien par le nouveau. Mais le principe est commun : concentrer l'effort sur les erreurs du modèle précédent.

## Le point faible : l'exemple mal étiqueté

Un exercice du cours demande quelle méthode préférer quand beaucoup d'exemples portent une mauvaise réponse. Il oppose AdaBoost aux forêts aléatoires, qui font voter des arbres de décision construits indépendamment. La correction donne l'avantage aux forêts.

La raison se voit en suivant un seul exemple. Supposons un avis de restaurant enthousiaste, étiqueté « négatif » par erreur. Un bon modèle répondra « positif », et sera compté faux. Le boosting augmentera donc le poids de l'exemple, tour après tour. Si chaque modèle se trompe sur 30 % du poids total, un exemple toujours raté voit son poids multiplié par 1 / (2 × 0,3) ≈ 1,67 à chaque tour. Parti de 1 % du total, il en occupe près de 13 % après cinq tours.

```figure
file: fig-2.svg
caption: Poids d'un exemple parmi cent, si chaque modèle se trompe sur 30 % du poids total
scroll: La courbe de l'exemple mal étiqueté s'élève tour après tour, pendant que celle d'un exemple bien classé s'écrase vers zéro
steps:
- Cent exemples de même poids. L'un d'eux porte une mauvaise étiquette et pèse 1 % du total.
- Les bons modèles contredisent cette étiquette, donc l'exemple est compté comme raté. Après deux tours, il pèse 2,8 %.
- Après cinq tours, il pèse 12,9 %. La méthode consacre une bonne part de son effort à apprendre une erreur.
- Un exemple toujours bien classé fait le chemin inverse et tombe à 0,2 %.
```

Un système qui cherche les erreurs du modèle ramasse donc aussi celles des humains, car vues de loin elles se ressemblent : dans les deux cas, la machine et l'étiquette sont en désaccord.

## Ce que montre l'essai précédent

Facebook a déjà testé le procédé avec Adversarial NLI, un jeu de données dont l'article est paru sur arXiv en octobre 2019. Des personnes y écrivent une phrase à propos d'un court texte, et le modèle doit dire si elle est vraie, fausse, ou si l'on ne peut pas trancher. Quand le modèle contredit l'auteur, d'autres personnes relisent l'exemple.

Au premier tour, le modèle contredit l'auteur dans 29,7 % des cas, mais les relecteurs ne confirment son erreur que dans 18,3 %. Au deuxième tour, face à un modèle plus fort, on passe de 16,6 % à 8,1 % : la moitié des pièges apparents ne sont pas confirmés.

```figure
file: fig-3.svg
caption: Adversarial NLI, erreurs apparentes et erreurs confirmées du modèle à chaque tour
scroll: Les barres des erreurs apparentes se remplissent en gris pour la part confirmée, puis en orange pour la part non confirmée
steps:
- Au tour 1, sur 100 exemples écrits, le modèle contredit l'auteur dans 29,7 cas.
- Après relecture par d'autres personnes, 18,3 de ces erreurs sont confirmées.
- Aux tours 2 et 3, les modèles sont plus solides. Les erreurs apparentes baissent, les erreurs confirmées aussi.
- La part non confirmée passe de 38 % à 51 % des erreurs apparentes. Sans relecture, elle entrerait dans le test comme autant de pièges réussis.
```

Cela se comprend : quand le modèle progresse, ses vraies erreurs se raréfient, alors que rien n'oblige celles des auteurs à diminuer au même rythme. Plus la machine est bonne, plus la relecture compte. Dynabench la prévoit : d'autres annotateurs valident les exemples, et ceux dont ils contestent l'étiquette sont écartés.

Le procédé a bien un effet. Entraîné sur des jeux classiques, le modèle BERT obtient 0 % au test du premier tour, ce qui est voulu, puisque ce test ne contient que des exemples qui l'ont trompé. Réentraîné avec les exemples des trois tours, il monte à 57,2 %. Sur SNLI, un test classique de la même tâche, il ne perd presque rien : 90,9 % contre 91,3 %.

## Ce qu'il faut retenir

Ce 0 % à côté de ce 91,3 % rappelle comment lire les futurs scores de Dynabench. Dans l'exemple des dix points, le premier modèle a raison sept fois sur dix, mais seulement une fois sur deux si l'on compte avec les nouveaux poids. Il n'a pas changé, c'est l'examen qui a été durci contre lui. Un score sur des pièges mesure la résistance aux pièges, pas la qualité au quotidien.

Le boosting ne dit pas tout pour autant. Ses exemples sont donnés d'avance, alors que ceux de Dynabench dépendent de l'imagination des participants, pour l'instant en anglais seulement. Facebook affirme que le procédé ne peut pas saturer. La notion du cours m'incite à ajouter une condition : il faut que la relecture suive.

## Sources

- [Dynabench: Rethinking AI Benchmarking, Facebook AI (24 septembre 2020)](https://ai.meta.com/blog/dynabench-rethinking-ai-benchmarking/)
- [Facebook's Dynabench aims to make AI models more robust through distributed human workers, VentureBeat (24 septembre 2020)](https://venturebeat.com/ai/facebooks-dynabench-aims-to-make-ai-models-more-robust-through-distributed-human-workers)
- [Facebook's new benchmarking system asks humans to interrogate AIs, Engadget (24 septembre 2020)](https://www.engadget.com/facebook-dynabench-ai-dynamic-benchmarking-160040897.html)
- [Facebook's Dynabench tool fools neural networks to advance AI research, SiliconANGLE (24 septembre 2020)](https://siliconangle.com/2020/09/24/facebooks-dynabench-tool-fools-neural-networks-advance-ai-research/)
- [Adversarial NLI: A New Benchmark for Natural Language Understanding, résumé sur arXiv](https://arxiv.org/abs/1910.14599)
- [Adversarial NLI, texte intégral](https://ar5iv.labs.arxiv.org/html/1910.14599)
