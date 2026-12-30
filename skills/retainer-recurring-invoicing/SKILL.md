---
name: retainer-recurring-invoicing
description: Sets up monthly or other recurring invoices for retainers, subscriptions and support plans, including billing in advance or arrears, proration for partial months, unused hours, overage, price changes and pausing or ending the plan. Use when someone asks "how do I invoice a monthly retainer", "recurring invoice", "bill for a partial month", "how to prorate an invoice", "what about unused retainer hours" or "how do I raise my retainer price".
license: MIT
---

# Retainer and Recurring Invoicing With Proration

Recurring work fails at the edges: the first partial month, hours that roll over or do not, extra work beyond the plan, and the month the price changes. Each of those needs a rule agreed in advance. This skill writes those rules down, sets up the recurring invoice and handles the odd months.

## Pin down the plan

Ask the user, and check their contract:

1. **What the fee buys.** A block of hours, a set of deliverables, access to a service, or being on call.
2. **Billing timing.** In advance (invoice on the 1st for the coming month) or in arrears (invoice after the month for work done). Retainers are usually billed in advance; usage-based work in arrears.
3. **Billing day.** A fixed calendar day, or the anniversary of the start date.
4. **Unused hours.** Expire each month, roll over for a set time with a cap, or are refunded. Rolling over without a cap builds a large debt of owed work.
5. **Overage.** The rate for work beyond the plan, and whether the client must approve it first.
6. **Price changes.** How much notice the seller gives and how.
7. **Ending.** Notice period, and whether the last month is billed in full.

## Proration

Agree one method and use it every time. Two common ones:

```text
By calendar days:  monthly_fee x days_in_service / days_in_that_month
By 30-day month:   monthly_fee x days_in_service / 30
```

Hypothetical example: fee 1,500, plan starts on 18 April. April has 30 days; service days are 18 to 30, which is 13 days. Prorated first invoice = 1,500 x 13 / 30 = 650.00. Write the method on the invoice line: "Retainer, 18 to 30 April (13 of 30 days)".

Some sellers avoid proration by starting every plan on the 1st and billing the first part as a one-off. Either is fine if the contract says which.

## The monthly invoice

```text
Line 1  Monthly retainer, May 2026, up to 20 hours               1,500.00
Line 2  Additional hours in April (approved 22 April), 3 h x 80    240.00
Hours report for April: 23 used of 20 included, 3 billed above. Detail attached.
```

- Bill overage from the previous month on the next invoice, with the approval reference.
- Attach or link a short usage report. Clients renew retainers they can see value in.
- Keep the description pattern the same each month so the client's approver recognises it.

## Running it in software

Most invoicing tools can create recurring invoices. Before switching one on, check with the user:

- The first issue date and the end date, if any.
- Whether the tool sends automatically or creates drafts for review. Drafts are safer when overage changes the amount.
- That the tax settings and currency are right on the template, since every copy inherits them.
- That card or direct debit collection, if used, has the client's written authority under the payment provider's rules.

Switching on automatic sending or automatic card charging acts for the user every month. Get explicit approval first, and show them a sample of the first invoice.

## Price changes and endings

- Give notice in writing as the contract requires, with the new price and the first invoice it applies to.
- On ending, the last invoice covers the notice period as agreed, plus any final overage. Unused rolled-over hours are handled as the contract says. If it is silent, the user decides and tells the client before the final invoice.
- Turn off the recurring schedule on the right date. A recurring invoice that keeps going after a client has left damages the relationship and has to be credited.

## Monthly check

Each cycle: confirm the plan is still active, the amount matches the current price, overage is approved, last month's invoice is paid, and the usage report is attached. If last month is unpaid, flag it to the user before the new invoice goes out.
