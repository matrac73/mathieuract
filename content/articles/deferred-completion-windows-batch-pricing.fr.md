---
title: "Attendre deux heures pour payer 30 % de moins : le prix du délai dans une API de LLM"
summary: "OpenAI vend désormais des réponses différées de deux ou huit heures avec 30 à 40 % de remise ; le traitement par lots de la documentation Mistral explique d'où vient cette remise et ce qu'elle pèse dans une facture."
hook: "Quand on accepte qu'une IA réponde dans quelques heures plutôt que tout de suite, le fournisseur peut la faire travailler aux heures creuses, et la facture baisse de 30 à 50 %."
category: "perspective"
date: "2026-11-17"
written: "2026-11"
readingMinutes: 5
course: "API LLM et function calling"
courseSlug: "api-llm-et-function-calling"
news:
  title: "Background completion windows: two-hour and eight-hour windows in the Responses API"
  source: "OpenAI"
  url: "https://developers.openai.com/api/docs/changelog"
  date: "2026-11-17"
---

## Ce qui s'est passé

Le 17 novembre 2026, OpenAI a ouvert en bêta publique des « fenêtres de complétion » (completion windows) dans son API Responses. Le développeur envoie sa requête en arrière-plan et choisit un délai : deux heures ou huit heures. En échange, le prix des tokens baisse de 30 % pour deux heures et de 40 % pour huit heures par rapport au tarif standard. Le même jour, OpenAI a annoncé que ses nouveaux modèles ne proposeraient plus l'ancien mode à prix réduit, Flex.

Concrètement, on ajoute `background: true` et `background_options.completion_window: "2h"` ou `"8h"` à la requête. Le guide précise que la réponse ne peut pas être diffusée mot à mot (streaming), qu'on la récupère par un webhook ou en interrogeant l'API, et que le service relance de lui-même la requête si la capacité manque.

## La notion : le traitement par lots

C'est une variante d'une notion que j'étudie en ce moment : le traitement par lots (batch processing). Je m'appuie sur la page « Batch Processing » de la documentation de Mistral AI (2026). Elle le définit ainsi : une inférence asynchrone sur de gros volumes, avec 50 % de remise. Asynchrone veut dire que l'on n'attend pas la réponse en gardant la connexion ouverte.

Le déroulé tient en trois gestes. On écrit un fichier où chaque ligne est une requête complète, avec un identifiant `custom_id` pour retrouver sa réponse. On dépose le fichier et on crée une tâche (job). On revient chercher le fichier de résultats quand la tâche est finie. La documentation précise que la vitesse de traitement « peut être ajustée selon la demande du moment », que la tâche expire par défaut au bout de 24 heures (`timeout_hours`), et que les lots ne comptent pas dans les limites de débit (rate limits) du temps réel.

Le client ne vend donc pas du volume au fournisseur, il lui vend de la souplesse : le droit de choisir le moment du calcul.

```figure
file: fig-1.svg
caption: Plus le délai accepté est long, plus le token est bon marché.
scroll: Les barres apparaissent une à une, de la réponse immédiate au lot traité dans la journée, et raccourcissent à chaque fois.
steps:
- Une requête ordinaire reçoit sa réponse en quelques secondes. Elle paie le tarif standard, pris ici comme référence à 100 %.
- Chez OpenAI, accepter une réponse sous deux heures ramène le prix du token à 70 % du tarif standard.
- Avec une fenêtre de huit heures, le prix tombe à 60 %.
- Le lot de Mistral, qui expire par défaut au bout de 24 heures, coûte 50 %. La remise suit le délai que l'on concède.
```

## Le calcul pour 100 000 documents

La facture d'une API de LLM suit une formule simple :

coût = N × (t_entrée × p_entrée + t_sortie × p_sortie) × (1 − remise)

où N est le nombre de requêtes, t le nombre de tokens lus et écrits par requête, p le prix par token.

Prenons un tri de courrier : 100 000 documents par jour, à ranger dans une dizaine de catégories. Je suppose 800 tokens en entrée (300 de consigne, 500 de document) et 20 tokens en sortie (un petit objet JSON). Cela fait 80 millions de tokens lus et 2 millions écrits par jour.

Les prix sont ceux de la page de tarifs de Mistral, relevés le 4 décembre 2026. Avec Mistral Large 4 (0,70 $ et 2,10 $ par million de tokens en entrée et en sortie) : 80 × 0,70 + 2 × 2,10 = 60,20 $ par jour. Avec Mistral Small 4 (0,15 $ et 0,60 $) : 80 × 0,15 + 2 × 0,60 = 13,20 $. Par lots, à moitié prix : 6,60 $. Si l'on réduit en plus la consigne de 300 à 100 tokens, l'entrée passe à 60 millions de tokens : (60 × 0,15 + 1,20) ÷ 2 = 5,10 $.

