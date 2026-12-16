---
title: "Recherche de code : l'avance des embeddings tient aux mots rares qui manquent"
summary: "Une étude déposée sur arXiv montre que les modèles d'embeddings ne devancent la recherche par mots, dans du code, que lorsque la requête ne contient aucun identifiant rare. Le poids IDF du cours de recherche d'information explique pourquoi."
hook: "Pour retrouver le bon fichier dans un grand programme, une simple recherche par mots vaut les modèles d'IA dès que la question contient un nom rare, propre à ce programme."
category: "perspective"
date: "2026-11-16"
written: "2026-11"
readingMinutes: 5
course: "Web data intelligence (1A)"
courseSlug: "web-data-intelligence-1a"
news:
  title: "Embeddings vs. Grep: Rethinking the Dense Advantage in Code Search"
  source: "arXiv"
  url: "https://arxiv.org/abs/2611.20455"
  date: "2026-11-16"
---

## Ce que l'étude a mesuré

Le 16 novembre, six chercheurs ont déposé sur arXiv une étude intitulée « Embeddings vs. Grep ». Elle part d'une contradiction. Dans les bancs d'essai de recherche de code, les modèles dits denses devancent nettement BM25, la formule classique de recherche par mots. Un modèle dense transforme chaque texte en une liste de nombres, un embedding, et compare des sens plutôt que des mots. Pourtant, les agents de programmation se débrouillent très bien avec grep, la commande qui cherche une chaîne de caractères exacte.

Les auteurs ont construit leur propre test. On donne au moteur la description d'une modification à faire, un ticket ou une demande de fusion, et il doit classer les fichiers du dépôt pour faire remonter ceux qui ont réellement été modifiés. Le cœur du test compte 1 265 requêtes sur dix dépôts Python, soit 10 200 fichiers. Leur conclusion : l'avance des modèles denses vient en partie de la façon de mesurer, et pour le reste des requêtes qui ne contiennent aucun mot rare du code.

## L'IDF, ou le poids d'un mot rare

Le cours de recherche d'information explique ce rôle du mot rare avec une formule courte. Dans le modèle vectoriel, chaque mot reçoit un poids appelé IDF : log(N / df), où N est le nombre de documents de la collection et df le nombre de documents qui contiennent le mot. Un mot présent partout a un poids nul. Un mot présent dans un seul document a le poids maximal.

Un partiel du cours fait le calcul sur cinq phrases qui parlent de ventes de maisons. Les mots « home » et « sale » figurent dans les cinq : leur IDF vaut log(5/5) = 0. « july » est dans trois phrases (0,22), « new » dans deux (0,40), « forecast » dans une seule (0,70, en logarithme décimal). Le corrigé en tire la conséquence : la requête « sales home » donne le même score aux cinq documents, donc elle ne classe rien. La requête « july new » place en tête le seul document qui contient les deux mots.

```figure
file: fig-1.svg
caption: Le poids IDF d'un mot selon le nombre de documents qui le contiennent, sur la collection de cinq phrases du partiel
scroll: La courbe descend de gauche à droite, puis les mots de l'exemple s'y posent un par un, du plus banal au plus rare.
steps:
- Le poids d'un mot vaut log(5 / df), où df est le nombre de documents qui le contiennent. Plus le mot est répandu, plus son poids baisse.
- « home » et « sale » sont dans les cinq documents. Leur poids est nul : les chercher ne permet de préférer aucun document.
- « july » est dans trois documents et « new » dans deux. Ils pèsent 0,22 et 0,40 : ils commencent à trier.
- « forecast » n'est que dans un document et pèse 0,70. C'est le mot rare qui désigne un document parmi les autres.
```

BM25 descend directement de cette idée. Le score d'un fichier est la somme des IDF des mots de la requête qu'il contient, corrigée par leur fréquence et par la longueur du fichier.

## Dans du code, le mot rare est un identifiant

Dans un programme, les mots rares sont les identifiants : noms de fonctions, de variables, messages d'erreur. Un nom comme simplify_regexp n'existe que dans une poignée de fichiers, son IDF est donc très élevé. L'étude donne deux requêtes extrêmes, choisies pour l'illustration. La note utilisée est le nDCG@10, une mesure vue dans le cours : entre 0 et 1, elle vaut 1 quand les bons fichiers sont en tête des dix premiers résultats, et un bon fichier au rang 3 ne compte que pour 0,63.

