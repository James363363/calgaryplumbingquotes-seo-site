# Writing brief — calgaryplumbingquotes.ca

You are writing pages for a Calgary residential plumbing site. Read this whole file
before writing anything.

## Read these first (mandatory)

1. `/root/.claude/plugins/synced/calgary-seo-site-builder/skills/build-seo-site/references/copywriting-guide.md`
2. `/root/calgaryplumbingquotes/content/index.html` and `index.json` — the pillar page.
   **This is the exemplar.** Match its voice, density, HTML component usage and honesty
   level exactly. Do not invent new CSS classes; only use the ones it uses.

## Output format — exactly two files per page

### `content/<slug>.json`

```json
{
  "path": "/url-path/",
  "priority": "0.8",
  "crumb": "Short breadcrumb label",
  "title": "Under 60 chars, keyword-relevant, unique",
  "og_title": "Optional, more human framing",
  "description": "Under 155 chars, benefit-led, unique",
  "h1": "Matches page topic, not identical to title",
  "image": "hero-xxx.jpg",
  "image_alt": "Specific descriptive alt text, not keyword stuffing",
  "sidebar_links": [["/other-page/", "Link text"], ["/another/", "Link text"]],
  "faqs": [
    {"q": "Question in the words a homeowner would use", "a": "<p>HTML answer.</p><p>Second para.</p>"}
  ]
}
```

- 4–6 FAQs per page. Answers 2–3 paragraphs, wrapped in `<p>` tags.
- **FAQ voice is non-negotiable**: a Calgary homeowner explaining it to a neighbour over the
  fence. Plain language. Local reality (winter, housing stock era, City rules). Never
  marketing copy. Read the pillar page's FAQs — match that register.
- `title` MUST be under 60 characters. `description` MUST be under 155 characters. Count them.

### `content/<slug>.html`

The `<article>` body fragment only. **Do not** include `<h1>`, `<head>`, header, footer,
sidebar, the FAQ section, or the hero `<figure>` — the build script adds all of those.
Start directly with content. Wrap major sections in `<section>`.

## Available HTML components (use these, invent nothing)

- `<div class="answer"><p><strong>Short answer:</strong> ...</p></div>` — the direct answer,
  near the top. Use on every informational page.
- `<div class="callout">` — warning / "don't do this" / time-sensitive.
- `<div class="note">` — caveat, methodology note, or a marked placeholder.
- `<p class="source">Source: <a href="URL" rel="nofollow">Name</a></p>` — after any cited fact.
- `<div class="tablewrap"><table>…</table></div>` — all tables must be wrapped.
- `<ul class="checks">` — benefit/checklist lists.
- `<ol class="steps"><li><strong>Do this.</strong> Explanation.</li></ol>` — sequential steps.
- `<div class="cards">` + `<div class="card"><h3>…</h3><p>…</p></div>` — benefit grids.
  Add `cards-3` to the wrapper for a 3-up grid.
- `<div class="cta"><h2>…</h2><p>…</p><div class="btn-row"><a class="btn btn-primary" href="tel:+18259061818">Call (825) 906-1818</a> <a class="btn btn-ghost" href="/contact/">…</a></div></div>`
- `<div class="related"><h2>…</h2><ul>…</ul></div>` — internal links, near the end.
- `<span class="placeholder">[LABEL]</span>` — for anything not yet real.

## Non-negotiable content rules

1. **Reader-first opening.** First sentence is about the reader's situation, never the
   business. No "We are Calgary's leading…". Ever.
2. **Match structure to intent** (stated per page below):
   - *Informational* → direct answer in the first two sentences (`.answer` block), then
     explanation, then a soft CTA.
   - *Commercial-investigation* → lead with the honest answer including ranges and
     tradeoffs; build trust through transparency; medium CTA.
   - *Local-transactional* → service + area + speed up top, strong CTA early, trust
     signals nearby.
3. **Feature → benefit, always.** Never state a feature without the homeowner benefit.
   Formula: [Feature] means [what it does] so [what the homeowner actually gets].
   If a sentence names a feature with no stated benefit, rewrite it.
4. **Semantic coverage.** Cover the surrounding field naturally — related parts, brands,
   symptoms, synonyms, the obvious follow-up question. Do not keyword-stuff. Do not
   leave an obvious adjacent subtopic uncovered.
5. **Cite every hard fact** with `<p class="source">` immediately after it. Only use facts
   from the verified list below, or facts you verify yourself with WebSearch/WebFetch
   during writing.
6. **Never fabricate.** No invented reviews, no invented credentials, no invented
   statistics, no invented City programs. If you want a fact that isn't in the verified
   list, either verify it live or write around it.
7. **Prices**: only present as ranges, always labelled as planning estimates and not
   quotes, and where a figure came from a competitor's self-reported page, say so
   ("plumbers around the city publish rates in the range of…"). There is no authoritative
   public source for Calgary plumber rates — be honest about that, it's a differentiator.
8. **Length**: 1,200–2,000 words of body content. Substance over padding. Every paragraph
   must earn its place — if it could appear on a plumbing site in any city, cut it or
   localize it.
9. **Internal links**: 4–8 contextual in-body links to other pages on the site (use the
   URL list below), plus a `.related` block. Every page links back to `/` (the pillar) at
   least once in the body, naturally.
10. **Date-stamp claims about rules and programs** ("As of August 2026, …") so the page
    ages honestly.

## Placeholders (use exactly these)

- Business name: `[BUSINESS NAME]` — the brand is "Calgary Plumbing Quotes"
- Phone: `(825) 906-1818`, tel link `tel:+18259061818`
- Email: `info@calgaryplumbingquotes.ca`
- Licence/insurance: `<span class="placeholder">[LICENCE / WCB / INSURANCE INFO]</span>`
- Reviews: `<span class="placeholder">[ADD REAL REVIEWS HERE]</span>`

## VERIFIED FACTS — safe to state and cite

**City of Calgary — water/sewer responsibility**
- City owns from the water main to the property line; homeowner owns from the property line
  to the house. Homeowner pays "all repair costs to the service on private property (with
  the exception of the water meter)." The property line typically ends "a few metres from
  the edge of the curb or sidewalk." The water service valve (curb stop) "is placed very close
  to the property line, but is not always on The City's side, however The City owns it." The
  homeowner is responsible for the main shut-off valve normally located inside the house.
  **DO NOT state that homeowners or plumbers may not legally operate the valve** — that claim
  is not in the source. It was published in error and removed from `/frozen-pipes-calgary/`
  and `/no-hot-water-calgary/` on 2026-09-05; this line was corrected 2026-09-12.
  **The 2026-09-19 pass found the same claim still live in `no-hot-water-calgary.json`'s FAQ
  block** ("It's not yours to operate, and it isn't your plumber's either") - the 2026-09-05 fix
  touched the `.html` body only. **When you remove a claim, check both files for the slug.**
  Source: https://www.calgary.ca/water/water-utility/water-service-lines-calgary.html
  (canonical as of 2026-09-12; the older `/water/customer-service/` path still resolves)
