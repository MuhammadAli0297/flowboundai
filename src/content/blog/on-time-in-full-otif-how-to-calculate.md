---
title: "On-Time In-Full (OTIF): How to Calculate It"
description: "OTIF measures the share of deliveries that arrive both on time and complete. See the formula, a worked example, common pitfalls, and how to use it."
excerpt: "Counts a delivery only if it arrived on time and complete."
publishDate: 2026-12-01
author: "Muhammad Ali"
authorTitle: "CFO"
category: "Quality Monitoring"
tags: ["otif", "on-time in-full", "supplier performance", "supply chain kpis", "supplier scorecard"]
---

On-time in-full, usually shortened to OTIF, is the percentage of deliveries that arrive both on schedule and with the
full quantity ordered. A delivery that is on time but short does not count. One that is complete but late does not
count either. That strictness is the point: it measures whether a supplier delivered what you actually needed, when
you needed it, which is closer to what your customers feel than either number alone.

## The formula

OTIF % = (deliveries received on time and in full / total deliveries due) x 100

You can count by whole orders or by individual purchase order lines. Line-level counting is more common for
suppliers who ship an order in several parts, and it is more forgiving of a single short line. Order-level counting
is stricter, because one short line fails the whole order. Pick one method and use it for every supplier so the
numbers can be compared.

## Two definitions you have to settle first

The formula is simple. The arguments are in the definitions.

1. **What counts as on time?** An exact date, a one-day window, a delivery window set by the dock schedule?
   Measure against the date you agreed with the supplier, not the date you hoped for. If you change a due date after
   the order, record that, or the supplier gets blamed for your own change.
2. **What counts as in full?** Exactly 100 percent of the quantity, or within a tolerance such as plus or minus
   2 percent? Some products, such as bulk goods, naturally arrive slightly over or under. Decide the tolerance in
   advance and write it down.

## A worked example

You review 40 purchase order lines from one supplier in a month. The numbers are illustrative.

- Lines that arrived on time: 36 (90 percent)
- Lines that arrived in full: 37 (92.5 percent)
- Lines that arrived both on time and in full: 33

OTIF = 33 / 40 = **82.5 percent**.

Notice that multiplying the two separate rates gives 90 percent x 92.5 percent = 83.25 percent, which is close but
not the same. The two failures overlap in the real data. When a supplier is short, it is also often late. Counting
the lines that passed both tests gives the true figure, so count directly rather than multiplying.

## Why OTIF beats on-time delivery alone

A supplier can post a 95 percent on-time rate by delivering on schedule with half the quantity. On-time alone would
call that a success, and you would still run short. Splitting the failures into three buckets shows where the
problem is:

| Failure | What it usually means |
|---|---|
| Late but complete | A lead time or logistics problem |
| On time but short | A supplier stock or production problem |
| Late and short | Both, and usually a supplier in trouble |

Each one needs a different conversation. The first is covered in [supplier lead time slips](/blog/supplier-lead-time-slips/),
and the second is often a signal that the supplier is [overcommitted across customers](/blog/how-many-suppliers-is-too-many-to-track-by-hand/).

## What is a good OTIF?

Published benchmarks do not agree. Some industry sources say most manufacturers target 95 percent or higher. Others
describe a solid result as somewhere between 80 and 90 percent. The definitions behind the figure also differ, which
makes comparisons across companies unreliable. Rather than chasing a headline number, use your own history:

- Set a target for each important supplier based on how much a miss costs you.
- Track the trend over three to six months, not a single month.
- Watch for a supplier whose number is slipping even if it is still above target.

Large retailers sometimes charge their own suppliers penalties for OTIF failures, so if you sell to one, confirm
exactly how it defines on time and in full.

## What a miss costs you

A short or late delivery rarely stays contained:

- It can push you to a stockout, with the costs in [the real cost of a stockout](/blog/real-cost-of-a-stockout/).
- It can force a rush order, which is the pattern behind
  [rush shipping as a symptom](/blog/rush-shipping-is-a-symptom-not-a-solution/).
