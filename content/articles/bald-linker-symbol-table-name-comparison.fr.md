---
title: "Bald, ou pourquoi relier les morceaux d'un programme prend du temps"
summary: "Un nouvel éditeur de liens, Bald, annonce battre ses concurrents. Le cours de compilation explique où part le temps : retrouver des noms de symboles et fixer des adresses, pour tout le programme à chaque fois."
hook: "Assembler un logiciel est lent parce qu'il faut relire tous ses morceaux à la moindre modification ; un nouvel outil, Bald, gagne du temps en ne refaisant pas ce qui n'a pas changé."
category: "perspective"
date: "2026-12-04"
written: "2026-12"
readingMinutes: 5
course: "Compilation (2A)"
courseSlug: "compilation-2a"
news:
  title: "Bald: the world's fastest linker"
  source: "Kevin Heavey (heavey.dev)"
  url: "https://heavey.dev/2026/12/04/bald/"
  date: "2026-12-04"
---

Le 4 décembre 2026, le développeur Kevin Heavey a publié Bald, un éditeur de liens libre (licence MIT) pour Linux, macOS, Windows et WebAssembly. Sur ses propres mesures, il annonce des liens 1,56 fois plus rapides que Mold sur sept applications Linux, et 1,62 fois plus rapides que l'outil d'Apple sur macOS. Bald sait aussi réutiliser le travail du lien précédent, ce que l'on appelle l'édition de liens incrémentale. Personne d'autre que l'auteur n'a encore vérifié ces chiffres.

## Ce que fait un éditeur de liens

Un programme est écrit dans de nombreux fichiers. Le compilateur traduit chacun séparément en un fichier objet : du code machine, mais avec des trous. Quand `main` appelle une méthode `setX` écrite ailleurs, le compilateur ne sait pas où elle se trouvera en mémoire. Il laisse un nom, que l'on appelle un symbole.

Le cours de compilation définit le rôle de l'outil suivant : l'éditeur de liens agrège les fichiers objets afin d'associer à chaque nom de symbole une unique adresse en mémoire. Il ne connaît que deux sortes de symboles, les fonctions et les objets (des zones de mémoire), et il ignore le langage d'origine. Quand tous les symboles ont une adresse, le résultat est un fichier exécutable.

```figure
file: fig-1.svg
caption: L'éditeur de liens relie un appel à la fonction qu'il désigne
scroll: Les deux fichiers objets se rejoignent dans l'éditeur de liens, puis l'adresse de setX apparaît dans l'exécutable et dans l'appel.
steps:
- Le compilateur produit deux fichiers objets. Dans main.o, l'appel à setX reste un simple nom, sans adresse.
- L'éditeur de liens lit les tables des symboles des deux fichiers et rapproche le nom demandé du nom défini.
- Il range le code de setX dans l'exécutable, à une adresse précise.
- Il revient enfin sur l'appel et remplace le nom par cette adresse. Le programme peut s'exécuter.
```

## Des noms que l'on compare octet par octet

Chaque fichier objet contient une table des symboles. Le cours précise que les noms y sont des chaînes de caractères terminées par un caractère nul : pour connaître leur longueur ou les comparer, il faut les lire octet par octet.

Les langages à objets compliquent l'affaire. Deux classes peuvent avoir chacune une méthode `setX`, et une même classe peut en avoir deux versions qui ne diffèrent que par le type du paramètre. Or l'éditeur de liens exige un nom unique par fonction. L'examen du cours demande donc d'inventer un codage qui range dans le nom l'espace de nommage, la classe, la méthode et les types. Voici une réponse possible, la mienne : chaque morceau est précédé de sa longueur, et le tout commence par un tiret bas. Pour l'espace `ns1`, la classe `A` et la méthode `setX`, cela donne `_3ns11A4setXi` avec un paramètre entier et `_3ns11A4setXf` avec un flottant.

Ces deux noms font 13 caractères et les 12 premiers sont identiques. Pour les distinguer, il faut 13 comparaisons. Le cours pose alors la question qui fâche : quelle incidence sur le temps d'édition de liens d'un programme C++, où les noms sont bien plus longs et se ressemblent presque jusqu'au bout ? La parade classique est l'empreinte, ou hash : un nombre calculé une fois à partir du nom. Deux noms différents ont presque toujours des empreintes différentes, et comparer deux nombres ne coûte qu'une opération.

