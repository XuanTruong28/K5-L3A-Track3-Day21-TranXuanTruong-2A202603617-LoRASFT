# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.20 | 0.13 | 1.00 | 948 | 8897 | live |
| base-tool-few | tool | few | 0.39 | 0.37 | 1.00 | 1924 | 10599 | live |
| base-sql-few | sql | few | 0.22 | 0.13 | 0.66 | 471 | 2271 | live |
| adapted-tool-zero | tool | zero | 1.00 | 1.00 | 1.00 | 1033 | 2986 | live |
| adapted-sql-few | sql | few | 0.29 | 0.27 | 1.00 | 471 | 1772 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.3667,
  "adapted": 1.0
 },
 "tokens_per_solved": {
  "base_best": 10599,
  "adapted": 2986
 },
 "regression": {
  "contract": "sql",
  "base": 0.1333,
  "adapted": 0.2667,
  "delta": 0.1334
 }
}
```
