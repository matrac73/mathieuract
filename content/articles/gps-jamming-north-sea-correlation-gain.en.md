---
title: "GPS jamming over the North Sea: a signal weaker than the noise"
summary: "On 9 November, dozens of aircraft lost GPS for twenty minutes. Cross-correlation and the signal-to-noise ratio explain why this signal is so easy to jam."
hook: "The GPS signal arrives weaker than the noise and only emerges through a resemblance calculation, so a transmitter that adds enough noise is all it takes to leave dozens of aircraft without a position."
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

On the evening of 9 November 2026, aircraft flying over the Netherlands, Belgium, eastern England and north-western Germany lost satellite positioning for about twenty minutes. An analysis of tracking data by the Flemish broadcaster VRT NWS counts about 80 affected aircraft, most of them at high altitude; another tracking site counts around fifty. Seven flights on approach to Amsterdam Schiphol reported navigation problems and landed normally with help from controllers. Dutch air traffic control considers deliberate jamming plausible, although the cause has not been established, and the Dutch Authority for Digital Infrastructure is investigating.

What interests me here is not who did the jamming, but why a single transmitter can manage it over four countries at once. The answer lies in two notions from my signal processing course: the signal-to-noise ratio and cross-correlation.

## A signal you cannot see

The course writes what an antenna receives as x = u + b, where u is the useful signal and b the noise, meaning everything else: the electronic agitation of the receiver, other transmissions. The signal-to-noise ratio is the quotient of their powers, SNR = Pu / Pb. It is often expressed in decibels (dB), 10 × log10(SNR): 0 dB when signal and noise are equal, −20 dB when the signal is a hundred times weaker.

The GPS signal sits on the negative side of that scale. The European Space Agency's documentation says it plainly: the signal is so noisy that nothing can be made out from a single measurement. The receiver copes because it knows in advance what it is looking for. Every millisecond, each satellite repeats a code of 1,023 values, +1s and −1s in a fixed order, and the receiver holds a copy of it.

```figure
file: fig-1.en.svg
caption: The receiver finds a known code inside a signal where only noise is visible
scroll: The noisy signal appears, then the known code, then the resemblance curve from which a peak emerges
steps:
- The antenna receives a signal dominated by noise. The satellite's code is in there, but far weaker than the noise, so invisible to the eye.
- The receiver holds a copy of the satellite's code, a fixed sequence of 1,023 values, +1 or −1, that repeats every millisecond.
- It slides this copy along the received signal and measures, for each shift, how much the two resemble each other. Almost everywhere, the result is close to zero.
- For a single shift, the copy lines up with the hidden code and the resemblance peaks. That shift gives the travel time of the signal, hence the distance to the satellite.
```

## Correlation adds up the signal faster than the noise

This resemblance measure is called cross-correlation. My course notes define it as the scalar product between one signal and a delayed version of another: multiply the two value by value, then add everything up.

Take a numerical example. Each received value contains the code with an amplitude of 0.1 and noise with a typical amplitude of 1. In power, the ratio is 0.1² / 1² = 0.01, or −20 dB. When the copy is properly aligned, each product contributes +0.1 on the signal side, always in the same direction: after N values, the accumulated signal is 0.1 × N. The noise pulls sometimes up, sometimes down. The course models it as white noise, whose successive values are uncorrelated: their contributions partly cancel and the sum only grows like √N.

```figure
file: fig-2.en.svg
caption: When N values are added up, the signal grows like N and the noise like √N
scroll: The noise curve is drawn, then the signal line crosses it at N = 100 and rises well above it at N = 1,023
steps:
- We add up N received values, multiplied by the code. The noise is worth 1 per value and pulls at random in both directions, so its sum only grows like √N.
- The signal is worth only 0.1 per value, but it always pushes the same way. Its sum grows like 0.1 × N, in a straight line.
- At N = 100 the two are equal, with an amplitude of 10 each. Before that point the noise wins. After it, the signal takes over.
- After the 1,023 values of the code, the signal reaches 102 and the noise 32. The signal is 3.2 times stronger in amplitude, which is 10 times in power.
```

The signal-to-noise ratio in power is therefore multiplied by N. With N = 1,023 it goes from 0.01 to about 10, that is from −20 dB to +10 dB. This 30 dB gain is the whole margin the receiver has in this example. Real receivers add up for longer to gain more, but the principle is the same.

## What the jammer does

A jammer does not need to know the code or to imitate the satellite. It only has to emit noise on the same frequency, which raises Pb in the denominator. Since received power falls with the square of the distance, a transmitter a few hundred kilometres away has the advantage over a satellite in orbit.

```figure
file: fig-3.en.svg
caption: The correlation gain is fixed, so noise a thousand times stronger makes the peak disappear
scroll: The bars show the signal-to-noise ratio before and after correlation, without and then with a jammer
steps:
- Without a jammer, the received signal is a hundred times weaker than the noise, or −20 dB. It sits below the equality line.
- Correlation over 1,023 values multiplies this ratio by 1,023, or +30 dB. The signal moves to +10 dB, above the noise, and the peak emerges.
- A jammer that multiplies the noise by 1,000 brings the received ratio down to −50 dB.
- Correlation still adds 30 dB, no more. We only climb back to −20 dB, below the equality line. The peak is drowned and the receiver no longer has a position.
```

The important point is that the correlation gain is set by the length of the code. It protects against ordinary noise, not against noise that someone raises on purpose. This also explains the extent of the outage: according to an analysis quoted in the Dutch press, the possible source was at sea level, 150 to 200 km north of the island of Texel. An aircraft at high altitude sees far beyond the horizon, so it picks up such a transmitter from a long way off, which is consistent with most of the affected aircraft flying high.

## What the notion does not say

This calculation explains the fragility, not the origin. The presence of Russian ships in the area was noted by the press, but the published analyses can neither attribute the jamming to them nor rule them out. My figures are an example to show the mechanism, not the actual power levels of 9 November, which nobody has published.

Nor does the notion cover spoofing, where the attacker transmits a fake signal carrying the right code: correlation then does produce a peak, but in the wrong place. Finally, it is a reminder of why aviation keeps backup systems that do not rely on satellites, such as landing guidance from ground-based beacons. That evening, it was those systems, together with the controllers, that kept anything serious from happening.

## Sources

- [AeroTime, "Suspected GPS jamming affects 80 aircraft, disrupts Schiphol approaches", 16 November 2026](https://www.aerotime.aero/articles/schiphol-gps-jamming-80-aircraft-north-sea)
- [IO+, "GPS disruption affects dozens of aircraft over the Netherlands", 16 November 2026](https://ioplus.nl/en/posts/gps-disruption-affects-dozens-of-aircraft-over-the-netherlands)
- [RTÉ Brainstorm, article on jamming and spoofing of satellite navigation in aviation, April 2026](https://rte.ie/brainstorm/2026/0413/1567940-aviation-satellite-systems-jamming-spoofing-interference-disruption/)
- [ESA Navipedia, "Baseband Processing"](https://gssc.esa.int/navipedia/index.php/Baseband_Processing)
- [ESA Navipedia, "GPS Signal Plan"](https://gssc.esa.int/navipedia/index.php/GPS_Signal_Plan)
- [Wikipedia, "GPS signals"](https://en.wikipedia.org/wiki/GPS_signals)
- [Wikipedia, "Direct-sequence spread spectrum"](https://en.wikipedia.org/wiki/Direct-sequence_spread_spectrum)
