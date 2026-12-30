---
name: payment-terms-chooser
description: Helps a seller pick and word payment terms that protect cash flow and that the client will accept, covering due dates, net days, deposits, early payment discounts, late fees, accepted methods and what goes in the contract versus the invoice. Use when someone asks "what payment terms should I use", "net 30 or net 15", "what does net 30 mean", "should I ask for a deposit", "2/10 net 30", "how do I add a late fee", "payment terms wording" or sets up terms for a new client.
license: MIT
---

# Choose Payment Terms for Invoices (Net 30, Deposits, Late Fees)

Payment terms decide when cash arrives. They are agreed before the work, written in the contract or accepted quote, and then repeated on each invoice. A late fee printed on an invoice the client never agreed to is often unenforceable and mostly annoys people. This skill helps the user choose terms, word them plainly and put them in the right document.

## Questions to ask

- What does the seller sell: a one-off job, a product, ongoing work, a long project?
- Who is the client: an individual, a small business, a large company with a payables process?
- How long can the seller wait for cash before it hurts? Ask about their own bills and payroll dates.
- What costs does the seller carry before payment, such as materials, subcontractors or ad spend?
- Is this a new client or one with a payment history?
- Which country are both parties in? Late payment law, maximum payment periods for some business contracts, and consumer rules differ. Tell the user to check the rules where they and the client are.

## The building blocks

| Term | What it means | Fits when |
| --- | --- | --- |
| Due on receipt | Pay when the invoice arrives | Small jobs, consumers, new clients |
| Net 7 / 14 / 30 | Pay within that many days of the invoice date | Business clients; longer for large companies |
| End of month (EOM) | Due at the end of the invoice month, or a set number of days after it ("30 days EOM"); usage varies, so spell it out | Clients who pay in a monthly run |
| Deposit up front | Part paid before work starts | Custom work, materials bought for the job |
| Milestones | Paid in stages as parts are delivered | Long projects |
| Paid in advance | Full payment before delivery | Products, short services, risky clients |
| Early payment discount | A small reduction for paying early | Only when cash now is worth the discount |

Always turn "Net X" into a real date on the invoice. "Due 17 March 2026" is clearer than "Net 14" and prevents arguments about when the clock started.

## Rules of thumb

- **Match terms to the seller's cash needs, not to habit.** If the seller pays a subcontractor in 14 days, client terms of 30 days mean the seller funds the gap.
- **Large clients set their own terms.** Many have a fixed payables cycle and onboarding forms. Ask the client for their supplier process before agreeing, and price longer terms in.
- **Deposits filter risk.** For a new client or custom work, a deposit before starting is normal in many trades. The share is a business choice; do not quote an industry standard as fact.
- **Early payment discounts are expensive.** Work out the yearly cost before offering one: `discount / (1 - discount) x 365 / days_earlier`. For a hypothetical 2% off to be paid 20 days sooner, that is 0.02 / 0.98 x 365 / 20, about 37% a year. This is the term often written "2/10 net 30": 2% off if paid within 10 days, otherwise the full amount within 30 days. Show the user this number and compare it with what borrowing would cost them.
- **Late fees need agreement and legal basis.** Put them in the contract the client signs. Some countries give sellers a statutory right to interest on late business payments; others cap fees or restrict them for consumers. Ask the user to check, and suggest a lawyer or accountant for large contracts.
- **Name the accepted methods.** Bank transfer, card, local payment apps. If card fees are passed on, check that local rules allow surcharging.

## Wording that works

Plain, short, specific. Hypothetical examples to adapt:

```text
Payment terms: 50% deposit before work starts. Balance due 14 days after the final files are delivered.

Payment is due within 14 days of the invoice date. Please quote the invoice number as the payment reference.

Invoices not paid by the due date may incur [late fee or interest as agreed in clause X / as allowed by law].
```

Do not fill the late fee number in for the user. They choose it after checking what is lawful and fair for their market.

## Where each piece goes

- **Contract or accepted quote:** all terms, the deposit, milestones, late fee clause, what happens if payment stops (for example, work pauses).
- **Invoice:** the due date as a date, the short terms line, payment details, the reference to quote.
- **Reminder emails:** a reminder of the agreed terms, never new ones.

## Check before finishing

Read the chosen terms against the seller's cash calendar: when do they get paid, and what do they owe before then? Then confirm the wording with the user. The agent does not send terms to a client or change them in a contract without the user's approval.
