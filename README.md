# ShiftControl Skills

> Let your AI assistant manage your SaaS. These skills connect Claude, Cursor, ChatGPT, and other AI tools to [ShiftControl](https://shiftcontrol.io) so you can update subscription costs, audit spend, and reconcile your records with real invoices — through natural conversation, with you approving every change.

## What you can do today

- **Stop chasing invoices through your inbox.** Ask your AI to *"refresh my subscription info from my recent invoices"* and it'll search your email **and your Xero bills**, match each invoice to an app in ShiftControl, show you exactly what would change (e.g. Slack $8/user/mo → $7/user/mo, contract through 2027-03-15), and update only what you approve. Each change records a short note in the app explaining where the new values came from.
- **Know who holds which license and role.** Ask *"set up licenses and roles for Notion"* and your AI drafts the plans and roles, matches your team to them, and shows you paid seats nobody is using. It can also merge apps you once split by plan into one.
- **Ask someone else to find them.** If the invoices live in the bookkeeper's Xero or finance's inbox, your AI writes a request they can run themselves. They send back one file; you review the proposed changes as usual. They never need a ShiftControl login, and nothing is written on their side.
- **Use the AI tool you already use.** Claude Desktop, Claude Code, Cursor, Windsurf, Cline, Continue.dev, ChatGPT, Gemini — see [INSTALL.md](INSTALL.md) for your tool.
- **Sign in once.** Connecting takes a single OAuth click through your normal ShiftControl login. Your AI gets exactly the permissions you already have — nothing more.

## Quick start

1. **Connect your AI to ShiftControl** — one-time MCP server install. The Claude plugin in step 2 brings the server with it, so in Claude you can skip straight there and just approve the connection. [INSTALL.md](INSTALL.md) has step-by-step for every other AI tool.
2. **Install the skills** — in Claude, add this repo as a plugin marketplace and install **ShiftControl**. For other tools, use the vendor-neutral installer, a skill zip, or copy and paste. See [INSTALL.md](INSTALL.md) for each option.
3. **Just ask.** *"Refresh my ShiftControl subscriptions from my recent invoices."* Your AI follows the skill, calls ShiftControl on your behalf, shows you what would change, and waits for your green light.

## Example prompts

- *"Show me the discovered apps nobody has reviewed yet, and dismiss the ones that are clearly personal tools."*
- *"Suspend jamie@example.com's account at 6pm this Friday, and show me which apps and groups they're in."*
- *"Refresh my ShiftControl subscription costs from my recent invoices."*
- *"Set up licenses and roles for Notion from this member export."*

Your AI shows you what it plans to change and waits for your approval before it writes anything.

## Available skills

| Skill | What it does | Status |
|---|---|---|
| [`refresh-subscription-info`](skills/refresh-subscription-info/) | Finds SaaS invoices — in email, in Xero bills, or in a file a colleague collected — and proposes ShiftControl subscription updates (cost, billing frequency, contract terms, notes). | v0.3.0 |
| [`set-up-app-access`](skills/set-up-app-access/) | Sets up licenses, roles and prices for an app, records who holds each one, and merges apps that were split by plan. | v0.1.0 |

More coming. See [open skill proposals](https://github.com/ShiftControl-io/skills/issues?q=label%3Askill-request).

## How skills work

[Agent Skills](https://agentskills.io/specification) is the format, and it is an open one: a folder containing a `SKILL.md` with YAML frontmatter (`name`, `description`) and instructions in markdown. Claude, OpenAI Codex, Gemini CLI, Devin and Cursor all read it, and `.agents/skills/` is the shared directory convention between them.

Distribution is the part every vendor still does its own way, so this repo carries all of them at once:

- **Claude plugin marketplace** — `.claude-plugin/marketplace.json` makes the repo installable as one plugin in Claude Code, the Claude desktop app and claude.ai. The plugin also declares the ShiftControl MCP server, so the skills and the connection they need arrive together
- **Vendor-neutral installer** — the [skills installer](https://github.com/vercel-labs/skills) writes the skills into whichever directory your agent uses
- **Git and `.agents/skills/`** — clone a skill folder straight into a repo for Devin, Codex or Gemini CLI
- **Zip per skill** — attached to every [release](https://github.com/ShiftControl-io/skills/releases/latest) for drag-and-drop upload

[INSTALL.md](INSTALL.md) has setup instructions for each.

Every skill in this repo follows three rules:

- **Assumes the ShiftControl MCP server is installed and authenticated** — see INSTALL.md
- **Proposes changes for human approval before any write** — no silent mutations
- **Records a short note on each change** — so the next person to look at the app's record can see where the updated values came from

## What the ShiftControl connector can do

The plugin connects to the full ShiftControl MCP server, not just the tools the invoice skill uses. The tools that can make changes use your existing permissions. Claude asks you to approve the specific action before making a change.

- **Send emails and push requests.** Send directory account activation instructions or password reset emails, and send a verification request to someone's registered push device. Enabling an account that has never been activated can also send an activation email.
- **Post and act on work items.** Create work items, post comments to them, update their status, and approve, deny or cancel them. Denying or canceling an item can also cancel its pending child items.
- **Change access to apps and groups.** Grant or remove app access, archive or restore apps, change ShiftControl roles, and change group membership, nested groups, rules and settings that control who can join, post or see members. People can request or give up their own app or group access through their organization's approval process. Tools can also revoke the signed-in person's Google app authorization or block, unblock, pause or resume blocks on third-party Google apps for the whole organization.
- **Change account access.** Create directory accounts, change sign-in addresses, suspend, restore or unlock accounts, cancel scheduled account changes, sign people out of active sessions, and require a password change.
- **Delete records and accounts.** Permanently delete apps and their assignments and cost records, groups in connected directories, or directory accounts and their associated data, including Google Workspace mail and files. Delete group tags, or delete teams, departments and locations and optionally their directory groups.
- **Update subscription records.** Record costs, billing frequency and contract terms. The connector does not make payments.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). **Signed commits are required.**

## Privacy

The plugin connects your AI assistant to the ShiftControl MCP server at `mcp.shiftcontrol.io`, which works with your ShiftControl data under the [ShiftControl Privacy Policy](https://shiftcontrol.io/privacy-policy).

## License

[Apache 2.0](LICENSE) — use, fork, modify, redistribute freely with attribution.

## Support

- Bug reports and skill requests: [open an issue](https://github.com/ShiftControl-io/skills/issues/new/choose)
- Security issues: see [SECURITY.md](SECURITY.md)
- Questions about ShiftControl: [support@shiftcontrol.io](mailto:support@shiftcontrol.io)
