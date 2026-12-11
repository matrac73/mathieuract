---
title: "Intel veut un processeur qui ne démarre plus comme en 1978"
summary: "Intel propose x86S, une architecture de PC uniquement 64 bits. Le jeu d'instructions vu comme un contrat et le processeur vu comme une machine à états expliquent pourquoi ces vieux modes pèsent et pourquoi on ne les retire pas d'un trait de plume."
hook: "Un PC neuf démarre encore comme une puce de 1978 ; Intel propose d'effacer ces vieux modes, car tout ce qu'un processeur a promis un jour, il doit continuer à le fabriquer et à le vérifier."
category: "perspective"
date: "2023-05-25"
written: "2023-05"
readingMinutes: 5
course: "Architecture des systèmes numériques (2A)"
courseSlug: "architecture-des-systemes-numeriques-2a"
news:
  title: "Intel propose x86S, une architecture x86 sans mode 16 bits"
  source: "The Register"
  url: "https://www.theregister.com/2023/05/25/intel_proposes_dropping_16_bit_mode/"
  date: "2023-05-25"
---

Intel vient de publier une note technique et un livre blanc de 46 pages sur une architecture hypothétique baptisée x86S, le S signifiant « simplification ». L'idée est de retirer des futurs processeurs de PC les modes de fonctionnement 16 bits et une partie du 32 bits, pour qu'ils démarrent directement en 64 bits. Ce n'est pas un produit : Intel soumet le brouillon aux fabricants et aux éditeurs de logiciels et leur demande leur avis.

## Ce qu'Intel propose de retirer

Aujourd'hui, un processeur Intel 64 bits sort de sa mise sous tension dans le même état que le 8086 de 1978. Il se réveille en « mode réel » 16 bits, et un petit programme doit le faire passer en mode protégé 32 bits, puis en mode long 64 bits, avant que le système d'exploitation puisse travailler. Avec x86S, la puce arriverait tout de suite en 64 bits.

La liste des retraits est précise : le mode réel 16 bits hérité du 8086, le mode protégé 16 bits hérité du 80286, la possibilité de faire tourner un système d'exploitation 32 bits directement sur la machine, et deux des quatre niveaux de privilège, les « anneaux » 1 et 2. Les applications 32 bits continueraient de fonctionner sur un système 64 bits. Un vieux système d'exploitation, lui, devrait passer par une machine virtuelle, c'est-à-dire un logiciel qui imite l'ancien matériel.

## Le jeu d'instructions est un contrat

Le cours d'architecture des systèmes numériques définit le jeu d'instructions, ou ISA, comme l'interface entre le logiciel et le matériel : il masque la manière dont les instructions sont réalisées, et il est toujours fixé avant de dessiner le processeur. Dans l'exemple du cours, chaque instruction commence par un code de 5 bits : 2 bits pour désigner son format, 3 bits pour désigner l'opération, ce qui donne 2³ = 8 opérations possibles. Un circuit, le décodeur, transforme ce code en signaux de commande pour le reste de la puce.

Ce découpage a une conséquence simple. Une fois qu'un code veut dire « additionner », tous les programmes déjà écrits comptent dessus. Le fabricant peut refaire entièrement les circuits, tant que le contrat est respecté. En revanche, il ne peut pas retirer une ligne du contrat sans casser les programmes qui s'en servent. Un jeu d'instructions qui dure ne fait donc que grossir : le 16 bits, puis le 32 bits, puis le 64 bits, empilés dans la même puce.

```figure
file: fig-1.svg
caption: Le jeu d'instructions est un contrat entre logiciels et circuits, et il n'a fait que s'allonger
scroll: Les trois générations du contrat s'ajoutent côte à côte, puis x86S en barre une et en restreint une autre
steps:
- En 1978, le 8086 fixe un premier contrat en 16 bits. Les logiciels s'appuient dessus sans connaître les circuits.
- Le 32 bits arrive ensuite. L'ancien contrat reste, car les programmes existants doivent continuer à tourner.
- Le 64 bits s'ajoute à son tour. La puce porte maintenant trois générations de promesses.
- x86S propose de retirer le 16 bits, de garder le 32 bits pour les seules applications, et de démarrer en 64 bits.
```

## Un mode est un état, et chaque état se paie

