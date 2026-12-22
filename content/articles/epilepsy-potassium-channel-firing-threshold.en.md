---
title: "Epilepsy: a drug that raises the threshold of neurons"
summary: "The FDA is reviewing azetukalner, which opens potassium channels in neurons: the notion of bifurcation explains why a small outward current can silence a weakly excited cell and barely change a strongly driven one."
hook: "The epilepsy drug now under review in the United States raises the threshold at which a neuron fires: in theory, it mostly calms weakly excited cells without switching off the others."
category: "perspective"
date: "2026-12-01"
written: "2026-12"
readingMinutes: 5
course: "Systèmes dynamiques en neuroscience (2A)"
courseSlug: "systemes-dynamiques-en-neuroscience-2a"
news:
  title: "Xenon Announces FDA Acceptance of New Drug Application for Azetukalner as a Treatment for Focal Seizures"
  source: "Xenon Pharmaceuticals, press release carried by Finviz"
  url: "https://finviz.com/news/428771/xenon-announces-fda-acceptance-of-new-drug-application-for-azetukalner-as-a-treatment-for-focal-seizures"
  date: "2026-12-01"
---

On December 1, the drug company Xenon announced that the FDA, the US medicines agency, had agreed to review its application for azetukalner. This pill targets focal seizures, those that start in one specific region of the brain. It is not an approval yet: the decision is expected by September 17, 2027. The drug opens certain channels in neurons a little wider. They are called Kv7, and they let potassium out. Why can such a modest leak calm a cell?

## A neuron has a tipping point

A neuron receives current from its neighbours. If it receives enough, it emits action potentials, which are brief electrical pulses. Their number per second is called the firing rate. An exercise in the course shows a measurement of this rate: it is zero below 30 pA (a picoampere, pA, is a millionth of a millionth of an ampere), then it rises gradually with the current.

The solution explains this with a bifurcation, meaning a change in the nature of the behaviour when a parameter crosses a critical value. Below 30 pA, the neuron has a stable resting state, which holds it. Above, that state no longer exists: the electrical potential of the cell, written V, rises, produces a pulse, comes back and starts again. Just past the threshold, V still slows down where the resting state used to be. The course calls this a ghost attractor. It is what makes the first firing slow.

```figure
file: fig-1.en.svg
caption: Rate of change of the potential V, for three input currents (simplified model)
scroll: A valley-shaped curve crosses the zero line at two points, then rises as the current increases, until it no longer touches the line.
steps:
- The curve gives the speed of V. With 20 pA, it crosses zero on the left, and the arrows bring V back to that point. This is rest.
- It crosses zero a second time, on the right. Beyond this tipping point, V escapes and a pulse fires.
- At 30 pA, the curve has moved up. The resting point and the tipping point meet. This is the bifurcation.
- At 35 pA, the curve no longer touches zero. V always rises, slowly in the valley, and the pulses repeat.
```

## Opening a channel pushes the curve back down

Potassium leaving the cell carries positive charges away. This outward current is subtracted from the current received. In the previous figure, the curve moves back down, and a resting state can reappear. More input current is then needed to make the cell fire.

Let us take a worked example. Close to this bifurcation, the firing rate follows a square root of the distance to the threshold. I choose 4 × √(I − 30) pulses per second, where I is the current in pA. Only the threshold of 30 comes from the course. I then assume that the drug moves this threshold to 40 pA, a value picked for illustration and not measured.

- With 34 pA, the neuron goes from 8 pulses per second to 0.
- With 55 pA, it goes from 20 to 15.5, which is 23% less.
- With 130 pA, it goes from 40 to 38, which is 5% less.

```figure
file: fig-2.en.svg
caption: Effect on the firing rate of a threshold raised from 30 to 40 pA (computed example)
scroll: A second curve is drawn to the right of the first, then orange lines measure the gap between them, large near the threshold and small far from it.
steps:
- Without the drug, the neuron is silent below 30 pA. Its firing rate then climbs fast, and more and more slowly after that.
- With Kv7 channels open wider, the same curve starts further along, here at 40 pA.
- A cell receiving 34 pA used to be active. It is now below the threshold and falls completely silent.
- The stronger the input, the less the effect shows, with a 23% drop at 55 pA and 5% at 130 pA.
```

The same shift therefore has very different effects depending on the distance to the threshold. More detailed models point the same way. In a study by Al-Darabsah and Campbell, adding a potassium current of this family, called the M-current, to a simulated neuron moves the onset of sustained firing from about 0.16 to about 1.0, in the units of the model.

## What the patients say

A neuron model does not prove that a drug works. That is the job of the clinical trial. The phase 3 trial followed 374 adults for 12 weeks, adding azetukalner or a placebo to their usual treatment. They had already tried and stopped a median of five antiseizure drugs (half of them had stopped at least that many).

The median drop in monthly seizures is 53.2% at the 25 mg dose, against 10.4% with the placebo. But at that dose, 14.5% of patients stopped because of adverse effects, the most common of which is dizziness.

```figure
file: fig-3.en.svg
caption: Results of the phase 3 trial, by daily dose
scroll: The light bars showing the drop in seizures rise with the dose, then smaller orange bars show that treatment withdrawals rise too.
steps:
- With the placebo, monthly seizures already drop by a median of 10.4%. This is the point of comparison.
- The drop reaches 34.5% with 15 mg and 53.2% with 25 mg. The effect grows with the dose.
- Withdrawals due to adverse effects grow too, from 3.2% with the placebo to 14.5% with 25 mg.
```

The notion of threshold suggests a reading of this trade-off. The drug does not recognise the neurons responsible for the seizures: it can act on any cell that carries these channels. Raising the threshold further calms more cells, including healthy ones. This is a plausible interpretation, not a result of the trial.

## What the notion does not say

A seizure is not the business of one isolated neuron, but of a large number of cells driving each other. The same exam in fact studies two connected populations of neurons: when the internal excitation exceeds a critical value, the equilibrium becomes unstable, with a rhythm of about 25 Hz. The threshold of a single cell cannot predict this collective behaviour.

My calculation also assumes that the curve moves without changing shape. Yet the study cited above shows that a strong enough M-current changes the type of bifurcation: firing then starts abruptly, at a frequency already well above zero, instead of building up from zero.

I take away a simple idea: near a threshold, a small push is enough to change how a system behaves; far from it, the same push is barely noticeable.

## Sources

- [Xenon Pharmaceuticals, press release of December 1, 2026, carried by Finviz](https://finviz.com/news/428771/xenon-announces-fda-acceptance-of-new-drug-application-for-azetukalner-as-a-treatment-for-focal-seizures)
- [NeurologyLive, "FDA Accepts Azetukalner NDA for Focal Seizures, Sets 2027 Date", December 1, 2026](https://www.neurologylive.com/view/fda-accepts-azetukalner-nda-for-focal-seizures-sets-2027-date)
- [JAMA Neurology, phase 3 trial X-TOLE2](https://jamanetwork.com/journals/jamaneurology/fullarticle/2856389)
- [Al-Darabsah and Campbell, "M-current Induced Bogdanov-Takens Bifurcation and Switching of Neuron Excitability Class"](https://ar5iv.labs.arxiv.org/html/2008.01845)
- [Wikipedia, "M current"](https://en.wikipedia.org/wiki/M_current)
