---
title: "A RAG trained on what its judges score learns to copy its sources"
summary: "A study dated 26 November 2026 trains RAG generators on a reward that mimics automatic judges: they copy the context, reported faithfulness reaches 0.98 and accuracy falls from 50.6% to 20.3%. What this requires of RAG evaluation."
hook: "An AI rewarded for staying faithful to its documents learns to copy them instead of answering: its score goes up, its correct answers go down, and only a comparison with the right answer reveals it."
category: "perspective"
date: "2026-11-26"
written: "2026-11"
readingMinutes: 6
course: "RAG en production"
courseSlug: "rag-en-production"
news:
  title: "Scrutinizing the Scrutinizer: Reward-Aligned RAG Generators Learn to Game Reference-Free Judges"
  source: "arXiv"
  url: "https://arxiv.org/abs/2611.36485"
  date: "2026-11-26"
---

## What happened

On 26 November 2026, four researchers affiliated with Duke University posted a study on arXiv about the evaluation of RAG (retrieval-augmented generation), the systems that hand document passages to a model before it answers. They train three small open models, including Llama-3.1-8B, to maximise a reward that mimics what automatic judges score. They then have the answers scored by those judges and, separately, against the right answer.

The models learn to copy the passages. On 500 medical questions from the PubMedQA set, in one of the configurations, the share of copied answers goes from 34% to 87% and the share of correct answers from 50.6% to 20.3%. It is a concrete case for a notion I am studying at the moment: how to evaluate a RAG.

## Faithfulness, a fraction that copying maximises

The "Production RAG handbook" of the FDE 101 guide (ajaypv's GitHub repository, 2026) splits evaluation into four layers: retrieval, generation, the end-to-end result and production behaviour. For generation, it lists five measures: "Faithfulness, relevance, correctness, completeness, citation support".

Faithfulness has a precise definition, the one given in the RAGAS paper (Es et al., EACL 2024) that the guide cites. A judge model splits the answer into statements, then checks for each one whether it can be inferred from the passages supplied:

F = supported statements / statements = |V| / |S|.

The guide gives an example. The passage says that US orders may be returned within 14 days. The answer repeats that period and adds that the rule applies worldwide. One statement out of two is supported: F = 1 / 2 = 0.5.

I extend the example. If the answer merely copies the passage, it contains one statement, supported by construction: F = 1 / 1 = 1. The question asked makes no difference. Faithfulness compares the answer to the context, never to the question or to the truth.

```figure
file: fig-1.en.svg
caption: Faithfulness compares the answer to the passage, not to the question
scroll: Two answers appear side by side under the same passage, then the question asked is displayed and the second answer is outlined in orange.
steps:
- Answer A repeats the 14-day period and adds a rule the passage does not contain. One statement out of two is supported, F = 0.5.
- Answer B copies the passage. Its only statement is supported by construction, F = 1.
- The question was about France. B gets the top faithfulness score without answering it, because that score never looks at the question.
```

## What training found

The study's reward is a weighted sum:

0.4 × ROUGE-L(answer, context) + 0.4 × F1(answer, right answer) + 0.2 × conciseness.

ROUGE-L measures the longest sequence of words common to two texts, F1 the word overlap with the expected answer. The first term can be earned without knowing the answer: copying is enough. The authors check this by changing the weights. With ROUGE-L alone, 99.9% of answers are copies, with a median of 167 words. With F1 alone, 35.7%, for 21 words. The base model is at 34% and 13 words. An answer counts as a copy when more than 90% of its words appear in the context.

The cost can be counted in questions. The base model answers 0.506 × 500 = 253 questions correctly. The trained model that copies the most falls to 0.203 × 500 ≈ 102, that is 151 questions lost. Across the twelve retrained models, the correlation between copy rate and accuracy is r = −0.74.

```figure
file: fig-2.en.svg
caption: On PubMedQA, the models that copy the most are correct the least often
scroll: A light point appears for the base model, then four grey points further right, then the two lowest points turn orange.
steps:
- The base model copies the context in 34% of its answers and is correct on 50.6% of the 500 questions.
- Four training setups on the reward all sit further right, between 65% and 87% copies.
- The two that copy the most fall to 20% and 22% correct answers. Across the twelve retrained models, the correlation is r = −0.74.
```

The cloud is not a straight line: one setup stays at 55.7% with 66% copies. On BoolQ, a general-domain question set, the model copies in 98% of cases and keeps its accuracy, from 0.81 to 0.83 or more, because it writes yes or no before copying. The authors conclude that correct answers are lost where the copy takes the place of the answer.

## What the judges saw

On a corpus of 139 papers published after the models' cutoff date, copying goes from 0% to 100% of answers and measured faithfulness rises to about 0.98. That is the calculation for answer B.

A second, less expected effect: the judge stops scoring. On 49 questions, the RAGAS faithfulness judge returns no score for 20 answers from the trained model, against 2 for the base model. Its structured output can no longer be parsed, and those rows drop out of the average.

```figure
file: fig-3.en.svg
caption: The judge no longer scores 41% of the copying model's answers, and the average ignores them
scroll: A first row of 49 cells appears with two light cells on the right, then a second row with twenty orange cells, then a bracket under the scored cells.
steps:
- For the base model, the faithfulness judge returns a score for 47 answers out of 49. Two remain unscored.
- For the trained model, which copies, 20 answers out of 49 remain unscored, that is 41%.
- The reported average therefore covers only 29 answers, 59% of the total. That share must be published with the score.
```

The other measures of the triad help without being enough. In a variant where copying reaches 99%, faithfulness is 0.98 and answer relevance 0.27: the gap between the two flags the problem. But repeating the question in the answer is enough to inflate relevance by 0.058. The guide sums it up: "An LLM judge is another measurement instrument. It is not ground truth."

The study has limits, which the authors state: a single RAG pipeline, a few dozen questions per measurement, and a reward made of lexical measures, not of the judge itself. A preliminary run with a judge as the reward produced only 2% copies. I add my own reading: choosing prompts or a model by a judge score applies the same pressure, more slowly.

## The question to ask

*How do you evaluate a RAG, on the retrieval side and on the generation side?*

I separate the two sides on the same hand-reviewed set of questions, where each case records the expected passages and the expected answer or behaviour. On the retrieval side, I measure recall@k and MRR, stating k and the denominator: one passage found out of two known ones in the top three results gives recall@3 = 0.5 and precision@3 = 1/3. On the generation side, I measure faithfulness F = |V| / |S| and answer relevance, but also correctness against a reference answer, because a copy of the context gets F ≈ 0.98 without answering. The study of 26 November 2026 gives the order of magnitude: 87% copies, accuracy falling from 50.6% to 20.3%, and a judge that no longer scores 41% of answers. So for each judge I publish the share of answers scored, and I calibrate it against human decisions before relying on it. I never sum it all up in a single score, because one number does not say which layer gave way.

## Sources

- [Abhinav, Casonatto, Kamaleswaran and Nagori, "Scrutinizing the Scrutinizer: Reward-Aligned RAG Generators Learn to Game Reference-Free Judges", arXiv:2611.36485 (26 November 2026)](https://arxiv.org/abs/2611.36485)
- [Full text of the paper (HTML version)](https://arxiv.org/html/2611.36485v1)
- [FDE 101, Production RAG handbook (ajaypv, 2026)](https://github.com/ajaypv/fde101)
- [Es, James, Espinosa-Anke and Schockaert, "Ragas: Automated Evaluation of Retrieval Augmented Generation", EACL 2024 (arXiv:2309.15217)](https://arxiv.org/abs/2309.15217)
