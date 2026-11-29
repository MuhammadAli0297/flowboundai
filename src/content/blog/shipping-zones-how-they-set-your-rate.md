---
title: "Shipping Zones: How They Set Your Rate"
description: "Shipping zones group ZIP codes by distance and set your parcel rate. Learn how zones work, see a worked example, and how to lower your average zone."
excerpt: "Why the same box costs more the farther it travels."
publishDate: 2026-11-08
author: "Ryo Shibata"
authorTitle: "CTO"
category: "Shipping & Logistics"
tags: ["shipping zones", "parcel shipping", "shipping costs", "carrier rates", "distribution"]
---

A shipping zone is a distance band that a parcel carrier uses to price a package. The carrier looks at the ZIP code
you ship from and the ZIP code you ship to, then assigns the trip a zone number. Higher zones mean longer distances,
and for most ground services a higher zone means a higher rate. Zones are the second half of how a parcel is priced,
after weight, and most small shippers never look at them.

## How zones work

Carriers do not measure zones in simple miles. They group destination ZIP codes into bands based on how far a package
travels from your origin, and each carrier publishes its own zone chart. For US domestic ground service, the
numbering commonly runs from Zone 2 for the closest destinations up to Zone 8 for the farthest, though the exact
system differs between carriers and between services. Express services may use a different set of zones entirely, so
the same number does not mean the same thing across carriers or service levels.

Two practical consequences follow:

- **Your zone depends on where you ship from.** The same customer in Denver is a low zone from a Denver warehouse
  and a high zone from one in Boston.
- **Zone and price are separate lookups.** A zone chart tells you the zone. Your rate card, tied to your contract,
  tells you what that zone costs for a given weight.

Always get the current zone chart and rate card from the carrier. The numbers change, and the ones in this article
are illustrations only.

## A worked example

Suppose you ship a 5 pound parcel, and your rate card shows these illustrative ground prices:

| Zone | Rate for 5 lb |
|---|---|
| 2 | $9.50 |
| 4 | $11.40 |
| 6 | $14.20 |
| 8 | $17.40 |

Now suppose your last 1,000 shipments split across zones like this:

| Zone | Shipments | Cost |
|---|---|---|
| 2 | 150 | $1,425 |
| 4 | 300 | $3,420 |
| 6 | 350 | $4,970 |
| 8 | 200 | $3,480 |
| **Total** | **1,000** | **$13,295** |

Your average cost per parcel is $13.30, and 55 percent of your volume lands in zone 6 or 8. The two high zones
account for $8,450, or about 64 percent of spend. That is where any savings will come from.

## What changes your zone mix

1. **Where you ship from.** Adding or moving an inventory location shifts which destinations count as near. This is
   the biggest lever, and also the hardest to change. [Syncing inventory across multiple locations](/blog/multi-location-inventory-sync/)
   is a prerequisite to shipping from the closest one.
2. **Which carrier you use.** Zone charts and rate cards differ by carrier, so a package that is zone 6 and
   expensive with one carrier can be cheaper with another. This is why
   [picking the wrong carrier](/blog/cost-of-picking-the-wrong-carrier/) costs real money on specific lanes.
3. **Service level.** A faster service often changes the zone structure and the price. Using it by default, rather than
   when needed, is a common reason [rush shipping becomes a symptom](/blog/rush-shipping-is-a-symptom-not-a-solution/).
4. **Package size.** Zone sets the price per billed pound, and billed weight is the greater of actual and
   dimensional weight. A bulky, light box is more exposed in high zones, which is covered in
   [dimensional weight](/blog/dimensional-weight-shipping-explained/).

## A second example: what a closer stocking point is worth

Take the same 1,000 shipments. Suppose a second inventory location lets you ship the 200 zone 8 parcels from a point
that makes them zone 4 instead. Using the illustrative rates above:

- Before: 200 x $17.40 = $3,480
- After: 200 x $11.40 = $2,280
- Savings: **$1,200 per 1,000 shipments**, about 9 percent of total parcel spend

