# Khmer_MultiHop_RAG_for_Cambodian_Tourism_News

Course project for **Web Information Retrieval and Analytics (AMSI51IRW)**.

Track B: a crawled Khmer-language tourism news collection, classical and neural retrieval, hybrid search with re-ranking, and retrieval-augmented generation.

> Status: repository scaffold only. Data collection and experiments have not been run yet.

## Research objective

Investigate whether hybrid retrieval (BM25 + dense, RRF, cross-encoder re-ranking) improves evidence retrieval and answer correctness compared with individual retrieval methods for Khmer tourism news articles.

## Structure

```
khmer-tourism-multihop-rag/
├── config.yaml
├── requirements.txt
├── data/
│   ├── raw/
│   │   ├── kampucheathmey/
│   │   ├── kohsantepheap/
│   │   ├── freshnews/
│   │   └── camboja/
│   ├── processed/
│   │   ├── articles.jsonl
│   │   ├── passages.jsonl
│   │   └── metadata.csv
│   └── evaluation/
│       ├── retrieval_queries.jsonl
│       ├── relevance_judgments.csv
│       └── rag_questions.jsonl
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_khmer_tokenization.ipynb
│   └── 04_dataset_eda.ipynb
├── src/
│   ├── config.py
│   ├── crawler/
│   ├── preprocessing/
│   ├── retrieval/
│   └── evaluation/
├── reports/
└── README.md
```

## Quick start

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter lab
```

For Google Colab, install the requirements in the first cell and mount or clone the repository.

## Source verification

All candidate sources are disabled in `config.yaml` until they pass:

1. robots.txt inspection
2. terms-of-use and copyright review
3. Khmer article text extraction test
4. access-date and method recording

Do not enable a source without completing these checks.

## Pipeline checklist

- [ ] Phase 1: crawler, cleaning, Khmer segmentation, chunking, EDA
- [ ] Phase 1: 30 retrieval queries and 30 RAG questions with reference answers
- [ ] Phase 2: from-scratch inverted index, TF-IDF, BM25 with k1/b study
- [ ] Phase 2: pooled graded relevance judgments (0/1/2)
- [ ] Phase 3: dense retrieval, FAISS exact vs. approximate, hybrid RRF, re-ranking
- [ ] Phase 4: RAG with citations, with/without retrieval comparison, chunking study
- [ ] Phase 5: 20-failure error analysis and research question experiment
- [ ] Report, code, and presentation

## Data policy

News article text is copyrighted. Do not publish the crawled corpus in a public repository. `data/raw/` and `data/processed/` are git-ignored; commit crawl scripts, IDs, URLs, and aggregate statistics instead. Keep the evaluation files, which contain team-authored queries, answers, and judgments.

## Collection target

Aim for roughly 800-1,500 articles and 4,000-8,000 meaningful passages. The course minimum is 2,000 documents or passages, but a corpus at the minimum inflates retrieval scores.

## Evaluation artifacts

See `data/evaluation/README.md` for the query, judgment, and RAG-question schemas.
