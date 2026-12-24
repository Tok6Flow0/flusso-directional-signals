# Directional Signals order flow

The [research check](research.md) runs on shortlisted markets. Use available news to find changes, resolve material conflicts against primary evidence and price the order from fresh books. An empty feed leaves coverage unknown.

The [machine-readable flow](../flow.json) includes the market feeds and account inputs. Only the selected trading venue contributes to size. A second confirmation adds no collateral.

Auto keeps 10% free on each selected venue and applies the account’s tighter caps. Follow one direction and one exchange branch per entry.

```mermaid
flowchart TD
    n0["Reconcile before entry"]
    n1{"Fresh prices and funding?"}
    n2["Compare absolute funding to venue p95"]
    n3{"Two independent venues agree?"}
    n4{"Fresh and stable enough to enter?"}
    n5["Size lots from funded risk at stop"]
    n6{"Both exits and funded depth available?"}
    n7{"Which way is funding?"}
    n8["Prepare bracketed buy"]
    n9["Prepare bracketed sell"]
    n10{"Which confirming venue won?"}
    n11["Bracketed limit on Gate"]
    n12["Bracketed limit on Bybit"]
    n13["Bracketed limit on Crypto.com"]
    n14["Bracketed limit on Kraken"]
    n15["Bracketed limit on KuCoin"]
    n16["Bracketed limit on OKX"]
    n17["Check selected venue receipt"]
    n18["Verify protection and manage exits"]
    n19["Record orders, fills and remaining exposure"]
    n20["Record the failed check"]
    n0 --> n1
    n1 -->|yes| n2
    n1 -->|fail closed| n20
    n2 --> n3
    n3 -->|yes| n4
    n3 -->|fewer than two| n20
    n4 -->|yes| n5
    n4 -->|stale| n20
    n5 --> n6
    n6 -->|yes| n7
    n6 -->|rejected| n20
    n7 -->|negative| n8
    n7 -->|positive| n9
    n18 --> n19
    n19 -->|next scan| n0
    n8 --> n10
    n9 --> n10
    n10 -->|gate| n11
    n11 --> n17
    n10 -->|bybit| n12
    n12 --> n17
    n10 -->|cryptocom| n13
    n13 --> n17
    n10 -->|kraken| n14
    n14 --> n17
    n10 -->|kucoin| n15
    n15 --> n17
    n10 -->|okx| n16
    n16 --> n17
    n17 --> n18
```

See the [order procedure](../STRATEGY.md) for hold receipts, cancellation and recovery.
