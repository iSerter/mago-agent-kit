---
name: mago-directory-launch
description: "Shortlist launch platforms and directories from MAGO's curated catalogue and plan the submissions, with a prioritised checklist for the user. Use when the user asks to launch on directories, Product Hunt-style sites or listing sites."
---

<!-- Generated from MAGO's shared workflow for the `plan_directory_launch` MCP prompt. To suggest a change, open an issue or pull request at https://github.com/iSerter/mago-agent-kit. -->

# Plan a directory launch

Shortlist directories from the curated catalogue and plan submissions. The same workflow is available in any MCP client as the MAGO prompt `plan_directory_launch`.

## When to use

- The user asks where to list or launch their product.
- The user is preparing a launch and wants a submission checklist.
- The user has submitted a listing and wants it recorded.

## Workflow

Plan a directory launch for the MAGO project the user names (ask if it's unclear; `list_projects` lists them).

1. Call `get_project_brief` to understand the product and audience.
2. Call `list_directories` with `project` and filters that fit (audience, category, pricing). Look at what's already planned or submitted.
3. Shortlist 15–40 directories that fit the product: relevant audience, free or reasonable pricing, active. Prefer launch platforms and niche directories over generic ones.
4. Save the shortlist with `plan_directory_submissions`, with a one-line `notes` per directory saying why it fits and anything to prepare (screenshots, pricing, a maker account).
5. Give the user a prioritised checklist (first week / later) with the submission URL for each.

Rules:
- MAGO and you don't submit anything without the user. If the user asks you to submit and you have a browser tool, do it one at a time with their go-ahead, then record it with `update_directory_submission` (`status: "submitted"`, `listing_url` when known).
- Respect each directory's terms; some forbid automated submissions.

## MAGO tools used

`list_projects`, `get_project_brief`, `list_directories`, `plan_directory_submissions`, `update_directory_submission`

## Ground rules

- You do the work with your own tools; MAGO stores and structures it. MAGO never runs AI, browses, posts or sends anything on anyone's behalf.
- Cite sources for every claim you record. If you can't source it, leave it out. Never invent numbers, quotes, testimonials, customers or logos.
- Company-level information only. Don't record names, emails, phone numbers, handles, profiles or follower counts of individual people.
- Never post, publish, send or submit anything without the user. Approving and marking published are the user's actions in MAGO.
- If a MAGO tool returns an error (a banned word, a plan limit, personal data), read the message, fix the input and retry, or tell the user.

## Done when

- 15–40 fitting directories are saved with `plan_directory_submissions`, each with a one-line note.
- The user has a prioritised checklist (first week / later) with each submission URL.
- Nothing was submitted without the user's explicit go-ahead, one directory at a time.