```figure
file: fig-2.svg
caption: Quatre décisions successives divisent la facture quotidienne par douze.
scroll: Quatre barres horizontales s'empilent, chacune nettement plus courte que la précédente.
steps:
- Avec le grand modèle et une réponse immédiate, les 100 000 documents coûtent 60,20 $ par jour.
- Le petit modèle suffit souvent pour classer. Le prix tombe à 13,20 $, soit 4,6 fois moins. C'est le levier le plus fort.
- Personne n'attend ces réponses à la seconde. Le traitement par lots divise encore le coût par deux, à 6,60 $.
- Une consigne ramenée de 300 à 100 tokens réduit l'entrée d'un quart. On arrive à 5,10 $ par jour.
```

Le débit montre aussi pourquoi le lot est le bon outil. 100 000 documents par jour, c'est 100 000 ÷ 86 400 ≈ 1,2 requête par seconde en moyenne, et 82 millions ÷ 1 440 ≈ 57 000 tokens par minute. En temps réel, il faut lisser ce flux pour rester sous les deux limites, que Mistral applique séparément. En lot, on dépose un seul fichier : la page des limites connues fixe justement le plafond à 100 000 requêtes par lot.

## Pourquoi le délai vaut une remise

Ni OpenAI ni Mistral ne détaillent leur calcul. Voici ma lecture. Un fournisseur dimensionne son parc de processeurs graphiques (GPU) pour le pic des requêtes immédiates. Le reste du temps, une partie de ces machines tourne à vide alors qu'elles sont déjà payées. Une requête qui tolère un délai peut être glissée dans ces creux. Son coût marginal est faible, et le fournisseur peut la vendre moins cher sans y perdre.

```figure
file: fig-3.svg
caption: Les requêtes différées occupent la capacité que le temps réel laisse libre.
scroll: La courbe de charge d'une journée se dessine, la capacité inutilisée se grise, puis les creux de la nuit se remplissent en orange.
steps:
- Les requêtes immédiates suivent le rythme des utilisateurs. La charge monte en journée et retombe la nuit. Le parc est dimensionné pour le pic.
- Tout l'espace entre la courbe et la capacité installée correspond à des GPU payés qui ne calculent rien.
- Une requête qui accepte d'attendre peut être placée dans les creux. Plus le délai accordé est long, plus le fournisseur a de creux où la loger.
- Le parc ne change pas, mais il vend davantage de tokens. Une partie de ce gain est rendue au client sous forme de remise.
```

Cette lecture colle avec l'échelle des prix : deux heures laissent peu de marge pour déplacer le calcul, huit heures permettent d'attendre la nuit, vingt-quatre heures couvrent un cycle entier. Elle colle aussi avec deux détails du guide d'OpenAI : les requêtes différées partagent une limite de débit distincte avec l'API Batch, et elles sont relancées automatiquement quand la capacité manque.

La remise a des contreparties. Pas de streaming, donc pas d'usage face à un utilisateur. Un délai visé, pas une latence garantie à la seconde. Et, chez OpenAI, les requêtes standard ne peuvent pas réutiliser le cache de prompt créé par ces requêtes différées. Enfin, la formule ne dit rien de la qualité : un petit modèle à 5 $ par jour qui se trompe de catégorie une fois sur cinq coûte plus cher qu'il n'y paraît.

## La question à se poser

*Comment réduire le coût d'une classification de 100 000 documents par jour ?*

Je commence par écrire la formule : coût = N × (tokens d'entrée × prix d'entrée + tokens de sortie × prix de sortie), puis j'actionne les leviers par ordre d'effet. Le premier est le choix du modèle : à 800 tokens lus et 20 écrits par document, passer de Mistral Large 4 à Mistral Small 4 fait tomber la journée de 60,20 $ à 13,20 $, à condition de vérifier l'exactitude sur un jeu d'exemples étiquetés. Le deuxième est le traitement par lots, puisqu'une classification n'a pas besoin de répondre à la seconde : 50 % de remise chez Mistral, soit 6,60 $, et le lot ne consomme pas les limites de débit du temps réel. Le troisième est la longueur du prompt, car l'entrée pèse ici 91 % de la facture : une consigne de 100 tokens au lieu de 300 amène à 5,10 $, soit environ 0,05 $ pour 1 000 documents. Si le délai d'un lot est trop long, les fenêtres de deux et huit heures d'OpenAI offrent un compromis à 30 et 40 % de remise. Dans tous les cas, je chiffre ensemble le coût pour 1 000 documents, l'exactitude et le délai, car baisser l'un sans regarder les deux autres ne prouve rien.

## Sources

- [OpenAI, journal des modifications de l'API, entrée du 17 novembre 2026](https://developers.openai.com/api/docs/changelog)
- [OpenAI, guide « Background mode », section sur les fenêtres de complétion à prix réduit](https://developers.openai.com/api/docs/guides/background)
- [Mistral AI, documentation « Batch Processing »](https://docs.mistral.ai/inference/batch-processing)
- [Mistral AI, page des tarifs](https://docs.mistral.ai/inference/pricing)
- [Mistral AI, documentation (limites connues, limites de débit)](https://docs.mistral.ai/)
