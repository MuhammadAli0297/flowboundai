---
title: "Inventory Carrying Cost: The Formula, Explained"
description: "Inventory carrying cost is what it costs to hold stock for a year. See the formula, the four components, a worked example, and how to lower it."
excerpt: "What it really costs to hold stock, with a worked example."
publishDate: 2026-12-04
author: "Ryo Shibata"
authorTitle: "CTO"
category: "Inventory Management"
tags: ["carrying cost", "holding cost", "inventory management", "working capital", "small business"]
---

Inventory carrying cost is the total cost of holding stock for a period, usually a year, expressed as a percentage of
the stock's value. It includes the money tied up in the inventory, the space it sits in, the insurance and handling
that come with it, and the losses from items that spoil, get damaged, or go out of date. Most small businesses
underestimate it because only the storage line shows up as a clear invoice. The rest hides inside other accounts.

## The formula

Carrying cost % = (total annual holding cost / average inventory value) x 100

The total holding cost is the sum of four components, each covered below. Use average inventory, not a single
snapshot, so a seasonal peak or trough does not skew the result. Average inventory is commonly the beginning and ending
value added together and divided by two, or the average of twelve month-end values for more accuracy.

## The four components

**1. Capital cost.** The money tied up in stock has a price. If you borrow to buy inventory, it is your interest. If you
pay with cash, it is the return you could have earned on that cash somewhere else. This is often the biggest piece and
the one people leave out.

**2. Storage cost.** Rent or the share of your lease the stock occupies, utilities, racking, and the cost of
climate control if the product needs it.

**3. Service cost.** Insurance on the stock, property taxes tied to it, handling labor, and inventory software or
systems.

**4. Risk cost.** What you lose to shrinkage, damage, spoilage, and obsolescence. These show up as write-downs or
write-offs rather than a monthly bill, so they are easy to miss. The causes are broken down in
[inventory shrinkage](/blog/inventory-shrinkage-causes-and-tracking/).

## A worked example

A small wholesaler carries about $200,000 of inventory at cost on average. The numbers below are illustrative.

| Component | Annual cost |
|---|---|
| Capital cost (8 percent) | $16,000 |
| Storage | $9,000 |
| Service (insurance, taxes, systems) | $4,000 |
| Risk (shrink, damage, obsolescence) | $11,000 |
| **Total holding cost** | **$40,000** |

Carrying cost = $40,000 / $200,000 = **20 percent**.

That means every dollar of stock costs about 20 cents a year just to keep. Published guidance generally puts the range
at roughly 15 to 30 percent of inventory value, depending on the business, though these come from general
business sources, so calculate your own rather than borrowing a benchmark.

## What the percentage tells you

The rate turns vague worry about overstock into a price. Consider a slow SKU:

- You hold $12,000 of it, and it has sat for 18 months.
- At 20 percent a year, 18 months of carrying cost is $12,000 x 20 percent x 1.5 = **$3,600**.

That is $3,600 spent holding something that has not earned anything, before counting any discount you will have to
take to move it. This is the problem described in [dead stock versus slow-moving stock](/blog/dead-stock-vs-slow-moving-stock/).

## Where it shows up in decisions

- **How much to order.** Larger, less frequent orders lower ordering costs but raise holding costs. The balance is
  worked out in [economic order quantity](/blog/economic-order-quantity-eoq-explained/), where carrying cost is
  one of the two inputs.
- **How much buffer to keep.** Every unit of [safety stock](/blog/safety-stock-how-much-buffer-you-need/) carries
  this cost, so the right buffer is a trade-off against stockouts, not a number to maximize.
- **Which products to keep.** A product with a thin margin and a high carrying cost may not earn its shelf space.
  [Inventory turnover](/blog/inventory-turnover-ratio-explained/) shows how long each item sits.
- **Whether to buy in bulk.** A volume discount only wins if the saving beats the carrying cost of the extra stock
  you will hold.

## Calculating yours in a spreadsheet

You can work out your own rate in about an hour.

1. **Get average inventory value.** Pull your month-end inventory values for the year and average them.
2. **Pick a cost of capital.** Use your loan interest rate if you borrow for stock, or a reasonable return you would
   otherwise earn on the cash. State the number you chose so you can revisit it.
3. **Allocate storage.** Take the share of rent and utilities that applies to the space your stock uses.
4. **Add service costs.** Insurance premiums, taxes on inventory where they apply, handling labor, and software.
5. **Add risk costs.** Total your write-offs, shrinkage, damaged goods, and expired stock for the year.
6. **Sum and divide.** Total of steps 2 through 5 divided by the average from step 1.

Repeat it once a year. Rates move with interest rates, rent, and how well you control losses. If your rate is much higher
than the general ranges, look first at the risk component, because that is where many small businesses have the most to
gain.

## A common mistake: carrying too little

It is tempting to treat carrying cost as a reason to cut stock to the bone. That swaps one cost for another. Running
out has its own price in lost sales, rush shipping, and unhappy customers, covered in
[the real cost of a stockout](/blog/real-cost-of-a-stockout/). The goal is to hold what you need and no more, not as
little as possible.

## How to lower your carrying cost

1. **Cut dead and slow stock.** It carries cost and earns nothing.
2. **Improve forecasts.** A better demand estimate means less stock held as a guess. See
   [forecasting demand without a data team](/blog/forecast-demand-without-a-data-team/).
3. **Shorten supplier lead times, or make them reliable.** Less variability means a smaller buffer.
4. **Order more often in smaller amounts where it pays.** Compare the added ordering cost against the carrying cost saved.
5. **Reduce shrink and damage.** Fewer losses lower the risk component directly.
6. **Count accurately.** Phantom stock in your records means you are carrying a cost for items you do not have.
   [Cycle counting](/blog/inventory-cycle-counting-abc-method/) keeps records honest.

## Where Flowbound fits

Flowbound does not calculate your carrying cost rate, which depends on your finances. It works on the decisions that
drive it. [Demand Forecasting](/demand-forecasting/) looks at sales history, seasonality, and supplier lead times to
tell you what you will need to reorder and when, so you are not sitting on dead stock. [Reorder](/reorder/) places
the purchase order when your reorder point is hit, at the quantity and supplier it recommended, so you do not hold a
large cushion just to avoid forgetting to order.

## FAQ

**What is inventory carrying cost?**
Inventory carrying cost is the total annual cost of holding stock, shown as a percentage of the stock's value. It
includes capital cost, storage, service costs such as insurance and handling, and risk costs such as shrinkage and
obsolescence.

**How do I calculate carrying cost?**
Add up your annual holding costs, divide by your average inventory value, and multiply by 100. The components and an
example are above, and the same rate feeds into [economic order quantity](/blog/economic-order-quantity-eoq-explained/).

**What is a typical carrying cost percentage?**
General business sources usually cite a range of about 15 to 30 percent of inventory value per year. Your own rate
depends on your cost of capital, storage, and loss rates, so calculate it from your numbers.

**Is carrying cost the same as holding cost?**
They are used interchangeably. Both refer to the cost of keeping inventory on hand over a period.

**How does carrying cost relate to dead stock?**
Dead stock carries the full holding cost while producing no sales. The longer it sits, the more it costs. See
[dead stock versus slow-moving stock](/blog/dead-stock-vs-slow-moving-stock/), and use
[Demand Forecasting](/demand-forecasting/) to avoid building it up in the first place.
