---
title: "Deux câbles coupés en Baltique : ce que le routage a absorbé"
summary: "Deux câbles sous-marins ont été sectionnés en mer Baltique en deux jours. Les mesures du RIPE NCC montrent quelques millisecondes de plus et aucune perte : le routage IP a trouvé d'autres chemins."
hook: "Deux câbles Internet ont été coupés au fond de la Baltique et presque personne ne l'a senti, parce que les données ne suivent jamais un chemin fixe et qu'il restait de la place sur les autres câbles."
category: "perspective"
date: "2024-11-20"
written: "2024-11"
readingMinutes: 5
course: "Réseaux et sécurité (1A)"
courseSlug: "reseaux-et-securite-1a"
news:
  title: "Does the Internet Route Around Damage? - Baltic Sea Cable Cuts"
  source: "RIPE Labs (RIPE NCC)"
  url: "https://labs.ripe.net/author/emileaben/does-the-internet-route-around-damage-baltic-sea-cable-cuts/"
  date: "2024-11-20"
---

## Deux coupures en moins de vingt-quatre heures

Le dimanche 17 novembre au matin, le câble BCS East-West Interlink, 218 km de fibre entre la Lituanie et l'île suédoise de Gotland, cesse de fonctionner. Dans la nuit qui suit, c'est le tour de C-Lion1, 1 173 km entre Helsinki et Rostock, en Allemagne. Son exploitant, Cinia, indique que toutes les fibres du câble sont touchées et qu'un tel dégât ne se produit guère sans intervention extérieure. Les ministres des affaires étrangères allemand et finlandais se disent « profondément préoccupés » et une enquête est ouverte.

Le 20 novembre, le RIPE NCC, l'organisme qui attribue les adresses IP en Europe, publie une première analyse. Il dispose de sondes, appelées ancres, qui s'envoient des pings toutes les quatre minutes. Un ping est un petit message auquel la machine visée répond, ce qui permet de chronométrer l'aller-retour. Le résultat tient en une ligne : des délais un peu plus longs sur une minorité de chemins, et aucune hausse des pertes.

## Ce que dit le cours : IP ne promet aucun chemin

Internet découpe les données en paquets. Chaque paquet porte l'adresse IP de son destinataire et passe de routeur en routeur. Un routeur est une machine reliée à plusieurs réseaux : il lit l'adresse de destination, la compare à sa table de routage et envoie le paquet vers le voisin qui convient.

Le cours insiste sur un point qui semble d'abord une faiblesse. Le protocole IP fonctionne en « best effort » : il ne garantit ni la remise du paquet, ni le délai, ni le chemin suivi. Le chemin n'est écrit nulle part à l'avance. Il résulte des tables de routage, et ces tables sont calculées par des algorithmes de plus court chemin : Dijkstra, quand le routeur connaît toute la carte du réseau, ou Bellman-Ford, quand chaque routeur ne discute qu'avec ses voisins.

Quand un lien disparaît, les routeurs refont le calcul sur la carte qui reste. S'il existe un autre chemin, les paquets l'empruntent, sans que l'expéditeur ait quoi que ce soit à faire.

```figure
file: fig-1.svg
caption: Un petit réseau fictif de cinq routeurs : le plus court chemin de A à D avant et après une coupure
scroll: Le chemin orange direct de A à D disparaît quand le lien est coupé, puis un nouveau chemin orange se dessine en passant par E.
steps:
- Cinq routeurs reliés par six liens. Le nombre posé sur chaque lien est son coût, ici le temps de traversée en millisecondes. Cet exemple est inventé pour illustrer le calcul.
- L'algorithme de plus court chemin retient le lien direct de A à D, qui coûte 6 ms. Les tables de routage envoient donc les paquets par là.
- Le lien direct est coupé. Les routeurs retirent ce lien de leur carte et recalculent.
- Il reste deux chemins, 11 ms par B et C, 10 ms par E. Les paquets passent désormais par E. Rien n'est perdu, le trajet coûte 4 ms de plus.
```

## Convertir des millisecondes en kilomètres

Le cours donne aussi de quoi chiffrer un détour. Le temps de propagation vaut la distance divisée par la vitesse du signal, et dans un câble cette vitesse est d'environ 0,7 fois celle de la lumière, soit 210 000 km par seconde. Un ping fait l'aller et le retour : 105 km de trajet en plus ajoutent donc 1 ms.

