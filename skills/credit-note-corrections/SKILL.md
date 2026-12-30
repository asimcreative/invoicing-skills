---
name: credit-note-corrections
description: Fixes an invoice that was already sent, using a credit note and, where needed, a new invoice, so the numbers, tax and books stay consistent. Covers wrong amounts, wrong client details, cancelled work, refunds, discounts after the fact and duplicate invoices. Use when someone says "I sent the wrong invoice", "how do I cancel an invoice", "what is a credit note", "credit note template", "client was overcharged", "need to change an invoice I already sent" or "duplicate invoice".
license: MIT
---

# Credit Notes to Correct or Cancel a Sent Invoice

Once an invoice has been issued, the safe rule is: do not edit it and do not delete it. Many tax systems treat an issued invoice as a record, and the client may already have booked it. A credit note reverses all or part of it with its own number and date, and a new invoice replaces it if needed. Both sides then have a paper trail that adds up. Local rules on corrections differ, so the user should check their tax authority's guidance or ask their accountant.

## First, classify the mistake

| Situation | Usual fix |
| --- | --- |
| Invoice not yet sent or issued | Edit or void the draft; no credit note needed |
| Wrong amount, too high | Partial credit note for the difference, or full credit and reissue |
| Wrong amount, too low | A new invoice for the difference, referencing the original (some places call this a debit note) |
| Wrong client entity or tax number | Full credit note, then a new invoice to the right entity |
| Typo in a description, amounts right | Ask the user and accountant; some places allow a correcting note, others want credit and reissue |
| Work cancelled or goods returned | Credit note for the cancelled part |
| Discount agreed after invoicing | Credit note for the discount amount |
| Same invoice sent twice with two numbers | Credit note for the duplicate |

"Issued" depends on the user's tool and local rules. A draft saved but never sent is usually not issued; ask if unsure.

## What a credit note contains

```text
CREDIT NOTE                 CN-2026-0003
Date:                       date issued
Original invoice:           INV-2026-0042, dated 3 March 2026
Reason:                     "Brand guide billed at 8 hours; agreed 6 hours"
From / To:                  same seller and buyer details as the original
Lines credited:             description | qty | unit price | amount
Tax credited:               the tax on the credited lines at the original rate
Total credited:             amount and currency, shown as a credit
```

The credit note mirrors the original: same currency, same tax rate as the original lines, same buyer. If the original was in a foreign currency, use the rate rules the user's accountant gives; do not pick a rate by guesswork.

## Worked example

Hypothetical. INV-2026-0042 billed 8 hours at 35 = 280, but the agreed figure was 6 hours.

```text
CN-2026-0003 against INV-2026-0042
Brand guide, hours billed above agreement    2 h x 35.00 = 70.00 credit
Total credited 70.00 USD

Client position: 880.00 invoiced - 70.00 credited = 810.00 due
```

If the client has not paid, they pay 810 against the original invoice. If they already paid 880, the 70 is either refunded or held as credit against the next invoice. Ask the user and the client which.

## Telling the client

Keep it short and take ownership. Hypothetical draft for the user to approve:

```text
Subject: Correction to invoice INV-2026-0042

Hi Sana,
I billed 8 hours for the brand guide on INV-2026-0042; we agreed 6. I have attached credit note CN-2026-0003 for 70.00. The amount due is now 810.00, with the same due date.
Sorry for the extra step.
```

Send nothing without the user's OK. If a refund is needed, the user makes it; the agent never moves money.

## Traps

- Deleting the original from the invoicing tool. It breaks the number sequence and the audit trail.
- Issuing a "revised invoice" with the same number. Two documents with one number confuse both sets of books.
- A credit note with no link to the original invoice.
- Crediting tax at today's rate instead of the original rate, if the rate changed between the two dates.
- Forgetting that the client's payment may be on its way. Check before reissuing so the client does not pay twice.

## Check the result

After the correction, the original invoice, credit note and any new invoice should net to exactly what the client owes. Update the receivables list and confirm the balance with the user before writing to the client.
