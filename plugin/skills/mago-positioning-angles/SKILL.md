---
name: mago-positioning-angles
description: "Propose distinct positioning angles with hooks, grounded in the research and competitors already saved in MAGO, for the user to approve. Use when the user asks for positioning, angles, messaging or hooks for a MAGO project."
---

<!-- Generated from MAGO's shared workflow for the `find_positioning_angles` MCP prompt. To suggest a change, open an issue or pull request at https://github.com/iSerter/mago-agent-kit. -->

# Find positioning angles

Propose positioning angles with hooks, grounded in saved research. The same workflow is available in any MCP client as the MAGO prompt `find_positioning_angles`.

## When to use

- The user asks for positioning angles, messaging ideas or hooks.
- Research and competitors are saved, and there are few or no approved angles.
- The user rejected earlier angles and wants new ones.

## Workflow

Propose 5 (or the number the user asks for) positioning angles for the MAGO project the user names (ask if it's unclear; `list_projects` lists them).

1. Call `get_project_brief` for the brand kit, banned words and any approved angles. Then `list_research` and `list_competitors`, and read the most relevant notes with `get_research_note`.
2. Draft that many distinct angles. For each:
   - `statement`: the angle in one or two plain sentences (who it's for, what changes for them);
   - `audience_pain`: the pain or desire it speaks to, in the audience's own words where research has them;
   - `proof`: why it's credible, pointing to saved research or product facts. Never invent stats, quotes or customers;
   - `hooks`: 2–4 opening lines across `spoken`, `text` and `visual`. Use `search_playbook` with types `spoken_hook`, `text_hook`, `visual_hook` for proven patterns.
3. Avoid every banned word. Make the angles genuinely different from each other and from approved ones.
4. Save them with `propose_angles`. Tell the user they're waiting for approval in MAGO (Angles page). Don't plan content from them until they're approved.

## MAGO tools used

`list_projects`, `get_project_brief`, `list_research`, `get_research_note`, `list_competitors`, `search_playbook`, `propose_angles`

## Ground rules

- You do the work with your own tools; MAGO stores and structures it. MAGO never runs AI, browses, posts or sends anything on anyone's behalf.
- Cite sources for every claim you record. If you can't source it, leave it out. Never invent numbers, quotes, testimonials, customers or logos.
- Company-level information only. Don't record names, emails, phone numbers, handles, profiles or follower counts of individual people.
- Never post, publish, send or submit anything without the user. Approving and marking published are the user's actions in MAGO.
- If a MAGO tool returns an error (a banned word, a plan limit, personal data), read the message, fix the input and retry, or tell the user.

## Done when

- The angles are saved with `propose_angles` with status `proposed`.
- Every angle's proof points to saved research or product facts; nothing is invented.
- No angle uses a banned word.
- You told the user the angles are waiting for their approval on the Angles page.
