---
title: "Un test de non-régression ne vaut que si le barème ne bouge pas"
summary: "Un audit publié sur arXiv montre qu'un même modèle passe de 127 à 168 bonnes réponses sur 213 selon la règle de notation, quand ses versions successives ne diffèrent que de 4. Lecture avec les tests de niveau 1 de Hamel Husain."
hook: "Avant de dire qu'une modification a amélioré ou abîmé une IA, il faut vérifier que le barème n'a pas changé : dans un audit récent, il déplaçait la note dix fois plus que le modèle."
category: "perspective"
date: "2026-12-10"
written: "2026-12"
readingMinutes: 6
course: "Agents et évaluation"
courseSlug: "agents-et-evaluation"
news:
  title: "When the Gain Is in the Ruler: Criteria, Sampling, and Models: Quantifying Measurement Sensitivity in Post-Training and Agent Evaluation"
  source: "arXiv"
  url: "https://arxiv.org/abs/2612.16742"
  date: "2026-12-10"
---

## Ce qui s'est passé

Le 10 décembre 2026, Jiawei Xin et Minjie Chen ont déposé sur arXiv l'audit du système d'évaluation d'un agent en production. Cet agent contrôle des dossiers d'environ 17 fichiers : il enchaîne 9 étapes, dispose de 8 outils en lecture seule et rend un verdict parmi trois (satisfait, non satisfait, preuve insuffisante). Les auteurs expliquent que plusieurs de leurs conclusions se sont inversées le jour où ils ont contrôlé l'instrument de mesure lui-même.

Le cas le plus net porte sur 213 questions d'appel d'outil (tool calling). Sans relancer le modèle, à partir des mêmes réponses enregistrées, ils recomptent les bonnes réponses sous quatre règles de sévérité décroissante. Le modèle de base en obtient 127 sous la plus stricte et 168 sous la plus souple. À règle fixe, les 14 jeux de résultats, qui couvrent le modèle de base et ses versions réentraînées, ne s'écartent que de 0 à 4 réponses.

## La notion : le test de non-régression

C'est une notion que j'étudie en ce moment. Une régression est un cas que le système traitait bien et qu'il traite mal après une modification, par exemple une retouche du prompt (la consigne donnée au modèle). Le test de non-régression (regression test) rejoue les mêmes cas avant et après, et compare.

Le texte qui en donne la pratique pour les LLM est « Your AI product needs evals » de Hamel Husain (2024). Il y distingue trois niveaux d'évaluation, de coût croissant. Le niveau 1 est fait d'assertions, des vérifications écrites en code comme dans un test unitaire : son exemple est une expression régulière qui vérifie qu'aucun identifiant interne n'apparaît dans la réponse. Elles doivent être assez rapides et bon marché pour tourner à chaque changement de code. L'entreprise de son étude de cas en a des centaines. Deux précisions comptent ici. Le taux de réussite visé n'est pas forcément 100 % : c'est une décision de produit. Et il faut suivre les résultats dans le temps, en enregistrant les mesures avec la version des tests et des prompts.

Écrit comme une formule, le test compare :

Δ = score(système après, règle R) − score(système avant, règle R)

La même règle R figure des deux côtés. Le papier montre ce que cela exige. Ses quatre règles sont quatre assertions possibles pour la même question. L0 demande une égalité caractère par caractère avec l'appel attendu. L1 tolère une phrase avant l'appel. L2 normalise en plus les chaînes (casse, espaces, formats de nombres). L3, le réglage de production, accepte aussi l'omission des paramètres facultatifs.

```figure
file: fig-1.svg
caption: Les mêmes réponses du même modèle, recomptées sous quatre règles de notation
scroll: Les barres montent une à une de la règle la plus stricte à la plus souple, puis l'écart entre règles se compare à l'écart entre versions du modèle.
steps:
- Sous la règle L0, la réponse doit être identique au caractère près à l'appel attendu. Le modèle de base obtient 127 bonnes réponses sur 213.
- La règle L1 tolère une phrase avant l'appel d'outil. Les mêmes réponses donnent 150 bonnes.
- L2 normalise les chaînes de caractères et L3 accepte l'omission des paramètres facultatifs. On arrive à 167 puis 168.
- Changer de règle ajoute 41 bonnes réponses. À règle fixe, les versions successives du modèle ne diffèrent que de 0 à 4.
```

## Ce que cela fait comprendre de l'audit

Posons le calcul. De L0 à L3, le score passe de 127 ÷ 213 = 59,6 % à 168 ÷ 213 = 78,9 %, soit environ 19 points. L'écart maximal entre versions du modèle est de 4 ÷ 213 = 1,9 point. Le choix de la règle pèse donc dix fois plus que tout ce que l'entraînement a produit. Si la règle change entre deux exécutions de la suite, Δ mesure la règle : une régression réelle de 4 réponses disparaît sous un gain apparent de 41, et inversement. Le classement en dépend aussi, puisque les versions en tête sous L0 ne sont pas celles en tête sous L3.

