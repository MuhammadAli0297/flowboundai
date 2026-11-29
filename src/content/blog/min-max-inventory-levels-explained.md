---
title: "Min/Max Inventory Levels, Explained"
description: "How min/max inventory levels work, how to calculate both numbers with a worked example, and where the method breaks down for small wholesalers."
excerpt: "Two numbers per SKU that tell you when to reorder and how much."
publishDate: 2026-11-03
author: "Muhammad Ali"
authorTitle: "CFO"
category: "Inventory Management"
tags: ["min max inventory", "reorder point", "inventory management", "safety stock", "small business"]
---

Min/max inventory is a replenishment method where each item gets two numbers. The minimum is the stock level that
triggers a reorder, and the maximum is the level you order back up to. When on-hand stock falls to the minimum,
you buy enough to get back to the maximum. It is one of the simplest systems that works, which is why small
wholesalers and distributors have used it for decades, often on nothing more than a spreadsheet.

## The two numbers

**Minimum (min).** This is your reorder point plus any safety buffer. The reorder point is the demand you expect
during the supplier's lead time. The buffer covers a demand spike or a late delivery.

Min = (average daily demand x lead time in days) + safety stock

**Maximum (max).** This is the most you want on hand right after a delivery arrives. The common convention is the
minimum plus your standard order quantity.

Max = min + order quantity

Where the order quantity comes from is up to you. Some teams use a supplier's case pack or a price break. Others
calculate it with [economic order quantity](/blog/economic-order-quantity-eoq-explained/), which balances ordering
cost against the cost of holding stock.

## A worked example

Say you sell a case of wholesale hot sauce. The numbers below are illustrative, not benchmarks.

- Average daily demand: 12 cases
- Supplier lead time: 7 days
- Safety stock: 24 cases
- Standard order quantity: 150 cases

Calculate the minimum: (12 x 7) + 24 = 84 + 24 = **108 cases**.

Calculate the maximum: 108 + 150 = **258 cases**.

When stock hits 108, you place an order. If you ordered the moment you hit 108 and demand ran exactly as expected,
you would run down to the 24-case safety buffer as the shipment arrives, then jump to about 174 cases (24 plus
150). The max of 258 matters when you order late or have units still on order, which brings up the next point.

## Order up to max, not a fixed amount

Many teams run min/max as a fixed order quantity, which is really a reorder point system. The true "order up
to" version sizes each order so you land at the maximum:

Order quantity = max - on-hand stock - stock already on order

Counting stock already on order is the step that gets skipped. If you reach the minimum, place an order, and
the next morning someone checks the report again, a system that ignores open purchase orders will tell you to
order a second time. Always include incoming stock in the calculation, or your report will keep double buying
the same item.

## Where min/max works well

- **Steady, predictable demand.** The method assumes tomorrow looks like the last few weeks.
- **Many SKUs and little time.** Once the numbers are set, nobody has to think about an item until it hits its
  minimum.
- **Dependable suppliers.** The calculation leans on lead time, so a supplier who delivers when they say they will
  makes the numbers hold.

## Where it breaks down

- **Seasonal or trending items.** A fixed min is wrong the moment demand shifts. A minimum set in July will
  leave you short in November for a holiday item, and too heavy in January.
- **Lumpy demand.** If one customer places a large order every quarter, the average hides it. A SKU that sells
  100 units in a day and none for a month needs a different approach.
- **Supplier lead time drift.** If a supplier's real lead time creeps from 7 days to 11, your minimum is too
  low, and you will find out when you stock out. See how [supplier lead time slips](/blog/supplier-lead-time-slips/)
  quietly erode a reorder plan.
- **Stale numbers.** Min and max are set once and rarely revisited. A system that was right in spring can be
  wrong by fall without anyone noticing.

The cost of getting this wrong is not abstract. A min that is too low gives you stockouts, and
[the real cost of a stockout](/blog/real-cost-of-a-stockout/) is usually bigger than people estimate. A max that
is too high ties up cash in stock that moves slowly, the pattern behind
[dead stock versus slow-moving stock](/blog/dead-stock-vs-slow-moving-stock/).

