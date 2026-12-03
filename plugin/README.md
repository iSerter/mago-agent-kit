# MAGO plugin for Claude Code

Marketing skills and subagents for [Claude Code](https://code.claude.com) that write into your
[MAGO](https://usemago.com) workspace.

MAGO is the marketing workspace your AI agent works in. Your agent does the research, writing and editing with
the subscription you already have. MAGO stores and structures the results (research with sources, positioning
angles, a content calendar, review notes, directory launches) so the work builds up instead of restarting every
session. You review and approve it in the MAGO web app.

MAGO never runs AI, browses the web, posts or sends anything on your behalf.

## Install

You need a MAGO account and an API token.

1. In MAGO, open **Connect your agent** and create a token. It starts with `mago_pat_`.
2. Make the token available to Claude Code as `MAGO_API_TOKEN`, for example in your shell profile:

   ```bash
   export MAGO_API_TOKEN="mago_pat_..."
   ```

   Restart Claude Code after setting it. Treat the token like a password; you can revoke it in MAGO at any time.

3. Add the marketplace and install the plugin, from your shell:

   ```bash
   claude plugin marketplace add iSerter/mago-agent-kit
   claude plugin install mago@usemago
   ```

   or inside a Claude Code session:

   ```text
   /plugin marketplace add iSerter/mago-agent-kit
   /plugin install mago@usemago
   ```

4. Check the connection: run `/mcp` in Claude Code and look for the `mago` server, or ask
   "list my MAGO projects".

The plugin connects to `https://app.usemago.com/mcp` (Streamable HTTP) and sends
`Authorization: Bearer ${MAGO_API_TOKEN}`. If the variable isn't set, MAGO answers `401` and its tools won't load.

## Skills

Claude loads a skill when your request matches it, or you can run it directly as `/mago:<skill>`.

| Skill | What it does |
|---|---|
| `mago-research-market` | Researches your market, audience, communities and search phrases, and saves findings as notes with sources |
| `mago-competitor-analysis` | Records competitors (company-level only) from their own sites and pricing pages, plus a positioning-gaps note |
| `mago-positioning-angles` | Proposes positioning angles with hooks, grounded in saved research, for you to approve |
| `mago-content-plan` | Plans four weeks of content from approved angles using MAGO's format and structure recipes |
| `mago-short-video-script` | Writes a short video script (hook, beats, call to action) into a content item |
| `mago-directory-launch` | Shortlists directories and launch sites from MAGO's catalogue and plans the submissions |
| `mago-review-loop` | Works through your review notes on a cut or design, attaches the new version and resolves the notes |

The same workflows are available as MCP prompts in any client connected to MAGO (Claude.ai, ChatGPT, Cursor and
others), without this plugin.

## Subagents

Each subagent can use only the MAGO tools plus web search and web fetch.

| Subagent | Use it to |
|---|---|
| `strategist` | Decide positioning and what to do next across research, angles, content and launch |
| `researcher` | Research a market or competitors and save sourced notes |
| `copywriter` | Write hooks, scripts, captions and listing copy in your brand voice |
| `video-editor` | Turn a script into an edit plan and work through timestamped review notes |
| `designer` | Write design briefs for thumbnails, graphics and launch assets |
| `analyst` | Summarise progress, spot gaps and stale work, and suggest next steps |

## Ground rules

Every skill and subagent follows these:

- Sources are cited for every fact recorded. Nothing is invented: no stats, quotes, testimonials or customers.
- Company-level information only. Nothing about individual people (names, emails, handles, profiles, followers).
- Nothing is posted, published, sent or submitted without you. Approving work and marking it published are your
  actions in MAGO.

## Privacy

Your agent sends MAGO only what it records through the MAGO tools. See the
[MAGO privacy notice](https://app.usemago.com/privacy).

## License

MIT, © 2026 SAGE GRIDS LTD. See [LICENSE](./LICENSE).