Le cours donne un second outil : la machine à états finis. Un circuit qui contient k registres, c'est-à-dire k cases mémoire d'un bit, ne peut se trouver que dans l'une de ses 2^k combinaisons. À chaque battement d'horloge, l'état suivant est calculé à partir de l'état actuel et des entrées. Le cours ajoute une exigence : le diagramme doit être complet, donc chaque état a un successeur, et non contradictoire, donc un seul successeur est possible pour chaque combinaison d'entrées.

Un mode du processeur est un état de ce genre. Le démarrage actuel est un chemin dans le diagramme : mode réel, première transition, mode protégé, seconde transition, mode long. Chaque état conservé oblige à dessiner ses transitions et à vérifier qu'aucune combinaison d'entrées ne mène à une situation imprévue. Supprimer un état, c'est supprimer aussi toutes les flèches qui y entrent et qui en sortent.

```figure
file: fig-2.svg
caption: Le démarrage d'un PC est un chemin dans une machine à états ; x86S le réduit à un seul état
scroll: Les états du démarrage s'enchaînent de gauche à droite, puis une flèche directe les remplace
steps:
- À la mise sous tension, le processeur se trouve dans l'état du 8086 de 1978, le mode réel 16 bits.
- Un programme de démarrage déclenche une première transition vers le mode protégé 32 bits.
- Une seconde transition mène au mode long 64 bits, le seul dont le système d'exploitation a besoin.
- Avec x86S, le processeur arrive directement en 64 bits. Les deux états précédents et leurs transitions disparaissent.
```

Les anneaux suivent la même logique. Quatre niveaux de privilège, c'est exactement ce que deux bits permettent de compter. Or le système d'exploitation tourne dans l'anneau 0 et les applications dans l'anneau 3 ; Intel juge les anneaux 1 et 2 inutilisés par les logiciels modernes. Ce sont des états que la puce doit pourtant gérer correctement.

```figure
file: fig-3.svg
caption: Sur quatre niveaux de privilège, deux seulement sont occupés
scroll: Les quatre anneaux se remplissent selon leur usage, puis les deux anneaux vides s'effacent
steps:
- Le processeur prévoit quatre anneaux de privilège, du plus protégé au centre au moins protégé à l'extérieur.
- Le système d'exploitation occupe l'anneau 0 et les applications l'anneau 3.
- Les anneaux 1 et 2 restent vides : les logiciels modernes ne s'en servent pas.
- x86S les supprime. Il reste deux niveaux, ceux qui sont réellement utilisés.
```

## Ce que la notion ne dit pas

Lire x86S comme un contrat explique la méthode d'Intel. On ne retire pas une clause seul : il faut demander à ceux qui écrivent les logiciels si quelqu'un s'en sert encore, d'où la publication d'un brouillon plutôt que l'annonce d'une puce. Cela explique aussi la porte de sortie. Puisque l'ISA masque la réalisation des instructions, l'ancien contrat peut être honoré par un logiciel, la machine virtuelle, au lieu de l'être par des transistors.

La notion ne promet pas un processeur plus rapide. Dans le cours, la fréquence d'horloge est fixée par l'étage le plus lent : avec 1 ns de décodage et 2 ns de calcul sur le même chemin, la période est de 3 ns, soit 333 MHz. Retirer des états rarement traversés ne raccourcit pas forcément ce chemin, et Intel n'avance d'ailleurs aucun chiffre de performance. Le gain attendu est ailleurs : moins de cas à concevoir et à vérifier, dans le matériel comme dans le logiciel de démarrage. Je retiens surtout qu'une interface réussie coûte longtemps, parce qu'on peut toujours y ajouter et presque jamais en retrancher.

## Sources

- [The Register, article sur la proposition x86S d'Intel (25 mai 2023)](https://www.theregister.com/2023/05/25/intel_proposes_dropping_16_bit_mode/)
- [Intel, « Envisioning a Simplified Intel Architecture »](https://www.intel.com/content/www/us/en/developer/articles/technical/envisioning-future-simplified-architecture.html)
- [OSnews, « Envisioning a simplified Intel x86 architecture » (20 mai 2023)](https://www.osnews.com/story/136155/envisioning-a-simplified-intel-x86-architecture/)
