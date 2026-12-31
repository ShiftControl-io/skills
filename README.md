# ShiftControl Skills

> Let your AI assistant manage your SaaS. These skills connect Claude, Cursor, ChatGPT, and other AI tools to [ShiftControl](https://shiftcontrol.io) so you can update subscription costs, audit spend, and reconcile your records with real invoices — through natural conversation, with you approving every change.

## What you can do today

- **Stop chasing invoices through your inbox.** Ask your AI to *"refresh my subscription info from my recent invoices"* and it'll search your email **and your Xero bills**, match each invoice to an app in ShiftControl, show you exactly what would change (e.g. Slack $8/user/mo → $7/user/mo, contract through 2027-03-15), and update only what you approve. Each change records a short note in the app explaining where the new values came from.
- **Know who holds which license and role.** Ask *"set up licenses and roles for Notion"* and your AI drafts the plans and roles, matches your team to them, and shows you paid seats nobody is using. It can also merge apps you once split by plan into one.
- **Keep up with new apps.** Ask *"what new apps are my users signing up for?"* and your AI shows what is catching on, spots several apps doing the same job, and helps you add, snooze or dismiss each one.
- **Never miss a renewal.** Ask *"which contracts end in the next 90 days?"* for the dates, the cost and the owner, plus the records that are missing something.
- **Review who has access.** Go through one app before you renew it, or check everything a leaver still has: apps, groups, admin roles, and the things only they own.
- **Help every user help themselves.** Your users can ask what they have access to, find and request apps and groups, and remove outside apps that can still read their work email or files.
- **Ask someone else to find your invoices.** If the invoices live in the bookkeeper's Xero or finance's inbox, your AI writes a request they can run themselves. They send back one file; you review the proposed changes as usual. They never need a ShiftControl login, and nothing is written on their side.
- **Use the AI tool you already use.** Claude Desktop, Claude Code, Cursor, Windsurf, Cline, Continue.dev, ChatGPT, Gemini — see [INSTALL.md](INSTALL.md) for your tool.
- **Sign in once.** Connecting takes a single OAuth click through your normal ShiftControl login. Your AI gets exactly the permissions you already have — nothing more.

## Quick start

1. **Connect your AI to ShiftControl** — one-time MCP server install. The Claude plugin in step 2 brings the server with it, so in Claude you can skip straight there and just approve the connection. [INSTALL.md](INSTALL.md) has step-by-step for every other AI tool.
2. **Install the skills** — in Claude, add this repo as a plugin marketplace and install **ShiftControl**. In Claude Code 2.1.275 or later, one line does both: `/plugin install shiftcontrol --marketplace ShiftControl-io/skills`. For other tools, use the vendor-neutral installer, a skill zip, or copy and paste. See [INSTALL.md](INSTALL.md) for each option.
3. **Just ask.** *"Refresh my ShiftControl subscriptions from my recent invoices."* Your AI follows the skill, calls ShiftControl on your behalf, shows you what would change, and waits for your green light.

## Example prompts

- *"What new apps are my users signing up for? Help me clear the discovery list."*
- *"Which contracts end in the next 90 days, and what do they cost?"*
- *"Who still needs Acme CRM? We renew next month."*
- *"jamie@example.com left last week. What do they still have?"*
- *"Refresh my ShiftControl subscription costs from my recent invoices."*
- *"Set up licenses and roles for Notion from this member export."*
- *"I need something for making diagrams. What can I ask for?"*
- *"Which outside apps can read my work email?"*

Your AI shows you what it plans to change and waits for your approval before it writes anything.

## Available skills

**For admins**

| Skill | What it does | Status |
|---|---|---|
| [`refresh-subscription-info`](skills/refresh-subscription-info/) | Finds SaaS invoices — in email, in Xero bills, or in a file a colleague collected — and proposes ShiftControl subscription updates (cost, billing frequency, contract terms, notes). | v0.3.1 |
| [`set-up-app-access`](skills/set-up-app-access/) | Sets up licenses, roles and prices for an app, records who holds each one, and merges apps that were split by plan. | v0.1.0 |
| [`triage-app-discovery`](skills/triage-app-discovery/) | Shows which new apps users are adopting, then helps you add, snooze or dismiss each one. | v0.1.0 |
| [`review-renewals-and-costs`](skills/review-renewals-and-costs/) | Lists the contracts that end soon, totals your app costs, and finds missing or out-of-date records. | v0.1.0 |
| [`review-app-access`](skills/review-app-access/) | Reviews who has an app, how they got it and what they hold, and records a decision for each user. | v0.1.0 |
| [`check-leaver-access`](skills/check-leaver-access/) | Finds the apps, groups, roles and ownership a leaver still has in ShiftControl, helps you close the gaps, and lists what to check by hand. | v0.1.0 |

**For every user**

| Skill | What it does | Status |
|---|---|---|
| [`my-apps-and-groups`](skills/my-apps-and-groups/) | Explains your own apps and groups, finds what else you can ask for, and sends the request. | v0.1.0 |
| [`review-my-app-permissions`](skills/review-my-app-permissions/) | Explains which outside apps can reach your work Google account, and removes the ones you no longer need. | v0.1.0 |

More coming. See [open skill proposals](https://github.com/ShiftControl-io/skills/issues?q=label%3Askill-request).

## How skills work

[Agent Skills](https://agentskills.io/specification) is the format, and it is an open one: a folder containing a `SKILL.md` with YAML frontmatter (`name`, `description`) and instructions in markdown. Claude, OpenAI Codex, Gemini CLI, Devin and Cursor all read it, and `.agents/skills/` is the shared directory convention between them.

Distribution is the part every vendor still does its own way, so this repo carries all of them at once:

- **Claude plugin marketplace** — `.claude-plugin/marketplace.json` makes the repo installable as one plugin in Claude Code, the Claude desktop app and claude.ai. The plugin also declares the ShiftControl MCP server, so the skills and the connection they need arrive together
- **Vendor-neutral installer** — the [skills installer](https://github.com/vercel-labs/skills) writes the skills into whichever directory your agent uses
- **Git and `.agents/skills/`** — clone a skill folder straight into a repo for Devin, Codex or Gemini CLI
- **Zip per skill** — attached to every [release](https://github.com/ShiftControl-io/skills/releases/latest) for drag-and-drop upload

[INSTALL.md](INSTALL.md) has setup instructions for each.

Every skill in this repo follows two rules:

- **Assumes the ShiftControl MCP server is installed and authenticated** — see INSTALL.md
- **Proposes changes for human approval before any write** — no silent mutations

Skills that update costs or licenses can also add a short note to the app's record that says where the new values came from.

## What the ShiftControl connector can do

The plugin connects to the full ShiftControl MCP server, not just the tools these skills use. The tools that can make changes use your existing permissions. Your AI asks you to approve the specific action before making a change.

- **Send emails and push requests.** Send directory account activation instructions or password reset emails, and send a verification request to someone's registered push device. Enabling an account that has never been activated can also send an activation email.
- **Post and act on work items.** Create work items, post comments to them, update their status, and approve, deny or cancel them. Denying or canceling an item can also cancel its pending child items.
- **Change access to apps and groups.** Grant or remove app access, archive or restore apps, change ShiftControl roles, and change group membership, nested groups, rules and settings that control who can join, post or see members. People can request or give up their own app or group access through their organization's approval process. Tools can also revoke the signed-in person's Google app authorization or block, unblock, pause or resume blocks on third-party Google apps for the whole organization.
- **Change account access.** Create directory accounts, change sign-in addresses, suspend, restore or unlock accounts, cancel scheduled account changes, sign people out of active sessions, and require a password change.
- **Delete records and accounts.** Permanently delete apps and their assignments and cost records, groups in connected directories, or directory accounts and their associated data, including Google Workspace mail and files. Delete group tags, or delete teams, departments and locations and optionally their directory groups.
- **Update subscription records.** Record costs, billing frequency and contract terms. The connector does not make payments.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). **Signed commits are required.**

## What the skills read, send and save

The skills are written instructions. They contain no scripts or hooks, and they run nothing in the background.

- **ShiftControl.** Every skill reads your ShiftControl records through the connector. ShiftControl is the only service they change, and only after you approve.
- **Email and Xero.** Only `refresh-subscription-info` looks for invoices there, and `set-up-app-access` can use the same steps for prices and seat counts. They use the email and Xero connectors you connected yourself, and only read. Invoice PDFs are read from a temporary file, which is deleted afterwards.
- **What goes from an invoice to ShiftControl.** Cost, currency, billing frequency, contract end date, and a one-line note that names the vendor and invoice date. If a colleague collected the invoice, the note also names them. The invoice and the email are not sent.
- **A vendor's own connector or API.** If you have connected one, `set-up-app-access` can read licenses, prices and members from it. It only reads.
- **Files you provide.** A member export, a screenshot or a colleague's collection file is read only when you share it for that task. When you collect invoice details for someone else, the skill makes a file, shows it to you, and leaves the sending to you.
- **Websites.** `set-up-app-access` and `triage-app-discovery` can look at a vendor's public pages. `review-my-app-permissions` can look up a permission in Google's public documentation. A link inside an invoice email is opened only if you say yes.
- **Scheduled reports.** Some skills offer to set up a repeating report in your AI tool. It is created only if you agree, and it never changes anything.

## Privacy

The plugin connects your AI assistant to the ShiftControl MCP server at `mcp.shiftcontrol.io`, which works with your ShiftControl data under the [ShiftControl Privacy Policy](https://shiftcontrol.io/privacy-policy).

## License

[Apache 2.0](LICENSE) — use, fork, modify, redistribute freely with attribution.

## Support

- Bug reports and skill requests: [open an issue](https://github.com/ShiftControl-io/skills/issues/new/choose)
- Security issues: see [SECURITY.md](SECURITY.md)
- Questions about ShiftControl: [support@shiftcontrol.io](mailto:support@shiftcontrol.io)
