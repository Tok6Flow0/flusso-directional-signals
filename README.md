<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Directional Signals. Trade one perpetual, one side, when funding reaches an extreme on two or more exchanges at once.">
</picture>

<p>
  <a href="https://flusso.stream/how-it-works#community"><img alt="Flusso tier: Prompt" src="https://img.shields.io/badge/flusso-prompt-12857a?style=flat-square"></a>
  <a href="https://flusso.stream/community"><img alt="Listed in Flusso Community" src="https://img.shields.io/badge/listed%20in-Flusso%20Community-171310?style=flat-square"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-5b5347?style=flat-square"></a>
</p>

This repository is the whole strategy: the prompt an AI follows, the rules behind it, the arithmetic, and the decision flow. Nothing is held back inside Flusso. Read it, run it with any agent, or fork it and change it.

| | |
| --- | --- |
| Tier | **Prompt.** A directive, with no trade record attached. [What the tiers mean](https://flusso.stream/how-it-works#community) |
| Market | Crypto perpetual futures |
| Reads | Gate, Bybit, Crypto.com, Kraken, KuCoin, OKX, Vest, and MEXC |
| Trades | Gate, Bybit, Crypto.com, Kraken, KuCoin, and OKX |
| Decision | Fixed rules. An AI or a script can follow them and reach the same answer. |

## The idea

A funding rate is a price for staying in a crowded trade. When longs crowd a perpetual, they pay shorts to hold it. When shorts crowd it, they pay longs. An unusually large payment says one side is under real pressure.

One exchange printing an extreme rate can be noise: a single large account, a thin book, a listing quirk. Two independent exchanges printing an extreme in the same direction at the same moment is a different statement. The pressure is in the market, not in one venue.

This strategy takes the side that funding pays. It goes long when shorts are paying and short when longs are paying, on one venue, with a stop and a target attached. It closes when the extreme is gone.

## The rules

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

The full directive is in [`STRATEGY.md`](STRATEGY.md). The same rules are written as [pseudocode](strategy/pseudocode.md), as [arithmetic with a worked example](strategy/arithmetic.md), and as a [flow chart](strategy/flow.md).

## Run it

**With any AI agent.** Give your agent the contents of [`STRATEGY.md`](STRATEGY.md) and access to live market data for the venues above. The prompt names every reading it needs and tells the agent to stop when one is missing.

**In Flusso.** Open [Community](https://flusso.stream/community), choose Directional Signals, and fork it into the Strategy Builder. Your copy starts as a draft. It places no orders until you connect a venue and switch it on, and it trades inside the limits you set on your account.

**With your own AI connected to Flusso.** [Connect your agent](https://flusso.stream/mcp/connect) and ask it to run this strategy. It reads the same market data Flusso does and reports every run, including the ones where it does nothing.

## What is in this repository

| File | What it is |
| --- | --- |
| [`STRATEGY.md`](STRATEGY.md) | The prompt. Self-contained, written for an AI agent. |
| [`strategy/rules.md`](strategy/rules.md) | Every rule in one table. |
| [`strategy/pseudocode.md`](strategy/pseudocode.md) | The decision loop, line by line. |
| [`strategy/arithmetic.md`](strategy/arithmetic.md) | The formulas, with a worked example. |
| [`strategy/flow.md`](strategy/flow.md) | The decision as a flow chart. |
| [`flow.json`](flow.json) | The same flow chart as data, drawn by Flusso Community. |
| [`flusso.json`](flusso.json) | The manifest Flusso Community reads to list this repository. |
| [`evidence/`](evidence/) | Trade records. Empty for now. |

## Evidence

This repository is published at the **Prompt** tier. It contains no trade record, and nothing here is a claim about performance.

When a record is published it will appear in [`evidence/`](evidence/) as a CSV with a signed statement from Flusso beside it, so anyone can check that the file has not been edited since it was exported.

## Risks

- **This is a directional bet.** Nothing hedges it. If the crowded side is right, price moves against the position and the stop is the only protection.
- **Extreme funding can stay extreme.** A crowded trade can get more crowded. Funding at the 95th percentile says pressure is high, not that it is about to release.
- **Stops are not guarantees.** In a fast market a stop fills at the next available price, which can be far from the level set.
- **Agreement is not independence.** Two exchanges can share the same market makers and the same liquidations. Two venues is the minimum bar, not proof.
- **The exits are the owner's.** This document says a stop and a target are required. It does not say where. Those levels decide the result as much as the entry does.

This is not investment advice. Trading can lose all of the money you put into it. You decide whether and how to use this strategy, and you are responsible for the orders your agent places.

## Publish your own

Any public repository with the topic `flusso-strategy` and a `flusso.json` at its root is listed in Flusso Community. [Read the publishing guide](https://flusso.stream/how-it-works#community).

## License

[MIT](LICENSE). Use it, change it, and publish what you build.
