---
title: "Un robot passe tous les reCAPTCHA avec un classifieur qui se trompe"
summary: "Un réseau de neurones juste 82 fois sur 100 suffit à franchir tous les tests d'images de Google : softmax, seuil de décision et matrice de confusion expliquent pourquoi."
hook: "Un programme réussit désormais tous les tests « je ne suis pas un robot » de Google sans être infaillible : le test laisse plusieurs essais aux humains, donc aussi à lui."
category: "perspective"
date: "2024-09-13"
written: "2024-09"
readingMinutes: 5
course: "Data Analysis and Machine Learning (3A)"
courseSlug: "data-analysis-and-machine-learning-3a"
news:
  title: "Breaking reCAPTCHAv2"
  source: "arXiv (Plesner, Vontobel, Wattenhofer)"
  url: "https://arxiv.org/abs/2409.08831"
  date: "2024-09-13"
---

Le 13 septembre 2024, trois chercheurs, Andreas Plesner, Tobias Vontobel et Roger Wattenhofer, déposent sur arXiv un article intitulé « Breaking reCAPTCHAv2 ». Leur programme résout 100 % des captchas d'images de Google qu'ils lui soumettent, ces grilles où il faut cocher les bus, les vélos ou les bouches d'incendie, alors que les travaux précédents plafonnaient entre 68 et 71 %. Le détail qui m'intéresse est ailleurs : le réseau de neurones qu'ils utilisent ne donne la bonne classe que pour 82,4 % des images.

## Ce que le réseau répond vraiment

Le programme repose sur YOLOv8, un réseau de neurones de vision, que les auteurs ont réentraîné sur environ 14 000 images étiquetées, réparties en 13 classes d'objets. C'est de l'apprentissage supervisé : on montre au modèle des exemples accompagnés de la bonne réponse, et il ajuste ses paramètres pour la retrouver.

Un tel réseau ne répond pas « bus » ou « voiture ». Mon cours de machine learning de troisième année rappelle que la classification à plusieurs classes utilise en général la fonction softmax en sortie. Le réseau calcule un score par classe, puis softmax transforme ces K scores en K nombres positifs dont la somme vaut 1 : chaque score passe dans une exponentielle, et on divise par le total. Chaque sortie se lit alors comme la probabilité d'appartenir à la classe.

Prenons un exemple que je construis pour l'occasion. Une case montre un bus à moitié caché par une voiture. Le réseau donne un score de 3 à « voiture », de 2,5 à « bus » et de 0 aux onze autres classes. Les exponentielles valent 20,1, 12,2 et 1 pour chacune des onze autres, soit 43,3 au total. Softmax rend donc 0,46 pour « voiture », 0,28 pour « bus » et 0,02 pour chacune des autres.

```figure
file: fig-1.svg
caption: Une même sortie du réseau, deux règles de décision, deux réponses opposées
scroll: Les barres de probabilité apparaissent, puis la règle de la classe la plus probable, puis la ligne du seuil à 0,2 qui fait cocher la case
steps:
- On demande de cocher les bus. Le réseau regarde une case de la grille, sans connaître la consigne.
- Il rend 13 probabilités dont la somme vaut 1. Ici 0,46 pour « voiture », 0,28 pour « bus », 0,02 pour chacune des onze autres classes.
- Si l'on garde seulement la classe la plus probable, la case est rangée en « voiture » et le bus est manqué.
- Le programme des chercheurs coche la case dès que la classe demandée dépasse 0,2. Le bus à 0,28 est donc bien coché.
```

## Du score à la décision

Le chiffre de 82,4 % mesure la première règle : la classe la plus probable est-elle la bonne ? Mais le captcha pose une autre question, plus simple : y a-t-il un bus dans cette case, oui ou non ? Les auteurs y répondent avec un seuil. Si la probabilité de la classe demandée dépasse 0,2, la case est cochée. Ils ne justifient pas cette valeur. Je note seulement qu'elle est très au-dessus de ce que donnerait le hasard entre 13 classes (1/13 ≈ 0,08) et nettement en dessous de 0,5.

Le cours donne l'outil pour juger un seuil : la matrice de confusion, qui range les réponses en vrais positifs (VP), faux positifs (FP), faux négatifs (FN) et vrais négatifs. On en tire deux rapports. Le rappel, VP / (VP + FN), est la part des vrais bus que l'on a cochés. La précision, VP / (VP + FP), est la part des cases cochées qui contiennent vraiment un bus. L'exemple du cours est un dépistage médical : 190 malades détectés, 10 manqués, 210 fausses alertes. Le rappel vaut 190 / 200 = 95 %, la précision 190 / 400 = 47,5 %, et le cours conclut que c'est un bon outil de dépistage mais pas de diagnostic.

