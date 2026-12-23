---
title: "Quatre minutes de blocage, et la sonde de santé répond que tout va bien"
summary: "Une faille corrigée dans vLLM 0.35.0 bloquait les embeddings pendant 240 secondes sans que /health ne change de réponse. Ce cas montre quoi surveiller sur un serveur de modèles : le service rendu, route par route, et pas seulement le processus."
hook: "Un serveur d'IA peut faire attendre ses utilisateurs quatre minutes pendant que son contrôle de santé dit que tout va bien : il faut surveiller le service rendu, pas seulement la machine."
category: "perspective"
date: "2026-12-08"
written: "2026-12"
readingMinutes: 6
course: "Déploiement on-prem et souveraineté"
courseSlug: "deploiement-on-prem-et-souverainete"
news:
  title: "One slow image URL sent to /pooling, no key, stalls every embedding request for minutes"
  source: "vLLM, avis de sécurité GitHub"
  url: "https://github.com/vllm-project/vllm/security/advisories/GHSA-fvgp-xmvm-6fr7"
  date: "2026-12-08"
---

Le 8 décembre 2026, le projet vLLM, un moteur libre très utilisé pour servir des modèles de langage sur ses propres machines, a publié la version 0.35.0 et une série d'avis de sécurité. L'un d'eux concerne les serveurs d'embeddings, ces vecteurs qui représentent le sens d'un texte et servent à la recherche documentaire. Une seule requête, sans clé d'API, pointant vers une image hébergée sur un serveur très lent, suffisait à bloquer tous les autres utilisateurs. Dans le test publié sur la version 0.34.0, deux requêtes honnêtes ont attendu 240,6 s et 202,6 s. Pendant tout ce temps, le contrôle de santé a répondu 200, le code qui signifie « tout va bien ».

## Un seul ouvrier devant le GPU

Avant d'atteindre le modèle, une requête d'embedding est préparée par un petit groupe de fils d'exécution (*thread pool*), qui n'en compte qu'un par défaut. C'est lui qui téléchargeait l'image, avant même de vérifier que le modèle accepte les images. Le délai maximal (*timeout*) de 5 s portait sur chaque lecture, pas sur le total : un serveur qui envoie un octet toutes les 4 s ne le déclenche jamais. Un serveur muet coûte moins, mais il coûte : trois tentatives de 5, 20 et 80 s et deux pauses de 1 et 4 s, soit 5 + 20 + 80 + 1 + 4 = 110 s par requête.

```figure
file: fig-1.svg
caption: Où les requêtes d'embedding restent coincées, et pourquoi la sonde ne le voit pas
scroll: L'ouvrier unique se fait occuper, la file se forme devant lui, et la sonde passe à côté par un autre chemin.
steps:
- En temps normal, chaque requête passe par l'étape de préparation puis par le GPU. Une requête honnête prend quelques centièmes de seconde.
- Une requête pointe vers une image très lente. L'unique ouvrier attend le téléchargement, et plus rien n'arrive au GPU.
- Les requêtes suivantes s'empilent devant lui. L'une d'elles a attendu 240,6 s dans le test publié.
- La sonde de santé interroge /health, qui ne passe pas par cet ouvrier. Elle reçoit 200 pendant toute la durée du blocage.
```

## Ce que mesure vraiment une sonde

J'étudie en ce moment la supervision d'un modèle déployé chez un client. Le chapitre « LLMOps, from one trace to a safer release » du guide FDE 101 (ajaypv, 2026) définit une métrique (*metric*) par la question à laquelle elle répond : comment le système se comporte-t-il dans le temps ? Il range les signaux en cinq groupes : qualité, fiabilité, performance, coût, sécurité. Il demande des latences par étape, en p50, p95 et p99 (le p95 est la durée que 95 % des requêtes ne dépassent pas), et un découpage par route, car une moyenne globale peut cacher une partie en panne.

La sonde `/health` ne fait rien de tout cela. La documentation de vLLM le dit : elle vérifie seulement que les processus du serveur sont vivants. Or Kubernetes, qui gère les conteneurs, s'en sert pour décider d'un redémarrage (*liveness probe*). Par défaut, il l'interroge toutes les 10 s, attend 1 s au plus et redémarre le conteneur après 3 échecs de suite.

Un second avis du même jour montre l'erreur inverse. Une requête d'environ 1 Mio envoyée à certains modèles de reclassement (*rerankers*) bloquait la boucle d'événements (*event loop*), le fil unique qui répond à toutes les requêtes HTTP. Cette fois, `/health` a attendu 36,46 s, puis le serveur s'est remis seul. Avec les réglages par défaut, je calcule que le troisième échec tombe au plus tard à 3 × 10 + 1 = 31 s : Kubernetes tuerait le conteneur quelques secondes avant sa guérison, et il faudrait recharger le modèle.

```figure
file: fig-2.svg
caption: Deux blocages, et ce que voit une sonde interrogée toutes les 10 secondes
scroll: Le long blocage s'affiche avec une rangée de réponses normales, puis le court blocage avec trois échecs de suite.
steps:
- Premier avis, les embeddings sont bloqués pendant 240,6 s.
- La sonde répond 200 à chaque passage. Kubernetes ne fait rien, et personne n'est prévenu.
- Second avis, le reranker est bloqué 36,5 s, soit 6,6 fois moins longtemps.
- Ici la sonde échoue trois fois de suite. Avec les réglages par défaut, le conteneur est redémarré au plus tard à 31 s, juste avant de se remettre seul.
```

