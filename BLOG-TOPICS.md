# Blog topics

The blog writer runs once a day and takes the first unticked topic **from the section for today's
weekday in Toronto** (see `BLOG-PLAYBOOK.md`, section 3).

Format: `- [ ] Working title | category | primary keyword`. `category` must be one of the slugs in
`src/lib/blog.ts`: buying, selling, neighbourhoods, market, condos, new-construction,
moving-to-toronto, downsizing, investing, costs-and-taxes. When a topic is published, tick it, move
it to Published and add the slug. New ideas go at the bottom of the day they belong to.

The primary keywords come from `KEYWORDS.md`, which records the queries Google actually completes
for Canadian searchers. Check it before adding a topic: seniors phrases have no demand of their own,
estates and probate are searched as "Ontario" and "estate sale" means weekend contents sales.

The daily rota:

| Day (Toronto) | Theme |
| --- | --- |
| Sunday | Downsizing in Toronto |
| Monday | First time home buyers in Toronto |
| Tuesday | Estates and probate: selling an estate home in Toronto |
| Wednesday | Selling a home in Toronto |
| Thursday | Relocating to Toronto |
| Friday | Moving up in Toronto |
| Saturday | Writer's choice, outside the six themes above |

If no topic in today's section passes the index test in `SEO-PLAYBOOK.md` section 1, publish nothing
and record why in `BLOG-LOG.md`. A near duplicate of an existing post, pillar guide, neighbourhood
guide or service page is worse than a missed day.

## Published

- [x] What it costs to downsize in Toronto | downsizing | toronto downsizing costs | toronto-downsizing-costs
- [x] Toronto neighbourhoods downsizers consider, by home type | downsizing | downsizing neighbourhoods toronto | toronto-neighbourhoods-for-downsizing
- [x] Bungalow, condo or townhouse when you downsize in Toronto | downsizing | bungalow for sale toronto | bungalow-condo-or-townhouse-downsizing-toronto
- [x] Senior downsizing checklist for Toronto homeowners | downsizing | senior downsizing toronto | senior-downsizing-checklist-toronto
- [x] Sell first or buy first when you downsize in Toronto | downsizing | sell first or buy first downsizing | sell-first-or-buy-first-downsizing-toronto
- [x] How long downsizing takes in Toronto | downsizing | downsizing timeline toronto | how-long-downsizing-takes-toronto
- [x] Who helps with downsizing in Toronto: the roles | downsizing | who helps with downsizing toronto | who-helps-with-downsizing-toronto
- [x] Toronto land transfer tax: both taxes explained | costs-and-taxes | toronto land transfer tax | land-transfer-tax-toronto
- [x] Toronto property tax 2026: rates, due dates and relief | costs-and-taxes | toronto property tax rate 2026 | toronto-property-tax
- [x] Closing costs when buying a home in Toronto | costs-and-taxes | closing costs toronto | closing-costs-buying-home-toronto
- [x] The mortgage stress test for Toronto buyers | buying | mortgage stress test ontario | mortgage-stress-test-toronto
- [x] FHSA and the Home Buyers' Plan for a first Toronto home | buying | fhsa home buyers plan | fhsa-and-home-buyers-plan-toronto
- [x] Condo status certificates in Toronto | condos | condo status certificate toronto | condo-status-certificate-toronto
- [x] Closing day in Ontario for a Toronto buyer | buying | closing day ontario | closing-day-ontario-toronto
- [x] Can you sell a house before probate in Ontario | selling | can you sell a house before probate in ontario | selling-a-house-before-probate-ontario
- [x] Toronto subway commute by neighbourhood | moving-to-toronto | toronto subway commute | toronto-subway-commute-by-neighbourhood
- [x] Leaside vs Lawrence Park | neighbourhoods | leaside real estate | leaside-vs-lawrence-park
- [x] Can a power of attorney sell property in Ontario while the owner is alive | selling | can power of attorney sell property in ontario | selling-a-parents-house-with-power-of-attorney-ontario
- [x] Condo vs retirement residence costs in Toronto | downsizing | condo vs retirement residence cost toronto | condo-vs-retirement-residence-cost-toronto
- [x] Life lease housing in Toronto | downsizing | life lease housing toronto | life-lease-housing-toronto
- [x] What to do with a parent's house when they move into care | downsizing | parent moving into long term care house | parent-moving-into-care-house-toronto
- [x] Retiring in Toronto: homes, costs and services | downsizing | retiring in toronto | retiring-in-toronto
- [x] Stay or sell a long-held Toronto house | downsizing | stay or sell house | stay-or-sell-toronto-house
- [x] Selling a parent's house after death: the taxes in Ontario | costs-and-taxes | selling parents house after death canada taxes ontario | selling-parents-house-after-death-ontario-taxes
- [x] Average home price in Toronto vs the median: why the two differ | market | average home price toronto | average-home-price-toronto-vs-median

## Sunday: downsizing in Toronto

Every Sunday post sets `guide: downsizing-toronto` in frontmatter and links to `/downsizing-toronto/`
in the body. This is the cluster that feeds the pillar guide, so it stays the priority. The guide
already covers when to downsize, moving expenses, the principal residence exemption and the City's
seniors tax relief. A post must go further than the guide's section, not repeat it.

- [ ] Downsizing from a house to renting an apartment in Toronto | downsizing | downsizing from house to apartment
- [ ] Toronto condo fees for downsizers: what they pay for | condos | toronto condo fees average
- [ ] How to cope with downsizing your home: deciding as a family | downsizing | how to cope with downsizing your home
- [ ] Bayview Village or Willowdale: condos for downsizers compared | downsizing | bayview village condos for sale
- [ ] Yonge-Eglinton or Downtown Waterfront: condos for downsizers compared | downsizing | yonge and eglinton condos

