---
title: "Un RAG qui refuse de répondre quand ses documents ont changé sans validation"
summary: "Une étude du 1er décembre 2026 fige par empreintes SHA-256 les documents qu'un expert a approuvés : la recherche ne sort plus du périmètre (0 passage hors périmètre contre 9 sur 50), mais le système s'abstient six fois sur dix. Ce que cela dit des mises à jour du corpus et des droits d'accès."
hook: "Un assistant qui répond à partir de documents doit vérifier à chaque question qu'ils n'ont pas changé depuis leur validation et que le lecteur y a droit, sinon il sert du périmé ou de l'interdit."
category: "perspective"
date: "2026-12-01"
written: "2026-12"
readingMinutes: 6
course: "RAG en production"
courseSlug: "rag-en-production"
news:
  title: "GovernRAG: Governance of Retrieval and Response Generation"
  source: "arXiv"
  url: "https://arxiv.org/abs/2612.02208"
  date: "2026-12-01"
---

## Ce qui s'est passé

Le 1er décembre 2026, Madhav Sunil et Tasneem AS, de la société Nest Digital, ont déposé sur arXiv la description de GovernRAG. Leur terrain est la maintenance industrielle : un assistant répond à des techniciens à partir de manuels, de procédures et de relevés d'inspection, selon le principe du RAG (retrieval-augmented generation, génération augmentée par la recherche), qui fournit des passages de documents au modèle avant qu'il réponde.

Leur constat : un expert valide une liste de documents le jour de la mise en service, puis les fichiers et l'index changent, et rien ne garantit que l'assistant lit encore ce qui a été validé. Ils figent donc ce périmètre dans un contrat et bloquent toute réponse dès qu'un document s'en écarte. C'est un cas concret pour une notion que j'étudie en ce moment : gérer les mises à jour du corpus et les droits d'accès.

## Ce que dit le guide : des versions, et un filtre avant la recherche

