---
title: "TimesFM : prévoir une série que l'on n'a jamais vue"
summary: "Google présente un modèle de prévision qui prolonge une série sans réentraînement. Le cours explique pourquoi : une série courte ne contient pas assez d'information pour ajuster seule son propre modèle."
hook: "Le modèle de Google prévoit des séries de chiffres qu'il n'a jamais vues parce qu'il a appris ailleurs, sur cent milliards de points, ce qu'une courte série ne suffit pas à révéler à elle seule."
category: "perspective"
date: "2024-02-02"
written: "2024-02"
readingMinutes: 5
course: "Séries temporelles et modèles à agents (1A)"
courseSlug: "series-temporelles-et-modeles-a-agents-1a"
news:
  title: "A decoder-only foundation model for time-series forecasting"
  source: "Google Research"
  url: "https://research.google/blog/a-decoder-only-foundation-model-for-time-series-forecasting/"
  date: "2024-02-02"
---

Le 2 février 2024, deux chercheurs de Google Research, Rajat Sen et Yichen Zhou, présentent TimesFM, un modèle de prévision de séries temporelles. Une série temporelle est une suite de valeurs relevées à intervalles réguliers : des ventes par jour, un trafic par heure. Le modèle compte 200 millions de paramètres et a été entraîné sur environ 100 milliards de points, surtout des courbes d'intérêt de recherche Google Trends et des fréquentations de pages Wikipédia. On lui donne une série qu'il n'a jamais vue, sans aucun réentraînement, et il la prolonge. Les auteurs parlent de prévision « zero-shot » et annoncent une précision proche de celle de modèles entraînés spécialement sur chaque jeu de données.

## La méthode du cours : un modèle par série

Le cours enseigne la démarche inverse. Pour prévoir une série, on lui ajuste son propre modèle, en général de la famille ARMA. Un ARMA écrit la valeur d'aujourd'hui comme une combinaison des valeurs passées (la partie AR, la « mémoire ») et des chocs aléatoires récents (la partie MA). La méthode de Box-Jenkins organise le travail : on vérifie que la série est stationnaire, c'est-à-dire que sa moyenne et sa variance ne changent pas au fil du temps, on lit ses autocorrélations pour choisir la forme du modèle, puis on estime les coefficients.

L'autocorrélation au décalage h mesure à quel point la valeur d'un jour ressemble à celle d'il y a h jours. C'est la matière première de toute prévision : pour un AR(1) de coefficient ρ, le cours donne Corr(X_t, X_{t−h}) = ρ^h, et la meilleure prévision de demain vaut ρ fois la valeur d'aujourd'hui.

Tout repose donc sur des coefficients que l'on estime à partir de la série seule. Le cours consacre une section à ce que cela coûte quand la série est courte.

## Le problème des séries courtes

Le cours le dit ainsi : avec un ARMA(p, q), il faut estimer p + q paramètres, et quand le nombre T d'observations est petit, l'incertitude sur chacun est grande. Il donne aussi un ordre de grandeur. Une autocorrélation estimée sur T points fluctue par pur hasard dans une bande de ±1,96/√T. Pour T = 100, la bande vaut ±0,196, « assez large pour masquer des corrélations modérées ».

Prenons l'exemple du cours, un AR(2) de coefficients 0,5 et 0,3. L'effet direct d'avant-hier sur aujourd'hui vaut 0,3. Avec T = 50, la bande vaut ±0,28 : l'effet dépasse à peine le bruit, et son estimation tombe à l'intérieur de la bande près d'une fois sur deux. On conclut alors à tort que la série n'a qu'un jour de mémoire. Avec T = 1000, la bande tombe à ±0,06 et l'effet se voit nettement.

```figure
file: fig-1.svg
caption: La bande de hasard ±1,96/√T rétrécit lentement quand la série s'allonge
scroll: La courbe se trace, puis des repères apparaissent à 50, 1000 et 512 points
steps:
- Une autocorrélation estimée sur T points flotte au hasard dans une bande de ±1,96/√T. Pour diviser la bande par 10, il faut 100 fois plus de points.
- Avec 50 points, la bande vaut ±0,28. Un effet réel de 0,3 dépasse à peine le bruit, on le manque près d'une fois sur deux.
- Avec 1000 points, la bande tombe à ±0,06 et le même effet devient évident.
- TimesFM lit au plus 512 points d'une série. Dans cette zone, la série seule ne permet pas de fixer finement un modèle.
```

