# Decision 001: Usage-Based Proration for PowerAPI

| Field | Value |
|-------|-------|
| **Date** | 2026-03-12 |
| **Status** | Accepted |
| **Owner** | @chiragIGG |
| **Related Project** | [PowerAPI Pricing](../../projects/powerapi-pricing/) |

---

## Context

PowerAPI needs a proration model for handling mid-cycle plan upgrades and downgrades. The system has two credit types (subscription credits and add-on credits) with different lifecycles, and we need a fair, predictable way to calculate what users owe when they change plans.

## Options Considered

### Option A: Time-Based Proration
- **Pros:** Industry standard (Stripe default), simple to calculate, well-understood by users
- **Cons:** Doesn't reflect actual value delivered — a user who consumed 90% of credits on day 1 gets the same proration as someone who used 0%

### Option B: Usage-Based Proration (Chosen)
- **Pros:** Fair — proration reflects actual consumption, not calendar time. Discourages gaming (burn credits then downgrade for a big refund). Aligns cost with value delivered.
- **Cons:** Slightly more complex to implement. Less common, may need user education.

### Option C: No Proration
- **Pros:** Simplest to implement
- **Cons:** Unfair to users on upgrades, creates refund support burden on downgrades

## Decision

**Option B: Usage-Based Proration.**

Formula:
```
Usage Ratio = Credits Used / Credits Allocated
Proration Credit = (1 - Usage Ratio) x Old Plan Price
Amount Due = New Plan Price - Proration Credit
```

This applies to subscription credits only. Add-on credits are independent of plan changes and are never factored into proration.

## Consequences

- Billing system must track credit consumption per billing cycle (not just balance)
- Proration calculation must be based on sub credits only, never add-ons
- User-facing documentation must explain usage-based proration clearly
- Stripe integration will use custom proration logic rather than Stripe's default time-based proration
