# CleanerPlanner API integration and MCP server: connect CleanerPlanner to ChatGPT, Claude and any AI agent

**CleanerPlanner API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your CleanerPlanner account.** CleanerPlanner has no official MCP server, no ChatGPT or Claude app and no public API we could find; data leaves as CSV from the Export buttons (checked 27 Nov 2026). Cotlet.dev connects your own signed-in CleanerPlanner account to any AI agent, so you ask in plain words and the AI helps you prepare tomorrow's worksheet in route order, find Direct Debit payments that did not match, pre-invoice completed jobs and check customer exports.

## What you can ask

> Create the worksheet of jobs due tomorrow for round 3, put them in route order and tell me which addresses could not be found.

> Run Optimise on tomorrow's worksheet and list the addresses it could not place so I can correct them.

> Pre-invoice all completed jobs on today's worksheet and email the invoices, but show me the list before sending.

> Create and email a quote for this new customer for exteriors and gutters with the prices from my price list.

> List customers whose GoCardless payment was taken but not matched to an invoice in CleanerPlanner, and tell me which ones to sync.

## What owners of window cleaning and other round based cleaning businesses ask their AI to do in CleanerPlanner

From owners of window cleaning and other round based cleaning businesses' posts on Reddit, forums, review sites and the CleanerPlanner help center (checked 27 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Tomorrow's worksheet of due jobs | "Create the worksheet of jobs due tomorrow for round 3, put them in route order and tell me which addresses could not be found." | When you ask |
| Optimise the route and fix bad addresses | "Run Optimise on tomorrow's worksheet and list the addresses it could not place so I can correct them." | When you ask |
| Invoice customers after the round | "Pre-invoice all completed jobs on today's worksheet and email the invoices, but show me the list before sending." | When you ask |
| Quotes for new customers | "Create and email a quote for this new customer for exteriors and gutters with the prices from my price list." | When you ask |
| Direct Debit payments that did not sync | "List customers whose GoCardless payment was taken but not matched to an invoice in CleanerPlanner, and tell me which ones to sync." | Weekly |
| Reminder texts the day before | "Send tomorrow's customers a text that we are coming, using my template, after I check the list." | Daily |
| Customers to Mailchimp for a price rise | "Export my customers and sync them to my Mailchimp audience so I can send the price increase email." | Your own endpoint, called from a sheet or n8n |
| MTD for Income Tax figures | "Prepare the quarterly income and expense figures for MTD from the Reports tab and list transactions without a category." | Quarterly |
| Move my round data from or to another app | "Export customers, jobs and transactions as CSV for the Squeegee import and check for blank frequencies." | Your own endpoint, called from a sheet or n8n |
| Weekly backup of my account | "Download my account backup and tell me the date and size of the file." | Weekly |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## CleanerPlanner API

CleanerPlanner has no public API we could find; the Customer, Jobs and Transactions tabs each have an Export button that downloads a CSV (checked 27 Nov 2026). With Cotlet.dev you build your own CleanerPlanner API: show your AI agent a job once in your signed-in CleanerPlanner account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/cleanerplanner

Endpoints you can build in a few minutes (none of them exists until you build it):

- `unmatched-payments`: GoCardless payments not matched to an invoice
- `customers-export`: Customers of a round as a list for Mailchimp or a price rise

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/unmatched-payments`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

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

This repo is a real MCP server. It speaks MCP over stdio, lists its CleanerPlanner tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"cleanerplanner":{"command":"uvx","args":["cleanerplanner-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t cleanerplanner-mcp .
docker run -i --rm -e COTLET_API_KEY cleanerplanner-mcp
```