- It can lead you to carry extra [safety stock](/blog/safety-stock-how-much-buffer-you-need/) to cover for an
  unreliable supplier, which holds cash you would rather use elsewhere.

That last one is the hidden cost. A supplier at 80 percent OTIF effectively makes you pay for a bigger buffer.

## How to measure it without a big system

You need three things for each delivery: the promised date, the promised quantity, and what actually arrived and
when. If you already match receipts to purchase orders, you have most of it. A spreadsheet is enough to start:

1. List each purchase order line with its due date and ordered quantity.
2. Add the received date and received quantity from the receiving record.
3. Mark on time (yes or no) and in full (yes or no) using your definitions.
4. Count the rows where both are yes, then divide by the total.
5. Group by supplier and by month.

If your receiving process is loose, fix that first. Matching purchase orders to receipts and invoices is covered in
[three-way matching](/blog/three-way-matching-purchase-orders/), and the quality side of receiving is in
[the inspection step most teams skip](/blog/the-inspection-step-most-teams-skip/).

## Review it with the supplier

The number is a conversation starter, not a verdict. A short monthly or quarterly review works better than a complaint
after each miss.

1. **Share the data.** Send the supplier the lines you counted, so there is no dispute about the arithmetic.
2. **Sort misses by cause.** Late, short, or both, and for each one ask what happened on their side.
3. **Check your own part.** Did you change a date late, order outside the quoted lead time, or send a forecast that
   shifted? Fix what you can.
4. **Agree one improvement.** A specific change, such as confirming quantities the day before shipping, beats a general
   promise to do better.
5. **Follow up on the trend.** If the number does not move over a quarter, treat it as a sourcing question, not a
   communication one.

## Put OTIF on a scorecard

OTIF is one input to a broader view of a supplier. Pair it with defect rate, price changes, and responsiveness, and
weight them by what matters to your business. [A supplier scorecard](/blog/supplier-scorecard-metrics-and-weights/)
shows how to weight them, and [supply chain KPIs worth tracking](/blog/supply-chain-kpis-to-track/) puts OTIF in
the context of the other numbers you probably want to watch.

## Where Flowbound fits

Flowbound does not set your due dates or define what counts as in full. [Quality Monitoring](/quality-monitoring/)
gives every supplier a running record of defect rates and on-time-in-full performance through its Supplier Quality
Scorecards, so a conversation with a vendor comes with the numbers already attached. [Supplier
Coordination](/supplier-coordination/) keeps supplier conversations, purchase orders, and lead time changes in one
place and flags the ones that need your attention before a delay becomes a stockout.

## FAQ

**What does OTIF stand for?**
OTIF stands for on-time in-full. It is the percentage of deliveries that arrive by the agreed date and with the
complete ordered quantity.

**How do you calculate OTIF?**
Divide the number of deliveries that were both on time and complete by the total number due, then multiply by 100.
Count the lines or orders that passed both tests directly instead of multiplying the on-time and in-full rates.
[Supply chain KPIs](/blog/supply-chain-kpis-to-track/) shows where it fits among the others.

**Is OTIF the same as perfect order rate?**
No. A perfect order rate is stricter and also requires things like undamaged goods and correct documentation. OTIF
looks only at timing and quantity.

**What is a good OTIF percentage?**
It depends on the industry and on how OTIF is defined. Published targets range from the 80s to 95 percent and above.
Use your own history and the cost of a miss to set a target for each supplier, as in a
[supplier scorecard](/blog/supplier-scorecard-metrics-and-weights/).

**How can I improve a supplier's OTIF?**
Share forecasts so they can plan, confirm dates and quantities on every order, and review misses together by
category: late, short, or both. [Supplier Quality Scorecards](/quality-monitoring/) keep the history in front of you
for that conversation.
