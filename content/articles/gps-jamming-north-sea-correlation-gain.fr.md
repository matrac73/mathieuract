---
title: "Brouillage GPS en mer du Nord : un signal plus faible que le bruit"
summary: "Le 9 novembre, des dizaines d'avions ont perdu le GPS pendant vingt minutes. L'intercorrélation et le rapport signal sur bruit expliquent pourquoi ce signal se brouille si facilement."
hook: "Le signal GPS arrive plus faible que le bruit et n'en sort que par un calcul de ressemblance ; un émetteur qui ajoute assez de bruit suffit donc à priver des dizaines d'avions de leur position."
category: "perspective"
date: "2026-11-16"
written: "2026-11"
readingMinutes: 5
course: "Traitement du Signal (1A)"
courseSlug: "traitement-du-signal-1a"
news:
  title: "Suspected GPS jamming affects 80 aircraft, disrupts Schiphol approaches"
  source: "AeroTime"
  url: "https://www.aerotime.aero/articles/schiphol-gps-jamming-80-aircraft-north-sea"
  date: "2026-11-16"
---

Le soir du 9 novembre 2026, des avions en vol au-dessus des Pays-Bas, de la Belgique, de l'est de l'Angleterre et du nord-ouest de l'Allemagne ont perdu leur positionnement par satellite pendant une vingtaine de minutes. L'analyse des données de suivi par la chaîne flamande VRT NWS compte environ 80 appareils touchés, la plupart à haute altitude ; un autre site de suivi en compte une cinquantaine. Sept vols en approche de l'aéroport d'Amsterdam-Schiphol ont signalé des problèmes de navigation et se sont posés normalement avec l'aide des contrôleurs. Le contrôle aérien néerlandais juge plausible un brouillage volontaire, sans que la cause soit établie, et l'autorité néerlandaise des infrastructures numériques enquête.

Ce qui m'intéresse ici n'est pas de savoir qui a brouillé, mais pourquoi un seul émetteur peut y parvenir sur quatre pays à la fois. La réponse tient à deux notions de mon cours de traitement du signal : le rapport signal sur bruit et l'intercorrélation.

## Un signal que l'on ne voit pas

Le cours écrit ce que reçoit une antenne sous la forme x = u + b, où u est le signal utile et b le bruit, c'est-à-dire tout le reste : l'agitation électronique du récepteur, les autres émissions. Le rapport signal sur bruit est le quotient de leurs puissances, SNR = Pu / Pb. On l'exprime souvent en décibels (dB), 10 × log10(SNR) : 0 dB quand signal et bruit sont à égalité, −20 dB quand le signal est cent fois plus faible.

Le signal GPS est du côté négatif de cette échelle. La documentation de l'Agence spatiale européenne le dit sans détour : il est si bruité que, sur une mesure isolée, on ne distingue rien. Le récepteur s'en sort parce qu'il connaît d'avance ce qu'il cherche. Chaque satellite répète toutes les millisecondes un code de 1 023 valeurs, des +1 et des −1 dans un ordre fixé, et le récepteur en possède une copie.

```figure
file: fig-1.svg
caption: Le récepteur retrouve un code connu dans un signal où l'on ne voit que du bruit
scroll: Le signal bruité apparaît, puis le code connu, puis la courbe de ressemblance d'où sort un pic
steps:
- L'antenne reçoit un signal où le bruit domine. Le code du satellite y est présent, mais bien plus faible que le bruit, donc invisible à l'œil.
- Le récepteur possède une copie du code du satellite, une suite fixe de 1 023 valeurs +1 ou −1 qui se répète chaque milliseconde.
- Il fait glisser cette copie le long du signal reçu et mesure, pour chaque décalage, à quel point les deux se ressemblent. Presque partout, le résultat est proche de zéro.
- Pour un seul décalage, la copie est alignée sur le code caché et la ressemblance fait un pic. Ce décalage donne le temps de trajet du signal, donc la distance au satellite.
```

## La corrélation additionne le signal plus vite que le bruit

Cette mesure de ressemblance s'appelle l'intercorrélation. Ma fiche de cours la définit comme le produit scalaire entre un signal et une version retardée d'un autre : on multiplie les deux valeur par valeur, puis on additionne.

Prenons un exemple chiffré. Chaque valeur reçue contient le code avec une amplitude de 0,1 et un bruit d'amplitude typique 1. En puissance, le rapport est de 0,1² / 1² = 0,01, soit −20 dB. Quand la copie est bien alignée, chaque produit apporte +0,1 du côté du signal, toujours dans le même sens : après N valeurs, le signal accumulé vaut 0,1 × N. Le bruit, lui, tire tantôt vers le haut, tantôt vers le bas. Le cours le modélise par un bruit blanc, dont les valeurs successives sont décorrélées : leurs contributions se compensent en partie et la somme ne grossit que comme √N.

