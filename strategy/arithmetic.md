# Directional Signals: the arithmetic

## The threshold belongs to the venue

```
extreme(venue, market) = abs(funding_rate) ≥ p95(abs(funding_rate) history on that venue)
```

The 95th percentile is taken from the venue's own history for that market. A rate of 0.05% can be ordinary on one exchange and a once-a-month reading on another. Measuring each venue against itself is what makes two venues comparable.

## Agreement

```
confirming = venues where extreme(venue, market) is true
agree      = confirming venues that share one sign
signal     = count(agree) ≥ 2
```

## Recency and stability

```
hours_at_extreme ≤ 24      on the venue traded
sign_flips_24h   <  6      on the venue traded
```

## Direction

```
funding < 0  →  shorts pay longs  →  BUY
funding > 0  →  longs pay shorts  →  SELL
```

While the position is open it also receives funding, because it sits on the side being paid. That income is reported beside the price return and never added into it.

## Worked example

These numbers illustrate the rule. They are not a record of any signal.

| Venue | Funding rate | 95th percentile | At extreme? | Hours there | Flips in 24h |
| --- | --- | --- | --- | --- | --- |
| A | −0.085% | 0.060% | Yes | 5 | 0 |
| B | −0.071% | 0.055% | Yes | 3 | 1 |
| C | −0.020% | 0.050% | No | | 2 |
| D | +0.010% | 0.045% | No | | 4 |

Two venues are at their extreme and both are negative, so the signal stands. Funding is negative, so the trade is a buy. Venue A has the larger print, the extreme is 5 hours old, and the sign has not flipped: the order goes to A, with the owner's stop and target attached.

If venue B falls back below 0.055% an hour later, only one venue remains at its extreme and the position closes.
