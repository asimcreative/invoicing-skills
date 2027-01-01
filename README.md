# Invoicing Skills: 18 agent skills for writing invoices, chasing late payments and managing accounts receivable as a freelancer or small business

**Invoicing Skills is a free, open-source collection of 18 agent skills for creating invoices, setting payment terms, sending payment reminder emails, correcting invoices with credit notes and managing accounts receivable. Each skill is a SKILL.md file that tells an AI agent what to ask, the order of work, the common traps and what to check before anything goes to a client. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/invoicing-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/invoicing-skills/actions/workflows/ci.yml) [![Skills: 18](https://img.shields.io/badge/skills-18-0c6b4e.svg)](#all-18-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/invoicing-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

> **Note:** These skills are for education and process. They are not legal, tax or accounting advice. Invoice, tax and debt recovery rules differ by country and change over time, so check the official source and confirm with a qualified accountant or lawyer where it matters.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/invoicing-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/invoicing-skills --skill invoice-writer
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/invoicing-skills
/plugin install invoicing-skills@invoicing-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 18 skills

| Skill | What it does |
| --- | --- |
| [bad-debt-write-off](skills/bad-debt-write-off/SKILL.md) | Decides when an unpaid invoice should be written off as a bad debt, lists the evidence to keep, outlines how the write-off is usually recorded and prepares the tax questions for an accountant, such as reclaiming VAT, GST or sales tax already paid. |
| [client-credit-check](skills/client-credit-check/SKILL.md) | Decides how much credit to give a new or existing client before work starts, using lawful checks on who they are, their payment history and the size of the job, then sets a credit limit, a deposit rule and a review trigger. |
| [credit-note-corrections](skills/credit-note-corrections/SKILL.md) | Fixes an invoice that was already sent, using a credit note and, where needed, a new invoice, so the numbers, tax and books stay consistent. |
| [customer-payment-matching](skills/customer-payment-matching/SKILL.md) | Matches money received from clients to the invoices it pays, including partial payments, one payment covering several invoices, overpayments, short payments, payments with no reference and payments from a different company name, then checks the batch adds up. |
| [foreign-currency-invoicing](skills/foreign-currency-invoicing/SKILL.md) | Prepares invoices for clients in other countries: choosing the invoice currency, giving bank details that work across borders, agreeing who pays transfer fees, recording exchange rates and handling a payment that arrives short. |
| [invoice-dispute-resolution](skills/invoice-dispute-resolution/SKILL.md) | Handles a client who questions or refuses part of an invoice: pins down the exact objection, checks it against the contract and evidence, separates the disputed amount from the part to pay now, and drafts a calm reply and a written settlement. |
| [invoice-numbering-scheme](skills/invoice-numbering-scheme/SKILL.md) | Sets up an invoice numbering scheme that stays unique, sequential and easy to audit, with prefixes, yearly resets, a separate series for credit notes and a plan for gaps, voided numbers and moving to new software. |
| [invoice-tax-lines-check](skills/invoice-tax-lines-check/SKILL.md) | Checks the sales tax, VAT or GST shown on an invoice against the questions that decide it, such as registration, where the buyer is, business or consumer, mixed rates, exemptions and reverse charge wording, checks the tax arithmetic, then lists what the user must confirm with their tax authority or accountant. |
| [invoice-writer](skills/invoice-writer/SKILL.md) | Builds a clear, complete invoice from the job details, with the right seller and buyer details, a unique number, dates, line items a client can check, tax shown correctly and payment instructions that leave no room for doubt. |
| [milestone-deposit-billing](skills/milestone-deposit-billing/SKILL.md) | Plans and issues staged invoices for projects, with a deposit, milestone payments tied to deliverables a client can sign off, a running total of what is billed and paid, and the final balance invoice. |
| [overdue-invoice-escalation](skills/overdue-invoice-escalation/SKILL.md) | Guides what to do when reminders have failed and an invoice is well overdue, from a direct call and a payment plan to pausing work, late charges allowed by the contract or law, a formal demand letter and the choice between collections, small claims and writing it off. |
| [payment-redirection-fraud-check](skills/payment-redirection-fraud-check/SKILL.md) | Protects a business and its clients from invoice fraud where someone fakes a change of bank details or sends a lookalike invoice, with a safe process for changing your own bank details, warning text for invoices, checks for suspicious payment requests and the first steps if money went to the wrong account. |
| [payment-reminder-sequence](skills/payment-reminder-sequence/SKILL.md) | Writes a schedule of polite, firm payment reminder emails from before the due date to a few weeks after it, with subject lines, timing, the tone for each step and what to check before every send. |
| [payment-terms-chooser](skills/payment-terms-chooser/SKILL.md) | Helps a seller pick and word payment terms that protect cash flow and that the client will accept, covering due dates, net days, deposits, early payment discounts, late fees, accepted methods and what goes in the contract versus the invoice. |
| [receivables-aging-report](skills/receivables-aging-report/SKILL.md) | Builds and reads an accounts receivable list with aging buckets, shows who owes what and for how long, works out days sales outstanding, and turns the list into a weekly chasing plan. |
| [retainer-recurring-invoicing](skills/retainer-recurring-invoicing/SKILL.md) | Sets up monthly or other recurring invoices for retainers, subscriptions and support plans, including billing in advance or arrears, proration for partial months, unused hours, overage, price changes and pausing or ending the plan. |
| [statement-of-account](skills/statement-of-account/SKILL.md) | Produces a customer statement of account that lists every invoice, credit note and payment for one client over a period, with an opening balance, a running balance and an aging line, so the client can reconcile it against their own records. |
| [supplier-setup-for-large-clients](skills/supplier-setup-for-large-clients/SKILL.md) | Gets a seller set up to be paid by a large company or public body, covering supplier registration forms, tax and bank verification documents, purchase orders, invoice portals, approval chains and payment runs, so the first invoice is not stuck for weeks. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| I finished a job and need to send my first invoice, but I do not know what to put on it | [invoice-writer](skills/invoice-writer/SKILL.md) |
| My client is two weeks late and I want a polite reminder email that still gets me paid | [payment-reminder-sequence](skills/payment-reminder-sequence/SKILL.md) |
| I sent an invoice with the wrong amount and need to fix it properly | [credit-note-corrections](skills/credit-note-corrections/SKILL.md) |
| I have no idea who owes me what or how late they are | [receivables-aging-report](skills/receivables-aging-report/SKILL.md) |
| The client has ignored every reminder for two months and will not pay | [overdue-invoice-escalation](skills/overdue-invoice-escalation/SKILL.md) |
| A client got an email saying my bank details changed and I never sent it | [payment-redirection-fraud-check](skills/payment-redirection-fraud-check/SKILL.md) |

## Who it is for

For freelancers, small business owners, office managers and bookkeepers who send invoices and need to get paid on time. You get invoice layouts, numbering rules, payment terms wording, reminder emails, dispute replies, aging reports, payment matching steps and fraud checks, written so a beginner can follow them and an experienced finance person would sign off on them. The agent drafts and checks; you approve every message and every change to your records.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the invoice-writer skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### What should an invoice include?

At least a unique invoice number, the invoice date, the seller's and buyer's names and addresses, clear line items with quantities and prices, the total and currency, a due date and payment details. A tax invoice often needs more, such as tax numbers and the rate and amount of tax, and the exact list depends on the country, so check your tax authority's guidance.

### How do I correct an invoice I already sent?

Do not edit or delete the sent invoice. Issue a credit note that reverses all or part of it, then a new invoice with a new number if needed, so your books and the client's stay consistent. Local correction rules differ, so check with an accountant.

### What does Net 30 mean on an invoice?

It means payment is due within 30 days of the invoice date. Writing the actual due date on the invoice avoids arguments about when the 30 days started.

### How do I politely ask a client to pay an overdue invoice?

Send a short email that names the invoice number, amount and due date, attaches the invoice again and asks whether anything is blocking payment. Follow up about once a week, then call, and only mention a consequence that your contract allows and you will really take.

### Can I charge a late fee on an overdue invoice?

Usually only if the client agreed to it in the contract or the law gives you that right. Some countries give businesses statutory interest on late business payments, while consumer debts often have stricter limits, so check the rules where you and the client are.

### What is an accounts receivable aging report?

It is a list of unpaid invoices grouped by how long they are past due, such as current, 1 to 30, 31 to 60, 61 to 90 and over 90 days. It shows where cash is stuck and which clients to contact first.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/invoicing-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