À titre de repère, les 1 173 km de C-Lion1 représentent environ 11 ms d'aller-retour. Le RIPE NCC observe, entre l'Allemagne et la Finlande, des hausses de 5 ms ou plus sur environ 20 % des chemins mesurés. Cela correspond à un détour d'au moins 500 km. Entre la Suède et la Lituanie, les 10 % de chemins les plus touchés prennent 10 à 20 ms de plus, soit 1 000 à 2 000 km supplémentaires si tout ce délai vient de la distance. C'est l'ordre de grandeur d'un contournement par la terre ou par un autre câble de la région.

```figure
file: fig-2.svg
caption: Délai ajouté à un ping en fonction de la longueur du détour, à 0,7 fois la vitesse de la lumière
scroll: Une droite se trace, puis un premier point se pose à 5 ms, et enfin un segment orange couvre la zone de 10 à 20 ms.
steps:
- Dans une fibre, le signal parcourt 210 000 km par seconde. Un ping fait l'aller-retour, donc chaque tranche de 105 km de détour ajoute 1 ms.
- Une hausse de 5 ms, comme sur une partie des chemins entre l'Allemagne et la Finlande, correspond à environ 525 km de trajet en plus.
- Les 10 à 20 ms relevés sur les chemins les plus touchés entre la Suède et la Lituanie correspondent à 1 050 à 2 100 km de détour.
```

## Pas de pertes, donc de la marge

Le second enseignement vient d'une autre phrase du cours : un routeur range les paquets dans des files d'attente et, quand les files sont pleines, il supprime des paquets. Si le trafic détourné avait saturé les câbles restants, les pings auraient montré des pertes, et des délais qui gonflent peu à peu.

Ce n'est pas ce que voit le RIPE NCC. Environ 80 % des chemins entre la Suède et la Lituanie, et 70 % entre l'Allemagne et la Finlande, ne changent pas du tout. Les autres montent d'un coup, par une marche nette, puis restent stables. Les pertes de paquets ne bougent pas au moment des coupures. Une marche nette sans perte, c'est la signature d'un chemin plus long mais pas encombré. Les auteurs en concluent qu'il existait assez de capacité de secours pour cet événement.

```figure
file: fig-3.svg
caption: Part des chemins ralentis après chaque coupure, d'après les ancres RIPE Atlas
scroll: Une première barre apparaît pour la Suède et la Lituanie, une seconde pour l'Allemagne et la Finlande, puis un encadré orange donne le constat sur les pertes.
steps:
- Entre 15 ancres suédoises et 5 lituaniennes, environ 80 % des chemins gardent le même délai. Les 20 % restants ralentissent.
- Entre 100 ancres allemandes et 12 finlandaises, environ 70 % des chemins sont inchangés et 30 % ralentissent, le plus souvent de quelques millisecondes.
- Dans les deux cas, les pertes de paquets n'augmentent pas au moment de la coupure. Les files d'attente des routeurs n'ont pas débordé, les chemins de secours avaient de la place.
```

## Ce que le routage ne garantit pas

Je retiens que l'absence de garantie sur le chemin, qui ressemble à un défaut dans la liste des propriétés d'IP, est justement ce qui a rendu ces coupures presque invisibles. Un réseau qui promettrait un trajet fixe tomberait avec son câble.

Mais le routage ne fabrique pas de chemins, il choisit parmi ceux qui existent. Les auteurs le disent eux-mêmes : la mesure montre la résilience après coup, et ils ne savent pas ce qui se passerait si un lien de plus était sectionné. Leurs ancres ne couvrent pas tous les réseaux des pays concernés, et ils ne peuvent pas vérifier quels chemins passaient réellement par les câbles abîmés. Enfin, le plus court chemin du cours est une simplification : entre opérateurs, les routes dépendent aussi d'accords commerciaux de transit et de peering, si bien qu'un câble physiquement disponible n'est pas forcément utilisable par tous.

## Sources

- [Does the Internet Route Around Damage? - Baltic Sea Cable Cuts, RIPE Labs, 20 novembre 2024](https://labs.ripe.net/author/emileaben/does-the-internet-route-around-damage-baltic-sea-cable-cuts/)
- [Baltic Sea cables cut, The Register, 19 novembre 2024](https://www.theregister.com/2024/11/19/baltic_sea_cables_cut/)
- [C-Lion1 breaks in the Baltic Sea, Submarine Networks, 19 novembre 2024](https://www.submarinenetworks.com/en/systems/intra-europe/sea-lion/c-lion1-breaks-in-the-baltic-sea,-no-evidence-of-intentional-damage)
