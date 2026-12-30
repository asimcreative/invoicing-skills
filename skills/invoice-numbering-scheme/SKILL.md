---
name: invoice-numbering-scheme
description: Sets up an invoice numbering scheme that stays unique, sequential and easy to audit, with prefixes, yearly resets, a separate series for credit notes and a plan for gaps, voided numbers and moving to new software. Use when someone asks "how should I number my invoices", "invoice number format", "invoice number example", "can I restart invoice numbers each year", "I skipped an invoice number" or is moving invoices between tools.
license: MIT
---

# Invoice Numbering Scheme and Number Format

The invoice number is the key every other record hangs on: the payment reference, the client's approval workflow, the books and a tax audit. A good scheme is boring. Each number is used once, they run in order, and anyone can find the document behind any number. This skill designs that scheme and fixes the usual messes.

## What the rules usually require

Many tax authorities expect invoice numbers to be unique and to follow a sequence, and some say how series may be split. The details are national. Before setting a scheme, ask the user which country they invoice from and tell them to check the tax authority's invoicing guidance. Do not state a national rule from memory.

Things that hold almost everywhere as good practice:

- One number, one document, forever. Never reuse a number, even for a cancelled invoice.
- No silent gaps. If a number is skipped or voided, record why.
- Credit notes get their own numbers, usually in their own series.
- The number on the invoice, in the books and in the payment reference are the same string.

## Choose a format

```text
INV-2026-0042        prefix, year, running number within the year
2026-0042            year and running number, no prefix
A-0042 / B-0017      separate series per business line or entity, if local rules allow
CN-2026-0003         credit note series
```

Decide these points with the user:

1. **Prefix.** Short and fixed. A prefix helps tell invoices from quotes (`Q-`) and credit notes (`CN-`).
2. **Year reset or not.** Resetting each year keeps numbers short. Not resetting is simpler. If resetting, the year must be part of the number so `0001` never repeats.
3. **Padding.** Four digits covers most small businesses for a year; pick a width that will not overflow.
4. **Series.** Use more than one series only for a real reason, such as two legal entities or two shop locations. Every extra series is another sequence to keep unbroken.
5. **Client codes in the number.** Avoid them. Clients change names, and the number then carries wrong data. Keep the client in its own field.

## Traps

- **Starting at 0001 looks new.** Some sellers start higher. That is fine for a fresh series, but do not jump numbers mid-series to look bigger; it creates unexplained gaps.
- **Drafts that take numbers.** Some tools assign the number when a draft is created. Deleted drafts then leave holes. Prefer tools that number on issue, or void rather than delete.
- **Two people issuing at once.** With a spreadsheet, two people can take the same number. Use one owner of the sequence or software that locks it.
- **Quotes turned into invoices.** The invoice needs an invoice number, not the quote number. Put the quote number in the reference field.
- **Re-issuing after a mistake.** A corrected invoice gets a credit note against the old number and a new invoice number. Do not issue "INV-0042 v2" unless local rules accept it.

## Moving to new software

1. Export every issued invoice and credit note from the old tool with numbers, dates, clients and totals.
2. Note the last number used in each series.
3. Set the new tool to continue from the next number, or start a new series with a new prefix and record the switch date.
4. Keep the old records readable for as long as local record-keeping rules require. Ask the user to check that period.
5. Test with one invoice before issuing in bulk.

## Fixing a gap that already happened

Ask the user to list the missing numbers. For each one, find out what happened: draft deleted, invoice voided before sending, or issued and lost. Write a short note in the records: the number, the date, the reason and who confirmed it. If an issued invoice is missing, find the copy from the sent email or the client. Do not fill old gaps by issuing new invoices with old numbers and old dates.

## Check the result

Sort all issued documents by number. Each series should run with no repeats, and every gap should have a note. Confirm with the user before the agent changes numbering settings in any invoicing tool, because the change affects every future invoice.
