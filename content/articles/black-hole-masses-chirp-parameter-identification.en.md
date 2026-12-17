---
title: "Weighing two black holes with a frequency curve"
summary: "The new gravitational-wave catalog reports black holes of 35 and 30 solar masses: those figures come out of a parameter identification, with its uncertainties and its limits."
hook: "Two black holes are weighed by finding the masses for which the calculation looks most like the received signal, and that signal pins down one combination of the two masses far better than either of them."
category: "perspective"
date: "2026-12-16"
written: "2026-12"
readingMinutes: 5
course: "Modélisation (1A)"
courseSlug: "modelisation-1a"
news:
  title: "490 signals in total: New LIGO-Virgo-KAGRA gravitational-wave catalog completes analysis of fourth observing run"
  source: "Max Planck Institute for Gravitational Physics (AEI)"
  url: "https://www.aei.mpg.de/1537519/490-signals-in-total-new-ligo-virgo-kagra-gravitational-wave-catalog-completes-analysis-of-fourth-observing-run"
  date: "2026-12-16"
---

On December 16, the LIGO-Virgo-KAGRA collaboration released its GWTC-6.0 catalog: 100 new gravitational waves, emitted by pairs of merging black holes, which brings the total to 490 detections since 2015. The clearest signal of the batch, GW250207, comes from two black holes of about 35 and 30 times the mass of the Sun, some 650 million light-years away. Nobody put these objects on a scale: the two numbers are the result of a model fit, which is exactly what my Modelling course calls an identification.

## Identifying means tuning a model to measurements

The course presents identification as the method to use "when it is not possible to measure the values of a model's parameters directly". We have a model which, for given parameters θ, predicts what we should observe. We measure. The error is the gap between the measurement and the prediction, and we look for the parameters that make the sum of the squared errors as small as possible: this is the least-squares criterion.

Here, the parameters are the masses. Two black holes orbiting each other lose energy, move closer and orbit faster and faster. The wave they emit therefore has a frequency that rises, slowly and then abruptly, until the merger. In the simplest model, how fast it rises depends on a single number, the chirp mass, equal to (m1 × m2)^(3/5) / (m1 + m2)^(1/5). For 35 and 30 solar masses, it is 28.2. The larger it is, the lower the frequency at a given instant before the merger.

```figure
file: fig-1.en.svg
caption: Three values of the chirp mass give three frequency curves, and only one goes through the measurements
scroll: Two grey candidate curves appear on either side of the measured points, then the orange curve comes through the middle of the points
steps:
- The white dots are frequencies measured during the last second before the merger, with a little noise. They are illustrative values, computed for a chirp mass of 28 solar masses.
- We try two models. At 20 solar masses, the curve runs above the points. At 40, it runs below. In both cases, the sum of the squared gaps is large.
- At 28 solar masses, the curve goes through the cloud of points and the sum of the squared gaps is at its minimum. This is the value the identification keeps.
```

## An identified parameter comes with its uncertainty

The course insists on a second point: once the value is found, we need to know how far to trust it. For measurement noise of variance σ², the covariance of the estimated parameters is proportional to σ². The less noise there is relative to the signal, the tighter the parameters.

A worked example shows it, using the course's method of combining variances. In the simple model, the chirp mass is proportional to f^(−11/5) × (df/dt)^(3/5), where f is the frequency and df/dt its slope. I take f = 50 Hz, where the calculation gives a slope of 257 Hz per second for a chirp mass of 28.2. Let us assume, for the sake of the example, an uncertainty of 1% on f and 5% on the slope. Each relative uncertainty is multiplied by the corresponding exponent, giving 2.2% and 3%, and the two then add in squares: √(2.2² + 3²) ≈ 3.7%. The chirp mass is therefore 28.2 ± 1.0 solar mass.

```figure
file: fig-2.en.svg
caption: The uncertainty of the two measurements propagates to the chirp mass
scroll: The uncertainties of the two measurements travel through the diagram from left to right, combine, then give the chirp mass with its margin
steps:
- We start from two measurements made on the signal, the frequency and its slope, each with an uncertainty chosen for the example.
- The chirp mass depends on f to the power −11/5 and on the slope to the power 3/5. Each relative uncertainty is multiplied by its exponent, which gives 2.2% and 3%.
- The two contributions are independent. They add in squares, not directly, and the total is 3.7%.
- Applied to 28.2 solar masses, this gives a margin of about one solar mass.
```

GW250207 has a signal-to-noise ratio of 69, the second highest ever recorded. This low relative noise is what made it possible to measure a subtle effect, precession, meaning the wobble of the orbital plane.

## What the signal does not separate

The course also names the opposite difficulty. When several sets of parameters give exactly the same output, we speak of non-identifiability: no amount of measurements will settle the matter. The simple model is a clear example. It only sees the chirp mass, yet 35 and 30, 50 and 22, or 70 and 16.5 all give 28.2. The three pairs produce the same rise in frequency.

```figure
file: fig-3.en.svg
caption: All the pairs of masses lying on the curve have the same chirp mass
scroll: From the point 35 and 30, a curve is drawn to the right, gains a dashed band around it, then a short orange stretch remains around the starting point
steps:
- Each point of the plane is a pair of black holes. The one announced for GW250207 is at 35 and 30 solar masses.
- All the pairs on this curve have a chirp mass of 28.2. The simple model gives them the same rise in frequency and cannot tell them apart.
- The uncertainty of one solar mass draws a band that is narrow across, but very long. The combination is well known, the split between the two masses is not.
- Separating the two masses takes a richer model, whose finer terms depend on how the mass is shared. It keeps only a stretch of the curve, drawn here as an illustration.
```

To separate the two masses, one has to measure higher-order terms in the evolution of the frequency, hence a richer model and a signal clean enough for those corrections to rise above the noise. This is the job of the waveform models that the catalog teams say they have improved.

## What to take away

"35 and 30 solar masses" is not a direct reading, it is the output of an optimisation problem, and it is worth what the model and the noise are worth. My calculation remains a classroom example: the collaboration fits the entire waveform with far more complete models, not a few frequency points, and my uncertainties of 1% and 5% are made up to illustrate the method. The press release says these analyses usually take several days of computation, and that a machine-learning method now provides first estimates within minutes.

The notion also has a limit that the course itself points out: the error contains the measurement noise, but also the gap between the model and the real system. Least squares say nothing about that second term. A wrong model, fitted to a very clean signal, gives wrong masses with small error bars.

## Sources

- [AEI, "490 signals in total: New LIGO-Virgo-KAGRA gravitational-wave catalog completes analysis of fourth observing run"](https://www.aei.mpg.de/1537519/490-signals-in-total-new-ligo-virgo-kagra-gravitational-wave-catalog-completes-analysis-of-fourth-observing-run)
- [Caltech, "LIGO, Virgo, and KAGRA Detect Nearly 500 Gravitational-Wave Signals"](https://www.caltech.edu/about/news/ligo-virgo-and-kagra-detect-nearly-500-gravitational-wave-signals)
- [IFAE, "100 new gravitational-wave signals from LIGO, Virgo and KAGRA challenge our understanding of the Universe"](https://www.ifae.es/news/2026/12/16/100-new-gravitational-wave-signals-from-ligo-virgo-and-kagra-challenge-our-understanding-of-the-universe/)
- [EurekAlert, press release of December 16, 2026](https://www.eurekalert.org/news-releases/1156266)
- [Wikipedia, "Chirp mass"](https://en.wikipedia.org/wiki/Chirp_mass)
