---
title: "Thirty judge models, and a 69% ceiling on agreement with humans"
summary: "Elastic compared 30 models used as judges against 3,301 human labels: the best one tops out at 69.3%. Read through Hamel Husain's method, which validates a judge the way you validate a classifier."
hook: "When one AI grades the work of another, even the best grader matches human opinion only seven times out of ten: check the marker before you trust the marks."
category: "perspective"
date: "2026-12-11"
written: "2026-12"
readingMinutes: 6
course: "Agents et évaluation"
courseSlug: "agents-et-evaluation"
news:
  title: "Judging the judges: 30 models and a 69% ceiling on human agreement"
  source: "Elastic Observability Labs"
  url: "https://www.elastic.co/observability-labs/blog/llm-judge-accuracy-human-agreement"
  date: "2026-12-11"
---

## What happened

On 11 December 2026, Elastic's Observability Labs team published a comparison of 30 language models used as judges (LLM-as-a-judge), meaning models asked to grade the answers of another model. Each judge received 3,301 cases already labelled by humans, drawn from two public datasets, JudgeSense and MT-Bench Human Judgments, and processed them at two temperatures. That makes 3,301 × 30 × 2 = 198,060 planned judgments, of which 195,892 returned a response.

The best judge, Claude Opus 4.7, recovers the human label in 69.3% of cases; GLM-5.2 follows at 69.2%. Elastic picks the second as the default judge for its nightshift AI SRE product, because it costs about 40% of the first one's price per result, and states that this choice still has to be validated on cases representative of the product.

## The notion: a judge is validated like a classifier

This is a notion I am studying at the moment, and the text that states it most clearly is "Your AI product needs evals" by Hamel Husain (2024). He separates three levels of evaluation: automatic assertions, then human and model evaluation on traces (the full log of an exchange), then A/B testing. About the second level, he writes that model-based evaluation is "a meta-problem within your larger problem": you need a small evaluation system to track the quality of the judge itself.

His method fits in a spreadsheet. A domain expert labels 25 to 50 examples at a time as "good" or "bad", with a written critique. The judge does the same, and you fix its prompt until the two columns agree. Husain prefers binary labels to graded scores, which are heavier to manage.

He adds a warning. Raw agreement, the share of cases where judge and human say the same thing, was enough in his example because failures made up about half of the cases. As soon as classes are imbalanced, he recommends measuring two quantities separately, as for a classifier:

- recall = defects found by the judge ÷ actual defects;
- precision = actual defects among flagged cases ÷ flagged cases.

Take 100 traces, 10 of them bad. A judge that answers "good" to everything gets 90% agreement and 0% recall. Another one flags 16 traces, 8 of which are truly bad: agreement (82 + 8) ÷ 100 = 90% as well, recall 8 ÷ 10 = 80%, precision 8 ÷ 16 = 50%. The same agreement figure covers a useless judge and a usable one.

```figure
file: fig-1.en.svg
caption: Two judges at 90% agreement with the human, one blind to defects, the other not
scroll: Below the row of human labels, the answers of two judges appear one after the other with their agreement, recall and precision.
steps:
- A human labelled 100 traces. 90 are good, 10 are bad. The classes are imbalanced.
- The first judge answers "good" to everything. It agrees with the human on the 90 good traces, so 90% agreement.
- Yet it found none of the 10 bad traces. Its recall on defects is 0%.
- The second judge flags 16 traces, 8 of them rightly. Its agreement is also 90%, but its recall is 80% and its precision 50%.
```

## What this explains about the study

Elastic's 69.3% is not raw agreement. It is a balanced macro accuracy: each expected label weighs the same within its task, and each task weighs the same in the total. In other words, an average of per-label recalls, which is what Husain asks us to look at.

