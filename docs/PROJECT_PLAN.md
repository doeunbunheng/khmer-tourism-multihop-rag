# Project Plan — Khmer MultiHop-RAG for Cambodian Tourism News

| Field | Value |
|---|---|
| Project title | Evaluating Hybrid Information Retrieval for Multi-Hop Question Answering over Khmer Tourism News Articles |
| Course | Web Information Retrieval and Analytics (AMSI51IRW) |
| Track | Track B — Own Crawled Collection |
| Domain / language | Cambodian tourism news / Khmer |
| Duration | 4 weeks |
| Team size | 4 members — Veasna, Sengmeng, Reaksa, Bunheng |
| Compute | Google Colab / available free GPU (confirm at G00.3) |
| Plan status | Draft for approval at Gate 00.1 |
| Version | 0.1 (2026-12-30) |

This plan reconciles the team proposal (Google Doc / local `.docx`), the course final-project instructions, and the existing repository scaffold. Where documents conflict, the decision and rationale are recorded in `docs/DECISION_REGISTER.md`.

## 1. Scope

### 1.1 Problem

Cambodian tourism information is published across many Khmer-language news articles: tourist arrivals, destinations, government policy, investment, hotels, transport, and revenue. Information about one issue is often distributed across several articles. A traditional keyword search finds individual matching documents but does not connect facts across articles, which is required for multi-hop questions.

### 1.2 Objective

Build a Khmer tourism news collection and a retrieval-augmented generation (RAG) pipeline, then measure whether hybrid retrieval (BM25 + dense embeddings, fused with Reciprocal Rank Fusion, with cross-encoder re-ranking) improves multi-hop evidence retrieval and answer correctness compared with individual retrieval methods.

### 1.3 In scope

- Polite crawling of permitted Khmer tourism news sources, plus Ministry of Tourism official pages stored separately.
- Cleaning, deduplication, Khmer normalization and segmentation, passage chunking, and EDA.
- Sparse baselines: from-scratch inverted index, Boolean search, TF-IDF, BM25 with `k1`/`b` study.
- Dense retrieval with FAISS exact search and approximate search (HNSW or IVF).
- Hybrid RRF fusion and cross-encoder re-ranking.
- RAG systems: LLM-only, single-document RAG, multi-document multi-hop RAG, with citations.
- Test collection with at least 30 retrieval queries and 30 RAG questions, pooled graded judgments, retrieval and RAG evaluation, and at least 20 failure analyses.
- Final report (maximum 20 pages), slides, presentation, and working prototype.

### 1.4 Out of scope / non-goals

- A production web application or polished user interface. A simple demo/prototype is sufficient.
- Publishing crawled article text in the public repository.
- Claiming that hybrid retrieval is better before experiments demonstrate it.
- Explicit question decomposition (System D) and abstention are optional extensions; they must not delay mandatory systems A–C.

## 2. Research questions and experiment mapping

| RQ | Question | Experiment | Metrics |
|---|---|---|---|
| RQ1 | How effectively do TF-IDF and BM25 retrieve relevant Khmer tourism news articles? | TF-IDF vs BM25 | P@10, MAP, nDCG@10, MRR, mean latency |
| RQ2 | Does dense retrieval improve semantic retrieval compared with BM25? | BM25 vs Dense (exact) | P@10, MAP, nDCG@10, MRR, mean latency |
| RQ3 (primary) | Does hybrid retrieval using Reciprocal Rank Fusion improve retrieval effectiveness? | BM25 vs Dense vs Hybrid RRF | P@10, MAP, nDCG@10, MRR, mean latency; optional All-Evidence Recall@k |
| RQ4 | Does cross-encoder re-ranking improve the ranking of relevant evidence? | Hybrid RRF vs Hybrid RRF + cross-encoder | nDCG@10, MRR, MAP, P@10, mean latency |
| RQ5 | How accurately can Multi-Hop RAG generate answers using evidence from multiple Khmer news articles? | LLM-only vs single-document RAG vs multi-document RAG | Context Recall, Context Precision, Faithfulness, Correctness |

