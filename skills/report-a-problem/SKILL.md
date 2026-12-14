---
name: report-a-problem
description: Report a problem to the Food Tales team or follow up on a ticket, using the Food Tales support tools. Use when the user wants to contact Food Tales support, says the Food Tales API, MCP tools, billing or their account aren't working, or asks about an earlier support ticket.
---

# Report a problem to Food Tales

Help the signed-in Food Tales customer send a clear support ticket, and never send anything without their yes.

## 1. Check for an existing ticket first

If the user mentions an earlier ticket, or says "any update?", call `list_my_support_tickets`, then
`get_support_ticket` with the ticket number (for example `FT-3A2C7FD3` or `CAS-01000-V9K6C1`) and
summarise the latest reply. Only open a new ticket if they still need one; for more on the same issue,
pass that number as `follow_up_on`.

## 2. Gather what the team needs

Ask only for what is missing, in one short message:

- What happened, and what they expected
- When it happened, with their time zone
- The endpoint or tool (for example `/v1/recipes/cook-search` or `check_dietary_compatibility`)
- The error message, HTTP status or request ID, if they have one

If it sounds like an outage ("every call fails", "500 since this morning"), suggest checking
https://foodtales.ai/status as well.

**Never include API keys, passwords or card numbers.** If the user pastes something that looks like a
key, don't repeat it, tell them to rotate it in the Food Tales dashboard, and leave it out of the ticket.

## 3. Preview, then confirm

1. Call `open_support_ticket` with:
   - `summary`: one neutral line, at most about 12 words, about what they need (for example
     "Nutrition endpoint returns 500 since 9am UTC")
   - `details`: the facts from step 2, in plain sentences
   - `follow_up_on`: the earlier ticket number, if any
2. Show the user the preview exactly as returned: the title, the details and where replies go. Say that
   nothing has been sent yet, and ask whether to send it.
3. Only after a clear yes in this conversation, call `confirm_support_ticket` with the `confirmation`
   code from the preview, unchanged.
4. If they want changes, call `open_support_ticket` again with the new wording and show the new preview.

## 4. After sending

Give them the ticket number, say the Food Tales team replies by email, and that they can ask about the
ticket here any time. Tickets are limited to 5 a day; if the tool says the limit is reached, tell them
to email support@foodtalesllc.com instead.
