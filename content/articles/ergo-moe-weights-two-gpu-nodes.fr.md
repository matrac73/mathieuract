---
title: "Ergo, le modèle ouvert d'Amazon, ne tient pas sur huit GPU"
summary: "Amazon publie Ergo, 1 100 milliards de paramètres dont 55 actifs par token. Le calcul de mémoire et de bande passante du cours CS336 et la méthode de la documentation vLLM montrent pourquoi il faut deux nœuds de huit GPU pour le servir."
hook: "Le modèle ouvert d'Amazon ne se sert que d'un vingtième de lui-même pour chaque mot, mais il faut le garder en entier en mémoire : au moins seize cartes graphiques reliées entre elles pour le faire tourner."
category: "perspective"
date: "2026-12-01"
written: "2026-12"
readingMinutes: 6
course: "Inférence et serving de LLM"
courseSlug: "inference-et-serving-de-llm"
news:
  title: "Introducing Amazon Ergo"
  source: "Amazon"
  url: "https://aboutamazon.com/amazon-ergo"
  date: "2026-12-01"
---

## Ce qui s'est passé

Le 1er décembre 2026, Amazon a publié Ergo 1.0, un modèle de langage pensé pour la programmation et les agents. Ses poids (weights), c'est-à-dire tous les nombres appris pendant l'entraînement, sont téléchargeables sur Hugging Face sous une licence qui autorise l'usage commercial. La fiche du modèle annonce 1 100 milliards de paramètres au total, mais 55 milliards seulement servent pour chaque token, grâce à une architecture en mélange d'experts (mixture of experts, MoE) : chaque couche contient 256 sous-réseaux appelés experts, dont 8 sont choisis pour chaque token, plus un expert partagé. Les poids existent en trois précisions, une technique appelée quantification (quantization) qui stocke chaque nombre sur moins de bits : 2,22 To en BF16, 1,17 To en MXFP8 et 626 Go en MXFP4.

La fiche donne une commande d'une ligne, `vllm serve "Amazon-FMR/Ergo"`, sans dire sur quelle machine la lancer. C'est la question que je me suis posée, parce que le dimensionnement des GPU est une notion que j'étudie en ce moment.

## La notion : la mémoire suit le total, le temps suit les octets lus

Deux documents donnent les outils. La leçon 10 du cours CS336 de Stanford (2026), consacrée à l'inférence, montre que la génération token par token, la phase de décodage (decode), est limitée par la mémoire (memory-bound). À chaque pas, le GPU relit les poids et le cache KV (KV cache, les clés et valeurs gardées pour les tokens déjà vus), et fait très peu de calcul par octet lu. Le cours en tire une formule : latence d'un pas ≈ octets lus ÷ bande passante mémoire (memory bandwidth). Son exemple de matériel est le H100 : 80 Go de mémoire, 3,35 To/s de bande passante.

La documentation de vLLM, le moteur de service que cite la fiche d'Ergo, donne la marche à suivre quand le modèle ne tient pas. Un seul GPU si le modèle y tient. Sinon, le parallélisme tensoriel (tensor parallelism), qui coupe chaque couche en tranches réparties sur les GPU d'un même nœud (node, un serveur). Si un nœud ne suffit pas, on ajoute le parallélisme en pipeline (pipeline parallelism), qui répartit les couches entre nœuds ; son exemple est tensor_parallel_size=8 et pipeline_parallel_size=2 pour deux nœuds de huit GPU. Pour les MoE, elle propose en plus le parallélisme d'experts (expert parallelism), qui place des experts différents sur des GPU différents.

## Ce que cela fait comprendre d'Ergo

La mémoire des poids vaut le nombre total de paramètres fois le nombre d'octets par paramètre : 1 100 milliards × 2 octets = 2,2 To en BF16, × 1 octet = 1,1 To sur 8 bits, × 0,5 octet = 550 Go sur 4 bits. Les fichiers publiés sont un peu plus gros. Même le plus léger, 626 Go, représente 626 ÷ 80 ≈ 7,8 H100. Un nœud de huit offre 640 Go : il resterait 14 Go, moins de 2 Go par GPU pour le cache KV et les calculs intermédiaires. Ergo ne tourne donc pas sur un nœud de huit H100 ; il en faut deux.

```figure
file: fig-1.svg
caption: La mémoire des poids d'Ergo dans ses trois précisions, comparée à un et deux nœuds de huit GPU de 80 Go
scroll: Les barres de mémoire apparaissent de la plus longue à la plus courte, puis deux seuils verticaux marquent la capacité d'un et de deux nœuds.
steps:
- En BF16, deux octets par paramètre, les 1 100 milliards de paramètres d'Ergo pèsent 2 220 Go, soit 28 GPU de 80 Go (la case orange).
- Sur 8 puis 4 bits, ils tombent à 1 170 Go puis 626 Go. Il faut encore 15 puis 8 GPU rien que pour les poids.
- Un nœud de huit GPU offre 640 Go. En MXFP4, il resterait 14 Go pour tout le reste : le modèle ne tourne pas.
- Avec deux nœuds, soit 1 280 Go, il reste 654 Go pour le cache KV des conversations en cours.
```

Pourquoi compter les 1 100 milliards et non les 55 ? Parce que les experts choisis changent d'un token à l'autre. Supposons le routage uniforme et indépendant (c'est mon hypothèse, la fiche n'en dit rien). Un token donné ignore un expert donné avec la probabilité 1 − 8/256 = 31/32, et un lot (batch) de B tokens décodés ensemble l'ignore avec la probabilité (31/32)^B. La part des experts à lire à chaque pas vaut donc f(B) = 1 − (31/32)^B. Pour un seul utilisateur, f ≈ 3 %. Pour 64 requêtes servies ensemble, (31/32)^64 ≈ e^(−2,03) ≈ 0,13, donc f ≈ 87 %.

