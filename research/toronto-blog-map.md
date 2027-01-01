# Toronto blog map

Written 2026-10-19 for kirbychantoronto.com. The site has 25 published posts (listed in the Published section of `BLOG-TOPICS.md`). Three more were drafted today and are queued for October 21, 23 and 26. This map fixes the target query and the required internal links for those three so the drafts can be checked against it.

Read before using it:
- **Query evidence is Google autocomplete only** (`KEYWORDS.md`, researched 2026-09-30). There are no search volumes, so nothing here ranks one query above another.
- **Competitor URLs were not pulled this run.** Check the real Google Canada results in Search Console or a Canadian rank tool before briefing a follow-up post.
- **Playbook limits apply to every post** (`BLOG-PLAYBOOK.md`, `SEO-PLAYBOOK.md`): every figure from a primary source opened that day, no predictions, no sold data, no city-wide price or sales totals, no claim about who a place suits.
- **Gate for each post:** the target query appears verbatim in the title, meta description, first paragraph, H1 and at least one H2. Title 60 characters or fewer, description 145 to 155. Every link listed under "Required links" appears in the body. FAQ and sources are set in front matter, which the layout renders as the FAQ block (with `FAQPage` schema) and the visible Sources section.

## Already targeted, so not used again

Queries held by published posts, guides and pages. None of the three topics below reuses one.

- Pages: first time home buyer toronto (`/first-time-home-buyers-toronto/`), selling a house in toronto (`/sellers/`), living in riverdale toronto (`/riverdale-toronto/`), living in the beaches toronto (`/the-beaches-toronto/`), toronto land transfer tax calculator, toronto house prices.
- Posts: toronto land transfer tax, closing costs toronto, mortgage stress test ontario, fhsa home buyers plan, toronto property tax rate 2026, toronto downsizing costs, selling parents house after death canada taxes ontario, can you sell a house before probate in ontario, toronto subway commute, leaside real estate, average home price toronto, and the downsizing cluster in `BLOG-TOPICS.md`.

## Link targets

- **Pillar guides:** /downsizing-toronto/, /first-time-home-buyers-toronto/, /upsizing-toronto/, /selling-a-home-after-separation-toronto/, /selling-an-estate-home-toronto/, /relocating-to-toronto/, /investment-property-toronto/, /luxury-homes-toronto/, /new-construction-toronto/
- **Neighbourhood guides:** `/<slug>-toronto/` and listings `/homes-for-sale/<slug>/` for agincourt, bayview-village, danforth, don-mills, downtown-waterfront, guildwood, high-park, islington-village, lawrence-park, leaside, mimico, mount-pleasant-east, riverdale, rosedale, the-annex, the-beaches, willowdale, yonge-eglinton
- **Money and tool pages:** /buyers/, /sellers/, /home-valuation/, /contact/, /land-transfer-tax-calculator-toronto/, /mortgage-calculator-toronto/, /best-toronto-neighbourhoods-for-families/, /map-of-toronto/
- All of the above were in the last build (`dist/`) on 2026-10-19.

## The 3 topics, in publishing order

### 1. Taxes when you sell a house in Ontario
- **Used:** drafted 2026-10-19 as `selling-a-house-in-ontario-taxes` (draft, to publish 2026-10-21).
- **Target query:** selling a house in ontario taxes. From `KEYWORDS.md` target 7 (selling a house in ontario, with costs, taxes and calculator angles) and the Wednesday queue in `BLOG-TOPICS.md`. The head term "selling a house in ontario" belongs to `/sellers/`, so the post takes the taxes angle only.
- **Gap:** the estate post covers the deemed sale at death. Nothing on the site covers a living owner's sale: the principal residence designation, the flipping rule, HST on a renovated home and non-resident withholding.
- **Pillar:** /sellers/
- **Required links:** /sellers/, /home-valuation/, /downsizing-toronto/, /selling-a-home-after-separation-toronto/, /blog/land-transfer-tax-toronto/, /blog/selling-parents-house-after-death-ontario-taxes/
- **Extras:** /blog/toronto-property-tax/, /blog/toronto-downsizing-costs/, /land-transfer-tax-calculator-toronto/, /contact/
- **Sources:** canada.ca (CRA principal residence, flipping rule, capital gains definitions, line 12700, GST/HST home construction, non-resident dispositions), ontario.ca land transfer tax, toronto.ca MLTT.
- **Do not:** quote commission or legal fee ranges, or the late designation penalty amount (not verified).