## How to set and maintain min/max

1. **Start with your top sellers.** Calculate min and max for the items that make up most of your revenue first.
   Use the [reorder point math](/blog/reorder-point-math/) to double check the lead time piece.
2. **Pick safety stock deliberately.** Use [safety stock](/blog/safety-stock-how-much-buffer-you-need/) based on
   how variable demand and lead time actually are, not a round number you guessed.
3. **Review on a schedule.** Re-check the numbers monthly for fast movers and quarterly for the rest, or any time a
   supplier changes lead time.
4. **Watch turnover.** If [inventory turnover](/blog/inventory-turnover-ratio-explained/) is falling for an item,
   your max is probably too high.
5. **Move to forecast-driven numbers when you outgrow it.** When demand is seasonal or growing, a forecast that
   updates the numbers is better than a fixed pair. A practical way to start is
   [forecasting demand without a data team](/blog/forecast-demand-without-a-data-team/).

## Setting levels by item class, not one rule for everything

Treating every SKU the same wastes effort. Split your items into rough classes and give each a different level of
attention:

- **Fast movers that drive most of your revenue.** Set tight, carefully calculated levels and review monthly.
  A stockout here is expensive, so a larger safety buffer is easy to justify.
- **Middle items.** Use the standard formula and review quarterly.
- **Slow movers.** Keep the max low. These are the items that quietly turn into dead stock, and a small max limits
  how much cash can get stuck. Sorting items this way is the idea behind the
  [ABC method](/blog/inventory-cycle-counting-abc-method/), which is also a good way to decide how often to count
  each class.

## Three practical details that trip people up

1. **Pack sizes.** If the supplier sells in cases of 24, your order quantity should be a multiple of 24. Round up,
   and remember that rounding changes your real max.
2. **Multiple locations.** Each location needs its own min and max, because demand and lead time differ by place.
   Setting one number for the whole company hides a shortage in one warehouse behind a surplus in another. Keeping
   counts accurate across sites is covered in [multi-location inventory sync](/blog/multi-location-inventory-sync/).
3. **Units of measure.** Make sure demand, lead time, and order quantity use the same unit. Mixing cases and each is
   a common cause of a minimum that is off by a factor of 12 or 24.

## A quick sanity check for any pair of numbers

Before you trust a min and max, ask three questions. Does the min cover lead time demand with a buffer? Does the
max fit in the space and cash you have? And does the gap between them, your order quantity, match how the supplier
sells? If the answer to any is no, adjust before the numbers go live.

## Where Flowbound fits

Flowbound does not ask you to maintain a spreadsheet of min and max values. [Reorder](/reorder/) places the
purchase order the moment your reorder point is hit, at the quantity and supplier it already recommended, so
restocking does not wait on someone noticing a report. [Demand Forecasting](/demand-forecasting/) looks at your
sales history, seasonality, and supplier lead times to tell you what you will need to reorder and when. That
covers the cases where a fixed min and max go stale, such as seasonal items and slipping lead times.

## FAQ

**What is min/max inventory?**
Min/max inventory is a replenishment method that sets two levels for each item: a minimum that triggers a reorder
and a maximum you order back up to. When stock falls to the minimum, you buy enough to reach the maximum.

**Is the minimum the same as the reorder point?**
They are closely related. The reorder point is the demand you expect during lead time. The minimum usually adds
safety stock on top of that, so the min is the full trigger level. [Reorder point math](/blog/reorder-point-math/)
walks through the lead time piece.

**How do I calculate the maximum?**
The usual approach is the minimum plus your standard order quantity. You can size the order quantity with
[economic order quantity](/blog/economic-order-quantity-eoq-explained/) or use a supplier's case pack or price
break.

**How often should I update my min and max levels?**
Review fast-moving items monthly and slower ones quarterly, and update any item whose demand pattern or supplier
lead time has changed. A [forecast that accounts for seasonality](/demand-forecasting/) keeps the numbers from
going stale between reviews.

**Does min/max work for every product?**
No. It fits steady demand best. Seasonal, trending, or very lumpy items need a method that reacts to changes in
demand, such as forecast-driven reordering.
