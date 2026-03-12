# PowerAPI - Upgrade/Downgrade Credit Matrix

> **Proration model: Usage-based** (not time-based)
> Proration is calculated on credits consumed vs credits allocated, not days elapsed.

---

## Credit Types

| Type | Source | Consumption Priority | Expiry | Carry-Forward |
|------|--------|---------------------|--------|---------------|
| **Subscription Credit** | Included with plan (recharged monthly) | Used first | End of current month | None (monthly reset, even on annual plans) |
| **Add-on Credit** | Purchased separately | Used only when sub credits = 0 | 1 year from purchase | Yes (persists across months until expiry) |

---

## Proration Formula (Usage-Based)

```
Usage Ratio = Credits Used / Credits Allocated (on old plan)
Unused Ratio = 1 - Usage Ratio
Proration Credit = Unused Ratio x Old Plan Price
Amount Due = New Plan Price - Proration Credit
```

**Example:** Plan A gives 1000 credits/month at $100. User consumed 300 credits, then upgrades to Plan B ($200).
- Usage Ratio = 300 / 1000 = 0.30
- Unused Ratio = 0.70
- Proration Credit = 0.70 x $100 = $70
- Amount Due = $200 - $70 = $130

---

## Upgrade Scenarios

### 1. Upgrade (Same Billing Cycle — Monthly to Higher Monthly)

| Aspect | What Happens |
|--------|-------------|
| **When applied** | Immediate |
| **Sub credits (unused)** | Forfeited. New plan's full credit allocation issued immediately. |
| **Sub credits (used)** | Counted toward usage-based proration calculation. |
| **Add-on credits** | Untouched. Remain in balance, same expiry. |
| **Billing** | Charged: `New Plan Price - (Unused Ratio x Old Plan Price)` |
| **Billing cycle** | Resets to upgrade date |

### 2. Upgrade (Monthly to Annual)

| Aspect | What Happens |
|--------|-------------|
| **When applied** | Immediate |
| **Sub credits (unused)** | Forfeited. New annual plan's monthly credit allocation starts immediately. |
| **Sub credits (used)** | Counted toward usage-based proration for the current month only. |
| **Add-on credits** | Untouched. Remain in balance, same expiry. |
| **Billing** | Annual charge minus proration credit from current month's unused sub credits. |
| **Billing cycle** | Resets. Monthly credit recharge starts from upgrade date (no carry-forward per annual rules). |

### 3. Upgrade with Existing Add-on Credits

| Aspect | What Happens |
|--------|-------------|
| **When applied** | Immediate |
| **Sub credits** | Same as Scenario 1 or 2 above. |
| **Add-on credits** | **No change.** Add-ons are independent of plan tier. They remain in balance and continue to be consumed only after sub credits hit 0 on the new plan. |
| **Billing** | Proration calculated on sub credits only. Add-on balance is not factored into proration. |

### 4. Upgrade Mid-Trial

| Aspect | What Happens |
|--------|-------------|
| **When applied** | Immediate |
| **Sub credits (trial)** | Forfeited (trial = $0, no proration value). |
| **Add-on credits** | N/A (unlikely during trial, but if purchased — untouched). |
| **Billing** | Full charge for new plan. No proration credit (trial has $0 value). |
| **Billing cycle** | Starts fresh from upgrade date. |

---

## Downgrade Scenarios

### 5. Downgrade — Scheduled (End of Period) *(Recommended)*

| Aspect | What Happens |
|--------|-------------|
| **When applied** | End of current billing period |
| **Sub credits** | User keeps current plan's allocation until period ends. At renewal, new (lower) allocation issued. |
| **Add-on credits** | Untouched. Persist with original expiry. |
| **Billing** | No credit/refund. Next invoice at lower rate. |
| **Note** | User may over-consume relative to new plan during remaining period — this is acceptable since they paid for the higher tier. |

### 6. Downgrade — Immediate