The main experiment is RQ3. RQ1, RQ2, and RQ4 explain the components; RQ5 connects retrieval quality to answer quality.

## 3. Corpus and data plan

### 3.1 Candidate sources

All sources are unverified until recorded as Approved in `docs/SOURCE_PERMISSIONS.md`.

| Config key | Source | URL | Type | Raw folder |
|---|---|---|---|---|
| `freshnews` | Fresh News | https://freshnews.com.kh/ | News | `data/raw/freshnews/` |
| `kampucheathmey` | Kampuchea Thmey | https://www.kampucheathmey.com/ | News | `data/raw/kampucheathmey/` |
| `kohsantepheap` | Koh Santepheap Daily | https://kohsantepheapdaily.com.kh/ | News | `data/raw/kohsantepheap/` |
| `thmeythmey` | Thmey Thmey | https://thmeythmey.com/ | News | `data/raw/thmeythmey/` |
| `camboja` | CamboJA Khmer | https://khmer.cambojanews.com/ | News | `data/raw/camboja/` |
| `tourism_gov_kh` | Cambodia Ministry of Tourism | https://tourism.gov.kh/ | Government | `data/raw/tourism_gov_kh/` |

Note: `config.yaml` currently defines only `kampucheathmey`, `kohsantepheap`, `freshnews`, and `camboja` (all `enabled: false`, `verified: false`). `thmeythmey` and `tourism_gov_kh` must be added, and government content must remain stored separately from news articles.

### 3.2 Target size

- Course requirement: 2,000–50,000 documents or passages after chunking.
- Blocking minimum: **at least 2,000 meaningful passages** across the collected articles.
- Article target: start from approximately 400 unique full articles (proposal estimate); expand automatically until the 2,000-passage minimum is reached.
- Stretch range 600–1,000 articles / 3,000–5,000 passages is used only if pilot measurements show it is needed; the README figure (800–1,500 articles / 4,000–8,000 passages) is not a blocking target.
- Do not create artificial tiny passages to inflate the count.
- Record the final frozen counts at Gate G01.5.

### 3.3 Schemas

Articles (`data/processed/articles.jsonl`), one JSON object per line:

```json
{
  "document_id": "KH-TOUR-0001",
  "title": "ព័ត៌មានអំពីវិស័យទេសចរណ៍កម្ពុជា",
  "content": "Full Khmer article text...",
  "source": "Fresh News",
  "source_type": "news",
  "published_date": "2026-01-10",
  "url": "original_article_url",
  "category": "tourism_development",
  "language": "km",
  "access_date": "2026-12-30",
  "access_method": "crawler:requests+trafilatura"
}
```

Passages (`data/processed/passages.jsonl`), with source metadata propagated to every passage:

```json
{
  "passage_id": "KH-TOUR-0001-P01",
  "document_id": "KH-TOUR-0001",
  "text": "Meaningful Khmer passage...",
  "chunk_index": 1,
  "config": "A",
  "url": "original_article_url",
  "published_date": "2026-01-10",
  "source": "Fresh News"
}
```

### 3.4 Data policy

- `data/raw/` and `data/processed/` are git-ignored. Commit crawl scripts, document IDs, URLs, access dates, and aggregate statistics only.
- `data/evaluation/` files (team-authored queries, answers, judgments) are versioned.
- Record access date and method for every source and article.
- Do not crawl a source until it passes robots.txt, terms/copyright, automated-collection, and Khmer-extraction checks.

## 4. Technical architecture

