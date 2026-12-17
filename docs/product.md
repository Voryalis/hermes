# 食度 SHIDU · Product brief

A household buying groceries online needs enough food for each meal, within a spending limit. Buying whole packs can leave unused ingredients even when the recipe quantities are right. The proposed prototype compares the cost and remaining quantities for the same meals across nearby stores.

## Proposed first version

| Step | Household choice | Planner response |
| --- | --- | --- |
| Set the plan | Budget in yuan, meals, adults and children, adjustable portions | Show the number of servings for review. Avoid fixed assumptions about portions by age. |
| Set food requirements | Allergies, intolerances, other exclusions and preferences | Exclude conflicts. Use preferences to rank the remaining meals. |
| Review meals | Swap a dish or change a serving | Recalculate all ingredient totals, including ingredients shared by several meals. |
| Check supplies | Enter usable amounts already at home | Deduct each quantity once from the combined requirement. |
| Compare stores | Choose nearby stores or a preferred store | Show whole packs, fees, availability, price date, total and expected surplus for each store. |
| Choose a basket | Review cost, quantities and remaining budget | Return a store-specific shopping list with any unresolved items clearly marked. |

## Rules for recommendations

- Compare one store at a time for the first prototype. A basket must cover every required ingredient and meet the store’s order minimum.
- Reject products that conflict with an exclusion. When relevant ingredient or allergen information is missing, flag the item for verification and keep it out of automatic recommendations. Never promise allergen safety.
- Rank complete, eligible baskets within budget by checkout total. Show leftover amounts by ingredient alongside cost. Let the household choose between price and spare food.
- When every complete basket exceeds the budget, show the smallest shortfall and offer meal changes. Do not silently drop an ingredient, shrink portions or relax exclusions.
- Distinguish an unavailable item from an unknown price. An incomplete basket cannot win a comparison. If no complete comparison is possible, show what is missing.

## Store data

Start with clearly labeled sample offers or prices entered by the user. Explore Meituan and 小象超市 as potential sources for local offers. Access, coverage, permitted uses and update frequency remain unverified. Keep the prototype usable without either service.

The first version ends with a shopping list. Checkout, delivery, multi-store orders and medical advice are outside this scope.

[Basket calculations](../business/unit-economics.md) · [Acceptance cases](../tests/README.md) · [Research questions](../research/README.md)