```figure
file: fig-2.svg
caption: Deux noms presque identiques coûtent 13 comparaisons, deux empreintes n'en coûtent qu'une
scroll: Les signes égal avancent de gauche à droite jusqu'à la dernière case, puis deux empreintes remplacent la comparaison lettre à lettre.
steps:
- Deux versions de setX reçoivent deux noms de symbole de 13 caractères.
- L'éditeur de liens les compare caractère par caractère. Les 12 premiers sont identiques, donc 12 comparaisons ne décident rien.
- La différence n'apparaît qu'au 13e caractère, le i de l'entier contre le f du flottant.
- Avec une empreinte calculée une fois par nom (les valeurs sont ici inventées), une seule comparaison de nombres suffit.
```

Ce n'est pas un détail de salle de cours. Les notes de conception de Mold, le concurrent que Bald dit battre, écrivent que la résolution des symboles est l'une des étapes les plus coûteuses, et qu'elle consiste à jeter tous les noms dans une table de hachage. L'exemple cité, le navigateur Chromium, représente 30 723 fichiers objets et environ 3,4 Go à lire.

## Ce que cela éclaire dans l'annonce de Bald

L'éditeur de liens est la seule étape qui voit le programme entier. Si je modifie un fichier, le compilateur n'en retraduit qu'un, mais l'éditeur de liens reprend tout : toutes les tables, tous les noms, toutes les adresses. C'est pourquoi, comme l'écrit l'auteur de Bald, l'édition de liens pèse lourd dans le temps de construction, surtout pour les versions de mise au point que l'on reconstruit sans cesse.

Il y a deux façons d'aller plus vite. La première est de rendre chaque opération moins chère : c'est le choix de Mold, dont l'auteur qualifie l'édition incrémentale de bricolage destiné à masquer la lenteur. La seconde est de ne pas refaire ce qui n'a pas changé. Bald revendique les deux. Son billet n'explique pas comment il s'y prend.

La définition du cours montre où est la difficulté. Chaque symbole a une adresse unique : si le bloc modifié grossit et pousse ses voisins, leurs adresses changent, et tous les appels qui les visaient doivent être corrigés. Le raccourci ne vaut que si le reste ne bouge pas. C'est ma lecture, mais elle est cohérente avec un choix documenté : Bald n'active l'édition incrémentale par défaut que pour les liens avec informations de débogage, pas pour les liens optimisés.

```figure
file: fig-3.svg
caption: Un seul fichier change, mais l'édition de liens complète reprend tout le programme
scroll: Un bloc s'allume dans l'exécutable, puis deux rangées montrent ce que refait chaque méthode.
steps:
- L'exécutable est une suite de blocs, un par fichier objet, chacun à ses adresses.
- Je modifie un seul fichier source. Le compilateur ne refait que c.o.
- L'édition de liens complète relit pourtant les six fichiers et recalcule toutes les adresses.
- L'édition incrémentale ne refait que le bloc modifié, à condition que les adresses des autres blocs restent les mêmes.
```

## Ce qu'il faut en retenir

La notion dit où part le temps, pas quel outil est le plus rapide. Les rapports de 1,56 et 1,62 viennent de l'auteur, sur 7 et 14 liens, et il reconnaît lui-même que ces moyennes cachent des écarts d'un programme à l'autre. Il écrit aussi que tous les éditeurs de liens existants ont des défauts rares mais graves, et il demande qu'on l'aide à trouver ceux de Bald. C'est le point à surveiller : une adresse fausse ne ralentit pas le programme, elle le casse. Un éditeur de liens se juge d'abord sur sa justesse, ensuite sur sa vitesse.

## Sources

- [Bald: the world's fastest linker, Kevin Heavey, 4 décembre 2026](https://heavey.dev/2026/12/04/bald/)
- [Dépôt GitHub de Bald (README)](https://github.com/kevinheavey/bald)
- [Bald linker debuts with claims of beating Mold, FOSSWire, 4 décembre 2026](https://fosswire.org/news/bald-linker-debuts-with-claims-of-beating-mold-on-elf-mach-o)
- [Notes de conception de Mold (copie du dépôt)](https://github.com/terminus/mold)
