# Directional Signals: pseudocode

The decision loop from [`STRATEGY.md`](../STRATEGY.md), written so it can be traced line by line. It describes the logic. It is not an executable program.

```
every scan:
    ranked = perpetuals sorted by absolute funding rate, highest first

    for market in ranked:
        if market is a prediction, equity, index, or leveraged-token contract: continue
        if already_holding(same underlying): continue

        confirming = []
        for venue in venues_listing(market.underlying):
            r = read(venue, market)                      # funding, p95, hours at extreme, flips
            if r.price_age > 15 minutes or r.funding_age > 2 hours: continue
            if r.funding_rate is missing: continue
            if abs(r.funding_rate) >= r.p95_abs_funding:
                confirming.append(r)

        same_sign = largest group in confirming sharing one funding sign
        if count(same_sign) < 2: continue                # one venue is noise

        tradable = [r in same_sign
                    if r.venue in owner_connected_trading_venues
                    and r.hours_at_extreme <= 24
                    and r.flips_24h < 6
                    and supports_stop_and_target(r.venue)]
        if tradable is empty: continue

        pick = best of tradable by abs funding, then freshness, then stability, then liquidity
        side = BUY if pick.funding_rate < 0 else SELL

        confidence = 0.9 if all same_sign are well above p95 else 0.6
        if mark_disagrees_with_index(pick): confidence -= penalty
        if confidence < 0.5: continue

        open(pick.venue, market, side,
             size        = owner_limit(),
             stop_loss   = owner_stop(),
             take_profit = owner_target())
        return

    report("nothing qualified", count(ranked), reasons)

for each open position:
    r = read(position.venue, position.market)
    if sign(r.funding_rate) != sign at entry      : close("funding flipped")
    if venues_still_extreme_same_sign() < 2       : close("confirmation lost")
```
