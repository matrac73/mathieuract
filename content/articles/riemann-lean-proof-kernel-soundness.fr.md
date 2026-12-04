---
title: "Hypothèse de Riemann : 17 millions de lignes vérifiées sans être lues"
summary: "La communauté Lean certifie une preuve de l'hypothèse de Riemann écrite avec une IA et longue de 17 millions de lignes. La notion de correction d'un système formel explique pourquoi on peut croire un texte que personne n'a lu, et ce que cette confiance ne couvre pas."
hook: "Une preuve de 17 millions de lignes que personne n'a lue peut être tenue pour juste, parce qu'un petit programme contrôle chaque ligne contre quelques règles fixes."
category: "perspective"
date: "2026-11-21"
written: "2026-11"
readingMinutes: 5
course: "Modélisation Logique (3A)"
courseSlug: "modelisation-logique-3a"
news:
  title: "Lean verification of the Riemann Hypothesis"
  source: "Lean community blog (Lean FRO et Mathlib Initiative)"
  url: "https://leanprover-community.github.io/blog/posts/riemann-hypothesis/"
  date: "2026-11-21"
---

Le 20 novembre 2026, le mathématicien Levent Alpöge a publié une preuve de l'hypothèse de Riemann, une conjecture célèbre sur les zéros de la fonction zêta de Riemann. Il dit l'avoir trouvée et rédigée en travaillant avec Claude, le modèle d'IA d'Anthropic. La preuve n'est pas un article : c'est une bibliothèque de 17 millions de lignes écrites en Lean, un langage dans lequel un programme peut contrôler une démonstration. Le lendemain, les deux organisations qui maintiennent Lean et sa bibliothèque mathématique Mathlib ont déclaré que l'énoncé et la preuve sont corrects.

Personne n'a lu ces 17 374 215 lignes. À une ligne par seconde, sans dormir, il faudrait 201 jours. La question est donc simple : sur quoi repose cette confiance ?

## Une preuve, dans le cours, est une suite de lignes

Le cours de Modélisation Logique définit un système formel par trois choses : un ensemble de formules, des axiomes (les formules admises sans preuve) et des règles d'inférence (les seules façons autorisées de passer d'une ligne à la suivante). Une déduction y est « une suite finie d'énoncés » dont chacun est obtenu « en appliquant les règles à des énoncés qui les précèdent dans la suite ».

Je prends le calcul des séquents du cours. Un séquent s'écrit Γ ⊢ φ et se lit « sous les hypothèses Γ, on a φ ». Pour prouver que p implique (q implique p), il suffit de quatre lignes et de trois règles du polycopié : utiliser une hypothèse, en ajouter une, en retirer une.

```figure
file: fig-1.svg
caption: Une preuve en calcul des séquents : quatre lignes, chacune justifiée par une règle
scroll: Les lignes de la preuve s'empilent une à une au-dessus de l'énoncé, puis une coche orange valide chacune d'elles
steps:
- L'énoncé à prouver : sans aucune hypothèse, p implique (q implique p). Le signe ⊢ sépare les hypothèses, à gauche, de la conclusion, à droite.
- On part de l'évidence « sous l'hypothèse p, on a p ». Puis on ajoute une hypothèse q qui ne sert à rien : la conclusion reste valable.
- On retire les hypothèses une par une. Chaque hypothèse retirée passe à droite sous la forme d'un « implique ». La dernière ligne est l'énoncé voulu.
- Vérifier ne demande aucune idée. Pour chaque ligne, on regarde si elle s'obtient par une règle à partir des lignes précédentes. Quatre lignes, quatre contrôles.
```

Deux résultats du cours comptent ici. Le premier est le théorème de correction : si Γ ⊢ φ, alors φ est vraie dans toutes les situations où Γ l'est. Le cours précise que cette propriété se prouve par induction sur la longueur de la preuve, car chaque règle, par construction, conserve la vérité. Le second est une asymétrie. Trouver une preuve demande de chercher dans un espace immense, et le cours rappelle qu'il n'existe en général aucune procédure qui décide si une formule est un théorème. Contrôler une preuve déjà écrite, en revanche, se fait ligne par ligne, en un temps proportionnel à sa longueur.

## Pourquoi on peut croire un texte que personne n'a lu

Lean applique ce principe à grande échelle. Sa logique est plus riche que le calcul des séquents du cours, mais le mécanisme est le même : un petit programme, le noyau, relit la preuve et refuse toute étape qui ne correspond pas à une règle. Il n'a pas besoin de comprendre la stratégie, ni de savoir si elle vient d'un humain ou d'une IA.

