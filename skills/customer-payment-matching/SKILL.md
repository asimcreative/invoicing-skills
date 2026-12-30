---
name: customer-payment-matching
description: Matches money received from clients to the invoices it pays, including partial payments, one payment covering several invoices, overpayments, short payments, payments with no reference and payments from a different company name, then checks the batch adds up. Use when someone asks "which invoice is this payment for", "match payments to invoices", "client paid a different amount", "unidentified payment", "apply payment to invoice", "cash application" or "reconcile receivables with the bank".
license: MIT
---

# Match Customer Payments to Invoices

Every unmatched payment creates two problems: an invoice that looks unpaid, and money in the bank nobody can explain. Matching them carefully stops wrong reminders, keeps the receivables list true, and gives the accountant clean books. This skill works through a batch of receipts and applies each one to the right invoice, or flags it for the user.

## Inputs

- The bank statement or payment platform export for the period: date, amount, currency, payer name, reference text.
- The open invoices list: number, client, total, open balance, currency, due date.
- Any remittance advice emails from clients. These often say exactly which invoices a payment covers.
- For payment platforms, the payout report, since one payout can bundle many payments minus fees.

## Matching order

Work from most certain to least certain.

1. **Reference match.** The payment reference contains an invoice number and the amount equals that invoice's open balance. Apply it.
2. **Remittance advice.** The client told you which invoices. Apply as stated, then check the sum.
3. **Exact amount, same client.** The payer is a known client and the amount equals one open invoice. Apply it, but if two open invoices have the same amount, apply to the oldest only if the user agrees, or ask the client.
4. **Combination.** The amount equals the sum of several open invoices for that client. Look for the oldest set that adds up. Confirm with remittance or the client if more than one set fits.
5. **Partial.** The amount is less than any matching total. Apply to the invoice the client names; if they named none, ask the user, since some contracts say how part payments are applied.
6. **Unknown.** No match. Put it on the unidentified list.

## Odd cases

| What you see | What to do |
| --- | --- |
| Payer name differs from the client name | Parent company, a payment service, or a person paying for a company. Ask the user before applying |
| Overpayment | Apply to the invoice, record the excess as a credit on the account, ask the user whether to refund or carry forward |
| Short by a small odd amount | Often bank or platform fees; see the foreign-currency-invoicing skill |
| Short by a round or line-item amount | Possibly a disputed line; ask the client what the difference is for |
| Payout from a platform | Split it into the underlying payments; record the platform fee as a cost, not as a short payment |
| Payment then reversed | A bounced payment or a card chargeback; reopen the invoice and tell the user |
| Payment for an invoice that was credited | Likely a refund is due; flag it |
| Payment in a different currency from the invoice | Record what actually arrived; the gap is an exchange difference, not a short payment, unless the contract fixed the amount in the invoice currency |

## Worked example

Hypothetical open invoices for Alpha Ltd: INV-0040 for 500, INV-0042 for 880, INV-0045 for 300. A payment of 1,380 arrives from "Alpha Holdings" with reference "MAR PAYMENT".

- The name is not exactly the client. Ask the user whether Alpha Holdings pays for Alpha Ltd.
- 500 + 880 = 1,380. The other set, 880 + 300 = 1,180, does not fit. Only one combination matches.
- Once the user confirms the payer, apply 500 to INV-0040 and 880 to INV-0042. INV-0045 stays open.

## Unidentified payments

Keep a short list: date, amount, payer name, reference, and what was tried. Do not apply a payment to an invoice on a hunch to clear the list. Ask the user to contact the likely payer, or the bank, for details. Money with no match stays unapplied until someone confirms where it belongs.

## Check the batch

After matching:

```text
Total received in the batch = total applied to invoices + credits on account + unidentified
```

If the two sides differ, an item was skipped or counted twice. Give the user the matched list, the credits, and the unidentified list. Update invoice status in the user's tool only after the user approves the batch, and never issue refunds; the user does that.
