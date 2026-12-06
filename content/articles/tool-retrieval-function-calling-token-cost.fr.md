---
title: "Cent outils dans chaque requête : Gemini ne charge plus que celui qui sert"
summary: "Google laisse Gemini chercher ses outils dans une bibliothèque au lieu de recevoir tous leurs schémas à chaque requête. Le calcul en tokens montre ce que coûte l'appel de fonctions, et quand une simple sortie structurée suffit."
hook: "Chaque outil confié à une IA est un mode d'emploi relu et facturé à chaque demande ; depuis novembre, Google ne charge que celui qui sert, ce qui peut alléger la note de moitié quand les outils sont nombreux."
category: "perspective"
date: "2026-11-19"
written: "2026-11"
readingMinutes: 5
course: "API LLM et function calling"
courseSlug: "api-llm-et-function-calling"
news:
  title: "Tool retrieval (Preview) : l'API Interactions charge les schémas de fonctions à la demande"
  source: "Google, documentation de l'API Gemini"
  url: "https://aistudio.google.com/docs/tool-retrieval"
  date: "2026-11-19"
---

Le 19 novembre 2026, Google a ajouté à son API Gemini une fonction en préversion appelée recherche d'outils (tool retrieval). Jusque-là, un programme qui donnait cent outils à un modèle envoyait la description complète des cent outils à chaque requête. Désormais, on peut marquer un outil `defer_loading: true` : le modèle n'en voit que le nom et un résumé, et il charge la description complète seulement quand il décide de s'en servir. Google justifie la nouveauté par deux constats : de grandes bibliothèques d'outils consomment des dizaines de milliers de tokens par requête, et le modèle choisit moins bien quand la liste des candidats s'allonge.

## Ce qu'est un appel de fonction

L'appel de fonctions (function calling) est une notion que j'étudie en ce moment dans la documentation de Mistral AI (guide « Function Calling », 2026). Le guide le découpe en cinq étapes. Le développeur déclare ses outils. L'utilisateur pose sa question. Le modèle produit le nom d'une fonction et ses arguments. Le développeur exécute la fonction. Le modèle rédige la réponse à partir du résultat. Le guide insiste sur un point : le modèle n'exécute rien. Son rôle est de déterminer la bonne fonction, de repérer une information manquante et de générer les arguments.

Pour que le modèle connaisse une fonction, on la décrit par un schéma JSON : son nom, sa description, ses paramètres et ceux qui sont obligatoires. Ce schéma est du texte placé dans la requête, donc compté en tokens, l'unité de texte que le modèle lit et que l'API facture. Dans l'exemple de Mistral, un court message système, une question d'une ligne et deux outils à un seul paramètre donnent déjà 94 tokens en entrée, puis 30 tokens en sortie pour l'appel `retrieve_payment_status` avec l'argument `T1001`. La page des limites de Mistral le dit sans détour : les descriptions d'outils entrent dans le décompte, et une requête accepte au plus 128 outils.

La sortie structurée (structured output) est une autre affaire. On fournit le schéma de la réponse attendue dans `response_format`, et le modèle renvoie un objet JSON conforme. Il n'y a ni choix d'action, ni exécution, ni second appel.

```figure
file: fig-1.svg
caption: Une sortie structurée tient en un appel, un appel de fonction en demande au moins deux
scroll: La boucle du bas se remplit flèche après flèche, jusqu'à la réponse finale en orange.
steps:
- Pour une sortie structurée, le code envoie le texte et le schéma de la réponse. Le modèle renvoie un objet JSON conforme. Un seul aller-retour.
- Pour un appel de fonction, le code envoie la question et les schémas de tous les outils. Le modèle répond par un nom de fonction et des arguments, pas par une réponse.
- Le code exécute lui-même la fonction, puis renvoie le résultat au modèle, avec les schémas des outils une nouvelle fois.
- Le modèle rédige alors la réponse finale. Il a fallu deux appels au moins, et les schémas ont été lus et facturés à chacun.
```

## Le coût, pas à pas

Je note B le contexte hors outils (consignes et conversation), N le nombre d'outils et s la taille moyenne d'un schéma. En chargement statique, chaque appel au modèle lit :

entrée = B + N × s

Je prends B = 2 000 tokens et s = 150 tokens pour un outil réaliste à plusieurs paramètres décrits. Ce sont mes hypothèses, pas des chiffres de Google. Avec N = 128, le maximum de Mistral : 2 000 + 128 × 150 = 21 200 tokens. Neuf dixièmes de la requête sont des modes d'emploi, dont un seul servira.

Avec le chargement différé, la documentation de Google précise la facturation. Un outil différé ne pèse que son nom et son résumé, que j'estime à d = 20 tokens. Chaque recherche déclenche un appel supplémentaire au modèle, facturé au tarif d'entrée. Si le modèle charge k schémas :

