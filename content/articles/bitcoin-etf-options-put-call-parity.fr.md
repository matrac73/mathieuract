---
title: "Options sur l'ETF bitcoin : quatre calls pour un put, mais des prix liés"
summary: "Le premier jour des options sur le fonds bitcoin de BlackRock, les paris à la hausse ont écrasé les paris à la baisse en volume. La parité call-put explique pourquoi leurs prix, eux, ne peuvent pas se séparer."
hook: "Le premier jour des options sur le fonds bitcoin de BlackRock, on a échangé quatre paris à la hausse pour un à la baisse, mais l'arbitrage interdit au prix des uns de s'écarter du prix des autres."
category: "perspective"
date: "2024-11-19"
written: "2024-11"
readingMinutes: 5
course: "Marchés financiers (2A)"
courseSlug: "marches-financiers-2a"
news:
  title: "BlackRock Bitcoin ETF's 'unheard of' first-day options trading volume pushes BTC to new all-time high"
  source: "The Block"
  url: "https://www.theblock.co/post/327357/blackrock-bitcoin-etfs-unheard-of-first-day-options-trading-volume-pushes-btc-to-new-all-time-high"
  date: "2024-11-19"
---

## Ce qui s'est passé

Mardi 19 novembre 2024, les premières options sur IBIT ont commencé à coter aux États-Unis. IBIT est le fonds coté de BlackRock qui détient des bitcoins : acheter une part revient à détenir un petit morceau de bitcoin, par un compte-titres ordinaire. Le régulateur américain, la SEC, avait autorisé ces options le 20 septembre.

Le premier jour, 354 000 contrats ont changé de mains, pour un peu moins de 1,9 milliard de dollars d'exposition, selon le décompte de James Seyffart, analyste chez Bloomberg. Son collègue Eric Balchunas juge ce chiffre « du jamais vu pour un premier jour ». Surtout, 289 000 de ces contrats étaient des calls, contre 65 000 puts : 4,4 paris à la hausse pour un pari à la baisse. Le même après-midi, le bitcoin a touché 93 900 dollars, un record.

## Ce que dit le cours : deux paniers qui valent pareil

Une option est un droit, pas une obligation. Un call donne le droit d'acheter une part à un prix fixé d'avance, le prix d'exercice K, jusqu'à une date donnée, l'échéance. Un put donne le droit de vendre à ce prix. Le call rapporte si la part monte au-dessus de K, le put si elle descend en dessous.

Le cours de marchés financiers repose sur une hypothèse : l'absence d'opportunité d'arbitrage. Un arbitrage est un gain certain, sans mise et sans risque. Si deux paniers d'actifs rapportent exactement la même chose dans tous les scénarios, ils doivent coûter le même prix aujourd'hui. Sinon, on vend le plus cher, on achète le moins cher et on empoche la différence.

La parité call-put, que les sujets d'examen demandent d'utiliser comme un outil de base, applique cette idée à deux paniers. Le premier : acheter un call et vendre un put de même prix d'exercice et de même échéance. À l'échéance, si la part vaut S, ce panier rapporte toujours S − K, que la part ait monté ou baissé. Le second : acheter la part et emprunter de quoi rembourser K à l'échéance. Il rapporte aussi S − K. Les deux paniers ont donc le même prix aujourd'hui :

C − P = S − K actualisé

où C est le prix du call, P celui du put, S celui de la part, et « K actualisé » la somme à emprunter aujourd'hui pour devoir K à l'échéance.

```figure
file: fig-1.svg
caption: Un call acheté et un put vendu rapportent ensemble la même chose que la part financée par un emprunt
scroll: Les gains du call puis du put vendu se tracent, puis leur somme apparaît comme une seule droite orange.
steps:
- Le call acheté ne rapporte rien tant que la part reste sous le prix d'exercice de 50 dollars, puis gagne un dollar par dollar de hausse.
- Le put vendu ne coûte rien au-dessus de 50 dollars, et perd un dollar par dollar de baisse en dessous.
- Additionnés, les deux forment une droite : le gain vaut toujours le prix de la part moins 50 dollars, comme si l'on détenait la part en devant 50 dollars.
```

Je prends des chiffres ronds, choisis pour l'illustration et non relevés sur le marché. La part vaut 50 dollars, le prix d'exercice est de 50 dollars, l'échéance est dans un mois, et il faut emprunter 49,80 dollars aujourd'hui pour devoir 50 dollars dans un mois. La parité impose C − P = 50 − 49,80 = 0,20 dollar. Si le call vaut 4,00 dollars, le put vaut donc 3,80 dollars.

Supposons qu'une foule d'acheteurs pousse le call à 4,50 dollars sans que le put bouge. Je vends le call (+4,50), j'achète le put (−3,80), j'achète la part (−50) et j'emprunte 49,80 dollars. Il me reste 0,50 dollar en poche. À l'échéance, la part, le put et le call vendu valent ensemble 50 dollars quoi qu'il arrive, juste de quoi rembourser l'emprunt. Les 0,50 dollar sont gagnés sans risque. Tant que cet écart existe, des professionnels répètent l'opération, ce qui fait baisser le call, monter le put ou monter la part, jusqu'à ce que l'égalité revienne.

