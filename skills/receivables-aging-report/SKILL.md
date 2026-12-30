---
name: receivables-aging-report
description: Builds and reads an accounts receivable list with aging buckets, shows who owes what and for how long, works out days sales outstanding, and turns the list into a weekly chasing plan. Use when someone asks "who owes me money", "accounts receivable aging report", "AR aging template", "receivables list in a spreadsheet", "how much is overdue", "how to calculate DSO" or wants to track unpaid invoices.
license: MIT
---

# Accounts Receivable Aging Report and DSO

A receivables list answers three questions: who owes money, how much, and how late. Grouping the open amounts by age shows where cash is stuck and which clients need a call this week. This skill builds the list from invoices and payments, checks it adds up, and turns it into actions.

## Source data

Ask the user for an export, or a list, of:

- Every invoice issued: number, client, invoice date, due date, total, currency.
- Every credit note, with the invoice it relates to.
- Every payment received, with date, amount and which invoice it paid. If payments are not matched yet, use the customer-payment-matching skill first.

The open balance of each invoice is its total, minus credit notes against it, minus payments applied to it. Only invoices with an open balance above zero go on the list.

## The list

One row per open invoice. A spreadsheet works well.

```text
Client | Invoice | Invoice date | Due date | Total | Paid | Credited | Open | Days overdue | Bucket | Last contact | Next action | Owner
```

Days overdue = report date minus due date. Negative means not due yet.

Buckets, based on days past the due date:

```text
Current        not yet due
1 to 30        days past due
31 to 60
61 to 90
Over 90
```

Some businesses age from the invoice date instead. Pick one and write it at the top of the report, because the same invoice lands in different buckets under each method.

## Summary by client

```text
Client     Current   1-30    31-60   61-90   90+    Total open
Alpha Ltd   1,200    880       0       0      0      2,080
Beta Co         0      0   1,500       0      0      1,500
Gamma LLC       0      0       0       0    640        640
Total       1,200    880   1,500       0    640      4,220
```

Hypothetical figures. The bottom-right total must equal the sum of all open balances from the detailed list. If it does not, a payment or credit is missing or misapplied.

## Days sales outstanding

DSO is a rough measure of how many days, on average, sales take to turn into cash. One common version:

```text
DSO = (receivables at end of period / credit sales in the period) x days in the period
```

Hypothetical: receivables 4,220, sales in the last 90 days 12,000. DSO = 4,220 / 12,000 x 90 = about 32 days. Compare it with the user's own payment terms and with their own past months, not with a number from elsewhere. If terms are 14 days and DSO is 32, clients are paying late on average. DSO is distorted by seasonal sales and one large invoice; read it alongside the buckets.

## From report to actions

Go through the list oldest first and give every row a next action and a date:

- **Current:** nothing, unless the invoice is large; a heads-up before due helps.
- **1 to 30:** reminders from the payment-reminder-sequence skill.
- **31 to 60:** a call to the person who pays, and a written payment date.
- **61 to 90:** decide on pausing work and the steps in the overdue-invoice-escalation skill.
- **Over 90:** escalate or plan a write-off with the user and their accountant.

Also flag concentration. If one client holds a large share of the total open amount, the user's cash depends on them; say so.

## Mistakes that make the report lie

- Unapplied payments. A payment received but not matched leaves an invoice looking unpaid, and the client gets an embarrassing reminder.
- Credit notes not linked to their invoice.
- Mixing currencies in one total. Keep a section per currency, or convert at a stated rate and date.
- Using the invoice date for some rows and the due date for others.
- Deleting paid rows from a spreadsheet instead of marking them paid. Keep history in a separate tab.

## Weekly routine

Refresh the data, rebuild the list, check the totals tie out, update last contact and next action, and show the user the summary and the five oldest items. The agent does not send any reminder from the list without the user's go-ahead.