```text
Khmer question
   ├─ Sparse:  Boolean | TF-IDF | BM25 (tuned k1, b)
   └─ Dense:   SEA-LION-E5 embeddings → FAISS (exact Flat / ANN HNSW or IVF)
                         │
                         ▼
          Reciprocal Rank Fusion (RRF, k=60, top-100 pool)
                         │
                         ▼
          Cross-encoder re-ranker (top-50 candidates → top-10)
                         │
                         ▼
          Context builder (top-k passages, deduplicated)
                         │
                         ▼
          LLM → Khmer answer + cited articles/URLs
```

### 4.1 Retrieval systems to evaluate

| System | Description |
|---|---|
| Boolean baseline | From-scratch inverted index + Boolean query processing |
| TF-IDF | TF-IDF weights, cosine similarity |
| BM25 | Tuned `k1`, `b` on development queries only |
| Dense exact | SEA-LION-E5 embeddings, exact FAISS search |
| Dense ANN | FAISS HNSW or IVF, compared against exact by Recall@10 and latency |
| Hybrid RRF | Reciprocal Rank Fusion of BM25 and dense rankings |
| Hybrid + re-ranker | RRF candidates reranked by a cross-encoder |

### 4.2 RAG systems to evaluate

| System | Retrieval | Multiple documents | Multi-hop strategy | Mandatory |
|---|---|---|---|---|
| A: LLM only | No | No | No | Yes |
| B: Single-document RAG | Yes | No | No | Yes |
| C: Standard multi-document RAG | Yes | Yes | Top-k evidence merge; no explicit decomposition | Yes |
| D: Multi-hop RAG | Yes | Yes | Question decomposition (optional extension) | No |

All systems use the same evaluation questions, the same answer-generation model, and the same sampling settings where possible.

### 4.3 Initial model and tool candidates

| Component | Primary candidate | Fallback / note |
|---|---|---|
| Khmer segmentation | PyKhmerNLP | Khmer-NLP; compare on ≥200 sentences; char n-gram fallback |
| Embeddings | `aisingapore/SEA-LION-E5-Embedding-600M` (1024-d, MIT) | `intfloat/multilingual-e5-large`, `BAAI/bge-m3` |
| Cross-encoder | `BAAI/bge-reranker-v2-m3` | Validate Khmer quality; choose alternative if weak |
| LLM | Qwen2.5-7B-Instruct | Gemma-2-9B-it, Llama-3.1-8B-Instruct, or served API model |
| Sparse | From-scratch Python implementations | `rank-bm25` only as a sanity check, not the submitted implementation |

### 4.4 Chunking configurations

| Config | Size (tokens) | Overlap (tokens) | Minimum chars |
|---|---|---|---|
| A | 200 | 30 | 80 |
| B | 350 | 50 | 80 |

Tokenizer is the embedding model tokenizer. Both configurations must produce meaningful passages; test and adjust after the pilot if needed, recording the change in the decision register.

### 4.5 Metrics

- **Retrieval:** P@10, MAP, nDCG@10, MRR, mean latency. Optional extension: All-Evidence Recall@10 and Recall@k.
- **FAISS ANN:** Recall@10 relative to exact search, plus query latency.
- **RAG:** context recall, context precision, faithfulness (0–2), correctness (0–2).
- **Error analysis:** at least 20 failed answers classified as retrieval failure or generation failure with examples.

## 5. Evaluation protocol

1. **Development/test separation.** At least 10 development queries are used for BM25 parameter tuning, model selection, chunking checks, and prompt iteration. At least 30 held-out test queries are never used for tuning.
2. **Test collection.** At least 30 test retrieval queries and at least 30 RAG questions with reference answers and evidence document/passage IDs. Frozen at Gate G05.1.
3. **Pooling.** Run all final retrieval systems (at least three) on every test query; take top 10 results from each system, merge and deduplicate. Judge every pooled document on 0/1/2 (not relevant / partly relevant / highly relevant). Record judges and how disagreements were resolved; report judged counts per query and total.
4. **RAG evaluation.** Score context recall and context precision against evidence IDs; score faithfulness and correctness on 0–2. If an LLM judge is used, validate it on at least 10 questions against team judgments or use team scoring as the primary result.
5. **Fair comparison.** All RAG systems share the same questions, LLM, settings, and evaluation rubric.
6. **Error analysis.** Analyze at least 20 failed RAG answers; classify each as retrieval failure or generation failure with examples and causes.
7. **Optional extensions.** All-Evidence Recall@k, ablations (no BM25 / no dense / no reranker / no retrieval), exact vs ANN, chunking A vs B, and top-k sensitivity.

