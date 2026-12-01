---
title: "At Kīlauea, a radar shadow gives the depth of the crater"
summary: "A study revisits 272 radar images of Kīlauea: the roughness of the lava and the length of the shadow cast by the crater rim are enough to follow an eruption through the clouds."
hook: "A radar in orbit can follow a volcano's crater through the clouds because it lights the ground itself, and the length of the shadow cast by the rim gives the depth of the crater."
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

On 16 November 2026, Eos magazine covered a study published in the Journal of Geophysical Research: Solid Earth. Four researchers went back to 272 radar images of Kīlauea, in Hawaiʻi, taken between August 2010 and December 2013 by the Italian COSMO-SkyMed satellites. They show that these images make it possible to follow advancing lava flows, the outline of a lava lake and the height of the floor of Puʻuʻōʻō crater, including during a major collapse. Their measurements broadly agree with what observers had recorded on site.

## A radar brings its own light

An optical satellite photographs sunlight reflected by the ground. It needs daylight and a clear sky, which an erupting volcano rarely offers, between its gas plume and the clouds. The Earth Observation course sums up the difference in one line: in optics the Sun is the source, in radar "we are our own emitter". The satellite sends a radio wave, waits for the echo and measures its intensity. My notes add that radar is not hindered by rain, snow or clouds.

The resulting image is black and white, and the course gives the reading key: black, I receive nothing; white, I receive everything. The share of the wave that comes back to the satellite is called backscatter. It depends mostly on the roughness of the ground. A smooth surface behaves like a mirror: the wave arrives at a slant and leaves on the other side, away from the satellite. A rough surface scatters it in every direction, and some of it comes back.

```figure
file: fig-1.en.svg
caption: A smooth surface sends the radar wave elsewhere, a rough surface sends part of it back to the satellite
scroll: The radar wave arrives at a slant on two kinds of ground, bounces away from the smooth one and partly returns from the rough one
steps:
- The satellite sends its own radio wave, at a slant, 40° from the vertical in this example. The wave goes through clouds and the volcano's plume.
- On a smooth surface, the wave bounces as on a mirror and leaves on the other side. The satellite receives nothing and the pixel is dark.
- On a rough surface, the wave is scattered in every direction. Part of it returns to the satellite and the pixel is bright.
- The boundary between smooth and rough depends on the wavelength. For COSMO-SkyMed, which transmits at 3.1 cm, it sits at about 5 mm of relief.
```

Smooth or rough is indeed judged against the wavelength. The Rayleigh criterion, which the course refers to, says a surface is smooth if its bumps are smaller than λ ÷ (8 × cos θ), where λ is the wavelength and θ the incidence angle, meaning the angle between the wave and the vertical. COSMO-SkyMed transmits in X band, at 9.6 GHz, so λ = 3.1 cm. For an angle of 40°, which I take as an example, the threshold is 3.1 ÷ (8 × 0.77) ≈ 0.5 cm. In L band (λ = 20 cm), it would rise to 3.3 cm. The course uses the example of a road made of small gravel: smooth in L band, rough in X band. Lava whose texture changes at that scale therefore changes shade in the image, and this is how the outline of a lake or a flow can show up.

## The shadow as a ruler

An imaging radar always looks sideways. If it looked straight down, two points at the same distance, one on the left and one on the right, would give the same echo. This oblique view distorts the image, and the course lists shadowing among these distortions: behind a relief, an area is never lit and stays black.

The study turns this flaw into an instrument. The crater rim hides part of the floor. If the wall is roughly vertical and the floor flat, the shadow has length L = h × tan θ, where h is the depth. With θ = 40°, a crater 60 m deep casts a shadow of 60 × 0.84 ≈ 50 m. If the lava rises by 20 m, the shadow drops to 34 m. Measuring the shadow in each image therefore amounts to following the floor: h = L ÷ tan θ.

```figure
file: fig-2.en.svg
caption: The crater rim hides part of the floor, and the length of that shadow gives the depth
scroll: The waves enter the crater at a slant, a shadow appears at the foot of the wall, then shortens as lava raises the floor
steps:
- The crater, seen in cross-section, is 60 m deep. The radar waves enter at a slant, 40° from the vertical.
- The wall stops part of the waves. At its foot, a 50 m strip is never lit and stays black in the image.
- The lava rises by 20 m. The same grazing ray reaches the floor sooner and the shadow is now only 34 m long.
- Dividing the shadow by tan θ gives the depth. Here a 34 m shadow means a depth of 40 m.
```

This is what the authors did at Puʻuʻōʻō over more than three years. The measured shadow followed the changes in the height of the crater floor, its inflation as well as its collapse.

## What geometry imposes

The formula also shows where the method is fragile. The shadow depends on the angle as much as on the depth. The same 60 m crater gives a 28 m shadow at 25° and a 72 m shadow at 50°.

```figure
file: fig-3.en.svg
caption: Shadow length as a function of depth, for three incidence angles
scroll: A straight line links depth to shadow for 40°, then two more lines appear for 25° and 50° and spread the answers apart
steps:
- At a 40° incidence angle, the shadow is proportional to the depth. It is 0.84 times the depth.
- A 60 m crater therefore casts a 50 m shadow.
- If the satellite looks from another angle, the line changes. It is flatter at 25° and steeper at 50°.
- The same 60 m crater then gives a shadow of 28 to 72 m. Without the angle, the shadow says nothing about the depth.
```

The authors note it themselves: their depth estimates are sensitive above all to the acquisition geometry and the incidence angle. So images must be compared with others taken from the same angle. My notes say so about change detection: part of the difference between two images comes from the trajectory and the angles, not from the ground.

Resolution then sets the precision. If the tip of the shadow is located to within 3 m, the depth is known to within 3 ÷ 0.84 ≈ 3.6 m. A radar image is also grainy by nature. This is speckle: each pixel adds up the echoes of many small elements, and this sum varies at random from one pixel to the next. The edge of the shadow becomes less sharp.

## What to take away

A volcano hidden under clouds can still be measured from orbit, with school-level trigonometry, provided the viewing angle is known. The formula has its assumptions: a steep wall and a flat floor. In a narrow crater, the shadow reaches the opposite wall and stops being informative. A black area is not always a shadow either, since a very smooth surface is black too.

The authors themselves present backscatter as a complement to other measurements, limited by satellite resolution, noise and natural changes of the surface. The course makes a similar remark: change maps are easy to produce, and interpreting them remains difficult. Kīlauea serves here as a test bench because what happened there is already known from ground measurements.

## Sources

- [Tracking Lava Flows from Space, Eos, 16 November 2026](https://eos.org/research-spotlights/tracking-lava-flows-from-space)
- [Satellite radar tracks lava flows and crater changes at Hawaii's Kilauea volcano, Phys.org, 16 November 2026](https://phys.org/news/2026-11-satellite-radar-tracks-lava-crater.html)
- [Dualeh, Ebmeier, Wright and Poland, Interpreting Synthetic Aperture Radar Backscatter During Effusive Eruptions, University of Bristol record](https://research-information.bris.ac.uk/en/publications/interpreting-synthetic-aperture-radar-backscatter-during-effusive/)
- [Original paper, Journal of Geophysical Research: Solid Earth (DOI 10.1029/2026JB034913, page not accessible at the time of writing)](https://doi.org/10.1029/2026JB034913)
- [COSMO-SkyMed, eoPortal](https://www.eoportal.org/satellite-missions/cosmo-skymed)
- [The Rayleigh roughness criterion, ITC, University of Twente](https://ltb.itc.utwente.nl/541/concept/98358)
