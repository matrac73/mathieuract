---
title: "Un réseau de neurones met des mathématiciens sur la piste d'un théorème"
summary: "DeepMind publie dans Nature une méthode où un réseau de neurones repère un lien entre deux familles de nombres attachés aux nœuds ; le théorème, lui, repose sur une variable construite à la main."
hook: "Un réseau de neurones a montré à des mathématiciens où chercher, mais le théorème tient dans une seule variable construite à la main, reliée au résultat par une simple droite."
category: "perspective"
date: "2021-12-01"
written: "2021-12"
readingMinutes: 5
course: "Machine Learning (2A)"
courseSlug: "machine-learning-2a"
news:
  title: "Exploring the beauty of pure mathematics in novel ways"
  source: "DeepMind"
  url: "https://deepmind.google/discover/blog/exploring-the-beauty-of-pure-mathematics-in-novel-ways/"
  date: "2021-12-01"
---

## Ce qui s'est passé

Le 1er décembre 2021, DeepMind publie dans Nature un article écrit avec des mathématiciens d'Oxford (Marc Lackenby, András Juhász) et de Sydney (Geordie Williamson). L'équipe y utilise l'apprentissage automatique pour repérer des régularités dans de grandes tables d'objets mathématiques, puis laisse les mathématiciens en tirer des énoncés et les démontrer. Deux résultats en sortent : une piste nouvelle sur une conjecture de théorie des représentations ouverte depuis près de quarante ans, et un théorème de théorie des nœuds.

Je m'arrête sur le second. Un nœud, pour un mathématicien, est une boucle fermée dans l'espace. On lui attache des invariants, c'est-à-dire des nombres qui ne changent pas quand on déforme la boucle sans la couper. Certains viennent de l'algèbre, comme la signature, un nombre entier. D'autres viennent de la géométrie, comme le volume. Personne n'avait relié la signature aux mesures géométriques. L'article montre que ce lien existe.

## La notion : construire la bonne variable

L'apprentissage supervisé consiste à apprendre une fonction qui prédit une étiquette à partir de variables d'entrée, sur des exemples connus, puis à la juger sur des exemples mis de côté. Le cours insiste sur un point que l'on oublie vite : le choix des variables compte autant que le choix du modèle.

Un devoir du cours le montre avec des chiffres. Il s'agit de prédire la note en étoiles d'un avis Amazon par une régression linéaire, à partir de quatre nombres : achat vérifié ou non, longueur de l'avis, nombre de votes « utile », nombre total de votes. Avec ces quatre variables et leurs produits deux à deux, l'erreur quadratique moyenne sur les données de test vaut 0,649. Le corrigé ajoute alors une cinquième variable, le rapport votes utiles / (votes totaux + 1). L'erreur de test descend à 0,585. Le modèle n'a pas changé. Il ne pouvait simplement pas fabriquer un quotient tout seul : une régression linéaire additionne et pondère, elle ne divise pas. C'est ce que le cours appelle le biais d'un modèle, l'erreur qui vient de ce que sa forme ne peut pas épouser la relation réelle.

Un réseau de neurones, avec ses couches successives, a beaucoup moins de biais : il peut approcher un quotient sans qu'on le lui souffle. En échange, il ne dit pas ce qu'il a trouvé. Il donne une prédiction, pas une formule.

## Ce que cela éclaire

L'équipe procède en trois temps, et chacun correspond à un geste du cours.

Premier temps : un réseau à trois couches cachées de 300 neurones reçoit les mesures géométriques d'un nœud et doit prédire sa signature. Sur des nœuds qu'il n'a jamais vus, il a raison dans 78 % des cas, quand le hasard donnerait 25 %. C'est le test sur données mises de côté, utilisé ici comme un instrument de détection : si le modèle généralise, c'est qu'il y a une relation à trouver. L'article précise que la réciproque est fausse. Un modèle qui échoue ne prouve pas qu'il n'y a rien.

```figure
file: fig-1.svg
caption: Précision de quatre prédicteurs de la signature sur des nœuds mis de côté
scroll: Les barres apparaissent une à une, du hasard jusqu'à la droite sur une seule variable, qui atteint la même hauteur que le réseau.
steps:
- En répondant au hasard, on trouve la bonne signature une fois sur quatre.
- Un réseau de neurones qui reçoit toutes les mesures géométriques du nœud atteint 78 %. Il existe donc un lien entre géométrie et signature.
- Un second réseau, limité aux trois mesures les plus influentes, fait à peu près aussi bien. Le lien passe par elles.
- Une simple droite tracée sur une seule variable, construite à partir de ces trois mesures, atteint aussi 78 %. Le réseau n'est plus nécessaire.
```

