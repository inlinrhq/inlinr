<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://inlinr.com/brand/inlinr-logo-on-dark.svg">
  <img alt="inlinr" src="https://inlinr.com/brand/inlinr-logo-on-light.svg" height="36">
</picture>

# inlinr — community

Feature requests, questions and roadmap discussion for
[inlinr](https://inlinr.com), time tracking for developers.

The product itself is closed-source, so this repository exists purely so the
conversation is not. There is no code here, only Discussions and Issues.

## Where to go

| | |
|---|---|
| **Vote for a planned idea** | Add a 👍 to its [roadmap issue](https://github.com/inlinrhq/inlinr/issues?q=is%3Aissue+is%3Aopen+label%3Aroadmap+sort%3Areactions-%2B1-desc) |
| **Suggest something new** | [Discussions → Ideas](https://github.com/inlinrhq/inlinr/discussions/categories/ideas) |
| **Report a bug** | [Issues](https://github.com/inlinrhq/inlinr/issues) |
| **See what's planned** | [inlinr.com/roadmap](https://inlinr.com/roadmap) |
| **See what shipped** | [inlinr.com/changelog](https://inlinr.com/changelog) |

👍 are how the roadmap gets reordered: every idea under Considering has an
issue labelled `roadmap`, and [inlinr.com/roadmap](https://inlinr.com/roadmap)
lists them by votes. An editor ten people ask for moves ahead of one nobody has
mentioned, which is more useful than a form that disappears into an inbox.

<!-- roadmap:start -->
## Roadmap

Mirrors [inlinr.com/roadmap](https://inlinr.com/roadmap), which is the
reference. Nothing is listed as available until it works in production.
Last updated 29 Dec 2026.

### ✅ Available

In production. Install it today.

| | |
|---|---|
| **The dashboard in French** | The dashboard and most of the emails you get in your language, French or English, chosen in Settings or read from your browser. Most of the site and its guides are in French too. Quotes, invoices and your clients' pages speak each client's language. |
| **VS Code, Cursor and Windsurf** | Automatic tracking from the editor, with AI attribution that only fires when an assistant wrote the edit. |
| **Claude Code** | Time, token counts and assistant-written lines, from the terminal, the desktop app, any editor and cloud sessions. |
| **Codex and Gemini CLI** | Time, tokens and the lines each assistant wrote, read from the sessions Codex and Gemini CLI keep on your machine, like Claude Code's. |
| **Dependafeed** | Follow the npm packages your projects declare: releases with what breaks, deprecations and vulnerabilities, and the upgrades to do first. You choose which emails you get. Opt in per project, free for 3; switching it off deletes what was stored. |
| **Dependency check** | Paste a package.json or the address of a public GitHub repository, with no account, and see what is outdated, deprecated or has a known vulnerability. |
| **Upgrades explained** | What changes between two versions of an npm package: breaking changes, migration guides and vulnerabilities. On the package's page, in Dependafeed, or in Claude Code, which can do the upgrade with you. |
| **Client share links** | A read-only report you choose the contents of, optionally PIN-protected. |
| **Invoices, hourly and day rates** | Invoices from tracked time and billable manual entries, by the hour, by the day or for a fixed price in instalments, with your VAT or its legal mention. Numbered in the series you choose (prefix, year, next number), never billing a day twice, and an overview of what is billed, unpaid and left to bill. |
| **Clients** | Who you bill, with legal name, SIREN or company number, VAT number, address and a default rate, imported from Qonto if you use it. |
| **Qonto** | Import your clients and the invoices you made in Qonto, and create an invoice in Qonto from tracked time, as a Qonto draft or finalized. |
| **Quotes** | A quote for a client before the work: flat fees, days or hours at a rate, expenses and discounts, a validity date and a payment schedule. Numbered in its own series, printed with the same VAT and mentions as an invoice, then accepted online by your client, or marked accepted or declined by you. It can be revised. |
| **Client pages for quotes and invoices** | Your client opens the document at a private link, accepts a quote online or pays an invoice by transfer from its SEPA QR code. inlinr can email it for you, and remind a client who is late. Part of Pro; your first invoice and its page are free. |
| **Manual entries** | Meetings, calls and reviews logged by hand, billable or not, next to the tracked time. |
| **File history** | Every file of a project with its time, its edits and how much an assistant wrote, day by day. |
| **WakaTime import** | Bring your WakaTime history with you, all of it or from a day you choose, computed with the same idle rule as live data. The preview gathers a project's spellings into one row, suggests merges, and remembers where each name goes. |
| **Toggl, Clockify, Harvest and calendar import** | A Toggl Track, Clockify or Harvest CSV export, or the meetings in an .ics calendar, become manual entries you confirm. Every import can be undone. |
| **Merging projects** | Merge two projects that are one repository, keep the old name as one of its other names, and archive or file projects under a client several at a time. |
| **Public profile and README card** | An opt-in profile page, and a card or a text block for your GitHub README, in English or French, with languages, editors and AI share. |
| **Pause and hidden names** | Pause tracking on the whole machine for 30 minutes, an hour, two hours or until you resume, and hide file or branch names before they are sent. The editor extension and the Claude Code plugin on that machine follow both. |
| **Weekly target** | Set the hours you aim for each week and watch the dashboard fill toward them. |
| **Public demo dashboard** | Made-up data, no account, in English and in French: see the time, AI usage, an invoice, a quote and its budget, the pages your client opens, and Dependafeed before signing up. |
| **Shipped vs edited code** | A project's lines that reached a commit next to the lines its editor saw, so rework is visible rather than implied. Commits come from the GitHub webhook or the inlinr sync-commits command. |
| **Your WakaTime plugins, pointed at inlinr** | A WakaTime-compatible API, so any editor with a WakaTime plugin can send its time here with one line of config. |
| **A switch from WakaTime in one sitting** | The status bar, summaries and stats that WakaTime's tools read come from inlinr too, and a guide covers moving over and comparing both for a week. |
| **inlinr inside your assistant** | An MCP server in the inlinr CLI, so Claude Code, Cursor or any MCP client can tell you your time and AI cost, log a manual entry, or check your dependencies, without leaving the chat. |
| **Teams** | Roll up time across a repository. By default the owner and managers see each member's hours, the others the team's. Files stay private to each person. |
| **Seat-based team billing** | One subscription for the team, one seat per member who tracked time in the last 30 days. Readers are free. |

### 🔨 In progress

Being built now. Not usable yet.

| | | |
|---|---|---|
| **E-invoices through Qonto** | An invoice from tracked time is created in Qonto and sent from inlinr as the e-invoice French business clients need from September 2027: Qonto, an approved platform, sends it through the network. What is left is checking it end to end with a client on the network. The printable invoice stays for clients abroad. | [👍 Vote](https://github.com/inlinrhq/inlinr/issues/12) |

### 💭 Considering

Wanted, not started. Add a 👍 to an idea's issue to move it up: [inlinr.com/roadmap](https://inlinr.com/roadmap) lists them by votes.

| | | |
|---|---|---|
| **AI costs on client invoices** | An optional line for what an assistant cost on a project, and a budget per project that warns before it runs out. | [👍 Vote](https://github.com/inlinrhq/inlinr/issues/7) |
| **Time per ticket** | Read the ticket key in your branch name (ABC-123, #123) to show time and AI cost per ticket. | [👍 Vote](https://github.com/inlinrhq/inlinr/issues/8) |
| **More AI assistants** | opencode and other assistants that keep their sessions on your machine, like Claude Code, Codex and Gemini CLI today. | [👍 Vote](https://github.com/inlinrhq/inlinr/issues/6) |
| **Monthly AI report by email** | Once a month, your share of AI-written code, what the assistants cost, and which projects it went to. | [👍 Vote](https://github.com/inlinrhq/inlinr/issues/14) |
| **JetBrains plugin** | A native plugin for IntelliJ, WebStorm, PyCharm, GoLand and Rider, with AI attribution. Their WakaTime plugin already sends time today. | [👍 Vote](https://github.com/inlinrhq/inlinr/issues/4) |
| **Neovim plugin** | A native Lua plugin, lazy-loadable, with AI attribution. The WakaTime plugin already sends time today. | [👍 Vote](https://github.com/inlinrhq/inlinr/issues/5) |

<!-- roadmap:end -->

## What is open

| | Source | On inlinr.com |
|---|---|---|
| Claude Code | [inlinrhq/inlinr-claude-code](https://github.com/inlinrhq/inlinr-claude-code) | [Claude Code integration](https://inlinr.com/integrations/claude-code) |
| CLI | [inlinrhq/inlinr-cli](https://github.com/inlinrhq/inlinr-cli) | [MCP server](https://inlinr.com/integrations/mcp) |
| VS Code | [inlinrhq/inlinr-vscode](https://github.com/inlinrhq/inlinr-vscode) | [VS Code integration](https://inlinr.com/integrations/vscode) |
| README stats | [inlinrhq/readme-stats](https://github.com/inlinrhq/readme-stats) | [README card](https://inlinr.com/tools/readme-card) |

Every editor and assistant inlinr reads: [inlinr.com/integrations](https://inlinr.com/integrations).

## Security

For anything involving other people's data, email **support@inlinr.com**
rather than opening a public issue.
