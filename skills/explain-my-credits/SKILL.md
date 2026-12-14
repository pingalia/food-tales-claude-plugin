---
name: explain-my-credits
description: Explain the signed-in user's Food Tales credit usage, charges and bills with the Food Tales account tools. Use when the user asks how many Food Tales credits they have used or have left, where their credits went, why a call cost what it did, or about their Food Tales plan, invoices or billing.
---

# Explain my Food Tales credits

Answer from the user's own account data only. Every account tool is free and read-only.

## Pick the right tool

| The user asks | Call |
|---|---|
| How many credits used or left, plan, reset date, daily limit | `get_my_account_usage` |
| Where the credits went, by day, by endpoint or tool, or by API key | `get_my_credit_history` with `group_by` = `day`, `endpoint` or `key`, and `from_date` / `to_date` if they name a period |
| Why one call or charge cost what it did | `explain_credit_charge` with a `charge_id` from the history, or `time_utc` and `endpoint_contains` |
| Invoices, payments, plan changes | `get_my_billing_history` |

For "where did my credits go?", call `get_my_account_usage` first, then `get_my_credit_history`
grouped by `endpoint`.

## How to answer

1. Lead with the headline: credits used, credits left, and when the allowance resets.
2. Then a short table of the biggest uses (top 5 to 8 rows), largest first.
3. Point out anything unusual in plain words, such as one key or tool using most of the credits, or a
   repeated pattern that looks automated. Don't guess at causes the data doesn't show.
4. If some credits aren't itemized, say so plainly rather than spreading them across rows.
5. Show API keys only by the masked form the tools return (for example `…l0H6`). Never ask the user for
   a full key.

## Don'ts

- Don't quote prices or recommend a plan unless the user asks; point them to https://foodtales.ai/pricing.
- Don't promise refunds. If a charge looks wrong, offer to report it with the `report-a-problem` skill.
