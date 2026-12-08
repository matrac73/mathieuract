---
title: "Un reranker gagne 21 points au test et en perd 12 dans un RAG complet"
summary: "Une étude du 30 novembre 2026 mesure deux rerankers sur un test public puis dans un RAG complet : le cross-encoder y fait moins bien que l'ordre initial. Le mécanisme, le coût par paire et ce qu'il faut mesurer."
hook: "Faire relire par un second modèle les passages qu'une IA a retrouvés améliore souvent leur tri, mais une étude montre que cela peut aussi le dégrader : il faut le vérifier sur ses propres documents."
category: "perspective"
date: "2026-11-30"
written: "2026-11"
readingMinutes: 6
course: "RAG en production"
courseSlug: "rag-en-production"
news:
  title: "Conflict-Aware Retrieval-Augmented Generation: Knowledge Conflict Detection, Reranking, and Adaptive Context Selection"
  source: "arXiv"
  url: "https://arxiv.org/abs/2611.41367"
  date: "2026-11-30"
---

## Ce qui s'est passé

Le 30 novembre 2026, Alaa Zahweh, Hadi Hasan et Ali Chehab ont déposé sur arXiv la description d'un système de RAG (retrieval-augmented generation, génération augmentée par la recherche) : avant de répondre, le modèle reçoit des passages retrouvés dans une base de documents PDF. Ils y ajoutent, entre autres, deux rerankers, c'est-à-dire deux modèles chargés de reclasser les passages retrouvés avant de les donner au modèle qui rédige.

Ils les mesurent deux fois. Sur un test public de classement, TREC-DL, les deux rerankers gagnent environ 21 points. Dans leur propre système, l'un des deux fait moins bien que l'absence de reranker. Le reranking est une notion que j'étudie en ce moment, et cet écart est exactement ce que la leçon RAG du guide FDE 101 (dépôt GitHub d'ajaypv, 2026) demande de surveiller.

## Deux façons de lire, deux coûts

Le guide oppose deux lectures. Un modèle d'embedding lit la question et le document séparément : chaque passage est transformé en vecteur une fois pour toutes, à l'ingestion, et au moment de la question il ne reste qu'à encoder la question et à comparer des vecteurs. C'est le bi-encodeur (bi-encoder). Un reranker à encodeur croisé (cross-encoder) lit la question et le candidat ensemble :

question + passage candidat → score de pertinence

Il peut ainsi regarder comment les mots de l'un répondent aux mots de l'autre, ce qu'un vecteur unique par passage a écrasé. Le prix est qu'aucun calcul ne peut être fait d'avance : il faut une passe du modèle par paire (question, passage), donc N passes pour N candidats.

L'étude permet de chiffrer ce prix. Son cross-encoder, bge-reranker-base, tourne sur le processeur d'un ordinateur portable, sans carte graphique. Reclasser 100 passages prend 14,5 s en médiane, soit 14,5 / 100 = 0,145 s par paire. La collection du test contient 8,8 millions de passages. La relire en entier pour une seule question demanderait 8,8 M × 0,145 s ≈ 1,28 million de secondes, soit environ 15 jours. Le guide le dit ainsi : « A cross-encoder cannot economically search the entire corpus one passage at a time. » D'où le montage en deux étages : une recherche rapide sélectionne quelques dizaines de candidats, le reranker ne relit que ceux-là.

```figure
file: fig-1.svg
caption: Le reranker lit chaque paire question-passage, il ne peut donc relire qu'une courte liste
scroll: La collection apparaît à gauche, puis la liste de candidats, puis le reranker et son coût, enfin le coût d'une relecture de toute la collection.
steps:
- La collection du test TREC-DL contient 8,8 millions de passages. Aucun modèle ne peut les lire un par un à chaque question.
- Un premier étage rapide, ici BM25, en garde 100. Il compare des mots ou des vecteurs calculés d'avance.
- Le reranker lit la question avec chacun des 100 candidats. À 0,145 s la paire sur un portable, cela fait 14,5 s, et il n'en reste que les meilleurs.
- Appliqué à toute la collection, le même reranker mettrait 8,8 M × 0,145 s, soit environ 15 jours pour une seule question.
```

Ce montage a une limite que le guide répète : le reranker ne peut pas faire remonter un passage que le premier étage n'a pas retenu. Si le bon passage est 83e et que l'on transmet 40 candidats, il ne le verra jamais.

## Ce que le test mesure, et ce qu'il ne mesure pas

