---
title: "A regression test is only worth something if the scoring rule stays put"
summary: "An audit posted on arXiv shows the same model going from 127 to 168 correct answers out of 213 depending on the scoring rule, while its successive versions differ by only 4. Read through Hamel Husain's level 1 tests."
hook: "Before saying a change made an AI better or worse, check that the marking scheme has not changed: in a recent audit it moved the score ten times more than the model did."
category: "perspective"
date: "2026-12-10"
written: "2026-12"
readingMinutes: 6
course: "Agents et évaluation"
courseSlug: "agents-et-evaluation"
news:
  title: "When the Gain Is in the Ruler: Criteria, Sampling, and Models: Quantifying Measurement Sensitivity in Post-Training and Agent Evaluation"
  source: "arXiv"
  url: "https://arxiv.org/abs/2612.16742"
  date: "2026-12-10"
---

## What happened

On 10 December 2026, Jiawei Xin and Minjie Chen posted on arXiv an audit of the evaluation system of an agent running in production. The agent reviews packages of about 17 files: it runs 9 stages, has 8 read-only tools and returns one of three verdicts (satisfied, not satisfied, insufficient evidence). The authors explain that several of their conclusions reversed the day they audited the measuring instrument itself.

The clearest case covers 213 tool calling questions. Without running the model again, from the same stored answers, they recount the correct answers under four rules of decreasing strictness. The base model gets 127 under the strictest and 168 under the most lenient. At a fixed rule, the 14 result files, which cover the base model and its retrained versions, differ by only 0 to 4 answers.

## The notion: the regression test

This is a notion I am studying at the moment. A regression is a case the system handled well and handles badly after a change, for instance an edit to the prompt (the instruction given to the model). A regression test replays the same cases before and after, and compares.

The text that gives the practice for LLMs is "Your AI product needs evals" by Hamel Husain (2024). He distinguishes three levels of evaluation, of increasing cost. Level 1 is made of assertions, checks written in code as in a unit test: his example is a regular expression checking that no internal identifier shows up in the answer. They must be fast and cheap enough to run on every code change. The company in his case study has hundreds of them. Two points matter here. The target pass rate is not necessarily 100%: it is a product decision. And results must be tracked over time, by recording the metrics along with the version of the tests and prompts.

Written as a formula, the test compares:

Δ = score(system after, rule R) − score(system before, rule R)

The same rule R appears on both sides. The paper shows what that requires. Its four rules are four possible assertions for the same question. L0 requires character-exact equality with the expected call. L1 tolerates one sentence before the call. L2 also normalizes strings (case, whitespace, number formats). L3, the production setting, also accepts leaving out optional parameters.

```figure
file: fig-1.en.svg
caption: The same answers from the same model, recounted under four scoring rules
scroll: The bars rise one by one from the strictest rule to the most lenient, then the gap between rules is set against the gap between model versions.
steps:
- Under rule L0, the answer must match the expected call character for character. The base model gets 127 correct answers out of 213.
- Rule L1 tolerates one sentence before the tool call. The same answers give 150 correct.
- L2 normalizes strings and L3 accepts leaving out optional parameters. That gives 167, then 168.
- Changing the rule adds 41 correct answers. At a fixed rule, successive model versions differ by only 0 to 4.
```

## What this explains about the audit

Let us do the arithmetic. From L0 to L3, the score goes from 127 ÷ 213 = 59.6% to 168 ÷ 213 = 78.9%, about 19 points. The largest gap between model versions is 4 ÷ 213 = 1.9 points. The choice of rule therefore weighs ten times more than everything training produced. If the rule changes between two runs of the suite, Δ measures the rule: a real regression of 4 answers vanishes under an apparent gain of 41, and the reverse. The ranking depends on it too, since the versions on top under L0 are not the ones on top under L3.

It remains to know whether a gap of 4 answers, at a fixed rule, means anything. The paper uses McNemar's test, made for comparing two systems on the same questions. Only the questions whose outcome changes count. Under the strict rule, it reports the gain as "+5/−1", which I read as five questions gained and one lost: 127 + 5 − 1 = 131, the maximum observed under L0. If the change had no effect, each of these 6 questions would have one chance in two of landing on the good side. The probability of seeing at least 5 on the good side is (6 + 1) ÷ 2⁶ = 7 ÷ 64 ≈ 0.109, the value the paper gives. Eleven chances in a hundred of getting this result by luck: the gain is not established.

```figure
file: fig-2.en.svg
caption: Comparing before and after on the same questions: only the ones that change count
scroll: The bar of results before the change appears, then the one after, then the frame tightens on the six questions that changed.
steps:
- Before the change, 127 questions out of 213 pass under the strict rule.
- After it, 131 pass. The score rises by 1.9 points.
- 207 questions give the same outcome and carry no information. Six changed, five in the right direction and one in the wrong one.
- With no real effect at all, five good changes out of six or more would show up 7 times in 64, that is 11% of the time. The gain is not demonstrated.
```

## Noise, and what the audit does not say

A test suite also has a noise floor: what changes when nothing has changed. The authors measure it on the agent's verdicts. On 396 matched cases, running the same model again at temperature 0.7 changes 13.1% of verdicts, switching to another model family changes 12.1%, and revising the scoring rubric changes 39.4%, three times more than sampling.

```figure
file: fig-3.en.svg
caption: Out of 396 cases, the share of verdicts that change depending on what is modified
scroll: Three horizontal bars grow in turn, then a dashed marker carries the sampling noise over onto the rubric bar.
steps:
- Running the same model again with the same rubric, at temperature 0.7, changes 13.1% of verdicts. That is the noise floor.
- Handing the cases to another model family changes 12.1%, about as much.
- Revising the scoring rubric changes 39.4%.
- The rubric weighs three times more than the luck of sampling. It is the first thing to freeze.
```

Their recommendations follow: freeze and version the criteria along with the model versions, rerun the baseline at every criterion change, report the noise floor, and leave to code what code can check. Out of 11,508 quotations produced by the agent, a string comparison finds 30.5% that are not word for word in the source.

The limits are written in the paper. Everything comes from a single organization and an unpublished corpus. No label was signed off by a human expert, so the scores measure agreement with a reference, not accuracy. And each node of the agent picks a tool in a single turn: nothing is measured on multi-turn loops.

## The question to ask

*How do you avoid regressions at every prompt change?*

You build a suite of representative cases, each with an assertion in code, and you replay it at every change, like unit tests. You record each result with the version of the prompt, of the model and of the scoring rule, because a rule change moves the score by 19 points here when the model moves it by only 1.9. You compare before and after on the same cases and look only at those that change: five gained and one lost out of 213 give p ≈ 0.11, which proves nothing. You measure the noise floor by rerunning the suite with nothing modified, since 13% of verdicts already move from one sample to the next. If the rule has to change, you recompute the baseline under the new rule before any comparison. Finally you add to the suite every failure seen in production, so that a fixed defect cannot come back unnoticed.

## Sources

- [When the Gain Is in the Ruler: Criteria, Sampling, and Models, Jiawei Xin and Minjie Chen, arXiv, 10 December 2026](https://arxiv.org/abs/2612.16742)
- [Full text of the same paper](https://arxiv.org/html/2612.16742)
- [Your AI product needs evals, Hamel Husain, 2024](https://hamel.dev/blog/posts/evals/)