Tools: `cleanerplanner_guide`, `cleanerplanner_status`, `cleanerplanner_open`, `cleanerplanner_read`, `cleanerplanner_click`, `cleanerplanner_type`, `cleanerplanner_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install cleanerplanner-mcp        # or run it once: uvx cleanerplanner-mcp connect
cleanerplanner-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 cleanerplanner_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 cleanerplanner_agent.py status    # is CleanerPlanner ready in your Cotlet.dev account
python3 cleanerplanner_agent.py guide     # CleanerPlanner screens and sign-in link
python3 cleanerplanner_agent.py read      # open CleanerPlanner, read the page, close the browser
python3 cleanerplanner_agent.py tools     # list Cotlet.dev tools
python3 cleanerplanner_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in CleanerPlanner

These are real jobs CleanerPlanner users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in CleanerPlanner account.

### Rounds and worksheets

#### Can AI create tomorrow's worksheet of due jobs in CleanerPlanner and put the jobs in route order?

Yes. In CleanerPlanner you pick Jobs, choose Due and add the jobs to a worksheet. With Cotlet, your agent does this for the round and date you name, orders the jobs and lists addresses that could not be found. Nothing is created until you say yes.

Ask your agent: "Create the CleanerPlanner worksheet of jobs due tomorrow for round 3, put them in route order and list addresses that could not be found."

As an API endpoint: Yes. Save the worksheet step as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier with the round and the date.

#### How do I run Optimise in CleanerPlanner and fix the addresses it cannot find?

Yes. CleanerPlanner's Optimise orders a worksheet by itself, but some addresses cannot be found. With Cotlet, your agent runs Optimise on tomorrow's worksheet, lists the addresses it could not place and proposes a correction for each. Nothing changes until you say yes.

Ask your agent: "Run Optimise on tomorrow's CleanerPlanner worksheet and list the addresses it could not place, with a suggested fix for each."

As an API endpoint: Yes. Save the address check as an endpoint in Cotlet and call it every evening from n8n, Make or a script to get the bad addresses by email.

### Quotes and invoices

#### How do I invoice all my customers in CleanerPlanner after the round without doing each one by hand?

Yes. CleanerPlanner can pre-invoice customers for jobs on a worksheet. With Cotlet, your agent lists the completed jobs on today's worksheet, creates the invoices and emails them. Nothing is sent until you say yes to the list.

Ask your agent: "Pre-invoice all completed jobs on today's CleanerPlanner worksheet and show me the list of invoices before anything is emailed."

As an API endpoint: Yes. Save the invoice run as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier after the round is marked done.

#### Can AI create and email a quote for a new customer in CleanerPlanner?

Yes. With Cotlet, your agent opens Quotes & Invoices in your signed-in CleanerPlanner account, adds the customer, picks services such as exteriors and gutters with your prices and prepares the quote. Nothing is sent until you say yes.

Ask your agent: "Create a CleanerPlanner quote for this new customer for exteriors and gutters with my usual prices. Do not email it yet."

### Payments and texts

#### How do I find GoCardless payments that did not match an invoice in CleanerPlanner?

Yes. CleanerPlanner has a sync for missing GoCardless payments. With Cotlet, your agent reads your Transactions and invoices, lists customers whose Direct Debit was taken but not matched and tells you which ones to sync. Nothing is synced until you say yes.

Ask your agent: "List CleanerPlanner customers whose GoCardless payment was taken but not matched to an invoice, and tell me which to sync."

As an API endpoint: Yes. Save the unmatched payments list as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier to post it to Slack.

#### Can AI send my customers a text from CleanerPlanner the day before we come?

Partly. CleanerPlanner sends texts through its Webex SMS integration, and each text costs credits. With Cotlet, your agent builds tomorrow's customer list every afternoon in the cloud and writes the text from your template. The sending itself runs through that SMS service, which Cotlet does not drive. Nothing is sent until you say yes.

Ask your agent: "List tomorrow's CleanerPlanner customers and write the we are coming text from my template for each. Do not send."

As an API endpoint: Yes. Save tomorrow's customer list as an endpoint in Cotlet and call it every afternoon from n8n, Make or Zapier to send the texts through your SMS tool.

### Customers and data

#### How do I get my CleanerPlanner customers into Mailchimp to send a price rise email?

Yes. CleanerPlanner has a Mailchimp export under Integrations. With Cotlet, your agent exports your customers and adds them to your Mailchimp audience, both signed in in your Cloud Browser. Nothing is added until you say yes.

Ask your agent: "Export my CleanerPlanner customers and add them to my Mailchimp audience so I can send the price increase email."

As an API endpoint: Yes. Save the customer export as an endpoint in Cotlet that returns the list as JSON, and call it from n8n or Make to refresh your Mailchimp audience.

#### How do I move my customers, jobs and transactions out of CleanerPlanner to another app?

Yes. CleanerPlanner's Customer, Jobs and Transactions tabs each have an Export button that downloads a CSV. With Cotlet, your agent runs all three exports and checks the customers for blank frequencies before you import elsewhere.

Ask your agent: "Export my CleanerPlanner customers, jobs and transactions as CSV files and list customers with a blank frequency."

As an API endpoint: Yes. Save the export as an endpoint in Cotlet that returns each tab as JSON, and call it from n8n, Make or a script when you need a fresh copy.

#### How do I back up my CleanerPlanner account every week without forgetting?

Yes. CleanerPlanner backs up through Settings, Account, Download account. With Cotlet, your agent downloads the file to a folder you keep and tells you its date and size.

Ask your agent: "Download my CleanerPlanner account backup and tell me the date and size of the file."

As an API endpoint: Yes. Save the backup as an endpoint in Cotlet and call it every Sunday from n8n, Make or Zapier to get the file and a confirmation.

### Reports and tax

#### Can AI prepare my quarterly MTD for Income Tax figures from CleanerPlanner?

Yes. CleanerPlanner has an MTD for Income Tax tab in Reports, and you file each quarter by following its instructions. With Cotlet, your agent reads the quarter's income and expenses, lists transactions without a category and puts the figures in a Google Sheet. An automation can repeat it each quarter. It is not tax advice. The filing stays with you.

Ask your agent: "Read this quarter's income and expenses in CleanerPlanner Reports and list every transaction without a category."

As an API endpoint: Yes. Save the quarterly summary as an endpoint in Cotlet and call it from n8n, Make or a script at the end of each quarter.

## Questions from CleanerPlanner users

**Does CleanerPlanner have an API?**

CleanerPlanner has no public API we could find; the Customer, Jobs and Transactions tabs each have an Export button that downloads a CSV (checked 27 Nov 2026). With Cotlet.dev you build your own CleanerPlanner API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/cleanerplanner

**How do I connect CleanerPlanner to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to CleanerPlanner once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no CleanerPlanner API key.

**Is there a way to use Claude with CleanerPlanner?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own CleanerPlanner account.

**Is there a CleanerPlanner MCP server?**

CleanerPlanner has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own CleanerPlanner account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does CleanerPlanner have an API or MCP server I can use for my window cleaning business?**

CleanerPlanner has no official MCP server and no public API we could find (checked 27 Nov 2026). Data leaves as CSV from the Export buttons. Cotlet.dev works in your account in a browser and can run the same exports and screens for you.

**Can ChatGPT or Claude send my reminder texts from CleanerPlanner?**

It can prepare the list and the text. It sends only after you approve, because texts go to your customers and cost credits.

## Find it on

- [CleanerPlanner on Cotlet.dev](https://cotlet.dev/integrations/mcp/cleanerplanner?utm_source=github&utm_medium=readme&utm_campaign=cleanerplanner&utm_content=find)
- [PyPI package cleanerplanner-mcp](https://pypi.org/project/cleanerplanner-mcp/)
- [Odel](https://odel.app/modules/cotlet/cleanerplanner)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/cleanerplanner/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/cleanerplanner?utm_source=github&utm_medium=readme&utm_campaign=cleanerplanner

Start free: https://cotlet.dev/signup?app=cleanerplanner&utm_source=github&utm_medium=readme&utm_campaign=cleanerplanner
