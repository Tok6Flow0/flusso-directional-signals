# Directional Signals calculations

Compare each venue’s absolute funding rate with its own 95th percentile. Use the supplied percentile or the nearest-rank value from 30 complete days of payouts at the same interval. A ratio of 1 qualifies.

| Venue | Funding | Absolute p95 | Magnitude / p95 |
| --- | ---: | ---: | ---: |
| A | −0.090% | 0.060% | 1.50 |
| B | −0.075% | 0.060% | 1.25 |

Both rates are negative, so the order is a buy. Both ratios reach 1.25, giving a score of 0.9. Deduct 0.2 if the mark differs from the positive index by more than 0.5%. The minimum score is 0.5.

## Worked example

```text
unused allocation A = $10,000
notional cap B      = 10% × A = $1,000
planned loss R      = 0.25% × A = $25
entry / stop / target = $100 / $98.50 / $103
lot value V         = $100 × 1 unit = $100
loss per lot D      = $1.50 price risk + $0.20 friction = $1.70
whole lots          = floor(min(B / V, R / D)) = 10
```

At ten lots the planned loss is $17 and the notional is $1,000. A tighter $12 risk limit reduces the order to seven lots with $11.90 planned loss. Recompute after tick rounding. For a short, the stop belongs above entry and the target below.

These examples use hypothetical inputs. See the [order procedure](../STRATEGY.md) and [Bybit’s funding calculation](https://www.bybit.com/en/help-center/article/Funding-fee-calculation).
