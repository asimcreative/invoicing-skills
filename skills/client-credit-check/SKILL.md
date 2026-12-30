---
name: client-credit-check
description: Decides how much credit to give a new or existing client before work starts, using lawful checks on who they are, their payment history and the size of the job, then sets a credit limit, a deposit rule and a review trigger. Use when someone asks "should I give this client 30 days", "how to check if a client will pay", "customer credit check", "credit limit for a customer", "new client wants payment terms", "is this client legit" or is about to start a large job for an unknown business.
license: MIT
---

# Client Credit Check Before Giving Payment Terms

Every invoice with payment terms is a short loan to the client. A seller who checks nothing lends to anyone. This skill sizes that loan: it checks the client exists and is who they say, looks at what can lawfully be learned about how they pay, and sets limits that match the risk. It uses only checks the user is allowed to make, and personal data about individuals is handled under the privacy law where the user works.

## Decide how much checking the job needs

Effort should match exposure. Exposure is the most the client could owe at one time: unbilled work plus open invoices.

| Exposure for this user | Reasonable checks |
| --- | --- |
| Small, relative to monthly income | Identity check, deposit or short terms |
| Medium | Identity, public company records, references or trade history |
| Large | All of the above, a credit report where lawful, a written credit limit, staged billing |

What counts as small or large depends on the user's business. Ask them: "What unpaid amount would hurt?"

## Identity and existence

- Get the full legal name, registration number where the country has one, and registered address. Check them in the official company register for that country, where one exists and is public.
- Confirm the contact person works there: a company email domain, a call through the main number, or a meeting.
- Check the billing entity is the one that signs the contract. Payment from a different entity complicates collection.
- Watch for warning signs: urgency to start without a contract, a request to ship goods to an unrelated address, refusal of any deposit on a large first order, free email addresses for a large company, or pressure to change normal terms. These do not prove fraud, but they justify a deposit or payment in advance.

## Payment behaviour

- **The user's own history** with the client is the best evidence. Pull past invoices: average days to pay, any disputes, any partial payments.
- **Trade references:** ask the client for two suppliers who give them terms, and ask those suppliers how promptly they are paid. Get the client's permission first.
- **Credit reports:** commercial credit agencies exist in many countries. Using them, especially on sole traders and individuals, may need a lawful basis or consent. Ask the user to check the local rules and the agency's terms.
- **Public records:** in some countries, court judgments or insolvency notices are published. Check only official sources.

Do not scrape social media profiles or gather personal data the user has no business need for.

## Set the terms

Turn the findings into a written rule for this client:

```text
Client:            Beta Co (registration number [x], checked [date] in [register])
Credit limit:      3,000 open at any time (hypothetical)
Terms:             50% deposit on each project; balance 14 days
Review:            after the first three invoices, or if any invoice is 15+ days late
Stop rule:         no new work starts while any invoice is over 30 days overdue
```

- A credit limit is a ceiling on unbilled work plus open invoices. When the next piece of work would cross it, ask for payment of open invoices or a deposit first.
- Offer better terms as the client earns them. Starting strict and relaxing is easier than the reverse.
- Large companies may refuse deposits. In that case, staged billing and a clear PO protect the user.

## Explaining it to the client

Hypothetical wording for the user to approve:

```text
For new projects of this size, we take a 50% deposit before starting, with the balance due 14 days after delivery. After the first few projects we are happy to review terms.
```

Framed as standard policy that applies to every new client, a deposit is easier to accept than one that sounds like a judgement on this client.

## Record and revisit

Keep the check date, what was checked, the limit and the reason in the client file. Revisit at the review trigger. The agent recommends; the user sets the limit and tells the client. Any credit report request or reference contact happens only with the user's approval.