## 6. Phase and gate plan (35 gates)

| Phase | Weeks | Gates | Objective | Exit deliverables |
|---|---|---|---|---|
| Phase 00 — Preparation & Source Clearance | 1 | 4 | Confirm scope, sources, team roles, compute feasibility | Approved plan, source register, feasibility report, pilot results |
| Phase 01 — Data Engineering & Test Collection | 1 | 6 | Build validated Khmer corpus and draft evaluation set | Crawl, clean articles, passages A/B, EDA, evaluation-set v1 |
| Phase 02 — Sparse Retrieval | 2 | 5 | Establish classical baselines | Inverted index, Boolean, TF-IDF, BM25, tuning results |
| Phase 03 — Neural, Hybrid & Re-ranking | 2–3 | 5 | Build neural and hybrid ranking systems | Embeddings, FAISS exact/ANN, RRF, re-ranker, comparison |
| Phase 04 — Multi-Hop RAG | 3 | 5 | Build working Khmer RAG prototype | A/B/C systems, prompts, citations, chunking/top-k results |
| Phase 05 — Evaluation & Research | 3–4 | 6 | Answer the research question with reproducible experiments | Qrels, held-out tables, RAG scores, ablations, error analysis |
| Phase 06 — Final Delivery | 4 | 4 | Package and defend the project | Reproducible repo, report, slides, demo, compliance sign-off |

Gate IDs, owners, and status are tracked in `docs/PROGRESS.md`. Gate summary:

- **Phase 00:** G00.1 Scope, roles & baseline; G00.2 Source clearance register; G00.3 Compute & model feasibility; G00.4 Pilot crawl & data feasibility.
- **Phase 01:** G01.1 Polite crawler; G01.2 Full crawl archive; G01.3 Cleaning & deduplication; G01.4 Khmer NLP benchmark & choice; G01.5 Passages A/B, EDA & corpus validation; G01.6 Evaluation set v1.
- **Phase 02:** G02.1 Inverted index + Boolean; G02.2 TF-IDF; G02.3 BM25; G02.4 BM25 `k1`/`b` study on dev; G02.5 Sparse baselines review.
- **Phase 03:** G03.1 Embeddings + FAISS exact; G03.2 FAISS ANN experiment; G03.3 Hybrid RRF; G03.4 Cross-encoder re-ranking; G03.5 Retrieval comparison & selection.
- **Phase 04:** G04.1 LLM feasibility & selection; G04.2 Prompts, citations & abstention rules; G04.3 Systems A & B; G04.4 System C (+ optional D); G04.5 Chunking/top-k study & RAG review.
- **Phase 05:** G05.1 Test collection frozen; G05.2 Pooled qrels; G05.3 Held-out retrieval evaluation; G05.4 RAG evaluation; G05.5 Ablations & experiments; G05.6 Error analysis & RQ answer.
- **Phase 06:** G06.1 Reproducibility & repo cleanup; G06.2 Report & dataset documentation; G06.3 Slides, demo & defense prep; G06.4 Compliance review & submission approval.

## 7. Four-week schedule

