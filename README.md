# 食度 SHIDU

**家庭膳食与买菜预算助手** · Household meal planning and grocery budgeting

食度根据家庭人数、饮食需求和预算安排餐食，合并多餐所需的食材，再按附近门店的包装规格、售价和配送费比较购物清单，列出预计剩余的食材。

SHIDU is a proposed mobile app for households deciding what to cook and how much to buy. It would turn a meal plan into a shopping list, compare nearby stores and show how much food would be left after cooking.

**Stage** · Product design and research for the 17th 三创赛 at Beijing Institute of Technology. The app and live store connections are still to be built.

## Which basket fits a ¥17 budget?

Two dinners need 600 g of tomatoes and six eggs in total. The household already has the other ingredients. These prices are fictional.

| Store | Tomatoes | Six eggs | Delivery | Checkout | Tomatoes left |
| --- | ---: | ---: | ---: | ---: | ---: |
| A | 2 × 500 g at ¥5 | ¥6 | ¥2 | **¥18** | 400 g |
| B | 2 × 300 g at ¥3.50 | ¥6 | ¥4 | **¥17** | 0 g |

Store A sells cheaper tomatoes by weight. Store B fits the budget because its packs match the two dinners exactly. [See the calculation](business/unit-economics.md).

## How a household would use SHIDU

1. Set a budget, choose meals or a planning period, and enter the number of adults and children, food preferences, allergies and intolerances.
2. Review suggested meals and adjust portions. Combine ingredients across meals and subtract what is already at home.
3. Compare complete baskets from nearby stores. Check pack counts, fees, remaining budget and expected leftovers before choosing a shopping list.

## Project guide

| Area | Documents |
| --- | --- |
| Product | [Scope](docs/product.md) · [Mobile flow](design/README.md) · [Implementation plan](src/README.md) · [Test cases](tests/README.md) |
| Research | [Study plan](research/README.md) · [Interviews](research/interview-guide.md) · [Evidence register](research/evidence-register.md) |
| Business | [Customer and revenue hypotheses](business/README.md) · [Basket costs](business/unit-economics.md) |
| Competition | [Requirements](docs/competition.md) · [Demo](presentation/README.md) · [Submission](submission/README.md) |
| Team | [Roadmap](management/roadmap.md) · [Decisions](management/decisions.md) · [Risks](management/risks.md) · [Governance](GOVERNANCE.md) · [Contributing](CONTRIBUTING.md) |

Keep personal records, household profiles, signed agreements and credentials private. See [Security](SECURITY.md) and [Copyright](COPYRIGHT.md).
