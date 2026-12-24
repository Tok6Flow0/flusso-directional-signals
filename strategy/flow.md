# Directional Signals order flow

The [machine-readable flow](../flow.json) includes the data sources, account inputs and venue outputs for the [procedure](../STRATEGY.md).

```mermaid
flowchart TD
    n0["Reconcile before entry"]
    n1{"Fresh prices and funding?"}
    n2["Compare absolute funding to venue p95"]
    n3{"Two independent venues agree?"}
    n4{"Fresh and stable enough to enter?"}
    n5["Size whole lots from loss at stop"]
    n6{"Both exits and funded depth available?"}
    n7{"Which way is funding?"}
    n8["Submit a bracketed limit buy"]
    n9["Submit a bracketed limit sell"]
    n10["Verify protection and manage exits"]
    n11["Record orders, fills and remaining exposure"]
    n12["Record the failed check"]
    n0 --> n1
    n1 -->|yes| n2
    n1 -->|fail closed| n12
    n2 --> n3
    n3 -->|yes| n4
    n3 -->|fewer than two| n12
    n4 -->|yes| n5
    n4 -->|stale| n12
    n5 --> n6
    n6 -->|yes| n7
    n6 -->|rejected| n12
    n7 -->|negative| n8
    n7 -->|positive| n9
    n8 --> n10
    n9 --> n10
    n10 --> n11
    n11 -->|next scan| n0
```
