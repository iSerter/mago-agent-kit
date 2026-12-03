---
name: mago-short-video-script
description: "Write a short-form video script (hook, beats, call to action) for a MAGO content item, using its playbook structure and the brand voice, and save it to the item. Use when the user asks to script a video, reel, short or TikTok."
---

<!-- Generated from MAGO's shared workflow for the `write_short_video_script` MCP prompt. To suggest a change, open an issue or pull request at https://github.com/iSerter/mago-agent-kit. -->

# Write a short video script

Script a content item using its playbook structure and the brand voice. The same workflow is available in any MCP client as the MAGO prompt `write_short_video_script`.

## When to use

- The user asks to write or rewrite the script for a planned content item.
- A content item is at the idea stage and needs a script before production.

## Workflow

Write the script for the content item the user names (ask if it's unclear; `list_content` lists them) in the MAGO project the user names (ask if it's unclear; `list_projects` lists them).

1. Call `get_project_brief` (voice, audience, banned words) and `get_content_item` for that content item (channel, angle, format_ref, structure_ref, existing script, open notes).
2. Load the structure with `get_playbook_entry` (type `formula` for structure_ref, `format` for format_ref). If either is missing, call `recommend_recipe` for the item's channel and use its format and structure.
3. Write `script_md`:
   - **Hook (0–3 s):** one spoken line + on-screen text + the opening visual.
   - **Beats:** follow the structure's steps in order; one short paragraph per beat with spoken line, on-screen text and shot/visual note.
   - **Call to action:** one clear next step.
   - **Retention notes:** 2–3 items from the recipe's retention checklist you applied.
   Keep it to the format's target length. Use the brand voice. Avoid banned words.
4. Save it with `update_content_item` (`script_md`, and `status: "scripting"` if the item was an idea).
5. Show the script to the user and ask for changes before production.

Rules: no invented stats, quotes, testimonials or customer names.

## MAGO tools used

`list_projects`, `get_project_brief`, `list_content`, `get_content_item`, `get_playbook_entry`, `recommend_recipe`, `update_content_item`

## Ground rules

- You do the work with your own tools; MAGO stores and structures it. MAGO never runs AI, browses, posts or sends anything on anyone's behalf.
- Cite sources for every claim you record. If you can't source it, leave it out. Never invent numbers, quotes, testimonials, customers or logos.
- Company-level information only. Don't record names, emails, phone numbers, handles, profiles or follower counts of individual people.
- Never post, publish, send or submit anything without the user. Approving and marking published are the user's actions in MAGO.
- If a MAGO tool returns an error (a banned word, a plan limit, personal data), read the message, fix the input and retry, or tell the user.

## Done when

- The script is saved to the item's `script_md` with a hook, beats in the structure's order, a call to action and retention notes.
- It fits the format's target length, uses the brand voice and avoids banned words.
- It contains no invented stats, quotes, testimonials or customer names.
- You showed the script to the user and asked for changes before production.
