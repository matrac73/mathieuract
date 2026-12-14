---
title: "Sous-agents : le petit modèle seul coûte vingt fois moins"
summary: "OpenRouter mesure ce que rapporte un orchestrateur qui délègue la lecture à des modèles moins chers : 77 % d'économie, mais un petit modèle seul fait aussi bien pour vingt fois moins."
hook: "Faire diriger de petites IA par une grande divise la facture par quatre, mais dans le test d'OpenRouter la petite IA toute seule répond aussi bien, pour vingt fois moins cher."
category: "perspective"
date: "2026-12-09"
written: "2026-12"
readingMinutes: 5
course: "Agents et évaluation"
courseSlug: "agents-et-evaluation"
news:
  title: "Subagents: How They Work and When They Save Money"
  source: "OpenRouter"
  url: "https://openrouter.ai/blog/tutorials/subagents/"
  date: "2026-12-09"
---

Le 9 décembre, OpenRouter, un service qui donne accès aux modèles de plusieurs fournisseurs par une seule interface, a publié un tutoriel sur un outil encore en bêta : les sous-agents (subagents). Un grand modèle, l'orchestrateur, y confie la lecture de pages web à des modèles moins chers, puis rédige la réponse. Le billet chiffre le gain sur une tâche précise, et sa dernière ligne de résultats est la plus instructive : le petit modèle, sans orchestrateur, réussit la même tâche pour vingt fois moins cher.

## Ce qui a été mesuré

La tâche consiste à répondre à dix questions à réponse exacte, tirées de cinq pages de documentation, et un script corrige les réponses. Quatre montages sont comparés, trois exécutions chacun, le 19 novembre 2026 :

- Claude Sonnet 5.5 seul : 0,087 $ par tâche, 6,8 s ;
- Sonnet 5.5 qui délègue à des Claude Haiku 5.5 : 0,020 $, 14,4 s ;
- Sonnet 5.5 qui délègue à des DeepSeek V4.1 Flash : 0,017 $, 13,7 s ;
- Haiku 5.5 seul : 0,0044 $, 6,3 s.

Les quatre obtiennent dix sur dix à chaque exécution.

```figure
file: fig-1.svg
caption: Un seul modèle qui lit les cinq pages, ou un orchestrateur qui ne lit que les réponses de cinq exécutants
scroll: À gauche, un modèle reçoit les cinq pages ; à droite apparaissent l'orchestrateur et ses cinq lecteurs, puis les réponses remontent en orange.
steps:
- Montage simple. Sonnet 5.5 va chercher les cinq pages et les lit lui-même. Tout ce texte entre dans son contexte, soit 33 791 tokens en entrée.
- Montage délégué. Sonnet devient orchestrateur. Il écrit cinq descriptions de tâche, une par page, et chaque Haiku 5.5 lit sa page dans un contexte neuf.
- Seul le texte final de chaque exécutant remonte. L'orchestrateur ne lit plus que 4 118 tokens, soit 88 % de moins.
- La facture passe de 0,087 $ à 0,020 $, mais la durée double, de 6,8 s à 14,4 s, car l'orchestrateur attend ses exécutants.
```

## La notion : orchestrateur et exécutants

Ce montage est l'un des cinq schémas décrits par Anthropic dans « Building effective agents » (2024), un texte que j'étudie en ce moment. Il sépare deux familles. Un workflow est un système où les appels au modèle et aux outils suivent un chemin écrit dans le code. Un agent est un système où le modèle dirige lui-même son déroulement et son usage des outils. Le schéma orchestrateur et exécutants (orchestrator-workers) se situe entre les deux : un modèle central découpe la tâche, délègue les morceaux et synthétise les résultats. Le texte le réserve aux tâches dont on ne peut pas prévoir les sous-tâches. C'est ce qui le distingue de la parallélisation (parallelization), où le découpage est fixé d'avance.

Le texte pose surtout une règle de départ : chercher la solution la plus simple possible, et n'ajouter de la complexité que si elle améliore le résultat de façon démontrable. Il en donne la raison : un système agentique échange de la latence et du coût contre une meilleure performance sur la tâche. Cet échange se mesure, il ne se suppose pas.

## Le compte, pas à pas

Le coût d'un appel est, au premier ordre, un nombre de tokens multiplié par un prix. Sonnet 5.5 facture 2 $ par million de tokens en entrée, Haiku 5.5 en facture 0,10 $.

Sonnet seul lit 33 791 tokens : 33 791 × 2 $ / 1 000 000 ≈ 0,068 $. La lecture représente donc 78 % des 0,087 $ de la tâche.

