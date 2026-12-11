---
title: "A RAG that refuses to answer when its documents changed without review"
summary: "A study dated 1 December 2026 pins the documents an expert approved with SHA-256 fingerprints: retrieval no longer leaves the scope (0 out-of-scope passages against 9 in 50), but the system abstains six times out of ten. What this says about corpus updates and access rights."
hook: "An assistant that answers from documents must check at every question that they have not changed since they were reviewed and that the reader may see them, or it serves outdated or forbidden text."
category: "perspective"
date: "2026-12-01"
written: "2026-12"
readingMinutes: 6
course: "RAG en production"
courseSlug: "rag-en-production"
news:
  title: "GovernRAG: Governance of Retrieval and Response Generation"
  source: "arXiv"
  url: "https://arxiv.org/abs/2612.02208"
  date: "2026-12-01"
---

## What happened

On 1 December 2026, Madhav Sunil and Tasneem AS, of the company Nest Digital, posted a description of GovernRAG on arXiv. Their setting is industrial maintenance: an assistant answers technicians from manuals, procedures and inspection records, following the RAG principle (retrieval-augmented generation), which hands document passages to the model before it answers.

Their observation: an expert approves a list of documents on deployment day, then the files and the index change, and nothing guarantees that the assistant still reads what was approved. So they pin that scope in a contract and block every answer as soon as a document departs from it. It is a concrete case for a notion I am studying at the moment: handling corpus updates and access rights.

## What the guide says: versions, and a filter before the search

