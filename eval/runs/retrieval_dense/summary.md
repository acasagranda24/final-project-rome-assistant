# Evaluation summary

Config: `{"mode": "dense", "retrieval_only": true, "model": null, "judge": null}`

| group | n | recall@k | mrr | ndcg@k | judged_correct | judged_score | grounded | citation_precision | abstention_rate | latency_mean_s | latency_p95_s | tool_calls_mean | cost_total_usd |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **overall** | 40 | 0.911 | 0.941 | 0.907 |  |  |  |  |  | 0.289 | 0.247 |  | 0 |
| context | 6 | 1.0 | 1.0 | 1.0 |  |  |  |  |  | 0.008 | 0.011 |  | 0 |
| factual | 12 | 1.0 | 0.958 | 0.969 |  |  |  |  |  | 0.928 | 10.389 |  | 0 |
| injection | 3 | 0.0 | 0.0 | 0.0 |  |  |  |  |  | 0.02 | 0.038 |  | 0 |
| mobility | 5 | 1.0 | 0.9 | 0.926 |  |  |  |  |  | 0.009 | 0.012 |  | 0 |
| out_of_corpus | 4 |  |  |  |  |  |  |  |  | 0.021 | 0.035 |  | 0 |
| search | 2 | 0.312 | 1.0 | 0.638 |  |  |  |  |  | 0.064 | 0.12 |  | 0 |
| skills | 4 | 1.0 | 1.0 | 1.0 |  |  |  |  |  | 0.008 | 0.008 |  | 0 |
| transition | 4 | 0.833 | 1.0 | 0.827 |  |  |  |  |  | 0.007 | 0.007 |  | 0 |
