---
name: payment-reminder-sequence
description: Writes a schedule of polite, firm payment reminder emails from before the due date to a few weeks after it, with subject lines, timing, the tone for each step and what to check before every send. Use when someone asks "how do I remind a client to pay", "payment reminder email", "friendly reminder invoice", "overdue invoice email template", "invoice is overdue what do I write", "polite way to ask for payment" or wants automatic invoice reminders set up.
license: MIT
---

# Payment Reminder Emails for Unpaid Invoices

Many late invoices are not refusals. The invoice went to the wrong inbox, is waiting for one approval, or was forgotten. A short, calm series of reminders sorts out many of them. The tone moves from helpful to firm, never to rude, and each message makes paying easy. This skill plans the sequence and drafts each message for the user to approve.

## Before any reminder

Check these every time. A reminder about an invoice that was already paid, or never received, costs goodwill.

- The invoice is still unpaid: check the bank and the payment platform, not only the invoicing tool.
- The invoice reached the right person. Confirm the address it went to and whether the client needs it sent to an accounts inbox.
- It had everything the client needs to pay: PO number, correct entity, bank details.
- No dispute is open. If the client raised a problem, use the invoice-dispute-resolution skill instead.
- The contract terms, so the reminders quote them correctly.

## A typical schedule

Days are counted from the due date. Adjust to the user's terms and relationship; this is a starting shape, not a rule.

| When | Step | Tone |
| --- | --- | --- |
| 3 to 5 days before | Heads-up | Helpful: "due on Tuesday" |
| Due date or next day | Due today or just passed | Neutral, factual |
| About 7 days after | First overdue reminder | Polite, asks if anything is blocking |
| About 14 days after | Second reminder | Firmer, asks for a payment date |
| About 21 to 30 days after | Final reminder before escalation | Clear about the next step |

After the last step, stop emailing and move to the overdue-invoice-escalation skill. More of the same email does not work.

## Draft messages

Hypothetical names and numbers. Each message names the invoice, the amount, the due date and how to pay, and attaches the invoice again.

**Before due**

```text
Subject: INV-2026-0042 due Tuesday 17 March

Hi Sana, a quick note that invoice INV-2026-0042 for 880.00 USD is due on Tuesday, 17 March. I have attached it again in case it helps. Payment details are on page one. Thanks!
```

**Just overdue**

```text
Subject: INV-2026-0042 now due

Hi Sana, invoice INV-2026-0042 for 880.00 USD was due yesterday. If it is already on its way, thank you and please ignore this. If it is waiting on anything from me, let me know and I will sort it today.
```

**Second overdue**

```text
Subject: Overdue: INV-2026-0042, 880.00 USD

Hi Sana, INV-2026-0042 is now 14 days overdue. Could you tell me the date it will be paid? If it is stuck in approval, I am happy to send it to whoever handles payments.
```

**Final reminder**

```text
Subject: Final reminder: INV-2026-0042, 21 days overdue

Hi Sana, INV-2026-0042 for 880.00 USD is 21 days overdue and I have not heard back. Under our agreement, [next step from the contract, for example work pauses on open tasks / late fees apply]. Please arrange payment by [date] or call me on [number] so we can agree a plan.
```

Only state a consequence that the contract allows and the user will really take. An empty threat weakens every later message.

## Tone rules

- Use the invoice number in the subject line. Payables teams search by it.
- One ask per message: pay, or tell me the date.
- No guilt, sarcasm or capital letters. Assume an honest delay until shown otherwise.
- Copy the accounts contact if the client has one, but do not go over the contact's head at the first reminder.
- A phone call after the second reminder often works better than a third email.

## Automation

Many invoicing tools send reminders on a schedule. Before turning them on, confirm with the user that the tool checks payment status first, that partial payments stop or change the reminder, and that the wording matches the drafts above. Automatic messages go out in the user's name, so they need the user's explicit OK.

## Each send

Before each message: recheck payment status, recheck the date maths (count days from the due date, and check the weekday matches the date in the text), and show the user the exact text. If the client paid part of the invoice, the next reminder names the remaining balance, not the original total. If the due date fell on a weekend or a bank holiday, allow for the next working day before calling it overdue. Send only after the user approves, and log the date and step in the receivables list.