The MT-Bench breakdown shows why. Humans there choose between "model A", "model B" and "tie". The judges recover 83% of the A cases and 80% of the B cases, but only 20.5% of the ties: 43.3% are reclassified as A and 36.2% as B. The mean of the three recalls is (83 + 80 + 20.5) ÷ 3 = 61.2%. The post does not give the share of ties; if they made up 10% of the cases (this is my working assumption), raw agreement would be 0.45 × 83 + 0.45 × 80 + 0.10 × 20.5 ≈ 75.4%. Fourteen points better, although the judge can hardly say "tie" at all.

```figure
file: fig-2.en.svg
caption: On MT-Bench, judges recover the wins but almost none of the ties
scroll: The recall bars rise one by one, then the mean of the three appears as a dashed line.
steps:
- When the human picked model A or model B, the judges recover that choice in 83% and 80% of cases.
- When the human declared a tie, the judges recover it in only 20.5% of cases.
- The other ties are forced into a decision. 43.3% become a win for A and 36.2% a win for B.
- The mean of the three recalls drops to 61.2%. A raw agreement figure, dominated by A and B, would hide this flaw.
```

Two other results support the method. On coherence, scored from 1 to 5, balanced accuracy sits around 34%, against 20% for chance: 65.5% of the human 1s become 2s. The graded scale is indeed the hard case. And the model is only one part of the judge: depending on the prompt template, agreement on factuality varies by 40.5 points, while temperature and answer order have a negligible effect. It is the whole configuration (model, prompt, output format) that has to be validated.

## How many examples, and what the figure does not say

If we treat agreement as a simple proportion p measured on n examples, its standard deviation is √(p(1 − p) ÷ n). With p = 0.69 and n = 50, we get √(0.214 ÷ 50) ≈ 6.5 points, so ± 13 points at two standard deviations. With n = 3,301, 0.8 point is left, so ± 1.6. The 0.1-point gap between the top two judges is therefore sixteen times smaller than the margin, and Elastic itself writes that its bootstrap comparison is not conclusive. Choosing on price is then consistent: one pass over 3,301 cases costs 3,301 × $0.0044 ≈ $14.5 with GLM-5.2, against $35.4 with Opus 4.7. The expensive item remains human labelling.

```figure
file: fig-3.en.svg
caption: The margin of error on agreement shrinks like 1 ÷ √n
scroll: The margin curve draws itself, two points land on it, then the gap between the two best judges appears flat against the axis.
steps:
- For an agreement near 69%, the margin at two standard deviations is about 92 ÷ √n points. It falls slowly.
- With 50 labelled examples, the margin is ± 13 points. A judge at 69% cannot be told apart from a judge at 60%.
- With Elastic's 3,301 cases, it comes down to ± 1.6 points.
- The 0.1-point gap between the top two judges stays invisible at this scale. The ranking does not separate them.
```

Two limits remain. The human reference is not ground truth: when Elastic removes one annotator and recomputes the label without them, that annotator confirms a tie in only 57.6% of cases. And 30.8% disagreement does not mean that every score produced by the judge is off by 30.8 points, because errors can cancel out or add up depending on which cases are hit.

## The question to ask

*How do you make sure an LLM judge is reliable?*

You treat it as a classifier to validate. You have a domain expert label a batch of traces as "good" or "bad", you have the model judge the same batch, and you build the confusion matrix. If the classes are imbalanced, you read recall and precision per label instead of raw agreement: on MT-Bench, 83% recall on wins sits next to 20.5% on ties. You size the batch for the precision you need, since 50 examples give ± 13 points and it takes about 950 to get down to ± 3. You freeze and version the whole configuration, because the prompt template alone moves agreement by 40 points. Finally you repeat the exercise regularly on a production sample, because a judge aligned today can drift, and you keep the judge for interpretive criteria while leaving to deterministic assertions everything they can check.

## Sources

- [Judging the judges: 30 models and a 69% ceiling on human agreement, Elastic Observability Labs, 11 December 2026](https://www.elastic.co/observability-labs/blog/llm-judge-accuracy-human-agreement)
- [Your AI product needs evals, Hamel Husain, 2024](https://hamel.dev/blog/posts/evals/)