| Aspect | What Happens |
|--------|-------------|
| **When applied** | Immediate |
| **Sub credits (unused)** | Forfeited. New (lower) plan's allocation issued. |
| **Sub credits (used)** | Counted toward usage-based proration. |
| **Add-on credits** | Untouched. |
| **Billing** | Credit issued: `Unused Ratio x Old Plan Price`. Applied to next invoice (not refunded). |
| **Edge case** | If user consumed MORE credits than the new plan would allocate — no penalty, but no proration credit either (usage ratio >= new plan's equivalent, credit = $0). |

### 7. Downgrade (Annual to Monthly)

| Aspect | What Happens |
|--------|-------------|
| **When applied** | End of annual term *(recommended)* |
| **Sub credits** | Continue receiving monthly recharge until annual term ends. At expiry, monthly plan's allocation kicks in. |
| **Add-on credits** | Untouched. |
| **Billing** | No refund for remaining annual term (standard). Monthly billing begins after annual expiry. |
| **If immediate** | Usage-based proration on the annual price is complex — calculate based on months remaining x monthly credit allocation vs total consumed. Manual review recommended. |

### 8. Downgrade with Existing Add-on Credits

| Aspect | What Happens |
|--------|-------------|
| **When applied** | Per downgrade strategy (Scenario 5 or 6) |
| **Sub credits** | Per downgrade strategy above. |
| **Add-on credits** | **Roll forward.** Add-ons are plan-independent. They keep their original expiry and continue to serve as overflow when sub credits = 0 on the lower plan. |
| **Note** | On a lower plan, sub credits deplete faster relative to usage, meaning add-on credits may be consumed sooner. User should be made aware. |

---

## Special Scenarios

### 9. Cancellation

| Aspect | What Happens |
|--------|-------------|
| **Sub credits** | Access continues until period end. Remaining sub credits forfeited at period end. |
| **Add-on credits** | **Policy decision needed:** (a) Forfeit at cancellation, (b) Allow use until period end, or (c) Refund unused add-on balance. |
| **Billing** | No future charges. |

### 10. Upgrade Then Downgrade (Same Period)

| Aspect | What Happens |
|--------|-------------|
| **Upgrade** | Immediate — proration charged, new credits issued. |
| **Downgrade** | Scheduled for end of period. User keeps upgraded allocation until then. |
| **Sub credits** | Current upgraded allocation stands until period end. |
| **Add-on credits** | Untouched throughout. |
| **Billing** | Net charge = upgrade proration. Next period at downgraded rate. |

### 11. Downgrade Then Upgrade (Same Period)

| Aspect | What Happens |
|--------|-------------|
| **Scheduled downgrade** | Cancelled. |
| **Upgrade** | Applied immediately with proration from current plan. |
| **Sub credits** | New (upgraded) allocation issued. |
| **Add-on credits** | Untouched. |
| **Billing** | Standard upgrade proration. |

### 12. Seat/Quantity Change

| Aspect | Increase | Decrease |
|--------|----------|----------|
| **When applied** | Immediate | Immediate or scheduled |
| **Sub credits** | Additional credits proportional to seats added | Credits reduced proportionally (or at renewal) |
| **Add-on credits** | Untouched | Untouched |
| **Billing** | Prorated charge for added seats | Credit for removed seats on next invoice |

---

## Add-on Credit Edge Cases

| Scenario | Behavior |
|----------|----------|
| Add-on purchased, then plan upgraded | Add-on balance unchanged. Still consumed after sub credits. |
| Add-on purchased, then plan downgraded | Add-on balance unchanged. May deplete faster on lower plan. |
| Add-on expires mid-billing cycle | Balance drops to 0. If sub credits also 0, usage stops or overage kicks in. |
| Multiple add-on purchases | Balances stack. Each batch retains its own 1-year expiry. FIFO consumption (oldest first). |
| Plan cancelled with remaining add-ons | Per cancellation policy (Scenario 9). |

---

## Summary: Credit Behavior Quick Reference

| Event | Sub Credits | Add-on Credits | Billing |
|-------|------------|----------------|---------|
| **Upgrade (immediate)** | Forfeit unused, new allocation issued | No change | Usage-based proration |
| **Downgrade (scheduled)** | Keep until period end, then lower allocation | No change | Next invoice at lower rate |
| **Downgrade (immediate)** | Forfeit unused, lower allocation issued | No change | Credit on next invoice |
| **Cancel** | Forfeit at period end | Policy-dependent | No future charges |
| **Monthly recharge (annual plan)** | Reset to plan amount, no carry-forward | N/A | N/A |
| **Add-on purchase** | N/A | Added to balance, 1-year expiry | One-time charge |
