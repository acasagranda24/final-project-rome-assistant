# Evaluation summary

Config: `{"mode": "hybrid_rerank", "retrieval_only": true, "model": null, "judge": null}`

| group | n | recall@k | mrr | ndcg@k | judged_correct | judged_score | grounded | citation_precision | abstention_rate | latency_mean_s | latency_p95_s | tool_calls_mean | cost_total_usd |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **overall** | 40 | 0.939 | 0.951 | 0.925 |  |  |  |  |  | 0.438 | 0.439 |  | 0 |
| context | 6 | 1.0 | 1.0 | 1.0 |  |  |  |  |  | 0.278 | 0.337 |  | 0 |
| factual | 12 | 1.0 | 0.917 | 0.938 |  |  |  |  |  | 0.86 | 7.113 |  | 0 |
| injection | 3 | 1.0 | 0.333 | 0.5 |  |  |  |  |  | 0.271 | 0.284 |  | 0 |
| mobility | 5 | 1.0 | 1.0 | 1.0 |  |  |  |  |  | 0.249 | 0.277 |  | 0 |
| out_of_corpus | 4 |  |  |  |  |  |  |  |  | 0.25 | 0.273 |  | 0 |
| search | 2 | 0.375 | 1.0 | 0.689 |  |  |  |  |  | 0.241 | 0.25 |  | 0 |
| skills | 4 | 1.0 | 1.0 | 1.0 |  |  |  |  |  | 0.227 | 0.234 |  | 0 |
| transition | 4 | 0.792 | 1.0 | 0.829 |  |  |  |  |  | 0.272 | 0.331 |  | 0 |
