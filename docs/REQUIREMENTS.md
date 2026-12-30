# Requirements Checklist

Status: Draft for approval at Gate 00.1
Sources: course final-project requirements (as reflected in the proposal), team proposal (`Khmer MultiHop-RAG for Cambodian Tourism News`), `config.yaml`, `data/evaluation/README.md`, and the plan-mapping review.

Every requirement must be verified with evidence at the named gate before the final submission (G06.4). Status values: `Pending`, `In progress`, `Met`, `Not met`.

## A. Collection, data and preprocessing

| ID | Requirement | Source | Verified at | Status |
|---|---|---|---|---|
| R-01 | Collection contains 2,000–50,000 documents or passages after chunking; report the actual count | Course / proposal §3.4 | G01.5 | Pending |
| R-02 | Own crawled Track B collection of Khmer tourism news from permitted sources | Proposal §3.1 | G00.2, G01.2 | Pending |
| R-03 | Polite crawler: URL frontier, robots.txt, rate limit/delay, retries, raw JSONL per source, pages fetched vs kept, access date and method recorded | Proposal §4 Phase 1; `config.yaml` | G01.1, G01.2 | Pending |
| R-04 | Source permission register completed before crawling; Ministry of Tourism official content stored separately from news | Proposal §3.1 | G00.2, G01.2 | Pending |
| R-05 | Cleaning removes HTML/navigation/ads/headers/footers, empty, duplicate, and irrelevant content; deduplication applied; metadata export written | Proposal §4 Phase 1 | G01.3 | Pending |
| R-06 | Khmer preprocessing: NFC normalization, ZWSP policy, segmentation benchmark (PyKhmerNLP vs Khmer-NLP, plus char n-gram fallback), stop-word test, explicit statement that stemming/lemmatization is not used | Proposal §4 Phase 1; notebooks 02–03 | G01.4 | Pending |
| R-07 | At least two chunking configurations (A: 200 tokens/30 overlap; B: 350 tokens/50 overlap); meaningful passages; no artificial tiny passages; passages preserve document ID, URL, date, source | Proposal §3.3, §4 Phase 1 | G01.5 | Pending |
| R-08 | EDA covers article/passage counts, token counts, vocabulary size, length distribution, source/category/date distribution, pages fetched vs kept, text survival rate | Proposal §4 Phase 1; notebook 04 | G01.5 | Pending |
| R-09 | Article text is not published in the public repository; raw/processed data git-ignored; IDs, URLs, access dates, and aggregate statistics committed instead | Proposal §3.1; README | G06.1, G06.2 | Pending |

## B. Retrieval methods

| ID | Requirement | Source | Verified at | Status |
|---|---|---|---|---|
| R-10 | From-scratch inverted index with posting lists and Boolean query processing | Proposal §4 Phase 2 | G02.1 | Pending |
| R-11 | TF-IDF retrieval with cosine similarity | Proposal §4 Phase 2 | G02.2 | Pending |
| R-12 | BM25 implementation | Proposal §4 Phase 2 | G02.3 | Pending |
| R-13 | BM25 `k1`/`b` study over `k1 ∈ {0.5, 1.2, 1.5, 2.0}` and `b ∈ {0, 0.25, 0.5, 0.75, 1.0}` (20 combinations), selected on development queries only | Plan mapping §3; `config.yaml` | G02.4 | Pending |
| R-14 | Sparse baselines compared on development queries (TF-IDF vs BM25, effectiveness and latency) | Proposal §4 Phase 2 | G02.5 | Pending |
| R-15 | Dense retrieval using `aisingapore/SEA-LION-E5-Embedding-600M` (or approved fallback), with query/passage prefixes | Proposal §4 Phase 3; `config.yaml` | G03.1 | Pending |
| R-16 | FAISS exact-search baseline and approximate ANN index (HNSW or IVF), compared by Recall@10 and latency | Proposal §4 Phase 3 | G03.1, G03.2 | Pending |
| R-17 | Hybrid retrieval with Reciprocal Rank Fusion of BM25 and dense rankings (RRF `k = 60`, pool top-100) | Proposal §4 Phase 3; `config.yaml` | G03.3 | Pending |
| R-18 | Cross-encoder re-ranking validated for Khmer; rerank top-50 candidates to top-10; RRF vs RRF+re-ranker compared including latency | Proposal §4 Phase 3; `config.yaml` | G03.4 | Pending |
| R-19 | Retrieval comparison across all required systems with P@10, MAP, nDCG@10, MRR, mean latency | Proposal §4 Phase 5 | G03.5, G05.3 | Pending |

