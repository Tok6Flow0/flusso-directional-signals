<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Directional Signals. Trade one perpetual, one side, when funding reaches an extreme on two or more exchanges at once.">
</picture>

<p>
  <a href="https://flusso.stream/how-it-works#community"><img alt="Flusso tier: Prompt" src="https://img.shields.io/badge/flusso-prompt-12857a?style=flat-square"></a>
  <a href="https://flusso.stream/community"><img alt="Listed in Flusso Community" src="https://img.shields.io/badge/listed%20in-Flusso%20Community-171310?style=flat-square"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-5b5347?style=flat-square"></a>
</p>

# Directional Signals

A funding payment can be unusual on one venue and routine on another. Compare each rate with its own history. When at least two independent venues agree, take the receiving side on one venue with a stop and a target.

A strong rate helps select the market. The distance to the stop and the cost of exiting determine how many lots fit.

## Trading rules

| Step | Decision |
| --- | --- |
| **Scope** | One crypto perpetual on one confirming venue. Check the same underlying across all account positions and pending orders. |
| **Screen** | Two or more independent venues at or above their own absolute funding p95, with the same sign. Skip conflicting groups. |
| **Quality** | At most 24 hours at the extreme, fewer than six sign changes in 24 hours and confidence at least 0.5. |
| **Direction** | Negative funding buys long. Positive funding sells short. Rank by hourly magnitude, confirmations, freshness, sign stability and depth. |
| **Size** | Limit notional to 10% of unused allocation and planned loss to 0.25%. Use the smaller resulting lot count subject to tighter limits. |
| **Orders** | Submit one limit order with both stop and target attached. Missing levels default to 1.5% adverse and 3% favorable. |
| **Exit** | Check actual fill protection. Close on stop, target, zero or reversed funding, or fewer than two fresh confirmations. Reconcile to flat. |

## Run the procedure

1. Open [Directional Signals in Flusso Community](https://flusso.stream/app/community?repo=Tok6Flow0%2Fflusso-directional-signals) and fork version 2.0.0, or give your agent the full [STRATEGY.md](STRATEGY.md). Existing forks keep their saved versions.
2. Select the account and execution mode. Confirm the strategy allocation, venue permissions, cadence and risk limits. Validate the draft and check the runner supports attached stops, targets and reduce-only closes.
3. On a qualifying run, check the order receipt against actual fills. The procedure uses the active execution route. Loading the document leaves account permissions unchanged.

## TradingView

Paste [indicator.pine](strategy/indicator.pine) into TradingView’s Pine Editor, save it and add it to the chart. In Settings → Inputs, replace every default Close source with the corresponding synchronized external plot. The source must return `na` for stale or missing observations.

Map the two signed funding plots and each venue’s absolute p95 in matching units. With −0.090 and −0.075 against thresholds of 0.060, the ratios are −1.50 and −1.25. Expect a long indication. Flip both signs for a short. The agent applies the confidence, position and protection checks separately.

Enable **All external plots are mapped** last. Select the study’s alert condition and use Once Per Bar Close. Recreate alerts after input changes. This Pine v6 indicator calculates a screen from supplied plots. It has no exchange connection and cannot verify orders or settlements. See [TradingView’s source inputs](https://www.tradingview.com/pine-script-docs/concepts/inputs/).

## Files

| File | Purpose |
| --- | --- |
| [STRATEGY.md](STRATEGY.md) | Full order, recovery and exit procedure |
| [Rules](strategy/rules.md) | Entry and management checks |
| [Calculations](strategy/arithmetic.md) | Sizing formulas and worked examples |
| [Pseudocode](strategy/pseudocode.md) | Decision loop |
| [Flow chart](strategy/flow.md) and [flow.json](flow.json) | Human and machine-readable flows |
| [indicator.pine](strategy/indicator.pine) | Pine v6 study with setup and alert notes |
| [flusso.json](flusso.json) | Community manifest and file paths |

## Risks and evidence

Extreme funding can persist as price moves against the trade. A stop can fill beyond its trigger. Check protection after each partial fill.

This is a **Prompt** listing. The [evidence directory](evidence/) has no verified trading record. All examples are illustrative. Trading can lose capital.

[MIT license](LICENSE)