Sur TREC-DL (97 questions), le premier étage est BM25, une recherche par mots. La mesure est le nDCG@10, une note sur 100 qui récompense les passages pertinents placés haut dans les dix premiers. BM25 seul obtient 49,1. Avec 100 candidats reclassés, le cross-encoder atteint 70,6 et le second reranker aussi. Ce second reranker est un LLM, gpt-4o-mini, à qui l'on donne la liste entière et qui renvoie un ordre (reranking par liste, list-wise). Le MRR (mean reciprocal rank) raconte la même chose : le guide le définit comme la moyenne de 1 / rang du premier résultat pertinent, et il passe de 67,5 à 85,2 sur 100.

La taille de la liste compte. Avec 20 candidats au lieu de 100, le cross-encoder s'arrête à 62,3, mais il répond en 3,7 s au lieu de 14,5 s. C'est l'arbitrage décrit par le guide : une liste trop courte coûte du rappel, une liste trop longue coûte de la latence.

Vient ensuite le système complet : 200 PDF synthétiques découpés en 860 morceaux de texte (chunks) de 1 000 caractères au plus, une recherche vectorielle qui en retient 20, puis les 5 premiers donnés au modèle, sur 500 questions. Sans reranker, le passage qui contient la réponse figure dans ces 5 pour 89,0 % des questions. Après le cross-encoder, 76,8 %. Après le reranker par liste, 96,0 %. Le cross-encoder perd donc 12,2 points là où il en gagnait 21 au test, et l'exactitude des réponses suit. Sur la base où les trois ordres sont comparés, celle qui contient des versions contradictoires des documents, elle vaut 62,8 % sans reranker, 54,0 % avec le cross-encoder, 65,6 % avec le reranker par liste.

```figure
file: fig-2.svg
caption: Le même cross-encoder gagne sur le test public et perd sur les documents découpés
scroll: Les barres du test public montent à gauche, puis celles du système complet à droite, où la barre du cross-encoder passe sous l'ordre initial.
steps:
- Sur le test TREC-DL, la recherche par mots BM25 obtient 49,1 sur 100 au nDCG@10.
- Les deux rerankers, appliqués à 100 candidats, montent tous deux à 70,6. Le gain est d'environ 21 points.
- Dans le système complet, la recherche vectorielle seule place le bon passage dans les 5 premiers pour 89,0 % des questions.
- Le cross-encoder fait descendre ce taux à 76,8 %, alors que le reranker par liste le monte à 96,0 %.
```

Les auteurs ne donnent pas de cause certaine. Les morceaux à cheval sur deux sujets y contribuent, mais l'écart subsiste quand le morceau porte à 80 % au moins sur le sujet de la question (82,0 % contre 99,2 %). Ils notent aussi que le test part de BM25 alors que leur système part d'une recherche vectorielle déjà forte : il reste moins à corriger, et plus à abîmer. Le reranker par liste n'est pas gratuit non plus : 0,37 dollar pour 1 000 questions, et à 100 candidats 3,1 % de ses appels renvoient une liste inutilisable.

## La question à se poser

*Pourquoi un reranker après la recherche vectorielle ?*

Parce que la recherche vectorielle compare des vecteurs calculés séparément pour la question et pour le passage, ce qui est rapide mais grossier, alors qu'un cross-encoder lit les deux textes ensemble et juge mieux la pertinence. Il coûte une passe de modèle par paire, environ 0,145 s sur un processeur de portable dans l'étude, soit 15 jours pour 8,8 millions de passages : on ne peut donc l'appliquer qu'à une courte liste, de 20 à 100 candidats. Sur TREC-DL, ce second regard fait passer le nDCG@10 de 49,1 à 70,6. Il ne répare pas le rappel : un passage absent des candidats reste absent. Et son gain n'est pas acquis : dans la même étude, sur des documents découpés et après une recherche vectorielle, il fait tomber de 89,0 % à 76,8 % la part des questions dont le bon passage atteint le contexte. Je l'ajoute donc seul, sur un jeu de questions étiquetées, et je ne le garde que si le rappel dans le contexte final et l'exactitude des réponses montent dans le budget de latence.

## Sources

- [Zahweh, Hasan et Chehab, « Conflict-Aware Retrieval-Augmented Generation », arXiv:2611.41367 (30 novembre 2026)](https://arxiv.org/abs/2611.41367)
- [Texte intégral de l'article (version HTML)](https://arxiv.org/html/2611.41367v1)
- [FDE 101, leçon RAG (ajaypv, 2026)](https://github.com/ajaypv/fde101)
