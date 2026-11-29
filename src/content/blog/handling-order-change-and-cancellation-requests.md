---
title: "Handling Order Change and Cancellation Requests"
description: "How a wholesale team can handle order changes and cancellations: set windows by fulfillment stage, decide who approves, and answer customers fast."
excerpt: "A simple policy so every change request gets the same answer."
publishDate: 2026-11-22
author: "Ryo Shibata"
authorTitle: "CTO"
category: "Customer Service"
tags: ["order changes", "order cancellation", "customer service", "wholesale", "policy"]
---

An order change or cancellation request is a customer asking to alter or undo an order after they have placed it.
Whether you can say yes depends almost entirely on one thing: how far along the order is. An order that has not been
picked is easy to change. One already on a truck is not. A good policy turns that single fact into clear rules your
whole team applies the same way, so a customer gets the same answer whoever picks up the message.

## Why this deserves a written policy

Without one, every request becomes a negotiation. One person says yes because it is easy, another says no because
they are protecting a margin, and customers learn to ask until they get the answer they want. The cost shows up three
ways:

- **Time.** Each request means someone checks the order, asks the warehouse, and replies.
- **Inventory.** A cancelled order frees stock you may have turned away other buyers to protect. A late change can
  mean items already picked go back to the shelf.
- **Trust.** Inconsistent answers erode confidence, especially with wholesale accounts that place orders
  regularly.

## Start from the fulfillment stage

The simplest structure maps each stage of an order to what you can offer. A typical set looks like this. Adjust it to
your own operation.

| Stage | What you can usually do |
|---|---|
| Received, not yet reviewed | Change or cancel freely |
| Allocated or being picked | Change quantities if stock allows, cancel with notice |
| Packed, not yet shipped | Cancel only if the carrier has not picked it up, may need a handling fee |
| Shipped | Cannot cancel, handle as a return or refusal |
| Delivered | Treat as a return, not a cancellation |

The last two rows are the ones that surprise customers. Once an order has shipped, the request really is a return, and
a clear path for that is described in [what a return request actually needs](/blog/what-a-return-request-actually-needs/).

## Decide the rules before the requests arrive

1. **Set a free-change window.** A short, defined period after ordering, such as a number of hours or until the
   order is allocated, during which changes cost nothing.
2. **Treat special orders differently.** Custom, made-to-order, or specially sourced items often cannot be cancelled
   once you have ordered them from your own supplier. Say so on the order.
3. **Decide who can approve exceptions.** Name one role and a limit, such as an account manager up to a set order value.
4. **Handle partial changes as changes.** If a customer wants to remove two lines from a ten line order, treat it as
   an edit. If part of the order has already shipped, the changes apply to what remains.
5. **Put standing terms in writing.** For regular wholesale accounts, cancellation and change terms belong with the
   rest of their terms, such as minimums and pricing tiers. See
   [what a wholesale account actually needs](/blog/what-a-wholesale-account-actually-needs/).

## A worked example

A customer messages at 2 pm asking to cut an order of 40 cases to 25. Here is how the policy plays out.

1. Check the stage. The order was received that morning and is allocated but not picked.
2. Apply the rule. Allocated orders can change quantity if stock allows.
3. Check stock. Releasing 15 cases means they go back to available inventory, nothing else is affected.
4. Reply with the outcome and the new order total, and confirm the updated ship date.
5. Log the reason. If the customer reduced the quantity because your lead time was longer than they expected, that is
   information for your operations team.

The whole exchange takes minutes because the policy already decided the answer.

## Say yes fast, say no with a reason

- **Lead with what you can do.** "I can reduce this to 25 cases and keep tomorrow's ship date" lands better than
  "we can't cancel."
- **Explain the stage, not the rule.** "It's already with the carrier" is a reason a customer accepts.
- **Offer an alternative.** If you cannot cancel a shipped order, point to the return path or a credit.
- **Keep replies short.** The goal is a clear answer, similar to the thinking in
  [first contact resolution for wholesale support](/blog/first-contact-resolution-wholesale-customer-service/).

## Read cancellations as a signal

Cancellations are not random. Patterns tell you where the operation leaks:

- Requests clustering around **long lead times** suggest customers are going elsewhere. Look at
  [backordered items and how you tell customers](/blog/backordered-item-customer-communication/).
- Requests after **late shipments** point to a supplier or carrier problem, a close cousin of
  [where's my order being a supply chain question](/blog/wheres-my-order-is-a-supply-chain-question/).
- Repeated changes to **quantities** may mean your order minimums or pack sizes do not match how customers buy.

A change-request log with a reason code per entry costs almost nothing and tells you more than a satisfaction survey.

## Reply templates your team can adapt

Short, consistent replies save time and keep the tone steady. Fill in the blanks:

**Change approved.** "Done. Your order [number] now shows [new quantity]. The new total is [amount] and it still ships
[date]."

**Cancellation approved.** "Your order [number] is cancelled and nothing will ship. [Any refund or credit details.]"

**Too late to cancel, return path offered.** "Order [number] is already with the carrier, so I can't cancel it. When it
arrives, you can return it by [steps], and we'll [credit or refund] once it is received."

**Special order, fee applies.** "That item was ordered specially for you, and our supplier doesn't accept
cancellations. I can offer [alternative]. If you still want to cancel, a [fee or percentage] applies."

**Exception needs approval.** "I've asked [role] to review this and will reply by [time] today."

Notice that each one gives the outcome in the first sentence and the next step in the second. Keep that shape and
customers rarely need a follow-up question.

## Set response targets

Customers asking for a change are usually racing a clock. A response time commitment helps both sides. Examples of
sensible targets and how to measure them are in [customer service SLAs that work](/blog/customer-service-slas-that-work/).

## Where Flowbound fits

Flowbound does not approve or edit orders on its own. [Customer Service](/customer-service/) puts your live order,
shipment, and inventory data behind a chat agent that answers customers in plain language, so a customer asking
"can I change this?" gets a real answer about where the order stands rather than a canned reply. It hands off to your
team when a real judgment call is needed, such as an exception to the policy. For regular accounts,
[Wholesale Account Management](/wholesale-account-management/) tracks the pricing tiers, order minimums, and standing
agreements that sit behind each customer's terms. If you want to see the kind of questions it handles, try
[Ask Flowbound](/ask-flowbound/).

## FAQ

**Can a customer cancel an order after it ships?**
Not as a cancellation. Once an order is with the carrier it becomes a return or a refused delivery, so route it through
your returns process. [What a return request actually needs](/blog/what-a-return-request-actually-needs/) covers the details.

**Should I charge a fee for cancellations?**
Many sellers charge a fee only when real cost has been incurred, such as a special order already placed with a
supplier or a packed order that has to be restocked. A short free-change window with a fee after it is common.
Put the terms in writing before you need them.

**How do I handle partial changes?**
Treat them as edits to the order, applied to whatever has not yet shipped. If part of the order is already on its way,
the change applies only to the rest, and the customer should hear that in the same message.

**Who should approve exceptions?**
Pick one role with a clear limit. That keeps exceptions rare and consistent. Standing terms for repeat accounts
belong in their [account setup](/blog/what-a-wholesale-account-actually-needs/).

**Can software answer order change questions?**
It can answer the status part, which is most of the volume. [Customer Service](/customer-service/) answers from live
order and shipment data and hands off to your team for exceptions and decisions.
