---
name: supplier-setup-for-large-clients
description: Gets a seller set up to be paid by a large company or public body, covering supplier registration forms, tax and bank verification documents, purchase orders, invoice portals, approval chains and payment runs, so the first invoice is not stuck for weeks. Use when someone asks "client sent a vendor form", "how do I get set up as a supplier", "vendor onboarding", "invoice portal rejected my invoice", "what is a PO number and do I need one", "big company has not paid my first invoice" or "supplier onboarding".
license: MIT
---

# Supplier Onboarding, Purchase Orders and Invoice Portals

Large companies and public bodies pay through a process, not a person. Before they can pay a new seller, the seller must exist in their supplier system, the work must have a purchase order, and the invoice must match both. A first invoice sent before that is done often sits in a queue nobody watches. This skill gets the setup done in parallel with the work, so the first invoice is payable on day one.

## Ask the client contact at the start

Send these questions when the deal is agreed, not when the invoice is due. Hypothetical draft for the user to approve:

```text
To make sure invoicing goes smoothly, could you tell me:
1. Do you need me set up as a supplier first, and who in your team handles that?
2. Will there be a purchase order (PO) number for this work?
3. Where should invoices go: an accounts inbox, a supplier portal, or to you?
4. Which details must appear on the invoice for it to be approved?
5. When are your payment runs, and how long does approval usually take?
```

## Supplier registration

Forms vary, but often ask for:

- Legal name, registration number and address, matching the invoice exactly.
- Tax registration details and, for some cross-border work, a tax form about the seller's tax status. Ask the user to read the form's official instructions or ask an accountant; do not fill tax status on guesswork.
- Bank details, often with proof such as a bank letter or a statement header. Send these through the client's secure channel, and confirm by phone that the request is genuine before sending; see the payment-redirection-fraud-check skill.
- Insurance certificates, policies signed, or a code of conduct accepted.
- A contact for remittance advice, so the seller learns what was paid.

Keep a copy of everything submitted and the date. Supplier records sometimes need updating years later.

## Purchase orders

A PO is the client's internal approval to spend. Many large clients pay only invoices that quote a valid PO and do not exceed it.

- Get the PO before starting work where possible, and read it. Check the amount, the description, the billing entity and the terms printed on it. A PO can carry the client's own terms; flag any that conflict with the user's contract.
- One invoice per PO line or per PO, as the client requires.
- If the work grows, ask for the PO to be increased before billing over it. An invoice above the PO value is usually rejected.

## Invoice portals

Some clients require invoices to be uploaded to a portal or sent in an electronic format. In some countries, electronic invoicing to businesses or public bodies is required by law; the user should check the rules where they and the client are.

- Get portal access early and test it.
- Enter the PO number, amounts and tax exactly as on the invoice.
- Save the submission confirmation or reference.
- Rejections usually give a code or reason. Fix that exact thing and resubmit; do not send a second copy by email as well, or it may be paid twice or rejected as a duplicate.

## The approval chain

Typical path: the budget holder confirms the work was received, accounts payable matches the invoice to the PO and receipt, then it joins the next payment run. Ask the contact to confirm receipt in the system after delivery. A missing receipt confirmation is a frequent reason a matched invoice still does not pay, and the seller cannot fix it alone.

## When the first invoice is late

1. Check the portal or ask accounts payable for the invoice status, quoting the invoice and PO numbers.
2. Ask which step it is waiting on: supplier setup, receipt confirmation, PO match or approval.
3. Ask the contact to complete their step, politely, with the exact action needed.
4. Note the expected payment run date.

Then follow the payment-reminder-sequence skill if the date passes.

## Checklist before the first invoice

Supplier record active, bank details verified, PO in hand and big enough, invoice details match the supplier record exactly, delivery receipt confirmed, submission route known. The agent drafts forms and messages; the user reviews and submits them, and no bank or tax details are sent anywhere without the user's approval.
