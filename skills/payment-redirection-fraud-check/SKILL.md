---
name: payment-redirection-fraud-check
description: Protects a business and its clients from invoice fraud where someone fakes a change of bank details or sends a lookalike invoice, with a safe process for changing your own bank details, warning text for invoices, checks for suspicious payment requests and the first steps if money went to the wrong account. Use when someone asks "client got an email saying our bank details changed", "fake invoice scam", "invoice fraud", "business email compromise", "how to safely change bank details on invoices", "supplier changed account number" or "we paid a fraudulent invoice".
license: MIT
---

# Invoice Fraud and Fake Bank Detail Change Check

In this fraud, a criminal sends an email that looks like it comes from a real seller, often from a hacked mailbox or a lookalike address, saying the bank details have changed. The client pays the new account, and the money is gone. The real seller is still unpaid, and both sides lose trust. The defence is a simple rule both sides follow: bank details are never changed on the strength of an email alone. This skill sets up that rule, checks suspicious requests and lists first steps if it already happened. It is purely defensive.

## Protect your clients from fake requests in your name

1. **Say it on every invoice.** Hypothetical wording to adapt:

```text
Our bank details will not change by email. If you receive a message asking you to pay a different account, please call us on the number in our contract before paying.
```

2. **Agree a verification channel** with each regular client: a phone number from the contract, not from an email signature.
3. **Secure the mailbox.** Turn on multi-factor sign-in for the email account that sends invoices, review mail forwarding rules, and check for sign-ins from places the user does not recognise. Hacked mailboxes are a common source of these attacks.
4. **Send invoices in a consistent way:** same sender address, same format, same tool. Clients spot oddities more easily when the pattern never changes.

## Changing your own bank details safely

When the user really does change bank account:

1. Tell each client by more than one channel: email plus a phone call, or a letter on official paper.
2. Ask them to confirm the change by calling the known number, not by replying to the email.
3. Keep the old account open for a while if possible, so payments in transit are not lost.
4. For a large client, offer to receive a small test payment first, then confirm by phone that it arrived before they send the full amount. Otherwise confirm the first payment to the new account by phone.
5. Record the date each client confirmed the new details.

The agent may draft these messages but sends nothing without the user's approval.

## Checking a request someone sent you

When the user receives a request to pay a new account, or an invoice that looks unusual, check:

| Signal | Why it matters |
| --- | --- |
| Sender address differs slightly from the usual one | Lookalike domains swap or add characters |
| New bank account, or a bank in a different country | The core of the fraud |
| Urgency, secrecy, or "the director is unavailable" | Pressure to skip checks |
| Different invoice layout, fonts or numbering | Faked from a real invoice |
| Reply-to address differs from the sender | Replies go to the criminal |
| Invoice for a job never ordered | Some fraud relies on busy payables teams |

None of these alone proves fraud. Any of them is a reason to verify by phone, on a number the user already holds, before paying. Never use the phone number, link or contact named in the suspicious message itself, because the criminal controls those. Some countries have a payee name check that warns when the account name does not match; ask the bank whether one applies, and treat a mismatch warning as a stop sign. A real supplier will not mind the call.

## If money has already gone to the wrong account

Speed matters. Tell the user to:

1. Contact their own bank at once, by phone, and ask them to try to recall or freeze the payment. Banks have processes for this, and the chance of recovery drops quickly.
2. Report it to the police or the national fraud reporting service where they are. Ask the user to find the official channel for their country.
3. Tell the real supplier or client by phone, so they can secure their mailbox and warn others.
4. Keep everything: emails with full headers, the fake invoice, payment confirmations.
5. Check their own mailbox for compromise and change passwords, from a clean device.
6. Speak to their insurer, if they hold cover that may apply, and to a lawyer about who bears the loss.

The agent does not contact banks, police or the other party on the user's behalf unless the user asks it to and approves the message.

## Process check

Once a year, or after any staff change in finance: confirm the invoice wording is in place, multi-factor sign-in is on, each client's verified phone number is recorded, and anyone who pays invoices knows the rule that bank detail changes need a call-back.