### 2. Riverdale or The Beaches for a move up house
- **Used:** drafted 2026-10-19 as `riverdale-toronto-real-estate` (draft, to publish 2026-10-23). Renamed from `riverdale-toronto-real-estate-vs-the-beaches` to the short keyword slug.
- **Target query:** riverdale toronto real estate. From the neighbourhood seeds in `KEYWORDS.md` and the Friday queue in `BLOG-TOPICS.md`. "Toronto" must stay in the phrase: bare "riverdale" completes to the Bronx, Edmonton and Calgary (`KEYWORDS.md`, poisoned seeds). The neighbourhood guide targets "living in riverdale, toronto", so there is no overlap.
- **Gap:** both neighbourhood guides carry prices. A comparison on transit, heritage districts and the tree and ravine rules, which decide a move up renovation, is missing.
- **Pillar:** /upsizing-toronto/
- **Required links:** /riverdale-toronto/, /the-beaches-toronto/, /upsizing-toronto/, /homes-for-sale/riverdale/, /homes-for-sale/the-beaches/, /blog/toronto-subway-commute-by-neighbourhood/
- **Extras:** /map-of-toronto/, /best-toronto-neighbourhoods-for-families/, /blog/leaside-vs-lawrence-park/, /home-valuation/, /contact/
- **Sources:** TTC map and station pages, toronto.ca heritage conservation districts and the Kingswood Road South plan, toronto.ca tree and ravine permits, TPL branch pages.
- **Do not:** quote TRREB prices or sales counts in this post (the guides carry them), or describe either area as suited to a type of buyer.

### 3. The minimum down payment in Ontario and where it can come from
- **Used:** drafted 2026-10-19 as `first-time-home-buyer-ontario-down-payment` (draft, to publish 2026-10-26).
- **Target query:** first time home buyer ontario down payment. From `KEYWORDS.md` target 9 (the Ontario family: down payment, rebate, requirements, rrsp, calculator) and the Monday queue in `BLOG-TOPICS.md`. The Toronto head term belongs to `/first-time-home-buyers-toronto/`.
- **Gap:** the guide gives the formula in one section. The source of the money (gifts, FHSA, HBP, borrowed funds) and what it does to the CMHC premium is not covered anywhere on the site.
- **Pillar:** /first-time-home-buyers-toronto/
- **Required links:** /first-time-home-buyers-toronto/, /buyers/, /blog/fhsa-and-home-buyers-plan-toronto/, /blog/mortgage-stress-test-toronto/, /mortgage-calculator-toronto/, /land-transfer-tax-calculator-toronto/
- **Extras:** /blog/closing-costs-buying-home-toronto/, /contact/
- **Sources:** FCAC down payment, Finance Canada (December 15, 2024 reforms), CMHC purchase criteria and premium table, CRA HBP and FHSA pages.
- **Do not:** state gift letter requirements or proof of funds periods (no primary source), or a Toronto average price.

## 4 more topics, drafted 2026-10-21

The three topics above were all used, so these four were taken from `BLOG-TOPICS.md`: the first usable topic in each day's queue, in rota order (Sunday, Tuesday, Wednesday, Thursday). Skipped: Monday's remaining condo topics (need price data, or repeat `mortgage-stress-test-toronto`, per the 2026-10-19 log), "Buying a first condo" ("toronto condo for sale" supports `/buyers/`), "Are Toronto condo prices falling" (TRREB price data), "What it costs to sell" (overlaps `toronto-downsizing-costs`), and "Toronto property tax compared with Markham" (covered by `/toronto-vs-markham/` and the other comparison pages). Each is a draft with a past date; set a new published date when flipping it live.

### 4. Downsizing from a house to renting an apartment in Toronto
- **Used:** drafted 2026-10-21 as `downsizing-from-house-to-apartment-toronto` (draft, published date 2026-10-18, a Sunday).
- **Target query:** downsizing from house to apartment. From the downsizing questions in `KEYWORDS.md` and the Sunday queue in `BLOG-TOPICS.md`. The pillar `/downsizing-toronto/` covers buying a condo, townhouse or bungalow, so the post takes the renting angle only.
- **Gap:** nothing on the site explains what a downsizer signs up to as a tenant: the standard lease, the rent deposit cap, the rent increase guideline and the November 15, 2018 exemption, notice to leave and the landlord's own use rules changed on September 21, 2026. The care home post covers the landlord side of renting out a parent's house, not the tenant side.
- **Pillar:** /downsizing-toronto/
- **Required links:** /downsizing-toronto/, /sellers/, /home-valuation/, /blog/condo-vs-retirement-residence-cost-toronto/, /blog/sell-first-or-buy-first-downsizing-toronto/
- **Extras:** /blog/selling-a-house-in-ontario-taxes/, /blog/toronto-downsizing-costs/, /contact/
- **Sources:** ontario.ca (Renting in Ontario: your rights, residential rent increases, guide to the standard lease), LTB brochures (A Guide to the Residential Tenancies Act, How a Landlord Can End a Tenancy, updated September 21, 2026), CRA principal residence, toronto.ca RentSafeTO for tenants.
- **Do not:** quote average Toronto rents (no primary source opened), say that a given share of buildings is exempt from rent control or repeat the principal residence rules (link to the taxes post).

