---
title: "Two cables cut in the Baltic: what routing absorbed"
summary: "Two submarine cables were severed in the Baltic Sea within two days. RIPE NCC measurements show a few extra milliseconds and no loss: IP routing found other paths."
hook: "Two Internet cables were cut on the Baltic seabed and almost nobody felt it, because data never follows a fixed path and there was room left on the other cables."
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

## Two cuts in less than twenty-four hours

On the morning of Sunday 17 November, the BCS East-West Interlink cable, 218 km of fibre between Lithuania and the Swedish island of Gotland, stops working. During the following night it is the turn of C-Lion1, 1,173 km between Helsinki and Rostock, in Germany. Its operator, Cinia, says that every fibre in the cable is affected and that such damage hardly happens without outside interference. The German and Finnish foreign ministers say they are "deeply concerned" and an investigation is under way.

On 20 November, the RIPE NCC, the body that allocates IP addresses in Europe, publishes a first analysis. It runs probes, called anchors, that ping each other every four minutes. A ping is a small message that the target machine answers, which makes it possible to time the round trip. The result fits in one line: slightly longer delays on a minority of paths, and no rise in losses.

## What the course says: IP promises no path

The Internet splits data into packets. Each packet carries the IP address of its recipient and hops from router to router. A router is a machine connected to several networks: it reads the destination address, compares it with its routing table and sends the packet to the right neighbour.

The course stresses a point that first looks like a weakness. The IP protocol works in "best effort" mode: it guarantees neither delivery, nor delay, nor the path followed. The path is not written anywhere in advance. It results from the routing tables, and those tables are computed by shortest-path algorithms: Dijkstra, when the router knows the whole map of the network, or Bellman-Ford, when each router only talks to its neighbours.

When a link disappears, the routers redo the computation on the map that remains. If another path exists, packets take it, and the sender has nothing to do.

```figure
file: fig-1.en.svg
caption: A small made-up network of five routers: the shortest path from A to D before and after a cut
scroll: The direct orange path from A to D disappears when the link is cut, then a new orange path is drawn through E.
steps:
- Five routers joined by six links. The number on each link is its cost, here the crossing time in milliseconds. This example is invented to illustrate the computation.
- The shortest-path algorithm picks the direct link from A to D, which costs 6 ms. The routing tables therefore send packets that way.
- The direct link is cut. The routers remove it from their map and recompute.
- Two paths remain, 11 ms via B and C, 10 ms via E. Packets now go through E. Nothing is lost, the trip costs 4 ms more.
```

## Turning milliseconds into kilometres

The course also gives what is needed to put a number on a detour. Propagation time equals distance divided by signal speed, and in a cable that speed is about 0.7 times the speed of light, or 210,000 km per second. A ping travels there and back: 105 km of extra route therefore adds 1 ms.

As a reference, the 1,173 km of C-Lion1 amount to about 11 ms of round trip. Between Germany and Finland, the RIPE NCC observes increases of 5 ms or more on about 20% of the measured paths. That corresponds to a detour of at least 500 km. Between Sweden and Lithuania, the 10% most affected paths take 10 to 20 ms more, that is 1,000 to 2,000 extra kilometres if all of that delay comes from distance. This is the order of magnitude of a bypass over land or through another cable in the region.

```figure
file: fig-2.en.svg
caption: Delay added to a ping as a function of detour length, at 0.7 times the speed of light
scroll: A straight line is drawn, then a first point lands at 5 ms, and finally an orange segment covers the 10 to 20 ms range.
steps:
- In a fibre, the signal covers 210,000 km per second. A ping makes the round trip, so every 105 km of detour adds 1 ms.
- A 5 ms increase, as on part of the paths between Germany and Finland, corresponds to about 525 km of extra route.
- The 10 to 20 ms recorded on the most affected paths between Sweden and Lithuania correspond to 1,050 to 2,100 km of detour.
```

## No losses, hence some margin

The second lesson comes from another sentence of the course: a router stores packets in queues and, when the queues are full, it drops packets. If the diverted traffic had saturated the remaining cables, the pings would have shown losses, and delays swelling little by little.

That is not what the RIPE NCC sees. About 80% of the paths between Sweden and Lithuania, and 70% between Germany and Finland, do not change at all. The others jump at once, in a clean step, then stay stable. Packet loss does not move at the time of the cuts. A clean step without loss is the signature of a path that is longer but not congested. The authors conclude that there was enough backup capacity for this event.

```figure
file: fig-3.en.svg
caption: Share of paths slowed down after each cut, according to RIPE Atlas anchors
scroll: A first bar appears for Sweden and Lithuania, a second one for Germany and Finland, then an orange box states the finding on losses.
steps:
- Between 15 Swedish anchors and 5 Lithuanian ones, about 80% of paths keep the same delay. The remaining 20% slow down.
- Between 100 German anchors and 12 Finnish ones, about 70% of paths are unchanged and 30% slow down, mostly by a few milliseconds.
- In both cases, packet loss does not rise at the time of the cut. Router queues did not overflow, the backup paths had room.
```

## What routing does not guarantee

What I take from this is that the absence of any guarantee on the path, which looks like a flaw in the list of IP's properties, is precisely what made these cuts almost invisible. A network that promised a fixed route would go down with its cable.

But routing does not create paths, it chooses among those that exist. The authors say so themselves: measurement shows resilience after the fact, and they do not know what would happen if one more link were severed. Their anchors do not cover every network in the countries concerned, and they cannot check which paths actually ran through the damaged cables. Finally, the shortest path of the course is a simplification: between operators, routes also depend on commercial transit and peering agreements, so a cable that is physically available is not necessarily usable by everyone.

## Sources

- [Does the Internet Route Around Damage? - Baltic Sea Cable Cuts, RIPE Labs, 20 November 2024](https://labs.ripe.net/author/emileaben/does-the-internet-route-around-damage-baltic-sea-cable-cuts/)
- [Baltic Sea cables cut, The Register, 19 November 2024](https://www.theregister.com/2024/11/19/baltic_sea_cables_cut/)
- [C-Lion1 breaks in the Baltic Sea, Submarine Networks, 19 November 2024](https://www.submarinenetworks.com/en/systems/intra-europe/sea-lion/c-lion1-breaks-in-the-baltic-sea,-no-evidence-of-intentional-damage)
