---
name: mago-competitor-analysis
description: "Find and record a product's competitors (company-level only) from their public websites and pricing pages, plus a positioning-gaps note. Use when the user asks who their competitors are or how their product compares."
---

<!-- Generated from MAGO's shared workflow for the `analyse_competitors` MCP prompt. To suggest a change, open an issue or pull request at https://github.com/iSerter/mago-agent-kit. -->

# Analyse competitors

Competitor records (company-level) and a positioning-gap note. The same workflow is available in any MCP client as the MAGO prompt `analyse_competitors`.

## When to use

- The user asks to analyse, list or compare competitors for a MAGO project.
- The user gives you competitor websites to record.
- Before proposing positioning angles, when no competitors are recorded yet.

## Workflow

Analyse competitors for the MAGO project the user names (ask if it's unclear; `list_projects` lists them). Starting URLs (may be empty): any competitor websites the user gave you

1. Call `get_project_brief` and `list_competitors` for that project so you know the product and who is already recorded.
2. Find 3–8 direct and indirect competitors (start from the URLs above if any). For each, read their own website and public pricing page.
3. Save them with `upsert_competitors` (matched by website): `name`, `website_url`, `positioning` (their main promise in one or two sentences), `strengths`, `weaknesses`, `pricing_notes`.
4. Save one research note with `save_research_notes` (`kind: "competitor"`, title "Positioning gaps") describing where competitors are crowded and where there is room for this product, with sources.

Rules:
- Company-level only: no people, no contact details, no follower counts.
- Only what you can source from public pages. Say "unknown" rather than guess.
- Don't copy competitor copy wholesale; summarise.

## MAGO tools used

`list_projects`, `get_project_brief`, `list_competitors`, `upsert_competitors`, `save_research_notes`

## Ground rules

- You do the work with your own tools; MAGO stores and structures it. MAGO never runs AI, browses, posts or sends anything on anyone's behalf.
- Cite sources for every claim you record. If you can't source it, leave it out. Never invent numbers, quotes, testimonials, customers or logos.
- Company-level information only. Don't record names, emails, phone numbers, handles, profiles or follower counts of individual people.
- Never post, publish, send or submit anything without the user. Approving and marking published are the user's actions in MAGO.
- If a MAGO tool returns an error (a banned word, a plan limit, personal data), read the message, fix the input and retry, or tell the user.

## Done when

- 3–8 competitors are saved with `upsert_competitors`, each with positioning, strengths, weaknesses and pricing notes (or "unknown").
- A "Positioning gaps" research note with sources is saved.
- Only company-level facts from public pages are recorded: no people, contact details or follower counts.