- What you CAN say instead, verbatim from a second City page: "Service valves are owned and
  operated by The City of Calgary", and to have one turned off or on you book a service call
  through the City. That supports "leave the curb stop alone" without asserting a legal
  prohibition. Confirmed 2026-09-19.
  Source: https://www.calgary.ca/water/customer-service/service-valves.html
- Sewer: "Builders or homeowners are responsible for providing the water and sewer service
  connections from the property line to the residential or commercial plumbing system."
  Source: https://www.calgary.ca/development/home-building/water-sewer-connections.html
- Sewer backup procedure: call 311. The agent determines whether it's internal plumbing or
  possibly City infrastructure. "City crews will not move furniture, pull back carpet, remove
  toilets or make holes in drywall to identify the source of the backup." If the blockage is
  on private property the customer is advised to call a plumber.
  Source: https://www.calgary.ca/water/wastewater/sewage-backup.html
- Water service line leaks: under the Water Utility Bylaw an owner must repair a confirmed
  service line leak **within 15 days** or the City may issue a remedial order. Repair methods:
  trenchless service pull, excavation, or hydrovac spot repair. The City gives no cost figures.
  Source: https://www.calgary.ca/water/customer-service/water-service-line-leaks-calgary.html

**Water service line replacement (all confirmed 2026-12-07)**
- Canonical URL for the leaks page is now `https://www.calgary.ca/water/water-utility/water-service-line-leaks-calgary.html`,
  titled **"Water service line leaks in Calgary"**. The old `/water/customer-service/` path
  returned `PROVENANCE_REQUIRED` to the fetcher on 2026-12-07 while the canonical one opened —
  cite the canonical path.
- Verbatim from that page: owner must "maintain such Water Service Connections in a state of
  good repair" (Water Utility Bylaw); "The City requires repairs to be made within 15 days or a
  remedial order may be issued"; owner is responsible for "arranging for a water contractor to
  make any necessary repairs" and "paying for the repairs"; **your contractor** is responsible
  for "obtaining the necessary permits" and "getting clearances from utility companies";
  **"Fees are applicable to turn the water service off and on"** (no amount published — route to
  311); these repairs "aren't typically covered by a basic homeowner's insurance policy"; "The
  City can no longer leave open excavations or trench cages on-site for private contractor use";
  cost "can be highly variable, depending on the contractor and type of water service repair".
  Three methods, as the City names them: **service pull** — "trenchless procedure that pulls a
  replacement water service from the house to the service valve"; **excavating** — "trench
  excavation from The City's service valve to the house"; **spot repair** — "using the hydrovac
  procedure", which "allows for repairs at the leak location". Leaks reported through 311, after
  which "leak locators are then dispatched"; a City Planned Survey also runs scheduled surveys.
- **Minimum earth cover: 8.5 ft for water services, 4.5 ft for sanitary** — "trench depth and
  earth cover must comply with the City requirement for frost protection of 8.5 ft for water
  services". Also: water service piping minimum 1 in (25 mm) and certified for potable water;
  materials listed in the National Plumbing Code for service trench use; bedding of hard durable
  particles no larger than 0.75 in, 4 in under the pipe and 12 in over it, and **"bedding in sand
  is not acceptable"**; native-soil backfill with no rocks or frozen lumps; **"all trenches must
  be photographed before backfilling"**; a failed inspection means the trench must not be
  backfilled. Installations follow the City-issued grade slip. **Scope caveat: this page is
  guidance for infill construction / new servicing under the quick trench method, limited to new
  single and semi-detached homes.** Do not assert that every line applies to a retrofit — route
  to 311 and the plumbing and gas technical assistance centre (`Plumbing&Gas.TAC@calgary.ca`).
  Source: https://www.calgary.ca/development/home-building/plumbing-gas.html (marked updated 4 November 2026)
- **Lead coordination:** "it is best to replace the public and private water service lines at the
  same time", and "The City will therefore wait to replace the public line until the homeowner is
  prepared to replace their private line." The City is responsible for main → property line; "all
  pipes, solder and fittings on private property are the responsibility of the property owner."
  Page title is **"Lead and water service lines"**.
  Source: https://www.calgary.ca/water/water-utility/lead-water-service-lines.html
- **Service valves:** a damaged or leaking valve is a 311 call and City crews "investigate and
  complete repairs at no cost" — but if a driveway must be excavated to reach it, "concrete
  repairs would be at your expense." (Read 2026-12-07 as a stored copy dated 2026-12-04.)
  Source: https://www.calgary.ca/water/customer-service/service-valves.html
- **DO NOT STATE:** who pays when an excavation is opened for a suspected private-side leak and
  the fault turns out to be on the City's side; the amount of the water off/on fee.

**Cross connection control / backflow prevention (all confirmed 2026-12-14)**
- A cross connection is "a permanent or temporary link between our water system and any potential
  contaminant", and the City says nearly every building in Calgary has one.
- 🔑 **The program page splits its instructions in two and they are NOT the same.** The homeowner
  section says homeowners are responsible for ensuring no cross connections on the property could
  contaminate the supply. The **business and building owner** section is where "installed and tested
  yearly" by a City-registered tester appears. **DO NOT STATE that every Calgary house needs an
  annual backflow test** — the City does not say it. That distinction is this page's whole angle.
- Residential cross connections the City itself lists: outside taps (hose with a sprayer, or left
  submerged), **in-ground lawn watering (irrigation) systems**, hot tubs and spas, **water
  softeners**, boilers for in-slab or comfort heating (including solar-tied), handheld showerheads,
  bidets, laundry sinks, trap seal primers, high-pressure washers.
- Water Utility Bylaw **s. 39.3e**, quoted on the program page: "A test must be performed at the
  time the system is turned on at the beginning of each irrigation season." The City also sends
  reminders ahead of the season to owners of systems it knows about.
- Non-compliance "may result in a violation ticket, a water service cut-off and/or summary
  conviction as outlined in the Water Utility Bylaw"; the program page adds owners can be held
  liable for damages.
- "A plumbing permit is required to install a testable cross connection control device." The FAQ
  routes you to a City-qualified trade contractor who is **also** a cross connection control tester
  and approved to obtain the permit — a narrower pool than the usual homeowner-permit route.
- Devices have "internal seals, springs and moving parts that are subject to wear and fatigue",
  which is why they are retested rather than fitted and forgotten.
- Testers must be registered with City Water Services; reports go in through the **SAMS portal**. If
  a tester's registration has lapsed, "you can no longer test in the city of Calgary and any test
  reports received will be returned to the owner of the property" — the device then counts as
  untested. The testers page sets **five business days** to repair or replace a device that fails.
