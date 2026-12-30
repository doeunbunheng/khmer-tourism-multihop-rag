# Team Assignments — 4 Members

Last updated: 2026-12-30
Team: Veasna, Sengmeng, Reaksa, Bunheng
Gate status is tracked in `docs/PROGRESS.md`; this file defines who does what.

## 1. Roster

| Member | Role code(s) | Focus | Main deliverable |
|---|---|---|---|
| Bunheng | TL, RG, EV lead | Team lead and architecture; hybrid RRF, cross-encoder re-ranking, RAG pipeline; evaluation lead and research synthesis | Hybrid/RAG system, evaluation tables, research answer, final report lead |
| Veasna | DA, EV co-coordinator | Source verification, crawler, full crawl; evaluation coordination (pooled-judgment logistics, annotation tracker, compliance) | Raw dataset, source register, qrels coordination, collection/compliance documentation |
| Sengmeng | PP | Cleaning, deduplication, Khmer NLP, chunking, EDA; Khmer answer QA; dataset card | Clean articles, passages A/B, EDA notebook, dataset documentation |
| Reaksa | RT | Sparse retrieval, BM25 tuning, dense embeddings/FAISS, retrieval comparison and ablations | Retrieval implementations, index/evaluation artifacts, retrieval result tables |

Role codes: **TL** Team Lead; **DA** Data collection & crawler; **PP** Preprocessing & EDA; **RT** Sparse/dense retrieval; **RG** Hybrid retrieval, re-ranking & RAG; **EV** Evaluation & research coordination.

## 2. Gate ownership matrix

| Gate | Primary owner | Support / reviewer |
|---|---|---|
| G00.1 Scope, roles & baseline | Bunheng | All review |
| G00.2 Source clearance register | Veasna | Bunheng |
| G00.3 Compute & model feasibility | Reaksa | Bunheng |
| G00.4 Pilot crawl & data feasibility | Veasna | Sengmeng |
| G01.1 Polite crawler | Veasna | Bunheng |
| G01.2 Full crawl archive | Veasna | Bunheng |
| G01.3 Cleaning & deduplication | Sengmeng | Veasna |
| G01.4 Khmer NLP benchmark & choice | Sengmeng | Bunheng |
| G01.5 Passages A/B, EDA & corpus validation | Sengmeng | Bunheng |
| G01.6 Evaluation set v1 | Reaksa (queries) + Bunheng (RAG questions) | Veasna, Sengmeng |
| G02.1 Inverted index + Boolean | Reaksa | Bunheng |
| G02.2 TF-IDF cosine retrieval | Reaksa | Bunheng |
| G02.3 BM25 implementation | Reaksa | Bunheng |
| G02.4 BM25 `k1`/`b` study on dev | Reaksa | Bunheng |
| G02.5 Sparse baselines review | Reaksa | Bunheng, Veasna |
| G03.1 Embeddings + FAISS exact | Reaksa | Bunheng |
| G03.2 FAISS ANN experiment | Reaksa | Bunheng |
| G03.3 Hybrid RRF | Bunheng | Reaksa |
| G03.4 Cross-encoder re-ranking | Bunheng | Reaksa |
| G03.5 Retrieval comparison & selection | Bunheng | Reaksa, Veasna |
| G04.1 LLM feasibility & selection | Bunheng | Reaksa |
| G04.2 Prompts, citations & abstention rules | Bunheng | Sengmeng (Khmer review) |
| G04.3 Systems A & B | Bunheng | Reaksa (integration) |
| G04.4 System C (+ optional D) | Bunheng | Reaksa (integration) |
| G04.5 Chunking/top-k study & RAG review | Bunheng | Sengmeng, Veasna |
| G05.1 Test collection frozen | Bunheng | Veasna |
| G05.2 Pooled qrels | Veasna (coordination) | All four judge; Bunheng verifies |
| G05.3 Held-out retrieval evaluation | Reaksa | Bunheng |
| G05.4 RAG evaluation | Bunheng | Veasna, Sengmeng, Reaksa (scoring) |
| G05.5 Ablations & experiments | Reaksa (retrieval) + Bunheng (RAG/chunking/top-k) | Veasna |
| G05.6 Error analysis & RQ answer | Bunheng (consolidation) | All four analyze 5 failures; Veasna reviews classification |
| G06.1 Reproducibility & repo cleanup | Bunheng | Reaksa (code/tests) |
| G06.2 Report & dataset documentation | Bunheng (report lead) | Veasna (permissions/collection), Sengmeng (dataset card/EDA), Reaksa (retrieval sections) |
| G06.3 Slides, demo & defense prep | Bunheng | All |
| G06.4 Compliance review & submission | Bunheng | Veasna (independent requirements check) |

## 3. Weekly tasks by member

