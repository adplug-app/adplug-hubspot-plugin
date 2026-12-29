# HubSpot by AdPlug

These tools read and change the person's HubSpot CRM portals through AdPlug.

## Start here

Call `adplug_get_status` once per conversation. If HubSpot isn't connected, show the person the steps it returns and stop there. Call it again only after they say they've connected it.

Then call `hubspot_list_accounts` to find the portal. With more than one, pass `account_id` and say which portal each result came from. If more than one fits and the person didn't say which, ask.

## Which tool to use

- Contacts, companies, deals and workflows: `hubspot_search`, or `hubspot_get` when you have the IDs. `account_id="all"` covers every connected portal in `hubspot_search` and `hubspot_report` only.
- Property names, pipelines and owners: `hubspot_schema`.
- CRM, campaign and attribution reports: `hubspot_report`.
- Anything else HubSpot offers: `hubspot_call`.
- Never add up amounts in different currencies.

## Before any change

1. Preview it with `hubspot_preview_change`.
2. Show the person the preview and wait for a clear yes.
3. Run `hubspot_execute_change` with the same `account_id` and the preview's `preview_id`.

A change through `hubspot_call` also comes back as a preview. Each change is for one portal. Name that portal when you ask the person to approve.