## C. RAG

| ID | Requirement | Source | Verified at | Status |
|---|---|---|---|---|
| R-20 | RAG systems implemented: A LLM-only, B single-document RAG, C multi-document multi-hop RAG; D question-decomposition RAG is optional | Proposal §4 Phase 4; plan mapping | G04.3, G04.4 | Pending |
| R-21 | All RAG systems use the same evaluation questions and the same LLM/settings where possible | Proposal §4 Phase 4 | G04.1, G04.3 | Pending |
| R-22 | LLM feasibility test for Khmer answer generation before final model selection | Proposal §4 Phase 4; mapping gate 04.1 | G04.1 | Pending |
| R-23 | Generated Khmer answers cite original article sources (document IDs and URLs) | Proposal §1.2, §4 Phase 4 | G04.2–G04.4 | Pending |
| R-24 | Insufficient-evidence handling / abstention (optional extension; must not delay mandatory systems) | Plan mapping gate 04.8 | G04.2 | Pending |
| R-25 | RAG comparison includes at least two chunking configurations and different retrieval values of `k` | Proposal §4 Phase 4 | G04.5, G05.5 | Pending |

## D. Evaluation and research

| ID | Requirement | Source | Verified at | Status |
|---|---|---|---|---|
| R-26 | At least 30 retrieval queries and at least 30 RAG questions with reference answers and evidence document/passage IDs | Proposal §4 Phase 5 | G01.6, G05.1 | Pending |
| R-27 | Development queries (≥10) kept separate from held-out test queries; test set frozen before final evaluation; no tuning on test data | Plan mapping §3 | G05.1 | Pending |
| R-28 | Pooled relevance judgments: top-10 from at least 3 systems, merged/deduplicated, every pooled document graded 0/1/2, judges and disagreement resolution recorded, counts reported | Proposal §4 Phase 5; `data/evaluation/README.md` | G05.2 | Pending |
| R-29 | RAG metrics: context recall, context precision, faithfulness (0–2), correctness (0–2); LLM judge validated on ≥10 questions if used | Proposal §4 Phase 5; `config.yaml` | G05.4 | Pending |
| R-30 | At least 20 failed RAG answers analyzed and classified as retrieval failure or generation failure with examples and explanations | Proposal §4 Phase 5 | G05.6 | Pending |
| R-31 | Required experiments: sparse vs dense; BM25 vs dense vs hybrid RRF; hybrid with vs without re-ranking; exact vs approximate vector search; chunking A vs B; top-k sensitivity; LLM-only vs RAG; single-document vs multi-document RAG | Plan mapping §3, §8 | G05.5 | Pending |
| R-32 | Main research question answered using experimental evidence; no claim that hybrid retrieval is better unless results show it | Proposal Parts 2, 9 | G05.6 | Pending |
| R-33 | Optional extensions if time permits: All-Evidence Recall@k and component ablations (no BM25 / no dense / no re-ranker / no retrieval) | Plan mapping §5 | G05.5 | Pending |

## E. Delivery, reporting and reproducibility

| ID | Requirement | Source | Verified at | Status |
|---|---|---|---|---|
| R-34 | Final report ≤20 pages following the required structure: problem statement; collection and test set; methods; results and comparison; error analysis and research question; conclusion and limitations | Proposal Part 8 | G06.2 | Pending |
| R-35 | Presentation of 15–20 minutes followed by 5–10 minutes of questions; working prototype demonstrated | Proposal Part 8 | G06.3 | Pending |
| R-36 | Reproducible code repository/notebooks with run instructions; config, seeds, model IDs/revisions, library versions, corpus version, and run IDs recorded | Plan mapping §3 | G06.1 | Pending |
| R-37 | Model documentation and licenses cited (e.g., SEA-LION-E5 MIT license, re-ranker, LLM, Khmer NLP tools) | Proposal Part 7 | G06.2 | Pending |
| R-38 | Dataset documentation (dataset card), source permission register, access dates/methods, collection statistics | Proposal Part 7, Part 9 | G06.2 | Pending |
| R-39 | Final compliance review against this checklist signed off before submission | Proposal Part 9 | G06.4 | Pending |
| R-40 | All team members participate in relevance judgments and understand the complete system | Proposal Part 5, final agreement | G00.1, G05.2 | Pending |