Deuxième temps : savoir où regarder. Pour entraîner un réseau, on calcule la dérivée de l'erreur par rapport à chaque poids, par rétropropagation. Les auteurs font le même calcul, mais par rapport à chaque entrée, et en prennent la moyenne en valeur absolue sur tous les nœuds. Une entrée dont la dérivée est grande est une entrée à laquelle la prédiction est sensible. Trois mesures se détachent, toutes liées à la forme du nœud vu de très près : les parties réelle et imaginaire d'un nombre complexe μ, et un nombre réel λ.

```figure
file: fig-2.svg
caption: Sensibilité de la prédiction à chaque mesure d'entrée (hauteurs indicatives)
scroll: Les barres de sensibilité se remplissent, trois d'entre elles dépassent nettement les autres, puis elles se regroupent en une seule variable.
steps:
- Le réseau reçoit plusieurs mesures géométriques pour chaque nœud. On cherche lesquelles comptent dans sa prédiction.
- On fait varier légèrement chaque entrée et on regarde de combien l'erreur bouge. Pour la plupart des mesures, elle bouge peu.
- Trois mesures dominent : les parties réelle et imaginaire de μ, et λ.
- Marc Lackenby les combine en une variable, la pente naturelle, définie comme la partie réelle du quotient λ/μ.
```

Troisième temps : le geste du devoir sur les avis Amazon. Lackenby construit à la main une variable nouvelle, la pente naturelle, égale à Re(λ/μ). C'est un quotient, comme le rapport de votes. Une fois cette variable posée, une droite suffit : un modèle linéaire sur la pente seule atteint 78 % sur le test, autant que le réseau. Les auteurs en concluent que la pente contient toute l'information que le réseau exploitait.

Une relation linéaire à une variable, un mathématicien peut l'écrire et l'attaquer. Le théorème démontré dit que l'écart entre deux fois la signature et la pente est borné par une constante multipliée par le volume du nœud et divisée par le cube de son rayon d'injectivité, une autre mesure géométrique.

```figure
file: fig-3.svg
caption: Signature et pente naturelle, points schématiques ; la bande représente la borne du théorème
scroll: Les nœuds apparaissent comme des points, une droite les traverse, puis une bande encadre les écarts.
steps:
- Chaque point est un nœud. La signature ne prend que des valeurs entières paires, la pente varie continûment.
- Les points s'alignent autour d'une droite : la signature vaut à peu près la moitié de la pente.
- Le théorème encadre l'écart à cette droite. La largeur de la bande dépend du volume du nœud et de son rayon d'injectivité.
```

## Ce que la notion ne dit pas

Le réseau n'a rien démontré. Une première conjecture inspirée par les données, avec une borne dépendant du volume seul, a d'ailleurs été réfutée par des contre-exemples construits exprès. L'énoncé final et sa preuve sont un travail de mathématiciens.

Une précision de 78 % ne dit pas non plus qu'un énoncé est vrai. Elle dit qu'il vaut la peine de chercher. Et une mesure de sensibilité indique quelles entrées comptent, pas comment les combiner : passer de trois barres plus hautes que les autres à Re(λ/μ) a demandé quelqu'un qui connaissait le sens géométrique de ces nombres.

Les auteurs reconnaissent enfin que la méthode suppose de pouvoir produire de grandes quantités d'exemples, ici plus d'un million de nœuds, et que certaines relations resteront difficiles à apprendre de cette façon. Je retiens surtout l'usage inhabituel du modèle : on ne l'entraîne pas pour s'en servir, on l'entraîne pour apprendre quelle variable construire, puis on s'en passe.

## Sources

- [Exploring the beauty of pure mathematics in novel ways, DeepMind, 1er décembre 2021](https://deepmind.google/discover/blog/exploring-the-beauty-of-pure-mathematics-in-novel-ways/)
- [Advancing mathematics by guiding human intuition with AI, Nature 600, 70-74, 1er décembre 2021 (texte intégral sur PubMed Central)](https://pmc.ncbi.nlm.nih.gov/articles/PMC8636249/)
- [The signature and cusp geometry of hyperbolic knots, arXiv:2111.15323, 30 novembre 2021](https://arxiv.org/abs/2111.15323)
