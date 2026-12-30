# Decision Register

Status: Draft for approval at Gate 00.1
Last updated: 2026-12-30

Status values: `Decided` (from proposal/course, not open), `Proposed` (recommended in this plan, needs team approval), `Open` (must be decided at the named gate).

## Register

| ID | Topic | Decision / proposal | Status | Owner | Decide at |
|---|---|---|---|---|---|
| D-001 | Project title and track | Title: *Evaluating Hybrid Information Retrieval for Multi-Hop Question Answering over Khmer Tourism News Articles*; Track B (own crawled collection); language Khmer; duration 4 weeks | Decided | TL | Proposal |
| D-002 | Research questions | RQ1–RQ5 as in the proposal; RQ3 (hybrid RRF) is the primary research experiment | Decided | TL | Proposal |
| D-003 | Corpus target | Blocking minimum: **≥2,000 meaningful passages**. Start from ~400 unique articles and expand until the passage minimum is met; 600–1,000 articles / 3,000–5,000 passages is a stretch range only if the pilot shows it is needed; maximum 50,000. Reconciles proposal (~400 / ≥2,000 / max 50,000), mapping (600–1,000 / 3,000–5,000), and README (800–1,500 / 4,000–8,000) | Proposed | TL + DA | G00.1 |
| D-004 | Source set and storage | Use the proposal's five news sources plus Ministry of Tourism official pages stored separately (`source_type = news` vs `government`). Add missing `thmeythmey` and `tourism_gov_kh` entries to `config.yaml`; crawl only sources marked Approved in `SOURCE_PERMISSIONS.md` | Proposed | DA | G00.2 |
| D-005 | Repository layout | Keep the current scaffold: single `config.yaml`, existing `src/` packages, `data/evaluation/`, `reports/`. Add `docs/`, `tests/`, and (if needed) `presentation/`. Do not migrate to a separate `configs/` directory or duplicate `report/` + `reports/` | Proposed | TL | G00.1 |
| D-006 | RAG system scope | Systems A (LLM-only), B (single-document RAG), C (multi-document RAG) are mandatory. System D (question decomposition) and abstention are optional and must not delay A–C or Phase 05 | Proposed | RG | G04.4 |
| D-007 | Team size and assignments | Team of 4 confirmed (2026-12-30): **Bunheng** (TL, RG, EV lead), **Veasna** (DA, EV co-coordinator), **Sengmeng** (PP), **Reaksa** (RT). Detailed per-week tasks, annotation splits, and backups are in `docs/TEAM_ASSIGNMENTS.md`; gate owners are in `docs/PROGRESS.md` | Decided | Bunheng | G00.1 |
| D-008 | Compute environment | Primary: Google Colab/free GPU. Local Windows cannot run 4-bit LLM generation (`bitsandbytes` in `requirements.txt` is Linux-only). Fallback: smaller model or hosted API; embeddings/reranker may run on CPU if needed | Open | RT + RG | G00.3 |
| D-009 | Tuning and evaluation split | At least 10 development queries for BM25 `k1`/`b`, model/chunking checks, and prompt iteration. At least 30 held-out test queries untouched for tuning. Pooled qrels built only after all final retrieval systems are frozen | Proposed | EV | G00.1 |
| D-010 | Embedding model | Primary: `aisingapore/SEA-LION-E5-Embedding-600M` (1024-d, MIT). Fallbacks only if feasibility fails: `intfloat/multilingual-e5-large`, `BAAI/bge-m3` | Proposed | RT | G03.1 |
| D-011 | Cross-encoder re-ranker | Primary: `BAAI/bge-reranker-v2-m3`. Must be validated on Khmer samples; if weak, evaluate RRF without re-ranker as the final hybrid and document the limitation | Open | RG | G03.4 |
| D-012 | LLM for RAG | Candidates: `Qwen/Qwen2.5-7B-Instruct`, `google/gemma-2-9b-it`, `meta-llama/Llama-3.1-8B-Instruct`, or a hosted API model if Colab GPU is insufficient. One chosen model/settings used for all RAG systems A–D | Open | RG | G04.1 |
| D-013 | Khmer segmentation and preprocessing | Compare PyKhmerNLP and Khmer-NLP on ≥200 sentences; test with/without stop-word removal; char n-gram fallback; no stemming/lemmatization; NFC normalization; preserve ZWSP by default | Open | PP | G01.4 |
| D-014 | Chunking configurations | Initial: A = 200 tokens / 30 overlap; B = 350 tokens / 50 overlap; embedding-model tokenizer; minimum 80 chars per chunk. May be adjusted after the pilot; changes recorded here | Decided initial | PP | Confirm at G01.5 |
| D-015 | Relevance scale and pooling | Graded relevance 0 (not relevant), 1 (partly relevant), 2 (highly relevant); pool = top-10 from at least 3 systems (all final retrieval systems); every pooled document judged; record judge and disagreement resolution; report judged counts | Decided | EV | Proposal / `data/evaluation/README.md` |
| D-016 | BM25 parameter grid | `k1 ∈ {0.5, 1.2, 1.5, 2.0}` × `b ∈ {0, 0.25, 0.5, 0.75, 1.0}` = 20 combinations, evaluated on development queries only | Proposed | RT | G02.4 |
| D-017 | RRF and re-rank defaults | RRF `k = 60`, fusion pool `top_k = 100`; re-rank top-50 candidates to top-10 (values from `config.yaml`) | Decided initial | RG | Confirm at G03.3–G03.4 |
| D-018 | Evaluation judging | Primary scoring by team members against written guidelines; optional LLM judge only if validated on ≥10 questions against team judgments | Proposed | EV | G05.4 |
| D-019 | Documentation and report location | Final report artifacts in `reports/`; slides in `presentation/` (create when needed); do not create a second `report/` folder | Proposed | TL | G00.1 |

## Notes on high-impact decisions

- **D-003 (corpus size):** The proposal estimates ~400 articles but sets ≥2,000 passages as the hard requirement. If 400 articles yield only ~1,000–1,600 passages at 200–350 tokens per chunk, the article target must rise. Gate G00.4 measures average passages per article from the pilot; G01.2 expands the crawl until the passage minimum is met. Do not manufacture tiny chunks to reach 2,000.
- **D-004 (sources):** The proposal lists 5 news sources plus the Ministry of Tourism; `config.yaml` currently misses `thmeythmey` and `tourism_gov_kh`. Add them as disabled/unverified entries first; enable only after `SOURCE_PERMISSIONS.md` records approval. Official government content must remain distinguishable (`source_type = government`) from media reporting.
- **D-005 (layout):** The plan-mapping review proposed `configs/`, `evaluation/`, `src/indexing/`, `src/rag/`, `report/`, `presentation/`. The repository already has a single `config.yaml`, `data/evaluation/`, `src/retrieval/`, and `reports/`. Keeping the existing scaffold avoids duplicate paths and broken imports; new directories are added only where needed.
- **D-006 (RAG scope):** The proposal's System C is a multi-document multi-hop RAG. The mapping split this into C (standard multi-document top-k RAG) and D (explicit question decomposition). Only C is mandatory; D is an optional research extension.
- **D-008 (compute):** `config.yaml` specifies 7–9B LLMs with `load_in_4bit: true`, but `requirements.txt` installs `bitsandbytes` only on Linux. On the current Windows machine, use Colab/Kaggle GPU or a hosted API model. Confirm SEA-LION-E5-600M, re-ranker, and LLM memory/time at G00.3 before Phase 03/04.
