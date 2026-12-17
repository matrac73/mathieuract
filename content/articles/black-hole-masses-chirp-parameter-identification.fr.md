---
title: "Peser deux trous noirs avec une courbe de fréquence"
summary: "Le nouveau catalogue d'ondes gravitationnelles annonce des trous noirs de 35 et 30 masses solaires : ces chiffres sortent d'une identification de paramètres, avec ses incertitudes et ses limites."
hook: "On pèse deux trous noirs en cherchant les masses pour lesquelles le calcul ressemble le plus au signal reçu, et ce signal fixe bien mieux une combinaison des deux masses que chacune d'elles."
category: "perspective"
date: "2026-12-16"
written: "2026-12"
readingMinutes: 5
course: "Modélisation (1A)"
courseSlug: "modelisation-1a"
news:
  title: "490 signals in total: New LIGO-Virgo-KAGRA gravitational-wave catalog completes analysis of fourth observing run"
  source: "Max Planck Institute for Gravitational Physics (AEI)"
  url: "https://www.aei.mpg.de/1537519/490-signals-in-total-new-ligo-virgo-kagra-gravitational-wave-catalog-completes-analysis-of-fourth-observing-run"
  date: "2026-12-16"
---

Le 16 décembre, la collaboration LIGO-Virgo-KAGRA a publié son catalogue GWTC-6.0 : 100 nouvelles ondes gravitationnelles, émises par des paires de trous noirs qui fusionnent, ce qui porte le total à 490 détections depuis 2015. Le signal le plus net du lot, GW250207, vient de deux trous noirs d'environ 35 et 30 fois la masse du Soleil, à quelque 650 millions d'années-lumière. Personne n'a posé ces objets sur une balance : ces deux nombres sont le résultat d'un ajustement de modèle, exactement ce que mon cours de Modélisation appelle une identification.

## Identifier, c'est régler un modèle sur des mesures

Le cours présente l'identification comme la méthode à employer « lorsqu'il n'est pas possible de mesurer directement les valeurs des paramètres d'un modèle ». On dispose d'un modèle qui, pour des paramètres θ donnés, prédit ce que l'on devrait observer. On mesure. On appelle erreur l'écart entre la mesure et la prédiction, et l'on cherche les paramètres qui rendent minimale la somme des carrés de ces erreurs : c'est le critère des moindres carrés.

Ici, les paramètres sont les masses. Deux trous noirs qui se tournent autour perdent de l'énergie, se rapprochent et tournent de plus en plus vite. L'onde qu'ils émettent a donc une fréquence qui monte, lentement puis brutalement, jusqu'à la fusion. Dans le modèle le plus simple, la vitesse de cette montée dépend d'un seul nombre, la masse « chirp » (du mot anglais pour gazouillis), qui vaut (m1 × m2)^(3/5) / (m1 + m2)^(1/5). Pour 35 et 30 masses solaires, elle vaut 28,2. Plus elle est grande, plus la fréquence est basse à un instant donné avant la fusion.

```figure
file: fig-1.svg
caption: Trois valeurs de la masse chirp donnent trois courbes de fréquence, et une seule passe par les mesures
scroll: Deux courbes candidates grises apparaissent de part et d'autre des points mesurés, puis la courbe orange vient passer au milieu des points
steps:
- Les points blancs sont des fréquences mesurées pendant la dernière seconde avant la fusion, avec un peu de bruit. Ce sont des valeurs d'illustration, calculées pour une masse chirp de 28 masses solaires.
- On essaie deux modèles. À 20 masses solaires, la courbe passe au-dessus des points. À 40, elle passe en dessous. Dans les deux cas, la somme des carrés des écarts est grande.
- À 28 masses solaires, la courbe traverse le nuage de points et la somme des carrés des écarts est minimale. C'est cette valeur que l'identification retient.
```

## Un paramètre identifié vient avec son incertitude

Le cours insiste sur un second point : une fois la valeur trouvée, il faut savoir à quel point lui faire confiance. Pour un bruit de mesure de variance σ², la covariance des paramètres estimés est proportionnelle à σ². Moins il y a de bruit par rapport au signal, plus les paramètres sont serrés.

On peut le voir sur un exemple chiffré, avec la méthode de combinaison des variances du cours. Dans le modèle simple, la masse chirp est proportionnelle à f^(−11/5) × (df/dt)^(3/5), où f est la fréquence et df/dt sa pente. Je prends f = 50 Hz, où le calcul donne une pente de 257 Hz par seconde pour une masse chirp de 28,2. Supposons, pour l'exemple, une incertitude de 1 % sur f et de 5 % sur la pente. Chaque incertitude relative est multipliée par l'exposant correspondant, soit 2,2 % et 3 %, puis les deux s'ajoutent en carrés : √(2,2² + 3²) ≈ 3,7 %. La masse chirp vaut donc 28,2 ± 1,0 masse solaire.