- The City publishes a **List of Tester Companies Registered with The City of Calgary** (PDF) —
  roughly 400 companies, name and phone only, last updated **2026-12-01**, next update dated
  **2027-01-04**. Verbatim disclaimer: inclusion "is not an endorsement of the tester company's
  business practices or workmanship", and separately "The City does not endorse or promote
  certified cross-connection testers, or any contractors for that matter."
  Sources: https://www.calgary.ca/water/drinking-water/cross-connection.html
           https://www.calgary.ca/water/drinking-water/cross-connection-faq.html
           https://www.calgary.ca/water/drinking-water/cross-connection-testers.html
           https://www.calgary.ca/content/dam/www/uep/water/documents/water-documents/certified-cross-connection-testers.pdf
- **DO NOT STATE:** that a residential in-ground irrigation system must have a *testable* device
  (the City lists irrigation as a cross connection but does not say this); any fee for the program;
  any price for a test or a device; any testing interval other than the two above. Route to 311.
- ⚠️ **Vocabulary trap.** The City's *basement flooding* documents call a **backwater valve** a
  "back-flow prevention device", and this site used that phrasing on six pages before 2026-12-14.
  They are different devices on different pipes. Keep sewer-side and water-side language separate.

**Household sewer odour, trap seals and gas smells (all confirmed 2026-12-16)**
- 🔑 The City **does** publish homeowner-facing guidance on sewer odour, on
  `https://www.calgary.ca/property-owners/home-maintenance.html` — **"Home maintenance - electrical,
  plumbing and gas systems"**, marked updated 10 December 2026. The 2026-09-16 research pass recorded that
  the City publishes nothing on this; that is no longer true (or was never checked against this page).
- Verbatim and citable: "The floor drain relies on water to provide a trap seal"; when the water has
  evaporated "sewer gas can potentially enter the house"; "Plumbing fixtures like floor drains, toilets and
  sinks have traps"; "If traps become dried out, water seals can be broken, allowing sewer gases to escape";
  "Although toxic, the overwhelming stench of sewer gas will likely have you vacating the premises"; **"The
  most pungent smell in sewer gas is ammonia"**; "Sewer gas leaks caused by cracked drain pipes are often
  accompanied by water"; "Try adding half a cup of mineral oil to the water in your floor drain trap" because
  "the oil will not evaporate as fast as the water and the trap will remain wet longer"; "Replenishing floor
  drain traps periodically can help to avoid breaking of the water seal" (**no interval published**);
  "Calling a professional may be the best option when having difficulty finding a sewer gas leak".
- ⚠️ **Same page, gas side — the distinction every competitor gets backwards.** "A pungent, rotten egg odour
  is added to natural gas so it can be detected in the case of a leak." If you smell gas inside, "leave the
  building immediately, leave lights and appliances alone", then call ATCO Gas or 911 from outside; outside,
  call ATCO Gas or 911, keep people away, do not smoke or light a flame; go outside immediately if
  lightheaded, ill, dizzy or nauseous. Carbon monoxide is "odourless, tasteless, colourless and poisonous";
  on an alarm or symptoms, "leave your house and call 911". **Never describe sewer gas as smelling of rotten
  eggs on this site** — in Calgary that smell means a gas leak, and the City's own page says so.
- **Trap refill quantity, from an unexpected City page:** the Sanitary Lateral Lining Program asks residents
  to pour "about four liters of water into every floor drain, laundry tub, bathtub and shower drain". Also:
  the sewer connection may be out of service "approximately three hours", with at least 30 minutes' notice.
  Source: https://www.calgary.ca/planning/water/sanitary-lateral-lining-program.html
- **Odours in S.E. Calgary** — a live City file, and the honest "it may not be your plumbing" route.
  Affected communities named: **New Brighton, McKenzie Towne, Copperfield, Douglasdale/Douglasglen.** No
  single odour source has been identified as the biggest contributor; City infrastructure (Shepard landfill,
  composting facility, biosolids lagoons, stormwater, sewers) sits alongside private agricultural and
  industrial activity; in 2025 about **39%** of complaints were attributed to offsite sources west of
  Shepard. Report to 311 as soon as it happens and every time; online reports should give the exact time,
  where you were and how long it lasted.
  Source: https://www.calgary.ca/environment/odours-in-se-calgary.html
- **DO NOT STATE:** how long a trap takes to dry out (no published figure — every number online is
  unsourced); that a blocked or frost-capped **vent stack** causes winter drain odour (widely repeated, but
  no City or published code source was found on 2026-12-16 — `/drain-cleaning-calgary/` still asserts it
  uncited and is flagged in the Saturday queue); any interval for topping up floor drain traps.

**Toilets, fixtures and the Home Water Savings Rebate (all confirmed 2026-12-21)**
- 🔑 **The rebate detail, far beyond what the 2026-12-19 note carried.** Up to **$150 toward ONE
  eligible WaterSense-labelled bathroom fixture** — toilet (not flushometer-valve), bathroom sink
  faucet or showerhead. One rebate per applicant, per fixture, per household/unit/address.
  Purchase **and** install on or after **4 August 2026**. Closes **28 February 2027 or when funding
  runs out, whichever comes first**; funding "expected to support approximately 1,500 rebates."
  Applicant must "Be a Calgary homeowner or residential water utility account holder" and supply an
  **ENMAX Water Account number** for the address, plus consent for the City to access that account.
  The exact model must appear in the **WaterSense Product Search** — the City warns that
  "WaterSense compliant" wording does NOT confirm a model "has earned the WaterSense label."
  Receipt must show "the vendor, contractor or plumber name; purchase date," plus the fixture as its
  own line item with price, taxes and transaction number. **Explicitly excluded: labour,
  installation, plumbing services and tools**, plus kitchen faucets, bathtub faucets, urinals,
  flushometer-valve toilets, irrigation controllers, sprinklers, outdoor watering products, water
  treatment systems and accessories. Administered by **Green Calgary**; the City calls it a limited
  pilot. For toilets "you may be asked to provide the flush volume if it can be identified from a
  label or marking inside the tank"; no litres-per-flush minimum is set by the program itself.
  Sources: https://www.calgary.ca/environment/programs/home-water-savings-rebate-program.html
           https://www.greencalgary.org/programs/hwsrp
- ⏳ **Green Calgary publishes the remaining count weekly, and it is the real deadline.**
  "As of December 17th, 2026, approximately 221 rebates remain," updated weekly; payment "within 8
  to 10 weeks of submitting a complete application," cheques slower than e-transfers. **This number
  goes stale fast — re-read it before repeating it, and never carry it forward from this file.**
- **Low water use fixture requirement.** Calgary's **Water Utility Bylaw** requires low water use
  fixtures: toilets "No greater than 4.8 litres per flush", urinals 1.9 L/flush, kitchen and bath
  faucets 5.7 L/min, showerheads 7.6 L/min, public restroom faucets 1.9 L/min, and "Once through
  cooling systems are no longer allowed." **Scope, and this is the whole nuance:** the page says it
  applies to "All new homes and commercial construction, including renovations that require a
  plumbing permit." A same-spot fixture swap needs **no** permit, and the page does **not** say the
  maximum attaches to a like-for-like replacement in an existing home. **DO NOT STATE that it
  does** — route to 311. No effective date is published; no bylaw section number is given.
  Source: https://www.calgary.ca/water/programs/low-water-use-fixture-requirement.html
