---
title: "Trente modèles juges, et un plafond à 69 % d'accord avec les humains"
summary: "Elastic a comparé 30 modèles utilisés comme juges à 3 301 étiquettes humaines : le meilleur plafonne à 69,3 %. Lecture avec la méthode de Hamel Husain, qui valide un juge comme un classifieur."
hook: "Quand une IA note le travail d'une autre IA, même la meilleure ne retrouve l'avis des humains que sept fois sur dix : il faut contrôler le correcteur avant de croire ses notes."
category: "perspective"
date: "2026-12-11"
written: "2026-12"
readingMinutes: 6
course: "Agents et évaluation"
courseSlug: "agents-et-evaluation"
news:
  title: "Judging the judges: 30 models and a 69% ceiling on human agreement"
  source: "Elastic Observability Labs"
  url: "https://www.elastic.co/observability-labs/blog/llm-judge-accuracy-human-agreement"
  date: "2026-12-11"
---

## Ce qui s'est passé

Le 11 décembre 2026, l'équipe Observability Labs d'Elastic a publié une comparaison de 30 modèles de langage employés comme juges (LLM-as-a-judge), c'est-à-dire chargés de noter les réponses d'un autre modèle. Chaque juge a reçu 3 301 cas déjà étiquetés par des humains, tirés de deux jeux publics, JudgeSense et MT-Bench Human Judgments, et les a traités à deux températures. Cela fait 3 301 × 30 × 2 = 198 060 jugements prévus, dont 195 892 ont renvoyé une réponse.

Le meilleur juge, Claude Opus 4.7, retrouve l'étiquette humaine dans 69,3 % des cas ; GLM-5.2 suit à 69,2 %. Elastic retient le second comme juge par défaut de son produit nightshift AI SRE, parce qu'il coûte environ 40 % du prix du premier par résultat, et précise que ce choix reste à valider sur des cas représentatifs du produit.

## La notion : un juge se valide comme un classifieur

C'est une notion que j'étudie en ce moment, et le texte qui la pose le plus nettement est « Your AI product needs evals » de Hamel Husain (2024). Il y distingue trois niveaux d'évaluation : des assertions automatiques, puis l'évaluation humaine et par modèle sur des traces (le journal complet d'un échange), puis le test A/B. Sur le deuxième niveau, il écrit que l'évaluation par un modèle est « un méta-problème dans votre problème » : il faut un petit système d'évaluation pour suivre la qualité du juge lui-même.

Sa méthode tient dans un tableur. Un expert du métier étiquette 25 à 50 exemples à la fois, en « bon » ou « mauvais », avec une critique écrite. Le juge fait de même, et l'on corrige son prompt jusqu'à ce que les deux colonnes s'accordent. Husain préfère l'étiquette binaire aux notes graduées, plus lourdes à gérer.

Il ajoute une mise en garde. L'accord brut (raw agreement), la part des cas où juge et humain disent la même chose, suffisait dans son exemple parce que les échecs y représentaient environ la moitié des cas. Dès que les classes sont déséquilibrées, il recommande de mesurer séparément deux quantités, comme pour un classifieur :

- le rappel (recall) = défauts trouvés par le juge ÷ défauts réels ;
- la précision (precision) = défauts réels parmi les cas signalés ÷ cas signalés.

Prenons 100 traces dont 10 mauvaises. Un juge qui répond « bon » à tout obtient 90 % d'accord et un rappel de 0 %. Un autre signale 16 traces, dont 8 vraiment mauvaises : accord (82 + 8) ÷ 100 = 90 % aussi, rappel 8 ÷ 10 = 80 %, précision 8 ÷ 16 = 50 %. Le même chiffre d'accord recouvre un juge inutile et un juge utilisable.

```figure
file: fig-1.svg
caption: Deux juges à 90 % d'accord avec l'humain, l'un aveugle aux défauts, l'autre non
scroll: Sous la ligne des étiquettes humaines, les réponses de deux juges apparaissent l'une après l'autre avec leur accord, leur rappel et leur précision.
steps:
- Un humain a étiqueté 100 traces. 90 sont bonnes, 10 sont mauvaises. Les classes sont déséquilibrées.
- Le premier juge répond « bon » à tout. Il est d'accord avec l'humain sur les 90 bonnes traces, soit 90 % d'accord.
- Il n'a pourtant trouvé aucune des 10 mauvaises traces. Son rappel sur les défauts est de 0 %.
- Le second juge signale 16 traces, dont 8 à raison. Son accord est aussi de 90 %, mais son rappel vaut 80 % et sa précision 50 %.
```

## Ce que cela fait comprendre de l'étude

Le 69,3 % d'Elastic n'est pas un accord brut. C'est une moyenne équilibrée (balanced macro accuracy) : chaque étiquette attendue pèse autant dans sa tâche, et chaque tâche pèse autant dans le total. Autrement dit, une moyenne de rappels par étiquette, ce que Husain demande de regarder.

Le détail sur MT-Bench montre pourquoi. Les humains y choisissent entre « modèle A », « modèle B » et « égalité ». Les juges retrouvent 83 % des cas A et 80 % des cas B, mais seulement 20,5 % des égalités : 43,3 % sont reclassées en A et 36,2 % en B. La moyenne des trois rappels vaut (83 + 80 + 20,5) ÷ 3 = 61,2 %. L'article ne donne pas la part des égalités ; si elles formaient 10 % des cas (c'est mon hypothèse de calcul), l'accord brut serait 0,45 × 83 + 0,45 × 80 + 0,10 × 20,5 ≈ 75,4 %. Quatorze points de mieux, alors que le juge ne sait presque pas dire « égalité ».