### Week 1 — Preparation and data engineering

**Bunheng**
- G00.1: finalize plan/roles/decisions, repo baseline, and team sign-off.
- Support G00.3 with Reaksa: record Colab GPU limits and choose reranker/LLM fallbacks.
- G01.6: draft ≥30 Khmer RAG questions with reference answers and evidence document/passage IDs; write annotation guidelines with Reaksa.
- Confirm dev/test split (≥10 dev, ≥30 test) and start the gate tracker.

**Veasna**
- G00.2: complete `SOURCE_PERMISSIONS.md` for all six sources (robots.txt, terms/copyright, automated collection, Khmer extraction test, access date/method); recommend Approved/Rejected per source.
- G00.4: pilot crawl 30–50 articles from ≥1 approved source; report text survival, average length, and estimated passages/article.
- G01.1: implement polite crawler (frontier, robots, delay, retries, raw JSONL, fetched vs kept counters) with tests.
- G01.2: run full crawl, archive raw articles with IDs/URLs/access dates, keep Ministry of Tourism content separate, write crawl report.

**Sengmeng**
- Support G00.4: verify pilot Khmer text extraction and readability.
- G01.3: cleaning and deduplication (boilerplate, NFC, ZWSP policy, empty/duplicate/relevance filters, MinHash ≥0.9) → `articles.jsonl`, `metadata.csv`.
- G01.4: benchmark PyKhmerNLP vs Khmer-NLP on ≥200 sentences; stop-word test; char n-gram fallback; document that stemming/lemmatization is not used.
- G01.5: generate passages for configs A/B, run EDA, verify ≥2,000 meaningful passages, and submit corpus validation.
- Review G01.6 RAG questions for natural Khmer.

**Reaksa**
- G00.3: test SEA-LION-E5 loading/encoding and FAISS on Colab GPU; record VRAM/time and fallback choice (with Bunheng for reranker/LLM).
- G01.6: draft ≥10 development queries and ≥30 Khmer retrieval queries; validate against the frozen corpus for answerability.
- Set up retrieval module structure and unit-test plan.

### Week 2 — Sparse and dense retrieval

**Bunheng**
- Build evaluation metric utilities and pooling scripts in `src/evaluation/` (P@10, MAP, nDCG@10, MRR, latency, qrels).
- Prepare RRF and re-ranker interfaces; review sparse baseline results (G02.5).
- Run an early LLM Khmer feasibility sample in preparation for G04.1.
- Support Veasna with annotation templates and dev judgments.

**Veasna**
- Own evaluation logistics: judgment sheets, query assignment tracker, guideline review, dev-query judgments.
- Verify crawl/source evidence is complete for report and compliance.
- Back up review of G02.5; prepare collection/documentation sections.

**Sengmeng**
- Draft the dataset card and EDA report section.
- Review Khmer tokenization/passage quality used by sparse retrieval.
- Draft the faithfulness/correctness scoring rubric for RAG answers.

**Reaksa**
- G02.1–G02.4: from-scratch inverted index + Boolean, TF-IDF cosine, BM25, BM25 `k1`/`b` study on dev (20 combinations), unit tests.
- G02.5: TF-IDF vs BM25 dev comparison with latency; submit for review.
- G03.1: encode passages/queries with SEA-LION-E5 prefixes and build FAISS exact index; measure Recall@10/latency.
- G03.2: HNSW or IVF experiment; compare Recall@10 against exact and latency; choose index.

### Week 3 — Hybrid, re-ranking and RAG

**Bunheng**
- G03.3: RRF fusion (BM25 + dense, `k=60`, pool top-100).
- G03.4: validate `bge-reranker-v2-m3` on Khmer; rerank top-50 → top-10; compare RRF vs RRF+rerank.
- G03.5: run all-system retrieval comparison on dev; freeze chosen retriever for RAG.
- G04.1–G04.4: select LLM; write prompts/citation/abstention rules; implement Systems A, B, and C (D optional).
- G04.5: run chunking A/B and top-k sensitivity checks; run all systems on test queries for pooling.

**Veasna**
- G05.1/G05.2: confirm test set freeze; build the pool from every system's top-10 per test query, deduplicate, assign queries, and track judgments/disagreements.
- Support G05.4 by checking citations and evidence IDs.

**Sengmeng**
- G04.2/G04.5: review Khmer prompts and generated answers; flag unnatural or unsupported Khmer; check citations against passages.
- Prepare RAG answer scoring sheets and run the calibration set.

**Reaksa**
- Support G03.3–G03.5: run dense/hybrid/re-ranker comparisons, produce final retrieval result tables, and freeze retrieval systems.
- Deliver top-10 lists for every retrieval system on every test query to Veasna for pooling.
- Prepare retrieval ablations (exact vs ANN, sparse vs dense, hybrid with/without re-rank).

