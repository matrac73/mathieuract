---
title: "Télescope Roman : effacer un rayon cosmique sans faire la moyenne"
summary: "Les premières images du télescope Roman ont été nettoyées de leurs pixels faussés par les rayons cosmiques. Le filtre médian du cours de traitement d'images explique pourquoi on écarte une valeur aberrante au lieu de la moyenner, et pourquoi Roman le fait dans le temps plutôt que dans l'espace."
hook: "Pour effacer d'une photo du ciel un pixel faussé par un rayon cosmique, la moyenne des voisins étale la tache, alors que la valeur du milieu l'ignore, au prix des étoiles les plus fines."
category: "perspective"
date: "2026-12-07"
written: "2026-12"
readingMinutes: 5
course: "Traitement d_images numériques (2A)"
courseSlug: "traitement-d-images-numeriques-2a"
news:
  title: "NASA Releases First Images From Nancy Grace Roman Space Telescope"
  source: "NASA"
  url: "https://nasa.gov/news-release/nasa-releases-first-images-from-nancy-grace-roman-space-telescope"
  date: "2026-12-07"
---

## Sept images, et un nettoyage

Le 7 décembre 2026, la NASA a présenté les sept premières images du télescope spatial Nancy Grace Roman, lancé le 30 août. Celle de la nébuleuse de la Carène dépasse le milliard de pixels, et la plus grande, vers le centre de la Voie lactée, en compte plus de dix milliards. Le télescope est encore en phase de réglage : les observations scientifiques doivent commencer d'ici le 1er janvier 2027.

National Geographic raconte l'envers du décor. Avant publication, l'équipe de traitement a retiré plusieurs défauts : des pixels faussés par des rayons cosmiques, la trace sombre qu'une étoile très brillante laisse sur la pose suivante, et une minuscule fibre posée sur un détecteur, surnommée « le ver ». Un rayon cosmique est une particule très énergétique venue de l'espace. Quand elle traverse le capteur, elle dépose d'un coup une grande quantité de charge dans un pixel, qui devient beaucoup trop brillant sans que le ciel y soit pour rien.

Comment retire-t-on un pixel faux ? L'idée qui vient d'abord est de le remplacer par la moyenne de ses voisins. Mon cours de traitement d'images explique pourquoi c'est une mauvaise idée.

## La moyenne étale, la médiane ignore

Dans ce cours, filtrer une image consiste à remplacer chaque pixel par un calcul sur son voisinage, par exemple le carré de 3 × 3 pixels qui l'entoure. Le filtre moyenneur prend la moyenne des neuf valeurs. Le filtre médian les trie et garde celle du milieu, la cinquième.

Deux questions des partiels portent exactement sur notre sujet. Celui de 2025 demande : « Un filtre moyennant peut-il atténuer un bruitage impulsionnel ? ». Un bruit impulsionnel, c'est quelques pixels isolés dont la valeur n'a plus aucun rapport avec la scène, ce que produit un rayon cosmique.

Prenons un coin de ciel où les pixels valent environ 11, avec un pixel touché à 250.

```figure
file: fig-1.svg
caption: Sur le même voisinage, la moyenne garde la trace de l'impact, la médiane non
scroll: Le carré de neuf pixels reste en place, le calcul de la moyenne puis celui de la médiane apparaissent à sa droite
steps:
- Neuf pixels voisins. Huit mesurent le fond du ciel, entre 10 et 12. Celui du centre a reçu un rayon cosmique et affiche 250.
- La moyenne additionne tout, y compris l'intrus. 337 divisé par 9 donne environ 37, soit plus de trois fois le niveau du ciel.
- La médiane trie les neuf valeurs et garde la cinquième. Le 250 est rangé au bout de la file et ne pèse rien, quel que soit son niveau.
```

La moyenne atténue bien l'impulsion, de 250 à 37, mais elle ne la supprime pas. Elle fait même pire : chacun des neuf pixels dont le voisinage contient l'intrus reçoit sa part. Un pixel faux à 250 devient un carré de neuf pixels faux à 37. La médiane, elle, répond 11 partout. Que l'intrus vaille 250 ou 25 000 n'y change rien, puisque seul son rang compte.

