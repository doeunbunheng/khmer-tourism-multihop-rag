# Source Permission Register

Status: Gate G00.2 — **Pending** (all sources unverified)
Owner: DA
Policy source: proposal §3.1; `config.yaml` (`respect_robots_txt: true`, `delay_seconds: 2.0`); README "Source verification".

## Rules

1. No source may be crawled until every check below is complete and its Status is **Approved**.
2. If a site does not permit automated research collection, do not crawl it; choose a permitted alternative and record the change in `DECISION_REGISTER.md`.
3. Do not assume publicly visible articles are free to download, redistribute, or reproduce. Article text stays out of the public repository.
4. Record the access date and method for every source and every crawl run (e.g., `requests` + `trafilatura`, `YYYY-MM-DD`).
5. Ministry of Tourism content is official government material and must be stored separately (`source_type = government`) from news articles (`source_type = news`).
6. Respect `robots.txt` and configured crawl delay (`delay_seconds: 2.0`); keep `max_pages_per_site` within configured limits.

## Register

| Key | Source | URL | Type | robots.txt (date / result) | Terms & copyright reviewed | Automated research collection permitted? | Khmer extraction test (date / kept %) | Access date & method | Status |
|---|---|---|---|---|---|---|---|---|---|
| `freshnews` | Fresh News | https://freshnews.com.kh/ | News | Pending | Pending | Pending | Pending | Pending | Pending |
| `kampucheathmey` | Kampuchea Thmey | https://www.kampucheathmey.com/ | News | Pending | Pending | Pending | Pending | Pending | Pending |
| `kohsantepheap` | Koh Santepheap Daily | https://kohsantepheapdaily.com.kh/ | News | Pending | Pending | Pending | Pending | Pending | Pending |
| `thmeythmey` | Thmey Thmey | https://thmeythmey.com/ | News | Pending | Pending | Pending | Pending | Pending | Pending |
| `camboja` | CamboJA Khmer | https://khmer.cambojanews.com/ | News | Pending | Pending | Pending | Pending | Pending | Pending |
| `tourism_gov_kh` | Cambodia Ministry of Tourism | https://tourism.gov.kh/ (news: https://tourism.gov.kh/news/app-news-and-media) | Government | Pending | Pending | Pending | Pending | Pending | Pending |

Status values: `Pending`, `Approved`, `Rejected`, `Replaced`.

## Required checks per source

- [ ] robots.txt fetched; record URL, date, and whether the proposed crawl paths are allowed.
- [ ] Terms of use / copyright / reprint policy reviewed; note whether automated research collection and storage are permitted.
- [ ] Automated collection permitted: yes/no/unknown — if no or unknown, do not crawl; replace source.
- [ ] Sample Khmer tourism article extraction test: URL, date, extraction tool, estimated text survival rate, failure examples.
- [ ] Access date and method recorded.
- [ ] Evidence saved or linked (e.g., `docs/evidence/sources/<key>/robots.txt`, notes, sample URLs).

## Configuration status

- `config.yaml` currently defines four sources: `kampucheathmey`, `kohsantepheap`, `freshnews`, `camboja` (all `enabled: false`, `verified: false`).
- `thmeythmey` and `tourism_gov_kh` are in the proposal but not yet in `config.yaml`; add them (disabled/unverified) and create `data/raw/thmeythmey/` and `data/raw/tourism_gov_kh/` before the crawl.
- Set `verified: true` and `enabled: true` only after the Status above is `Approved`.

## Change log

| Date | Source key | Change | By |
|---|---|---|---|
| 2026-12-30 | all | Register created (all Pending) | Plan draft |
