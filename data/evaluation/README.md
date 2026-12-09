# Evaluation artifacts

All team-authored evaluation data belongs here. These files are versioned so the report can be reproduced.

## retrieval_queries.jsonl

```json
{"query_id": "Q01", "query": "ឧទាហរណ៍សំណួរ", "type": "multi_hop", "language": "km", "notes": "English gloss for the team"}
```

`type`: `single_hop_factoid`, `multi_hop`, `comparison`, or `causal`.

## relevance_judgments.csv

```csv
query_id,doc_id,grade,judge,notes
Q01,KH-TOUR-0001,2,Sokha,Directly answers the query
```

`grade`: 0 = not relevant, 1 = partly relevant, 2 = highly relevant.

## rag_questions.jsonl

```json
{"question_id": "RQ01", "question": "សំណួរពហុជំហាន", "reference_answer": "ចម្លើយយោង", "evidence_doc_ids": ["KH-TOUR-0001"], "evidence_passage_ids": ["KH-TOUR-0001-P01"], "type": "multi_hop", "notes": ""}
```

## Pooling protocol

1. Run at least three systems for every query.
2. Take the top 10 results from each system.
3. Merge and deduplicate the pool.
4. Judge every pooled document with grades 0, 1, or 2.
5. Record the judge and resolve disagreements by discussion; note the resolution.
6. Report the number of judged documents per query and in total.

## RAG evaluation protocol

- At least 30 questions, with answers and evidence IDs.
- Retrieval: context recall and context precision at the selected k.
- Generation: faithfulness and correctness, each on a 0-2 scale.
- If an LLM judge is used, validate it on at least 10 questions against team judgments.
- Analyze at least 20 failed answers; label retrieval failure vs. generation failure.
