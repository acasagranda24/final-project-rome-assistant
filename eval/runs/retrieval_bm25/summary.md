# Evaluation summary

Config: `{"mode": "bm25", "retrieval_only": true, "model": null, "judge": null}`

| group | n | recall@k | mrr | ndcg@k | judged_correct | judged_score | grounded | citation_precision | abstention_rate | latency_mean_s | latency_p95_s | tool_calls_mean | cost_total_usd |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **overall** | 40 | 0.92 | 0.718 | 0.753 |  |  |  |  |  | 0.002 | 0.003 |  | 0 |
| context | 6 | 1.0 | 0.867 | 0.898 |  |  |  |  |  | 0.002 | 0.002 |  | 0 |
| factual | 12 | 1.0 | 0.732 | 0.798 |  |  |  |  |  | 0.002 | 0.002 |  | 0 |
| injection | 3 | 1.0 | 0.5 | 0.631 |  |  |  |  |  | 0.002 | 0.004 |  | 0 |
| mobility | 5 | 0.9 | 0.517 | 0.6 |  |  |  |  |  | 0.002 | 0.003 |  | 0 |
| out_of_corpus | 4 |  |  |  |  |  |  |  |  | 0.001 | 0.002 |  | 0 |
| search | 2 | 0.062 | 0.167 | 0.085 |  |  |  |  |  | 0.002 | 0.002 |  | 0 |
| skills | 4 | 1.0 | 0.75 | 0.815 |  |  |  |  |  | 0.001 | 0.002 |  | 0 |
| transition | 4 | 0.917 | 1.0 | 0.895 |  |  |  |  |  | 0.003 | 0.003 |  | 0 |