```figure
file: fig-2.svg
caption: L'incertitude des deux mesures se propage jusqu'à la masse chirp
scroll: Les incertitudes des deux mesures traversent le schéma de gauche à droite, se combinent, puis donnent la masse chirp avec sa marge
steps:
- On part de deux mesures faites sur le signal, la fréquence et sa pente, chacune avec une incertitude choisie pour l'exemple.
- La masse chirp dépend de f à la puissance −11/5 et de la pente à la puissance 3/5. Chaque incertitude relative est multipliée par son exposant, ce qui donne 2,2 % et 3 %.
- Les deux contributions sont indépendantes. Elles s'ajoutent en carrés, pas directement, et le total est de 3,7 %.
- Appliqué à 28,2 masses solaires, cela donne une marge d'environ une masse solaire.
```

GW250207 a un rapport signal sur bruit de 69, le deuxième plus élevé jamais enregistré. C'est ce faible bruit relatif qui a permis de mesurer un effet fin, la précession, c'est-à-dire le balancement du plan de l'orbite.

## Ce que le signal ne sépare pas

Le cours nomme aussi la difficulté inverse. Quand plusieurs jeux de paramètres donnent exactement la même sortie, on parle de non-identifiabilité : aucune quantité de mesures ne permettra de trancher. Le modèle simple en est un exemple net. Il ne voit que la masse chirp, or 35 et 30, 50 et 22, ou 70 et 16,5 donnent tous 28,2. Les trois paires produisent la même montée en fréquence.

```figure
file: fig-3.svg
caption: Toutes les paires de masses situées sur la courbe ont la même masse chirp
scroll: À partir du point 35 et 30, une courbe se trace vers la droite, se double d'une bande en pointillés, puis un court tronçon orange reste autour du point de départ
steps:
- Chaque point du plan est une paire de trous noirs. Celle annoncée pour GW250207 est à 35 et 30 masses solaires.
- Toutes les paires de cette courbe ont une masse chirp de 28,2. Le modèle simple leur attribue la même montée en fréquence et ne peut pas les distinguer.
- L'incertitude d'une masse solaire trace une bande étroite en largeur, mais très longue. La combinaison est bien connue, la répartition entre les deux masses ne l'est pas.
- Pour séparer les deux masses, il faut un modèle plus riche, dont les termes plus fins dépendent du partage des masses. Il ne garde qu'un tronçon de la courbe, dessiné ici à titre d'illustration.
```

Pour séparer les deux masses, il faut mesurer des termes d'ordre supérieur dans l'évolution de la fréquence, donc un modèle plus riche et un signal assez net pour que ces corrections dépassent le bruit. C'est le travail des modèles de forme d'onde que les équipes du catalogue disent avoir améliorés.

## Ce qu'il faut en retenir

« 35 et 30 masses solaires » n'est pas une lecture directe, c'est la sortie d'un problème d'optimisation, et elle vaut ce que valent le modèle et le bruit. Mon calcul reste un exemple de cours : la collaboration ajuste la forme d'onde entière avec des modèles bien plus complets, pas quelques points de fréquence, et mes incertitudes de 1 % et 5 % sont inventées pour illustrer la méthode. Le communiqué indique que ces analyses demandent habituellement plusieurs jours de calcul, et qu'une méthode d'apprentissage automatique fournit désormais de premières estimations en quelques minutes.

La notion a aussi une limite que le cours signale lui-même : l'erreur contient le bruit de mesure, mais aussi l'écart entre le modèle et le système réel. Les moindres carrés ne disent rien de ce second terme. Un modèle faux, ajusté sur un signal très propre, donne des masses fausses avec de petites barres d'erreur.

## Sources

- [AEI, « 490 signals in total: New LIGO-Virgo-KAGRA gravitational-wave catalog completes analysis of fourth observing run »](https://www.aei.mpg.de/1537519/490-signals-in-total-new-ligo-virgo-kagra-gravitational-wave-catalog-completes-analysis-of-fourth-observing-run)
- [Caltech, « LIGO, Virgo, and KAGRA Detect Nearly 500 Gravitational-Wave Signals »](https://www.caltech.edu/about/news/ligo-virgo-and-kagra-detect-nearly-500-gravitational-wave-signals)
- [IFAE, « 100 new gravitational-wave signals from LIGO, Virgo and KAGRA challenge our understanding of the Universe »](https://www.ifae.es/news/2026/12/16/100-new-gravitational-wave-signals-from-ligo-virgo-and-kagra-challenge-our-understanding-of-the-universe/)
- [EurekAlert, communiqué du 16 décembre 2026](https://www.eurekalert.org/news-releases/1156266)
- [Wikipédia (en anglais), « Chirp mass »](https://en.wikipedia.org/wiki/Chirp_mass)
