# PowerAPI Pricing

| Field | Value |
|-------|-------|
| **Status** | In Progress — Brainstorming |
| **Owner** | @chiragIGG |
| **Started** | 2026-03-12 |

---

## Overview

Designing the pricing plan logic for PowerAPI — specifically how credits behave when users upgrade or downgrade their subscription.

## Credit System

PowerAPI has two credit types:

1. **Subscription Credits** — Included with the plan, recharged monthly (even on annual plans). No carry-forward between months.
2. **Add-on Credits** — Purchased separately by the user. Only consumed after subscription credits are exhausted. Expire 1 year from purchase.

## Key Design Principle

> **Proration is usage-based, not time-based.**
> We prorate based on credits consumed vs credits allocated, not days elapsed in the billing cycle.

## Documents

| Document | Description |
|----------|-------------|
| [Upgrade/Downgrade Matrix](./upgrade-downgrade-matrix.md) | Full matrix of what happens to both credit types across all upgrade, downgrade, and special scenarios |

## Related Decisions

- [ADR-001: Usage-Based Proration](../../decisions/001-usage-based-proration.md)