That is before counting faster delivery, which can also reduce support questions. It is also before the cost of the
second location: extra stock, handling, and the added complexity of keeping inventory accurate in two places. The
point of the exercise is not that a second warehouse is always worth it. It is that you can put a dollar figure on
it using your own zone data instead of guessing.

## How to read your own zone data

You do not need special software to start. Most carriers let you export shipment history, and your invoices usually
list the zone for each package.

1. **Export 90 days of shipments.** Include destination ZIP code, weight, service, and the amount billed.
2. **Add the zone column.** Use the carrier's zone chart for your origin ZIP code if the export does not include it.
3. **Build a simple pivot.** Count shipments and total cost by zone, as in the table above.
4. **Find the outliers.** Look for a small number of destinations or customers behind a large share of the
   high-zone spend.
5. **Compare to your promises.** If a customer pays for fast delivery and the cheapest compliant option is a
   slower service, your policy may be costing more than it needs to.

Doing this once a quarter is usually enough to catch drift before it turns into a surprise on your carrier invoice.

## Don't forget the other charges

Base rate by zone is not the whole bill. Carriers add surcharges, such as for residential delivery, remote areas,
and fuel, and the details depend on your contract. When you compare options, compare the full cost to deliver, which
is the freight portion of [landed cost](/blog/landed-cost-formula-explained/), not just the zone rate. If your costs
keep creeping up, a useful starting point is [why shipping costs creep up](/blog/shipping-costs-creeping-up/).

## Zones versus freight

Zones are a parcel concept. As shipments get heavier, they move to freight, which prices on weight, class, and
lane in a different way. When it makes sense to switch is covered in [LTL versus parcel](/blog/ltl-vs-parcel-shipping/).

## How to lower your average zone

- **Pull your last 90 days of shipments and count by zone.** You cannot manage what you have not counted.
- **Identify your top destination ZIP codes by volume.** If a few customers or regions account for most of the
  high-zone spend, you have a real target.
- **Compare carriers on those specific lanes.** The cheapest carrier on one lane may not be cheapest on another.
- **Ask whether regional carriers cover your busiest high-zone lanes.** Regional options sometimes price
  competitively inside their footprint. Confirm coverage and service levels with the carrier directly.
- **Revisit when your volume pattern changes.** A new large customer can shift the whole zone mix overnight.

## Where Flowbound fits

Flowbound does not redraw your warehouse network or hold your carrier's zone chart. [Shipping
Optimization](/shipping-optimization/) compares carriers, lanes, and lead times automatically and recommends the
option that gets an order there on time for the least cost, so you are not manually rate shopping each shipment.
That gives you a consistent answer to which carrier is cheapest for a specific destination instead of defaulting to
whichever one you used last time.

## FAQ

**What is a shipping zone?**
A shipping zone is a distance band parcel carriers use to price a package. It is set by the origin and destination
ZIP codes, and higher zones generally mean a longer trip and a higher rate for zoned services.

**How do I find the zone for a shipment?**
Use the carrier's zone lookup tool or published zone chart, entering your origin ZIP code and the destination ZIP
code. Zone numbering differs by carrier and service, so check each one you use.

**Do all carriers use the same zones?**
No. Each carrier publishes its own zone system, and the same zone number can mean different distances. That is why
[comparing carriers on real lanes](/shipping-optimization/) matters more than comparing headline rates.

**Does a higher zone always cost more?**
For zoned services, usually yes. Not every service is zoned, though, and some carriers offer flat rates for certain
services. Check your contract rather than assume, and see [why shipping costs creep up](/blog/shipping-costs-creeping-up/)
if your average cost per parcel keeps rising.

**How can I reduce what zones cost me?**
Count your shipments by zone, find the high-zone destinations that drive your spend, and compare carriers on those
lanes. Right-sized packaging helps too, as covered in [dimensional weight](/blog/dimensional-weight-shipping-explained/).