## L'alerte qui aurait sonné

Les métriques de vLLM ont elles aussi un angle mort. Sa documentation indique que la latence de bout en bout est enregistrée quand la requête se termine, et que le temps de file démarre quand le moteur la reçoit. J'en déduis, sans l'avoir testé, qu'une requête coincée avant le moteur n'apparaît ni dans la latence ni dans la file, tant que dure le blocage.

Il faut donc compter ce qui n'est pas fini. La loi de Little (*Little's law*) relie le nombre de requêtes en cours L, le débit d'arrivée λ et le temps passé W : L = λ × W. Prenons 5 requêtes par seconde (mon hypothèse) et 0,05 s chacune : L = 0,25. Si plus rien ne sort, L augmente de 5 par seconde. Un seuil à 50, soit 200 fois la normale, est franchi en 10 s. À 240 s, 1 200 requêtes attendent.

```figure
file: fig-3.svg
caption: Requêtes en cours pendant le blocage, pour 5 arrivées par seconde, et instant où chaque signal réagit
scroll: La droite des requêtes en attente monte, puis les signaux s'affichent, du plus tardif au plus précoce.
steps:
- Rien ne sort et 5 requêtes arrivent chaque seconde. Après 240 s, environ 1 200 requêtes attendent.
- La latence n'est enregistrée qu'à la fin de la requête. Cette métrique montre le problème quand il est terminé.
- Une vraie requête de test toutes les 15 s, avec 5 s de délai maximal, échoue deux fois de suite en 35 s au plus.
- Le nombre de requêtes en cours, compté à la passerelle, franchit le seuil de 50 au bout de 10 s.
```

## La question à se poser

*Que surveiller en production, et avec quelles alertes ?*

D'abord le service rendu, route par route : une vraie requête d'embedding et une vraie génération toutes les 15 s, avec 5 s de délai maximal et une alerte après deux échecs, ce qui borne la détection à 15 + 15 + 5 = 35 s. Ensuite la saturation : requêtes en cours comptées à la passerelle, requêtes en attente et occupation du cache KV dans vLLM, avec un seuil tiré de L = λ × W. Puis la performance, en p95 et par étape : temps jusqu'au premier token (TTFT) et temps entre deux tokens, comparés à leur niveau habituel. J'ajoute les erreurs et les redémarrages, car un autre avis du 8 décembre décrit une requête de 180 octets qui fait tuer le serveur par manque de mémoire, dans un conteneur de 6 Gio. La qualité se suit à part, sur un échantillon noté, parce qu'aucune mesure de latence ne la révèle. Enfin, je règle l'urgence sur un budget d'erreur (*error budget*) : 99,9 % de disponibilité sur 30 jours autorisent 43,2 minutes d'arrêt, et un seul blocage de 240,6 s en consomme 9,3 %.

## Ce que la supervision ne règle pas

Une alerte raccourcit la panne, elle ne l'empêche pas. Le correctif est la version 0.35.0, et une liste de domaines autorisés pour les images, désactivée par défaut, réduit l'exposition. Un réseau fermé n'est pas une garantie évidente : un pare-feu qui jette les paquets sans répondre pourrait ressembler au serveur muet à 110 s, ce que je n'ai pas vérifié. Mes seuils dépendent aussi d'un trafic supposé, et il faut les recalculer avec le débit réel de chaque route. Ce que je retiens tient en une règle : une sonde ne prouve que le chemin qu'elle emprunte.

## Sources

- [vLLM, avis GHSA-fvgp-xmvm-6fr7 : blocage des embeddings (8 décembre 2026)](https://github.com/vllm-project/vllm/security/advisories/GHSA-fvgp-xmvm-6fr7)
- [vLLM, avis GHSA-jpvv-4c84-3hx8 : blocage du reranker Jina (8 décembre 2026)](https://github.com/vllm-project/vllm/security/advisories/GHSA-jpvv-4c84-3hx8)
- [vLLM, avis GHSA-6gwm-4grm-wq99 : arrêt par manque de mémoire (8 décembre 2026)](https://github.com/vllm-project/vllm/security/advisories/GHSA-6gwm-4grm-wq99)
- [vLLM, notes de version](https://github.com/vllm-project/vllm/releases)
- [ajaypv, FDE 101, chapitre « LLMOps, from one trace to a safer release » (2026)](https://github.com/ajaypv/fde101)
- [vLLM, documentation : déploiement sur Kubernetes](https://docs.vllm.ai/en/latest/deployment/k8s.html)
- [vLLM, documentation : métriques de production](https://docs.vllm.ai/en/latest/usage/metrics.html)
- [vLLM, documentation : conception des métriques](https://docs.vllm.ai/en/latest/design/metrics.html)
- [Kubernetes, documentation : sondes](https://kubernetes.io/docs/concepts/workloads/pods/probes/)