### 5. Is it better to sell a house before or after death
- **Replaced 2026-10-23:** the draft repeated `selling-parents-house-after-death-ontario-taxes` and was removed. The Nov 4 slot now holds `probate-ontario-no-will` (target query: probate ontario no will). See `BLOG-LOG.md`.
- **Used:** drafted 2026-10-21 as `sell-house-before-or-after-death-ontario` (draft, published date 2026-10-20).
- **Target query:** is it better to sell a house before or after death. From the estates and probate seeds in `KEYWORDS.md` and the Tuesday queue in `BLOG-TOPICS.md`. The phrase carries no place name, so "Ontario" sits in the slug, H1 and body rather than in the query.
- **Gap:** the estate posts each cover one path (the taxes after death, selling before probate, selling with a power of attorney). Nothing compares the two paths side by side: who signs, the deemed sale against a sale during life, what Estate Administration Tax is charged on and the Vacant Home Tax exemptions for each.
- **Pillar:** /selling-an-estate-home-toronto/
- **Required links:** /selling-an-estate-home-toronto/, /services/estate-sales/, /sellers/, /home-valuation/, /blog/selling-a-house-before-probate-ontario/, /blog/selling-parents-house-after-death-ontario-taxes/, /blog/selling-a-parents-house-with-power-of-attorney-ontario/
- **Extras:** /blog/toronto-property-tax/, /contact/
- **Sources:** ontario.ca Estate Administration Tax and apply for probate, ontario.ca make a power of attorney, Substitute Decisions Act s. 12, Estates Administration Act ss. 9 and 17, canada.ca (CRA capital gains for deceased persons, principal residence, final return due dates), toronto.ca Vacant Home Tax.
- **Do not:** say selling first avoids probate or its tax, advise on joint ownership or adding a child to title, quote legal or commission fees or describe a real family.

### 6. How real estate commission works when you sell in Ontario
- **Used:** drafted 2026-10-21 as `selling-a-house-in-ontario-commission` (draft, dated 2026-10-14).
- **Target query:** selling a house in ontario commission. From `KEYWORDS.md` target 7 (selling a house in ontario, with costs, taxes and calculator angles) and the Wednesday queue in `BLOG-TOPICS.md`. The head term "selling a house in ontario" belongs to `/sellers/` and the taxes angle to `selling-a-house-in-ontario-taxes`, so the post takes the commission angle only.
- **Gap:** `toronto-downsizing-costs` says in two paragraphs that commission is negotiable. Nothing on the site explains what a listing agreement must say about payment, what a seller may offer the buyer's brokerage, how multiple representation changes the amount, the ban on commission based on the list to sale price difference or when commission is still owed.
- **Pillar:** /sellers/
- **Required links:** /sellers/, /home-valuation/, /blog/selling-a-house-in-ontario-taxes/, /blog/toronto-downsizing-costs/, /selling-an-estate-home-toronto/, /contact/
- **Extras:** /downsizing-toronto/, /selling-a-home-after-separation-toronto/, /buyers/
- **Sources:** reco.on.ca (signing a contract with a brokerage, multiple representation, working with an agent, RECO Information Guide PDF, choosing an agent as a seller, risks of representing yourself), canada.ca (CRA definitions for capital gains).
- **Do not:** quote commission percentages, ranges or typical rates, compare brokerages, state HST on commission or when commission is paid (no primary source opened), or imply our own fees.