- **Older toilets:** the City states an older toilet "can flush as much as 13-20 litres of water per
  flush." Toilet leak test, verbatim: "If the water changes colour, you've got a leak," and
  "If coloured water appears in the bowl after 15-20 minutes, it means your toilet valve is
  leaking." "A worn out flapper is the most common culprit for a leaky toilet"; a hardened flapper
  is due for replacement; a kinked chain "should be replaced with a ball-type chain"; a waterlogged
  float or float assembly is the other common fault; on dual-flush it is "a worn out flush valve
  seal at the base of the centre canister." **No figure is published for water lost to a toilet
  leak** — use the City's generic 500 ml / 20 m³ benchmark instead.
  Source: https://www.calgary.ca/uep/water/water-conservation/indoor-water-conservation/water-leaks-and-basic-repairs/repairing-toilets.html
- **Rough-in measurement, the City's own method:** measure "from the bolts on the base of the toilet
  to the wall behind the toilet," and "if there are two sets of bolts, measure from the set closest
  to the wall." The page lists drainline carry, footprint, height, rough-in, performance and
  warranty as selection factors and points to map-testing.com for flush performance, but publishes
  **no MaP score, bowl height or trapway figures**. Its worked example for estimating an old tank's
  volume (width × depth × height in cm ÷ 1,000) did not reconcile when read on 2026-12-21 — do not
  reproduce its arithmetic.
  Source: https://calgary.ca/water/programs/watersense-high-efficiency-toilet.html
- **From trades-permits.html, new to the site 2026-12-21:** among the final-inspection requirements
  the City lists "Provide a shut-off valve for all toilets," "Install and ensure all fixtures and
  equipment are ready for use," and "Seal all piping designed for future fixtures with an approved
  plug or cap."
- **DO NOT STATE:** any City instruction for disposing of an old toilet (the what-goes-where entry
  for ceramic and porcelain covers *housewares*, not fixtures — it sends oversized items to an Eco
  Centre with charges applying, and that is as far as it goes); that Calgary hard water shortens
  flapper or fill-valve life (no City or manufacturer source found — the trade's explanation only);
  any Calgary toilet installation price as fact. The `Homeowner-plumbing-guide.pdf` brochure was
  opened 2026-12-21 and contains **nothing** on fixtures — do not cite it for toilet work.

**Hydronic heating — boilers, in-floor and in-slab loops (all confirmed 2026-12-28)**
- 🔑 **Calgary permits hydronic heating as PLUMBING, not as HVAC/mechanical.** The City's Advisory
  Bulletin *Hydronic heating permits* (dated **20 June 2016**) names two routes: single construction
  permits "that include the hydronic process" cover "basement and/or attached garage hydronic heating
  systems only"; and "all other hydronic heating installations, alterations and additions require a
  contractor's hydronic plumbing permit." Also verbatim: "Minor repairs to leaks in hydronic heating
  systems or regular scheduled maintenance do not require permits"; "certified design documents are
  required to be left on site"; it points installers to **"CSA B214-12 Installation Code for Hydronic
  Heating Systems"**. **The advisory states Advisory Bulletins "have no legal status" and "cannot be
  used as an official interpretation of the various bylaws, codes and regulations currently in
  effect" — say so on the page**, the same treatment the secondary-suite backwater advisory gets.
  Source: https://www.calgary.ca/PDA/pd/Documents/building/advisories/BR-advisory-%20hydronic-heating-permits.pdf
- Hydronic heating systems bulletin, **effective 1 September 2010**, addressed to "ALL BUILDERS,
  PLUMBERS, HYDRONIC INSTALLERS" (useful: the City itself puts plumbers in frame for this work) and
  applying to systems designed "as the primary heat source in the building or as a secondary heat
  source" — so a supplemental loop is **not** outside it. Verbatim: "All hydronic heating systems will
  require approved drawings to be on-site at the time of inspection"; the permit holder "must request
  an inspections before covering" (sic); "An Air Test will be required at the time of inspection on all
  in-floor hydronic systems"; insulation "installed on the underside or back side of the tubing";
  "Each radiant loop will be tagged to indicate the length and area serviced." Custom design must come
  from a P.Eng licensed in Alberta, "A Certified Hydronics Designer, as certified by the Canadian
  Hydronics Council", or a Residential Hydronics Design Technician certified through HRAI.
  Source: https://www.calgary.ca/content/dam/www/pda/pd/documents/building/hydronic-heating-systems-bulletin.pdf
- **Boilers are on the City's residential cross connection list.** The program page lists "Boiler for
  in-slab or comfort heating" (including solar-tied) among cross connection examples in a home; the
  residential brochure says contaminants "may also enter your drinking water through in-ground
  irrigation systems, water conditioners and heating boilers" and that "Homeowners must ensure that no
  uncontrolled cross connections exist on their property" (Water Utility Bylaw + National Plumbing
  Code). The brochure names only the **HCVB** (hose connection vacuum breaker) as a residential device
  and says nothing about boiler make-up lines, glycol or additives. **The annual-testing instruction is
  still only in the business/building-owner section — do not extend it to a house boiler.**
  Sources: https://www.calgary.ca/water/drinking-water/cross-connection.html (read 2026-12-28 as a
  stored copy dated 2026-12-27)
           https://www.calgary.ca/UEP/Water/Documents/Water-Documents/cross_connections_brochures_residential.pdf
