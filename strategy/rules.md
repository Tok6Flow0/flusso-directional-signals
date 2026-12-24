# Directional Signals rules

Before sizing, use the [research guide](research.md). Check for halts and releases. Verify the stop reference, liquidation distance and fresh exit depth before calculating the lot count.

| Step | Decision |
| --- | --- |
| **Scope** | One crypto perpetual on one confirming venue. Check the same underlying across all account positions and pending orders. |
| **Screen** | Two or more independent venues at or above their own absolute funding p95, with the same sign. Skip conflicting groups. |
| **Quality** | At most 24 hours at the extreme, fewer than six sign changes in 24 hours and confidence at least 0.5. |
| **Direction** | Negative funding buys long. Positive funding sells short. Rank by hourly magnitude, confirmations, freshness, sign stability and depth. |
| **Auto** | Keep 10% of spendable funds free on each selected venue. Sum the remaining amounts and apply any smaller unused allocation to get A. |
| **Size** | Limit notional to 10% of A and planned loss to 0.25%. Use the smaller resulting lot count subject to tighter limits. |
| **Orders** | Submit one limit order with both stop and target attached. Missing levels default to 1.5% adverse and 3% favorable. |
| **Exit** | Check actual fill protection. Close on stop, target, zero or reversed funding, or fewer than two fresh confirmations. Reconcile to flat. |

One confirming venue must be funded and support both attached exits. The other confirmation can come from a separate market feed. Only the selected trading venue contributes to size. A second confirmation adds no collateral.

Use the [full procedure](../STRATEGY.md) for data age, sizing, retries and reconciliation. The [worked example](arithmetic.md) uses hypothetical inputs.
