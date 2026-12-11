---
title: "Images d'IA reconnues à 54 % : presque le hasard, mais pas le hasard"
summary: "Une étude d'Epoch AI mesure que l'on reconnaît les images d'IA récentes 54 fois sur 100. Le test d'hypothèse et l'intervalle de confiance disent ce que ce chiffre prouve, et ce qu'il ne permet pas de dire modèle par modèle."
hook: "Reconnaître une image d'IA récente 54 fois sur 100, c'est faire mieux que pile ou face de façon certaine, mais de si peu que cela ne sert à rien en pratique."
category: "perspective"
date: "2026-12-03"
written: "2026-12"
readingMinutes: 5
course: "Statistiques et Apprentissage (1A)"
courseSlug: "statistiques-et-apprentissage-1a"
news:
  title: "People spot AI-generated images from recent models 54% of the time, close to chance"
  source: "Epoch AI"
  url: "https://epoch.ai/data-insights/ai-image-detection-accuracy"
  date: "2026-12-03"
---

## Ce qui a été mesuré

Le 3 décembre, l'institut Epoch AI a publié une expérience simple. Des adultes américains recrutés en ligne ont regardé chacun dix images et ont répondu à une question : vraie photo, ou image fabriquée par une IA ? Sur les 7 610 jugements recueillis, ceux qui portaient sur les neuf générateurs d'images sortis depuis 2025 sont justes 54 fois sur 100 (1 592 bonnes réponses sur 2 922). Pour les premiers Midjourney, ceux de 2022 et 2023, le score dépassait 70 %.

Le titre de l'étude dit « proche du hasard ». En répondant au hasard, on aurait en effet 50 %. Deux questions se posent alors, et le cours de statistiques apprend à ne pas les confondre. Est-ce que 54 % est vraiment différent de 50 % ? Et est-ce que cette différence est grande ?

## Le test d'hypothèse, tel que le cours le pose

Le cours part d'un exemple de laboratoire : on donne un médicament à N patients et on compte les guérisons. L'hypothèse nulle, notée H0, est celle que l'on suppose vraie « jusqu'à preuve du contraire » : le médicament ne fait rien de plus que l'effet habituel. On fixe à l'avance un risque de première espèce α, c'est-à-dire la probabilité acceptée de rejeter H0 alors qu'elle est vraie, et on en déduit un seuil. Si le nombre de guérisons dépasse ce seuil, on rejette H0.

Ici, H0 est : « les participants devinent ». Chaque jugement est alors un tirage à pile ou face, et le nombre de bonnes réponses sur n jugements suit une loi binomiale de moyenne n/2 et d'écart-type √n/2. Avec n = 2 922, la moyenne est 1 461 et l'écart-type vaut 27. Pour α = 5 %, le seuil est à 1 461 + 1,645 × 27 ≈ 1 505 bonnes réponses, soit 51,5 %.

Les participants en ont donné 1 592. C'est 131 de plus que la moyenne du hasard, soit 4,8 écarts-types. Sous H0, un tel écart arrive moins d'une fois sur un million. On rejette donc H0 sans hésiter : les gens ne devinent pas tout à fait.

```figure
file: fig-1.svg
caption: Le score observé comparé à ce que donnerait le hasard sur 2 922 jugements
scroll: La courbe du hasard est posée autour de 50 %, puis le seuil et le score observé apparaissent à sa droite, loin de la courbe.
steps:
- Si tous les participants devinaient, la part de bonnes réponses sur 2 922 jugements tomberait près de 50 %, presque toujours entre 48 et 52 %.
- On fixe le risque à 5 % avant de regarder les données. Le seuil est alors à 51,5 % : au-delà, on rejette l'idée que les gens devinent.
- Le score observé est 54,5 %. Il est à 4,8 écarts-types du hasard, très au-delà du seuil.
- L'intervalle de confiance à 90 % va de 53 à 56 %. Il ne contient pas 50 % : l'écart est réel, mais il ne fait que quatre points.
```

## L'intervalle de confiance dit la taille de l'effet

Le test répond par oui ou non. L'intervalle de confiance donne une fourchette pour la vraie proportion p. Le cours insiste sur un point : p est fixe, c'est l'intervalle qui est aléatoire, et il est construit pour contenir p dans 90 % des expériences. Pour une proportion, la demi-largeur vaut environ 1,645 × √(p(1−p)/n). Avec n = 2 922, cela donne ± 1,5 point, donc 53 à 56 %. C'est exactement la fourchette publiée par Epoch.

