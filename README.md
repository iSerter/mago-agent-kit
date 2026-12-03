# MAGO agent kit

Marketing skills and subagents for [Claude Code](https://code.claude.com) that record your agent's work in your
[MAGO](https://app.usemago.com) workspace: research with sources, positioning angles, a content plan, scripts,
review loops and directory launch plans.

Your agent does the thinking, browsing and making with the subscription you already have. MAGO stores and
structures the results, and you review, approve and publish in the web app. Neither the kit nor MAGO posts,
sends or submits anything on your behalf.

## Install (Claude Code)

1. Create a free MAGO account at https://app.usemago.com and an API token under **Settings → API tokens**.
2. Make the token available to Claude Code, for example in `~/.zshrc`, then restart Claude Code:

   ```bash
   export MAGO_API_TOKEN="mago_pat_..."
   ```

3. Install the plugin:

   ```text
   /plugin marketplace add iSerter/mago-agent-kit
   /plugin install mago@usemago
   ```

4. Check with `/mcp` that `mago` is connected, then ask: "List my MAGO projects".

Using Claude.ai, ChatGPT, Cursor, Codex or another MCP client instead? See https://app.usemago.com/connect.

## What's inside

- **Skills** (`/mago:<skill>`): `mago-research-market`, `mago-competitor-analysis`, `mago-positioning-angles`,
  `mago-content-plan`, `mago-short-video-script`, `mago-directory-launch`, `mago-review-loop`.
- **Subagents:** strategist, researcher, copywriter, video-editor, designer, analyst. They are limited to the MAGO
  MCP tools plus web search and fetch.
- **MCP server:** `https://app.usemago.com/mcp` (Streamable HTTP, `Authorization: Bearer ${MAGO_API_TOKEN}`).

See [`plugin/README.md`](./plugin/README.md) for details.

## Ground rules every skill follows

Cite sources; company-level information only (no data about individual people); never invent stats, quotes or
testimonials; nothing is posted, sent or submitted without the user.

## Licence and name

The kit is MIT-licensed (see [LICENSE](./LICENSE)). "MAGO" and the MAGO logo are trademarks of SAGE GRIDS LTD.
Forks may say they "work with MAGO" but must not use the name or logo as their own product's name.

Operated by SAGE GRIDS LTD, registered in England & Wales.
