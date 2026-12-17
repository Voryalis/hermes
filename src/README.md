# SHIDU implementation plan

The prototype and technology stack are pending. Start with synthetic data so the [shopping flow](../design/README.md) can be tested without a store account.

| Input | Proposed fields |
| --- | --- |
| Household | Budget in fen, adults, children, serving adjustments, preferences, exclusions |
| Plan | Meals, ingredient identifiers, required quantities, units, usable pantry stock |
| Store | Store identifier, service area, minimum order, delivery fee, other mandatory fees |
| Offer | Ingredient, pack quantity and unit, price in fen, available packs, ingredient information, source and observation time |

Keep meal selection, quantity aggregation and basket comparison independent of the interface. Return pack counts, checkout breakdown, unfilled quantities, exclusions, budget balance and expected surplus. Keep sample data separate from any future authorized provider connection.

[Calculation rules](../business/unit-economics.md) · [Acceptance cases](../tests/README.md)
