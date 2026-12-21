# Top 25 Claude Code plugins, December 2026

The 25 most installed Claude Code plugins in Anthropic's plugin directory, read on 2026-12-21. [Back to the index](../README.md)

## How this was made

- **Ranked by installs** as shown on each plugin's page in the directory at [claude.com/marketplace/plugins](https://claude.com/marketplace/plugins). This is the only public install count for plugins. It counts installs from the official directory only, not from the 190,000-plus other marketplaces in [plugins/](../plugins/).
- **Which pages were read.** The ranking used the plugins that [pluginmarketplace.ai](https://pluginmarketplace.ai/best-claude-plugins) lists as most installed. Each count was then read on that plugin's own claude.com page, in the live page for Superpowers, Vercel and Skill Creator and a cached copy for the rest. The two sources disagree for Vercel: pluginmarketplace.ai shows 266,556 and claude.com shows 227,688, and the table uses claude.com. A plugin missing from pluginmarketplace.ai's list could be missing here too.
- **These are totals, not this month's installs.** The directory shows no per-month or per-week count. The counts seem to be updated rarely. For example, Superpowers shows 1,009,371 today, the same number a blog post reported on 2026-11-21. So this ranks what is most installed now, not what grew most in December.
- **Left out:** Skill Creator (Anthropic). It is often listed around fifth with 385,083 installs, but its claude.com page shows no install count, so it is not ranked here. Connectors (Google Drive, Gmail, Notion and others) are in the same directory but are not Claude Code plugins, so they are left out too.
- **Marketplaces** is how many marketplaces listed the plugin in this repo's crawl of 2026-11-27, from [plugins/](../plugins/). Where copies of a plugin were folded together, the count is for the most-listed entry.
- Nothing here was run or reviewed. Plugins can run code on your machine, so read one before you install it.

## The list

Install any of them with `claude plugin install <name>@claude-plugins-official`.

| # | Plugin | Installs | Marketplaces | From | What it does |
|---:|---|---:|---:|---|---|
| 1 | [Frontend Design](https://claude.com/marketplace/plugins/frontend-design) | 1,134,112 | 209 | Anthropic | A skill for distinctive, production-grade UI work that avoids generic AI styling. |
| 2 | [Superpowers](https://claude.com/marketplace/plugins/superpowers) | 1,009,371 | 526 | [obra/superpowers](https://github.com/obra/superpowers) | A core skills library for TDD, systematic debugging, brainstorming, plan execution and subagent-driven development. Version 7.1.0 came out on 2026-12-12. |
| 3 | [Code Review](https://claude.com/marketplace/plugins/code-review) | 438,525 | 192 | Anthropic | Reviews pull requests with several specialized agents and confidence scoring to filter false positives. |
| 4 | [Context7](https://claude.com/marketplace/plugins/context7) | 417,801 | 102 | Upstash | Pulls current, version-specific library docs and code examples into the prompt. |
| 5 | [Code Simplifier](https://claude.com/marketplace/plugins/code-simplifier) | 346,763 | 129 | Anthropic | An agent that simplifies and tidies code without changing what it does. |
| 6 | [Playwright](https://claude.com/marketplace/plugins/playwright) | 319,887 | 133 | Microsoft | A browser automation and end-to-end testing MCP server. |
| 7 | [GitHub](https://claude.com/marketplace/plugins/github) | 319,381 | 132 | GitHub | The official GitHub MCP server, for repos, issues, PRs, workflows and code search. |
| 8 | [CLAUDE.md Management](https://claude.com/marketplace/plugins/claude-md-management) | 287,247 | 130 | Anthropic | Audits CLAUDE.md files and records what a session learned, to keep project memory current. |
| 9 | [Feature Dev](https://claude.com/marketplace/plugins/feature-dev) | 256,017 | 204 | Anthropic | A 7-phase feature workflow, with agents that explore the codebase, design the architecture and review quality. |
| 10 | [Security Guidance](https://claude.com/marketplace/plugins/security-guidance) | 241,800 | 129 | Anthropic | A hook that warns about dangerous patterns when Claude writes or edits files. |
| 11 | [Vercel](https://claude.com/marketplace/plugins/vercel) | 227,688 | 120 | [vercel/vercel-plugin](https://github.com/vercel/vercel-plugin) | Deploys to Vercel, streams logs and sets up projects. It has 49 skills, 4 commands, 3 agents, 3 hooks and the Vercel connector. Version 0.58.3 came out on 2026-12-18. |
| 12 | [TypeScript LSP](https://claude.com/marketplace/plugins/typescript-lsp) | 212,522 | 142 | Anthropic | A TypeScript and JavaScript language server, for navigation, references and type errors. |
| 13 | [Ralph Loop](https://claude.com/marketplace/plugins/ralph-loop) | 196,527 | 133 | Anthropic | Re-runs the same prompt, carrying file changes and git history from pass to pass, until the task is done. |
| 14 | [Claude Code Setup](https://claude.com/marketplace/plugins/claude-code-setup) | 195,067 | 127 | Anthropic | Reads a codebase and recommends hooks, skills, MCP servers and subagents for it, without changing any files. |
| 15 | [Commit Commands](https://claude.com/marketplace/plugins/commit-commands) | 171,244 | 195 | Anthropic | Commands that commit, push and open a PR, with messages in the repo's own style. |
| 16 | [Figma](https://claude.com/marketplace/plugins/figma) | 167,556 | 146 | [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide) | Reads Figma design context, components and tokens to turn designs into code. |
| 17 | [Supabase](https://claude.com/marketplace/plugins/supabase) | 118,617 | 131 | [supabase-community/supabase-plugin](https://github.com/supabase-community/supabase-plugin) | Supabase skills and MCP access for projects, the database, auth, storage and Postgres best practice. |
| 18 | [PR Review Toolkit](https://claude.com/marketplace/plugins/pr-review-toolkit) | 114,856 | 199 | Anthropic | Six review agents, for comments, tests, error handling, type design, guidelines and simplification. |
| 19 | [Pyright LSP](https://claude.com/marketplace/plugins/pyright-lsp) | 109,778 | 139 | Anthropic | Microsoft's Pyright, for Python type checking and code intelligence. |
| 20 | [Chrome DevTools](https://claude.com/marketplace/plugins/chrome-devtools-mcp) | 102,569 | 150 | [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | Drives and inspects a live Chrome, for automation, performance traces, network analysis and debugging. |
| 21 | [Telegram](https://claude.com/marketplace/plugins/telegram) | 100,332 | 114 | Anthropic | A Telegram channel for Claude Code, with pairing and allowlists managed through `/telegram:access`. |
| 22 | [Atlassian](https://claude.com/marketplace/plugins/atlassian) | 92,289 | 134 | [atlassian/atlassian-mcp-server](https://github.com/atlassian/atlassian-mcp-server) | Jira, Confluence and Compass, for searching content, managing issues and automating workflows. |
| 23 | [Slack](https://claude.com/marketplace/plugins/slack) | 92,287 | 132 | [slackapi/slack-mcp-plugin](https://github.com/slackapi/slack-mcp-plugin) | Slack's official MCP server, plus skills for building Slack apps. Installs in Claude Code and Cowork. |
| 24 | [Serena](https://claude.com/marketplace/plugins/serena) | 89,147 | 130 | Oraios | Symbol-level code navigation and editing through language servers, in more than 30 languages. |
| 25 | [Plugin Developer Toolkit](https://claude.com/marketplace/plugins/plugin-dev) | 67,663 | 189 | Anthropic | Skills for building Claude Code plugins, covering hooks, MCP, commands, agents and skills. |

Plugins marked "Anthropic" live in [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official). For third-party plugins, the "From" column links to the source repo given on the plugin's claude.com page, or names the publisher where the page shows only a copy in that repo.

## What stands out

- **Anthropic's own plugins make up 14 of the 25,** and Frontend Design is first. Superpowers (obra) is the only community plugin in the top three. It is also listed in more marketplaces than any other plugin (526).
- **Plugins that wrap MCP servers are 9 of the 25:** Context7, Playwright, GitHub, Figma, Supabase, Chrome DevTools, Atlassian, Slack and Serena.
- **Two plugins had a release this month:** Superpowers 7.1.0 (2026-12-12) and Vercel 0.58.3 (2026-12-18).
- **Installs and spread across marketplaces don't match.** Commit Commands, PR Review Toolkit and Plugin Developer Toolkit are each in 189 to 199 marketplaces, but they rank 15th, 18th and 25th by installs. Context7 has the 4th most installs but is in only 102 marketplaces.
