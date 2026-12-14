# Food Tales for Claude

Food Tales is a curated catalog of dishes from cuisines around the world, including regional ones such
as Kerala, Sichuan or Oaxaca. Each dish has ingredients, a reference recipe, nutrition per serving and
diet and allergen data.

This plugin connects Claude to the Food Tales MCP server (`https://mcp.foodtales.ai/mcp`) and adds
skills for the most common jobs.

## What you can do

| Skill | Ask Claude things like |
|---|---|
| `check-a-dish` | "Is pad thai safe for a peanut allergy?" · "Find me a dairy-free Kerala dish" · "What can I use instead of paneer?" |
| `plan-my-week` | "Plan five vegetarian Thai dinners for two, and make the grocery list" |
| `explain-my-credits` | "How many Food Tales credits have I used this month, and where did they go?" · "Why did that call cost 4 credits?" |
| `report-a-problem` | "The nutrition endpoint keeps returning 500, tell Food Tales" · "Any update on my ticket?" |

## Tools

The server provides 16 tools:

- **Catalog (use credits):** `search_dishes`, `get_dish_details`, `check_dietary_compatibility`,
  `get_ingredient_substitutions`, `get_nutrition`, `generate_meal_plan`, `make_grocery_list`,
  `analyze_menu`
- **Your account (free, read-only):** `get_my_account_usage`, `get_my_credit_history`,
  `explain_credit_charge`, `get_my_billing_history`
- **Support (free):** `list_my_support_tickets`, `get_support_ticket`, `open_support_ticket` (a preview;
  sends nothing), `confirm_support_ticket` (sends the previewed ticket, only after you say yes)

## Getting started

1. Install the plugin, then connect Food Tales when Claude asks.
2. Sign in or sign up at Food Tales and allow Claude. The free First Bite plan includes 600 credits a
   month.
3. Tool calls use your Food Tales credits. Costs: https://foodtales.ai/docs/credits

Setup guide: https://foodtales.ai/docs/mcp

## Safety and privacy

- Allergen and diet answers come from catalog data, not lab testing. Results marked
  `requires_verification` or `unknown` are not confirmed safe; check labels for anyone with a severe
  allergy.
- Account and support tools only ever show the signed-in customer's own data.
- Never paste API keys, passwords or card numbers into a chat; anything that looks like one is removed
  from support tickets.
- Privacy policy: https://foodtales.ai/privacy

## Support

support@foodtalesllc.com · https://foodtales.ai/support


## License

MIT. See [LICENSE](LICENSE).