entrée = 2 × (B + N × d) + k × s

Avec k = 1 : 2 × (2 000 + 2 560) + 150 = 9 270 tokens, soit 56 % de moins. Au tarif de `gemini-4-hydrogen`, 1,50 $ le million de tokens en entrée, 1 000 demandes passent de 31,80 $ à 13,91 $.

```figure
file: fig-2.svg
caption: Tokens lus par le modèle pour une demande, avec 128 outils de 150 tokens chacun
scroll: Sous la longue barre du chargement statique apparaissent les deux barres courtes du chargement différé, puis le total en orange.
steps:
- En envoyant tout, le modèle lit 2 000 tokens de contexte et 19 200 tokens de schémas. La requête fait 21 200 tokens, presque entièrement des modes d'emploi.
- En différé, un premier appel ne contient que les noms et les résumés des 128 outils, soit 2 560 tokens. Le modèle y cherche l'outil utile.
- Un second appel ajoute le seul schéma chargé, 150 tokens. Le total des deux appels est de 9 270 tokens, soit 56 % de moins.
```

L'appel supplémentaire a un prix fixe : le contexte est lu deux fois. Les deux formules se croisent quand N × (s − 2d) = B + k × s, soit N = 2 150 / 110, environ 20 outils. Avec 10 outils, le statique coûte 3 500 tokens et le différé 4 550. Mon calcul retombe sur le seuil que Google donne dans sa documentation, qui réserve le chargement statique à « moins de 20 outils stables ».

```figure
file: fig-3.svg
caption: Tokens d'entrée par demande selon le nombre d'outils déclarés (B = 2 000, s = 150, d = 20, k = 1)
scroll: Une droite raide monte avec le nombre d'outils, une seconde plus plate part plus haut, et un point orange marque leur croisement.
steps:
- En chargement statique, chaque outil ajoute 150 tokens à chaque appel. À 128 outils, la requête atteint 21 200 tokens.
- En chargement différé, chaque outil n'ajoute que 40 tokens, mais la droite part plus haut car le contexte est lu deux fois. À 128 outils, on arrive à 9 270 tokens.
- Les deux droites se croisent vers 20 outils. En dessous, tout envoyer coûte moins cher. Au-dessus, l'écart se creuse avec chaque outil ajouté.
```

## Ce que le calcul ne dit pas

Ce décompte ignore le cache. Google facture les tokens déjà vus à 0,075 $ le million sur ce modèle, vingt fois moins que le tarif normal. Un bloc de 19 200 tokens de schémas identique d'une requête à l'autre peut donc coûter très peu en dollars s'il est servi depuis le cache. Il continue en revanche d'occuper la fenêtre de contexte, et le second argument de Google, la baisse de précision du choix quand la liste s'allonge, ne dépend pas du prix. Google ne donne aucun chiffre sur ce point : il reste à mesurer sur ses propres outils. Autre limite relevée dans la documentation : un schéma chargé reste dans le contexte jusqu'à la fin de la conversation.

Je retiens surtout que donner un outil à un modèle n'est pas gratuit. Chaque outil déclaré est du texte que le modèle relit à chaque tour.

## La question à se poser

*Quand utiliser le function calling plutôt qu'une sortie structurée ?*

J'utilise le function calling quand le modèle doit décider d'une action et que son résultat doit lui revenir : interroger une base à laquelle il n'a pas accès, choisir entre plusieurs fonctions, enchaîner des appels. C'est une boucle de deux appels au moins, et les schémas d'outils sont relus à chacun : avec 128 outils de 150 tokens, 19 200 tokens par appel. J'utilise une sortie structurée quand la réponse elle-même est la donnée, par exemple une classification ou une extraction : un seul appel, un schéma dans `response_format`, et c'est mon code qui décide de la suite. Mistral recommande alors le schéma personnalisé plutôt que le mode JSON, car ce dernier garantit un JSON valide mais pas le respect d'un schéma précis. Forcer un outil pour obtenir du JSON reste possible, mais `tool_choice: "any"` impose un appel sans garantir lequel, donc je ne le fais qu'avec un seul outil déclaré. Et si le function calling s'impose avec plus d'une vingtaine d'outils, je diffère le chargement des schémas.

## Sources

- [Google, documentation de l'API Gemini : Tool retrieval](https://aistudio.google.com/docs/tool-retrieval)
- [Google, journal des modifications de l'API Gemini (entrée du 19 novembre 2026)](https://aistudio.google.com/docs/changelog)
- [Google, tarifs de l'API Gemini](https://aistudio.google.com/docs/pricing)
- [Mistral AI, documentation](https://docs.mistral.ai/)
- [Mistral AI, guide Function Calling](https://docs.mistral.ai/inference/conversations/function-calling)
- [Mistral AI, limites connues (function calling, mode JSON)](https://docs.mistral.ai/resources/known-limitations)