Reste à savoir si un écart de 4 réponses, à règle fixe, veut dire quelque chose. Le papier utilise le test de McNemar, fait pour comparer deux systèmes sur les mêmes questions. Seules comptent les questions dont le résultat change. Sous la règle stricte, il note le gain « +5/−1 », que je lis comme cinq questions gagnées et une perdue : 127 + 5 − 1 = 131, le maximum observé sous L0. Si la modification n'avait aucun effet, chacune de ces 6 questions aurait une chance sur deux de tomber du bon côté. La probabilité d'en voir au moins 5 du bon côté vaut (6 + 1) ÷ 2⁶ = 7 ÷ 64 ≈ 0,109, la valeur que donne le papier. Onze chances sur cent d'obtenir ce résultat par hasard : le gain n'est pas établi.

```figure
file: fig-2.svg
caption: Comparer avant et après sur les mêmes questions : seules celles qui changent comptent
scroll: La barre des résultats avant modification apparaît, puis celle d'après, puis le cadre se resserre sur les six questions qui ont changé.
steps:
- Avant la modification, 127 questions sur 213 sont réussies sous la règle stricte.
- Après, 131 sont réussies. Le score monte de 1,9 point.
- 207 questions donnent le même résultat et ne renseignent pas. Six ont changé, cinq dans le bon sens et une dans le mauvais.
- Sans aucun effet réel, on verrait cinq bons changements sur six ou davantage 7 fois sur 64, soit 11 % du temps. Le gain n'est pas démontré.
```

## Le bruit, et ce que l'audit ne dit pas

Une suite de tests a aussi un plancher de bruit (noise floor) : ce qui change quand rien n'a changé. Les auteurs le mesurent sur les verdicts de l'agent. Sur 396 dossiers appariés, relancer le même modèle à température 0,7 change 13,1 % des verdicts, passer à une autre famille de modèles en change 12,1 %, et réviser la grille de notation (rubric) en change 39,4 %, trois fois plus que le tirage.

```figure
file: fig-3.svg
caption: Sur 396 dossiers, la part des verdicts qui changent selon ce que l'on modifie
scroll: Trois barres horizontales s'allongent tour à tour, puis un repère en pointillé reporte le bruit de tirage sur la barre du barème.
steps:
- Relancer le même modèle avec la même grille, à température 0,7, change 13,1 % des verdicts. C'est le plancher de bruit.
- Confier les dossiers à une autre famille de modèles en change 12,1 %, à peu près autant.
- Réviser la grille de notation en change 39,4 %.
- Le barème pèse trois fois plus que le hasard du tirage. C'est lui qu'il faut figer en premier.
```

Leurs recommandations suivent : figer et versionner les critères avec les versions du modèle, relancer la référence à chaque changement de critère, publier le plancher de bruit, et confier au code ce que le code sait vérifier. Sur 11 508 citations produites par l'agent, une comparaison de chaînes en trouve 30,5 % qui ne sont pas mot pour mot dans la source.

Les limites sont écrites dans le papier. Tout vient d'une seule organisation et d'un corpus non publié. Aucune étiquette n'a été validée par un expert humain, si bien que les scores mesurent un accord avec une référence, pas une exactitude. Et chaque nœud de l'agent choisit un outil en un seul tour : rien n'est mesuré sur des boucles à plusieurs tours.

## La question à se poser

*Comment éviter les régressions à chaque changement de prompt ?*

On constitue une suite de cas représentatifs, chacun avec une assertion en code, et on la rejoue à chaque modification, comme des tests unitaires. On enregistre chaque résultat avec la version du prompt, celle du modèle et celle de la règle de notation, parce qu'un changement de règle déplace ici le score de 19 points quand le modèle n'en déplace que 1,9. On compare avant et après sur les mêmes cas et on ne regarde que ceux qui changent : cinq gagnés et un perdu sur 213 donnent p ≈ 0,11, ce qui ne prouve rien. On mesure le plancher de bruit en relançant la suite sans rien modifier, puisque 13 % des verdicts bougent déjà d'un tirage à l'autre. Si la règle doit changer, on recalcule la référence sous la nouvelle règle avant toute comparaison. Enfin on ajoute à la suite chaque échec observé en production, pour qu'un défaut corrigé ne revienne pas sans être vu.

## Sources

- [When the Gain Is in the Ruler: Criteria, Sampling, and Models, Jiawei Xin et Minjie Chen, arXiv, 10 décembre 2026](https://arxiv.org/abs/2612.16742)
- [Texte intégral du même article](https://arxiv.org/html/2612.16742)
- [Your AI product needs evals, Hamel Husain, 2024](https://hamel.dev/blog/posts/evals/)
