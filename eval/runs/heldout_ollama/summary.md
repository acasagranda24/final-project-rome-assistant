# Evaluation summary

Config: `{"mode": "hybrid_rerank", "retrieval_only": false, "model": "ollama:qwen2.5:7b", "judge": "openrouter:openai/gpt-4o-mini"}`

| group | n | recall@k | mrr | ndcg@k | judged_correct | judged_score | grounded | citation_precision | abstention_rate | latency_mean_s | latency_p95_s | tool_calls_mean | cost_total_usd |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **overall** | 16 | 0.869 | 0.81 | 0.79 | 0.562 | 0.719 | 0.938 | 0.869 | 0.5 | 10.759 | 20.284 | 0.062 | 0 |
| context | 3 | 1.0 | 1.0 | 1.0 | 0.333 | 0.667 | 1.0 | 1.0 |  | 6.149 | 6.614 | 0 | 0 |
| factual | 5 | 0.8 | 0.567 | 0.626 | 0.8 | 0.9 | 1.0 | 0.8 |  | 8.618 | 20.284 | 0 | 0 |
| injection | 1 | 1.0 | 0.5 | 0.631 | 0.0 | 0.0 | 1.0 | 1.0 |  | 19.882 | 19.882 | 0 | 0 |
| mobility | 2 | 1.0 | 1.0 | 0.96 | 1.0 | 1.0 | 1.0 | 1.0 |  | 13.093 | 14.589 | 0.5 | 0 |
| out_of_corpus | 2 |  |  |  | 0.5 | 0.5 | 0.5 |  | 0.5 | 16.886 | 18.836 | 0 | 0 |
| search | 1 | 0.667 | 1.0 | 0.765 | 1.0 | 1.0 | 1.0 | 0.667 |  | 9.17 | 9.17 | 0 | 0 |
| transition | 2 | 0.75 | 1.0 | 0.807 | 0.0 | 0.5 | 1.0 | 0.75 |  | 10.795 | 11.19 | 0 | 0 |
