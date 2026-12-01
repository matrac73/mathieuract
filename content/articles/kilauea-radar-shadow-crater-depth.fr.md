---
title: "Au Kīlauea, l'ombre radar donne la profondeur du cratère"
summary: "Une étude relit 272 images radar du Kīlauea : la rugosité de la lave et la longueur de l'ombre portée par le bord du cratère suffisent à suivre une éruption à travers les nuages."
hook: "Un radar en orbite suit un cratère de volcan à travers les nuages, car il éclaire lui-même le sol, et la longueur de l'ombre que le bord y projette donne la profondeur du cratère."
category: "perspective"
date: "2026-11-16"
written: "2026-11"
readingMinutes: 5
course: "Observation de la Terre (1A)"
courseSlug: "observation-de-la-terre-1a"
news:
  title: "Tracking Lava Flows from Space"
  source: "Eos (American Geophysical Union)"
  url: "https://eos.org/research-spotlights/tracking-lava-flows-from-space"
  date: "2026-11-16"
---

Le 16 novembre 2026, le magazine Eos a présenté une étude parue dans le Journal of Geophysical Research: Solid Earth. Quatre chercheurs y reprennent 272 images radar du Kīlauea, à Hawaï, prises entre août 2010 et décembre 2013 par les satellites italiens COSMO-SkyMed. Ils montrent que ces images permettent de suivre l'avancée des coulées, le contour d'un lac de lave et la hauteur du fond du cratère Puʻuʻōʻō, y compris lors d'un effondrement majeur. Leurs mesures concordent dans l'ensemble avec ce que les observateurs avaient noté sur place.

## Un radar apporte sa propre lumière

Un satellite optique photographie la lumière du Soleil renvoyée par le sol. Il lui faut du jour et un ciel dégagé, ce qu'un volcan en éruption offre rarement, entre son panache de gaz et les nuages. Le cours d'Observation de la Terre résume la différence en une ligne : en optique on utilise le Soleil comme source, en radar « on est notre propre émetteur ». Le satellite envoie une onde radio, attend l'écho et mesure son intensité. Mes notes ajoutent que le radar n'est gêné ni par la pluie, ni par la neige, ni par les nuages.

L'image obtenue est en noir et blanc, et le cours en donne la clé de lecture : noir, je ne reçois rien ; blanc, je reçois tout. La part de l'onde qui revient vers le satellite s'appelle la rétrodiffusion. Elle dépend surtout de la rugosité du sol. Une surface lisse se comporte comme un miroir : l'onde arrive de biais et repart de l'autre côté, loin du satellite. Une surface rugueuse la disperse dans toutes les directions, et une part revient.

```figure
file: fig-1.svg
caption: Une surface lisse renvoie l'onde radar ailleurs, une surface rugueuse en renvoie une part vers le satellite
scroll: L'onde radar arrive de biais sur deux sols, repart au loin sur le sol lisse et revient en partie sur le sol rugueux
steps:
- Le satellite envoie lui-même une onde radio, de biais, à 40° de la verticale dans cet exemple. Elle traverse les nuages et le panache du volcan.
- Sur une surface lisse, l'onde rebondit comme sur un miroir et repart de l'autre côté. Le satellite ne reçoit rien et le pixel est sombre.
- Sur une surface rugueuse, l'onde est dispersée dans toutes les directions. Une part revient vers le satellite et le pixel est clair.
- La limite entre lisse et rugueux dépend de la longueur d'onde. Pour COSMO-SkyMed, qui émet à 3,1 cm, elle se situe vers 5 mm de relief.
```

Lisse ou rugueux, cela se juge en effet par rapport à la longueur d'onde. Le critère de Rayleigh, auquel le cours renvoie, dit qu'une surface est lisse si ses reliefs sont plus petits que λ ÷ (8 × cos θ), où λ est la longueur d'onde et θ l'angle d'incidence, c'est-à-dire l'angle entre l'onde et la verticale. COSMO-SkyMed émet en bande X, à 9,6 GHz, soit λ = 3,1 cm. Pour un angle de 40°, que je prends comme exemple, le seuil vaut 3,1 ÷ (8 × 0,77) ≈ 0,5 cm. En bande L (λ = 20 cm), il monterait à 3,3 cm. Le cours prend l'exemple d'une route faite de petits graviers : lisse en bande L, rugueuse en bande X. Une lave dont la texture change à cette échelle change donc de teinte sur l'image, et c'est ainsi que le contour d'un lac ou d'une coulée peut apparaître.

## L'ombre comme règle graduée

Un radar imageur regarde toujours de côté. S'il regardait à la verticale, deux points situés à la même distance, l'un à gauche et l'autre à droite, donneraient le même écho. Cette visée oblique déforme l'image, et le cours range l'ombrage parmi ces distorsions : derrière un relief, une zone n'est jamais éclairée et reste noire.

