---
name: milestone-deposit-billing
description: Plans and issues staged invoices for projects, with a deposit, milestone payments tied to deliverables a client can sign off, a running total of what is billed and paid, and the final balance invoice. Use when someone asks "how do I bill a big project in stages", "deposit invoice", "milestone payment schedule", "progress billing", "invoice 50 percent up front", "final balance invoice" or needs to track how much of a project has been billed.
license: MIT
---

# Milestone and Deposit Billing for Projects

Long projects should not be billed in one invoice at the end. Staged billing keeps cash coming in, limits how much the seller can lose if the client stops paying, and gives both sides a clear point to agree that a stage is done. This skill builds the billing schedule, writes each stage invoice and keeps the running tally straight.

## Set up the schedule first

Agree the schedule before work starts and put it in the contract or accepted quote. Ask the user for:

- The total project price and currency.
- The stages, each with a deliverable that can be checked. "Wireframes approved" works. "Phase 2 progress" invites argument.
- How each stage is accepted: written sign-off, a set number of days with no objections, or delivery.
- The share or fixed amount for each stage.
- Whether the deposit is refundable, and in what cases. This is a contract question, so suggest legal advice for large sums.
- Tax: in some countries tax becomes due when a deposit is received, not when the work is finished. Ask the user to check with their tax authority or accountant.

Front-load where the seller spends money early. If materials or subcontractors are paid in week one, the deposit should cover them.

## Example schedule

Hypothetical project of 10,000, four stages.

```text
Stage  Trigger                                 Share   Amount    Due
D      Contract signed                         30%     3,000     before work starts
M1     Design approved in writing              25%     2,500     14 days after approval
M2     Build delivered to staging site         25%     2,500     14 days after delivery
F      Launch, or 10 days after handover       20%     2,000     14 days after trigger
                                               100%    10,000
```

A final stage tied to "launch" can stall if the client delays launching. Add a fallback date, as in the row above.

## Writing each stage invoice

Each stage invoice is a normal invoice with its own number. Add a project summary block so the client sees where they stand:

```text
Project: Website rebuild (contract C-2026-07), total 10,000.00

This invoice:  M1, design approved 4 May 2026            2,500.00
Billed before: D (INV-2026-0031)                          3,000.00
Billed to date including this invoice                     5,500.00
Paid to date                                              3,000.00
Remaining to bill after this invoice                      4,500.00
```

The final invoice bills only what is left: the last stage plus any approved changes. If it shows the full project total for context, it must also list every earlier stage invoice as already billed, so the amount due is not the whole price again. A deposit can be handled as its own invoice (as above) or as an advance payment credited against a final invoice for the full price. The two methods lay out differently and can change when tax is due, so ask the user which one their accountant uses and stick to it.

## Changes during the project

- Extra work agreed during the project goes on its own line or its own invoice, labelled with the change request reference. Do not quietly fold it into a milestone.
- If scope shrinks, agree the new total in writing first, then adjust the remaining stages.
- If the client delays sign-off past the agreed period, follow what the contract says. If it says nothing, the user should raise it with the client before billing as if accepted.

## Traps

- Stages with no clear acceptance test. Payment then waits for a feeling.
- A deposit invoice that does not say what it is. Label it "Deposit for project X, per contract C-..., credited toward the total".
- Losing track across invoices. Keep the summary block on every stage invoice and a one-line row per stage in the receivables list.
- Starting the next stage while the previous invoice is overdue. That is a business choice, but name it. Many sellers pause work; the contract should say so.

## Check the tally

Billed to date must never exceed the contract total plus approved changes. Paid plus outstanding must equal billed. Show the user the full schedule with status per stage, and get their OK before any stage invoice goes to the client.
