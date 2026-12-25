# Safety Stock and Reorder Point

Study notes by Braden Zilem · [All notes](README.md)

Safety stock is inventory held to cover uncertainty. Demand is not perfectly predictable, and supply does not always arrive exactly when expected. Without a buffer, ordinary variation turns into stockouts.

Safety stock is not the same as cycle stock. Cycle stock is the inventory that covers demand between replenishments. Safety stock is the extra amount held because the future will not match the plan exactly.

## What drives the buffer

A larger buffer is usually needed when:

- Demand is more variable
- Supply lead time is longer
- Lead time itself is less reliable
- The target service level is higher

A higher service level means fewer stockouts, and it usually means more safety stock. That tradeoff is a planning choice. It should be explicit, not hidden inside a padded forecast.

## Reorder point

In a reorder-point system, a replenishment is triggered when inventory on hand plus inventory on order falls to the reorder point.

A common study formula is:

**Reorder point = demand during lead time + safety stock**

**Demand during lead time = average demand per period × lead time**, when both are stated in the same time unit.

Example, using round study numbers only: if average demand is 20 units a week, lead time is 3 weeks, and safety stock is 25 units, demand during lead time is 60 units and the reorder point is 85 units.

The order quantity is a separate decision. The reorder point answers *when* to order. The order quantity answers *how much* to order.

## Independent demand and dependent demand

Reorder points fit **independent demand**: demand that comes from customers and has to be forecast.

**Dependent demand** is demand for components that depends on the schedule for a parent item. That demand is calculated from the bill of materials and the master schedule, which is the MRP side of planning, rather than forecast on its own.

## ABC and review effort

Not every item deserves the same attention. ABC classification groups items by annual usage value, usually annual demand times unit cost:

- **A items** are a small share of items and a large share of value. They get closer review.
- **B items** sit in the middle.
- **C items** are many items and a small share of value. Simpler rules are often enough.

A low-value item can still be critical if a shortage stops a higher-value product from shipping. Classification is a way to focus time, not a reason to ignore an item that the plan depends on.

## A study reminder

1. Is this item's demand independent, or dependent on a parent schedule?
2. What uncertainty is the safety stock meant to cover: demand, lead time, or both?
3. Does the reorder point use a lead time that matches how the supplier actually delivers?

[Demand forecasting](forecasting.md) · [S&OP cadence](sop-cadence.md) · [Credly badge](https://www.credly.com/badges/049ad25e-081f-4fbe-9ac3-1cbe6d316b30)
