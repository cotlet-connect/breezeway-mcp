# Breezeway API integration and MCP server: connect Breezeway to ChatGPT, Claude and any AI agent

Breezeway API integration and MCP server, unofficial, by Cotlet. Your AI works in your own signed-in Breezeway account: cleaning and maintenance tasks, properties, checklists and photos, reservations, costs and reports, on the same screens your login opens. No developer and no Breezeway API key needed. Cotlet is independent and is not affiliated with Breezeway.

**Does Breezeway have an API or an MCP server?** Breezeway has a documented API with webhooks, but you get keys by request form, not in your account (checked 23 Nov 2026). It has no Zapier or Make app, no MCP server and no ChatGPT or Claude app; its own AI, Concierge, answers guest messages.

## What vacation rental managers ask their AI to do in Breezeway

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Tasks from an owner email or guest message | "Create a maintenance task for the broken dishwasher at Lakeview 4 from this owner email and assign it to Tom. Show me first." | When a request comes in |
| What is overdue or at risk | "List open tasks across all properties that are overdue or due before tomorrow's check-ins." | Daily |
| Same-day turnovers | "Check today's same-day turnovers and confirm each one has a cleaning task and a cleaner." | Daily |
| Photo check before arrival | "Check the photos from today's cleans and flag rooms with missing photos or items." | Daily |
| Owner report | "Write the monthly report for the Harbor House owner from its tasks, photos and costs." | Monthly |
| Cleaner pay | "Work out last week's pay per cleaner from task times, hourly for some and per job for others." | Weekly |
| Costs into QuickBooks | "List last month's cleaning and maintenance costs per property, ready for QuickBooks bills." | Monthly |
| Bulk changes | "Raise the cleaning pay rate by $5 on all 2-bedroom properties. Show me before you save." | When rates change |
| Tasks and costs in a spreadsheet | "Put each week's completed tasks with property, cleaner and cost in my Google Sheet." | Your own endpoint, called from Google Sheets |
| Billing check | "List the properties Breezeway bills me for and mark the ones I removed." | Monthly |
| Leaving Breezeway | "Export properties, checklists and task history before I move to another tool." | Once |

Your AI asks you before it sends, books or changes anything. Payments stay in your hands: Cotlet refuses payments.

## Your own Breezeway API, built with Cotlet

Breezeway's API keys come by request, and you need a developer to use them. With Cotlet you build your own: your AI does the job once in your Cloud Browser, you save it as an endpoint, and you call it from Google Sheets, QuickBooks, Hostaway, Guesty, Zapier, Make, n8n, your own code.

Examples you can build in a few minutes (none of them exists until you build it):

| Endpoint you build | What it returns or does |
|---|---|
| `open-tasks` | open tasks across properties with due date and assignee |
| `turnovers-today` | today's check-outs and check-ins with their cleaning tasks |
| `completed-tasks` | completed tasks for a period with property, cleaner, time and cost |
| `task-photos` | photos and checklist items of a task |
| `costs-by-property` | cleaning and maintenance costs per property for a period |
| `create-task` | creates a task on a property and assigns it (writes only after you allow it) |

Call it with your Cotlet API key, JSON in and JSON out:

```bash
curl -X POST https://cotlet.dev/api/v1/custom/open-tasks \
  -H "Authorization: Bearer $COTLET_API_KEY" -H "Content-Type: application/json" -d '{}'
```

Limits: one call runs up to 90 seconds, writes wait for your consent, payments are blocked. Start here: https://cotlet.dev/app/custom-api/new?app=breezeway

## Connect in 2 minutes

Sign up at https://cotlet.dev, sign in to Breezeway once in your Cloud Browser, then add Cotlet to your AI.

### Claude

Settings → Connectors → Add custom connector, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev.

### ChatGPT