Avec délégation, la lecture passe au tarif de Haiku : OpenRouter chiffre la part des exécutants à environ 0,0045 $. Il reste l'orchestrateur. Il ne lit plus que 4 118 tokens (0,008 $), mais il doit écrire cinq descriptions de tâche et la réponse finale, et sa part atteint environ 0,015 $. Total : 0,020 $, soit 77 % de moins. La durée, elle, double.

Haiku seul lit les mêmes 33 791 tokens : 33 791 × 0,10 $ / 1 000 000 ≈ 0,0034 $, et 0,0044 $ au total. Le rapport est de 0,087 / 0,0044 ≈ 20 avec Sonnet seul, et de 0,020 / 0,0044 ≈ 4,5 avec le montage délégué. À 10 000 tâches par jour, cela fait 870 $, 200 $ ou 44 $.

```figure
file: fig-2.svg
caption: Coût par tâche des trois montages, à score égal
scroll: Les barres de coût apparaissent une à une, de la plus longue à la plus courte, la dernière en orange.
steps:
- Sonnet seul coûte 0,087 $ par tâche. La lecture des 33 791 tokens à 2 $ le million en fait 0,068 $, soit près de quatre cinquièmes.
- En déléguant, la lecture passe à 0,10 $ le million. Les cinq exécutants Haiku coûtent environ 0,0045 $ en tout.
- L'orchestrateur reste à payer. Rédiger cinq consignes et la réponse finale lui coûte 0,015 $, soit les trois quarts des 0,020 $.
- Haiku seul fait toute la tâche pour 0,0044 $ en 6,3 s. Le score est le même, dix sur dix.
```

La règle d'Anthropic s'applique mot pour mot. La complexité ajoutée devait acheter de la performance, or le score est identique partout : elle n'achète rien, et coûte 4,5 fois plus cher et deux fois plus de temps que la solution la plus simple. De plus, les sous-tâches étaient prévisibles : cinq pages connues, une lecture par page. Une boucle écrite dans le code aurait suffi. OpenRouter le montre sans le vouloir : privé de consignes, Sonnet a tout envoyé à un seul exécutant (dix questions, cinq adresses), pour 0,016 $ et 15,0 s. Quand le modèle décide du découpage, le chemin change avec le prompt.

## Ce que le test ne dit pas

Trente réponses justes sur trente ne prouvent pas l'égalité des montages. Avec zéro échec sur n essais, la borne haute à 95 % du taux d'erreur vaut environ 3/n, soit 10 % ici, et encore, ce sont les mêmes dix questions répétées trois fois. Les questions sont des recherches de valeur dans un texte, une tâche facile pour un petit modèle. OpenRouter le dit : la délégation paie quand le modèle principal doit être grand pour planifier ou raisonner, et qu'un gros volume de lecture se trouve en dessous.

Le billet signale aussi un piège qui pèse plus que l'architecture. Une page de documentation en HTML brut faisait environ 250 000 tokens, soit 0,17 $ pour une seule question. La même page en Markdown se lisait pour moins de 0,001 $. Ce qu'un outil renvoie au modèle compte autant que le modèle qui le lit.

## La question à se poser

*Quand un agent est-il justifié plutôt qu'un workflow ?*

Un agent est justifié quand on ne peut pas prévoir le nombre d'étapes ni écrire le chemin dans le code, et quand un test montre qu'il fait mieux que la solution plus simple. Je commence donc par un seul appel, avec le plus petit modèle plausible, sur un jeu de cas corrigés automatiquement. Dans le test d'OpenRouter, ce point de départ donne dix sur dix pour 0,0044 $ et 6,3 s : il n'y a rien à améliorer, donc rien à complexifier. Si le petit modèle échouait et que le découpage restait connu d'avance, comme ici avec une page par lecteur, j'écrirais un workflow : chaînage ou parallélisation, au chemin fixe et au coût prévisible. Je ne laisserais le modèle décider du découpage que si les sous-tâches dépendent de l'entrée, en acceptant le prix mesuré : ici 4,5 fois le coût et deux fois la latence du modèle seul. Et je fixerais un budget d'étapes, car un chemin décidé par le modèle varie d'une exécution à l'autre.

## Sources

- [OpenRouter, « Subagents: How They Work and When They Save Money », 9 décembre 2026](https://openrouter.ai/blog/tutorials/subagents/)
- [Anthropic, « Building effective agents », 2024](https://www.anthropic.com/engineering/building-effective-agents)
- [Releasebot, notes de version d'OpenRouter](https://releasebot.io/updates/openrouter)
