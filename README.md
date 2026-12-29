# AdPlug for HubSpot, in Grok Bot, Cursor and Gemini CLI

AdPlug is a hosted MCP server that safely connects HubSpot to Grok Bot, Cursor and Gemini CLI. Connect each HubSpot portal once and one connector reaches all of them, so a consultant or agency can ask about every client's CRM in the same chat.

The plugin adds one remote MCP server, `https://api.adplug.app/mcp/hubspot`, and nothing else. There's no code, no script and no hook in it.

## Install in Grok Bot

1. Open **Connect apps** in the sidebar. On your phone, tap your avatar at the top left, then **Connect apps**.
2. Find **AdPlug for HubSpot** and click **Add**.
3. Click **Authenticate** (it says **Authorize** on the phone).
4. Sign in to AdPlug and click **Approve**. The approval screen says "Cursor wants to access your AdPlug account". That's expected: Grok Bot connects apps through Cursor.

You can also add it from a chat. Send your Bot this message:

> Add a custom MCP server called AdPlug HubSpot at https://api.adplug.app/mcp/hubspot

Click **Authorize** on the card it posts, then **Continue**, then sign in to AdPlug in the browser tab that opens and click **Approve**.

## Install in Cursor

Run `/add-plugin adplug-hubspot` in a chat, or add `https://api.adplug.app/mcp/hubspot` as a server in Cursor's MCP settings, or put this in `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "adplug-hubspot": {
      "url": "https://api.adplug.app/mcp/hubspot"
    }
  }
}
```

The first time you connect, a browser tab opens on AdPlug's sign-in. Sign in and click **Approve**.

## Install in Gemini CLI

Run this in your terminal, not inside a Gemini CLI session:

```bash
gemini extensions install https://github.com/adplug-app/adplug-hubspot-plugin
```

Then start Gemini CLI (restart it if it was already open) and run:

```
/mcp auth adplug-hubspot
```

Gemini CLI asks before it opens the sign-in page. The address it shows ends in `supabase.co`, which is AdPlug's sign-in provider. Choose **Yes** and a browser tab opens on AdPlug's sign-in. Sign in and click **Approve**.

You need an AdPlug plan that includes HubSpot (see [What you need](#what-you-need)) and each HubSpot portal connected at [adplug.app/dashboard/connections](https://adplug.app/dashboard/connections?utm_source=gemini-cli&utm_medium=referral&utm_campaign=gemini-extension&utm_content=hubspot).

Gemini CLI uses two files from this repo: `gemini-extension.json`, which has the server address, and `GEMINI.md`, which tells Gemini to find the right account first, then show you a change and wait for your yes before making it.

## What you need

- An AdPlug paid plan. HubSpot isn't on the free plan: Pro connects 3 portals, Max and Agency 10. See [adplug.app/pricing](https://adplug.app/pricing).
- Each HubSpot portal connected once in AdPlug, at [adplug.app/dashboard/connections](https://adplug.app/dashboard/connections). HubSpot asks which portal to connect, and you need Super Admin or App Marketplace Access in it (otherwise HubSpot lets you request access and a Super Admin approves AdPlug once).

There's no API key or client ID to set up. Sign-in is OAuth 2.1 with dynamic client registration and PKCE.

## What your agent can do

- **Every portal from one connector:** list the connected portals, search one portal or all of them at once, and say which portal each answer came from.
- **Search and read the CRM:** contacts, companies, deals, leads, tickets, activities, conversations and commerce records, with filters, sorting and paging.
- **Workflows and goals:** what a workflow enrolls, its triggers and actions, whether it's on, and sales goals with their target and progress.
- **Schema and owners:** record types, pipelines and stages, property names and dropdown values, owners, users and teams.
- **Reports:** SQL over CRM data, plus HubSpot's attribution, campaign, marketing email, content, AI search visibility and buyer intent reports.
- **Changes:** create and update records, tasks, notes, segments, campaigns, marketing emails, properties and pipelines, at most 10 records per change and one portal at a time.

Add AdPlug's ads plugin next to it ([adplug-app/adplug-cursor-plugin](https://github.com/adplug-app/adplug-cursor-plugin)) and the same conversation can put ad spend next to the leads, deals and revenue it produced.

## Example prompts

- "Which open deals in [portal] have had no activity since last month? Show the owner and stage of each one."
- "Break down this month's new contacts in [portal] by original source and lifecycle stage."
- "Compare the pipeline created last month across all my HubSpot portals, each in its own currency."
- "Find contacts in [portal] with no lifecycle stage and prepare an update for them. Show me the preview before anything changes."

## How changes are kept safe

- Every change starts as a preview that names the portal and shows exactly what will change. AdPlug's server only makes a change when the execute tool is called with that preview's ID, within 15 minutes.
- On Max and Agency plans, a team owner can set a teammate to View only for HubSpot. AdPlug then hides and blocks the change tools for that teammate.
- Grok Bot and Cursor can also ask you before a tool runs, depending on your settings.
- Every call is logged on the [usage page](https://adplug.app/dashboard/usage) of your AdPlug dashboard.

## Your data and where it goes

Every tool call goes to one endpoint, `https://api.adplug.app/mcp/hubspot`. Sign-in goes through AdPlug's pages on adplug.app and its sign-in provider, Supabase (named in api.adplug.app's OAuth metadata). The plugin adds no software and runs no scripts on your computer.

AdPlug doesn't keep a copy of your CRM: records go from HubSpot to your agent through AdPlug's servers at api.adplug.app. A change preview is deleted within two days. HubSpot sign-in tokens are stored encrypted.

- Privacy policy: [adplug.app/privacy](https://adplug.app/privacy)
- Terms: [adplug.app/terms](https://adplug.app/terms)
- Data processing agreement: [adplug.app/dpa](https://adplug.app/dpa)

## Support and links

- Email [support@adplug.app](mailto:support@adplug.app) and Daniel Popa, AdPlug's founder, will reply, usually the same business day.
- Website: [adplug.app/integrations/hubspot](https://adplug.app/integrations/hubspot)
- Setup guide: [adplug.app/guides/hubspot-claude](https://adplug.app/guides/hubspot-claude)

AdPlug for HubSpot is an app built for the HubSpot platform by AdPlug. HubSpot is a trademark of HubSpot, Inc.

## Licence

MIT, see [LICENSE](LICENSE). Published by AdPlug, the trading name of MEANDATA IT SRL.