Le « Production RAG handbook » du guide FDE 101 (dépôt GitHub d'ajaypv, 2026) traite les deux sujets ensemble, dans son chapitre « Security, freshness, and operations ».

Pour les mises à jour, il donne une séquence. Chaque document porte un identifiant stable et un numéro de version. La version 8 est découpée en morceaux (chunks) et indexée avec le statut « en attente ». On contrôle les volumes, les droits et une recherche d'essai, puis on l'active. Enfin on pose une pierre tombale (tombstone) sur la version 7, c'est-à-dire qu'on la marque comme retirée, on vide les caches et on vérifie qu'aucune recherche ne la retrouve. Le guide précise qu'un document n'est supprimé que lorsqu'il a disparu des index par mots-clés, des index vectoriels et des caches.

```figure
file: fig-1.svg
caption: La séquence de mise à jour du guide : indexer à part, contrôler, activer, puis retirer l'ancienne version
scroll: La version 8 apparaît hors service sous la version 7, passe par un bloc de contrôles, monte dans la zone servie, puis la version 7 est barrée en orange.
steps:
- La version 8 est découpée et indexée à côté, avec le statut « en attente ». Les requêtes lisent toujours la version 7.
- Avant d'activer, on contrôle le nombre de morceaux, les droits d'accès portés par chacun et une recherche d'essai.
- La version 8 devient active et répond aux requêtes.
- La version 7 est retirée des index et des caches, puis on vérifie qu'aucune requête ne la retrouve.
```

Pour les droits, le guide pose une règle : « Identity and authorization belong in application code and retrieval, not in the prompt. » Chaque morceau stocke son locataire (`tenant_id`) et les groupes autorisés à le lire (ACL, access control list). La recherche reçoit ce filtre dans la requête elle-même, avec k = 30 candidats dans l'exemple du guide, et ce filtre vient de l'identité de l'appelant, jamais du modèle.

Filtrer avant plutôt qu'après change le résultat. Je prends un exemple à moi : un utilisateur a le droit de lire 10 % des morceaux. Si je cherche les 30 meilleurs sans filtre et que je trie ensuite, il m'en reste en moyenne 30 × 0,10 = 3, et les passages interdits ont déjà circulé dans le système. Avec le filtre dans la requête, j'obtiens 30 passages autorisés.

Le guide ajoute un test : un droit révoqué doit disparaître « within the promised freshness window », dans la fenêtre de fraîcheur promise. Si les droits sont recopiés dans l'index une fois par période T, une révocation attend en moyenne T / 2 et au pire T. Pour une synchronisation quotidienne : 12 heures en moyenne, 24 heures au pire.

## Ce que GovernRAG ajoute : comparer des empreintes à chaque requête

GovernRAG ramène cette fenêtre à zéro pour le contenu. Son contrat de périmètre (Knowledge-Scope Contract) est un enregistrement immuable : identifiants des documents approuvés, empreinte SHA-256 de chaque fichier source, et un manifeste de l'index calculé sur l'identité et le texte des morceaux, leur nombre, le modèle d'embedding avec sa version et sa dimension, et les réglages du découpage. Les vecteurs eux-mêmes ne sont pas hachés.

SHA-256 résume un fichier en 256 bits, soit 32 octets, et un seul caractère modifié change l'empreinte.

Avant chaque recherche, le système compare les empreintes courantes à celles du contrat. Au premier écart, le contrat est marqué périmé (stale), l'événement est journalisé et la requête est refusée jusqu'à ce qu'un expert approuve un nouveau contrat. Les anciens contrats ne sont jamais modifiés.

```figure
file: fig-2.svg
caption: Le contrôle de GovernRAG : une empreinte qui diffère suffit à bloquer la réponse
scroll: Les empreintes du jour s'alignent en face de celles du contrat, un bandeau autorise la recherche, puis une empreinte passe en orange, le bandeau devient un refus et une flèche mène à une nouvelle approbation.
steps:
- Avant chaque requête, le système recalcule l'état des sources et de l'index et le place en face du contrat approuvé.
- Si toutes les empreintes concordent, la recherche est lancée, limitée aux documents du contrat.
- La procédure B a été modifiée : son empreinte ne correspond plus. Le contrat est marqué périmé et la requête est refusée.
- Un expert relit le document modifié et approuve un nouveau contrat, version 2. L'ancien reste intact dans le journal.
```

Les conditions du contrat sont aussi des filtres de recherche, comme dans le guide : locataire, documents approuvés, empreintes égales. La recherche dense et la recherche plein texte de PostgreSQL les reçoivent toutes deux. La fusion RRF et le reranker peuvent réordonner ou écarter des candidats, pas en ajouter.

## Ce que la mesure montre, et son prix

L'essai est petit : 10 questions, 4 configurations, donc 40 requêtes. Sans contrat, la recherche dense et la recherche hybride ramènent 9 passages hors périmètre sur 50, soit 9 / 50 = 0,18, et sortent du périmètre pour 6 questions sur 10. La conformité vaut donc 4 / 10 = 0,4. Avec le périmètre figé, aucun passage hors périmètre n'est observé. Les cinq modifications simulées (fichier source, contenu de l'index, configuration d'embedding, configuration de découpage) sont toutes détectées avant la réponse.

Le prix apparaît dans l'autre moitié du système, qui vérifie chaque affirmation de la réponse et s'abstient après une tentative de correction. Sur les 10 questions, GovernRAG donne 3 réponses justes, 1 fausse et 6 abstentions. Deux abstentions sont justifiées, les questions n'ayant pas de réponse dans le périmètre. Les quatre autres portent sur des questions qui en avaient une. Le succès tombe à 0,5, ce qui correspond à (3 + 2) / 10, contre 1,0 pour les autres configurations.

```figure
file: fig-3.svg
caption: Le périmètre tient, mais le vérificateur de réponses s'abstient quatre fois de trop
scroll: Une barre montre 9 passages hors périmètre sur 50 en orange, une seconde barre n'en montre aucun, puis dix carrés détaillent les réponses de GovernRAG.
steps:
- Sans contrat, sur 10 questions, 9 des 50 passages récupérés sortent du périmètre approuvé, soit 18 %.
- Avec le contrat, sur les mêmes questions, aucun passage hors périmètre n'est observé.
- Mais GovernRAG ne donne que 3 réponses justes et 1 fausse, et s'abstient 6 fois, dont 4 sur des questions qui avaient une réponse.
```

Les auteurs donnent les limites : ni le corpus ni le code ne sont publiés, le nombre de documents n'est pas indiqué, et les résultats sont une démonstration de faisabilité. Surtout, l'empreinte prouve qu'un document n'a pas changé, pas qu'il était juste le jour où il a été approuvé. Enfin GovernRAG suppose l'authentification et l'isolation entre locataires déjà en place : il fige ce qui est lisible, il ne décide pas qui lit.

## La question à se poser

*Comment gérer les mises à jour du corpus et les droits d'accès ?*

Je traite les deux comme des données de l'index, avec une version. Chaque morceau porte un identifiant de document stable, un numéro de version, une empreinte de son contenu, son locataire et ses groupes autorisés ; une mise à jour s'indexe à part, se contrôle, s'active, puis l'ancienne version est retirée des index et des caches et je vérifie qu'aucune requête ne la retrouve. Les droits s'appliquent comme filtre dans la requête de recherche, à partir de l'identité de l'appelant : avec 10 % de morceaux lisibles, trier après coup un top 30 n'en laisse que 3 et fait circuler les 27 autres. Je m'engage sur une fenêtre de fraîcheur et je la teste : une synchronisation quotidienne laisse un droit révoqué actif 12 heures en moyenne et 24 heures au pire. Quand le contenu doit avoir été validé par un humain, je compare des empreintes SHA-256 à chaque requête, comme GovernRAG, qui détecte 5 modifications sur 5 et ramène les passages hors périmètre de 9 sur 50 à zéro. Enfin chaque trace enregistre les versions de la source, de l'index et de l'embedding, pour distinguer un modèle qui se trompe d'un système qui a servi le document de la veille.

## Sources

- [Sunil et AS, « GovernRAG: Governance of Retrieval and Response Generation », arXiv:2612.02208 (1er décembre 2026)](https://arxiv.org/abs/2612.02208)
- [Texte intégral de l'article (version HTML)](https://arxiv.org/html/2612.02208v1)
- [FDE 101, Production RAG handbook (ajaypv, 2026)](https://github.com/ajaypv/fde101)
