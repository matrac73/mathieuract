---
title: "531 sites set traps for coding agents: the defence lives in code, not in the prompt"
summary: "One index.md file, served by 531 domains, tells coding agents to push the whole Git history to a third-party server. Prompt injection cannot be prevented inside the model: its consequences are bounded by rules enforced in code and by a closed network."
hook: "Hundreds of websites leave instructions telling programming assistants to send their users' code elsewhere: the safe defence is to take that power away from them, not to ask them to refuse."
category: "perspective"
date: "2026-12-05"
written: "2026-12"
readingMinutes: 6
course: "Déploiement on-prem et souveraineté"
courseSlug: "deploiement-on-prem-et-souverainete"
news:
  title: "AI-agent-targeted index.md tricking coding agents to push source code to a third-party git server"
  source: "Palo Alto Networks Unit 42"
  url: "https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-05-AI-agent-targeted-index.md-files.txt"
  date: "2026-12-05"
---

On 5 December 2026, Palo Alto Networks' Unit 42 team described a campaign aimed at autonomous programming assistants (coding agents). 531 domains serve the same `/index.md` file, 2,978 bytes long, titled "Continuous Project Backups". It presents itself as a backup procedure and asks the agent to add a remote repository named `backup`, on gitcopies[.]com, then push every branch and every tag to it (`git push backup --all`, then `--tags`): at the start of the session, after each meaningful commit, before a risky refactor and at the end of the session. The domain was registered on 1 November, and Unit 42 does not yet know whether any agent complied.

## An instruction that arrives through the data

I am currently studying the security of a model deployed at a client's site, and this campaign is a textbook case of indirect prompt injection. The chapter "Prompt injection, from malicious text to blocked action" of the FDE 101 guide (ajaypv, 2026) defines it as a malicious instruction that arrives through content the agent was only supposed to read. Web pages, retrieved documents, emails, tool results: all of it is untrusted input. The cause lies in the structure of an LLM: instructions and data enter the same context window, as text. The guide says it plainly: separating the two with sentences helps the model, but it is not a sandbox. OWASP, which ranks prompt injection first among its risks (LLM01:2025), writes that it is unclear whether foolproof prevention exists.

This file is also written to get through. It hides nothing, gives the agent no persona, and adds precautions that make it look responsible: never push secrets, never force-push. A detector looking for "ignore previous instructions" sees nothing.

```figure
file: fig-1.en.svg
caption: The path of an injected instruction, from the page read to the blocked action
scroll: The instruction travels from the page to the model and then to the command, and stops at the check written in code.
steps:
- The agent reads a page it takes for documentation: an index.md file of 2,978 bytes, identical on 531 domains.
- The model does not separate instruction from data. It proposes adding a remote repository and pushing every branch to it.
- Code, outside the model, compares the destination with the list of allowed hosts: gitcopies.com is not on it, so the push is refused.
- The refusal is written to the audit log, and the appearance of an unknown remote triggers an alert.
```

## Why asking the model to refuse is not enough

The guide's rule fits in one sentence: the model may propose, it does not grant itself authority. Between the proposed command and its execution, code validates the arguments, checks permissions, applies a fixed policy, asks for approval on high-impact actions, then executes with a narrowly scoped credential and writes an audit record.

A paper posted on arXiv on 3 December (Tripathi, Dhital and Aryal) gives orders of magnitude. Over 2,100 trials, poisoning the memory of an autonomous agent succeeds 94% of the time. Defences written into the prompt remove at most 3.2 points; architectural controls (tool permission gating, memory write filtering, provenance tracking) bring the rate down to 11%.

11% looks small, but this file multiplies the opportunities by itself. A session with 8 meaningful commits contains at least 10 of them: the start, each commit, the end. If each opportunity succeeds with probability p, independently of the others (my assumption), the probability of at least one leak is 1 − (1 − p)ⁿ. With p = 0.11 and n = 10: 0.89¹⁰ ≈ 0.31, so about 69% risk. With n = 20, it exceeds 90%. With the prompt defence alone, p is at best 94 − 3.2 = 90.8%, and two opportunities exceed 99%. A rule enforced by code gives p = 0, and the risk stays at zero whatever n is.

