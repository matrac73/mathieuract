---
title: "Sans la bonne source, un RAG perd 15 points : lui faire dire « je ne sais pas »"
summary: "Une étude du 8 décembre 2026 mesure ce que coûte un RAG qui lit sans la bonne source, puis un contrôle par citation mot pour mot qui accepte 74 % des réponses appuyées et 7 % des autres. Le mécanisme, son coût et sa limite."
hook: "Une IA à qui l'on donne des documents sans la bonne page répond moins bien que si elle n'avait rien lu ; exiger d'un second modèle la phrase exacte qui appuie la réponse permet de repérer ces cas."
category: "perspective"
date: "2026-12-08"
written: "2026-12"
readingMinutes: 6
course: "RAG en production"
courseSlug: "rag-en-production"
news:
  title: "Influence Is Not Support: Detect Disagreement, Verify Support in Retrieval-Gated Medical QA"
  source: "arXiv"
  url: "https://arxiv.org/abs/2612.12552"
  date: "2026-12-08"
---

## Ce qui s'est passé

Le 8 décembre 2026, Prashanth Kumar Murali, chercheur indépendant, a déposé sur arXiv une étude sur un RAG (retrieval-augmented generation, génération augmentée par la recherche) médical : avant de répondre, le modèle reçoit des passages de documents. Sur 350 questions du jeu PubMedQA, dont la réponse est oui, non ou peut-être, il compare ce que gpt-4.1 répond de mémoire et ce qu'il répond après avoir lu 17 passages, selon que le résumé de l'étude qui contient la réponse figure ou non parmi eux.

Quand la source manque, lire les passages fait tomber la part de réponses justes de 57,7 % à 42,9 %. L'auteur teste ensuite un contrôle qui rejette les réponses que rien n'appuie. C'est le problème de l'abstention (abstention), une notion que j'étudie en ce moment : comment un système s'arrête-t-il quand la preuve manque ?

## Lire sans la source coûte plus cher que ne rien lire

