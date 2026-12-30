---
name: statement-of-account
description: Produces a customer statement of account that lists every invoice, credit note and payment for one client over a period, with an opening balance, a running balance and an aging line, so the client can reconcile it against their own records. Use when someone asks "send a statement to my client", "statement of account template", "customer statement", "client wants a list of what they owe", "account summary for a customer", "balance confirmation" or needs to agree balances at year end.
license: MIT
---

# Customer Statement of Account

An invoice asks for one payment. A statement shows the whole relationship: what was billed, what was credited, what was paid, and what is still open. Clients with many invoices find it far easier to pay from a statement, and their accounts team can tick it off against their own ledger. A statement is not a new demand for money and does not replace the invoices. This skill builds one that ties out.

## When a statement helps

- A client has several open invoices and pays some, not others.
- The client has asked what they owe, or their figure differs from the user's.
- Monthly, for clients on account with regular invoices.
- At the user's or the client's year end, to agree balances.
- Before escalating an overdue account, so both sides agree on the facts first.

## Gather

- The client's legal name and account reference.
- The period: start and end dates.
- The opening balance at the start date, from the previous statement or the books.
- Every invoice, credit note, payment and refund in the period, with dates and references.
- The currency. One statement per currency if the client is billed in more than one.

## Layout

```text
STATEMENT OF ACCOUNT
[Seller name and contact]                       Statement date: 31 March 2026
To: Alpha Ltd, account ALP-01                   Period: 1 March to 31 March 2026

Date       Type         Reference        Debit      Credit     Balance
01 Mar     Opening balance                                       500.00
03 Mar     Invoice      INV-2026-0042    880.00                1,380.00
10 Mar     Payment      Bank, ref 0040                500.00     880.00
12 Mar     Credit note  CN-2026-0003                   70.00     810.00
20 Mar     Invoice      INV-2026-0045    300.00                1,110.00

Closing balance due                                            1,110.00 USD

Aging:  Current 300.00 | 1 to 30 days 810.00 | 31 to 60 0.00 | 61 to 90 0.00 | Over 90 0.00

Open items: INV-2026-0042 (810.00 after credit, due 17 Mar), INV-2026-0045 (300.00, due 3 Apr)
Payment details and contact for questions
```

Hypothetical figures. Invoices raise the balance; payments and credit notes reduce it. The opening 500.00 here is INV-2026-0040 from February.

## Tie-out checks

```text
opening balance + invoices - credit notes - payments + refunds = closing balance
closing balance = sum of open items = sum of aging buckets
```

All three must agree. If the aging buckets do not add to the closing balance, a payment is applied in the running balance but not against an invoice, or the other way round.

## Open item or balance forward

- **Open item statement:** lists only unpaid invoices and unapplied credits. Clearer for clients who pay invoice by invoice.
- **Balance forward statement:** opening balance, then the period's activity, as in the layout above. Better for showing history.

Some sellers show both: the activity table and an open items list underneath. Ask the user which the client prefers.

## When the client's figure differs

Ask the client for their statement or a list of what they show as open. Compare line by line. Typical causes:

- A payment in transit at the statement date.
- An invoice the client never received or has not booked.
- A credit note the client has not booked, or one the seller forgot to issue.
- A payment the seller applied to the wrong invoice.

Write down each difference and its cause, agree the corrections, and reissue the statement if needed.

## Sending

Draft a short covering note: the period, the closing balance, which items are overdue, and an invitation to flag any difference by a date. Wording stays neutral; a statement is for agreement, not pressure. Show the user the statement and note before sending, and send only with their approval.
