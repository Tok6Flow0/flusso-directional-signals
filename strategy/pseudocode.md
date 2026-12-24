# Directional Signals decision loop

This is a trace of [STRATEGY.md](../STRATEGY.md). Apply the run and venue limits before each submission.

```text
reconcile_prior_orders_fills_and_positions()
handle_recovery_and_exits_first()
policy = read_current_policy_and_effective_allocation()
funds = simulated_balances_if_paper_else_getVenueFunds()
if blocked_mode_or_invalid_policy_or_zero_cap(): return exact_reason()

function budget(venues):
    require fresh_complete_funds_and_permissions(venues)
    local = floor_cents(0.90 * net_spendable_once_per_venue(funds, venues))
    A = sum_distinct(local)
    if allocation_assigned: A = min(A, unused_cap_after_exposure_and_orders())
    return A, local

require current_account_limits_and_authorized_route()
reject_stale_or_incomplete_candidates()

for each underlying with no duplicate and no current strategy position:
    extreme = distinct_venues_with(abs(rate) >= own_p95 > 0)
    group = same_sign_group_with_at_least_two(extreme)
    if conflicting_groups or group is empty: continue
    leads = optional_news_once(underlying, hours=72, limit=5)
    for venue in eligible_confirming_venues(group):
        if unresolved_halt_or_contract_change(venue, leads): continue
        if release_intervened() and not post_release_depth(venue): continue
        if hours_at_extreme > 24 or flips_24h >= 6: continue
        score = 0.9 if count(group at or above 1.25 * own_p95) >= 2 else 0.6
        if abs(mark - index) / index > 0.005: score -= 0.2
        if score < 0.5 or cannot_attach_both_exits: continue
        side = buy if rate < 0 else sell
        stop, target = tick_rounded_owner_levels_or_defaults(side)
        if not stop_precedes_liquidation_at_venue_trigger(stop, venue): continue
        require_fresh_entry_and_exit_depth_after_research(venue)
        A, local = budget([venue])
        B = min(0.10 * A, directional_cap, owner_leg_cap, margin_cap(local), depth_cap, venue_cap)
        R = min(0.0025 * A, remaining_risk)
        lots = floor(min(B / lot_value, R / loss_per_lot_including_costs))
        if valid(lots, stop, target): keep(venue, side, lots, stop, target)

if no candidates: return rejection_reasons()
rank_by_hourly_magnitude_confirmations_freshness_stability_depth_ids()
recheck_and_reserve_best()
if live and missing_hold_receipt(): release_unused_holds_and_stop()
submit_limit_with_stop_and_target()
verify_protection_for_every_fill_or_reduce_only_close()
on_exit_or_confirmed_loss_of_signal:
    reconcile_remaining_position_close_and_cancel_orphan_exits()

record_confirmed_quantities_costs_and_remaining_exposure()
```

Use one idempotency key per request, including one for a whole batch. Apply owner caps when set. Exclude a candidate with invalid funds and continue ranking others. On timeout, reconcile before retrying. Cancel unfilled entry quantities by 30 seconds, sooner if conditions fail, and check late fills before releasing funds.
