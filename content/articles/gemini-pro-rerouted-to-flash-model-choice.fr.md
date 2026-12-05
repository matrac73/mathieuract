---
title: "Même nom, autre modèle : Google redirige Gemini 2.5 Pro vers un Flash"
summary: "Depuis le 1er décembre, les appels à gemini-2.5-pro sont servis et facturés par Gemini 3.8 Flash. Une occasion de poser proprement le choix entre petit et grand modèle, calcul de coût à l'appui."
hook: "Depuis le 1er décembre, le même nom de modèle chez Google mène à un modèle d'une gamme plus légère : bien choisir un modèle, c'est le mesurer sur ses propres cas, pas se fier à son étiquette."
category: "perspective"
date: "2026-12-01"
written: "2026-12"
readingMinutes: 5
course: "API LLM et function calling"
courseSlug: "api-llm-et-function-calling"
news:
  title: "Gemini 2.5 Pro deprecated: requests route to Gemini 3.8 Flash"
  source: "Google, journal des modifications de l'API Gemini"
  url: "https://aistudio.google.com/docs/changelog"
  date: "2026-12-01"
---

Le journal des modifications de l'API Gemini l'indique à la date du 1er décembre 2026 : les requêtes adressées à `gemini-2.5-pro` sont désormais acheminées vers `gemini-3.8-flash` et facturées au tarif de ce dernier. Google l'avait annoncé le 2 novembre. Le modèle n'est donc pas coupé : un programme qui l'appelle continue de recevoir des réponses, mais elles viennent d'un autre modèle, issu de la gamme Flash, celle que Google positionne sur la vitesse et le coût. `gemini-2.5-flash` subit le même sort et glisse vers `gemini-3.5-flash-lite`.

## Un nom de modèle est un pointeur

Dans une API de LLM, le champ `model` est une simple chaîne de caractères. Le fournisseur décide de ce qu'elle désigne. Ici, trois choses changent sans qu'une ligne de mon code ne bouge : le prix, le comportement, et une partie du contrat technique. Le guide de migration de Google demande de remplacer `thinking_budget` (un budget de tokens de réflexion) par `thinking_level` (un niveau : low, medium ou high, medium par défaut), de retirer `temperature`, `top_p` et `top_k`, et de supprimer les tours de modèle préremplis. Côté appel de fonctions (function calling), chaque réponse d'outil doit porter son `call_id` et son `name`.

```figure
file: fig-1.svg
caption: Le même nom de modèle, avant et après le 1er décembre 2026 (prix par million de tokens)
scroll: La flèche qui part du code quitte Gemini 2.5 Pro pour pointer vers Gemini 3.8 Flash, puis la liste des réglages touchés apparaît.
steps:
- Jusqu'au 30 novembre, la chaîne "gemini-2.5-pro" désigne bien Gemini 2.5 Pro, à 1,25 $ le million de tokens en entrée et 10 $ en sortie.
- Depuis le 1er décembre, la même chaîne est servie par Gemini 3.8 Flash et facturée à son tarif. Le code n'a pas changé d'une ligne.
- Le contrat, lui, a changé. Le budget de réflexion devient un niveau, les réglages d'échantillonnage sont à retirer, les tours préremplis sont refusés.
```

La documentation de Mistral, que j'étudie en ce moment, prévient de ce risque dans son guide de prompting : d'un laboratoire à l'autre, et même après une simple mise à jour, le comportement d'un modèle peut changer et un prompt stable peut s'en ressentir.

## Petit ou grand : la règle du cours

Le programme du cours « Getting Started with Mistral » (DeepLearning.AI, Sophia Yang, mis à jour en 2025) donne une règle courte pour choisir un modèle. On classe d'abord la tâche : simple (une classification), moyenne (rédiger un e-mail) ou avancée (écrire du code). On regarde ensuite l'exigence de vitesse. La page de comparaison des modèles de Mistral complète la liste des critères : prix, performance générale, fonctionnalités, taille du contexte, licence.

Le prix se calcule. Une API facture au token, l'unité de texte du modèle (un fragment de mot), avec un tarif pour l'entrée et un autre, plus élevé, pour la sortie :

coût d'une requête = (tokens en entrée × prix d'entrée + tokens en sortie × prix de sortie) / 1 000 000

Chez Mistral aujourd'hui, Small 4 coûte 0,15 $ et 0,60 $ par million de tokens, Large 4 coûte 0,70 $ et 2,10 $. Pour une requête de 2 000 tokens en entrée et 500 en sortie, cela donne 0,0006 $ avec le petit et 0,00245 $ avec le grand, soit 0,60 $ contre 2,45 $ pour 1 000 requêtes. Le rapport est de 4.

## Le calcul, pas à pas, sur le cas Gemini

Je reprends la même requête type avec les tarifs de Google. Gemini 2.5 Pro coûtait 1,25 $ et 10 $ par million de tokens (prompts de moins de 200 000 tokens). Gemini 3.8 Flash coûte 0,75 $ et 3,75 $ jusqu'au 31 décembre 2026, puis 1,50 $ et 7,50 $ à partir du 1er janvier 2027.

- 2.5 Pro : 2 000 × 1,25 + 500 × 10 = 7 500, divisé par un million : 0,0075 $, soit 7,50 $ pour 1 000 requêtes.
- 3.8 Flash en décembre : 2 000 × 0,75 + 500 × 3,75 = 3 375, soit 3,38 $ pour 1 000 requêtes (−55 %).
- 3.8 Flash en janvier : 2 000 × 1,50 + 500 × 7,50 = 6 750, soit 6,75 $ pour 1 000 requêtes (−10 %).

