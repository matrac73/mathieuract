---
title: "La pompe à insuline qui ne demande plus les repas, et le retard qui la freine"
summary: "MiniMed veut supprimer l'annonce des repas sur ses pompes à insuline. La marge de retard du cours d'automatique explique pourquoi cette annonce existait, et pourquoi elle reste proposée en option."
hook: "Une pompe à insuline peut se passer de l'annonce des repas, mais pas du quart d'heure que met l'insuline à agir : ce retard l'oblige à corriger lentement, sous peine de faire osciller la glycémie."
category: "perspective"
date: "2026-11-25"
written: "2026-11"
readingMinutes: 5
course: "Automatique (2A)"
courseSlug: "automatique-2a"
news:
  title: "MiniMed reports 9% sales growth, citing strong pump demand"
  source: "Drug Delivery Business News"
  url: "https://www.drugdeliverybusiness.com/minimed-reports-9-sales-growth-citing-strong-pump-demand/"
  date: "2026-11-25"
---

## Ce qui s'est passé

Le 24 novembre, le fabricant de pompes à insuline MiniMed a présenté ses résultats trimestriels. Il a confirmé que l'essai clinique décisif de Vivera est entièrement recruté, que le dossier sera déposé à la FDA, l'agence américaine du médicament, au premier semestre 2027, et qu'un lancement aux États-Unis est visé au second semestre. Vivera est un algorithme dit « en boucle entièrement fermée » : il règle seul le débit d'insuline, sans que la personne diabétique compte ses glucides ni annonce ses repas.

Que Dallara, à la tête de l'entreprise, a résumé l'idée ainsi : le comptage des glucides est la dernière tâche manuelle, et Vivera en fait un bouton de réglage. Qui veut le meilleur résultat peut encore signaler ses repas, qui ne veut pas s'en occuper peut s'en passer. L'objectif affiché est de rester plus de 70 % du temps dans la plage de glycémie visée sans rien saisir.

## Une boucle fermée avec un retard

En automatique, une boucle fermée est un système qui mesure ce qu'il produit pour se corriger. Ici, un capteur lit la glycémie (le taux de sucre dans le sang), l'algorithme la compare à la cible, et la pompe injecte plus ou moins d'insuline. Mon cours traitait un cas voisin en travaux dirigés : régler la pression artérielle d'un patient opéré avec une pompe à médicament, sachant que le produit met 60 secondes à atteindre sa cible.

```figure
file: fig-1.svg
caption: La boucle d'une pompe à insuline automatique, son retard et le raccourci de l'annonce du repas
scroll: Le schéma de la boucle se complète : le retard de l'insuline s'allume, puis le repas arrive, puis le raccourci de l'annonce apparaît en pointillés
steps:
- Le capteur mesure la glycémie, l'algorithme la compare à la cible et commande la pompe. C'est une boucle fermée, elle se corrige en regardant son propre résultat.
- Le point faible est le corps lui-même. Une insuline rapide ne commence à agir qu'après un quart d'heure environ.
- Un repas fait monter la glycémie. La boucle ne le découvre qu'une fois la hausse mesurée, puis attend encore l'effet de l'insuline.
- Annoncer le repas, c'est prévenir l'algorithme avant la hausse. Vivera rend ce raccourci facultatif, il ne le supprime pas.
```

Ce délai est tout le problème. Une insuline dite rapide commence à agir environ 15 minutes après l'injection, et son effet culmine après une à deux heures. Le cours appelle cela un retard pur : la commande arrive intacte, mais plus tard. Un retard τ ne change pas l'amplitude de la réaction, il décale la phase de ω × τ, où ω est la vitesse à laquelle le signal varie. Or une boucle reste stable tant qu'il lui reste de la marge de phase, c'est-à-dire de la distance avant le point où la correction arrive à contretemps et amplifie l'erreur au lieu de la réduire. Les fiches du cours en tirent la marge de retard, Mτ = Mφ / ωc : la marge de phase divisée par la pulsation de coupure ωc, qui mesure la rapidité de la boucle. C'est le plus grand retard que la boucle peut encaisser avant d'osciller.

## Un exemple chiffré

Je prends un modèle volontairement simple, qui est le mien et non celui de MiniMed. La pompe corrige chaque minute une fraction K de l'écart à la cible, et l'effet arrive 15 minutes plus tard. La marge de phase vaut alors 90° − K × τ × 57,3 (le facteur 57,3 convertit les radians en degrés).