On tient donc les deux réponses. L'écart au hasard est certain, et il est petit : quatre points. Quelqu'un qui trie cent images récentes en classe correctement 54 ou 55. Le résultat est « statistiquement significatif », selon l'expression du cours, et sans utilité pratique. Les deux affirmations sont vraies en même temps.

## Modèle par modèle, on ne peut presque rien dire

L'étude donne aussi un score par générateur, et là l'échantillon fond. Nano Banana Pro, de Google, n'a reçu que 315 jugements, dont 154 justes (48,9 %). La même formule donne une marge de ± 4,6 points. L'intervalle, de 44 à 54 %, contient 50 % : on ne peut pas rejeter le hasard.

```figure
file: fig-2.svg
caption: Part d'images reconnues pour chacun des douze générateurs, avec son intervalle de confiance à 90 %
scroll: Les intervalles s'ajoutent ligne par ligne, des anciens modèles à droite vers les récents qui se serrent autour du trait des 50 %.
steps:
- Chaque ligne est un générateur d'images, du plus ancien au plus récent. Le trait vertical marque 50 %, le score de quelqu'un qui devine.
- Les trois modèles de 2022 à 2024 sont nettement à droite : leurs images étaient reconnues 60 à 72 fois sur 100.
- Les neuf modèles sortis depuis 2025 se tiennent entre 46 et 60 %, avec une marge de 4 à 5 points chacun. Presque tous leurs intervalles se recouvrent.
- Pour quatre d'entre eux, l'intervalle contient 50 %. Avec environ 300 jugements par modèle, on ne peut pas dire que leurs images sont mieux reconnues qu'au hasard.
```

Les intervalles des neuf modèles récents se recouvrent presque tous. Classer ces générateurs du plus au moins réaliste à partir de ce tableau serait donc lire du bruit, et les auteurs le disent eux-mêmes. La raison est dans la formule : la marge décroît comme 1/√n. En regroupant les neuf modèles, on a 9 fois plus de jugements et une marge seulement 3 fois plus petite.

```figure
file: fig-3.svg
caption: La marge d'erreur d'une proportion proche de 50 % en fonction du nombre de jugements
scroll: La courbe descend vite puis s'aplatit, et deux points s'y posent : un modèle seul, puis les neuf modèles réunis.
steps:
- Pour une proportion proche de 50 %, la marge à 90 % vaut environ 82 / √n points. Elle chute vite au début, puis de plus en plus lentement.
- Un générateur seul a reçu environ 315 jugements. Sa marge est de ± 4,6 points, plus grande que l'écart au hasard que l'on cherche à voir.
- Les neuf générateurs récents réunis totalisent 2 922 jugements. La marge tombe à ± 1,5 point, et les quatre points d'écart deviennent visibles.
- Entre les deux, il a fallu 9 fois plus de jugements pour une marge 3 fois plus petite. Diviser encore la marge par deux en demanderait quatre fois plus.
```

## Ce que ce calcul ne dit pas

Ma formule suppose des jugements indépendants. Or chaque participant en a fourni dix, et quelqu'un de doué les réussit ensemble. Epoch calcule ses intervalles par bootstrap, une méthode qui retire au sort les données observées un grand nombre de fois. Les deux approches coïncident ici, ce qui rassure, sans que ce soit garanti.

Le cours rappelle aussi que la p-valeur « n'est pas la probabilité que H0 soit vraie ». Et avec douze intervalles à 90 %, il est normal qu'un d'entre eux, en moyenne, manque la vraie valeur. Enfin, l'échantillon n'est pas représentatif, et chaque image vient d'une seule consigne, sans retouche. Je retiens surtout un autre chiffre de l'étude : les participants se disaient sûrs à 80 % en moyenne, pour 55 % de bonnes réponses.

## Sources

- [People spot AI-generated images from recent models 54% of the time, close to chance, Epoch AI, 3 décembre 2026](https://epoch.ai/data-insights/ai-image-detection-accuracy)
- [Liste des Data Insights d'Epoch AI](https://epoch.ai/data-insights)
