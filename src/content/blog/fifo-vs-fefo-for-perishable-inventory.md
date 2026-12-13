---
title: "FIFO vs FEFO for Perishable Inventory"
description: "FIFO ships the oldest stock first and FEFO ships the earliest-expiring first. See the difference, a worked example, and when FEFO is the right rule."
excerpt: "Ship what expires first, not what arrived first."
publishDate: 2026-12-12
author: "Ryo Shibata"
authorTitle: "CTO"
category: "Inventory Management"
tags: ["fifo", "fefo", "perishable inventory", "stock rotation", "food and beverage"]
---

FIFO stands for first in, first out: the stock you received first is the stock you ship first. FEFO stands for first
expired, first out: the stock that expires first ships first, no matter when it arrived. For goods with no expiry date,
the two give the same result. For food, coffee, supplements, cosmetics and anything with a shelf life, they can give
very different results, and choosing the wrong rule means throwing product away.

## Why FIFO is not enough for perishables

FIFO assumes older stock is also closer to expiring. That is often true, but not always. Two batches received on the same
day can expire weeks apart. A newer shipment can carry a shorter shelf life than one that arrived earlier, because of the
supplier's production date, the product itself, or how long it spent in transit. If you ship by arrival date, the
shorter-dated batch sits behind the longer one and expires on your shelf.

FEFO fixes this by sorting on the expiry date instead of the receipt date.

## A worked example

You stock a refrigerated product, and the numbers are illustrative.

- **Lot A:** 200 units, received November 1, expires February 1
- **Lot B:** 200 units, received November 10, expires January 15
- Demand: about 7 units a day, or roughly 50 a week
- Both lots are on hand on December 1, and you are selling from them.

**With FIFO**, you ship Lot A first because it arrived first. It lasts about 29 days, until near December 29. Then you
start Lot B. Lot B expires January 15, which gives you about 17 days of sales, around 120 units. The remaining
**roughly 80 units expire unsold**. At a $6 unit cost, that is about $480 of waste.

**With FEFO**, you ship Lot B first because it expires first. It sells through around December 29, well before January
15. Then you move to Lot A, which does not expire until February 1 and sells through around the end of January. **Nothing
is wasted.**

The only difference is which lot the picker takes. The stock, the demand, and the date are identical.

## What FEFO requires

FEFO only works if you can see expiry dates at the lot level.

1. **Record the expiry or best-before date at receiving**, for every lot, along with the lot number.
2. **Store so older-dated stock is picked first.** Use clear labels, separate locations, or a rule that moves
   short-dated lots to the front.
3. **Make the pick instruction explicit.** The picker should be told which lot to take, not left to guess.
4. **Review short-dated stock regularly.** A weekly list of lots expiring within a set window gives you time to
   promote or discount them.
5. **Keep lot traceability.** If a supplier recall happens, you need to know which customers got which lot. A
   checklist is in [batch recall readiness](/blog/batch-recall-readiness-checklist/).

Check the type of date printed on the product. Best-before and use-by dates are not the same, and the rules around
selling past them can differ by product and jurisdiction, so confirm what applies to you.

## A related decision: minimum remaining shelf life

Some customers, especially large buyers, specify the minimum shelf life they will accept on delivery. If a customer
needs product with at least 60 percent of its life remaining, a lot that is nearer to expiry cannot go to that account
even though it is still safe to sell elsewhere. Match the older lots to customers or channels with looser rules, and write
the requirement into the account's terms.

## FEFO and FIFO are not the same kind of rule

It helps to separate two ideas that share an acronym:

- **FIFO and FEFO here are rotation rules.** They decide which stock leaves the shelf first.
- **FIFO also appears as an accounting method** for valuing inventory and cost of goods sold. That is a separate
  topic. A company can use FEFO for picking and FIFO or average cost for accounting.

If you are searching for how FIFO affects your books, confirm which meaning the article uses.

## The costs of getting it wrong

