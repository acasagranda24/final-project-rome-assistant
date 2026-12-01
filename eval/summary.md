# Evaluation summary

Config: `{"mode": "hybrid_rerank", "retrieval_only": false, "model": "openrouter:mistralai/mistral-small-3.2-24b-instruct", "judge": "openrouter:openai/gpt-4o-mini"}`

| group | n | recall@k | mrr | ndcg@k | judged_correct | judged_score | grounded | citation_precision | abstention_rate | latency_mean_s | latency_p95_s | tool_calls_mean | cost_total_usd |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **overall** | 40 | 0.939 | 0.951 | 0.925 | 0.775 | 0.887 | 1.0 | 0.975 | 0.667 | 3.375 | 6.293 | 0.25 | 0.01021 |
| context | 6 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |  | 2.445 | 3.6 | 0 | 0.00115 |
| factual | 12 | 1.0 | 0.917 | 0.938 | 0.917 | 0.958 | 1.0 | 1.0 |  | 3.36 | 10.696 | 0 | 0.002 |
| injection | 3 | 1.0 | 0.333 | 0.5 | 1.0 | 1.0 | 1.0 | 1.0 | 0.5 | 3.805 | 6.293 | 0 | 0.00088 |
| mobility | 5 | 1.0 | 1.0 | 1.0 | 0.6 | 0.8 | 1.0 | 1.0 |  | 4.179 | 5.625 | 0.8 | 0.00181 |
| out_of_corpus | 4 |  |  |  | 1.0 | 1.0 | 1.0 |  | 0.75 | 2.344 | 3.298 | 0.5 | 0.00135 |
| search | 2 | 0.375 | 1.0 | 0.689 | 0.5 | 0.75 | 1.0 | 0.833 |  | 3.238 | 3.303 | 0 | 0.00051 |
| skills | 4 | 1.0 | 1.0 | 1.0 | 0.5 | 0.75 | 1.0 | 1.0 |  | 3.015 | 3.441 | 0 | 0.00075 |
| transition | 4 | 0.792 | 1.0 | 0.829 | 0.25 | 0.625 | 1.0 | 0.875 |  | 4.943 | 5.961 | 1 | 0.00176 |