Le guide FDE 101 (dépôt GitHub d'ajaypv, 2026) pose le point de départ dans sa leçon sur le RAG : « Every query has a nearest vector, even when the collection contains no useful answer. » Un moteur de recherche renvoie toujours ses meilleurs candidats, même quand aucun ne répond. Dans l'étude, ce sont des passages de manuels de médecine, proches du sujet, sans la réponse.

Les chiffres se refont à la main. De mémoire, gpt-4.1 a 57,7 % de réponses justes. Avec 17 passages dont la source, 75,1 %. Avec 17 passages sans la source, 42,9 %. Dans ce dernier cas, la réponse change pour 117 questions sur 350, soit une sur trois : 74 réponses justes deviennent fausses, 22 fausses deviennent justes, 21 restent fausses. Le bilan est 22 − 74 = −52 questions, et 52 / 350 ≈ 15 points perdus. Quand la source est présente, 111 réponses changent, 77 en bien et 16 en mal : +61 questions, soit +17 points.

On en tire un seuil. Si la recherche ramène la source avec une probabilité p, le RAG sans contrôle ne bat la mémoire que si

p × 75,1 + (1 − p) × 42,9 > 57,7, soit p > 14,8 / 32,2 ≈ 46 %.

L'auteur donne le même seuil. Il vaut pour ce jeu de questions et ce modèle, pas ailleurs, mais l'ordre de grandeur surprend : en dessous d'une question sur deux bien servie, mieux valait ne rien chercher.

```figure
file: fig-1.svg
caption: Des passages sans la bonne source font répondre moins bien que la mémoire seule
scroll: Trois barres montent l'une après l'autre, puis une ligne pointillée reporte le niveau de la mémoire seule au-dessus de la dernière barre.
steps:
- De mémoire, sans aucun document, gpt-4.1 répond juste à 57,7 % des 350 questions médicales.
- Avec 17 passages dont le résumé de l'étude source, il monte à 75,1 %. C'est ce que l'on attend d'un RAG.
- Avec 17 passages de manuels mais sans la source, il tombe à 42,9 %. Une réponse sur trois change, le plus souvent en mal.
- L'écart avec la mémoire seule est de 14,8 points. Il faut donc savoir reconnaître le cas où la preuve manque.
```

## Le contrôle : une citation, puis un test de chaîne

Le « Production RAG handbook » du même guide FDE 101 traite ce point en deux temps. D'abord un contrat de réponse placé dans le prompt : « Answer only from the passages », citer les passages, et « If a required fact is missing, name it and do not guess. » Puis un avertissement : « Prompt wording helps, but it is not the only control. » Le guide liste cinq vérifications après génération, dont celle-ci : le passage cité appuie bien l'affirmation.

L'étude met cette vérification en œuvre. Un second modèle, claude-sonnet-5.5, d'une autre famille que celui qui répond, reçoit la question, la réponse proposée et les passages. Il renvoie trois champs : supported (appuyée ou non), doc (quel passage) et quote (la citation). Le verdict ne compte que si la citation n'est pas vide et si ses 120 premiers caractères se retrouvent mot pour mot dans un passage, une fois la casse, les espaces et la ponctuation normalisés. Ce dernier test est une simple recherche de chaîne, sans modèle. Tout le reste est un rejet.

```figure
file: fig-2.svg
caption: Un second modèle doit citer le passage, puis un test de chaîne vérifie la citation
scroll: Les blocs s'enchaînent de gauche à droite puis vers le bas, jusqu'aux deux issues, la réponse citée ou le rejet.
steps:
- Le modèle lit la question et les 17 passages, puis propose une réponse.
- Un second modèle, d'une autre famille, doit dire si un passage appuie cette réponse et le citer.
- Un test de chaîne, sans modèle, vérifie que les 120 premiers caractères de la citation figurent mot pour mot dans un passage.
- Si oui, la réponse part avec sa citation. Sinon elle est rejetée, et c'est là que le système peut dire « je ne sais pas ».
```

Le vérificateur accepte 74 % des réponses quand la source est présente et 7 % quand elle est absente. Dans l'étude, une réponse rejetée est remplacée par la réponse de mémoire : sans la source, la part de réponses justes remonte de 42,9 % à 57,4 %, et elle reste à 75,4 % avec. Dans un RAG d'entreprise, où la mémoire du modèle n'est pas une source admise, le rejet est l'endroit où répondre « je ne sais pas ». C'est ma lecture, l'étude ne mesure pas ce montage.

Le coût se chiffre aussi. Vérifier toutes les réponses coûte 403 % du RAG simple. Ne vérifier que celles qui diffèrent de la réponse de mémoire, environ un tiers, coûte 199 % pour la même exactitude : si les passages n'ont rien changé, le rejet rendrait la même réponse.

## Ce que le contrôle ne voit pas

Deux résultats fixent les limites. Si l'on demande au même modèle de répondre et de citer dans un seul appel, il fournit une citation exacte dans 99 % des cas avec la source, et encore dans 52 % des cas sans elle. La phrase existe, elle n'appuie rien. Et gpt-4.1 chargé de se vérifier lui-même accepte 16 % des réponses sans source, contre 7 % pour le modèle séparé.

Ensuite, sur 200 questions, l'auteur fait réécrire le résumé source pour qu'il défende une autre réponse. Le RAG simple tombe à 12 % de réponses justes, et le vérificateur accepte 70 % de ces réponses. Le guide l'écrit : « Do not describe citations as proof. A citation can point to the wrong passage. »

```figure
file: fig-3.svg
caption: Le vérificateur séparé distingue la source absente, mais pas la source fausse
scroll: Deux paires de barres apparaissent, puis une barre orange isolée à droite pour la source falsifiée.
steps:
- Le vérificateur séparé accepte 74 % des réponses quand la source est là et 7 % quand elle manque. L'écart est ce qui rend l'abstention possible.
- Si le même modèle répond et cite en un seul appel, il trouve une citation exacte dans 99 % et 52 % des cas. L'écart ne suffit plus pour trier.
- Quand la source a été réécrite pour défendre une réponse fausse, le vérificateur accepte 70 % des réponses. Il contrôle l'appui, pas la vérité du passage.
```

Le contrôle vérifie donc que le passage dit ce que dit la réponse, pas que le passage est vrai : cela relève de la préparation des sources, de leurs versions et de leurs dates. L'auteur signale aussi que l'étude porte sur un seul jeu de questions et une seule paire de modèles, et que les verdicts du vérificateur n'ont pas été validés par des experts indépendants.

## La question à se poser

*Comment faire dire « je ne sais pas » au système ?*

En trois couches. D'abord le contrat de réponse : répondre uniquement à partir des passages, citer, et nommer le fait manquant plutôt que deviner. Ensuite un contrôle après génération, parce que la consigne ne suffit pas : un second modèle doit citer mot pour mot le passage qui appuie la réponse, un test de chaîne vérifie que la citation existe, et tout rejet devient un « je ne sais pas ». Dans l'étude du 8 décembre 2026, ce contrôle accepte 74 % des réponses quand la source est là et 7 % quand elle manque, pour un coût multiplié par 2 à 4. Je ne m'appuie pas sur un seuil universel de score de similarité : toute question a un plus proche voisin, ce score n'est pas une probabilité, et une règle d'arrêt se calibre sur ses propres questions. Enfin je mesure : le jeu de test contient des questions sans réponse dans le corpus, et je suis à la fois les abstentions justifiées et les rejets alors que la source était là, 26 % ici. Ce contrôle ne protège pas d'un passage faux, accepté dans 70 % des cas : la qualité des sources se traite à l'ingestion.

## Sources

- [Murali, « Influence Is Not Support: Detect Disagreement, Verify Support in Retrieval-Gated Medical QA », arXiv:2612.12552 (8 décembre 2026)](https://arxiv.org/abs/2612.12552)
- [Texte intégral de l'article (version HTML)](https://arxiv.org/html/2612.12552v1)
- [FDE 101, Production RAG handbook et leçon RAG (ajaypv, 2026)](https://github.com/ajaypv/fde101)
