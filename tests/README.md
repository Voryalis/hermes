# SHIDU acceptance cases

These are specifications for a future prototype. Use the [fictional two-dinner example](../business/unit-economics.md) as the baseline. Reset the data before each case.

| Change | Expected result |
| --- | --- |
| None | A costs ¥18 with 400 g of tomatoes left. B costs ¥17 with none left. Only B fits. |
| Calculate both dinners together | Store B needs two 300 g packs, even though the first dinner alone uses 350 g. |
| Add 100 g of tomatoes at home | A needs one 500 g pack. The checkout total is ¥13, with ¥4 remaining. |
| All ingredients are at home | No order, no fees and ¥17 remaining. |
| Reduce budget to ¥16 | No basket fits. The lowest complete total is ¥17, short by ¥1. |
| Increase B’s delivery fee to ¥6 | B costs ¥19. A is cheaper at ¥18. Both are over budget. |
| B has only one tomato pack | B is short 300 g. Show the shortage and exclude that basket. |
| B requires ¥15 of goods before delivery | B’s ¥13 merchandise subtotal misses the minimum by ¥2. |
| B’s delivery fee is unknown | Display an incomplete total and omit B from ranked results. |
| Eggs are excluded | Reject both original meals. Require a compatible replacement before ranking. |
| Relevant allergen information is missing | Flag for verification and withhold the affected item from recommendations. |
| Enter a negative budget, zero pack size or incompatible units | Show the invalid field and stop that calculation. |

For each run, record the version, environment, date, expected and actual output, and any failures. Use synthetic profiles only.
