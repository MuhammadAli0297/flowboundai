---
title: "Moving Average vs Exponential Smoothing"
description: "Moving average and exponential smoothing are the two simplest demand forecasting methods. See both on one worked example and when each one fits."
excerpt: "Two simple forecasts compared on the same eight weeks of demand."
publishDate: 2026-11-27
author: "Muhammad Hassan"
authorTitle: "CEO"
category: "Autonomous Decisions"
tags: ["demand forecasting", "moving average", "exponential smoothing", "forecast accuracy", "inventory planning"]
---

A moving average forecasts next period's demand as the plain average of the last few periods. Exponential smoothing
does a similar job but gives more weight to recent periods and less to older ones, controlled by one number called
alpha. They are the two simplest forecasting methods that actually work, and for many small businesses one of them
is enough. This article runs both on the same demand data so you can see where each one helps and where it falls short.

## The two methods

**Moving average (MA).** Pick a window, such as the last three weeks, and average it. When a new week arrives, the
oldest drops out. A longer window smooths out noise but reacts slowly. A shorter window reacts quickly but jumps
around.

Forecast for next week = average of the last N weeks

**Exponential smoothing (ES).** The forecast is last period's forecast adjusted toward the latest actual:

New forecast = old forecast + alpha x (latest actual - old forecast)

Alpha runs from 0 to 1. A low alpha, such as 0.2, trusts the history and moves slowly. A high alpha, such as 0.6,
trusts the latest result and moves fast. Unlike a moving average, it only needs the previous forecast and the latest
actual, so there is no window to maintain.

## A worked example

Weekly demand for one item over eight weeks (illustrative numbers): 100, 104, 98, 110, 120, 131, 128, 140. Demand is
rising. Here are forecasts for weeks 4 through 8, each made using only the weeks before it. For exponential smoothing,
the first forecast is set to the first actual (100).

| Week | Actual | 3-week MA | ES, alpha 0.3 | ES, alpha 0.6 |
|---|---|---|---|---|
| 4 | 110 | 100.7 | 100.2 | 99.8 |
| 5 | 120 | 104.0 | 103.2 | 105.9 |
| 6 | 131 | 109.3 | 108.2 | 114.4 |
| 7 | 128 | 120.3 | 115.1 | 124.3 |
| 8 | 140 | 126.3 | 118.9 | 126.5 |

Average absolute error across those five weeks:

- 3-week moving average: **13.7 units**
- Exponential smoothing, alpha 0.3: **16.7 units**
- Exponential smoothing, alpha 0.6: **11.6 units**

Forecasts for week 9 are about 133.0 (moving average), 125.3 (alpha 0.3), and 134.6 (alpha 0.6), against a latest
actual of 140.

## What the example shows

1. **Every forecast lags a rising trend.** All three are below the actual in every week. Averaging methods look
   backward, so when demand climbs steadily they trail it.
2. **Alpha matters.** In this rising run, the faster setting won. In a flat, noisy stretch, a low alpha would do better
   because it avoids chasing random swings. The best value depends on the item.
3. **There is no universal winner.** Research and textbook comparisons of these two methods find them roughly equal over
   several months, with exponential smoothing slightly ahead for next-month forecasts. A different dataset can flip
   the result.

Eight data points are a demonstration, not a test. Check any method on your own history before trusting it.

## Choosing between them

| If your item is... | Lean toward |
|---|---|
| Steady with random noise | Moving average, or ES with a low alpha |
| Changing level over time | ES with a higher alpha |
| Easy to explain to the team | Moving average |
| Many items with little time per item | ES, since it needs less data per item |

Neither method handles **seasonality** or a steady **trend** on its own. If demand follows a repeating pattern, such as
a holiday spike, or grows month after month, you need methods built for that, or an adjustment on top. A fair rule:
if you can predict a pattern by looking at last year's calendar, a plain average will keep missing it.

## Test both on your own data in a spreadsheet

You can repeat this exercise for any item in about twenty minutes.

1. **Put 20 or more weeks of actual demand in a column.** More is better, and weekly is usually a good unit.
2. **Add a moving average column.** Average the previous three weeks, shifting down one row at a time.
3. **Add an exponential smoothing column.** Start with the first actual, then apply the formula
   (old forecast plus alpha times the gap) down the column. Put alpha in its own cell so you can change it.
4. **Add error columns.** For each method, take the absolute difference between forecast and actual.
5. **Average the errors.** The method with the lower average error on your history is the better one for that item.
6. **Try several alphas.** Change the alpha cell between 0.1 and 0.7 and watch the average error. It will usually
   have a clear low point.
7. **Hold some data back.** Pick your settings on the first two thirds of the history and check them on the last
   third. A setting that only works on the data used to choose it is not a real finding.

Do this for a handful of your biggest items, not every SKU. You will likely see that stable items prefer a low alpha
or a longer window, and fast-changing ones prefer the opposite.

## How to use a forecast once you have one

A forecast is only useful if it feeds a decision.

1. **Set the reorder point from it.** Expected demand during lead time is the core of the
   [reorder point math](/blog/reorder-point-math/).
2. **Size the buffer from the errors.** The miss in your forecast, like the 11.6 or 13.7 units above, is exactly what
   [safety stock](/blog/safety-stock-how-much-buffer-you-need/) exists to cover. A less accurate forecast needs a
   bigger buffer.
3. **Watch for slow movers.** A forecast that keeps falling flags an item heading toward
   [dead stock](/blog/dead-stock-vs-slow-moving-stock/).
4. **Count the cost of missing.** Under-forecasting leads to the stockouts described in
   [the real cost of a stockout](/blog/real-cost-of-a-stockout/). Over-forecasting ties up cash.
5. **Track accuracy over time.** Measure your forecast error regularly, one of several
   [supply chain KPIs worth tracking](/blog/supply-chain-kpis-to-track/).

If you have no data team, the practical way to start is [forecasting demand without a data team](/blog/forecast-demand-without-a-data-team/),
which uses a spreadsheet and these same methods.

## Where Flowbound fits

You do not need to run these calculations yourself. [Demand Forecasting](/demand-forecasting/) looks at your sales
history, seasonality, and supplier lead times and tells you what you will need to reorder and when, so you are not
caught flat-footed on a bestseller or sitting on dead stock. When the forecast calls for a purchase, [Reorder](/reorder/)
can place it once you trust the call, inside the guardrails you set, and tell you afterward what it did and why.
Flowbound does not publish which statistical method it uses, so the comparison above is for understanding forecasts,
not a description of the product.

## FAQ

**What is the difference between a moving average and exponential smoothing?**
A moving average gives equal weight to the last few periods and ignores everything older. Exponential smoothing gives
every past period some weight, with recent periods weighted more, controlled by a value called alpha.

**What alpha should I use?**
Common starting values range from about 0.1 to 0.5. Lower values smooth noise and react slowly, higher values react
fast. Test a few on your own history and pick the one with the lowest error for that item.

**Which method is more accurate?**
Neither wins every time. Studies comparing them find them close, with exponential smoothing often slightly better
for short-range forecasts. Test on your own data, and see [how to forecast without a data team](/blog/forecast-demand-without-a-data-team/).

**Can these methods handle seasonal demand?**
Not by themselves. Both lag seasonal swings and steady trends. Seasonal items need a method or adjustment that
accounts for the pattern, which [Demand Forecasting](/demand-forecasting/) is designed to factor in.

**How long a window should a moving average use?**
Shorter windows react faster and are noisier, and longer windows are smoother and slower. Three to six periods is a
common starting range for weekly data, but test a few on your own history, then feed the result into your
[reorder point](/blog/reorder-point-math/).
