---
title: "Firefox: an AI shows 22 flaws, nobody can prove none are left"
summary: "Claude found 22 flaws in Firefox in two weeks. The notion of a recursively enumerable set explains why a bug can be shown, while no general method can certify that none remain."
hook: "An AI found 22 flaws in Firefox in two weeks, yet no program will ever certify that none are left: a bug can be shown, but its absence cannot be proven in general."
category: "perspective"
date: "2026-03-06"
written: "2026-03"
readingMinutes: 5
course: "Informatique théorique (2A)"
courseSlug: "informatique-theorique-2a"
news:
  title: "Partnering with Mozilla to improve Firefox's security"
  source: "Anthropic"
  url: "https://www.anthropic.com/news/mozilla-firefox-security"
  date: "2026-03-06"
---

## What happened

On 6 March 2026, Anthropic and Mozilla publish the results of a joint effort. In about two weeks, the Claude Opus 4.6 model went through nearly 6,000 C++ files of the Firefox browser and produced 112 bug reports. Mozilla drew 22 security flaws from them, 14 of which are rated high severity, and most were fixed in Firefox 148. The first one, a memory management error in the JavaScript engine, showed up after about twenty minutes.

One detail of the account interests me more than the count. Each report came with a minimal test case, that is, a small input that makes the browser crash every time. Mozilla says this is what made the reports verifiable. Nobody, however, announces that Firefox is now free of flaws. The theoretical computer science course explains why that second sentence cannot be written.

## Recursive, or only recursively enumerable

The course sorts the questions one can ask about a program. A question is decidable (the course also says recursive) if there is an algorithm that always answers, yes or no, in finite time. It is only recursively enumerable if there is a machine that eventually answers yes when the answer is yes, but may run forever when the answer is no.

An exercise from the tutorial on Turing machines puts the two cases side by side. "Determine whether a Python program contains the character string Turing" is decidable: you read the text of the program, and it is finite. "Determine whether a Python program prints the string Turing when it is executed" is not. The solution shows it by reducing the question to the halting problem, which asks whether a given program eventually stops and which, by a proven result, no algorithm can solve. The question is still recursively enumerable: just run the program and accept as soon as the word is printed.

```figure
file: fig-1.en.svg
caption: Three questions about a program, and the kind of answer one can hope for
scroll: The questions appear one by one; for the last two, the "no" box turns into an endless wait.
steps:
- Looking for a word in the text of the code is decidable. The text is finite, so we get yes or no in finite time.
- Knowing whether the program will print that word while running is different. If it prints it, we see it. If it does not, we can wait without ever being sure.
- "Does the program crash on at least one input?" is of the same kind. One input that makes it crash is enough to answer yes.
- The answer no never arrives this way. That is the whole difference between showing a flaw and proving there is none.
```

The question "does this program crash on at least one input?" falls in the same box. It is recursively enumerable thanks to a trick the solution uses several times: simulate only the first n steps, then increase n. In round n, we try the first n possible inputs for n computation steps each. If input 3 crashes the program after 5 steps, we find it in round 5, after 25 small simulations. We never get stuck on an input that loops, because every attempt is bounded.

```figure
file: fig-2.en.svg
caption: Looking for a crash by trying more and more inputs, for longer and longer
scroll: The square of attempts grows round after round, reaches the crash cell, then arrows show that it has no edge.
steps:
- In round 3, we have tried the first 3 inputs for 3 computation steps each. No attempt lasts forever.
- In round 5, input 3 crashes the program at its fifth step. That input is a proof anyone can replay.
- If the program never crashes, the square grows forever. No round lets us conclude that there is nothing to find.
```

It is not decidable for all that. Take any program P and build Q, which ignores its input, runs P, then crashes on purpose. Q crashes if and only if P halts. An algorithm deciding "does Q crash?" would therefore solve the halting problem. The course adds a useful result: if a question and its opposite are both recursively enumerable, the question is decidable. So the opposite, "this program crashes on no input", is not even recursively enumerable. There is no general procedure that eventually says "it is safe" for every safe program.

## What this explains about the 22 flaws

The work described by Anthropic sits entirely on the enumerable side. The model searches, proposes an input, and a Firefox executable settles it: it crashes or it does not. The minimal test case plays the role of the word accepted by the machine, a finite object that Mozilla can replay without trusting whoever sent it. That is why the maintainers could process 112 reports coming from an AI.

The asymmetry also explains what the results do not say. Twenty-two flaws found do not measure what is left. Mozilla notes that the model spotted logic errors its random-input testing tools had not seen: the previous search had therefore not finished the job, and nothing allows us to say that this one has.

```figure
file: fig-3.en.svg
caption: The figures of the campaign, and the quantity they do not give
scroll: Three shorter and shorter bars stack up, then a dashed bar of unknown length appears below.
steps:
- The model sent 112 reports to Mozilla, each with an input that reproduces the problem.
- Mozilla drew 22 security flaws from them. The other 90 reports are less sensitive bugs.
- Among them, 14 are rated high severity.
- The number of flaws still present appears nowhere. This is not an oversight: the search shows what it finds, not what is missing.
```

## What the notion does not say

The result is about a general method, valid for all programs. It does not forbid proving that one specific program meets one specific property, provided the proof is written for it, nor choosing a language that rules out certain memory errors by construction.

It says nothing about speed either. Round-by-round enumeration would find the JavaScript engine flaw in theory, but after an unreasonable amount of time. What the news brings is a guided search that gets there in twenty minutes. The same article reports that the model managed to turn a flaw into a working attack only twice out of several hundred attempts, for about 4,000 dollars of computing. So my takeaway is that finding flaws is getting cheaper, and that the sentence "none are left" stays out of reach of any general automatic tool.

## Sources

- [Anthropic, "Partnering with Mozilla to improve Firefox's security", 6 March 2026](https://www.anthropic.com/news/mozilla-firefox-security)
- [Mozilla, "Hardening Firefox with Anthropic's Red Team", 6 March 2026](https://www.firefox.com/en-US/blog/hardening-firefox-anthropic-red-team/)
- Theoretical computer science course (2A), CentraleSupélec, tutorial 4 "Turing machines" and its solution (recursively enumerable sets, decidability)
