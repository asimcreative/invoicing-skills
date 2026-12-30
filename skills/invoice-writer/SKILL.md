---
name: invoice-writer
description: Builds a clear, complete invoice from the job details, with the right seller and buyer details, a unique number, dates, line items a client can check, tax shown correctly and payment instructions that leave no room for doubt. Use when someone says "make an invoice", "create an invoice for a client", "invoice template", "invoice example for freelancers", "what should an invoice include", "bill my client" or pastes work details and wants an invoice ready to send.
license: MIT
---

# Invoice Writer for a Complete, Payable Invoice

An invoice is a request for money and, in many countries, a tax record. A clear one gets paid faster because the person who approves it can check every line without writing back. This skill turns the job details into an invoice that a client's accounts team can approve on first read. The agent drafts the invoice. It does not send it, and it does not decide tax treatment on its own.

## Find out first

Ask for anything missing. Guessing a field is how invoices bounce back from accounts departments.

- **Seller:** legal or trading name, address, contact email, and any registration or tax number the seller holds.
- **Buyer:** the legal name of the paying company (not just the contact person), billing address, and any tax number they gave. Ask if the client gave a purchase order (PO) number or a supplier reference.
- **Work:** what was delivered, quantities, unit prices, and the period or date of supply.
- **Agreement:** the quote, contract or email that set the price and the payment terms. The invoice should match it.
- **Tax:** whether the seller is registered for sales tax, VAT or GST, and where both parties are. If unsure, use the invoice-tax-lines-check skill before finishing.
- **Payment:** how the seller wants to be paid, and the currency.
- **Country of the seller:** invoice content rules are set by local law and tax authorities, and they differ. Tell the user to check the official tax authority guidance for their country.

## The fields, top to bottom

```text
INVOICE                                   (or "TAX INVOICE" where local rules require it)
Invoice number:     INV-2026-0042
Invoice date:       the date it is issued
Supply date:        when the work was done or goods delivered, if different
Due date:           a real date, not only "Net 30"
PO / reference:     the client's number, exactly as they gave it

From:               seller name, address, email, tax or registration number
Bill to:            client legal name, billing address, tax number if given
Attention:          the person or team who approves it

Line items:         description | qty | unit | unit price | line total
Subtotal
Discount            (if any, shown as its own line)
Tax                 rate and amount per rate, or the wording for no tax
Total due           with the currency code, for example USD or EUR

Payment details:    method, account name, account details, reference to quote
Terms:              short payment terms and any late payment clause agreed in the contract
Notes:              thank you line, contact for questions
```

## Writing line items people can approve

- Describe the outcome, not only the activity. "Homepage redesign, 3 rounds of revisions, delivered 12 March" beats "Design work".
- Use the same names the quote or contract used. An approver compares the two side by side.
- Show quantity and rate for time-based work: "18.5 hours at 40.00". Round the way the contract says, and keep the same rounding on every invoice.
- Put expenses on separate lines. If the contract says expenses are passed through at cost, attach receipts.
- One invoice per PO when the client uses POs. Mixing two POs on one invoice often stalls payment.
- Keep the total in one currency. Do not mix currencies on one invoice.

## Worked example

Hypothetical numbers. Contract: logo design for a fixed 600, plus brand guide at 35 per hour, payment in 14 days, seller not registered for sales tax.

```text
Invoice number: INV-2026-0042      Invoice date: 3 March 2026      Due date: 17 March 2026
PO: 7781-A

1  Logo design, final files in SVG and PNG (fixed fee per quote Q-118)   1  x 600.00 =  600.00
2  Brand guide, 12 pages, delivered 28 Feb                                8 h x 35.00 =  280.00
                                                                         Subtotal      880.00
                                                                         No tax charged: seller not registered for sales tax
                                                                         Total due     880.00 USD
Pay by bank transfer to: account name, account number, bank. Reference: INV-2026-0042
```

The wording for "no tax charged" is not free text in every country. Some require a set phrase or a legal reference. Avoid a line that reads "Tax 0.00" or "VAT 0%" when the seller is not registered: it can look like a zero-rated sale, which is a different thing. Ask the user to check the wording for their country.

## Common mistakes

- Billing the contact person instead of the company that pays. Some clients reject invoices with the wrong entity name.
- No due date, or "due upon receipt" when the contract says otherwise.
- Reusing an invoice number, or editing an invoice after sending it. Use the credit-note-corrections skill to fix a sent invoice.
- Bank details in an image only. Accounts teams copy and paste; give them text.
- Missing the PO number. Many large companies cannot pay an invoice without it.
- Totals that do not add up after rounding. Recalculate every line and the total before handing it over.

## Before handing it over

Check that every line total equals quantity times price, the subtotal equals the sum, tax is computed on the right base, and the total matches what the contract leads the client to expect. Read the invoice once as the client's approver would. Then give the draft to the user and ask them to confirm the details and tax wording before anything is sent. Sending is the user's action, or the agent's only after an explicit OK.