## Monday: first time home buyers in Toronto

The land transfer tax rebates, the FHSA, the Home Buyers' Plan, the stress test, closing costs and
status certificates already have posts. Link to them rather than covering them again.

- [ ] Toronto condo prices per square foot: how to compare units | condos | toronto condo prices per square foot
- [ ] How condo fees change what a Toronto first time buyer can borrow | buying | mortgage calculator toronto condo
- [ ] Buying a first condo in Toronto: what to check in the listing and the building | condos | toronto condo for sale
- [ ] The minimum down payment in Ontario and where it can come from | buying | first time home buyer ontario down payment
- [ ] Are Toronto condo prices falling? What TRREB's figures show | market | toronto condo prices falling
- [x] Buying a house with a legal basement apartment in Toronto | buying | legal basement apartment toronto | legal-basement-apartment-toronto
- [ ] First property tax bill in Toronto: what a new owner sets up after closing | buying | first property tax bill toronto | first-property-tax-bill-toronto (reserve, 2026-12-07)

## Tuesday: estates and probate in Toronto

Law heavy. Every post states plainly that it is general information rather than legal advice and
points the reader to an estates lawyer. Never state a rule that is not on a government or regulator
page opened during the run. Posts may set `guide: selling-an-estate-home-toronto` and link to
`/selling-an-estate-home-toronto/`. Say "estate home", never "estate sale".

- [ ] Is it better to sell a house before or after death | selling | is it better to sell a house before or after death (skipped 2026-10-23: the draft repeated selling-parents-house-after-death-ontario-taxes, see BLOG-LOG.md)
- [ ] Selling a house in Ontario when there is no will | selling | probate ontario no will
- [ ] How long probate takes in Ontario and what it means for a sale | selling | probate ontario how long

## Wednesday: selling a home in Toronto

- [ ] What it costs to sell a house in Toronto | costs-and-taxes | cost of selling a house in toronto
- [ ] Taxes when you sell a house in Ontario: what applies and what does not | costs-and-taxes | selling a house in ontario taxes
- [ ] Seller disclosure when selling a house in Ontario | selling | selling a house in ontario
- [ ] How real estate commission works when you sell in Ontario | selling | selling a house in ontario commission
- [x] Toronto home value estimators: what the online figures miss | selling | toronto home value estimator | toronto-home-value-estimator
- [ ] Selling a house in winter in Toronto: pipes, snow, showings and the Vacant Home Tax | selling | selling a house in winter toronto | selling-a-house-in-winter-toronto (reserve, 2026-12-09)
- [ ] Toronto home appraisal: what an appraiser looks at | selling | toronto home appraisal
- [x] Selling a Toronto house with an open building permit | selling | open building permit toronto | open-building-permit-toronto-selling-house

## Thursday: relocating to Toronto

The relocation guide already covers renting first, the TTC, the tax picture and schools. The subway
commute post covers stop counts to Union.

- [ ] Toronto property tax compared with Markham, Mississauga and Vaughan | costs-and-taxes | property tax toronto vs markham
- [ ] Don Mills or Leaside: two Line 5 neighbourhoods compared | neighbourhoods | don mills real estate
- [ ] Willowdale or Yonge-Eglinton for a newcomer without a car | neighbourhoods | is willowdale a good neighbourhood
- [ ] Moving to Toronto from Vancouver: buying costs that differ | moving-to-toronto | moving to toronto from vancouver
- [ ] Moving to Toronto from Montreal: land transfer tax and closing compared | moving-to-toronto | moving to toronto from montreal

## Friday: moving up in Toronto

Move up buyers do not search for "upsizing". Target the house and neighbourhood phrases they do use
and link to `/upsizing-toronto/`, which already covers bridge financing, porting and sell first or
buy first.

- [ ] The Beaches or Riverdale: east end family houses compared | neighbourhoods | riverdale toronto real estate
- [ ] High Park or The Annex: family houses on Line 2 compared | neighbourhoods | high park toronto real estate
- [ ] Banbury-Don Mills or Bayview Village: detached houses in North York compared | neighbourhoods | banbury don mills homes for sale
- [ ] Willowdale West or Lawrence Park North: detached houses on Line 1 compared | neighbourhoods | willowdale real estate
- [ ] Toronto house prices in 2026: detached and semi-detached month by month | market | toronto house prices 2026
- [x] Toronto basement flooding subsidy: what a move up buyer checks on a house | buying | basement flooding subsidy toronto | basement-flooding-subsidy-toronto
- [ ] Toronto private tree permit: what a move up buyer checks before planning an addition | buying | toronto private tree permit | toronto-private-tree-permit (reserve, 2026-12-04)

## Saturday: writer's choice

Anything outside the six themes above that a Toronto buyer, seller or owner would search. Market
data, neighbourhoods, condos, investing, city services. Pick from this list or add a better idea.

- [ ] Toronto house prices over the last 10 years: what TRREB reported | market | toronto house prices last 10 years
- [ ] Toronto property tax lookup: checking a home's tax and assessment | costs-and-taxes | toronto property tax lookup
- [ ] Why Toronto has a municipal land transfer tax | costs-and-taxes | why does toronto have a municipal land transfer tax
- [ ] Choosing a Toronto real estate agent: what TRESA requires of a registrant | buying | toronto real estate agent
