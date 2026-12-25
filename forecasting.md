# Demand Forecasting

Study notes by Braden Zilem · [All notes](README.md)

A forecast is an estimate of future demand. It is an input to planning, not a promise that customers will buy exactly that amount. Purchasing, production, and inventory plans all start from some view of what will be needed, so the quality of that view matters even when everyone knows it will miss.

## What a useful forecast does

A forecast gives the rest of the plan a starting point:

- How much to buy, and when to place the order
- How much to make, and how to load capacity
- How much inventory to hold as a buffer

The forecast does not make those decisions by itself. It tells planners what demand to plan around. Inventory policy, lead time, and service goals decide how much protection to add on top.

## Patterns worth separating

When I look at demand history, I try to separate a few patterns before choosing a method:

- **Level.** The typical volume if nothing else is changing.
- **Trend.** Demand that is steadily rising or falling.
- **Seasonality.** A repeating pattern tied to the calendar, such as a busy season each year.
- **Noise.** Random ups and downs that no method will predict exactly.

A method that fits a flat series can do a poor job on a series with a trend or a season. The first question is what the history is doing, not which formula is most familiar.

## Qualitative and quantitative forecasts

- **Quantitative** methods use history: moving averages, exponential smoothing, and similar time-series methods.
- **Qualitative** methods use judgment: sales input, customer plans, or expert opinion. They matter most when history is thin, such as a new product, or when the future is unlikely to look like the past.

In practice the two often meet. A statistical forecast can be the baseline, and a planner reviews it when there is information the history cannot see.

## Forecast error

Forecasts miss. The useful habit is to measure how they miss.

- **Accuracy** asks how far the forecast was from actual demand, in either direction.
- **Bias** asks whether the misses lean one way. A forecast that is usually too high will tend to build extra inventory. A forecast that is usually too low will tend to create shortages.

Two common accuracy measures:

- **MAD**, mean absolute deviation: the average of the absolute errors.
- **MAPE**, mean absolute percentage error: the average absolute error as a percentage of actual demand.

Error is usually larger for a single item than for a product family. Aggregation smooths some of the noise, which is one reason family-level plans and item-level plans are not the same job.

## Horizon

The forecast horizon should match the decision. A near-term forecast supports scheduling and replenishment. A longer horizon supports capacity, supplier commitments, and the sales and operations plan. A forecast that is good enough for next month may be too rough for a capacity decision a year out, and the reverse can also be true.

## A study reminder

When I review forecasting, I ask three questions:

1. What decision will use this forecast?
2. Is the miss random, or is it biased?
3. Is the horizon long enough for the lead time of the decision?

[Safety stock and reorder point](safety-stock.md) · [S&OP cadence](sop-cadence.md) · [Linktree](https://linktr.ee/BradenZilem)