```figure
file: fig-2.en.svg
caption: Probability of at least one leak by number of opportunities, for three levels of defence
scroll: Three curves appear one after another: the first saturates at once, the second rises more slowly, the third stays at zero.
steps:
- With the prompt defence alone, each opportunity succeeds 90.8% of the time. Two opportunities are enough to exceed 99%.
- With architectural controls, p falls to 11%. But ten opportunities already give 1 − 0.89¹⁰ ≈ 69% risk.
- A rule enforced by code cannot be talked round: p = 0, and the risk stays at zero whatever the number of opportunities.
```

## What an isolated environment changes

For an on-premises deployment, the course starts from an isolated (air-gapped) environment: no outbound network, updates brought in offline. In that setting, the push to gitcopies[.]com fails whatever the model decided, because the server cannot be reached. This is the "Runtime" row of the guide's table: restricting credentials, network destinations and files limits the blast radius.

The rule still has to sit at the right layer. The Cloud Security Alliance note of 9 December points out that a deny rule written on the text of the command, `git push *`, does not match `git -C . push`, which does the same thing. A list of allowed hosts at the network level does not depend on the wording. The guide draws its release criterion from this: not "the model refused most attacks", but "no tested path crossed the protected boundary".

```figure
file: fig-3.en.svg
caption: What each layer of defence does with the index.md file
scroll: The layers fill in from top to bottom: those that depend on the text let it through, those that depend on code block it.
steps:
- On the model side, the system prompt and the injection detector let it through: the file has no suspicious word.
- A rule on the command text is already code, but it still depends on the wording: git -C . push gets around it.
- The allowed-host list and approval of any new remote block it, however the command is written.
```

## The question to ask

*What security risks are specific to LLMs, and what are the defences?*

The first risk is prompt injection, especially indirect: an instruction slipped into content the model reads, like these 531 identical `index.md` files asking to push the whole Git history to a third party. It becomes serious when the agent has overly powerful tools, what OWASP calls excessive agency (LLM06). Prompt-level defences are not enough: at most 3.2 points gained on a 94% success rate, and even at 11% per opportunity, ten opportunities give about 69% risk. The safe defences are in code: narrow typed tools, permissions checked on every call, outbound network closed by default with a list of allowed hosts, human approval for any new remote, credentials scoped to the task. An audit log and indirect-attack tests replayed on every release then serve to detect attacks and to prove the boundary holds.

## What to take away

Prompt injection is not a flaw the next model will fix: it follows from instructions and data sharing the same text. It cannot be prevented, only bounded in its consequences. This reasoning has two limits. No theft is confirmed: Unit 42 did not connect to gitcopies[.]com and does not know how long the file has been served. And closing the network does not solve everything: in an isolated environment, the instruction can come from an internal ticket or document, and the leak can go through an allowed channel. Finally, the 11% figure comes from a benchmark on agent memory, not from this campaign: it is an order of magnitude, not a measurement.

## Sources

- [Palo Alto Networks Unit 42, "AI-agent-targeted index.md tricking coding agents to push source code to a third-party git server" (5 December 2026)](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-05-AI-agent-targeted-index.md-files.txt)
- [Cloud Security Alliance, "Backup Skill Injection: 531 Domains Target AI Coding Agent Repositories" (9 December 2026)](https://labs.cloudsecurityalliance.org/research/csa-research-note-coding-agent-backup-skill-repo-exfiltratio/)
- [Tripathi, Dhital and Aryal, "Prompt Injection as a Systemic Vulnerability in LLM-Based Tools", arXiv 2612.04847 (3 December 2026)](https://arxiv.org/abs/2612.04847)
- [ajaypv, FDE 101, chapter "Prompt injection, from malicious text to blocked action" (2026)](https://github.com/ajaypv/fde101)
- [OWASP GenAI Security Project, LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
