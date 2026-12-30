---
name: foreign-currency-invoicing
description: "Prepares invoices for clients in other countries: choosing the invoice currency, giving bank details that work across borders, agreeing who pays transfer fees, recording exchange rates and handling a payment that arrives short. Use when someone asks \"how do I invoice a client abroad\", \"invoice in USD or my currency\", \"international bank details on invoice\", \"client paid less because of bank fees\", \"SWIFT or IBAN on invoice\", \"OUR SHA BEN charges\" or \"exchange rate on invoice\"."
license: MIT
---

# Invoicing International Clients in a Foreign Currency

Invoicing a client abroad adds three risks to an ordinary invoice: the exchange rate moves, banks in the chain take fees, and the payment details are wrong for the client's bank. A common cause of short payments on international invoices is fees nobody agreed to cover. This skill sets the currency, the fee rule and the payment details before the first invoice, and handles the money when it lands.

## Agree these in the contract

1. **Invoice currency.** The currency the price is fixed in. Whoever's currency it is not carries the exchange risk.
2. **Who pays fees.** The sender's bank fee, any intermediary bank fees and the receiving bank fee. International transfer instructions usually carry a charge code: OUR (the sender pays all charges), SHA (each side pays its own bank) or BEN (the receiver pays all, deducted from the amount). Name the one wanted in the contract and on the invoice. Even with OUR, an intermediary or the receiving bank can still take a fee, so agree what happens to a small shortfall.
3. **Accepted methods.** International bank transfer, a payment platform, or card. Each has different costs and speed. Ask the user which ones they already have and what each charges; do not quote fees from memory.
4. **Rate for any conversion.** If the price is set in one currency but paid in another, say which rate source and which date are used.

## Choosing the currency

| Option | Seller's risk | Client's view |
| --- | --- | --- |
| Seller's home currency | None on the rate | Client carries rate risk, may find it harder to pay |
| Client's currency | Seller carries rate risk | Easiest for the client to approve |
| A widely traded third currency | Depends on both | Common for cross-border services |

If the seller invoices in the client's currency, show them the effect of a rate move on their income using a hypothetical move: on an invoice of 2,000, a 5% fall in that currency before conversion costs 100.

## Payment details that work

Give the details the client's bank will need, as copyable text. Depending on the countries involved, that can include:

- Account holder name, exactly as the bank holds it.
- International account number format where used (such as IBAN), or local account number plus routing code.
- The bank's international identifier (often a SWIFT or BIC code), bank name and address.
- Any intermediary bank the user's bank specifies for that currency.
- The reference the client must quote: the invoice number.

Ask the user to copy these from their bank's own instructions for receiving payments in that currency. Do not reconstruct bank codes from memory or from a bank's name.

## Recording the rate

Many tax and accounting systems require the invoice, or the books, to show the value in the local currency at a set rate. Which rate (central bank, the tax authority's published rate, the bank's rate) and which date (invoice date, supply date, payment date) depends on local rules. Ask the user to check with their accountant. On the invoice, where required:

```text
Total due:            2,000.00 USD
Equivalent in [local]: [amount] at [rate] per USD, [source], [date]
```

## When the payment arrives short

Hypothetical: invoice of 2,000 USD, 1,972 arrives.

1. Check the bank statement detail. Often it shows the fees deducted along the way.
2. Compare with the agreed fee rule. If the client agreed to pay all fees, the 28 is still owed.
3. Decide with the user: ask for the difference, carry it to the next invoice, or absorb it. Small amounts are often absorbed; repeat shortfalls need a fix in the payment method.
4. Record the payment as received, and the shortfall as either still due, a bank charge, or written off, as the user's accountant advises.

A polite note, for the user to approve:

```text
Thanks for the payment for INV-2026-0050. 1,972.00 USD reached us; the 28.00 difference looks like transfer fees. Our terms have the sender covering transfer fees, so unless you would rather settle it now, I will add 28.00 to the next invoice. The bank details are unchanged.
```

## Before the first invoice goes out

- Send the client a test of the payment details, or confirm them on a call, before the first large payment. Wrong details can mean days of tracing.
- Never change bank details by email alone; see the payment-redirection-fraud-check skill.
- Check whether either country has rules on cross-border payments or reporting for the user's case. Tell the user to confirm with their bank or accountant.

The agent drafts; the user checks the payment details against the bank and approves sending.
