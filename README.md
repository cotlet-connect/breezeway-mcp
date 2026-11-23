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