### 7. Don Mills or Leaside: two Line 5 neighbourhoods compared
- **Used:** drafted 2026-10-21 as `don-mills-real-estate-vs-leaside` (draft, published date 2026-10-15, a Thursday).
- **Target query:** don mills real estate. From the neighbourhood seeds in `KEYWORDS.md` (target 10: "don mills real estate and similar") and the Thursday queue in `BLOG-TOPICS.md`. The Don Mills guide targets "living in don mills, toronto", so there is no overlap.
- **Gap:** both neighbourhood guides carry prices and a transit paragraph each. Nothing compares the six Line 5 stations across the two areas (station type, buses, parking, stops to Union) or sets their 2021 Census housing stock side by side for a newcomer.
- **Pillar:** /relocating-to-toronto/
- **Required links:** /don-mills-toronto/, /leaside-toronto/, /relocating-to-toronto/, /homes-for-sale/don-mills/, /homes-for-sale/leaside/, /blog/leaside-vs-lawrence-park/, /blog/toronto-subway-commute-by-neighbourhood/
- **Extras:** /map-of-toronto/, /contact/
- **Sources:** TTC Line 5 opening notice (February 6, 2026) and station pages for Leaside, Laird, Sunnybrook Park, Don Valley, Aga Khan Park & Museum and Wynford; TTC subway map; Metrolinx Eglinton Crosstown page; City of Toronto 2021 Neighbourhood Profiles (158 model workbook on open.toronto.ca); toronto.ca heritage conservation districts and tree and ravine permits; TPL Leaside, Don Mills and Brookbanks branch pages.
- **Do not:** quote TRREB prices or sales counts (the guides carry them), state a North York-wide figure, describe either area as suited to a type of buyer or give commutes in minutes.

## 1 more topic, drafted 2026-10-23

All seven topics above are used, so this one comes from the Friday queue in `BLOG-TOPICS.md` (first unused Friday topic; the Riverdale topic is published).