```figure
file: fig-2.svg
caption: Quand la demande pousse le call seul, l'arbitrage ramène l'égalité en faisant monter le put
scroll: Le tableau se remplit ligne par ligne, un écart de 0,50 dollar est encadré, puis une dernière ligne le referme.
steps:
- À l'équilibre, le call vaut 4,00 dollars et le put 3,80 dollars. Leur différence, 0,20 dollar, est égale au prix de la part moins l'emprunt.
- La foule achète des calls et pousse leur prix à 4,50 dollars. La différence passe à 0,70 dollar alors que la part et l'emprunt n'ont pas bougé.
- Les deux paniers rapportent la même chose mais ne coûtent plus le même prix. Vendre le plus cher et acheter l'autre rapporte 0,50 dollar sans risque.
- Les arbitragistes agissent jusqu'à refermer l'écart. Ici le put monte à 4,30 dollars : il a renchéri alors que presque personne n'en demandait.
```

## Ce que cela fait comprendre du 19 novembre

Le chiffre de 4,4 calls pour un put mesure des volumes, c'est-à-dire qui veut quoi. Il ne dit pas que les calls sont devenus chers par rapport aux puts, parce que la parité l'interdit. L'enthousiasme des acheteurs de calls ne peut se loger qu'à deux endroits. Soit les options renchérissent toutes ensemble, calls et puts de même prix d'exercice. Soit c'est la part elle-même qui monte.

Ce second canal est concret. Celui qui vend un call à la foule ne veut pas parier contre elle : il se couvre en achetant des parts du fonds, et le fonds achète alors des bitcoins. C'est le mécanisme que décrit le commentateur Ran Neuner, cité par Cointelegraph : des achats nets du fonds, qui provoquent des achats nets de bitcoin. La parité explique pourquoi cette pression ne reste pas enfermée dans le marché des options.

```figure
file: fig-3.svg
caption: Les volumes de calls et de puts peuvent diverger, pas leurs prix
scroll: Deux barres de volumes apparaissent, puis leur rapport, puis la relation qui lie les prix.
steps:
- Le premier jour, 289 000 calls ont été échangés contre 65 000 puts.
- Cela fait 4,4 calls pour un put : les acheteurs parient surtout sur la hausse.
- Les prix, eux, restent liés par la parité. La demande de calls se retrouve dans le prix des puts ou dans celui de la part.
```

## Ce que la parité ne dit pas

L'égalité exacte vaut pour des options européennes, exerçables seulement à l'échéance. Les options sur IBIT sont américaines : on peut les exercer à tout moment. Un exercice d'examen du cours montre qu'un call américain vaut autant qu'un call européen. Ce n'est pas vrai du put, qui vaut un peu plus. L'égalité devient alors un encadrement : dans mon exemple, C − P est compris entre 0 et 0,20 dollar. L'attache est moins serrée, mais elle tient toujours.

La parité suppose aussi que l'on peut acheter, vendre et emprunter sans frais ni limite. En pratique il y a des frais, et un plafond de 25 000 contrats par intervenant sur ces options. Enfin, elle ne dit rien du niveau des prix. Elle ne sait pas si le bitcoin vaut 93 900 dollars ou la moitié : elle dit seulement que, ce prix étant donné, le call et le put ne peuvent pas raconter deux histoires différentes.

## Sources

- [The Block, « BlackRock Bitcoin ETF's 'unheard of' first-day options trading volume pushes BTC to new all-time high », 19 novembre 2024](https://www.theblock.co/post/327357/blackrock-bitcoin-etfs-unheard-of-first-day-options-trading-volume-pushes-btc-to-new-all-time-high)
- [The Block, « Spot Bitcoin ETF options trading goes live: What traders need to know », 19 novembre 2024](https://www.theblock.co/post/327306/spot-bitcoin-etf-options-trading-goes-live-what-traders-need-to-know)
- [CoinDesk, article du 20 novembre 2024 sur le premier jour des options IBIT](https://www.coindesk.com/markets/2024/11/20/bitcoin-etf-options-attract-2b-on-day-one-shifting-btcs-market-structure)
- [Cointelegraph, article du 20 novembre 2024 sur le premier jour des options IBIT](https://cointelegraph.com/news/blackrock-bitcoin-etf-options-unheard-of-day-one-volume)
- [SEC, décision n° 34-101128 du 20 septembre 2024 autorisant les options sur IBIT (résumé lu dans les résultats de recherche)](https://sec.gov/files/rules/sro/ise/2024/34-101128.pdf)
- Cours de Marchés financiers (2A), CentraleSupélec : examen final 2024-2025, exercices « Chooser option » et « American/European option ».