Avec K = 3,5 % par minute, la marge est de 60°, valeur que le cours vise dans plusieurs exercices. La marge de retard vaut 1,05 / 0,035 ≈ 30 minutes : la boucle supporterait un retard supplémentaire de cet ordre. Si je triple le gain, à 10,5 % par minute, la marge tombe à zéro et la glycémie oscille sans fin, avec une période de 4 × τ = 60 minutes.

```figure
file: fig-2.svg
caption: Réponse du modèle simple à un écart de glycémie, pour deux réglages du gain (retard de 15 minutes)
scroll: Un palier de 15 minutes, puis une courbe claire qui rejoint la cible, puis une courbe orange qui la traverse et oscille
steps:
- Au départ, la glycémie est au-dessus de la cible. La pompe réagit tout de suite, mais rien ne bouge pendant 15 minutes.
- Avec un gain de 3,5 % par minute, l'écart se résorbe en une cinquantaine de minutes et dépasse à peine la cible.
- Avec un gain trois fois plus fort, la pompe injecte trop avant de voir l'effet. La glycémie plonge sous la cible, puis remonte.
- L'oscillation ne s'éteint plus, un creux toutes les 60 minutes. Sous la cible, c'est l'hypoglycémie, le risque que l'on veut éviter.
```

## Ce que cela dit de l'annonce

Le retard fixe donc un plafond à la rapidité de la boucle. Dans mon exemple, le réglage sûr met près d'une heure à effacer un écart. Un repas, lui, n'attend pas. La boucle seule arrive toujours après lui, et elle ne peut pas rattraper ce temps en frappant plus fort.

```figure
file: fig-3.svg
caption: Marge de phase du modèle simple selon le gain, pour un retard de 15 minutes puis de 5 minutes
scroll: Une droite descend à mesure que le gain augmente, deux points s'y posent, puis une seconde droite, moins pentue, apparaît
steps:
- Plus la pompe corrige vite, plus la marge de phase fond. Avec 15 minutes de retard, elle perd environ 8,6° par point de gain.
- Pour garder 60° de marge, il faut se limiter à 3,5 % de l'écart par minute.
- À 10,5 % par minute, la marge est nulle. C'est le régime d'oscillation du schéma précédent.
- Avec un retard de 5 minutes, la même marge autoriserait un gain trois fois plus fort. C'est le retard, pas le calcul, qui limite.
```

L'annonce du repas contourne ce plafond. Elle fournit l'information avant que l'erreur n'existe, et l'insuline part en avance. Ce chemin ne passe pas par la boucle, il ne consomme donc aucune marge de stabilité. C'est pourquoi les systèmes actuels la demandent, et pourquoi sa suppression a un prix. MedTech Dive rapportait en juin les essais préliminaires de l'algorithme : environ 82 % du temps dans la plage visée avec repas annoncés, environ 74 % sans. Le « bouton de réglage » de Que Dallara décrit exactement ce compromis.

## Ce que la notion ne dit pas

Mon modèle est une caricature. L'action réelle de l'insuline n'est pas un simple décalage, elle s'étale sur deux à quatre heures, et, comme pour le médicament de mon TD, la sensibilité dépend du patient. Les marges existent justement, dit le cours, pour tenir compte des erreurs de modèle. Selon MedTech Dive, MiniMed a d'abord mis au point son algorithme sur un simulateur d'environ 20 000 patients virtuels.

Je ne sais pas non plus ce que contient Vivera, qui n'est sans doute pas un simple gain. Un algorithme plus fin peut anticiper, il ne peut pas raccourcir le retard. Les données de l'essai décisif ne sont pas publiées, et c'est sur elles qu'il faudra juger. Ce que je retiens : supprimer l'annonce est un compromis assumé entre confort et précision, et sa limite se trouve dans le corps plus que dans le logiciel.

## Sources

- [MiniMed reports 9% sales growth, citing strong pump demand, Drug Delivery Business News, 25 novembre 2026](https://www.drugdeliverybusiness.com/minimed-reports-9-sales-growth-citing-strong-pump-demand/)
- [MiniMed Group, transcription de la conférence sur les résultats du 2e trimestre fiscal 2027, 24 novembre 2026](https://stockanalysis.com/stocks/mmed/transcripts/742186-q2-2027/)
- [MiniMed is in the lead as diabetes tech firms focus on fully closed loop, MedTech Dive, 9 juin 2026](https://www.medtechdive.com/news/minimed-is-in-the-lead-as-diabetes-tech-firms-focus-on-fully-closed-loop/822446/)
- [Rapid-acting insulin among therapies to help control diabetes, UCLA Health, 9 août 2020](https://www.uclahealth.org/news/article/rapid-acting-insulin-among-therapies-to-help-control-diabetes)
