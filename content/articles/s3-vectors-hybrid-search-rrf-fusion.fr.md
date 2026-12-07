---
title: "S3 Vectors passe à la recherche hybride : ce que la fusion RRF calcule vraiment"
summary: "Amazon S3 Vectors combine désormais recherche vectorielle et BM25, fusionnées par RRF. La formule de fusion, un calcul de seuil, et la méthode pour diagnostiquer un RAG qui répond faux."
hook: "Un assistant d'IA retrouve mieux le bon document s'il cherche à la fois par le sens et par les mots exacts, puis réunit les deux classements : Amazon vient d'intégrer cette méthode à son stockage S3."
category: "perspective"
date: "2026-11-16"
written: "2026-11"
readingMinutes: 6
course: "RAG en production"
courseSlug: "rag-en-production"
news:
  title: "Amazon S3 Vectors now supports hybrid search combining vector and full text for more relevant search results"
  source: "Amazon Web Services"
  url: "https://aws.amazon.com/about-aws/whats-new/2026/11/s3-vectors-hybrid-search"
  date: "2026-11-16"
---

## Ce qui s'est passé

Le 16 novembre 2026, AWS a ajouté la recherche hybride (hybrid search) à S3 Vectors, son service de stockage de vecteurs. On écrit le texte d'un passage comme champ de métadonnées à côté de son vecteur, le service l'indexe pour la recherche plein texte, et une seule requête `QueryVectors` peut porter à la fois un vecteur et un texte. Le service lance alors les deux recherches, fusionne les deux classements et renvoie une seule liste de K résultats. AWS annonce moins d'une seconde pour une requête occasionnelle et de l'ordre de 100 ms pour des requêtes fréquentes.

C'est exactement l'étage de recherche d'un RAG (retrieval-augmented generation, génération augmentée par la recherche) : avant de répondre, le modèle reçoit les passages que l'on a retrouvés pour lui. C'est une notion que j'étudie en ce moment, et l'annonce reprend le montage décrit dans le guide FDE 101 (dépôt GitHub d'ajaypv, 2026), dans sa leçon sur le RAG et son « Production RAG handbook ».

## Deux classements, une fusion par les rangs

Le guide présente deux bibliothécaires. Le premier cherche les mots que l'on a employés : c'est BM25 (Best Matching 25). À l'ingestion, le moteur découpe le texte en termes et construit un index inversé (inverted index), qui associe chaque terme aux passages qui le contiennent. Le score d'un passage D pour une requête q est une somme sur les termes de la requête :

BM25(q, D) = Σ IDF(terme) × f × (k1 + 1) / (f + k1 × (1 − b + b × longueur / longueur moyenne))

où f est le nombre d'occurrences du terme dans le passage, IDF donne plus de poids aux termes rares, k1 règle la vitesse à laquelle les répétitions cessent de compter et b corrige l'effet de la longueur. Un code comme `ERR-1047`, présent dans un seul passage, pèse donc bien plus que le mot « erreur ».

Le second bibliothécaire cherche par le sens : un modèle d'embedding transforme chaque passage en vecteur, et l'on retrouve les vecteurs voisins de celui de la question. Il relie « payer ma chambre » à « hébergement à l'hôtel », mais il peut affaiblir un identifiant exact.

Les deux scores ne sont pas sur la même échelle. La fusion par rangs réciproques (Reciprocal Rank Fusion, RRF) les ignore et ne garde que les positions :

RRF(document) = Σ sur les listes de 1 / (constante + rang), avec une constante usuelle de 60.

Dans l'exemple du guide, la règle d'éligibilité à l'hôtel est deuxième en BM25 et première en vectoriel : 1/62 + 1/61 ≈ 0,0325. Le formulaire de remboursement, premier d'une seule liste, reçoit 1/61 ≈ 0,0164. La règle passe devant.

```figure
file: fig-1.svg
caption: La fusion RRF additionne des parts calculées sur les rangs, pas sur les scores
scroll: Les deux classements apparaissent l'un après l'autre, chaque rang reçoit sa part, puis la liste fusionnée se forme à droite.
steps:
- BM25 classe les passages d'après les mots de la question. Le formulaire arrive premier, la règle sur l'hôtel deuxième.
- La recherche vectorielle classe d'après le sens. Ici, la règle sur l'hôtel est première.
- Chaque position reçoit une part égale à 1 / (60 + rang). Les scores d'origine, qui ne sont pas comparables, ne servent plus.
- On additionne les parts. La règle, présente dans les deux listes, obtient 1/62 + 1/61 ≈ 0,0325 et passe devant le formulaire à 0,0164.
```

## Ce que la constante 60 implique

La courbe 1 / (60 + r) est très plate : le premier rang vaut 0,0164, le cinquantième encore 0,0091. La conséquence se calcule. Un passage classé au même rang r dans les deux listes obtient 2 / (60 + r). Il dépasse un passage premier d'une seule liste dès que 2 / (60 + r) > 1/61, soit 60 + r < 122, soit r < 62. Dixième des deux côtés, on obtient 2/70 ≈ 0,0286, presque le double de 0,0164.