```figure
file: fig-2.svg
caption: Deux requêtes extrêmes citées par l'étude, et l'avance moyenne du modèle dense selon la présence d'un mot rare
scroll: Deux requêtes apparaissent l'une sous l'autre avec leurs scores, puis la moyenne sur 604 requêtes s'affiche en bas.
steps:
- Cette requête cite une fonction par son nom. BM25 s'accroche à ce mot rare et trouve le bon fichier en premier (1,00). Le modèle dense obtient 0,33.
- Celle-ci décrit le problème en mots courants, sans mot rare commun avec le bon fichier. BM25 ne le trouve pas (0,00), le modèle dense le place en tête (1,00).
- En moyenne sur 604 requêtes, l'avance du modèle dense est de 0,22 pour le quart qui partage les mots les moins rares avec le bon fichier, et de 0,05 pour le quart qui partage les plus rares.
```

Les auteurs ont ensuite testé le remède que suggère la formule. Un modèle de langage lit la requête, sans voir le dépôt ni la solution, et écrit les identifiants probables : noms de fonctions, de modules, termes d'erreur. On les ajoute à la requête, puis on lance BM25. Sur 472 tickets triés, BM25 passe de 0,50 à 0,61, alors que le modèle dense est à 0,53.

```figure
file: fig-3.svg
caption: Score nDCG@10 de BM25, du modèle dense, puis de BM25 avec des identifiants ajoutés à la requête, sur deux lots de requêtes
scroll: Les barres grises de BM25 arrivent d'abord, les barres claires du modèle dense les dépassent, puis les barres orange passent devant.
steps:
- BM25 seul, appliqué à des fichiers entiers, obtient 0,50 sur les tickets triés et 0,45 sur les demandes de fusion de 2022.
- Le modèle dense fait mieux sur les deux lots, 0,53 et 0,57. C'est l'avance que montrent les bancs d'essai.
- On ajoute à la requête des identifiants écrits par un modèle de langage. BM25 monte à 0,61 et 0,64 et repasse devant.
```

L'ajout profite peu au modèle dense : 0,03 à 0,07 point, contre 0,12 à 0,21 pour BM25. Sur les tickets triés, BM25 enrichi dépasse nettement le modèle dense. Sur les autres lots, l'écart reste dans la marge d'erreur. Une autre expérience va dans le même sens : quand on remplace dans une requête les cinq mots les plus rares qu'elle partage avec le bon fichier, les deux méthodes s'effondrent, et le modèle dense perd entre un tiers et presque la moitié de son score. Lui aussi s'appuie sur les identifiants.

## Ce que l'IDF ne dit pas

L'IDF explique le mécanisme : une requête sans mot rare est la requête « sales home » du partiel, elle laisse tous les fichiers à égalité. Elle n'explique pas tout. Une grande part de l'écart mesuré venait d'un réglage : BM25 était appliqué à des morceaux de 1 000 caractères, comme le modèle dense, et non à des fichiers entiers. Avec des fichiers entiers, l'avance du modèle dense sur les tickets triés tombe de 0,12 à 0,03.

Requête par requête, le lien entre rareté et avance est faible (corrélation de −0,12) : la règle vaut pour des moyennes. Le test porte surtout sur dix dépôts Python. Et le remède coûte un appel à un modèle de langage par requête. Les auteurs recommandent de garder les deux méthodes et de fusionner leurs classements : sur des dépôts mis de côté, la fusion atteint 0,55, contre 0,53 pour le modèle dense seul et 0,43 pour BM25 seul. Je retiens qu'avant de comparer deux moteurs, il faut regarder quels mots contiennent les requêtes.

## Sources

- [Embeddings vs. Grep: Rethinking the Dense Advantage in Code Search, arXiv:2611.20455, 16 novembre 2026](https://arxiv.org/abs/2611.20455)
- [Texte intégral de l'étude (version HTML)](https://arxiv.org/html/2611.20455v1)