### Week 4 — Evaluation, research and delivery

**Bunheng**
- G05.4: compute context recall/precision, run RAG scoring protocol and LLM judge validation if used.
- G05.6: consolidate ≥20 failure analyses, write the research-question answer, and lead report integration.
- G06.1–G06.4: reproducibility, final report lead, slides/demo lead, compliance approval.

**Veasna**
- Finish pooled qrels tracking and resolve disagreements.
- Verify retrieval and RAG result tables (G05.3–G05.5).
- G06.2: write source permissions, collection and test-set sections; G06.4: independent compliance check.

**Sengmeng**
- G05.4: score 15 RAG answers for faithfulness/correctness (paired scoring).
- G05.6: analyze 5 failed answers.
- G06.2: write dataset card, preprocessing, EDA and collection-statistics sections; prepare slides for preprocessing/EDA.

**Reaksa**
- G05.3: compute held-out retrieval metrics for Boolean, TF-IDF, BM25, Dense exact, Dense ANN, Hybrid RRF, Hybrid+rerank (with Bunheng verification).
- G05.5: retrieval ablations, chunking comparison, and results figures/tables.
- G05.6: analyze 5 failed answers; G06.1: tests and reproducibility; G06.2: methods/retrieval results sections; G06.3: retrieval demo.

## 4. Shared tasks and splits

### Relevance judgments (G05.2)

30 test queries are divided for judging; each member grades every pooled document for their assigned queries. Borderline or disagreed grades get a second reviewer and are resolved in a short meeting, with the resolution logged.

| Member | Assigned test queries |
|---|---|
| Veasna | Q01–Q08 (8 queries) |
| Sengmeng | Q09–Q16 (8 queries) |
| Reaksa | Q17–Q23 (7 queries) |
| Bunheng | Q24–Q30 (7 queries) |

### RAG answer scoring (G05.4)

- Rubric calibration: all four score the same 5 calibration questions and agree on 0–2 criteria.
- Faithfulness and correctness: two independent scorers per question; disagreements resolved by discussion.

| Question group | Scorers |
|---|---|
| RQ01–RQ15 | Veasna + Reaksa |
| RQ16–RQ30 | Sengmeng + Bunheng |

Context recall/precision are computed from evidence IDs by Bunheng and verified by Veasna.

### Error analysis (G05.6)

- 20 failed RAG answers split 5 per member.
- Each failure is classified as retrieval failure or generation failure with evidence and cause.
- Bunheng consolidates themes and writes the RQ answer; Veasna reviews the classification for consistency.

### Report sections (≤20 pages)

| Section | Lead | Contributors |
|---|---|---|
| Problem Statement | Bunheng | All review |
| Collection and Test Set | Veasna | Sengmeng (preprocessing/statistics), Reaksa (queries/qrels) |
| Methods | Reaksa | Bunheng (RAG methods) |
| Results and Comparison | Bunheng | Reaksa (retrieval tables), all review |
| Error Analysis and Research Question | Bunheng | All (failure examples) |
| Conclusion and Limitations | Bunheng | All review |
| Dataset card / reproducibility appendix | Sengmeng | Reaksa (configs/versions) |

### Presentation and demo (15–20 min + 5–10 min Q&A)

- Bunheng: introduction, research question, RAG results, conclusion (about 5 minutes total).
- Veasna: collection, source verification, test set (about 3 minutes).
- Sengmeng: preprocessing, Khmer NLP, EDA (about 3 minutes).
- Reaksa: retrieval methods and retrieval results, retrieval demo (about 5–6 minutes).
- All members answer questions; Bunheng runs the RAG demo with Reaksa.

## 5. Backup matrix

| Area | Lead | Backup |
|---|---|---|
| Team lead / integration | Bunheng | Veasna |
| Crawling and sources | Veasna | Sengmeng |
| Preprocessing and EDA | Sengmeng | Veasna |
| Sparse/dense retrieval | Reaksa | Bunheng |
| Hybrid / re-ranking / RAG | Bunheng | Reaksa |
| Evaluation coordination | Bunheng + Veasna | Reaksa |
| Report integration | Bunheng | Veasna |

## 6. Collaboration rules

- Every gate needs a non-owner reviewer before status becomes `Approved`.
- Gate owner updates `docs/PROGRESS.md` with status and evidence link; reviewers sign off in the Evidence/notes field.
- Blockers are raised to Bunheng within 24 hours; decisions that change scope or data are recorded in `docs/DECISION_REGISTER.md`.
- All four members contribute to relevance judgments, failure analysis, and the final presentation.
- Article text is never committed to git; only IDs, URLs, access dates, statistics, code, and team-authored evaluation files.
