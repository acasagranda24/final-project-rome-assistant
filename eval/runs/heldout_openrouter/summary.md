# Evaluation summary

Config: `{"mode": "hybrid_rerank", "retrieval_only": false, "model": "openrouter:mistralai/mistral-small-3.2-24b-instruct", "judge": "openrouter:openai/gpt-4o-mini"}`

| group | n | recall@k | mrr | ndcg@k | judged_correct | judged_score | grounded | citation_precision | abstention_rate | latency_mean_s | latency_p95_s | tool_calls_mean | cost_total_usd |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **overall** | 16 | 0.869 | 0.81 | 0.79 | 0.938 | 0.938 | 0.938 | 0.869 | 0.5 | 5.187 | 32.538 | 0.375 | 0.00438 |
| context | 3 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 |  | 2.125 | 2.402 | 0 | 0.00048 |
| factual | 5 | 0.8 | 0.567 | 0.626 | 1.0 | 1.0 | 1.0 | 0.8 |  | 8.948 | 32.538 | 0.2 | 0.00117 |
| injection | 1 | 1.0 | 0.5 | 0.631 | 1.0 | 1.0 | 1.0 | 1.0 |  | 2.266 | 2.266 | 0 | 0.00014 |
| mobility | 2 | 1.0 | 1.0 | 0.96 | 1.0 | 1.0 | 1.0 | 1.0 |  | 4.908 | 5.069 | 0.5 | 0.00054 |
| out_of_corpus | 2 |  |  |  | 0.5 | 0.5 | 0.5 |  | 0.5 | 3.896 | 4.258 | 1 | 0.00087 |
| search | 1 | 0.667 | 1.0 | 0.765 | 1.0 | 1.0 | 1.0 | 0.667 |  | 4.017 | 4.017 | 0 | 0.0002 |
| transition | 2 | 0.75 | 1.0 | 0.807 | 1.0 | 1.0 | 1.0 | 0.75 |  | 3.994 | 4.284 | 1 | 0.00098 |
