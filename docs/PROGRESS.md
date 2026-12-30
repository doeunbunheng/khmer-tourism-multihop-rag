# Progress Tracker

Last updated: 2026-12-30
Overall: **0 / 35 gates approved (0%)**

Workflow per gate: task definition → team lead approval → implementation → testing and evidence collection → independent team review → approve or request corrections → update documentation → proceed.

Status values: `Not started`, `In progress`, `Evidence submitted`, `Approved`, `Blocked`. A gate is `Approved` only when its evidence is linked and reviewed by a member other than the owner.

## Phase summary

| Phase | Weeks | Gates approved |
|---|---|---|
| Phase 00 — Preparation & Source Clearance | 1 | 0 / 4 |
| Phase 01 — Data Engineering & Test Collection | 1 | 0 / 6 |
| Phase 02 — Sparse Retrieval | 2 | 0 / 5 |
| Phase 03 — Neural, Hybrid & Re-ranking | 2–3 | 0 / 5 |
| Phase 04 — Multi-Hop RAG | 3 | 0 / 5 |
| Phase 05 — Evaluation & Research | 3–4 | 0 / 6 |
| Phase 06 — Final Delivery | 4 | 0 / 4 |
| **Total** | **4 weeks** | **0 / 35** |

## Team roster

| Member | Role code(s) | Focus | Gate ownership (primary) | Confirmed |
|---|---|---|---|---|
| Bunheng | TL, RG, EV lead | Team lead/architecture; hybrid RRF, re-ranking, RAG; evaluation lead and synthesis | G00.1, G03.3–G03.5, G04.1–G04.5, G05.1, G05.3–G05.6, G06.1–G06.4 | Yes |
| Veasna | DA, EV co-coordinator | Source verification, crawler, full crawl; pooled-judgment coordination and compliance | G00.2, G00.4, G01.1, G01.2, G05.2 | Yes |
| Sengmeng | PP | Cleaning, Khmer NLP, passages, EDA; Khmer answer QA and dataset documentation | G01.3–G01.5 | Yes |
| Reaksa | RT | Inverted index, TF-IDF, BM25 tuning, dense/FAISS, retrieval evaluation and ablations | G00.3, G02.1–G02.5, G03.1–G03.2 | Yes |

Role codes: **TL** Team Lead; **DA** Data collection & crawler; **PP** Preprocessing & EDA; **RT** Sparse/dense retrieval; **RG** Hybrid retrieval, re-ranking & RAG; **EV** Evaluation & research coordination. Shared gates (G01.6, G05.2, G05.4, G05.5, G06.2, G06.3) and backups are detailed in `docs/TEAM_ASSIGNMENTS.md`.

## Gate tracker

### Phase 00 — Preparation & Source Clearance (Week 1)

| Gate | Gate / exit criteria | Week | Owner | Status | Evidence |
|---|---|---|---|---|---|
| G00.1 | Scope, roles and baseline approved: plan, requirements, decision register, tracker signed off; team size and role assignments confirmed | W1 | Bunheng | Not started | — |
| G00.2 | Source clearance register complete for all six sources; only Approved sources enabled in `config.yaml` | W1 | Veasna | Not started | — |
| G00.3 | Compute and model feasibility: Colab GPU test for SEA-LION-E5, re-ranker candidate, and one LLM; VRAM/time recorded; fallback chosen | W1 | Reaksa + Bunheng | Not started | — |
| G00.4 | Pilot crawl and data feasibility: 30–50 articles from ≥1 approved source; extraction survival, average length, passages/article estimate; go/no-go on corpus target | W1 | Veasna + Sengmeng | Not started | — |

### Phase 01 — Data Engineering & Test Collection (Week 1)

| Gate | Gate / exit criteria | Week | Owner | Status | Evidence |
|---|---|---|---|---|---|
| G01.1 | Polite crawler implemented: URL frontier, robots.txt, delay, retries, raw JSONL, fetched vs kept counters; tests | W1 | Veasna | Not started | — |
| G01.2 | Full crawl archived: raw articles per source (news vs government separated), IDs, URLs, access date/method; crawl report | W1 | Veasna | Not started | — |
| G01.3 | Cleaning and deduplication: boilerplate removal, NFC, ZWSP policy, empty/duplicate/relevance filters, MinHash ≥0.9; `articles.jsonl` + `metadata.csv` | W1 | Sengmeng | Not started | — |
| G01.4 | Khmer NLP benchmark and choice: PyKhmerNLP vs Khmer-NLP on ≥200 sentences (boundary accuracy, failure examples), stop-word test, char n-gram fallback, no stemming | W1 | Sengmeng | Not started | — |
| G01.5 | Passages A/B, EDA and corpus validation: `passages.jsonl` for A (200/30) and B (350/50); EDA statistics; ≥2,000 meaningful passages; corpus approved/frozen | W1 | Sengmeng | Not started | — |
| G01.6 | Evaluation set v1 drafted: ≥10 dev queries, ≥30 held-out test queries, ≥30 RAG questions with reference answers and evidence doc/passage IDs; annotation guidelines | W1 | Reaksa + Bunheng | Not started | — |

### Phase 02 — Sparse Retrieval (Week 2)

