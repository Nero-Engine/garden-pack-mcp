# Garden Pack

[![Garden Pack MCP connector](https://glama.ai/mcp/connectors/io.github.Nero-Engine/garden-pack/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Nero-Engine/garden-pack)

Free tools, with live UK planning, bat and waste carrier register lookups, that a UK gardener's or landscaper's AI assistant uses on the job: garden job quotes (mowing, hedges, weeding, leaves, lawn care) with green waste, yearly maintenance contracts priced a visit, a year and a month, landscaping materials and quotes for patios, turf, gravel, fences and decking, and UK garden law checks on nesting birds, protected trees, weedkiller, waste and planning.

**Endpoint:** `https://garden-pack.nerolabs.workers.dev/mcp` (MCP, Streamable HTTP)
**Sign-in:** None. No account, no key and no sign-in: add the address and use it.
**How to connect:** https://garden-pack.nerolabs.workers.dev/docs
**Privacy:** https://garden-pack.nerolabs.workers.dev/privacy
**Support:** founder@neroengine.com

## Tools

| Tool | What it does |
|---|---|
| `list_capabilities` | What Garden Pack can do. Lists Garden Pack's tools, the garden jobs with their times per area, garden condition factors, visit frequencies, landscaping project types with labour times and default trade prices, skip sizes, the law topics it checks, default rates and what it delibera... |
| `garden_job_quote` | Garden job quote: mowing, hedges, weeding, leaves. Prices one off garden work: each job by area, length or count at Garden Pack's time allowances, hedges from length, height, sides and top (face area, slower above 2.5 m), a condition factor (tidy x1, overgrown x1.6, neglected x2.5), green waste in cubic met... |
| `maintenance_contract_quote` | Yearly garden maintenance contract quote. Prices regular garden maintenance for a year: routine visits (weekly 34, fortnightly 17 or monthly 8 in the growing season) to mow, edge, weed beds and tidy, timed from the lawn and bed sizes, hedge trims a year, winter visits for leaves and cutting back, g... |
| `landscape_materials` | Landscaping materials: slabs, MOT, turf, gravel, fences, decking. Works out the materials for landscaping projects: patio slabs with 5% for cuts, MOT Type 1 tonnes for a 100 mm base, sharp sand and cement bags for a 40 mm mortar bed, jointing tubs; turf rolls and topsoil tonnes; gravel tonnes and bulk bags with membrane; ... |
| `landscaping_quote` | Landscaping quote: patio, turf, gravel, fence, decking. Prices a landscaping job: labour in person hours per m2 or panel (patio 1.8, turf 0.25, gravel 0.3, fence 1.5, decking 1.6), days on site for the crew, materials from the same take off at trade cost plus markup, the skip, minimum charge, margin and VAT, wit... |
| `garden_rules_check` | UK garden law check: birds, trees, weedkiller, waste, planning. Before a garden job, returns a verdict (allowed, allowed_with_conditions, permission_needed, not_allowed or check_first) for that topic and nation, with the conditions and the law: nesting birds and farm hedgerow cutting dates, Tree Preservation Orders and ... |
| `garden_site_check` | Live planning constraints and bat records for a garden postcode. Looks up, live from official open data, what applies at the customer's postcode before tree, hedge, boundary, paving or digging work: Tree Preservation Order areas and single protected trees, conservation areas, listed buildings, Article 4 directions, sched... |
| `waste_carrier_check` | Live check of the Environment Agency waste carrier register. Searches the Environment Agency public register of waste carriers, brokers and dealers (England) live, by registration number (for example CBDU123456) or business name with an optional postcode. |
| `trade_profile` | Check the gardener's or landscaper's business details. Checks the business's own details (Nero Trade Profile v1: trading name, Companies House number, trade body or scheme and number such as the British Association of Landscape Industries or the Association of Professional Landscapers, postcode, contact, Nero W... |

Every tool carries a plain title and the read-only, destructive and open-world hints, so your AI app can ask before anything that changes data.

## Skills

The server also serves ready playbooks over the MCP Skills extension (`skills/list`, `resources/read`), so an AI app that supports skills can follow them:

- **price-a-garden-job**: Turn a customer's garden enquiry into a priced job for a UK gardener or landscaper: measure what is needed, check nesting birds and protected trees, price the garden work or the landscaping with materials and a skip, and write the price the customer agrees before work starts. Use when a gardener says "quote this", pastes an enquiry about hedges, lawns, a garden tidy, a patio, turf, a fence or decking, or lists jobs.
- **set-up-a-maintenance-contract**: Quote and set up a yearly garden maintenance contract for a UK gardener: visit frequency, lawn, beds and hedges, winter visits, the price a visit, a year and a month, a month by month schedule and the contract terms. Use when a customer asks for regular garden visits, a gardener wants to turn a one off job into a contract, or a landlord or managing agent asks for grounds maintenance.

## Connect

- **Claude (web or desktop):** Settings, Connectors, Add custom connector, paste the endpoint.
- **ChatGPT:** Settings, Apps and connectors, Advanced settings, switch on Developer mode, then Create, paste the endpoint, No authentication.
- **Claude Code:** `claude mcp add --transport http garden-pack https://garden-pack.nerolabs.workers.dev/mcp`
- **Cline:** add `"garden-pack": { "type": "streamableHttp", "url": "https://garden-pack.nerolabs.workers.dev/mcp" }` under `mcpServers` in cline_mcp_settings.json (see llms-install.md).
- **Gemini CLI:** `gemini extensions install https://github.com/Nero-Engine/garden-pack-mcp`
- **Cursor, VS Code, Windsurf and others:**

```json
{ "mcpServers": { "garden-pack": { "type": "http", "url": "https://garden-pack.nerolabs.workers.dev/mcp" } } }
```

## Try asking

- "Price cutting a 20 metre hedge, 2 metres high, both sides and the top."
- "Quote fortnightly maintenance for a 200 m2 lawn and 40 m2 of beds."
- "Is there a tree preservation order or conservation area at SL6 1LT before I cut this hedge?"

## Good to know

- Built for UK gardeners and landscapers. Every answer shows its working and sources and lists what the trade must check. The trade doing the work stays responsible for it.
- Free forever: no sign-up, no key, no daily cap, no paid plan.
- Times, quantities and prices are indicative defaults from usual UK practice and are labelled in every answer; pass your own rates and trade prices.
- Garden law checks summarise the Wildlife and Countryside Act 1981, the Hedgerows (Management) (England) Regulations 2024, tree preservation and conservation area rules, the High Hedges laws, the Plant Protection Products (Sustainable Use) Regulations 2012, the waste duty of care and permitted development limits for fences, front gardens and decking in our own words, with the source named in every answer. Not legal advice.

## Privacy

What is kept, what is never kept, and how to get data deleted: https://garden-pack.nerolabs.workers.dev/privacy. Usage counts log the tool name, time, AI app name, country and a one-way scrambled caller code; never your questions, the answers or IP addresses.

This repository holds the listing only (README and server.json). The server runs at the endpoint above.

Built by Nero Labs (Nero Engine Group Ltd, UK).