```figure
file: fig-2.svg
caption: En additionnant N valeurs, le signal croît comme N et le bruit comme √N
scroll: La courbe du bruit se trace, puis la droite du signal la croise à N = 100 et la dépasse largement à N = 1 023
steps:
- On additionne N valeurs reçues, multipliées par le code. Le bruit vaut 1 par valeur et tire au hasard dans les deux sens, donc sa somme ne croît que comme √N.
- Le signal ne vaut que 0,1 par valeur, mais il pousse toujours dans le même sens. Sa somme croît comme 0,1 × N, en ligne droite.
- À N = 100, les deux sont à égalité, avec une amplitude de 10 chacun. Avant ce point, le bruit gagne. Après, le signal prend le dessus.
- Au bout des 1 023 valeurs du code, le signal atteint 102 et le bruit 32. Le signal est 3,2 fois plus fort en amplitude, soit 10 fois en puissance.
```

Le rapport signal sur bruit en puissance est donc multiplié par N. Avec N = 1 023, il passe de 0,01 à environ 10, soit de −20 dB à +10 dB. Ce gain de 30 dB, c'est toute la marge dont dispose le récepteur dans cet exemple. Les vrais récepteurs additionnent plus longtemps pour en gagner davantage, mais le principe reste le même.

## Ce que fait le brouilleur

Un brouilleur n'a pas besoin de connaître le code ni d'imiter le satellite. Il lui suffit d'émettre du bruit sur la même fréquence, ce qui augmente Pb au dénominateur. Comme la puissance reçue diminue avec le carré de la distance, un émetteur situé à quelques centaines de kilomètres est avantagé face à un satellite en orbite.

```figure
file: fig-3.svg
caption: Le gain de la corrélation est fixe, donc un bruit mille fois plus fort fait disparaître le pic
scroll: Les barres montrent le rapport signal sur bruit avant et après corrélation, sans puis avec brouilleur
steps:
- Sans brouilleur, le signal reçu est cent fois plus faible que le bruit, soit −20 dB. Il est sous la ligne d'égalité.
- La corrélation sur 1 023 valeurs multiplie ce rapport par 1 023, soit +30 dB. Le signal passe à +10 dB, au-dessus du bruit, et le pic sort.
- Un brouilleur qui multiplie le bruit par 1 000 fait tomber le rapport reçu à −50 dB.
- La corrélation ajoute toujours 30 dB, pas plus. On remonte à −20 dB seulement, sous la ligne d'égalité. Le pic est noyé et le récepteur n'a plus de position.
```

Le point important est que le gain de la corrélation est fixé par la longueur du code. Il protège contre un bruit ordinaire, pas contre un bruit que quelqu'un augmente volontairement. C'est aussi ce qui explique l'étendue de la panne : selon une analyse citée par la presse néerlandaise, la source possible se trouvait au niveau de la mer, à 150 ou 200 km au nord de l'île de Texel. Un avion à haute altitude voit loin au-dessus de l'horizon, donc reçoit un tel émetteur de loin, ce qui est cohérent avec le fait que la plupart des appareils touchés volaient haut.

## Ce que la notion ne dit pas

Ce calcul explique la fragilité, pas l'origine. La présence de navires russes dans la zone a été relevée par la presse, mais les analyses publiées ne permettent ni de leur attribuer le brouillage ni de les écarter. Mes chiffres sont un exemple pour montrer le mécanisme, et non les puissances réelles du 9 novembre, que personne n'a publiées.

La notion ne couvre pas non plus le leurrage, où l'attaquant émet un faux signal portant le bon code : la corrélation produit alors un pic, mais au mauvais endroit. Enfin, elle rappelle pourquoi l'aviation garde des moyens de secours qui ne passent pas par satellite, comme le guidage d'atterrissage par balises au sol. Ce soir-là, ce sont eux, avec les contrôleurs, qui ont fait que rien de grave ne s'est produit.

## Sources

- [AeroTime, « Suspected GPS jamming affects 80 aircraft, disrupts Schiphol approaches », 16 novembre 2026](https://www.aerotime.aero/articles/schiphol-gps-jamming-80-aircraft-north-sea)
- [IO+, « GPS disruption affects dozens of aircraft over the Netherlands », 16 novembre 2026](https://ioplus.nl/en/posts/gps-disruption-affects-dozens-of-aircraft-over-the-netherlands)
- [RTÉ Brainstorm, article sur le brouillage et le leurrage des systèmes de navigation par satellite dans l'aviation, avril 2026](https://rte.ie/brainstorm/2026/0413/1567940-aviation-satellite-systems-jamming-spoofing-interference-disruption/)
- [ESA Navipedia, « Baseband Processing »](https://gssc.esa.int/navipedia/index.php/Baseband_Processing)
- [ESA Navipedia, « GPS Signal Plan »](https://gssc.esa.int/navipedia/index.php/GPS_Signal_Plan)
- [Wikipedia, « GPS signals »](https://en.wikipedia.org/wiki/GPS_signals)
- [Wikipedia, « Direct-sequence spread spectrum »](https://en.wikipedia.org/wiki/Direct-sequence_spread_spectrum)