Open Plugins in ChatGPT, choose Create as a plugin, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev. No API key needed.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Breezeway tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"breezeway":{"command":"uvx","args":["breezeway-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t breezeway-mcp .
docker run -i --rm -e COTLET_API_KEY breezeway-mcp
```

Tools: `breezeway_guide`, `breezeway_status`, `breezeway_open`, `breezeway_read`, `breezeway_click`, `breezeway_type`, `breezeway_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install breezeway-mcp        # or run it once: uvx breezeway-mcp connect
breezeway-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 breezeway_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 breezeway_agent.py status    # is Breezeway ready in your Cotlet.dev account
python3 breezeway_agent.py guide     # Breezeway screens and sign-in link
python3 breezeway_agent.py read      # open Breezeway, read the page, close the browser
python3 breezeway_agent.py tools     # list Cotlet.dev tools
python3 breezeway_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Breezeway

These are real jobs Breezeway users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Breezeway account.

### Tasks and turnovers

#### Can ChatGPT or Claude create and assign Breezeway tasks from a guest message or an email from an owner?

Yes. With Cotlet, ChatGPT or Claude reads the message, creates the task on the right property in your signed-in Breezeway account and assigns it to the person you name. Nothing changes until you say yes.

Ask your agent: "Read this owner email, create a maintenance task in Breezeway on the right property, due Friday, and assign it to Leo. Show me first."

As an API endpoint: Yes. Save the task creation as an endpoint in Cotlet and call it from n8n, Make or Zapier whenever a new owner email arrives.

#### Can AI read all my open Breezeway tasks across properties and tell me what is overdue or about to be missed?

Yes. With Cotlet, your agent reads the Tasks screens in your signed-in Breezeway account, lists open tasks that are overdue or due before the next check-in, and checks that each same-day turnover has a cleaning task.

Ask your agent: "List all open Breezeway tasks that are overdue or due before the next check-in, grouped by property, oldest first."

As an API endpoint: Yes. Save the overdue check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get the list in Slack.

#### Can AI check the photos my cleaners upload in Breezeway and flag a missing item or a dirty room before the guest arrives?

Yes. Breezeway checklists can require photos, and a cleaner uploads them from the mobile app. With Cotlet, your agent opens the finished task, looks at the photos and checklist and flags missing photos, missing items or a room that looks dirty. An automation can run this every hour in the cloud. It cannot smell or touch the room.

Ask your agent: "Open today's finished Breezeway turnovers, check the photos against each checklist and list any missing photo or visible problem."

#### Can I stop Breezeway from sending a cleaning cancellation on a same-day turnover?

Yes. Breezeway handles reservation changes through its Auto-Scheduling Rules, which you adjust by hand. With Cotlet, your agent opens those rules in your signed-in Breezeway account, shows what each does for same-day turns and changes the one you pick. Nothing is changed until you say yes.

Ask your agent: "Open my Breezeway Auto-Scheduling Rules and show which rule cancels a cleaning when a same-day turnover changes. Do not change anything yet."

#### Can Breezeway unblock my calendar automatically once the cleaner has finished, using my smart lock or the clean status?

Yes. Breezeway shows no calendar unblock after a finished clean. With Cotlet, an automation in the cloud checks every hour for cleans marked done in Breezeway and unblocks the matching dates in your PMS, signed in in the same browser. Nothing is unblocked until you say yes to the rule once. After that it runs on its own.

Ask your agent: "List Breezeway cleans finished today and the matching dates still blocked in my PMS calendar. Do not unblock anything yet."

As an API endpoint: Yes. Save the finished-cleans list as an endpoint in Cotlet and call it every hour from n8n or Make.

#### Can Breezeway deduct standard supplies like paper towels from inventory on every clean without the cleaner entering them?

Partly. Breezeway has inventory tracking and supply markups, and the cleaner records supplies on the task. With Cotlet, your agent reads the supplies used on finished tasks and the stock left per property, and lists what to reorder. Cotlet cannot make Breezeway deduct supplies by itself. It does not change how the app counts.

Ask your agent: "From this week's finished Breezeway tasks, add up the supplies used per property and list which ones need reordering."

As an API endpoint: Yes. Save the supplies count as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier.

### Booking systems and costs

#### How do I connect Breezeway to Hostaway so every booking creates a cleaning task and cancelled bookings remove it?

Yes. Breezeway builds tasks from reservations by its own rules. With Cotlet, an automation compares upcoming Hostaway bookings with Breezeway tasks every hour in the cloud, creates the missing tasks and removes the ones left after a cancellation. Nothing is created or removed until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Compare next week's Hostaway bookings with my Breezeway tasks and list bookings with no cleaning task and tasks for cancelled bookings."

As an API endpoint: Yes. Save the comparison as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier.

#### How do I connect Breezeway to Guesty so task updates and costs flow back into Guesty?

Yes. Breezeway's Guesty integration pushes tasks, expenses and task messages on its own. With Cotlet, an automation checks both accounts every day in the cloud and adds the tasks or costs that did not arrive in Guesty. Nothing is added until you say yes to the rule once. After that it runs on its own.

Ask your agent: "List this month's Breezeway tasks with costs that do not show in Guesty, with property, task and amount."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it weekly from n8n, Make or Zapier.

#### How do I make OwnerRez owner stays create cleaning tasks in Breezeway instead of syncing as holds?

Yes. Breezeway builds tasks from reservations that come from your PMS, and OwnerRez owner stays sync as holds. With Cotlet, an automation reads new owner stays in OwnerRez every hour in the cloud and creates the cleaning tasks in Breezeway. Nothing is created until you say yes to the rule once. After that it runs on its own.

Ask your agent: "List my OwnerRez owner stays for next month and create a cleaning task in Breezeway after each checkout. Show me the list first."

#### How do I connect Breezeway to QuickBooks so cleaning and maintenance costs become bills automatically?

Yes. Breezeway can push tasks to QuickBooks bills on its own. With Cotlet, your agent also reads the month's cleaning and maintenance costs per property in Breezeway and enters the bills in QuickBooks, signed in in the same Cloud Browser. Nothing is entered until you say yes.

Ask your agent: "Take last month's Breezeway cleaning and maintenance costs per property and create a bill in QuickBooks for each. Show me the list first."

As an API endpoint: Yes. Save the monthly cost read as an endpoint in Cotlet and call it on the first of each month from n8n or Make.

#### Why is Breezeway still billing me for a property I removed, and how do I audit what I am charged per property?

Yes. Breezeway bills per property from the connected PMS. With Cotlet, your agent lists the properties active in your signed-in Breezeway account next to the ones in your signed-in PMS, so you can see which is still counted. An automation can repeat this each month in the cloud. Cotlet cannot change your billing, and it does not pay.

Ask your agent: "List every property in my Breezeway account with its status and compare it with my PMS property list. Show which ones look removed."

### Owners, guests and payroll

#### Can AI write my owner report from Breezeway tasks, photos and costs each month?

Yes. Breezeway's Insights have owner reports with CSV download. With Cotlet, your agent reads the month's tasks, photos and costs for each property and writes a plain-language report per owner. Nothing is sent until you say yes.

Ask your agent: "Write last month's owner report for Ocean View 2B from its Breezeway tasks, photos and costs. Do not send it."

As an API endpoint: Yes. Save the monthly property read as an endpoint in Cotlet and call it on the first of each month from n8n, Make or Zapier.

#### Can AI work out what each cleaner should be paid from Breezeway task times when some are hourly and some per job?

Yes. Breezeway Payments can pay per task, hourly or at a piece rate on completion. With Cotlet, your agent reads each cleaner's finished tasks and times in Breezeway and works out what each should get, as a table or Google Sheet. An automation can do it every week in the cloud. Cotlet does not pay anyone.

Ask your agent: "From last week's finished Breezeway tasks, work out each cleaner's pay. Hourly for Ana and Leo, per job for the rest."

As an API endpoint: Yes. Save the pay calculation as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### Can AI answer my guests using the property details in Breezeway without escalating everything to me?

Yes. Breezeway has its own Concierge for guest messages. With Cotlet, your agent reads each new guest message and the property's details in your Breezeway account and sends the reply, and passes to you only what the details do not answer. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Draft a reply to the guest at Pine Cabin who asked about early check-in, using the property details in Breezeway. Send nothing yet."

#### How do I keep cleaners using Breezeway when they prefer WhatsApp or texting me?

Yes. Breezeway has a cleaner app in 10 languages. With Cotlet, an automation reads each cleaner's tasks for the day every morning in the cloud and sends them a short message on WhatsApp Web, signed in in the same browser. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "List tomorrow's Breezeway tasks per cleaner and write a short WhatsApp message for each with property, time and checklist notes."

As an API endpoint: Yes. Save the daily task list as an endpoint in Cotlet and call it every evening from n8n or Make to feed your WhatsApp tool.

### Exports and bulk changes

#### How do I export all Breezeway tasks with costs for last month and have the same export emailed every week?

Yes. Breezeway has Export Scheduled Reports, which email a task list as CSV. With Cotlet, your agent also reads tasks and costs in your signed-in Breezeway account and fills a Google Sheet with them. Nothing is added until you say yes.

Ask your agent: "Export all Breezeway tasks from last month with property, type, assignee and cost and add them to my Google Sheet."

As an API endpoint: Yes. Save the export as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to update the sheet.

#### How do I change pay rates or task requirements for 100 properties in Breezeway at once?

Yes. Breezeway has Bulk Edit Properties for templates. With Cotlet, your agent opens each property in your signed-in account and makes the same change to pay rates or task requirements where the bulk screen does not cover it. Nothing is changed until you say yes to the list. After that it does all 100 on its own.

Ask your agent: "Open each Breezeway property on this list and set the same pay rate on its turnover clean. Show me the list first."

#### How do I upload past or missing reservations into Breezeway from a CSV file?

Yes. Breezeway has a Reservation Uploader that takes a CSV, and support must enable it for your account. With Cotlet, your agent adds the reservations one by one in Breezeway from your file. Nothing is created until you say yes. After that it adds all of them on its own.

Ask your agent: "Add the reservations in this CSV to Breezeway with property, check-in and check-out. Show me the first five first."

#### How do I move my checklists, properties and task history out of Breezeway to another tool?

Yes. Breezeway's help centre shows no export for all data on exit. With Cotlet, your agent goes through your signed-in account and saves properties, checklists and past tasks as files you keep, so you can switch without losing your history.

Ask your agent: "Save my Breezeway properties, checklists and last year's tasks as separate CSV files before I switch tools."

## Questions from Breezeway managers
**Does Breezeway have an API?**

Yes, with webhooks, but you request keys by form and need a developer to use it (checked 23 Nov 2026). With Cotlet you build your own endpoints in your signed-in Breezeway account, no keys needed.

**Does Breezeway work with Zapier, Make or ChatGPT?**

Breezeway has no Zapier or Make app and no ChatGPT or Claude app. Cotlet works in the ChatGPT and Claude apps and any MCP client, and your own endpoints work from Zapier, Make or n8n.

**Can AI create Breezeway tasks from an owner email or guest message?**

Yes. Your AI reads the message, creates the task on the right property and assigns it, after you check it.

**Can AI flag Breezeway tasks at risk before check-in?**

Yes. It lists open tasks that are overdue or due before the next check-in and checks that each same-day turnover has a cleaning task.

**Can AI write my Breezeway owner reports?**

Yes. It writes the month's report for each owner from tasks, photos and costs in Breezeway.

**How do I get Breezeway costs into QuickBooks?**

Your AI lists the month's cleaning and maintenance costs per property, ready for your QuickBooks bills or your bookkeeper.

## Find it on

- [Breezeway MCP server on Cotlet.dev](https://cotlet.dev/integrations/breezeway-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=breezeway&utm_content=find)
- [Breezeway API with Cotlet](https://cotlet.dev/integrations/api/breezeway?utm_source=github&utm_medium=readme&utm_campaign=breezeway&utm_content=find)
- [Does Breezeway have an API or MCP server?](https://cotlet.dev/api-mcp-status/breezeway?utm_source=github&utm_medium=readme&utm_campaign=breezeway&utm_content=find)
- [PyPI package breezeway-mcp](https://pypi.org/project/breezeway-mcp/)

## More short-term rental apps on Cotlet

- [Turno MCP](https://github.com/cotlet-connect/turno-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