```figure
file: fig-2.svg
caption: La part des experts lus à chaque pas de décodage selon le nombre de requêtes servies ensemble, avec un routage supposé uniforme
scroll: Un point apparaît près de l'origine, la courbe monte vite puis s'aplatit, un repère se fixe à 64 requêtes, puis la ligne des 100 % s'allume.
steps:
- Avec une seule requête, un token active 8 experts sur 256 par couche : on lit 3 % des experts.
- Avec B requêtes décodées ensemble, la part lue suit f(B) = 1 − (31/32)^B si le routage est uniforme.
- À 64 requêtes, 87 % des experts sont déjà lus à chaque pas.
- Le mélange d'experts réduit le calcul, pas la mémoire : les 626 Go doivent rester chargés.
```

Le mélange d'experts économise donc du calcul et des octets lus quand le lot est petit, pas de la mémoire. Avec un seul utilisateur, un pas lit au moins 55 milliards × 0,5 octet ≈ 27,5 Go. Sur la bande passante d'un H100, cela prend 27,5 ÷ 3 350 ≈ 8,2 ms, soit environ 120 tokens par seconde au mieux, contre 550 ÷ 3,35 ≈ 164 ms par token si les 1 100 milliards étaient tous actifs. Amazon annonce plus de 400 tokens par seconde sur Bedrock, son service hébergé, qui tourne sur ses propres puces Trainium3 : 2,5 ms par token, donc 27,5 Go ÷ 2,5 ms = 11 To/s, la bande passante de plus de trois H100 pour une seule conversation. Avec 64 requêtes, presque tout le modèle est relu à chaque pas : sur seize H100, 626 Go ÷ (16 × 3,35 To/s) ≈ 11,7 ms par pas, soit environ 5 500 tokens par seconde au total et 85 par requête, avant de compter le cache KV et les échanges entre GPU.

```figure
file: fig-3.svg
caption: Comment vLLM répartit Ergo sur seize GPU, en combinant trois formes de parallélisme
scroll: Un GPU seul s'efface, un premier nœud de huit GPU apparaît, un second nœud s'ajoute dessous, puis chaque GPU reçoit sa part d'experts.
steps:
- Un GPU de 80 Go ne peut pas recevoir 626 Go de poids.
- Dans un nœud, le parallélisme tensoriel coupe chaque couche en huit tranches, une par GPU.
- Un second nœud prend l'autre moitié des couches : c'est le parallélisme en pipeline, et les activations passent par le réseau.
- Dans les couches d'experts, vLLM répartit les 256 experts entre les huit GPU du nœud : 32 par GPU.
```

## Ce que la notion ne dit pas

La fiche d'Ergo ne donne ni le nombre de couches, ni le nombre de têtes de clés et de valeurs, ni leur dimension. Sans ces trois chiffres, je ne peux pas dire combien de conversations longues tiennent dans les 654 Go restants, alors que c'est la vraie limite du service : la fiche annonce un contexte d'un million de tokens. Mes débits sont des plafonds. Le cours CS336 suppose que calcul et transferts se superposent parfaitement, et la documentation vLLM prévient que le parallélisme tensoriel ajoute une synchronisation coûteuse et qu'entre nœuds il réclame un réseau rapide comme InfiniBand. Enfin, le routage réel n'est sans doute pas uniforme : si quelques experts sont très demandés, la part lue monte moins vite, mais les GPU qui les portent deviennent des goulots.

## La question à se poser

*Comment servir un modèle qui ne tient pas sur un seul GPU ?*

Je commence par compter : mémoire des poids = paramètres totaux × octets par paramètre, plus le cache KV, et pour un MoE c'est bien le total qui compte, puisqu'à 64 requêtes on lit déjà 87 % des experts à chaque pas. Ergo en MXFP4 pèse 626 Go, soit 7,8 GPU de 80 Go avant le moindre cache. Si le modèle tient dans un nœud, je coupe chaque couche entre ses GPU par parallélisme tensoriel, qui demande des liens rapides parce que les GPU se synchronisent à chaque couche. Sinon, j'ajoute du parallélisme en pipeline entre nœuds, comme le recommande vLLM avec tensor_parallel_size=8 et pipeline_parallel_size=2 sur deux nœuds de huit, ce qui laisse 654 Go au cache KV ; pour un MoE, j'active en plus le parallélisme d'experts, 32 experts par GPU. Avant d'ajouter des machines, je regarde la quantification, qui fait passer Ergo de 2,22 To et au moins 28 GPU en BF16 à 626 Go et 16 GPU en MXFP4, puis je mesure le débit réel, car mes chiffres de bande passante sont des plafonds.

## Sources

- [Introducing Amazon Ergo, Amazon, 1er décembre 2026](https://aboutamazon.com/amazon-ergo)
- [Fiche du modèle Amazon-FMR/Ergo, Hugging Face, 1er décembre 2026](https://huggingface.co/Amazon-FMR/Ergo)
- [AWS AI Service Card : Amazon Ergo, Amazon Web Services, 2026](https://docs.aws.amazon.com/ai/responsible-ai/amazon-ergo/overview.html)
- [Amazon's open-weight 1.1T Ergo model beats GPT-5.5 by 18% in coding, Interesting Engineering, 1er décembre 2026](https://interestingengineering.com/ai-robotics/amazon-ergo-1-1-trillion-parameter-open-model)
- [Documentation vLLM : démarrage, serveur, optimisation et parallélisme, projet vLLM](https://docs.vllm.ai/)
- [Stanford CS336, leçon 10 : inférence, 2026](https://cs336.stanford.edu/)
