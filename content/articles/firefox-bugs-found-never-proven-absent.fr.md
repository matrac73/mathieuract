---
title: "Firefox : une IA montre 22 failles, personne ne peut prouver qu'il n'en reste pas"
summary: "Claude a trouvé 22 failles dans Firefox en deux semaines. La notion d'ensemble récursivement énumérable explique pourquoi on peut montrer un bug, mais pas certifier en général qu'il n'en reste aucun."
hook: "Une IA a trouvé 22 failles dans Firefox en deux semaines, mais aucun programme ne pourra certifier qu'il n'en reste pas : on peut montrer un bug, on ne peut pas prouver en général son absence."
category: "perspective"
date: "2026-03-06"
written: "2026-03"
readingMinutes: 5
course: "Informatique théorique (2A)"
courseSlug: "informatique-theorique-2a"
news:
  title: "Partnering with Mozilla to improve Firefox's security"
  source: "Anthropic"
  url: "https://www.anthropic.com/news/mozilla-firefox-security"
  date: "2026-03-06"
---

## Ce qui s'est passé

Le 6 mars 2026, Anthropic et Mozilla publient le bilan d'un travail commun. En deux semaines environ, le modèle Claude Opus 4.6 a parcouru près de 6 000 fichiers C++ du navigateur Firefox et produit 112 rapports de bugs. Mozilla en a tiré 22 failles de sécurité, dont 14 classées graves, corrigées pour la plupart dans Firefox 148. La première, une erreur de gestion de la mémoire dans le moteur JavaScript, est apparue au bout d'une vingtaine de minutes.

Un détail du récit m'intéresse plus que le décompte. Chaque rapport arrivait avec un cas de test minimal, c'est-à-dire une petite entrée qui fait planter le navigateur à coup sûr. Mozilla dit que c'est ce qui a rendu les rapports vérifiables. Personne, en revanche, n'annonce que Firefox est désormais sans faille. Le cours d'informatique théorique explique pourquoi cette seconde phrase ne peut pas être écrite.

## Récursif ou seulement récursivement énumérable

Le cours classe les questions que l'on peut poser à un programme. Une question est décidable (le cours dit aussi récursive) s'il existe un algorithme qui répond toujours, par oui ou par non, en temps fini. Elle est seulement récursivement énumérable s'il existe une machine qui finit par répondre oui quand la réponse est oui, mais qui peut tourner sans jamais s'arrêter quand la réponse est non.

Un exercice du TD sur les machines de Turing met les deux cas côte à côte. « Déterminer si un programme Python contient la chaîne de caractères Turing » est décidable : on lit le texte du programme, il est fini. « Déterminer si un programme Python affiche la chaîne Turing lorsqu'il est exécuté » ne l'est pas. Le corrigé le montre en ramenant la question au problème de l'arrêt, qui demande si un programme donné finit par s'arrêter et dont on sait qu'aucun algorithme ne le résout. La question reste pourtant récursivement énumérable : il suffit d'exécuter le programme et d'accepter dès que le mot s'affiche.

```figure
file: fig-1.svg
caption: Trois questions sur un programme, et ce que l'on peut espérer comme réponse
scroll: Les questions apparaissent une à une ; pour les deux dernières, la case « non » devient une attente sans fin.
steps:
- Chercher un mot dans le texte du code est décidable. Le texte est fini, on obtient oui ou non en temps fini.
- Savoir si le programme affichera ce mot en tournant est différent. S'il l'affiche, on le voit. S'il ne l'affiche pas, on peut attendre sans jamais en être sûr.
- « Le programme plante-t-il sur au moins une entrée ? » est du même type. Une entrée qui le fait planter suffit pour répondre oui.
- La réponse non, elle, n'arrive jamais par cette voie. C'est toute la différence entre montrer une faille et prouver qu'il n'y en a pas.
```

La question « ce programme plante-t-il sur au moins une entrée ? » se range dans la même case. Elle est récursivement énumérable grâce à une astuce que le corrigé emploie plusieurs fois : simuler seulement les n premières étapes, puis augmenter n. Au tour n, on essaie les n premières entrées possibles pendant n pas de calcul chacune. Si l'entrée 3 fait planter le programme au bout de 5 pas, on la trouve au tour 5, après 25 petites simulations. On ne reste jamais bloqué sur une entrée qui tourne en rond, puisque chaque essai est borné.