Baisser le seuil pousse dans ce sens : on coche davantage de cases, on manque moins de bus, on accepte quelques cases en trop.

```figure
file: fig-2.svg
caption: Sur une grille d'exemple, baisser le seuil de 0,5 à 0,2 fait passer le rappel de 2/3 à 3/3
scroll: Les cases cochées s'encadrent sur la grille, d'abord deux avec le seuil à 0,5, puis quatre avec le seuil à 0,2
steps:
- Une grille d'exemple de neuf cases, avec la probabilité « bus » calculée pour chacune. Trois cases contiennent vraiment un bus.
- Avec un seuil à 0,5, deux cases sont cochées. Elles sont justes, mais le bus noté 0,28 est manqué. Le rappel vaut 2/3.
- Avec un seuil à 0,2, quatre cases sont cochées. Les trois bus y sont, plus une case à 0,24 qui n'en contient pas.
- Le rappel monte à 3/3 et la précision descend à 3/4. C'est le compromis du dépistage, transposé aux bus.
```

## Ce que cela dit du test

Un ordre de grandeur aide à voir que la précision du réseau n'explique pas tout. Si chaque case était jugée correctement avec une probabilité de 0,824, indépendamment des autres, une grille de neuf cases serait parfaite avec une probabilité de 0,824⁹ ≈ 0,17, soit une fois sur six. La question oui ou non est sans doute plus facile que ce calcul ne le suppose : la bonne classe figure parmi les cinq plus probables dans 99,5 % des cas. Mais un programme qui passe à tous les coups ne s'explique pas par des grilles toujours parfaites.

L'explication tient à ce que mesurent les « 100 % ». Un captcha n'est pas une grille, c'est une suite de grilles, que les auteurs appellent des défis. Le système en propose autant qu'il le juge utile, et le programme finit toujours par passer. Les humains sont logés à la même enseigne : la personne testée par les chercheurs a toujours dû résoudre au moins deux défis, 3,5 en moyenne, et jusqu'à 15.

Le nombre de défis dépend surtout de ce qui entoure les images. Avec une souris immobile, le programme doit en résoudre 19,2 en moyenne. Avec des mouvements de souris simulés, 8,4. Avec des cookies et un historique de navigation, 2,7. L'écart avec l'humain n'est alors plus statistiquement significatif (p = 0,11).

```figure
file: fig-3.svg
caption: Nombre moyen de défis avant de passer, selon l'article (mesures faites derrière un VPN pour le robot)
scroll: Les barres apparaissent une à une et raccourcissent, jusqu'à ce que celle du robot rejoigne celle de l'humain
steps:
- Le robot répond aux images mais ne bouge pas la souris. Il doit résoudre 19,2 défis en moyenne pour passer.
- Le même robot, avec des mouvements de souris simulés, n'en résout plus que 8,4.
- On lui ajoute des cookies et un historique de navigation. Il passe en 2,7 défis, sans avoir changé de réseau de neurones.
- Un humain en résout 3,5 en moyenne. L'écart avec le robot n'est pas statistiquement significatif.
```

## Ce qu'il faut retenir

Un taux de bonnes réponses n'a de sens qu'avec la règle de décision et avec ce que le système fait des erreurs. Un classifieur imparfait suffit dès que le seuil est réglé pour ne rien manquer et que l'on peut retenter sa chance. Or un test destiné aux humains doit tolérer leurs erreurs, et il tolère du même coup celles d'une machine qui voit à peu près aussi bien qu'eux.

La notion ne dit pas tout. L'article ne décrit pas combien d'erreurs reCAPTCHA accepte par grille, ni comment il décide de proposer un défi de plus. La comparaison avec l'humain repose sur une seule personne, avec 50 à 100 essais par configuration. Ce que les mesures montrent, en revanche, c'est que la décision se joue désormais sur les cookies, l'historique et les mouvements de souris bien plus que sur les images.

## Sources

- [Breaking reCAPTCHAv2, résumé sur arXiv (13 septembre 2024)](https://arxiv.org/abs/2409.08831)
- [Breaking reCAPTCHAv2, texte intégral](https://arxiv.org/html/2409.08831)
