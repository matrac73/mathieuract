---
title: "Roman telescope: erasing a cosmic ray without averaging"
summary: "The first images from the Roman telescope were cleaned of pixels corrupted by cosmic rays. The median filter from my image processing course explains why an outlier is discarded instead of averaged, and why Roman does it in time instead of in space."
hook: "To erase a pixel corrupted by a cosmic ray from a picture of the sky, averaging its neighbours spreads the stain, while taking the middle value ignores it, at the cost of the finest stars."
category: "perspective"
date: "2026-12-07"
written: "2026-12"
readingMinutes: 5
course: "Traitement d_images numériques (2A)"
courseSlug: "traitement-d-images-numeriques-2a"
news:
  title: "NASA Releases First Images From Nancy Grace Roman Space Telescope"
  source: "NASA"
  url: "https://nasa.gov/news-release/nasa-releases-first-images-from-nancy-grace-roman-space-telescope"
  date: "2026-12-07"
---

## Seven images, and a clean-up

On 7 December 2026, NASA presented the first seven images from the Nancy Grace Roman Space Telescope, launched on 30 August. The one of the Carina Nebula exceeds a billion pixels, and the largest, towards the centre of the Milky Way, holds more than ten billion. The telescope is still being commissioned: science observations are due to start by 1 January 2027.

National Geographic tells the story behind the scenes. Before release, the image processing team removed several defects: pixels corrupted by cosmic rays, the dark patch that a very bright star leaves on the next exposure, and a tiny fibre sitting on one detector, nicknamed "the worm". A cosmic ray is a very energetic particle coming from space. When it crosses the sensor, it dumps a large amount of charge into one pixel at once, and that pixel becomes far too bright for reasons that have nothing to do with the sky.

How do you remove a wrong pixel? The first idea is to replace it with the average of its neighbours. My image processing course explains why that is a bad idea.

## The mean spreads, the median ignores

In this course, filtering an image means replacing each pixel with a computation on its neighbourhood, for example the 3 × 3 square of pixels around it. The mean filter takes the average of the nine values. The median filter sorts them and keeps the middle one, the fifth.

Two questions from the mid-term exams are exactly on our topic. The 2025 paper asks: "Can an averaging filter attenuate impulse noise?". Impulse noise means a few isolated pixels whose value no longer has anything to do with the scene, which is what a cosmic ray produces.

Take a patch of sky where pixels read about 11, with one pixel hit and reading 250.

```figure
file: fig-1.en.svg
caption: On the same neighbourhood, the mean keeps a trace of the hit, the median does not
scroll: The square of nine pixels stays in place, and the computation of the mean, then of the median, appears to its right
steps:
- Nine neighbouring pixels. Eight measure the sky background, between 10 and 12. The centre one was hit by a cosmic ray and reads 250.
- The mean adds up everything, intruder included. 337 divided by 9 gives about 37, more than three times the sky level.
- The median sorts the nine values and keeps the fifth. The 250 sits at the end of the line and carries no weight, whatever its level.
```

The mean does attenuate the impulse, from 250 to 37, but it does not remove it. It does worse: each of the nine pixels whose neighbourhood contains the intruder gets its share. One wrong pixel at 250 becomes a square of nine wrong pixels at 37. The median answers 11 everywhere. Whether the intruder reads 250 or 25,000 makes no difference, since only its rank matters.

```figure
file: fig-2.en.svg
caption: One row of the image before filtering, after the mean and after the median
scroll: On the profile of a row of pixels, the mean curve and then the median curve are laid over the raw image, before a frame points at the star that vanished
steps:
- A row of nine pixels. The sky reads 11, a faint star fits in a single pixel at 60, and a cosmic ray pushed another pixel to 250.
- After the mean filter, the hit is no longer a spike but a plateau at 37, three pixels wide. On the full image, it is a square of nine pixels.
- After the median filter, the row is flat at 11. The hit is gone without a trace.
- The faint star is gone too. For the median, a single pixel brighter than its neighbours is an intruder, whether it comes from the sky or from a particle.
```

## What this says about Roman's images

The previous diagram shows the limit of the median filter for an astronomer. It judges a pixel on a single criterion, its resemblance to its neighbours. But a telescope is built to see fine, isolated points. A median filter run over the whole image would erase the hits and, with them, the faintest stars.

The documentation of Roman's data processing shows how the problem is worked around. The principle of the median filter is kept, but in time instead of space. During an exposure, each pixel is read several times without being reset. Under the light of a star, its charge rises steadily. A cosmic ray causes a sudden jump between two readouts. The software looks for these discontinuities, flags them when they exceed a statistical threshold (4.5 standard deviations by default), then measures the slope on the remaining readouts.

```figure
file: fig-3.en.svg
caption: Read several times during the exposure, a pixel gives the cosmic ray away with a jump
scroll: The steady rise of a healthy pixel is joined by that of a pixel that was hit, whose jump then lights up in orange
steps:
- A pixel lit by a star, read eight times during the exposure (the number is illustrative). The charge rises in a straight line, and the slope is what measures the light received.
- The same pixel, hit by a cosmic ray between the fourth and fifth readouts. The charge jumps, then resumes the same slope.
- The jump is spotted and discarded. The slope, measured before and after, is still the right one. The star is kept, because it never makes a jump.
```

The logic is the same as in the median: an outlier is set aside, not diluted. Only the neighbourhood has changed. A star's neighbours in space do not look like it, while its successive readouts all look alike.

## What to take away

Against rare and huge errors, the mean is the wrong tool, because it gives each value a weight proportional to its size. Order statistics such as the median only look at rank.

The reverse does not hold, and the 2026 paper makes you say so: "Can Gaussian noise be attenuated by a median filter?". Gaussian noise is a small error present on every pixel. The median attenuates it, but less well than the mean, which is made for that. Each filter matches an assumption about the shape of the error.

Finally, the notion does not settle everything the team corrected. The trace of a bright star and "the worm" cover many neighbouring pixels. At that scale, they are the majority of the neighbourhood, and a 3 × 3 median would leave them intact.

## Sources

- [NASA, "NASA Releases First Images From Nancy Grace Roman Space Telescope", 7 December 2026](https://nasa.gov/news-release/nasa-releases-first-images-from-nancy-grace-roman-space-telescope)
- [National Geographic, "These Are the First Dazzling Images from NASA's Newest Space Telescope", 7 December 2026](https://www.nationalgeographic.com/science/article/nasa-nancy-grace-roman-space-telescope-first-images)
- [Eos, "Dawn of the Roman Era", 7 December 2026](https://eos.org/research-and-developments/dawn-of-the-roman-era)
- [NPR, "First images from NASA's Roman Space Telescope capture the universe like never before", 7 December 2026](https://www.nhpr.org/2026-12-07/first-images-from-nasas-roman-space-telescope-capture-the-universe-like-never-before)
- [STScI, Roman Data Handbook, "Exposure Level Pipeline"](https://roman-docs.stsci.edu/data-handbook/roman-wfi-data-pipelines/exposure-level-pipeline)