Le cours en tire une limite de principe : la longueur de la série borne la complexité du modèle que l'on peut identifier. Ajuster un modèle riche sur une série courte améliore l'accord avec le passé et dégrade la prévision.

## Ce que cent milliards de points changent

TimesFM ne lit que les 512 derniers points d'une série, et seulement 64 pour une série mensuelle, d'après l'article scientifique. À 64 points, la bande vaut ±0,25. Si le modèle devait tout déduire de cette fenêtre, il serait dans la situation du statisticien qui ajuste un ARMA sur cinq ans de chiffres mensuels.

Il n'y est pas, parce que ses 200 millions de paramètres ne sont pas estimés sur la série à prévoir. Ils ont été fixés une fois pour toutes sur d'autres séries, y compris 3 millions de séries simulées dont les auteurs décrivent la recette : des processus ARMA, des sinusoïdes pour les saisons, des tendances par morceaux. Face à une série nouvelle, le modèle n'a plus à estimer des coefficients. Il doit reconnaître à quelle forme déjà rencontrée ressemblent les points qu'on lui montre, puis la prolonger. Le manque d'information d'une série courte est compensé par ce que des millions d'autres séries ont appris au modèle sur ce qui est plausible.

```figure
file: fig-2.svg
caption: Deux façons de prévoir, un modèle par série ou un modèle pour toutes
scroll: La chaîne classique apparaît en haut, puis celle de TimesFM se construit en bas
steps:
- Méthode du cours. Chaque série reçoit son propre ARMA, dont les coefficients sont estimés sur ses seuls T points.
- TimesFM est entraîné une seule fois sur environ 100 milliards de points réels, venus surtout de Google Trends et de Wikipédia.
- S'y ajoutent 3 millions de séries simulées, fabriquées entre autres avec des processus ARMA.
- Une série jamais vue arrive. Le modèle en lit 512 points au plus et la prolonge, sans qu'aucun paramètre ne soit réestimé.
```

Cela explique le résultat annoncé. Sur l'archive Monash, qui rassemble des milliers de séries de trafic, de météo et de demande, TimesFM fait mieux qu'ARIMA ajusté série par série et fait jeu égal avec des réseaux de neurones entraînés sur les données visées.

## Ce que la notion ne dit pas

Reconnaître une structure suppose qu'il y en ait une. Le cours rappelle un fait observé sur tous les marchés : les rendements boursiers n'ont pas d'autocorrélation mesurable. Pour une telle série, ρ = 0 et la meilleure prévision est la moyenne, quel que soit le modèle. Cent milliards de points d'entraînement n'y changent rien.

```figure
file: fig-3.svg
caption: La prévision d'un AR(1) à l'horizon h vaut ρ^h fois la dernière valeur
scroll: Le point observé apparaît, puis la prévision avec mémoire, puis la prévision sans mémoire
steps:
- On part de la dernière valeur observée, ici 1 au-dessus de la moyenne.
- Avec une mémoire ρ = 0,7, la prévision vaut 0,7 puis 0,49 puis 0,34. Elle revient vers la moyenne en quelques pas.
- Sans mémoire, ρ = 0, la prévision est la moyenne dès le premier pas. Aucun modèle, petit ou grand, ne peut faire mieux.
```

Je retiens deux autres réserves, que l'article scientifique formule lui-même. Sur le banc d'essai Darts, qui ne compte que huit séries, un ARIMA réglé à la main reste devant TimesFM. Et un ARMA se lit : ses coefficients disent combien de temps un choc dure. Les 200 millions de paramètres de TimesFM ne disent rien de tel, et le modèle donne une valeur prévue sans marge d'erreur, la prévision probabiliste étant renvoyée à des travaux futurs.

## Sources

- [A decoder-only foundation model for time-series forecasting, blog de Google Research, 2 février 2024](https://research.google/blog/a-decoder-only-foundation-model-for-time-series-forecasting/)
- [Das, Kong, Sen, Zhou, « A decoder-only foundation model for time-series forecasting », arXiv 2310.10688 (résumé et versions)](https://arxiv.org/abs/2310.10688)
- [Texte intégral de l'article scientifique sur arXiv](https://arxiv.org/html/2310.10688v4)
- Cours « Séries temporelles et modèles à agents » (CentraleSupélec, 1A), section « Model Complexity and Short Time Series » et chapitre sur la sélection de modèles.