L'étude fait de ce défaut un instrument. Le bord du cratère cache une partie du fond. Si la paroi est à peu près verticale et le fond plat, l'ombre a pour longueur L = h × tan θ, où h est la profondeur. Avec θ = 40°, un cratère profond de 60 m porte une ombre de 60 × 0,84 ≈ 50 m. Si la lave remonte de 20 m, l'ombre tombe à 34 m. Mesurer l'ombre sur chaque image revient donc à suivre le fond : h = L ÷ tan θ.

```figure
file: fig-2.svg
caption: Le bord du cratère cache une partie du fond, et la longueur de cette ombre donne la profondeur
scroll: Les ondes arrivent de biais dans le cratère, une ombre apparaît au pied de la paroi, puis raccourcit quand la lave fait monter le fond
steps:
- Le cratère, vu en coupe, fait 60 m de profondeur. Les ondes radar y entrent de biais, à 40° de la verticale.
- La paroi arrête une partie des ondes. Au pied, une bande de 50 m n'est jamais éclairée et reste noire sur l'image.
- La lave remonte de 20 m. Le même rayon rasant touche le fond plus tôt et l'ombre ne mesure plus que 34 m.
- On remonte de l'ombre à la profondeur en divisant par tan θ. Ici 34 m d'ombre donnent 40 m de profondeur.
```

C'est ce que les auteurs ont fait à Puʻuʻōʻō sur plus de trois ans. L'ombre mesurée a suivi les variations de hauteur du fond du cratère, ses gonflements comme son effondrement.

## Ce que la géométrie impose

La formule dit aussi où la méthode est fragile. L'ombre dépend autant de l'angle que de la profondeur. Le même cratère de 60 m donne 28 m d'ombre à 25° et 72 m à 50°.

```figure
file: fig-3.svg
caption: La longueur de l'ombre en fonction de la profondeur, pour trois angles d'incidence
scroll: Une droite relie la profondeur à l'ombre pour 40°, puis deux autres droites apparaissent pour 25° et 50° et écartent les réponses
steps:
- À 40° d'incidence, l'ombre est proportionnelle à la profondeur. Elle vaut 0,84 fois la profondeur.
- Un cratère de 60 m porte ainsi une ombre de 50 m.
- Si le satellite regarde sous un autre angle, la droite change. Elle est plus plate à 25° et plus raide à 50°.
- Le même cratère de 60 m donne alors une ombre de 28 à 72 m. Sans connaître l'angle, l'ombre ne dit rien de la profondeur.
```

Les auteurs le relèvent eux-mêmes : leurs estimations de profondeur sont sensibles avant tout à la géométrie d'acquisition et à l'angle d'incidence. Il faut donc comparer entre elles des images prises sous le même angle. Mes notes le disent à propos de la détection de changement : une partie des différences entre deux images vient de la trajectoire et des angles, et non du terrain.

La résolution fixe ensuite la précision. Si l'on repère le bout de l'ombre à 3 m près, la profondeur est connue à 3 ÷ 0,84 ≈ 3,6 m près. L'image radar est en plus granuleuse par nature. C'est le chatoiement : chaque pixel additionne les échos de nombreux petits éléments, et cette somme varie au hasard d'un pixel à l'autre. La limite de l'ombre en devient moins nette.

## Ce qu'il faut en retenir

Un volcan caché sous les nuages reste mesurable depuis l'orbite, avec de la trigonométrie de collège, à condition de connaître l'angle de visée. La formule a ses hypothèses : une paroi raide et un fond plat. Dans un cratère étroit, l'ombre atteint la paroi d'en face et cesse de renseigner. Une zone noire n'est pas non plus toujours une ombre, puisqu'une surface très lisse est noire elle aussi.

Les auteurs présentent d'ailleurs la rétrodiffusion comme un complément aux autres mesures, limité par la résolution du satellite, le bruit et les changements naturels de la surface. Le cours fait une remarque du même ordre : on sort facilement des cartes de changements, il reste ensuite compliqué de les interpréter. Le Kīlauea sert ici de banc d'essai parce que ce qui s'y est passé est déjà connu par les mesures au sol.

## Sources

- [Tracking Lava Flows from Space, Eos, 16 novembre 2026](https://eos.org/research-spotlights/tracking-lava-flows-from-space)
- [Satellite radar tracks lava flows and crater changes at Hawaii's Kilauea volcano, Phys.org, 16 novembre 2026](https://phys.org/news/2026-11-satellite-radar-tracks-lava-crater.html)
- [Dualeh, Ebmeier, Wright et Poland, Interpreting Synthetic Aperture Radar Backscatter During Effusive Eruptions, notice de l'université de Bristol](https://research-information.bris.ac.uk/en/publications/interpreting-synthetic-aperture-radar-backscatter-during-effusive/)
- [Article original, Journal of Geophysical Research: Solid Earth (DOI 10.1029/2026JB034913, page non accessible lors de la rédaction)](https://doi.org/10.1029/2026JB034913)
- [COSMO-SkyMed, eoPortal](https://www.eoportal.org/satellite-missions/cosmo-skymed)
- [The Rayleigh roughness criterion, ITC, université de Twente](https://ltb.itc.utwente.nl/541/concept/98358)
