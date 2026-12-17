# Basket costs and household value

## From meals to packs

Combine quantities across all planned meals before rounding. Use matching units for each ingredient and integer fen for prices. Compare the same meals and portions at each store.

For a single available pack size per ingredient, use these calculations.

| Quantity | Calculation |
| --- | --- |
| Needed | `max(0, planned quantity − usable stock at home)` |
| Packs | `ceil(needed / pack size)` |
| Surplus from purchases | `packs × pack size − needed` |
| Item subtotal | `packs × price per pack` |
| Checkout | `sum(item subtotals) + delivery + other mandatory fees − verified discounts` |
| Budget remaining | `budget − checkout` |

A pack size must be positive. If no purchase is needed, charge no order fees. Check stock, order minimums and discount eligibility before ranking. If a required cost is unknown, mark the total incomplete. For multiple pack sizes, compare eligible whole-pack combinations before choosing a basket.

## Worked example with fictional prices

Dinner one uses 350 g of tomatoes and four eggs. Dinner two uses 250 g and two eggs. The household has neither ingredient in stock. All other ingredients are on hand. Both stores offer six eggs for ¥6. Assume no minimum, other fees or discounts.

| Store | Tomato cost for 600 g needed | Checkout | Balance on ¥17 | Surplus |
| --- | --- | ---: | ---: | --- |
| A | 2 × 500 g at ¥5 = ¥10 | ¥10 + ¥6 + ¥2 = ¥18 | −¥1 | 400 g tomatoes |
| B | 2 × 300 g at ¥3.50 = ¥7 | ¥7 + ¥6 + ¥4 = ¥17 | ¥0 | None |

At store B, rounding each dinner separately would buy three tomato packs instead of two. Combining the dinners first avoids spending ¥3.50 on an extra pack.

## Measuring value

For a pilot, compare the cost of the household’s usual basket with the proposed basket for equivalent meals, portions, inventory and delivery conditions. Record time spent planning and shortages separately. Surplus can be used later. Only follow-up observations can establish how much was discarded.

[Business assumptions](README.md) · [Test cases](../tests/README.md)
