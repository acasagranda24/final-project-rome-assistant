# Evaluation summary

Config: `{"mode": "hybrid", "retrieval_only": true, "model": null, "judge": null}`

| group | n | recall@k | mrr | ndcg@k | judged_correct | judged_score | grounded | citation_precision | abstention_rate | latency_mean_s | latency_p95_s | tool_calls_mean | cost_total_usd |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **overall** | 40 | 0.918 | 0.868 | 0.857 |  |  |  |  |  | 0.144 | 0.021 |  | 0 |
| context | 6 | 1.0 | 1.0 | 1.0 |  |  |  |  |  | 0.009 | 0.009 |  | 0 |
| factual | 12 | 1.0 | 0.833 | 0.877 |  |  |  |  |  | 0.457 | 5.359 |  | 0 |
| injection | 3 | 1.0 | 0.333 | 0.5 |  |  |  |  |  | 0.01 | 0.013 |  | 0 |
| mobility | 5 | 1.0 | 0.867 | 0.9 |  |  |  |  |  | 0.009 | 0.01 |  | 0 |
| out_of_corpus | 4 |  |  |  |  |  |  |  |  | 0.009 | 0.009 |  | 0 |
| search | 2 | 0.188 | 0.417 | 0.265 |  |  |  |  |  | 0.01 | 0.011 |  | 0 |
| skills | 4 | 1.0 | 1.0 | 1.0 |  |  |  |  |  | 0.01 | 0.013 |  | 0 |
| transition | 4 | 0.708 | 1.0 | 0.771 |  |  |  |  |  | 0.01 | 0.011 |  | 0 |
