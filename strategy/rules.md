# Directional Signals: the rules

| | |
| --- | --- |
| **Watches** | Funding rate per venue against that venue's own history, the hours the rate has stood at its extreme, 24 hour sign flips, and liquidity. |
| **Extreme means** | The absolute funding rate is at or above the venue's own 95th percentile. Each venue is measured against itself, because what counts as high differs by exchange. |
| **Enters when** | Two or more independent venues are at their extreme with the same sign, the extreme is 24 hours old or less on the venue traded, and funding there has flipped sign fewer than 6 times in 24 hours. |
| **Direction** | Negative funding: buy. Positive funding: sell. The trade always takes the side that is being paid. |
| **Sizes** | From the owner's limits. A signal carries a direction and a venue, never a size. |
| **Protects** | A stop-loss and a take-profit on every new position, at levels the owner sets. |
| **Exits when** | Funding flips sign on the venue held, or fewer than two venues remain at their extreme with the same sign. |
| **Stands down when** | Fewer than two venues agree, the extreme is older than 24 hours, a reading is missing, or a price is older than 15 minutes. |

These rules summarize [`STRATEGY.md`](../STRATEGY.md). Where the two differ, the prompt is the authority.