```figure
file: fig-2.svg
caption: Sur MT-Bench, les juges retrouvent les victoires mais presque pas les égalités
scroll: Les barres de rappel montent une à une, puis la moyenne des trois apparaît en pointillé.
steps:
- Quand l'humain a désigné le modèle A ou le modèle B, les juges retrouvent son choix dans 83 % et 80 % des cas.
- Quand l'humain a déclaré une égalité, les juges ne la retrouvent que dans 20,5 % des cas.
- Les autres égalités sont tranchées de force. 43,3 % deviennent une victoire de A et 36,2 % une victoire de B.
- La moyenne des trois rappels tombe à 61,2 %. Un accord brut, dominé par A et B, cacherait ce défaut.
```

Deux autres résultats vont dans le sens de la méthode. Sur la cohérence, notée de 1 à 5, la moyenne équilibrée tourne autour de 34 %, contre 20 % au hasard : 65,5 % des notes humaines 1 deviennent des 2. L'échelle graduée est bien le cas difficile. Et le modèle n'est qu'une partie du juge : selon le gabarit de prompt, l'accord sur la factualité varie de 40,5 points, alors que la température et l'ordre des réponses ont un effet négligeable. C'est la configuration entière (modèle, prompt, format de sortie) qu'il faut valider.

## Combien d'exemples, et ce que le chiffre ne dit pas

Si l'on traite l'accord comme une simple proportion p mesurée sur n exemples, son écart-type vaut √(p(1 − p) ÷ n). Avec p = 0,69 et n = 50, on obtient √(0,214 ÷ 50) ≈ 6,5 points, soit ± 13 points à deux écarts-types. Avec n = 3 301, il reste 0,8 point, soit ± 1,6. L'écart de 0,1 point entre les deux premiers juges est donc seize fois plus petit que la marge, et Elastic écrit lui-même que sa comparaison par bootstrap n'est pas concluante. Choisir sur le prix est alors cohérent : une passe de 3 301 cas coûte 3 301 × 0,0044 $ ≈ 14,5 $ avec GLM-5.2, contre 35,4 $ avec Opus 4.7. Le poste cher reste l'étiquetage humain.

```figure
file: fig-3.svg
caption: La marge d'erreur sur l'accord diminue comme 1 ÷ √n
scroll: La courbe de la marge se trace, deux points s'y posent, puis l'écart entre les deux meilleurs juges apparaît collé à l'axe.
steps:
- Pour un accord proche de 69 %, la marge à deux écarts-types vaut environ 92 ÷ √n points. Elle baisse lentement.
- Avec 50 exemples étiquetés, la marge est de ± 13 points. On ne distingue pas un juge à 69 % d'un juge à 60 %.
- Avec les 3 301 cas d'Elastic, elle descend à ± 1,6 point.
- L'écart de 0,1 point entre les deux premiers juges reste invisible à cette échelle. Le classement ne les départage pas.
```

Il reste deux limites. La référence humaine n'est pas une vérité : quand Elastic retire un annotateur et recalcule l'étiquette sans lui, il ne confirme une égalité que dans 57,6 % des cas. Et 30,8 % de désaccord ne signifie pas que chaque score produit par le juge est faux de 30,8 points, car les erreurs peuvent se compenser ou s'additionner selon les cas touchés.

## La question à se poser

*Comment s'assurer qu'un LLM juge est fiable ?*

On le traite comme un classifieur à valider. On fait étiqueter par un expert du métier un lot de traces en « bon » ou « mauvais », on fait juger le même lot par le modèle, et l'on dresse la matrice de confusion. Si les classes sont déséquilibrées, on lit le rappel et la précision par étiquette plutôt que l'accord brut : sur MT-Bench, un rappel de 83 % sur les victoires cohabite avec 20,5 % sur les égalités. On dimensionne le lot selon la précision voulue, car 50 exemples donnent ± 13 points et il en faut environ 950 pour descendre à ± 3. On fige et on versionne toute la configuration, puisque le seul gabarit de prompt déplace l'accord de 40 points. Enfin on recommence régulièrement sur un échantillon de production, parce qu'un juge aligné aujourd'hui peut dériver, et l'on réserve le juge aux critères d'interprétation en laissant aux assertions déterministes tout ce qu'elles savent vérifier.

## Sources

- [Judging the judges: 30 models and a 69% ceiling on human agreement, Elastic Observability Labs, 11 décembre 2026](https://www.elastic.co/observability-labs/blog/llm-judge-accuracy-human-agreement)
- [Your AI product needs evals, Hamel Husain, 2024](https://hamel.dev/blog/posts/evals/)
