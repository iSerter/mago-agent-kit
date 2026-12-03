---
name: mago-research-market
description: "Research a product's market, audience, communities and search phrases with your own browsing, and save the findings to MAGO as research notes with sources. Use when the user asks to research their market, audience or niche for a MAGO project."
---

<!-- Generated from MAGO's shared workflow for the `research_market` MCP prompt. To suggest a change, open an issue or pull request at https://github.com/iSerter/mago-agent-kit. -->

# Research my market

Market, audience and community research, saved to MAGO as notes with sources. The same workflow is available in any MCP client as the MAGO prompt `research_market`.

## When to use

- The user asks to "research my market", understand their audience, or find where their buyers gather.
- A MAGO project has little or no research yet, before proposing positioning angles.
- Existing research is old and the user wants it refreshed.

## Workflow

Research the market for the MAGO project the user names (ask if it's unclear; `list_projects` lists them) and save what you find.

1. Call `get_project_brief` for that project. Read the brand kit (product, audience, value proposition) and what research already exists. Don't repeat it.
2. Research with your own browsing or search tools. Cover:
   - **market**: what the category is, how buyers describe the problem, price points, trends with dates.
   - **audience**: who buys, their jobs-to-be-done, the words they use, objections.
   - **community**: where they gather (forums, subreddits, newsletters, events) and what gets attention there.
   - **keyword**: a few search phrases with clear intent.
3. Save findings with `save_research_notes` (batch up to 50). One note per finding or theme:
   - a clear `title`, the right `kind`, a short markdown `body_md` in your own words,
   - `sources` with the URL and title of every page you relied on,
   - a few lowercase `tags`.
4. Finish with one `other` note titled "Research summary" listing the 5 most useful findings and open questions.

Rules:
- Cite sources. If you can't find a source for a claim, leave the claim out. Never invent numbers or quotes.
- Company-level information only: no names, emails, handles or profiles of individual people.
- Summaries, not copies: don't paste whole pages.
- Tell the user what you saved and suggest the next step (`find_positioning_angles`).

In this plugin, `find_positioning_angles` is the `/mago:mago-positioning-angles` skill.

## MAGO tools used

`list_projects`, `get_project_brief`, `list_research`, `save_research_notes`

## Ground rules

- You do the work with your own tools; MAGO stores and structures it. MAGO never runs AI, browses, posts or sends anything on anyone's behalf.
- Cite sources for every claim you record. If you can't source it, leave it out. Never invent numbers, quotes, testimonials, customers or logos.
- Company-level information only. Don't record names, emails, phone numbers, handles, profiles or follower counts of individual people.
- Never post, publish, send or submit anything without the user. Approving and marking published are the user's actions in MAGO.
- If a MAGO tool returns an error (a banned word, a plan limit, personal data), read the message, fix the input and retry, or tell the user.

## Done when

- Every finding is saved as a research note with at least one source URL, in your own words.
- A "Research summary" note lists the 5 most useful findings and the open questions.
- No note names, quotes or profiles an individual person.
- You told the user what you saved and suggested finding positioning angles next.