- **DO NOT STATE:** whether a Calgary **homeowner** may pull the hydronic plumbing permit for their own
  in-slab loops (the City names it a *contractor's* permit and answers this nowhere — route to 311);
  that a house boiler needs an annual backflow test or a testable device; any Calgary price for a
  boiler or in-floor install; that Calgary hard water shortens boiler life (same bar as the flapper
  claim — trade explanation only, no City or manufacturer source found).

**Water appearance, taste and odour (all confirmed 2026-12-30)**
- 🔑 **The flush duration is not the same across City pages, and this is the page's angle.** The
  taste/odour/appearance page says run the bathtub tap on cold for **30 minutes** until clear, then
  other cold taps five minutes. The **water main flushing page, the water outages page and the
  door-hanger customer notice all say 10 minutes**, same five-minute follow-up. All four carry the
  qualifier *until water clears*. **Do not resolve this by picking one** — say both, say the water is
  the test rather than the clock, and route to 311.
- Verbatim and citable from *Drinking water — Taste, odour and appearance*: a change in appearance
  "does not mean it is unsafe to drink"; of rusty water, **"The discoloured water is safe to drink"**;
  "Air bubbles in water may cause a milky or cloudy appearance" and "These bubbles pose no health
  risk" (more common in winter, when the water is colder); geosmin is "a harmless, naturally
  occurring compound", higher in Calgary's source water in **late summer and early fall**, water
  "remains safe to drink and continues to meet all guidelines", detectable by some people "as low as
  **5 parts per trillion**"; "We add chlorine to disinfect your water" and "You may notice an increase
  in the taste and smell of chlorine" (levels may rise during events such as spring runoff);
  "Running the cold water tap briefly will allow fresh water from the water main" through; and where
  a musty smell is at one tap only, "the odour is related to something at or near the faucet."
  Source: https://www.calgary.ca/water/drinking-water/water-taste-odour-appearance.html
- Water main flushing: water is drained through fire hydrants and lifts "sediment and mineral
  deposits from the pipes"; takes "anywhere from 20 minutes to several hours per pipe"; customers may
  see "a small drop in water pressure or discolouration in cold water" which "will resolve once
  flushing is complete". The customer notice (footer dated **April 2024**) adds: work begins "in late
  April", hours "typically Monday to Saturday, from 7 a.m. to 7 p.m."; cold water "may appear murky";
  clean aerators and screens in hot soapy water then disinfect **one part bleach to nine parts water
  for ten minutes**; disinfect filters per the manufacturer; do not use hose-applied lawn or deck
  products while flushing is underway; 311 if it does not clear.
  Sources: https://www.calgary.ca/water/water-utility/unidirectional-flushing.html
           https://www.calgary.ca/content/dam/www/uep/water/documents/water-documents/customer-notice-udf.pdf
- Water outages and main breaks: text and email notifications via a **myID** account, sent **by
  community**, with the outage address in the message; crews leave a door hanger "whenever possible";
  restoration goal **under 48 hours** (about 24 for a simple repair, 72+ for a complicated one, with
  frozen ground and weather among the causes of delay); same 10-minute bathtub flush instruction; call
  311 for no water or water pooling on grass, road or sidewalk. The page restates that the City
  maintains main → property line and that pipes, solder and fittings on private property are the
  owner's.
  Source: https://www.calgary.ca/water/water-utility/water-outages.html
- **DO NOT STATE:** which flush duration is the operative one; how long discolouration lasts (no City
  figure — every number online is unsourced); that discoloured water will stain laundry (**neither
  City page mentions laundry at all** — it is the trade's reasoning and must be labelled as such);
  any flow rate for a Calgary bathtub spout (none is published — tell the reader to time a four-litre
  pail and show the cost per 100 L instead); that the City recommends filtration for discoloured
  water (activated charcoal appears once, for geosmin taste only). Also note the outages page
  mentions damage claims for property damage — **that was not opened or verified on 2026-12-30 and
  must not be cited**, and it does not touch the standing DO-NOT-STATE on backup compensation.
- ✅ **2027 water rates re-confirmed live 2026-12-30**, two days before they take effect: water
  $1.9903/m³, wastewater $2.4292/m³, stormwater $17.99, fixed $13.83 and $23.45, typical bill
  $133.71, and verbatim "In 2027 the wastewater usage is your water usage multiplied by 0.88."
  Derived marginal rate **$4.1280/m³ = 41 cents per 100 L**; reconciliation 19 m³ + fixed + stormwater
  = $133.70 against the City's $133.71.
  Source: https://www.calgary.ca/water/water-utility/2027-water-rates-and-billing.html

**City of Calgary — permits and fees**
- Homeowner's plumbing permit: **$112 permit fee + $4.50 Safety Codes Council fee = $116.50**,
  $0 processing fee. Fees increase annually on January 1. *(Re-confirmed unchanged **2026-12-28** —
  the page opened normally again and still shows $112 + 4% SCC ($4.50) = $116.50, with the 1 January
  2027 increase now four days out. It also states verbatim: **"A homeowner is not permitted to take
  out a mechanical (HVAC) permit on his or her house."** Earlier note follows.)* *(Re-confirmed unchanged 2026-12-07 —
  no increase has landed since 2026-01-01; next one due 2027-01-01, three weeks out, and the
  figure appears on at least five pages.)* The `trades-permits.html` page is titled
  **"Homeowner electrical and plumbing permits"** and opened normally on 2026-12-07 after
  returning `PROVENANCE_REQUIRED` on 2026-10-12, 11-23 and 11-30. It states verbatim that a
  permit is required when "a plumbing system is constructed, extended or altered" and that
  **"this includes replacing water and sewer lines in or around the home"**.
- Homeowner eligibility, all three required: own the home; live in it or intend to reside in
  it (not a rental); do the work yourself (cannot pull a permit on a contractor's behalf).
  Not available for apartment-style condos; individually owned rowhouse/townhouse units need
  condo board authorization.
- A plumbing permit **is** required when a plumbing system is constructed, extended or
  altered, and when water and sewer lines in or around the home are replaced.
- A plumbing permit is **not** required to: repair a leak in a water distribution or drainage
  system; replace existing faucets and fixtures; remove a blockage in the drainage.
- Homeowners **cannot** pull a gas permit unless they hold Alberta first- or second-class
  gasfitter certification, reside (or intend to reside) at the address, and apply in person
  with proof of qualifications. Otherwise a licensed contractor must pull it.
- Exception: a homeowner may pull a gas fireplace permit to install the insert themselves,
  but a licensed gas fitter must make the gas line connection.
- Homeowners cannot do HVAC/mechanical work.
- Rough-in and final inspections required; someone 18+ must be present. Inspections booked
  via 311 or VISTA; next-day requests by 2 p.m.
  Sources: https://www.calgary.ca/development/home-building/trades-permits.html
           https://www.calgary.ca/development/permits/plumbing-gas.html
- Contractor trade permit: $112 processing + $9.79 per $1,000 of construction value; SCC fee
  4% of permit fee ($4.50 min / $560 max); $116.50 minimum.
  Source: https://www.calgary.ca/content/dam/www/pda/pd/documents/fees/building-and-trade-permit-fee-schedule.pdf

**Alberta trade licensing**
- Plumber is a **compulsory certification trade** in Alberta — you must hold a journeyperson
  certificate, a recognized trade certificate, or be a registered apprentice to perform the
  restricted activities. Apprenticeship is 4 periods, each 1,560 hours of work experience +
  8 weeks classroom. Red Seal endorsement requires passing **both** the Plumber and the
  Gasfitter Class B interprovincial exams. Gasfitting is a separate ticket from plumbing.
  Source: https://tradesecrets.alberta.ca/trades-in-alberta/profiles/006/
- **Owner exemption**: the restricted activities may be performed by "any individual who is
  performing the restricted activity in respect of any property that the individual owns, has
  possession of or control over, and intends only for personal and not-for-profit use by the
  individual." The "not-for-profit use" wording strongly implies the exemption does NOT cover
  work in a rental unit or a suite you intend to rent — present that as a reasonable reading,
  clearly flagged as such, NOT as settled law, and tell readers to confirm with Alberta
  Apprenticeship and Industry Training or a lawyer.
  Source: https://tradesecrets.alberta.ca/trades-in-alberta/profiles/006/classes-of-individuals/

**Backwater valves**
- "A plumbing permit is required to install a back-flow prevention device."
  Source: https://www.calgary.ca/environment/resources/climate-ready-measures-drainage-and-water-management.html
- City of Calgary plumbing advisory (dated Oct 4, 2022): National Plumbing Code 2020 requires
  fixtures located below the level of the adjoining street and subject to backflow to be
  protected (NPC 2020 s. 2.4.6.4). A normally-open backwater valve **may only serve one
  dwelling unit**; because a secondary suite is a separate dwelling unit, one valve cannot
  protect both. Existing shared installations may need to "remove, reconfigure, or install
  backwater protection to meet the minimum requirements." **The advisory itself states it has
  no legal status and cannot serve as official code interpretation — say so on the page.**
  Source: https://www.calgary.ca/content/dam/www/pda/pd/documents/building/advisories/plumbing-advisory-secondary-suites-backwater-valves-and-protection-from-backflow.pdf
- **As of December 2026 there is still no City of Calgary rebate, subsidy or grant for
  residential backwater valves or sump pumps.** Re-verified 2026-12-19 against three City
  programs. The Climate Ready page discusses both devices and offers no financial incentive.
  The stormwater incentive remains a **developer** program for multi-residential or mixed-use
  development in the Established Area, up to **$50,000** for on-site stormwater storage —
  neither device is an eligible category. **Two drifts recorded 2026-12-19:** the "3+ primary
  housing units" threshold is **no longer stated** on the On-site Stormwater Funding Pilot page
  (it names no minimum unit count), and the pilot is now listed as **Full**, with applications
  waitlisted since **13 February 2026**. Do not restate the 3-unit figure.
  **⚠️ Re-verified 2026-12-26, and the 3-unit figure was STILL LIVE in the table on
  `/backwater-valve-rebate-calgary/`** — the 2026-12-21 run recorded fixing it "in both files"
  but only caught the `.json`. Removed from the `.html` on 2026-12-26. *When a note says a claim
  was fixed in both files, grep for it anyway.*
  **New 2026-12-26: the citation for the $50,000 and the eligibility must now be the PILOT page,
  not the incentive page.** `stormwater-incentive-program.html` has been rebuilt as a hub listing
  three pilots (On-site Stormwater Funding Pilot, Stormwater Extension Pilot, Plug & Play On-site
  Stormwater Designs) and **no longer carries the $50,000 figure or any eligibility criteria at
  all**. Those now live only on the pilot page, which states: multi-residential or mixed-use
  developments with multi-residential components, in the Established Area, that include on-site
  stormwater storage meeting City requirements; reimbursement of construction costs **up to
  $50,000**; eligible categories are storage, pipes and connections, manholes/inlets,
  excavation/backfill, construction labour and engineering/design; **not** eligible are
  administrative, financing, legal, marketing and land-acquisition costs. Backwater valves and
  sump pumps are not mentioned.
  Sources: https://www.calgary.ca/development/home-building/stormwater-incentive-program.html
           https://www.calgary.ca/development/home-building/on-site-stormwater-funding-pilot.html
- ⚠️ **The City does now run a residential plumbing rebate, and it covers none of this.** The
  **Home Water Savings Rebate Program** (City of Calgary with Green Calgary) pays up to **$150**
  toward one WaterSense-labelled toilet, bathroom sink faucet or showerhead, one per applicant
  and address, for fixtures bought and installed on or after **4 August 2026**, running until
  **28 February 2027** or until roughly 1,500 rebates are allocated. Needs an ENMAX Water
  Account number. **Explicitly excluded:** water treatment systems (so no softeners), outdoor
  watering products, irrigation controllers, labour, installation and plumbing services. Sump
  pumps and backwater valves are not mentioned at all. **Say "no rebate for this device", never
  "the City has no plumbing rebates".** Confirmed 2026-12-19.
  Source: https://www.calgary.ca/environment/programs/home-water-savings-rebate-program.html
  For contrast: **EPCOR offers Edmonton homeowners up to $800** for interior or exterior
  backwater valve installation, first-come first-served and subject to available funding.
  **🔴 Corrected 2026-12-26 — the eligibility is conjunctive, not alternative.** This brief and
  `/backwater-valve-rebate-calgary/` both said "built before 1989 **or** with prior sanitary
  backup history". EPCOR's page requires the home to be **built before 1989 AND to have a history
  of basement flooding from sanitary sewer backup AND to be in an Edmonton area with previous
  neighbourhood flooding**, plus no backwater valve already installed, no earlier subsidy at that
  address, and a separately serviced single-family home or duplex. Do not restate the "or".
  Also as of 2026-12-26: **EPCOR's pre-approval inspection by its Flood Prevention team is
  "suspended until further notice"**, with the other eligibility requirements still applying.
  (Read as a stored copy dated 25 December 2026, not a live read.)
  Source: https://www.epcor.com/ca/en/ab/edmonton/safety/home/flood-prevention-at-home/backwater-valve-subsidy.html
  Frame this as "as of December 2026" and tell readers to re-check calgary.ca — absence of
  evidence is strong here but not absolute.

**Sump pumps / basement flooding**
- "Basement flooding is the responsibility of the homeowner. The City will only assess the
  flooding situation. The City does not pump water out of basements." "It is the homeowners'
  responsibility to maintain the pump."
- Sump discharge may **not** drain to neighbouring properties, lanes, sidewalks, boulevards,
  streets, or into a foundation drain or weeping tile — per the Community Standards Bylaw.
  Source: https://www.calgary.ca/water/flooding/basement-flooding-and-seepage.html
- City guidance: replace sump pumps "every 10 years, or sooner." Also verbatim from the same
  page, added 2026-12-19: **"All sump pumps should have a backup power supply installed"**,
  by generator or battery system; **"Do not use potable-water powered backup pumps"**; and
  **"Discharged water should clear the backfill zone of your foundation."**
  Source: https://www.calgary.ca/environment/resources/climate-ready-measures-drainage-and-water-management.html
- Added 2026-12-19 from the basement-flooding page: position downspouts away from the house and
  neighbours, **"at least six feet from your foundation"**; landscape so water drains away from
  the foundation; and **"Basement seepage due to a sump pump malfunction is also the homeowners'
  responsibility."** The page also notes soil "can act like a sponge or cause the level of the
  underground water table to rise." **It does NOT distinguish surface water from groundwater** —
  do not cite it for a claim that most Calgary wet basements are a surface-water problem. That
  claim was hedged out of `/sump-pump-calgary/` on 2026-12-19; it is unsourced.
  Source: https://www.calgary.ca/water/flooding/basement-flooding-and-seepage.html
- 🔑 **Sump discharge to an inside drain — ANSWERED 2026-12-19, this was a DO-NOT-STATE for four
  months.** Wastewater Bylaw **14M2012** (office consolidation, current to amending bylaw
  42M2021; s. 19 amended by 9M2015, the clear-water-waste definition by 42M2021) defines
  **"foundation drainage"** as "water collected beneath the surface of the ground by a foundation
  drain or weeping tile" and counts it as **"clear water waste"** (water "originating from sources
  other than wastewater streams", including roof and foundation drainage). **Section 19:** a
  person must not release, or allow to be released, any clear water waste into the wastewater
  system unless (a) they hold a permit from the Director, Water Services or the Director, Water
  Resources, or (b) the clear water waste is foundation drainage connected to the wastewater
  system **before 1973**. **Schedule "J", s. 19:** offence "Directing, or allowing clear water
  waste to be directed, into the wastewater system" — minimum penalty **$500**, specified penalty
  **$1,500**. **Caveats that must travel with this fact:** the bylaw never uses the words "sump
  pump" (it regulates the water, not the appliance), so the step from foundation drainage to the
  water in a sump pit is an inference and must be flagged as one; it was read as an office
  consolidation served from a **stored copy** on 2026-12-19, not a live read; and the page must
  still route the reader to 311 for their own address. The pre-1973 grandfathering is the reason
  some older Calgary basements lawfully have that connection — say so, it is the most useful
  local detail on the subject and no competitor publishes it.
  Source: https://www.calgary.ca/content/dam/www/uep/water/documents/water-documents/14M2012-wastewater-office-consolidation.pdf
- Related, and **not** about sump pumps: the City instructs residents to "Drain hot tubs and
  swimming pools directly into the wastewater drain located in the basement of your residence",
  and says downspouts and eavestroughs "must not terminate within 2 metres of a surface drainage
  facility". Bylaw 14M2012 has a separate s. 19.1 offence for releasing pool water without
  approval. Confirmed 2026-12-19.
  Source: https://calgary.ca/bylaws/sewers.html

**Water hardness (2025 City data, mg/L CaCO3)**
- Bearspaw plant: Jan–Mar 151–200 · Apr–Jun 141–192 · Jul–Sep 151–177 · Oct–Dec 168–197
- Glenmore plant: Jan–Mar 208–274 · Apr–Jun 181–245 · Jul–Sep 191–216 · Oct–Dec 213–248
- Converted at 17.1 mg/L per grain: Bearspaw ≈ 8.2–11.7 gpg, Glenmore ≈ 10.6–16.0 gpg
  ("hard" to "very hard"). The City page does not publish gpg — if you show gpg, state that
  you converted it and show the divisor.
- The City does **not** recommend softeners; it says consumers should "thoroughly research the
  various water softener systems available before deciding," notes salt-based systems "may not
  be suitable for people on sodium-reduced diets," and states there are "no known health
  effects associated with calcium and magnesium minerals in drinking water."
  Source: https://www.calgary.ca/water/drinking-water/water-quality-water-hardness-water-data.html
- **Unknown**: which neighbourhoods are served by which plant. Do not guess. Tell readers to
  ask 311 if they want to know which plant serves them.

**Water rates and leaks (2026 and 2027 — all re-confirmed 2026-12-12)**
- 2026: water $1.7409/m³ + $13.83 per 30 days; wastewater $1.9050/m³ + $23.45 per 30 days;
  stormwater $17.00 per 30 days; typical metered bill $119.21/month (19 m³). Flat-rate customers
  pay roughly 68% more than metered. **Unchanged since 2026-01-01.**
  Source: https://www.calgary.ca/water/water-utility/residential-water-rates-and-billing.html
- **2027, effective 1 January 2027:** water $1.9903/m³, wastewater $2.4292/m³, stormwater $17.99
  per 30 days; **both fixed service charges unchanged** at $13.83 and $23.45; typical metered bill
  **$133.71/month**, which the City puts at +$14.50 / +12.2%.
  Source: https://www.calgary.ca/water/water-utility/2027-water-rates-and-billing.html
- 🔑 **Calgary does not meter sewage.** Verbatim from both rate pages: "the wastewater usage is
  your water usage multiplied by 0.88" (about 88% of water used returns to the wastewater system;
  the same factor applies year-round). **Any marginal-cost arithmetic MUST apply the 0.88 to the
  wastewater rate only.** Adding the two usage rates together overstates the cost of a leak by
  about 7% and is the error this site published from 2026-08-16 until 2026-12-12.
- **The 88% is a blanket factor, not a measurement of what reached a drain.** The bill page states
  the residential share is 88% (business 90%, multi-family 95%) and that the percentages
  "account for water that doesn't enter the wastewater system, such as water used outdoors" — so
  the outdoor allowance is already inside the factor. **DO NOT state that an outdoor leak, an
  irrigation line or any other water that never reaches a drain escapes the wastewater charge, or
  quote a water-only cost for it.** Anything downstream of the meter is billed at the full marginal
  rate. That claim was published on /water-bill-leak-calgary/ and was removed 2026-12-12.
  Source: https://www.calgary.ca/water/water-utility/how-to-read-your-water-bill.html
- City leak benchmark: "A slow leak that takes a minute to fill a 500ml pop bottle can add over
  twenty cubic metres a month." Meter check: shut everything off and watch the flow register.
  Source: https://www.calgary.ca/water/programs/water-leaks-and-basic-repairs.html
- Derived (show your working), **2026**: marginal cost $1.7409 + (0.88 × $1.9050) = **$3.4173/m³**,
  so 20 m³ = **$68.35/month ≈ $820/year**.
  **2027**: $1.9903 + (0.88 × $2.4292) = **$4.1280/m³**, so 20 m³ = **$82.56/month ≈ $991/year**.
  Label all of these clearly as calculations from the City's own figures, not City-published numbers.
- **The reconciliation proof — use it, it is the strongest credibility move on the site.**
  19 m³ × $1.7409 + 19 × 0.88 × $1.9050 + $54.28 fixed = **$119.21**, exactly the typical bill the
  City publishes for 2026. The same method on 2027 rates gives $133.70 against the City's $133.71.
  Without the 0.88, 2026 comes out at $123.55 and neither year reconciles.
- The City page makes **no** mention of bill credits or leak forgiveness. Say so honestly
  rather than implying relief exists. (Re-confirmed 2026-12-12.)

**Frozen pipes**
- Homeowner owns all repair cost on the private-property portion of the service line,
  **including a frozen or damaged water meter**. City advises a minimum indoor temperature of
  **15 °C**, UL-listed heat tape, and disconnecting garden hoses. Report via **311**. The City
  "may send a crew to confirm if your service is frozen," response "may be delayed due to high
  volumes," and the homeowner must sign a **Work Authorization Form** before the City will thaw
  the private portion. At-risk properties receive letters directing them to the City's Frozen
  Pipes Prevention Program.
  Source: https://www.calgary.ca/water/drinking-water/frozen-water-lines.html
  (URL unchanged; the page is now titled **"Protect your water lines and meter from freezing"**
  — cite it under that title, not the old "Frozen water lines". Confirmed 2026-09-12.)

**Insurance (Alberta)**
- An Alberta brokerage states most insurers require a vacant home be checked every **24–72
  hours** for burst-pipe damage to be covered, and that clogs and high water pressure are
  treated as maintenance and likely not covered. A **service line endorsement** is the add-on
  covering tree roots, corrosion and shifting earth. Attribute this to the brokerage, not to
  "insurers" generally, and tell readers to read their own policy.
  Source: https://acera.ca/are-burst-pipes-covered-by-home-insurance-in-alberta/

**Competitor-reported plumber rates (label as self-reported, not authoritative)**
- Independent plumbers $85–$120/hr; plumbing companies $95–$150/hr; emergency/after-hours
  $150–$250/hr. Source: https://mrmikesplumbing.ca/what-do-plumbers-charge-per-hour-in-calgary/
  (updated Dec 2025). State plainly that no authoritative public source for Calgary plumber
  rates exists and every published figure is a company's self-report.

**Google guidance (for the About page)**
- Google's helpful-content documentation (last updated Dec 10, 2025) uses a "Who / How / Why"
  framework and asks for transparency about how content is produced, including any use of
  automation. Source: https://developers.google.com/search/docs/fundamentals/creating-helpful-content

## DO NOT STATE — unverified, do not publish

- Whether the City charges to thaw a frozen service line, or charges when 311 dispatches
  crews and the blockage turns out to be private-side.
- Whether Calgary has a formal damage-claim/compensation process for City-caused backups.
- ~~Whether discharging a sump pump to the **sanitary** sewer is prohibited in Calgary.~~
  **RESOLVED 2026-12-19 — see the sump pump block above. This may now be stated, with the
  caveats recorded there. Do not reintroduce the "we can't verify this" framing.**
- Whether the City bears liability for boulevard/City-owned tree roots in a private line.
- Any published City of Calgary distribution water-pressure standard in psi.
- The re-inspection fee (the published schedule shows arithmetic that doesn't reconcile).
- Typical Calgary costs for frost-free sillcock replacement or BBQ gas line installation.
- Which neighbourhoods are served by Bearspaw vs Glenmore.
- Permit processes for Airdrie, Cochrane, Okotoks or Chestermere — separate authorities.
- Any specific dollar cost as fact. Ranges only, always labelled as planning estimates.

If you need a fact not on the verified list, verify it live with WebSearch/WebFetch and cite
the primary source, or write around it. When in doubt, say "confirm with 311" — that honesty
is a competitive advantage on this site, not a weakness.

## Full site URL list (for internal linking)

```
/                                              Pillar — Calgary plumber
/emergency-plumber-calgary/                    Emergency plumbing
/no-hot-water-calgary/                         No hot water / tank leaking
/hot-water-tank-lifespan-calgary/              How long tanks last here
/water-heater-permit-calgary/                  Water heater permits
/calgary-hard-water/                           Hard water & softeners
/low-water-pressure-calgary/                   Low water pressure
/water-bill-leak-calgary/                      High water bill / finding leaks
/drain-cleaning-calgary/                       Drain cleaning
/sewer-water-line-responsibility-calgary/      Who owns which pipe
/backwater-valve-rebate-calgary/               Backwater valve rebates
/backwater-valve-secondary-suite-calgary/      Backwater valves & suites
/sump-pump-calgary/                            Sump pumps
/sewer-scope-buying-home-calgary/              Sewer scope before buying
/frozen-pipes-calgary/                         Frozen & burst pipes
/frozen-sewer-line-calgary/                    Frozen sewer lines
/winterize-outdoor-tap-calgary/                Winterize outdoor tap
/plumber-cost-calgary/                         What plumbers charge
/homeowner-plumbing-permits-alberta/           DIY plumbing & the law
/gas-line-permit-calgary/                      Gas line permits
/basement-bathroom-plumbing-calgary/           Basement bathroom plumbing
/hot-water-tank-replacement-calgary/           Hot water tank replacement (pub. 2026-08-24)
/tank-vs-tankless-operating-cost-calgary/      Tank vs tankless running cost (pub. 2026-08-26)
/leak-detection-calgary/                       Leak detection (pub. 2026-08-31)
/gas-vs-electric-water-heater-calgary/         Gas vs electric water heaters (pub. 2026-09-02)
/water-softener-installation-calgary/          Water softener installation (pub. 2026-09-07)
/tankless-water-heater-installation-calgary/   Tankless water heater installation (pub. 2026-09-14)
/sewer-line-repair-calgary/                    Sewer line repair (pub. 2026-09-21)
/home-pipe-materials-calgary/                  What your pipes are made of (pub. 2026-09-23)
/backwater-valve-installation-calgary/         Backwater valve installation (pub. 2026-10-12)
/sewer-camera-inspection-calgary/              Sewer camera inspection (pub. 2026-11-23)
/sewer-cleanout-installation-calgary/          Sewer cleanout installation (pub. 2026-11-30)
/water-service-line-replacement-calgary/       Water service line replacement (pub. 2026-12-07)
/landlord-tenant-plumbing-alberta/             Landlord or tenant: who pays (pub. 2026-12-07)
/backflow-testing-calgary/                     Backflow testing & cross connections (pub. 2026-12-14)
/sewer-smell-house-calgary/                    Sewer smell in the house (pub. 2026-12-16)
/toilet-replacement-calgary/                   Toilet replacement and the $150 rebate (pub. 2026-12-21)
/boiler-in-floor-heating-calgary/              Boilers & in-floor heating: permits (pub. 2026-12-28)
/discoloured-water-calgary/                    Brown, cloudy or musty water (pub. 2026-12-30)
/about/                                        About / trust
/contact/                                      Contact & free quote
```

## Available hero images (reference by filename)

`hero-pillar.jpg` `hero-emergency.jpg` `hero-hotwater.jpg` `hero-tank-age.jpg`
`hero-permit.jpg` `hero-hardwater.jpg` `hero-pressure.jpg` `hero-waterbill.jpg`
`hero-drain.jpg` `hero-sewer-line.jpg` `hero-backwater.jpg` `hero-suite.jpg`
`hero-sump.jpg` `hero-sewerscope.jpg` `hero-frozen.jpg` `hero-frozen-sewer.jpg`
`hero-hosebib.jpg` `hero-cost.jpg` `hero-diy.jpg` `hero-gasline.jpg`
`hero-basement-bath.jpg` `hero-about.jpg` `hero-contact.jpg`

## Finally

After writing your files, run `cd /root/calgaryplumbingquotes && python3 build.py` to confirm
they compile. Fix any JSON syntax errors. Report which files you created and the word count
of each body.