| Week | Gates | Main activities | Milestone |
|---|---|---|---|
| Week 1 | G00.1–G00.4, G01.1–G01.6 | Verify sources, pilot and full crawl, clean/dedup, Khmer segmentation benchmark, passages A/B, EDA, draft ≥30 test queries + ≥10 dev queries + ≥30 RAG questions, run compute feasibility | M1: Approved sources, frozen corpus with ≥2,000 meaningful passages, evaluation set v1 |
| Week 2 | G02.1–G02.5, G03.1–G03.2 | Inverted index, Boolean, TF-IDF, BM25, `k1`/`b` study on dev, embeddings and FAISS exact/ANN, annotation guidelines | M2: Sparse and dense baselines working and compared on dev |
| Week 3 | G03.3–G03.5, G04.1–G04.5, start G05.1–G05.2 | RRF, cross-encoder re-ranking, retrieval comparison, LLM selection, RAG A/B/C (+ optional D), citations, chunking/top-k checks, run all systems on test queries and begin pooling | M3: Working RAG prototype and all retrieval systems frozen |
| Week 4 | G05.2–G05.6, G06.1–G06.4 | Complete pooled judgments, held-out retrieval and RAG evaluation, ablations, ≥20 failure analyses, answer RQ, report, slides, demo, compliance | M4: Final submission approved |

Optional items (System D, abstention, extra ablations) are developed only after mandatory Week 3 deliverables are met. No optional item can delay Phase 05 or 06.

## 8. Team roles and responsibilities

The team is confirmed as four members: Veasna, Sengmeng, Reaksa, and Bunheng. Gate owner codes: **TL** = Team Lead (coordination, architecture); **DA** = Data collection & crawler; **PP** = Preprocessing & EDA; **RT** = Sparse/dense retrieval; **RG** = Hybrid retrieval, re-ranking & RAG; **EV** = Evaluation & research coordination.

| Member | Role code(s) | Primary responsibilities | Main deliverables |
|---|---|---|---|
| Bunheng | TL, RG, EV (lead) | Team lead and architecture; hybrid RRF, cross-encoder re-ranking, RAG pipeline (systems A–C, optional D); evaluation lead and final synthesis | Hybrid/RAG system, retrieval and RAG evaluation tables, research answer, final report lead |
| Veasna | DA, EV (co-coordinator) | Source verification and crawler; full crawl and raw archive; evaluation coordination (pooled-judgment logistics, annotation tracker, compliance); source documentation | Raw dataset, `SOURCE_PERMISSIONS.md`, qrels coordination, collection and compliance documentation |
| Sengmeng | PP | Cleaning, deduplication, Khmer NLP benchmark, passage generation, EDA; Khmer language QA of answers; dataset card | Clean dataset, passages A/B, EDA notebook, dataset documentation, RAG answer scoring |
| Reaksa | RT | Inverted index, Boolean, TF-IDF, BM25 and tuning; dense embeddings and FAISS exact/ANN; retrieval comparison and ablations | Retrieval implementations, index and evaluation artifacts, retrieval results tables |

Per-week tasks, shared annotation splits, and backup coverage are in `docs/TEAM_ASSIGNMENTS.md`; gate ownership is tracked in `docs/PROGRESS.md`.

All members contribute to testing, relevance judgments, error analysis, and the final presentation. No member approves a gate they own alone.

## 9. Risks and mitigations