```figure
file: fig-2.svg
caption: Coût de 1 000 requêtes de 2 000 tokens en entrée et 500 en sortie, selon le modèle qui répond
scroll: Trois barres apparaissent tour à tour, l'ancienne facture, celle de décembre, puis celle de janvier qui remonte presque au niveau de départ.
steps:
- Avec Gemini 2.5 Pro, 1 000 requêtes coûtaient 7,50 $. Les 500 tokens de sortie pèsent deux fois plus que les 2 000 tokens d'entrée.
- En décembre, Gemini 3.8 Flash est à un tarif de lancement. La même charge coûte 3,38 $, soit 55 % de moins.
- En janvier, les prix de Flash doublent. La facture remonte à 6,75 $ et l'économie durable n'est plus que de 10 %.
```

Ce calcul suppose que le nouveau modèle produit autant de tokens que l'ancien. Or les tokens de réflexion (thinking), ceux que le modèle écrit pour raisonner avant de répondre, sont facturés comme de la sortie, et Google précise que 3.8 Flash peut en consommer davantage sur les tâches longues : il avance par petites étapes et vérifie son travail. Le seuil se calcule. Au tarif de janvier, la facture retrouve 0,0075 $ quand 0,003 + n × 0,0000075 = 0,0075, donc n = 600 tokens de sortie. Il suffit de 100 tokens de plus par requête, soit 20 %, pour que l'économie disparaisse. Au tarif de décembre, il en faudrait 1 600.

```figure
file: fig-3.svg
caption: Coût de 1 000 requêtes (2 000 tokens en entrée) selon le nombre de tokens de sortie, réflexion incluse
scroll: Deux droites montent avec le nombre de tokens de sortie et finissent par croiser la ligne pointillée de l'ancienne facture.
steps:
- La ligne pointillée est l'ancienne facture, 7,50 $ pour 1 000 requêtes avec 500 tokens de sortie. C'est le niveau à ne pas dépasser.
- Au tarif de décembre, chaque token de sortie coûte peu. À 500 tokens, la facture est à 3,38 $, loin sous la ligne.
- Au tarif de janvier, la droite part plus haut et monte deux fois plus vite. À 500 tokens, elle est déjà à 6,75 $.
- Les droites croisent l'ancienne facture à 1 600 tokens en décembre et à 600 tokens en janvier. Si le modèle réfléchit un peu plus, l'économie est perdue.
```

## Ce que le tarif ne dit pas

Le prix ne dit rien de la qualité. Google présente 3.8 Flash comme son modèle Flash le plus capable, mais la page que j'ai lue ne donne aucun chiffre de comparaison avec 2.5 Pro. La mesure revient donc à celui qui appelle l'API : rejouer un jeu de cas étiquetés issus de son propre usage, avant et après la bascule, et comparer l'exactitude, le coût et la latence. Je retiens aussi que les mots « petit » et « grand » se lisent à l'intérieur d'une génération : un modèle léger récent peut remplacer un grand modèle plus ancien, et c'est le pari que fait Google ici pour tous ses clients à la fois.

## La question à se poser

*Comment choisir entre un petit et un grand modèle ?*

Je pars de la tâche, comme le fait le cours de DeepLearning.AI : classification ou extraction vont au petit modèle, rédaction au modèle moyen, code et raisonnement en plusieurs étapes au grand, et une contrainte de vitesse pousse vers le petit. Je chiffre ensuite l'écart avec la formule du coût au token : pour 2 000 tokens en entrée et 500 en sortie, Mistral Small 4 revient à 0,60 $ les 1 000 requêtes et Large 4 à 2,45 $, soit quatre fois plus. Je mesure enfin les deux modèles sur le même jeu de cas étiquetés et je garde le plus petit qui passe le seuil d'exactitude fixé, en comptant les tokens de sortie réels, réflexion comprise. Le bon indicateur est le coût par tâche réussie, c'est-à-dire le coût d'une requête divisé par le taux de réussite, auquel s'ajoute le coût d'une erreur quand elle part en production. Et je refais la mesure à chaque changement de modèle, y compris quand le nom dans mon code reste le même, comme pour `gemini-2.5-pro` depuis le 1er décembre.

## Sources

- [Google, journal des modifications de l'API Gemini (entrées du 2 novembre et du 1er décembre 2026)](https://aistudio.google.com/docs/changelog)
- [Google, calendrier des dépréciations de l'API Gemini](https://aistudio.google.com/docs/deprecations)
- [Google, tarifs de l'API Gemini](https://aistudio.google.com/docs/pricing)
- [Google, nouveautés et migration vers Gemini 3.8 Flash](https://aistudio.google.com/docs/whats-new-gemini-3.8?generate-content=true)
- [UsagePricing, relevé des tarifs de Gemini 2.5 Pro avant la bascule](https://www.usagepricing.com/blueprint/activity/google-gemini-2026-11-02-gemini-25-pro-flash-deprecation)
- [DeepLearning.AI, Getting Started with Mistral (Sophia Yang)](https://www.deeplearning.ai/short-courses/getting-started-with-mistral/)
- [Mistral AI, documentation (guide de prompting, limites)](https://docs.mistral.ai/)
- [Mistral AI, comparaison et tarifs des modèles](https://docs.mistral.ai/inference/model-selection)
