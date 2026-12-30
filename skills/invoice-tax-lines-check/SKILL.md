---
name: invoice-tax-lines-check
description: Checks the sales tax, VAT or GST shown on an invoice against the questions that decide it, such as registration, where the buyer is, business or consumer, mixed rates, exemptions and reverse charge wording, checks the tax arithmetic, then lists what the user must confirm with their tax authority or accountant. Use when someone asks "do I charge VAT on this invoice", "how to show GST on an invoice", "reverse charge wording", "tax on invoice for a foreign client", "how to calculate VAT from a gross price" or "is my invoice tax correct".
license: MIT
---

# Check VAT, GST and Sales Tax on an Invoice

Tax on an invoice is where a small error becomes someone else's problem: the client cannot reclaim it, or the seller owes tax they never collected. Rates, thresholds and wording are set by each country, and sometimes by state or province, and they change. This skill does not decide the tax. It works through the facts that decide it, checks the arithmetic, and produces a list of questions for the official source or an accountant. Never state a rate, threshold or legal phrase from memory.

## The deciding questions

Work through these in order and write down each answer.

1. **Is the seller registered** for sales tax, VAT or GST where they are? If not, they usually must not show tax on the invoice. Ask if they are near a registration threshold; crossing it can bring duties from a set date.
2. **What is being sold:** goods, services, digital services, or a mix? Rules often differ by type.
3. **Where is the buyer,** and where is the supply treated as taking place? For services across borders this is often not where the seller is.
4. **Is the buyer a business or a consumer?** Many systems treat business-to-business cross-border sales differently, for example by moving the duty to account for tax to the buyer (often called reverse charge). Ask whether the buyer gave a valid tax number, and whether it can be checked in an official register.
5. **Which rate applies to each line?** Some items may be at a reduced rate, zero-rated or exempt. These are different things in many systems, and each may need its own wording.
6. **Is there a required phrase** for no tax, zero rate, exemption or reverse charge? Some countries specify the wording or a legal reference.
7. **What currency must tax be shown in?** Some systems require the tax amount in the local currency even when the invoice is in another one.

## Arithmetic checks

```text
For each tax rate on the invoice:
  taxable_base(rate) = sum of line totals at that rate, after line discounts
  tax(rate)          = taxable_base(rate) x rate, rounded as local rules say
total = sum of all line totals + sum of all tax amounts
```

- Tax is on the base after discounts, not before, unless local rules say otherwise.
- Round per line or per rate as the local rules or the tool require, and do it the same way on every invoice. Show the base and the tax amount for each rate.
- If prices were quoted as tax-inclusive, back the tax out: `tax = gross x rate / (1 + rate)`. With a hypothetical 20% rate and a gross of 120, tax is 120 x 0.20 / 1.20 = 20.

## Fields that often must appear on a tax invoice

Lists differ by country, so treat this as a checklist of things to confirm, not a legal list: the words "tax invoice" or similar, the seller's tax number, the buyer's tax number for business sales, the date of supply if different from the invoice date, the rate and amount for each rate, the tax total, and any required wording for zero rate, exemption or reverse charge.

## Output format

Give the user a short report:

```text
Invoice INV-2026-0042
Facts:     seller registered in [country]; buyer is a business in [country]; services; buyer tax number given
Arithmetic: base 880.00 at [rate], tax [amount], total [amount]  -> adds up / does not add up
Wording:   invoice shows "[phrase]"
To confirm with tax authority or accountant:
  - whether this service is taxed where the seller is or where the buyer is
  - the exact wording required for [reverse charge / exemption]
  - whether the buyer's tax number must be verified, and how
```

## Where people go wrong

- Charging tax before registering, or not charging it after registering.
- Applying the seller's home rate to a foreign buyer without checking place-of-supply rules.
- Leaving out the buyer's tax number on a business sale where it matters for the treatment.
- Writing "tax exempt" when the item is zero-rated, or the other way round.
- One tax line for an invoice with lines at two rates.
- Rounding tax on the total when the system rounds per line, so the client's books show a different figure.

## Stop and refer

If any of the deciding questions has no clear answer, say so and tell the user to check the official tax authority website for their country or speak to a qualified accountant before sending. The agent does not file returns, register for tax or submit anything to a tax authority.