| Gate | Gate / exit criteria | Week | Owner | Status | Evidence |
|---|---|---|---|---|---|
| G02.1 | From-scratch inverted index and Boolean query processing; unit tests | W2 | Reaksa | Not started | — |
| G02.2 | TF-IDF cosine retrieval; unit tests; dev results | W2 | Reaksa | Not started | — |
| G02.3 | BM25 implementation; unit tests (formula sanity check against reference) | W2 | Reaksa | Not started | — |
| G02.4 | BM25 `k1`/`b` study on dev: 20 combinations, selected parameters recorded | W2 | Reaksa | Not started | — |
| G02.5 | Sparse baselines reviewed: TF-IDF vs BM25 metrics and latency on dev; approved | W2 | Reaksa + Bunheng | Not started | — |

### Phase 03 — Neural, Hybrid & Re-ranking (Weeks 2–3)

| Gate | Gate / exit criteria | Week | Owner | Status | Evidence |
|---|---|---|---|---|---|
| G03.1 | Embeddings and FAISS exact baseline: query/passage prefixes, SEA-LION-E5 or approved fallback, exact search, Recall@10/latency | W2 | Reaksa | Not started | — |
| G03.2 | FAISS ANN experiment: HNSW or IVF; Recall@10 vs exact and latency; index chosen | W2 | Reaksa | Not started | — |
| G03.3 | Hybrid RRF implemented: BM25 + dense, RRF `k=60`, pool 100; dev evaluation | W3 | Bunheng | Not started | — |
| G03.4 | Cross-encoder re-ranking: Khmer validation, top-50 → top-10; RRF vs RRF+re-ranker metrics and latency | W3 | Bunheng | Not started | — |
| G03.5 | Retrieval comparison and retriever selection: all-system dev table; best retriever chosen and approved | W3 | Bunheng + Reaksa | Not started | — |

### Phase 04 — Multi-Hop RAG (Week 3)

| Gate | Gate / exit criteria | Week | Owner | Status | Evidence |
|---|---|---|---|---|---|
| G04.1 | LLM feasibility and selection: Khmer generation test; one model and settings across systems; fallback if needed | W3 | Bunheng | Not started | — |
| G04.2 | Prompts, citations and abstention rules: template, evidence format, citation IDs/URLs (abstention optional) | W3 | Bunheng | Not started | — |
| G04.3 | Systems A and B implemented: LLM-only and single-document RAG on the same questions/settings | W3 | Bunheng | Not started | — |
| G04.4 | System C implemented (multi-document top-k RAG); System D optional only if time permits | W3 | Bunheng | Not started | — |
| G04.5 | Chunking/top-k study and RAG review: chunk configs A/B and `k` values compared; prototype approved | W3 | Bunheng + Sengmeng | Not started | — |

### Phase 05 — Evaluation & Research (Weeks 3–4)

| Gate | Gate / exit criteria | Week | Owner | Status | Evidence |
|---|---|---|---|---|---|
| G05.1 | Test collection frozen: test queries, RAG questions, evidence IDs, reference answers locked; dev/test separation verified | W3 | Bunheng | Not started | — |
| G05.2 | Pooled qrels: all final retrieval systems top-10, pool/dedupe, grade 0/1/2, disagreement resolution recorded; frozen | W3–W4 | Veasna + all | Not started | — |
| G05.3 | Held-out retrieval evaluation: Boolean, TF-IDF, BM25, Dense exact, Dense ANN, Hybrid RRF, Hybrid+rerank; P@10, MAP, nDCG@10, MRR, mean latency (optional All-Evidence Recall@k) | W4 | Reaksa + Bunheng | Not started | — |
| G05.4 | RAG evaluation: context recall/precision, faithfulness, correctness (0–2) for A/B/C (+D if used); LLM judge validated on ≥10 questions if used | W4 | Bunheng + all | Not started | — |
| G05.5 | Ablations and experiments: sparse vs dense; hybrid vs individual; rerank vs no rerank; exact vs ANN; chunking; top-k; LLM-only vs RAG; single vs multi-doc | W4 | Reaksa + Bunheng | Not started | — |
| G05.6 | Error analysis and RQ answer: ≥20 failed answers classified retrieval vs generation with examples/causes; main RQ answered; independent review | W4 | Bunheng + all | Not started | — |

### Phase 06 — Final Delivery (Week 4)

| Gate | Gate / exit criteria | Week | Owner | Status | Evidence |
|---|---|---|---|---|---|
| G06.1 | Reproducibility and repo cleanup: configs/seeds/model versions/corpus version recorded; fresh-run instructions; tests pass; no article text committed | W4 | Bunheng + Reaksa | Not started | — |
| G06.2 | Report and dataset documentation: final report ≤20 pages per required structure; dataset card, source permissions, statistics, licenses | W4 | Bunheng + all | Not started | — |
| G06.3 | Slides, demo and defense prep: 15–20 min presentation + 5–10 min Q&A; working prototype | W4 | Bunheng + all | Not started | — |
| G06.4 | Compliance review and submission approval: `REQUIREMENTS.md` checklist signed; final deliverables approved | W4 | Bunheng + Veasna | Not started | — |

## Milestones

| Milestone | End of | Exit condition | Status |
|---|---|---|---|
| M1 | Week 1 | Approved sources; frozen corpus with ≥2,000 meaningful passages; evaluation set v1 drafted | Not started |
| M2 | Week 2 | Sparse and dense baselines working and compared on development queries | Not started |
| M3 | Week 3 | All retrieval systems frozen; working RAG prototype (A/B/C); pooling started | Not started |
| M4 | Week 4 | Final evaluation, report, slides, demo, compliance approved | Not started |
