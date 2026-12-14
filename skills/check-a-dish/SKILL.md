---
name: check-a-dish
description: Find a dish in the Food Tales catalog and check it against diets and allergies, with substitutions and nutrition. Use when the user asks whether a dish is safe for an allergy or diet (vegan, gluten-free, dairy-free, nut-free and so on), wants a dish from a cuisine that fits their diet, or asks what to use instead of an ingredient.
---

# Check a dish for diets and allergies

## Steps

1. **Find the dish.** Call `search_dishes` with `query` (the dish name) and/or `cuisine`. Add
   `diet_tags` and `exclude_allergens` when the user named them. Pick the best match and note its
   `dish_id` (for example `DSH-116`). If nothing is tagged for their diet, say so, and offer the closest
   dish without a conflicting flag.
2. **Check it.** Call `check_dietary_compatibility` with the `dish_id`, `dietary_constraints` (for
   example `['vegan']`) and `excluded_allergens` (for example `['peanut', 'milk']`).
3. **Fix a conflict.** If an ingredient causes the problem, call `get_ingredient_substitutions` with
   that `ingredient` and the dish name as `dish_context`.
4. **More detail, if asked.** `get_dish_details` gives the recipe, ingredients and method;
   `get_nutrition` gives calories and macros per serving.

## How to present safety

- Results come from catalog data, not lab testing.
- Treat `requires_verification` and `unknown` as **not confirmed safe**, and say so in bold.
- The catalog describes a typical recipe, not a particular kitchen or brand, so cross-contact isn't
  covered.
- For anyone with a severe allergy, tell them to check labels and ask whoever is cooking.
- Keep general cooking knowledge clearly separate from what the catalog says.
