## Weekly re-verification: 4 value changes

Run: 2026-11-30T20:30:30.276Z · Method: none (mechanical quote re-check) · Agents checked: 22 · Cells verified: 677/704 · Unknown: 27

Pages that could not be fetched this run (cells left untouched, 2):
- mistral-vibe/ide&#95;integration: fetch failed: HTTP 404
- mistral-vibe/windows&#95;native: fetch failed: HTTP 404

Quotes not found on their page this run (34). The cells keep their value for now and are demoted to unknown if the quote is still missing a week later; a fresh quote now is cheaper than a demotion later:
- Cursor CLI / MCP client: missing since 2026-11-30 (https://cursor.com/docs/cli/mcp)
- Cursor CLI / Acts as MCP server: missing since 2026-11-30 (https://cursor.com/docs/cli/mcp)
- Cursor CLI / Agent Skills: missing since 2026-11-30 (https://cursor.com/docs/skills)
- Cursor CLI / Project instruction file: missing since 2026-11-30 (https://cursor.com/docs/cli/using)
- Cursor CLI / AGENTS.md support: missing since 2026-11-30 (https://cursor.com/docs/cli/using)
- Cursor CLI / Permission modes: missing since 2026-11-30 (https://cursor.com/docs/cli/reference/configuration)
- Cursor CLI / Built-in sandbox: missing since 2026-11-30 (https://cursor.com/docs/agent/security/run-modes)
- Cursor CLI / Checkpoints and rewind: missing since 2026-11-30 (https://cursor.com/docs/cli/changelog)
- Cursor CLI / Plan mode: missing since 2026-11-30 (https://cursor.com/docs/cli/using)
- Cursor CLI / Full-auto mode: missing since 2026-11-30 (https://cursor.com/docs/cli/reference/parameters)
- Cursor CLI / Resume sessions: missing since 2026-11-30 (https://cursor.com/docs/cli/using)
- Cursor CLI / Headless and CI mode: missing since 2026-11-30 (https://cursor.com/docs/cli/headless)
- Cursor CLI / Background tasks: missing since 2026-11-30 (https://cursor.com/docs/cli/changelog)
- Cursor CLI / Parallel agents: missing since 2026-11-30 (https://cursor.com/docs/cli/using)
- Cursor CLI / Model selection: missing since 2026-11-30 (https://cursor.com/docs/cli/reference/configuration)
- Cursor CLI / Custom providers and BYOK: missing since 2026-11-30 (https://cursor.com/help/models-and-usage/api-keys)
- Cursor CLI / Reasoning control: missing since 2026-11-30 (https://cursor.com/docs/cli/changelog)
- Cursor CLI / Token and cost display: missing since 2026-11-30 (https://cursor.com/docs/cli/changelog)
- Cursor CLI / Image input: missing since 2026-11-30 (https://cursor.com/docs/cli/headless)
- Cursor CLI / Built-in web search: missing since 2026-11-30 (https://cursor.com/docs/cli/changelog)
- Cursor CLI / Built-in URL fetch: missing since 2026-11-30 (https://cursor.com/docs/cli/reference/permissions)
- Cursor CLI / Official IDE integration: missing since 2026-11-30 (https://cursor.com/docs/integrations/jetbrains)
- Cursor CLI / Git and PR workflow: missing since 2026-11-30 (https://cursor.com/docs/cli/reference/configuration)
- Cursor CLI / Native Windows: missing since 2026-11-30 (https://cursor.com/docs/cli/installation)
- Cursor CLI / Open source: missing since 2026-11-30 (https://cursor.com/docs/cli/overview)
- Cursor CLI / Free tier: missing since 2026-11-30 (https://cursor.com/help/account-and-billing/pricing)
- OpenCode / Resume sessions: missing since 2026-11-30 (https://raw.githubusercontent.com/anomalyco/opencode/dev/services/site/src/docs/content/cli/tui.mdx)
- OpenCode / Token and cost display: missing since 2026-11-30 (https://raw.githubusercontent.com/anomalyco/opencode/dev/services/site/src/docs/content/cli/acp.mdx)
- Qwen Code / Custom providers and BYOK: missing since 2026-11-30 (https://raw.githubusercontent.com/QwenLM/qwen-code/main/docs/users/configuration/auth.md)
- Auggie / Acts as MCP server: missing since 2026-11-30 (https://docs.augmentcode.com/cli/whats-new.md)
- Factory Droid CLI / Free tier: missing since 2026-11-30 (https://docs.factory.ai/pricing/individuals.md)
- Kiro CLI / Headless and CI mode: missing since 2026-11-30 (https://kiro.dev/docs/cli/headless.md)
- Junie / Lifecycle hooks: missing since 2026-11-30 (https://junie.jetbrains.com/docs/junie-cli-hooks.html)
- Mistral Vibe / Lifecycle hooks: missing since 2026-11-30 (https://docs.mistral.ai/vibe/code/cli/configuration)

| Agent | Capability | Change | Evidence |
|---|---|---|---|
| Claude Code | Built-in URL fetch | yes → **unknown** | <code>UNVERIFIED on 2026-11-30 (quote not found on page since 2026-11-23; was yes): "WebFetch takes a URL and a prompt describing what to extract. It fetches the page and converts the response to Markdown when the server retu…</code> |
| Factory Droid CLI | Built-in URL fetch | yes → **unknown** | <code>UNVERIFIED on 2026-11-30 (quote not found on page since 2026-11-23; was yes): "Common tool matchers include &#96;Execute&#96;, &#96;Read&#96;, &#96;Edit&#96;, &#96;Create&#96;, &#96;ApplyPatch&#96;, &#96;LS&#96;, &#96;Glob&#96;, &#96;Grep&#96;, &#96;Task&#96;, &#96;FetchUrl&#96;, and &#96;WebSearch&#96;." …</code> |
| Kiro CLI | Persistent memory | yes → **unknown** | <code>UNVERIFIED on 2026-11-30 (quote not found on page since 2026-11-23; was yes): "&#42;&#42;Automatic memory updates&#42;&#42; lets Kiro manage memories on its own. Its help text reads: "Automatically create and refine memories, including…</code> |
| Warp Agent CLI | Free tier | partial → **unknown** | <code>UNVERIFIED on 2026-11-30 (quote not found on page since 2026-11-23; was partial): "The Free plan does not include bundled usage for the Warp Agent; &#91;purchase additional usage&#93;(https://docs.warp.dev/support-and-community…</code> |

Review each row against its source before merging. A wrong cell is worse than a stale one. Cells demoted to unknown keep their previous quote and URL in the notes; restore them with a current quote, or leave them unknown.
