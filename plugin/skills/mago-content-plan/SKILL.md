---
name: mago-content-plan
description: "Plan four weeks of content for chosen channels from the project's approved angles, using MAGO's proven format and structure recipes, and schedule it on the MAGO content calendar. Use when the user asks for a content plan or calendar."
---

<!-- Generated from MAGO's shared workflow for the `plan_content_month` MCP prompt. To suggest a change, open an issue or pull request at https://github.com/iSerter/mago-agent-kit. -->

# Plan a month of content

Content items scheduled from approved angles using proven recipes. The same workflow is available in any MCP client as the MAGO prompt `plan_content_month`.

## When to use

- The user asks to plan a month (or a few weeks) of content for one or more channels.
- The project has approved angles. If it doesn't, stop and say so.

## Workflow

Plan the next four weeks of content for the MAGO project the user names (ask if it's unclear; `list_projects` lists them) on: the channels the user names (ask if they haven't said, e.g. tiktok, linkedin), about 3 (or the number the user asks for) posts per week per channel.

1. Call `get_project_brief`. If there are no approved angles, stop and ask the user to approve some first (or run `find_positioning_angles`).
2. Call `list_content` for the next four weeks so you don't double-book dates.
3. For each channel, call `recommend_recipe` with the channel, a goal (`awareness`, `launch`, `educate`, `conversion`, …) and the project. Vary goals across the month.
4. Draft items: a working `title`, `channel`, `scheduled_for` (spread evenly, weekdays first), `angle_id` (rotate through approved angles), `format_ref` and `structure_ref` from the recipe, and a short `script_md` outline (hook → beats → call to action) where useful.
5. Save with `add_content_items` (up to 50 per call).
6. Summarise the plan as a table (date, channel, title, angle) and tell the user it's on the Content calendar in MAGO.

Rules: avoid banned words; no invented stats or testimonials; nothing gets posted. The user publishes and marks items published.

In this plugin, `find_positioning_angles` is the `/mago:mago-positioning-angles` skill.

## MAGO tools used

`list_projects`, `get_project_brief`, `list_content`, `recommend_recipe`, `add_content_items`

## Ground rules

- You do the work with your own tools; MAGO stores and structures it. MAGO never runs AI, browses, posts or sends anything on anyone's behalf.
- Cite sources for every claim you record. If you can't source it, leave it out. Never invent numbers, quotes, testimonials, customers or logos.
- Company-level information only. Don't record names, emails, phone numbers, handles, profiles or follower counts of individual people.
- Never post, publish, send or submit anything without the user. Approving and marking published are the user's actions in MAGO.
- If a MAGO tool returns an error (a banned word, a plan limit, personal data), read the message, fix the input and retry, or tell the user.

## Done when

- Content items for the next four weeks are saved with `add_content_items`, spread across weekdays without double-booking.
- Each item has a channel, date, approved angle, format and structure from a recipe.
- You showed the user a table of the plan and pointed them to the Content calendar.
- Nothing was posted anywhere.