```figure
file: fig-2.svg
caption: Avec une constante de 60, être moyen dans les deux listes bat être premier dans une seule
scroll: La courbe d'une liste se trace, un trait repère le score du premier, puis la courbe des deux listes vient le croiser au rang 62.
steps:
- Dans une liste, un passage au rang r reçoit 1 / (60 + r). La courbe descend lentement, de 0,0164 au rang 1 à 0,0063 au rang 100.
- Un passage premier d'une seule liste, et absent de l'autre, s'arrête donc à 1/61 ≈ 0,0164.
- Un passage au même rang r dans les deux listes reçoit le double, 2 / (60 + r).
- Les deux valeurs se croisent en r = 62. Tout passage mieux classé que 62e des deux côtés passe devant le premier d'une seule liste.
```

Pour un RAG, cela dessine un cas d'échec précis. Je demande « code erreur E1234 du contrôleur ». BM25 place en tête le seul passage qui contient `E1234`. Si la recherche vectorielle ne le voit pas, il garde 0,0164. Or beaucoup de passages parlent de contrôleurs et d'erreurs sans contenir le code : ils figurent dans les deux listes. S'il en existe dix classés avant le rang 62 des deux côtés, le bon passage sort d'un top 10. RRF récompense le consensus, il ne lit pas les textes ; le guide le dit en une phrase : « RRF does not understand the passages. »

Trois parades existent. Demander plus de candidats puis les confier à un reranker (un modèle qui lit la question et chaque passage ensemble), qui ne peut toutefois pas rattraper un passage jamais récupéré. Appliquer sa propre fusion : la documentation d'AWS prévoit de lancer les deux requêtes séparément et de récupérer les scores. Enfin vérifier l'analyseur : celui par défaut coupe aux frontières de mots, retire la plupart de la ponctuation et met en minuscules, ce qui peut changer la façon dont un identifiant à tiret est découpé. Les pages d'AWS que j'ai lues ne donnent ni la constante de RRF ni le nombre de candidats tirés de chaque branche.

L'annonce ne dit pas non plus si l'hybride améliore un corpus donné. AWS annonce plus de 90 % de rappel moyen pour sa recherche vectorielle approchée, et recommande de tester sur ses propres données. Le guide dit la même chose : on ne garde l'étage que si un jeu étiqueté montre un gain.

## La question à se poser

*Le RAG répond faux alors que le bon passage existe : comment diagnostiquer ?*

Je pars de la source et j'avance étage par étage, car le premier artefact cassé désigne le composant à corriger. Je mesure d'abord le recall@k sur des questions étiquetées : si deux passages sont pertinents et qu'un seul figure dans le top 3, recall@3 = 1/2 = 0,5. Si le bon passage n'est pas dans les candidats, ce n'est pas un problème de prompt : je compare BM25 seul, vectoriel seul et hybride, par segment (identifiant exact, paraphrase), et je regarde son rang dans chaque branche. Un passage premier en BM25 mais absent du vectoriel plafonne à 1/61 ≈ 0,0164 et peut être écarté par des passages classés dans les deux listes avant le rang 62. S'il est bien dans les candidats, je vérifie que le reranker ou la troncature du contexte ne l'ont pas retiré. S'il est dans le contexte final, le défaut est dans la génération, et je mesure la fidélité de la réponse au contexte.

```figure
file: fig-3.svg
caption: Diagnostiquer une réponse fausse en commençant par la recherche
scroll: La chaîne du RAG reste en haut, puis la question sur le passage récupéré apparaît et ses deux issues se déploient.
steps:
- La chaîne va de la question aux candidats, au contexte final, puis à la réponse. La réponse est fausse alors que le bon passage existe.
- Première vérification, le bon passage figure-t-il parmi les candidats ? C'est ce que mesure le recall@k sur des questions étiquetées.
- S'il n'y est pas, le défaut est dans la recherche. On teste BM25 seul, les vecteurs seuls, puis l'hybride, et l'on regarde son rang dans chacun.
- S'il y est, on regarde en aval. Le contexte a-t-il été tronqué, et la réponse est-elle fidèle au contexte fourni ?
```

## Sources

- [AWS, « Amazon S3 Vectors now supports hybrid search » (16 novembre 2026)](https://aws.amazon.com/about-aws/whats-new/2026/11/s3-vectors-hybrid-search)
- [AWS, documentation « Hybrid search with Amazon S3 Vectors »](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-hybrid-search.html)
- [AWS, documentation « Querying with full-text and vector search »](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-querying-full-text-and-vector-search.html)
- [AWS, documentation « Configuring full-text search »](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-configuring-full-text-search.html)
- [FDE 101, leçon RAG et « Production RAG handbook » (ajaypv, 2026)](https://github.com/ajaypv/fde101)
