---
name: plan-my-week
description: Build a 1 to 7 day meal plan from the Food Tales catalog, with a grocery list and nutrition totals. Use when the user asks to plan meals for a day or a week, wants dinners from particular cuisines or diets, or wants a shopping list for a plan.
---

# Plan my week with Food Tales

`generate_meal_plan` costs more credits than other tools, so use it once per plan, not for single dish
ideas (use `search_dishes` for those).

## Steps

1. **Ask only what's missing:** how many days (1 to 7), which meals (breakfast, lunch, dinner, snack),
   up to 3 cuisines, diets and allergies, and how many people. Use sensible defaults if they don't mind:
   7 days, lunch and dinner, 2 people.
2. **Make the plan.** Call `generate_meal_plan` with `days`, `meals`, `cuisines`, `diet_tags`,
   `exclude_allergens` and `servings`.
3. **Show it** as a day-by-day table with each dish's name and cuisine. Keep each `dish_id` for the next
   steps, but don't clutter the table with them.
4. **Grocery list.** Offer it, or make it straight away if they asked: call `make_grocery_list` with the
   plan's `dish_ids`, the same `servings`, and `have_on_hand` for anything they already have. Present it
   grouped by aisle.
5. **Nutrition, if asked.** Call `get_nutrition` with the `dish_ids` to total calories and macros.
6. **Swaps.** If they dislike a dish, use `search_dishes` with the same filters to suggest a
   replacement, then update the grocery list.

## Allergies

Filtering uses catalog data. Say that dishes marked `requires_verification` or `unknown` aren't
confirmed safe, and that anyone with a severe allergy should check labels. For a single dish, use the
`check-a-dish` skill.