The "Production RAG handbook" of the FDE 101 guide (ajaypv's GitHub repository, 2026) treats both subjects together, in its chapter "Security, freshness, and operations".

For updates, it gives a sequence. Each document carries a stable identifier and a version number. Version 8 is split into chunks and indexed with a "pending" status. Counts, permissions and a sample retrieval are checked, then the version is activated. Finally a tombstone is placed on version 7, meaning it is marked as removed, caches are invalidated, and one verifies that no search retrieves it. The guide adds that a document is not deleted until it is gone from keyword indexes, vector indexes and caches.

```figure
file: fig-1.en.svg
caption: The guide's update sequence: index aside, check, activate, then remove the old version
scroll: Version 8 appears out of service below version 7, goes through a block of checks, moves up into the served area, then version 7 is struck through in orange.
steps:
- Version 8 is chunked and indexed on the side, with a "pending" status. Queries still read version 7.
- Before activation, one checks the number of chunks, the access rights each of them carries, and a sample retrieval.
- Version 8 becomes active and answers queries.
- Version 7 is removed from indexes and caches, then one verifies that no query retrieves it.
```

For access rights, the guide sets a rule: "Identity and authorization belong in application code and retrieval, not in the prompt." Each chunk stores its tenant (`tenant_id`) and the groups allowed to read it (ACL, access control list). The search receives this filter inside the query itself, with k = 30 candidates in the guide's example, and the filter comes from the caller's identity, never from the model.

Filtering before rather than after changes the result. Here is an example of my own: a user may read 10% of the chunks. If I fetch the top 30 without a filter and sort afterwards, I keep 30 × 0.10 = 3 on average, and the forbidden passages have already travelled through the system. With the filter in the query, I get 30 authorized passages.

The guide adds a test: revoked access must disappear "within the promised freshness window". If permissions are copied into the index once per period T, a revocation waits T / 2 on average and T at worst. For a daily sync: 12 hours on average, 24 hours at worst.

## What GovernRAG adds: comparing fingerprints at every request

GovernRAG brings that window down to zero for content. Its Knowledge-Scope Contract is an immutable record: identifiers of the approved documents, the SHA-256 fingerprint of each source file, and an index manifest computed from the identity and text of the chunks, their count, the embedding model with its version and dimension, and the chunking settings. The vectors themselves are not hashed.

SHA-256 summarizes a file in 256 bits, that is 32 bytes, and a single modified character changes the fingerprint.

Before each search, the system compares the current fingerprints with those of the contract. At the first mismatch, the contract is marked stale, the event is logged, and the request is rejected until an expert approves a new contract. Old contracts are never edited.

```figure
file: fig-2.en.svg
caption: GovernRAG's check: one differing fingerprint is enough to block the answer
scroll: Today's fingerprints line up opposite the contract's, a banner allows the search, then one fingerprint turns orange, the banner becomes a rejection, and an arrow leads to a new approval.
steps:
- Before each request, the system recomputes the state of the sources and the index and sets it against the approved contract.
- If all fingerprints match, the search runs, restricted to the contract's documents.
- Procedure B was modified: its fingerprint no longer matches. The contract is marked stale and the request is rejected.
- An expert reviews the modified document and approves a new contract, version 2. The old one stays intact in the log.
```

The contract's conditions are also search filters, as in the guide: tenant, approved documents, equal fingerprints. Dense search and PostgreSQL full-text search both receive them. RRF fusion and the reranker can reorder or drop candidates, not add any.

## What the measurement shows, and its price

The trial is small: 10 questions, 4 configurations, hence 40 requests. Without a contract, dense and hybrid retrieval bring back 9 out-of-scope passages out of 50, that is 9 / 50 = 0.18, and leave the scope for 6 questions out of 10. Compliance is therefore 4 / 10 = 0.4. With the pinned scope, no out-of-scope passage is observed. The five simulated mutations (source file, index content, embedding configuration, chunking configuration) are all detected before the answer.

The price shows in the other half of the system, which verifies each claim of the answer and abstains after one repair attempt. Over the 10 questions, GovernRAG gives 3 correct answers, 1 wrong one and 6 abstentions. Two abstentions are justified, since the questions had no answer in the scope. The other four are on questions that had one. Task success drops to 0.5, which corresponds to (3 + 2) / 10, against 1.0 for the other configurations.

```figure
file: fig-3.en.svg
caption: The scope holds, but the answer verifier abstains four times too many
scroll: One bar shows 9 out-of-scope passages out of 50 in orange, a second bar shows none, then ten squares detail GovernRAG's responses.
steps:
- Without a contract, over 10 questions, 9 of the 50 retrieved passages fall outside the approved scope, that is 18%.
- With the contract, on the same questions, no out-of-scope passage is observed.
- But GovernRAG gives only 3 correct answers and 1 wrong one, and abstains 6 times, 4 of them on questions that had an answer.
```

The authors state the limits: neither the corpus nor the code is published, the number of documents is not given, and the results are a feasibility demonstration. Above all, a fingerprint proves that a document has not changed, not that it was right on the day it was approved. Finally, GovernRAG assumes that authentication and tenant isolation are already in place: it pins what is readable, it does not decide who reads.

## The question to ask

*How do you handle corpus updates and access rights?*

I treat both as index data, with a version. Each chunk carries a stable document identifier, a version number, a hash of its content, its tenant and its authorized groups; an update is indexed aside, checked, activated, then the old version is removed from indexes and caches and I verify that no query retrieves it. Access rights apply as a filter inside the search query, derived from the caller's identity: with 10% of chunks readable, sorting a top 30 after the fact leaves only 3 and lets the other 27 circulate. I commit to a freshness window and I test it: a daily sync leaves a revoked permission active for 12 hours on average and 24 hours at worst. When content must have been approved by a human, I compare SHA-256 fingerprints at every request, as GovernRAG does, which detects 5 mutations out of 5 and brings out-of-scope passages from 9 in 50 down to zero. Finally, every trace records the source, index and embedding versions, to tell a model that is wrong from a system that served yesterday's document.

## Sources

- [Sunil and AS, "GovernRAG: Governance of Retrieval and Response Generation", arXiv:2612.02208 (1 December 2026)](https://arxiv.org/abs/2612.02208)
- [Full text of the paper (HTML version)](https://arxiv.org/html/2612.02208v1)
- [FDE 101, Production RAG handbook (ajaypv, 2026)](https://github.com/ajaypv/fde101)