- **Waste.** Expired stock is a direct write-off.
- **Held-up cash.** Short-dated stock you cannot sell is a cost, covered in
  [the carrying cost formula](/blog/inventory-carrying-cost-formula/).
- **Quality complaints.** Customers who receive stock close to its date notice.
- **Stockout risk from write-offs.** Stock you thought you had disappears, and you can run short of the good lot,
  as described in [the real cost of a stockout](/blog/real-cost-of-a-stockout/).

For items that spoil, the buffer logic also changes: holding more safety stock means more of it can expire. See
[safety stock](/blog/safety-stock-how-much-buffer-you-need/) and keep perishable buffers smaller than you would for shelf-stable goods.

## Make your reorders respect shelf life

Ordering large quantities of a perishable item to save on freight or hit a price break can backfire if the stock
cannot sell before it expires. Work backward from shelf life: the most you should hold is the amount you can sell in
the time remaining. [Reorder point math](/blog/reorder-point-math/) gives you the timing, and
[cycle counting](/blog/inventory-cycle-counting-abc-method/) keeps lot quantities accurate, so you notice a problem
before a date arrives.

## What to track for each lot

At minimum, each lot record should carry:

- Item and lot or batch number
- Date received and quantity received
- Expiry or best-before date, and which type it is
- Current quantity and location
- Supplier and the purchase order it came in on

With those five fields you can pick FEFO, produce a short-dated report, and trace a recall. Add a column for the date you
want to act, such as 30 days before expiry, and sort on it weekly.

## Dealing with short-dated stock

When a lot gets close to its date, you have choices, and the earlier you act the better they are:

1. **Move it first.** Make sure it is the next lot picked, which is exactly what FEFO does.
2. **Offer it to customers with looser shelf-life rules.** Some accounts and channels accept shorter dates.
3. **Discount or bundle.** A modest markdown beats a total loss, and you can decide the depth with the carrying cost in mind.
4. **Return or credit.** Some suppliers will take back or credit near-expiry stock. Check your agreement.
5. **Donate or dispose.** For safe goods that cannot sell in time, donation can be an option. Follow the rules that apply
   where you operate.

Track what ends up written off. If the same item keeps expiring, the fix is usually in ordering, not in picking. The
pattern in [dead stock versus slow-moving stock](/blog/dead-stock-vs-slow-moving-stock/) applies here too.

## Where Flowbound fits

Flowbound does not describe lot or expiry-date tracking, so for FEFO you need a system or a disciplined spreadsheet
that records lots and dates. [Inventory Tracking](/inventory-tracking/) gives you real-time visibility into what is
on hand, what is incoming, and what is already spoken for, so you are not reordering something you already have.
[Demand Forecasting](/demand-forecasting/) looks at sales history, seasonality, and supplier lead times to tell
you what you will need to reorder and when, which helps you avoid buying more perishable stock than you can sell.

## FAQ

**What does FEFO mean?**
FEFO stands for first expired, first out. It is a stock rotation rule that ships the lot with the earliest expiry date
first, regardless of when it was received.

**What is the difference between FIFO and FEFO?**
FIFO ships the oldest received stock first. FEFO ships the earliest-expiring stock first. They differ when a newer lot
expires sooner than an older one.

**When should I use FEFO instead of FIFO?**
Use FEFO when products have expiry or best-before dates and two lots of the same item can carry different dates. This
usually covers food, beverages, coffee, supplements, and cosmetics. For non-perishable items, FIFO is enough. If expiry
keeps catching you out, review [dead stock versus slow-moving stock](/blog/dead-stock-vs-slow-moving-stock/) as well.

**Does FEFO require special software?**
It requires lot and expiry-date records at receiving and a way to tell pickers which lot to take. A spreadsheet can
work for a small operation, and a [lot-traceability checklist](/blog/batch-recall-readiness-checklist/) shows what to record.

**Does FEFO change how I value inventory?**
No. FEFO is a rotation rule, not a costing method. Your accounting method for valuing inventory is a separate choice.
For live stock counts to feed your decisions, see [Inventory Tracking](/inventory-tracking/).