```figure
file: fig-2.svg
caption: Une ligne de l'image avant filtrage, après moyenne et après médiane
scroll: Sur le profil d'une ligne de pixels, la courbe de la moyenne puis celle de la médiane se superposent à l'image brute, avant qu'un cadre ne signale l'étoile disparue
steps:
- Une ligne de neuf pixels. Le ciel vaut 11, une étoile faible tient dans un seul pixel à 60, un rayon cosmique a porté un autre pixel à 250.
- Après le filtre moyenneur, l'impact n'est plus un pic mais un plateau à 37 sur trois pixels de large. Sur l'image entière, c'est un carré de neuf pixels.
- Après le filtre médian, la ligne est plate à 11. L'impact a disparu sans laisser de trace.
- L'étoile faible a disparu aussi. Pour la médiane, un seul pixel plus brillant que ses voisins est un intrus, qu'il vienne du ciel ou d'une particule.
```

## Ce que cela dit des images de Roman

Le schéma précédent montre la limite du filtre médian pour un astronome. Il juge un pixel sur un seul critère, la ressemblance avec ses voisins. Or un télescope est construit pour voir des points fins et isolés. Un filtre médian passé sur toute l'image effacerait les impacts et, avec eux, les étoiles les plus discrètes.

La documentation du traitement des données de Roman montre comment le problème est contourné. Le principe du filtre médian est conservé, mais dans le temps au lieu de l'espace. Pendant une pose, chaque pixel est lu plusieurs fois sans être remis à zéro. Sous la lumière d'une étoile, sa charge monte régulièrement. Un rayon cosmique, lui, provoque un saut brutal entre deux lectures. Le logiciel cherche ces discontinuités, les marque quand elles dépassent un seuil statistique (4,5 écarts-types par défaut), puis mesure la pente sur les lectures restantes.

```figure
file: fig-3.svg
caption: Lu plusieurs fois pendant la pose, un pixel trahit le rayon cosmique par un saut
scroll: La montée régulière d'un pixel sain est rejointe par celle d'un pixel touché, dont le saut s'allume ensuite en orange
steps:
- Un pixel éclairé par une étoile, lu huit fois pendant la pose (le nombre est illustratif). La charge monte en ligne droite, et c'est la pente qui mesure la lumière reçue.
- Le même pixel, touché par un rayon cosmique entre la quatrième et la cinquième lecture. La charge fait un saut, puis reprend la même pente.
- Le saut est repéré et écarté. La pente, mesurée avant et après, reste la bonne. L'étoile est conservée, car elle ne fait jamais de saut.
```

La logique est la même que dans la médiane : une valeur aberrante s'écarte, elle ne se dilue pas. Seul le voisinage a changé. Les voisins d'espace d'une étoile ne lui ressemblent pas, alors que ses lectures successives se ressemblent toutes.

## Ce qu'il faut retenir

Face à des erreurs rares et énormes, la moyenne est le mauvais outil, parce qu'elle donne à chaque valeur un poids proportionnel à sa taille. Les statistiques d'ordre comme la médiane ne regardent que le rang.

L'inverse n'est pas vrai, et le partiel de 2026 le fait dire : « Peut-on atténuer un bruit gaussien par un filtre médian ? ». Un bruit gaussien est une petite erreur présente sur tous les pixels. La médiane l'atténue, mais moins bien que la moyenne, qui est faite pour cela. Chaque filtre correspond à une hypothèse sur la forme de l'erreur.

Enfin, la notion ne règle pas tout ce que l'équipe a corrigé. La trace d'une étoile brillante et « le ver » couvrent de nombreux pixels voisins. À cette échelle, ce sont eux la majorité du voisinage, et une médiane 3 × 3 les garderait intacts.

## Sources

- [NASA, « NASA Releases First Images From Nancy Grace Roman Space Telescope », 7 décembre 2026](https://nasa.gov/news-release/nasa-releases-first-images-from-nancy-grace-roman-space-telescope)
- [National Geographic, « These Are the First Dazzling Images from NASA's Newest Space Telescope », 7 décembre 2026](https://www.nationalgeographic.com/science/article/nasa-nancy-grace-roman-space-telescope-first-images)
- [Eos, « Dawn of the Roman Era », 7 décembre 2026](https://eos.org/research-and-developments/dawn-of-the-roman-era)
- [NPR, « First images from NASA's Roman Space Telescope capture the universe like never before », 7 décembre 2026](https://www.nhpr.org/2026-12-07/first-images-from-nasas-roman-space-telescope-capture-the-universe-like-never-before)
- [STScI, Roman Data Handbook, « Exposure Level Pipeline »](https://roman-docs.stsci.edu/data-handbook/roman-wfi-data-pipelines/exposure-level-pipeline)
