---
name: mago-review-loop
description: "Work through the user's review notes on a MAGO content item: make the changes in your own tools, upload the new version, and resolve the notes. Use when the user says they left notes or feedback on a cut, draft or design in MAGO."
---

<!-- Generated from MAGO's shared workflow for the `address_review_notes` MCP prompt. To suggest a change, open an issue or pull request at https://github.com/iSerter/mago-agent-kit. -->

# Address review notes

Fix the user's review notes, attach a new version and resolve the notes. The same workflow is available in any MCP client as the MAGO prompt `address_review_notes`.

## When to use

- The user left review notes on a content item in MAGO and asks you to address them.
- `get_project_brief` shows open review notes and the user wants them handled.

## Workflow

Address the user's review notes on the content item the user names (ask if it's unclear; `list_content` lists them) in the MAGO project the user names (ask if it's unclear; `list_projects` lists them).

1. Call `get_content_item` for that content item and `get_review_notes` (unresolved). Notes have `at_ms` (playhead in milliseconds) and the version they were left on.
2. Make the changes in your own tools (editor, renderer, design tool). Address every note, or explain to the user why one can't be done.
3. Upload the new cut: `request_upload` with the exact `bytes`, PUT the file to `upload_url` with the given headers, then `attach_version` with the returned `file_path` (or `url` for a link) and a `summary` listing what changed per note.
4. Call `resolve_review_notes` with the ids of the notes you addressed and the new `version_id`.
5. Tell the user the new version is ready for review in MAGO. Only they can approve it.

## MAGO tools used

`list_projects`, `get_content_item`, `get_review_notes`, `request_upload`, `attach_version`, `resolve_review_notes`

## Ground rules

- You do the work with your own tools; MAGO stores and structures it. MAGO never runs AI, browses, posts or sends anything on anyone's behalf.
- Cite sources for every claim you record. If you can't source it, leave it out. Never invent numbers, quotes, testimonials, customers or logos.
- Company-level information only. Don't record names, emails, phone numbers, handles, profiles or follower counts of individual people.
- Never post, publish, send or submit anything without the user. Approving and marking published are the user's actions in MAGO.
- If a MAGO tool returns an error (a banned word, a plan limit, personal data), read the message, fix the input and retry, or tell the user.

## Done when

- Every unresolved note is either addressed or explained to the user.
- A new version is attached with a summary of what changed per note.
- The addressed notes are resolved against the new version.
- You told the user the version is ready for their review. Only they can approve it.
