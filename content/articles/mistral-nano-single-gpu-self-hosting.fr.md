---
title: "Mistral 5 Nano tient sur un seul GPU, mais l'API reste moins chère"
summary: "Le nouveau modèle open-weight de Mistral tient sur une seule H100 grâce au format MXFP4. Il rend l'hébergement sur site simple, mais une API reste moins chère : on garde ses poids chez soi pour maîtriser ses données."
hook: "Le nouveau modèle de Mistral tient sur une seule carte graphique : l'héberger chez soi devient simple, mais pas moins cher, et on le fait pour garder ses données, pas pour économiser."
category: "perspective"
date: "2026-12-17"
written: "2026-12"
readingMinutes: 6
course: "Déploiement on-prem et souveraineté"
courseSlug: "deploiement-on-prem-et-souverainete"
news:
  title: "Mistral 5 : Nano et Flash, deux modèles open-weight en préversion"
  source: "Mistral AI"
  url: "https://mistral.ai/news/mistral-5"
  date: "2026-12-17"
---

Le 17 décembre 2026, Mistral AI a publié en préversion deux modèles dont les poids sont téléchargeables (des modèles *open-weight*) : Mistral 5 Flash et Mistral 5 Nano. Ce sont des mélanges d'experts (*mixture of experts*), où seule une partie du réseau travaille pour chaque token. Nano compte 95,2 milliards de paramètres, dont 6,7 milliards actifs par token, et Flash 422 milliards, dont 24 milliards actifs. Selon la fiche du modèle sur Hugging Face, Nano se sert sur une seule carte NVIDIA H100 ou H200 avec une version de vLLM maintenue par Mistral, alors que Flash demande huit H100. Pierre Stock, chez Mistral, a résumé la demande auprès de TechCrunch : la plupart des clients veulent le modèle sur site, pour que leurs données et leur propriété intellectuelle restent chez eux.

## Ce qu'une API ne garantit pas

J'étudie en ce moment le déploiement d'un modèle open-weight dans un environnement que le client contrôle, par opposition à une API hébergée. La documentation de Mistral (*Deployment*, *Regional inference*, *Output marking*, docs.mistral.ai, 2026) décrit précisément ce qui sépare les deux. Son inférence régionale (*regional inference*) fait exécuter les requêtes dans des centres de données de l'Union européenne, au prix de liste multiplié par 1,1. La même page précise que l'option « ne fournit pas de stockage régional pour toutes les données du plan de contrôle » (*control plane*) : configuration du compte, clés d'API, facturation et gestion des accès peuvent être traitées ailleurs. Les fonctions qui gardent un état (agents, traitement par lots, API de fichiers) n'y sont pas disponibles.

L'auto-hébergement (*self-deployment*) déplace la frontière. Les poids sont téléchargés une fois, l'inférence tourne sur vLLM, et les clés comme les journaux d'audit restent dans le réseau du client. En échange, tout ce que l'API faisait lui revient. La documentation donne un exemple net : le marquage des textes générés, exigé par l'article 50(2) de l'AI Act, est « une propriété du moteur d'inférence, pas du modèle ». En auto-hébergement, il faut l'activer dans vLLM et signer avec un certificat de sa propre autorité.

```figure
file: fig-1.svg
caption: Où s'exécutent le calcul et le plan de contrôle, selon le mode d'accès
scroll: Les trois colonnes se remplissent l'une après l'autre, et ce qui sort du réseau du client se réduit.
steps:
- Par l'API globale, l'application envoie ses requêtes chez Mistral, qui ne s'engage pas sur le lieu du calcul.
- L'endpoint européen, facturé 1,1 fois le prix de liste, fait calculer en UE. Mais clés, facturation et gestion des accès ne sont pas forcément stockées dans la région.
- En auto-hébergement, les poids sont téléchargés une seule fois. Inférence, clés et journal d'audit restent dans le réseau du client, qui doit aussi les exploiter.
```

## Pourquoi une seule carte suffit

Ce qui rend Nano intéressant sur site, c'est sa taille en mémoire. En BF16, chaque paramètre occupe 2 octets : 95,2 × 2 = 190,4 Go, soit au moins trois H100 de 80 Go. Les poids sont publiés en MXFP4, un format que la documentation de Hugging Face Transformers classe parmi les formats à micro-échelle (*microscaling*) : des blocs de 32 valeurs codées sur 4 bits, avec une échelle de 8 bits par bloc, restreinte aux puissances de deux. Cela fait 4 + 8/32 = 4,25 bits par poids, donc 95,2 × 4,25 / 8 ≈ 50,6 Go. Le fichier publié pèse 63,3 Go selon VentureBeat, car une partie du modèle reste dans une précision plus élevée. Sur une H100, il reste 80 − 63,3 = 16,7 Go pour le cache des clés et des valeurs (*KV cache*) et les activations.

```figure
file: fig-2.svg
caption: Mémoire occupée par les poids de Nano, comparée à la capacité des H100
scroll: Les barres s'allongent ou raccourcissent selon le format, et la dernière laisse une marge libre sous la limite d'une carte.
steps:
- En BF16, 2 octets par paramètre donnent 95,2 × 2 = 190,4 Go, soit au moins trois H100 de 80 Go.
- En MXFP4, chaque poids prend 4 bits, plus une échelle de 8 bits partagée par 32 valeurs : 4,25 bits, soit environ 50,6 Go.
- Le fichier publié pèse 63,3 Go, car une partie reste en précision plus haute. Il tient sur une H100 et laisse 16,7 Go pour le cache et les activations.
```