```figure
file: fig-2.svg
caption: Chercher un plantage en essayant de plus en plus d'entrées, de plus en plus longtemps
scroll: Le carré des essais grandit tour après tour, touche la case du plantage, puis des flèches montrent qu'il n'a pas de bord.
steps:
- Au tour 3, on a essayé les 3 premières entrées pendant 3 pas de calcul chacune. Aucun essai ne dure indéfiniment.
- Au tour 5, l'entrée 3 fait planter le programme à son cinquième pas. Cette entrée est une preuve que n'importe qui peut rejouer.
- Si le programme ne plante jamais, le carré grandit sans fin. Aucun tour ne permet de conclure qu'il n'y a rien à trouver.
```

Elle n'est pas décidable pour autant. Prenons un programme P quelconque et fabriquons Q, qui ignore son entrée, exécute P, puis plante exprès. Q plante si et seulement si P s'arrête. Un algorithme qui déciderait « Q plante-t-il ? » résoudrait donc le problème de l'arrêt. Le cours ajoute un résultat utile : si une question et son contraire sont toutes deux récursivement énumérables, la question est décidable. Le contraire, « ce programme ne plante sur aucune entrée », n'est donc même pas récursivement énumérable. Il n'existe pas de procédure générale qui finisse par dire « c'est sûr » pour tous les programmes sûrs.

## Ce que cela fait comprendre des 22 failles

Le travail décrit par Anthropic se situe entièrement du côté énumérable. Le modèle cherche, propose une entrée, et un exécutable de Firefox tranche : il plante ou non. Le cas de test minimal joue le rôle du mot accepté par la machine, un objet fini que Mozilla peut rejouer sans faire confiance à celui qui l'envoie. C'est pour cela que les mainteneurs ont pu traiter 112 rapports venus d'une IA.

L'asymétrie explique aussi ce que le bilan ne dit pas. Vingt-deux failles trouvées ne mesurent pas ce qui reste. Mozilla note que le modèle a repéré des erreurs de logique que ses outils de test par entrées aléatoires n'avaient pas vues : la recherche précédente n'avait donc pas fini le travail, et rien ne permet de dire que celle-ci l'a fini.

```figure
file: fig-3.svg
caption: Le bilan chiffré de la campagne, et la quantité qu'il ne donne pas
scroll: Trois barres de plus en plus courtes s'empilent, puis une barre en pointillé sans longueur connue apparaît dessous.
steps:
- Le modèle a envoyé 112 rapports à Mozilla, chacun avec une entrée qui reproduit le problème.
- Mozilla en a tiré 22 failles de sécurité. Les 90 autres rapports sont des bugs moins sensibles.
- Parmi elles, 14 sont classées graves.
- Le nombre de failles encore présentes n'apparaît nulle part. Ce n'est pas un oubli : la recherche montre ce qu'elle trouve, pas ce qui manque.
```

## Ce que la notion ne dit pas

Le résultat porte sur une méthode générale, valable pour tous les programmes. Il n'interdit pas de prouver qu'un programme précis respecte une propriété précise, à condition d'écrire la preuve pour lui, ni de choisir un langage qui exclut par construction certaines erreurs de mémoire.

Il ne dit rien non plus de la vitesse. L'énumération par tours trouverait la faille du moteur JavaScript en théorie, mais après un temps démesuré. Ce que l'actualité apporte, c'est une recherche guidée qui y arrive en vingt minutes. Le même article rapporte que le modèle n'a réussi à transformer une faille en attaque fonctionnelle que deux fois sur plusieurs centaines d'essais, pour environ 4 000 dollars de calcul. Je retiens donc que trouver des failles devient moins cher, et que la phrase « il n'en reste plus » reste hors de portée de tout outil automatique général.

## Sources

- [Anthropic, « Partnering with Mozilla to improve Firefox's security », 6 mars 2026](https://www.anthropic.com/news/mozilla-firefox-security)
- [Mozilla, « Hardening Firefox with Anthropic's Red Team », 6 mars 2026](https://www.firefox.com/en-US/blog/hardening-firefox-anthropic-red-team/)
- Cours d'Informatique théorique (2A), CentraleSupélec, TD 4 « Machines de Turing » et son corrigé (ensembles récursivement énumérables, décidabilité)
