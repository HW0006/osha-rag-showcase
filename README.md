# osha-rag: question answering over real federal safety rules, retrieval built from scratch

**English** | [繁體中文](README.zh-TW.md)

Ask a workplace-safety question in plain words. The system finds the right paragraphs of OSHA's general industry rules (29 CFR 1910), answers using only those paragraphs, cites every claim, and says **"not in these rules"** when the answer isn't there.

- **Real documents:** official public-domain regulation text from the eCFR: fall protection, exit routes, PPE, confined spaces, lockout/tagout and fire protection (756 chunks).
- **Retrieval from scratch:** section-aware chunking, BM25 keyword search, an LSA vector model and rank fusion, all hand-written in numpy. No pretrained embeddings, no vector database, no framework.
- **Stale documents on purpose:** the index also holds the *superseded* pre-2017 fall-protection rules. In 2017 OSHA rewrote them, and the same section numbers now mean different things (old 1910.23 was floor openings; today it is ladders). The system has to tell old from current.
- **Claude for narrow jobs:** Haiku rewrites the question into regulation wording and reranks the results; Opus writes the answer as structured JSON and must cite excerpts or abstain.

![Pipeline: question, rewrite, hybrid search over current and superseded rules, rerank, cited answer](images/pipeline.svg)

This page is a summary. The code is in a private repository. **I'm happy to walk through it live.**

Kid-friendly explainer: [The Librarian Who Only Answers From the Book](https://claude.ai/artifact/GTKtCjqp5pQPgyGSokb2mD)

![Old rules in the top 5 drop from 41% to 0%; held-out test results](images/results.png)

## Example

> **Q:** Is section 1910.24 the rule for fixed industrial stairs?
>
> **A:** No. Under the current rules shown, section 1910.24 covers step bolts and manhole steps. [...] Stairways are covered by section 1910.25, which applies to all stairways [...] *(cites 1910.24(a)(7), 1910.25(a), 1910.25(c), 1910.21(b))*

(Before 2017, 1910.24 *was* "Fixed industrial stairs". Without the version rule, all top 5 search results for this question are the old 1910.24 text.)

## Results

56 hand-written questions, each checked against the rule text: 30 single-fact, 8 old-vs-current, 8 multi-part, and 10 about real OSHA topics that are *not* in this corpus (noise limits, forklifts, safety data sheets, construction scaffolds). 24 were used for design decisions; **32 were held out and run once** after the design was frozen.

An answer counts only if it states the required facts **and** cites the right section in the right version. For out-of-scope questions, it counts only if the system declines.

| Config (held-out test, 32 questions) | Correct | Cost |
|---|---|---|
| Keyword search (BM25) only | 28/32 | $0.48 |
| Hybrid (BM25 + LSA) | 30/32 | $0.45 |
| Hybrid + rerank | 30/32 | $0.37 |
| **Rewrite + hybrid + rerank** | **32/32** | $0.38 |

- **No made-up answers in any setup.** Every miss was the model saying it couldn't find the answer, when retrieval hadn't surfaced it. On the construction-scaffold question, it pointed to the rule's cross-reference to part 1926 instead of reusing the general-industry number.
- **Stale documents are a big problem, and one rule fixes it:** without a version rule, superseded text appeared in the top 5 results for **41%** of questions about current rules. Sinking superseded text unless the question asks about the past brought that to **0%**.
- **Reranking cut cost about 18%** because the answer model reads fewer, better excerpts.

## Limits

- The full system's lead is **not statistically significant** on 32 questions (it won 2, lost 0 against hybrid + rerank; exact McNemar p = 0.50). The direction is consistent; the size needs a bigger test set.
- 5 subparts of one CFR part. No construction, recordkeeping or health standards.
- Questions were written after reading the rules (then paraphrased), which favors findable facts. Real user questions would be harder.
- Grading is strict string matching plus citation checks. Answers were also spot-checked by hand.
- LSA is a weak semantic model next to a pretrained embedder. It is here to show the mechanism, and on its own it was the weakest retriever.
- Not legal advice.
