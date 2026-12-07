# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.11 | 0.07 | 1.00 | 947 | 16584 | live |
| base-tool-few | tool | few | 0.29 | 0.27 | 1.00 | 1918 | 13741 | live |
| base-sql-few | sql | few | 0.28 | 0.13 | 0.67 | 471 | 1780 | live |
| adapted-tool-zero | tool | zero | 0.91 | 0.85 | 1.00 | 1047 | 3543 | live |
| adapted-sql-few | sql | few | 0.41 | 0.33 | 0.99 | 471 | 1242 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.2667,
  "adapted": 0.85
 },
 "tokens_per_solved": {
  "base_best": 13741,
  "adapted": 3543
 },
 "regression": {
  "contract": "sql",
  "base": 0.1333,
  "adapted": 0.3333,
  "delta": 0.2
 }
}
```