```figure
file: fig-2.svg
caption: La chaîne de vérification de la preuve, de la bibliothèque au verdict
scroll: La bibliothèque est exportée en une preuve brute, relue par trois vérificateurs, puis apparaît en orange ce qu'il reste à croire
steps:
- Le point de départ : 175 187 fichiers Lean et 17 millions de lignes. Aucun lecteur humain ne peut en garantir le contenu.
- La bibliothèque est exportée en une preuve brute de 61,6 Go. C'est un fichier inerte : aucun code de l'auteur ne tourne pendant le contrôle.
- Plusieurs vérificateurs indépendants relisent ce fichier. Le noyau officiel de Lean met 48 heures, nanoda, écrit en Rust, 28 minutes. Tous acceptent.
- Il ne reste à croire que des choses courtes : les règles du noyau, trois axiomes standard et l'énoncé lui-même.
```

Le relevé tenu par Andrew Sutherland au MIT donne les ordres de grandeur. Le vérificateur nanoda a relu les 61,6 Go en 27 minutes et 42 secondes, soit environ 37 Mo de preuve par seconde. Le noyau officiel a mis 48 heures. Plusieurs programmes, écrits par des personnes différentes dans des langages différents, arrivent au même verdict : une erreur dans l'un d'eux devrait se reproduire à l'identique dans tous les autres.

C'est le théorème de correction qui rend l'opération utile. La confiance ne porte plus sur 17 millions de lignes, mais sur les quelques règles que le noyau applique. Deux des vérificateurs utilisés disposent d'ailleurs d'une preuve formelle qu'ils ne peuvent pas accepter une preuve fausse : c'est la correction du cours, démontrée pour le programme lui-même.

## Ce que la vérification ne dit pas

```figure
file: fig-3.svg
caption: La correction d'un système formel : tout ce qui est prouvable est vrai
scroll: Trois ensembles s'emboîtent l'un dans l'autre, puis un point orange marque l'énoncé prouvé
steps:
- L'ensemble de toutes les formules que le langage permet d'écrire, vraies ou fausses.
- Parmi elles, les formules vraies. C'est ce que le cours appelle l'interprétation, la référence que le système cherche à capturer.
- Les formules prouvables forment un troisième ensemble. Le système est correct s'il est contenu dans celui des formules vraies.
- Un énoncé accepté par le noyau est dans l'ensemble des prouvables, donc dans celui des vraies. Encore faut-il que cet énoncé dise bien ce que l'on voulait dire.
```

La correction garantit que la formule prouvée est vraie. Elle ne garantit pas que cette formule est la bonne. Si la définition de la fonction zêta était mal écrite, le noyau validerait sans broncher un théorème sans intérêt. C'est pourquoi la communauté a traité ce point à part : l'énoncé prouvé a été comparé par deux outils à la définition déjà présente dans Mathlib, relue par des spécialistes avant l'annonce. Cette relecture reste humaine, mais elle porte sur quelques lignes.

Le relevé du MIT indique aussi que les théorèmes ne dépendent que de trois axiomes standard de Lean, et rappelle qu'un contrôle réussi vaut « selon les noyaux utilisés » et selon les définitions de Mathlib.

Enfin, vérifier n'est pas comprendre. Alpöge décrit lui-même une rédaction classique de son argument comme un document énorme et illisible à ce stade. Le noyau dit que la preuve existe. Il ne dit pas pourquoi l'hypothèse est vraie, et ce travail d'explication reste à faire par des mathématiciens.

Je retiens que la logique formelle déplace la confiance plus qu'elle ne la supprime : d'un texte trop long pour être lu vers un énoncé, quelques axiomes et un jeu de règles assez courts pour l'être.

## Sources

- [Lean verification of the Riemann Hypothesis, blog de la communauté Lean, 21 novembre 2026](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/)
- [Relevé des vérifications tenu par Andrew Sutherland, MIT](https://math.mit.edu/~drew/grh/)
- [Lean and Mathlib communities certify Claude-assisted Riemann proof, Unite.AI, 21 novembre 2026](https://unite.ai/lean-and-mathlib-communities-certify-claude-assisted-riemann-proof)
- Polycopié de Modélisation Logique (CentraleSupélec, 3A) : systèmes formels, calcul des séquents, théorème de correction