| Risk | Likelihood / impact | Mitigation |
|---|---|---|
| Source blocks crawling or prohibits automated collection | Medium / High | Complete `SOURCE_PERMISSIONS.md` first; pilot each source; replace rejected sources with permitted alternatives |
| Fewer than 2,000 meaningful passages | Medium / High | Pilot measures passages/article; expand crawl or use permitted sources; do not create artificial tiny chunks |
| Khmer segmentation quality is poor | Medium / Medium | Benchmark PyKhmerNLP vs Khmer-NLP on ≥200 sentences; test char n-gram fallback; report failure examples |
| Colab GPU/VRAM/time limits | High / High | Gate G00.3 tests models early; batch encoding with checkpoints to Drive; smaller models/API fallback |
| Local Windows cannot run 4-bit LLMs (`bitsandbytes` is Linux-only) | High / Medium | Use Colab GPU or an API model; do not depend on local 4-bit generation |
| Cross-encoder weak for Khmer | Medium / Medium | Validate on Khmer samples at G03.4; keep RRF-without-rerank as an evaluated system; try another reranker |
| LLM produces poor Khmer answers | Medium / High | Gate G04.1 tests Khmer generation; compare candidate models; same chosen model/settings across systems; report limitation |
| Test-set leakage | Medium / High | Separate dev/test queries; tune only on dev; freeze test set at G05.1 |
| Annotation workload (30 queries, 30 questions, pooled qrels, 20 failures) | High / Medium | Draft evaluation set in Week 1; write guidelines; all members judge; pool only top-10 per system |
| Scope creep (System D, abstention, extra ablations) | Medium / High | Mandatory A–C first; optional items only after Week 3 mandatory gates pass |
| Copyright leak | Low / High | Keep raw/processed data git-ignored; commit IDs/URLs/stats and team-authored evaluation files only |
| Schedule slip | Medium / High | Weekly milestone review; reduce optional scope before reducing mandatory quality |

## 10. Repository conventions

Keep the current scaffold; do not migrate to a separate `configs/` layout (see D-005):

```text
khmer-tourism-multihop-rag/
├── config.yaml              # single configuration file
├── README.md
├── requirements.txt
├── data/
│   ├── raw/<source>/        # git-ignored
│   ├── processed/           # git-ignored
│   └── evaluation/          # versioned evaluation artifacts
├── docs/
│   ├── PROJECT_PLAN.md
│   ├── REQUIREMENTS.md
│   ├── PROGRESS.md
│   ├── DECISION_REGISTER.md
│   ├── SOURCE_PERMISSIONS.md
│   └── TEAM_ASSIGNMENTS.md
├── notebooks/               # 01–04 currently; add 05–08 as phases progress
├── src/
│   ├── config.py
│   ├── crawler/
│   ├── preprocessing/
│   ├── retrieval/           # add boolean, tfidf, bm25, dense, hybrid, reranker modules
│   ├── rag/                 # add in Phase 04
│   └── evaluation/
├── tests/                   # add during Phase 02
├── reports/                 # final report artifacts
└── presentation/            # add when slides exist (do not create a duplicate report/ folder)
```

`docs/` is the single source of truth for requirements, gates, and decisions. Update `README.md` when milestones change.

## 11. Reproducibility standard

- Record configuration values, random seeds, model IDs and revisions, library versions, corpus version/hash, and run IDs for every experiment.
- Keep raw and processed data out of git; document how to regenerate them from crawl scripts and document IDs/URLs.
- Provide run instructions that a teammate can follow on a fresh environment (local or Colab).
- Freeze the test collection and record the date/commit used for final results.
- Keep evaluation outputs (tables/figures) traceable to scripts/notebooks and configs.

## 12. Immediate next actions (Week 1, Gates 00.1–00.4)

1. **Bunheng (TL):** approve the remaining `Proposed` decisions in `docs/DECISION_REGISTER.md` and record team roster sign-off at G00.1; confirm the gate tracker with the four owners.
2. **Veasna:** complete `docs/SOURCE_PERMISSIONS.md` for all six sources (robots.txt, terms/copyright, automated collection, Khmer extraction, access date/method); enable only approved sources; run the 30–50 article pilot (G00.2, G00.4).
3. **Reaksa + Bunheng:** run the Colab compute feasibility test: SEA-LION-E5 embeddings, cross-encoder candidate, and one LLM; record VRAM/time and fallback choice (G00.3).
4. **Reaksa + Bunheng (with Sengmeng/Veasna review):** draft ≥10 dev queries, ≥30 test retrieval queries, ≥30 RAG questions with reference answers/evidence IDs, and the annotation guidelines; measure average article length from the pilot to project passage counts (G01.6 input).