### 8. High Park or The Annex: family houses on Line 2 compared
- **Used:** drafted 2026-10-23 as `high-park-toronto-real-estate` (draft, published date 2026-11-06, a Friday).
- **Target query:** high park toronto real estate. From the neighbourhood seeds in `KEYWORDS.md` (target 10) and the Friday queue in `BLOG-TOPICS.md`. "Toronto" must stay in the phrase: bare "high park" completes to Highland Park in several US cities (`KEYWORDS.md`, poisoned seeds). The High Park guide targets "living in high park, toronto", so there is no overlap.
- **Gap:** both neighbourhood guides carry prices, Census stock and a transit paragraph. Nothing on the site covers what a move up buyer may add to a Toronto lot (multiplexes of up to four or six units, garden suites, laneway suites) or what happens when the house being bought has tenants (the purchaser's own use N12 rule). The Riverdale post covers trees and ravines, so this post links to it rather than repeating them.
- **Pillar:** /upsizing-toronto/
- **Required links:** /high-park-toronto/, /the-annex-toronto/, /upsizing-toronto/, /homes-for-sale/high-park/, /homes-for-sale/the-annex/, /blog/toronto-subway-commute-by-neighbourhood/, /blog/riverdale-toronto-real-estate/
- **Extras:** /map-of-toronto/, /best-toronto-neighbourhoods-for-families/, /blog/leaside-vs-lawrence-park/, /home-valuation/, /contact/
- **Sources:** TTC map and station pages (High Park, Keele, Runnymede, Dundas West, Spadina, St George, Bathurst), toronto.ca heritage conservation districts, multiplex housing, Expanding Housing Options in Neighbourhoods, garden suites and laneway suites, LTB How a Landlord Can End a Tenancy.
- **Do not:** quote TRREB prices or sales counts (the guides carry them), describe either area as suited to a type of buyer, give commutes in minutes, say High Park is in the Toronto and East York District (not verified) or state the purchaser N12 compensation rule as settled.

## 1 more topic, drafted 2026-10-26

From the Monday queue in `BLOG-TOPICS.md` (first unused Monday topic; the down payment topic is published).

### 9. Toronto condo prices per square foot: how to compare units
- **Used:** drafted 2026-10-26 as `toronto-condo-prices-per-square-foot` (draft, published date 2026-11-09, a Monday).
- **Target query:** toronto condo prices per square foot. From the Condos paragraph in `KEYWORDS.md` and the Monday queue in `BLOG-TOPICS.md`. Earlier runs skipped it as needing price data; this post takes a method angle and quotes no market prices.
- **Gap:** nothing on the site explains how a stated condo floor area is measured (HCRA Directive 3), where unit boundaries and fee shares are registered (declaration Schedules C and D, the description) or how parking, lockers, balconies, the fee and property tax change a price per square foot comparison. The status certificate and stress test posts cover the documents and the fee in approval, so this post links to them.
- **Pillar:** /first-time-home-buyers-toronto/
- **Required links:** /first-time-home-buyers-toronto/, /buyers/, /mortgage-calculator-toronto/, /blog/condo-status-certificate-toronto/, /blog/mortgage-stress-test-toronto/, /blog/closing-costs-buying-home-toronto/, /land-transfer-tax-calculator-toronto/, /contact/
- **Extras:** /new-construction-toronto/, /blog/toronto-property-tax/
- **Sources:** HCRA Directive 3 Floor Area Calculations; Condominium Act, 1998 ss. 2, 7, 8, 49, 72, 84; O. Reg. 48/01 s. 5; O. Reg. 49/01 ss. 5 and 6; CAO Fees and finances and What are common elements; MPAC condominium assessments; toronto.ca property tax rates and fees.
- **Do not:** state a Toronto-wide or neighbourhood price per square foot, average or median, use sold data, re-explain the status certificate contents, the GDS condo fee rule, closing costs, land transfer tax or the down payment, or claim a measurement standard for resale listings (none found).

## 1 more topic, drafted 2026-10-30

From the Wednesday queue in `BLOG-TOPICS.md` (the Nov 11 slot is a Wednesday). Skipped: "What it costs to sell a house in Toronto" (overlaps `toronto-downsizing-costs`, per the 2026-10-19 log), "Seller disclosure when selling a house in Ontario" (its keyword "selling a house in ontario" belongs to `/sellers/`) and "Toronto home value estimators" ("toronto home value estimator" belongs to `/home-valuation/`, `KEYWORDS.md` target 6).

### 10. Toronto home appraisal: what an appraiser looks at
- **Used:** drafted 2026-10-30 as `toronto-home-appraisal` (draft, published date 2026-11-11, a Wednesday).
- **Target query:** toronto home appraisal. From the Prices and value paragraph in `KEYWORDS.md` ("toronto home value" and "toronto home valuation" both return "toronto home appraisal") and the Wednesday queue in `BLOG-TOPICS.md`. `/home-valuation/` targets the valuation and estimator phrases and only mentions appraisals in one FAQ, so there is no overlap.
- **Gap:** nothing on the site explains what an appraiser inspects and asks, the three approaches to value, that the lender is the appraiser's client when a mortgage appraisal is ordered (and who may see the report), the AACI and CRA designations or how an appraisal differs from the MPAC assessment and from an agent's valuation. The closing costs post lists the appraisal as a cost in one line.
- **Pillar:** /sellers/
- **Required links:** /sellers/, /home-valuation/, /toronto-house-prices/, /blog/toronto-property-tax/, /blog/closing-costs-buying-home-toronto/, /selling-an-estate-home-toronto/, /selling-a-home-after-separation-toronto/, /contact/
- **Extras:** /blog/first-time-home-buyer-ontario-down-payment/, /blog/selling-parents-house-after-death-ontario-taxes/, /blog/selling-a-house-in-ontario-commission/, /blog/selling-a-house-in-ontario-taxes/, /upsizing-toronto/
- **Sources:** Appraisal Institute of Canada (For Residential Property Owners, What Appraisers Do, CUSPAP, Find an Appraiser); CMHC How much will my home really cost and Purchase (lending value); MPAC Notices and notifications; toronto.ca Property assessment; CRA definitions for capital gains (fair market value).
- **Do not:** quote appraisal fees in dollars or a Toronto-wide or area value, say appraisers are licensed or regulated by Ontario (no primary source found), promise a borrower a copy of a lender's report or give advice on which date an estate or separation must value a home at (send readers to their lawyer or accountant).

## 1 more topic, drafted 2026-10-30 (second)

From the Friday queue in `BLOG-TOPICS.md` (the Nov 13 slot is a Friday). Skipped: "Banbury-Don Mills or Bayview Village" (Don Mills is covered by `don-mills-real-estate-vs-leaside` and "homes for sale" is listing intent owned by `/homes-for-sale/`) and "Toronto house prices in 2026" (needs city-wide price figures and the head term belongs to `/toronto-house-prices/`).

### 11. Willowdale real estate: buying a detached house to rebuild or extend
- **Used:** drafted 2026-10-30 as `willowdale-real-estate` (draft, published date 2026-11-13, a Friday).
- **Target query:** willowdale real estate. From `KEYWORDS.md` target 10 ("willowdale real estate and similar") and the Friday queue in `BLOG-TOPICS.md` ("Willowdale West or Lawrence Park North"). The Willowdale guide targets "living in willowdale, toronto", so there is no overlap. Lawrence Park is already compared in `leaside-vs-lawrence-park`, so the post covers Willowdale only.
- **Gap:** nothing on the site explains the City steps for replacing or extending a house: which zoning by-law applies (569-2013 or a former North York by-law), the Zoning Applicable Law Certificate, Committee of Adjustment minor variances and consents with their 2026 fees, notice and the North York panel, or the demolition control conditions (two years to complete or $20,000 per unit). The High Park post covers multiplexes and suites and the Riverdale post covers trees, so this post links to them.
- **Pillar:** /upsizing-toronto/
- **Required links:** /willowdale-toronto/, /homes-for-sale/willowdale/, /upsizing-toronto/, /blog/toronto-subway-commute-by-neighbourhood/, /blog/riverdale-toronto-real-estate/, /blog/high-park-toronto-real-estate/, /home-valuation/, /contact/
- **Extras:** /map-of-toronto/, /blog/closing-costs-buying-home-toronto/, /land-transfer-tax-calculator-toronto/, /new-construction-toronto/, /blog/leaside-vs-lawrence-park/, /bayview-village-toronto/
- **Sources:** toronto.ca Committee of Adjustment (fees and forms, about, North York schedule), Zoning By-law 569-2013, Zoning Applicable Law Certificate, When Do I Need a Building Permit, Residential Demolition Permit with Replacement Building; Toronto Municipal Code Chapter 363 Article 6; City decision report for 104-114 Finch Ave East (Ward 18, 2025); TTC Sheppard-Yonge station.
- **Do not:** quote TRREB prices, sales counts or Census figures (the guide carries them), state how often houses are rebuilt in Willowdale, give Committee of Adjustment processing times, permit fees or development charges (not verified), or say Lawrence Park is in the former City of Toronto (not verified).

## 1 more topic, drafted 2026-11-06

Assigned from Kirby's Nov 3 Toronto keyword queue (target query fixed by the brief; Wednesday theme, selling a home in Toronto). The Nov 16 slot is a Monday, the next Mon/Wed/Fri slot after the Nov 13 draft.

### 12. Sell home in Toronto: the steps from agent to closing
- **Used:** drafted 2026-11-06 as `sell-home-in-toronto` (draft, published date 2026-11-16, a Monday).
- **Target query:** sell home in toronto. From Kirby's Nov 3 keyword queue. The head term "selling a house in toronto" belongs to `/sellers/`, which describes how the team runs a sale; this post is the owner's step by step checklist and links to `/sellers/` rather than repeating it. Commission, taxes and selling costs belong to `selling-a-house-in-ontario-commission`, `selling-a-house-in-ontario-taxes` and `toronto-downsizing-costs`, so the post links to them and does not repeat them.
- **Gap:** nothing on the site puts a sale in order or covers RECO's advice on choosing an agent and on selling without one, the patent and latent defect rule (RECO Bulletin 7.4), the 2024 ban on consumer NOSIs for rented equipment, the mortgage prepayment penalty, the seller's choices on competing offers, RECO deposit insurance or the City of Toronto closing steps (lawyer's letter, final meter read, cancelling pre-authorized payments, who declares the Vacant Home Tax in the year of a sale).
- **Pillar:** /sellers/
- **Required links:** /sellers/, /home-valuation/, /blog/selling-a-house-in-ontario-commission/, /blog/selling-a-house-in-ontario-taxes/, /blog/toronto-downsizing-costs/, /blog/toronto-home-appraisal/, /blog/sell-first-or-buy-first-downsizing-toronto/, /contact/
- **Extras:** /blog/condo-status-certificate-toronto/, /blog/toronto-property-tax/, /selling-an-estate-home-toronto/, /selling-a-home-after-separation-toronto/, /upsizing-toronto/, /downsizing-toronto/
- **Sources:** reco.on.ca (How do I choose a real estate agent as a seller, Know the risks of representing yourself, Bulletin 7.4 facts a seller must disclose, Dealing with competing offers, Consumer deposit insurance FAQ); ontario.ca Notices of Security Interest (updated January 6, 2026); FCAC Mortgage fees: Prepayment penalties; toronto.ca Buying, Selling or Moving (August 13, 2026) and Vacant Home Tax (November 2, 2026).
- **Do not:** quote sold data or any Toronto-wide or area price or sales total, quote commission rates or legal fees, re-explain the principal residence exemption or land transfer tax (link the taxes post), state the City's final read or ownership change fees in dollars (not on the page opened) or say how common rented equipment is.

## 1 more topic, drafted 2026-11-06 (second)

Assigned from Kirby's Nov 3 Toronto keyword queue (target query fixed by the brief). The Nov 18 slot is a Wednesday, the next Mon/Wed/Fri slot after the Nov 16 draft. `KEYWORDS.md` records that "toronto realtor" completes to the realtor.ca portal, so the intent is portal use, not choosing an agent.

### 13. REALTOR.ca Toronto: how buyers and sellers use it
- **Used:** drafted 2026-11-06 as `realtor-ca-toronto` (draft, published date 2026-11-18, a Wednesday).
- **Target query:** realtor.ca toronto. Written as "REALTOR.ca Toronto", CREA's capitalization of the trademark. Educational only: the post says it is not produced, reviewed or endorsed by REALTOR.ca or CREA, uses "agent" rather than "realtor" as a common noun and carries CREA's trademark notice.
- **Gap:** nothing on the site explains where portal listings come from (CREA: MLS® System feeds from every board; REALTOR.ca Canada Inc. since January 2025), what to verify on a Toronto listing (zoning map, school board lookup, tax, status certificate, land transfer tax, stops on the TTC map), RECO's rules when a buyer calls the listing agent (self-represented party, Bulletins 2.4 and 2.6) or how a seller's listing reaches the portal (CREA REALTOR® Co-operation Policy, January 3, 2024).
- **Pillar:** /buyers/ (with /sellers/)
- **Required links:** /buyers/, /sellers/, /homes-for-sale/, /home-valuation/, /blog/toronto-property-tax/, /blog/condo-status-certificate-toronto/, /land-transfer-tax-calculator-toronto/, /contact/
- **Extras:** /first-time-home-buyers-toronto/, /map-of-toronto/, /blog/toronto-subway-commute-by-neighbourhood/, /blog/toronto-condo-prices-per-square-foot/, /blog/selling-a-house-in-ontario-commission/, /blog/sell-home-in-toronto/
- **Sources:** crea.ca (REALTOR.ca for REALTORS®, members' vote of October 23, 2024, The Meaning of REALTOR® and MLS®, Co-operation Policy and exclusives); reco.on.ca (Know the risks of representing yourself, Bulletins 2.4 and 2.6, choosing an agent as a buyer and as a seller); toronto.ca Zoning By-law 569-2013 (modified September 28, 2026); TDSB find your school by address. REALTOR.ca itself returned 403 to every fetch, so the post makes no claim about the portal's search features.
- **Do not:** imply any affiliation with or endorsement by REALTOR.ca or CREA, describe portal features that were not verified, compare the portal with other portals or brokerages, quote sold data or any Toronto-wide or area price or sales total, or use "realtor" as a generic word for an agent.

## 1 more topic, drafted 2026-11-06 (third)

Assigned from Kirby's Nov 3 Toronto keyword queue (target query fixed by the brief; neighbourhood guide angle). The Nov 20 slot is a Friday, the next Mon/Wed/Fri slot after the Nov 18 draft. `KEYWORDS.md` records "yonge and eglinton condos" and "is yonge and eglinton a good place to live" as real completions; the second is answered in the FAQ.

### 14. Yonge and Eglinton: what the Midtown plan means for buyers
- **Used:** drafted 2026-11-06 as `yonge-and-eglinton` (draft, published date 2026-11-20, a Friday).
- **Target query:** yonge and eglinton. From Kirby's Nov 3 keyword queue. The guide `/yonge-eglinton-toronto/` targets "living in yonge and eglinton, toronto" and holds the TRREB prices, Census stock, transit and parks, so the post takes the City planning angle and links to the guide rather than repeating it. The subway commute and downsizing neighbourhood posts hold the stop counts and the apartment stock comparison.
- **Gap:** nothing on the site explains the Yonge-Eglinton Secondary Plan (OPA 405: adopted July 2018, approved with modifications June 2019), its boundary and five Character Area groups, the policy 7.1 family-size unit mix for developments of more than 80 units, the Midtown Zoning Review stages (June 2022, May 2023, By-law 63-2024, By-law 595-2022 in force August 2024 except appeals), the eleven Public Realm Moves and the Eglinton Green Line setback, or how to check nearby applications in the Application Information Centre.
- **Pillar:** /yonge-eglinton-toronto/ (with /buyers/)
- **Required links:** /yonge-eglinton-toronto/, /homes-for-sale/yonge-eglinton/, /blog/toronto-subway-commute-by-neighbourhood/, /blog/toronto-neighbourhoods-for-downsizing/, /blog/condo-status-certificate-toronto/, /blog/toronto-condo-prices-per-square-foot/, /new-construction-toronto/, /buyers/, /home-valuation/, /contact/
- **Extras:** /mount-pleasant-east-toronto/, /lawrence-park-toronto/, /map-of-toronto/, /blog/leaside-vs-lawrence-park/, /blog/willowdale-real-estate/, /first-time-home-buyers-toronto/
- **Sources:** toronto.ca Ready, Set, Midtown (overview and parks and public realm), OPA 405 with the Province's June 5, 2019 modifications (backgroundfile-135950), Midtown in Focus overview, Midtown Zoning Review, Midtown Infrastructure Implementation Strategy, Heritage Conservation Districts, Application Information Centre; TTC Eglinton Station and the Line 5 opening notice (February 6, 2026); TPL Northern District branch.
- **Do not:** quote TRREB prices, sold data or any Toronto-wide or area price or sales total (the guide carries prices), give commutes in minutes, quote heights in storeys or Character Area names whose wording changed between the Council and provincial versions, state the policy 7.4 affordable housing percentages as in force, or describe the area as suited to a type of buyer.

## Next step

Flip each draft to `draft: false` on its publish date, tick the topic in `BLOG-TOPICS.md` and add a line here marking it published.

## 2 more topics, drafted 2026-12-25

Chosen under the Dec 21 editorial guidelines rather than the day rota. Neither reuses a query held by a post, guide or page.

### 15. Short-term rental rules in Toronto for buyers
- **Used:** drafted 2026-12-25 as `short-term-rental-rules-toronto` (draft, published date 2026-12-26).
- **Gap:** the care home post and the investor guide mention short-term rentals in one line each. Nothing explains how the City's principal residence bylaw applies to a condo, a house with a suite, a multiplex or a second property, the 180-night count or the one-year bar after a revoked or cancelled registration.
- **Links:** /investment-property-toronto/, /buyers/, /blog/condo-status-certificate-toronto/, /blog/toronto-vacant-home-tax-declaration/, /blog/legal-basement-apartment-toronto/
- **Do not:** state the CRA non-compliant expense rule (not verified this run) or any short-term rental income figure.

### 16. Blocked sewer drain in Toronto: who fixes what
- **Used:** drafted 2026-12-25 as `blocked-sewer-drain-toronto` (draft, published date 2026-12-29).
- **Gap:** `basement-flooding-subsidy-toronto` covers the subsidy and flood protection. Nothing covers the City and owner split of the sewer service line, the 311 investigation steps or the cleanout requirement.
- **Links:** /buyers/, /blog/basement-flooding-subsidy-toronto/, /blog/closing-costs-buying-home-toronto/
- **Do not:** state a City drain grant for tree roots (no current primary source), plumber or camera inspection prices or repair times beyond the City's "several hours or up to two days".

## 2 more topics, drafted 2027-01-01

Chosen under the Dec 21 editorial guidelines. Neither reuses a query held by a post, guide or page.

### 17. Toronto property tax refund after demolition, fire or renovation
- **Used:** drafted 2027-01-01 as `property-tax-refund-demolition-toronto` (draft, published date 2027-01-05).
- **Gap:** no post covers section 323 of the City of Toronto Act (cancellation, reduction or refund after a building is razed, made unusable or kept empty by renovations for three months or more), the City's form, formula or deadline.
- **Links:** /blog/toronto-property-tax/, /blog/toronto-vacant-home-tax-declaration/, /blog/willowdale-real-estate/, /upsizing-toronto/
- **Do not:** estimate MPAC's reduced assessment as typical, give refund sizes as typical or state 2027 tax rates before the February budget.

### 18. Buying a ravine lot in Toronto
- **Used:** drafted 2027-01-01 as `ravine-lot-toronto` (draft, published date 2027-01-07).
- **Gap:** the Riverdale and Don Mills posts and the private tree post mention the ravine bylaw in passing. Nothing covers the map check, the application package, the 2027 ravine fees or TRCA's permit and buyer letter.
- **Links:** /blog/toronto-private-tree-permit/, /blog/willowdale-real-estate/, /buyers/
- **Do not:** quote TRCA fees, approval odds or professional report prices, or name O. Reg. 166/06 (replaced by O. Reg. 41/24).