Une seule carte, c'est un serveur et non une grappe. On n'a pas besoin de découper le modèle entre plusieurs GPU (*tensor parallelism*). Sur Kubernetes, on obtient un pod vLLM par carte, et la haute disponibilité commence avec une deuxième carte.

## Une seule carte, mais pas une économie

Reste le coût. Par l'API, Nano coûte 0,105 $ par million de tokens en entrée et 0,30 $ en sortie (VentureBeat). Pour quatre tokens lus pour un écrit, le prix moyen vaut (4 × 0,105 + 0,30) / 5 = 0,144 $ par million. Pour le matériel, je prends comme ordre de grandeur la location d'une H100 SXM chez Lambda, à 4,89 $ de l'heure, soit 4,89 × 730 ≈ 3 570 $ par mois. L'API ne coûte plus cher que la carte qu'au-delà de 3 570 / 0,144 ≈ 24,8 milliards de tokens par mois. Un mois comptant 2,63 millions de secondes, cela représente environ 9 400 tokens par seconde, jour et nuit. Avec une deuxième carte pour la haute disponibilité, le seuil double : 49,6 milliards. Prenons maintenant 2 000 utilisateurs qui envoient chacun 50 requêtes de 3 000 tokens par jour : 2 000 × 50 × 3 000 × 30 = 9 milliards de tokens par mois, soit 1 296 $ par l'API. C'est 2,8 fois moins qu'une carte, et 5,5 fois moins que deux.

```figure
file: fig-3.svg
caption: Coût mensuel de Nano par l'API et sur des H100 louées, selon le volume
scroll: La droite de l'API monte avec le volume, les paliers des cartes restent plats, et les points de croisement s'affichent l'un après l'autre.
steps:
- Par l'API, le coût suit le volume : 0,144 $ par million de tokens, pour quatre tokens lus pour un écrit.
- Une H100 louée 4,89 $ de l'heure coûte 3 570 $ par mois, quel que soit le trafic. L'API ne la dépasse qu'au-delà de 24,8 milliards de tokens par mois, soit 9 400 tokens par seconde en continu.
- Avec une deuxième carte pour la haute disponibilité, le palier monte à 7 140 $ et le seuil à 49,6 milliards de tokens.
- Avec 2 000 utilisateurs, 50 requêtes de 3 000 tokens par jour, on reste à 9 milliards de tokens par mois, soit 1 296 $ par l'API.
```

## La question à se poser

*Pourquoi un modèle open-weight plutôt qu'une API, pour ce client ?*

Pas pour le prix : à 0,144 $ par million de tokens, Nano par l'API reste moins cher qu'une seule H100 louée tant que le trafic reste sous 24,8 milliards de tokens par mois, soit environ 9 400 tokens par seconde en continu. La vraie raison, c'est le périmètre. Même par l'endpoint européen facturé 1,1 fois, le plan de contrôle (clés, facturation, accès) n'est pas garanti dans la région, et les fonctions à état n'y existent pas. Avec les poids chez lui, le client ne laisse sortir aucune requête de son réseau, ne change de version que quand il le décide, et aucun fournisseur ne peut lui couper l'accès. Nano rend ce choix réaliste : 63,3 Go de poids tiennent sur une carte de 80 Go, et deux cartes suffisent pour la haute disponibilité. En contrepartie, l'exploitation (supervision, journal d'audit, marquage des contenus au titre de l'AI Act) revient au client, et une entreprise de plus d'un milliard de dollars de chiffre d'affaires doit négocier une licence commerciale.

## Ce qu'il faut en retenir

Nano ne rend pas l'auto-hébergement moins cher, il le rend plus simple : un serveur au lieu d'une grappe. Mon calcul laisse de côté l'achat du matériel, le temps des équipes et le débit réel d'une H100 sur ce modèle, que je n'ai trouvé dans aucune source. Ces modèles sont aussi en préversion. Enfin, leur licence (*Mistral 5 Ecosystem Open-Weight License*) est une MIT modifiée et non une licence open source au sens strict : les hébergeurs qui vendent le modèle comme service et les grandes entreprises ont besoin d'un accord séparé. Un client qui choisit l'open-weight pour être indépendant reste donc lié à Mistral par un contrat.

## Sources

- [Mistral AI, annonce de Mistral 5 (17 décembre 2026)](https://mistral.ai/news/mistral-5)
- [Fiche du modèle NemoChonk-Nano-95B-A7B-Preview, Hugging Face](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)
- [Mistral AI, documentation : modèle Mistral 5 Nano](https://docs.mistral.ai/models/mistral-5-nano)
- [VentureBeat, « Mistral 5 surprises with Nano and Flash models… » (17 décembre 2026)](https://venturebeat.com/technology/mistral-5-surprises-with-nano-and-flash-models-that-outperform-its-prior-flagship-at-1-11-to-2-5-the-size-and-nano-runs-on-a-single-gpu)
- [TechCrunch, « Mistral takes aim at China's open AI dominance with two new models » (17 décembre 2026)](https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/)
- [Mistral AI, documentation : déploiement et auto-hébergement](https://docs.mistral.ai/inference/deployment)
- [Mistral AI, documentation : inférence régionale](https://docs.mistral.ai/inference/regional-inference)
- [Mistral AI, documentation : marquage des contenus et AI Act](https://docs.mistral.ai/resources/ai-act-output-marking)
- [Hugging Face Transformers, documentation sur la quantization](https://huggingface.co/docs/transformers/quantization/overview)
- [Lambda, tarifs des GPU à la demande](https://lambda.com/pricing)
