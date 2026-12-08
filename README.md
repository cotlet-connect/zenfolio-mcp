# Zenfolio API integration and MCP server: connect Zenfolio to ChatGPT, Claude and any AI agent

**Zenfolio API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Zenfolio account.** Zenfolio has no official MCP server and no ChatGPT or Claude app; its Classic API exists for legacy plans only and the current NextZen plans have no API documentation we found (checked 28 Nov 2026). Cotlet.dev connects your own signed-in Zenfolio account to any AI agent, so you ask in plain words and the AI helps you export all galleries before leaving, chase stuck orders, find galleries nobody bought from, check price lists and list self-fulfilled prints.

## What you can ask

> Galleries > Download originals (https://success.zenfolio.com/hc/en-us/articles/7430784497555-Downloading-Original-Photos-Back-to-Your-Computer)

> Galleries (archived status); support restore (https://www.reddit.com/r/photography/comments/1j19rs2/)

> Galleries (https://success.zenfolio.com/hc/en-us/articles/7430771222419-Accessing-Your-Shared-Gallery)

> Selling > Orders (https://support.zenfolio.com/hc/en-us/articles/7432673420819-Resolving-Order-Problems)

> Marketing > Campaigns (https://success.zenfolio.com/hc/en-us/articles/7430800305811-Creating-Client-Marketing-Campaigns)

## What photographers who sell galleries, prints and downloads through Zenfolio ask their AI to do in Zenfolio

From photographers who sell galleries, prints and downloads through Zenfolio' posts on Reddit, forums, review sites and the Zenfolio help center (checked 28 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Bulk download all galleries before leaving | "Galleries > Download originals (https://success.zenfolio.com/hc/en-us/articles/7430784497555-Downloading-Original-Photos-Back-to-Your-Computer)" | When you ask |
| List archived galleries and restore the ones I need | "Galleries (archived status); support restore (https://www.reddit.com/r/photography/comments/1j19rs2/)" | Monthly |
| Check delivered galleries for wrong photos | "Galleries (https://success.zenfolio.com/hc/en-us/articles/7430771222419-Accessing-Your-Shared-Gallery)" | When you ask |
| Chase print and download orders | "Selling > Orders (https://support.zenfolio.com/hc/en-us/articles/7432673420819-Resolving-Order-Problems)" | Daily |
| Cart reminders and campaigns for delivered galleries | "Marketing > Campaigns (https://success.zenfolio.com/hc/en-us/articles/7430800305811-Creating-Client-Marketing-Campaigns)" | Weekly |
| Orders and sales to a sheet or accounting | "Selling > Orders and payouts (https://success.zenfolio.com/hc/en-us/articles/17765795207699-Selecting-Your-Account-s-Selling-Settings)" | Your own endpoint, called from a sheet or n8n |
| Price list audit across galleries | "Selling > Price lists (https://success.zenfolio.com/hc/en-us/articles/7430771110803-Selling-Self-Fulfilled-Products-through-Zenfolio)" | When you ask |
| Self-fulfilled orders: list what I must print | "Selling > Self-fulfilled (https://support.zenfolio.com/hc/en-us/articles/7432707073683-Selling-Self-Fulfilled-Products)" | Daily |
| New bookings to galleries and contacts | "BookMe (https://zenfolio.com/bookme/customerterms/)" | Daily |
| Cancel account without surprise charges | "Account > Subscription (https://success.zenfolio.com/hc/en-us/articles/21895036502547-Contacting-the-Zenfolio-Customer-Experience-Team)" | When you ask |
| Contacts: who bought, who did not | "Contacts (https://zenfolio.com/features/release-notes/05-25-2022/)" | Your own endpoint, called from a sheet or n8n |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Zenfolio API

Zenfolio documents a Classic API for third-party development on its legacy plans (Basic, Unlimited, Starter); we found no API documentation for the current NextZen plans (checked 28 Nov 2026). With Cotlet.dev you build your own Zenfolio API: show your AI agent a job once in your signed-in Zenfolio account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/zenfolio

Endpoints you can build in a few minutes (none of them exists until you build it):

- `gallery-status`: Galleries with their status, photos and last opened date
- `orders-to-chase`: Recent orders that are unpaid, stuck or have a problem, with the customer contact
- `orders-export`: The orders of a month with client, gallery, items, total and payout, ready for a sheet
- `price-list-audit`: Galleries with their price list and the items it lacks
- `customer-replies`: Send a reply to a customer with an order problem after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/gallery-status`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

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

This repo is a real MCP server. It speaks MCP over stdio, lists its Zenfolio tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"zenfolio":{"command":"uvx","args":["zenfolio-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t zenfolio-mcp .
docker run -i --rm -e COTLET_API_KEY zenfolio-mcp
```

Tools: `zenfolio_guide`, `zenfolio_status`, `zenfolio_open`, `zenfolio_read`, `zenfolio_click`, `zenfolio_type`, `zenfolio_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install zenfolio-mcp        # or run it once: uvx zenfolio-mcp connect
zenfolio-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 zenfolio_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 zenfolio_agent.py status    # is Zenfolio ready in your Cotlet.dev account
python3 zenfolio_agent.py guide     # Zenfolio screens and sign-in link
python3 zenfolio_agent.py read      # open Zenfolio, read the page, close the browser
python3 zenfolio_agent.py tools     # list Cotlet.dev tools
python3 zenfolio_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Zenfolio

These are real jobs Zenfolio users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Zenfolio account.

### Galleries and archives

#### Can ChatGPT or Claude download the originals of every gallery in my Zenfolio account and tell me which ones are archived?

Partly. Zenfolio sends the originals of one gallery at a time as a link by email, with no single download for the whole account. With Cotlet, your agent goes gallery by gallery in your signed-in account, starts each download and lists which galleries are archived.

Ask your agent: "List every gallery in my Zenfolio account with its status, start the download of the originals for each one, and tell me which are archived."

#### Can ChatGPT or Claude list my archived Zenfolio galleries and request a restore for the ones my clients still open?

Yes. With Cotlet, your agent reads the Galleries screen in your Zenfolio account, lists the archived galleries with their dates and prepares a restore request for each one you pick. Zenfolio support handles the restore. Nothing is requested until you say yes.

Ask your agent: "List my archived Zenfolio galleries with their dates and draft a restore request for the Reyes wedding and the Okafor engagement. Show me before you send."

As an API endpoint: Yes. Save the archived gallery list as an endpoint in Cotlet and call it every month from n8n, Make or Zapier to get it in a Google Sheet.

#### Can ChatGPT or Claude open my restored Zenfolio galleries and flag any photo that is not mine or not from that shoot?

Partly. With Cotlet, your agent opens each restored gallery in your signed-in Zenfolio account, looks at the photos and flags the ones that look out of place, such as another location or a different client. It only reads, and you make the final call on each flag.

Ask your agent: "Open my restored Zenfolio gallery for the Walsh anniversary and flag any photo that does not look like it is from that shoot."

### Orders and sales

#### Can ChatGPT or Claude show this week's unpaid, stuck or problem Zenfolio orders and draft a reply to each customer?

Yes. With Cotlet, your agent reads Selling > Orders in your Zenfolio account, lists this week's orders that are unpaid, stuck or have a problem, and drafts a reply for each customer. Nothing is sent until you say yes.

Ask your agent: "Show my Zenfolio orders from this week that are unpaid, stuck or have a problem, and draft a reply to each customer. Send nothing."

As an API endpoint: Yes. Save the problem order list as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get it in your inbox.

#### Can ChatGPT or Claude put this month's Zenfolio orders in a sheet with client, gallery, items, total and payout?

Yes. With Cotlet, your agent reads the month's orders and payouts in your signed-in Zenfolio account and fills a Google Sheet with client, gallery, items, total and payout. It is a copy you keep, so nothing changes in Zenfolio.

Ask your agent: "Put this month's Zenfolio orders in my Google Sheet, one row each with client, gallery, items, total and payout."

As an API endpoint: Yes. Save the monthly read as an endpoint in Cotlet that returns orders as JSON, and call it on the first of each month from n8n, Make or Zapier.

#### Can ChatGPT or Claude list my self-fulfilled Zenfolio orders that are waiting for me, with sizes and shipping address?

Yes. With Cotlet, your agent reads the self-fulfilled orders in your Zenfolio Selling screens and lists the ones waiting for you, with the print sizes and shipping address of each customer. It only reads, so nothing changes in Zenfolio.

Ask your agent: "List my Zenfolio self-fulfilled orders that are waiting for me, with print sizes, quantity and shipping address."

As an API endpoint: Yes. Save the order list as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get your print list by email.

### Campaigns and price lists

#### Can ChatGPT or Claude find the Zenfolio clients who opened a gallery but bought nothing and set up a reminder campaign?

Yes. Zenfolio has client marketing campaigns under Marketing. With Cotlet, an automation checks every day in the cloud for galleries clients opened without buying and enrolls those clients in the reminder campaign you chose. Nothing is enrolled until you say yes to the rule once. After that it runs on its own, with your computer off.

Ask your agent: "Which Zenfolio clients opened a gallery but bought nothing? Show me the reminder email first and enroll nothing until I approve."

As an API endpoint: Yes. Save the list of galleries with no purchase as an endpoint in Cotlet and call it every week from n8n, Make or Zapier.

#### Can ChatGPT or Claude show which Zenfolio galleries use which price list and which lack my 8x10 or album?

Yes. With Cotlet, your agent reads your galleries and the price lists under Selling in your Zenfolio account, lists which gallery uses which price list and flags the lists that lack an 8x10 or an album. It only reads, so nothing changes in Zenfolio.

Ask your agent: "Show which of my Zenfolio galleries use which price list and flag the galleries whose price list has no 8x10 or no album."

As an API endpoint: Yes. Save the audit as an endpoint in Cotlet that returns galleries with their price list as JSON, and call it monthly from n8n, Make or a script.

### Bookings and contacts

#### Can ChatGPT or Claude list my new Zenfolio BookMe bookings and check that each has a gallery and a contact?

Yes. With Cotlet, your agent reads the new BookMe bookings in your Zenfolio account, checks each one for a matching gallery and contact and lists what is missing. It only reads, so nothing changes in Zenfolio.

Ask your agent: "List my new Zenfolio BookMe bookings from the last 7 days and say for each whether it has a gallery and a contact."

As an API endpoint: Yes. Save the booking check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get the gaps by email.

#### Can ChatGPT or Claude export my Zenfolio contacts and mark who ordered prints in the last 12 months?

Yes. With Cotlet, your agent reads the Contacts screen and the orders of the last 12 months in your signed-in Zenfolio account and gives you a sheet of contacts with a column for who ordered prints. It only reads, so nothing changes in Zenfolio.

Ask your agent: "Export my Zenfolio contacts to a sheet and add a column that says whether each one ordered prints in the last 12 months."

As an API endpoint: Yes. Save the contact read as an endpoint in Cotlet that returns contacts with an ordered flag as JSON, and call it monthly from n8n, Make or Zapier.

### Account and admin

#### Can ChatGPT or Claude show my Zenfolio plan, renewal date and open charges and prepare the cancellation steps?

Yes. With Cotlet, your agent reads your plan, renewal date and charges in the Zenfolio account screens and writes out the cancellation steps in order. The cancellation itself stays with you, because Cotlet does not pay or change a plan.

Ask your agent: "Show my Zenfolio plan, renewal date and any open charges, and write the steps to cancel the account. Do not cancel anything."

#### Can AI keep my Zenfolio account tidy so I spend less time on admin?

Yes. Zenfolio has Zia, an assistant inside the product that answers questions from your account data. With Cotlet, ChatGPT or Claude also works across your other tools: an automation checks every week in the cloud for orders to chase, archived galleries and bookings without a gallery, and sends you one short summary. Nothing changes until you say yes.

Ask your agent: "Check my Zenfolio account and list orders to chase, archived galleries clients still open and bookings with no gallery in one short summary."

As an API endpoint: Yes. Save the weekly check as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to get one summary in your inbox.

## Questions from Zenfolio users

**Does Zenfolio have an API?**

Zenfolio documents a Classic API for third-party development on its legacy plans (Basic, Unlimited, Starter); we found no API documentation for the current NextZen plans (checked 28 Nov 2026). With Cotlet.dev you build your own Zenfolio API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/zenfolio

**How do I connect Zenfolio to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Zenfolio once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Zenfolio API key.

**Is there a way to use Claude with Zenfolio?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Zenfolio account.

**Is there a Zenfolio MCP server?**

Zenfolio has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Zenfolio account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does Zenfolio have an API or MCP server I can use for my business?**

Zenfolio has no official MCP server. The Classic API is documented for legacy plans only, and we found no API for the NextZen plans (checked 28 Nov 2026). Cotlet.dev works in your Zenfolio account in a browser, with no key.

**Can ChatGPT or Claude download all my Zenfolio galleries?**

They can go through your galleries one by one and request each download, as Zenfolio sends originals per gallery as an emailed link. You approve anything that changes.

## Find it on

- [Zenfolio on Cotlet.dev](https://cotlet.dev/integrations/mcp/zenfolio?utm_source=github&utm_medium=readme&utm_campaign=zenfolio&utm_content=find)
- [PyPI package zenfolio-mcp](https://pypi.org/project/zenfolio-mcp/)
- [Odel](https://odel.app/modules/cotlet/zenfolio)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/zenfolio/)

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
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [Revelation Pets MCP](https://github.com/cotlet-connect/revelationpets-mcp)
- [Kennel Connection MCP](https://github.com/cotlet-connect/kennelconnection-mcp)
- [ProPet MCP](https://github.com/cotlet-connect/propet-mcp)
- [PetLinx MCP](https://github.com/cotlet-connect/petlinx-mcp)
- [Taplink MCP](https://github.com/cotlet-connect/taplink-mcp)
- [Ko-fi MCP](https://github.com/cotlet-connect/kofi-mcp)
- [Paperbell MCP](https://github.com/cotlet-connect/paperbell-mcp)
- [CoachAccountable MCP](https://github.com/cotlet-connect/coachaccountable-mcp)
- [Kartra MCP](https://github.com/cotlet-connect/kartra-mcp)
- [WebinarJam MCP](https://github.com/cotlet-connect/webinarjam-mcp)
- [Crowdcast MCP](https://github.com/cotlet-connect/crowdcast-mcp)
- [Maven MCP](https://github.com/cotlet-connect/maven-mcp)
- [Heartbeat MCP](https://github.com/cotlet-connect/heartbeat-mcp)
- [Demio MCP](https://github.com/cotlet-connect/demio-mcp)
- [Lightfolio MCP](https://github.com/cotlet-connect/lightfolio-mcp)
- [GotPhoto MCP](https://github.com/cotlet-connect/gotphoto-mcp)
- [Client Diary MCP](https://github.com/cotlet-connect/clientdiary-mcp)
- [ShootQ MCP](https://github.com/cotlet-connect/shootq-mcp)
- [Session MCP](https://github.com/cotlet-connect/usesession-mcp)
- [Yocale MCP](https://github.com/cotlet-connect/yocale-mcp)
- [Simple Booth MCP](https://github.com/cotlet-connect/simplebooth-mcp)
- [Aisle Planner MCP](https://github.com/cotlet-connect/aisleplanner-mcp)
- [Floranext MCP](https://github.com/cotlet-connect/floranext-mcp)
- [DJ Intelligence MCP](https://github.com/cotlet-connect/djintelligence-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/zenfolio?utm_source=github&utm_medium=readme&utm_campaign=zenfolio

Start free: https://cotlet.dev/signup?app=zenfolio&utm_source=github&utm_medium=readme&utm_campaign=zenfolio
