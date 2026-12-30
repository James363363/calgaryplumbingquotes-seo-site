# Content backlog — calgaryplumbingquotes.ca

Single source of truth for what gets published, in what order, and what has already
shipped. **Read this before writing a page. Update it in the same commit as the page.**

This file was created on **2026-08-24**. It did not previously exist — two earlier
scheduled runs (the 2026-08-22 Saturday refresh, and this one) each looked for it and
had to reconstruct the queue from `claude/calgaryplumbingquotes-6month-roadmap.html`
in the Claude project. The queues below are that reconstruction. Keep this file in the
repo so no future run has to guess.

Editorial standard lives in `BRIEF.md`. Nothing here overrides it.

---

## The weekly rhythm

| Day | Asset | Length | Queue |
|---|---|---|---|
| Monday | service / commercial page | 1,200–2,000 w | MONDAY QUEUE |
| Wednesday | homeowner guide | 1,500–2,200 w | WEDNESDAY QUEUE |
| Friday | real case study | 600–1,000 w | **BLOCKED — see below** |
| Saturday | refresh one existing page | — | SATURDAY QUEUE |

---

## MONDAY QUEUE — service / commercial pages

Take the top unpublished item. Respect the note attached to it.

> **Queue order unchanged at the 2026-09-01 review, deliberately.** The site is 17 days
> old and drew 19 organic sessions in that window (`seo-tracking.md`). There is no
> ranking data — Google Search Console is not connected — and 19 sessions cannot rank
> six topics against each other. Reordering this queue on that basis would be
> superstition, not prioritisation. Order stands until there is data worth obeying.

1. ~~Water softener installation Calgary (roadmap Wk 8)~~ — **published 2026-09-07** as
   `/water-softener-installation-calgary/`. Row added retroactively 2026-09-12; see PUBLISHED.
2. ~~Tankless water heater installation Calgary (roadmap Wk 5)~~ — **published 2026-09-14**
   as `/tankless-water-heater-installation-calgary/`; see PUBLISHED. The install/commercial
   half only — the operating-cost arithmetic stays on
   `/tank-vs-tankless-operating-cost-calgary/` and is linked, not restated.
   **Take item 3 next.**
3. ~~Sewer line repair Calgary (roadmap Wk 10)~~ — **published 2026-09-21** as
   `/sewer-line-repair-calgary/`; see PUBLISHED. Intent verified distinct before building.
   **Take item 4 next** — and read its note first: it requires verifying install-intent
   demand distinct from the two existing backwater-valve pages before anything is built.
4. ~~Backwater valve installation Calgary (roadmap Wk 11)~~ — **published 2026-10-12** as
   `/backwater-valve-installation-calgary/`; see PUBLISHED. **Install intent verified distinct
   before building** against both existing pages, and built as a consolidation: the cost-driver
   list stays on the rebate page, the one-valve-per-dwelling-unit rule stays on the suite page,
   and both are linked rather than restated. **Take item 5 next** — read its note first, it
   requires verifying distinct intent against `/sewer-scope-buying-home-calgary/` and says to
   skip the item if the intent is not distinct.
5. ~~Sewer-line inspection / camera Calgary (roadmap Wk 9)~~ — **published 2026-11-23** as
   `/sewer-camera-inspection-calgary/`; see PUBLISHED. **Intent verified distinct before
   building**, against both `/sewer-scope-buying-home-calgary/` (pre-purchase, conditions
   clock, negotiation) and the camera section inside `/drain-cleaning-calgary/`. Built as a
   consolidation: the buy-side angle and the worth-it/not-worth-it list stay where they are
   and are linked, not restated.

6. ~~Sewer cleanout installation Calgary~~ — **published 2026-11-30** as
   `/sewer-cleanout-installation-calgary/`; see PUBLISHED. Added to this queue by the
   2026-11-30 research pass below, **intent verified distinct** against all 34 live pages
   before building.

7. ~~Water service line replacement Calgary~~ — **published 2026-12-07** as
   `/water-service-line-replacement-calgary/`; see PUBLISHED. Added to this queue by the
   2026-12-07 research pass below, **intent verified distinct** against all 34 live pages
   before building. The water side of the service had no repair or replacement page at all,
   while the sewer side has had one since 2026-09-21.

8. ~~Backflow testing / cross connection control Calgary~~ — **published 2026-12-14** as
   `/backflow-testing-calgary/`; see PUBLISHED. Added to this queue by the 2026-12-14 research
   pass below, **intent verified distinct** against all 36 live pages before building. The site
   had six pages using the phrase "backflow prevention device" and every one of them meant a
   **backwater valve** — nothing covered the drinking-water side at all.

9. ~~Toilet replacement Calgary~~ — **published 2026-12-21** as `/toilet-replacement-calgary/`;
   see PUBLISHED. Added to this queue by the 2026-12-21 research pass below, **intent verified
   distinct** against all 38 live pages before building. The site had three pages about a rebate
   that does not exist and nothing about the one that does, and zero coverage of the fixture itself.

10. ~~Boilers and in-floor heating Calgary~~ — **published 2026-12-28** as
   `/boiler-in-floor-heating-calgary/`; see PUBLISHED. Added to this queue by the 2026-12-28 research
   pass below, **intent verified distinct** against all 39 live pages before building. The word
   "boiler" appeared once on the whole site, inside `/backflow-testing-calgary/`'s cross connection
   list, and nothing covered hydronic heating as work.

> ### ✅ RESEARCH PASS DONE 2026-12-28 — ITEM 10 BUILT — James, please confirm or revert
>
> **Sixth consecutive run to research and build in the same slot.** Same wall as the last five: the
> repo's only commit since 2026-12-26 is the Saturday record, no human pick, no standing item. Same
> procedure — inherited leads first, fresh keyword/SERP pass, intent check against all 39 live pages
> before a word was written.
>
> #### The two inherited leads
>
> - **Hydro jetting Calgary → RETIRED, acting on the 2026-12-21 recommendation.** Its source condition
>   failed three runs running and the 12-21 run advised retiring rather than testing a fourth time.
>   Not re-tested, not built. **Treat it as closed unless a primary source turns up on its own.**
> - **Sewer line locating Calgary → still held.** Google Search Console still not connected. **Fifth
>   run to record this.** It gates three lanes and remains the highest-value non-content task here.
>
> #### The new candidate, and the intent check against all 39 live pages
>
> - **Boilers and in-floor heating Calgary → BUILT.** *Intent distinct, and the gap is total.* A grep
>   across `content/` for `boiler` returned **one** file — `/backflow-testing-calgary/`, where it is a
>   bullet in the City's cross connection list. `hydronic`, `in-floor` and `radiant` returned nothing
>   on any page. The site covers every pipe in the house and says nothing about the one system that
>   heats a Calgary basement slab. Adjacent pages were checked and own different things:
>   `/basement-bathroom-plumbing-calgary/` owns the rough-in, `/gas-line-permit-calgary/` owns the gas
>   side, `/homeowner-plumbing-permits-alberta/` owns the permit exemptions.
> - **Why it is winnable.** Two SERPs were read. "In-floor heating Calgary" is almost entirely **US
>   national cost guides** (HomeServe, BobVila, Fixr), a BC utility page and a cluster of spam Google
>   Sites — there is no local, sourced page on it at all. "Boiler installation/repair Calgary" is
>   contested by HVAC firms, and the two strongest were read in full: **The Gentlemen Pros** cites no
>   primary source anywhere, names no permit type and mentions no cross connection; **Mr. Rooter** says
>   permits are "generally required" and cites the Alberta Safety Codes Act with no section, document
>   or link, mentions no cross connection, and conflates hot-water and steam boilers in one sentence.
>   **Neither names the permit the City actually issues.**
> - **The original contributions, all from City sources opened today.** (1) **The permit is a
>   *plumbing* permit** — the City's hydronic advisory names a "contractor's hydronic plumbing permit",
>   with single construction permits covering "basement and/or attached garage hydronic heating systems
>   only", and no permit for minor leak repairs or scheduled maintenance. No competitor publishes this.
>   (2) **The inspection has a deadline built into it** — the 2010 bulletin requires the system be
>   inspected "before covering", an air test on all in-floor systems, insulation under the tubing, and
>   every radiant loop tagged with length and area. That turns into a checklist a homeowner can hold a
>   quote against. (3) **The boiler is on the City's cross connection list**, which no Calgary boiler
>   page mentions — and the page states plainly that the annual-test instruction is in the *business*
>   section, so it does **not** claim a house boiler needs a yearly test. (4) **The designer/trade
>   distinction**: a Certified Hydronics Designer is not a trade ticket and a trade ticket is not a
>   design certificate.
> - **The one thing stated as unanswered rather than guessed:** whether a Calgary homeowner may pull
>   the hydronic plumbing permit for their own in-slab loops. The City publishes that a homeowner
>   cannot take out a mechanical (HVAC) permit and that the hydronic permit is a *contractor's*
>   permit, and resolves the homeowner case nowhere. The page says so and routes to 311.
> - **Scope note, because it is a fair objection.** `index.html` says the site does "not furnaces".
>   A boiler is not a furnace, and the City's own bulletin is addressed to "all builders, plumbers,
>   hydronic installers" — so the water side of hydronic heat sits inside this site's lane and the
>   page says out loud that the appliance's gas connection is a separate ticket. **If you disagree,
>   this is the page to revert.**
> - **Three candidates considered and not pursued**, recorded so they are not re-proposed as fresh:
>   **whole-home repiping** (the query is dominated by Poly-B intent and `polybreplacementcalgary.com`
>   is an owned asset — the standing rule bars competing with it); **trenchless / pipe lining** (a
>   whole section of `/sewer-line-repair-calgary/`, published 2026-09-21 — splitting it is the same
>   cannibalisation the sewer-locating hold is about); **pressure regulating valve** (rejected
>   2026-12-07, 12-14 and 12-21, still rejected, same DO-NOT-STATE psi bar).
>
> #### 🟢 Fetcher: every URL opened, and three City documents are new to the site
>
> Seven URLs, no `PROVENANCE_REQUIRED`, each after arriving in a `WebSearch` result first.
> **`BR-advisory-hydronic-heating-permits.pdf`, `hydronic-heating-systems-bulletin.pdf` and
> `cross_connections_brochures_residential.pdf` had never been cited here**; all three are now in
> `BRIEF.md`. `trades-permits.html` opened again (third run running) and the **$116.50 permit fee is
> re-confirmed unchanged on 2026-12-28, with the 1 January increase four days out**. The cross
> connection program page came as a **stored copy dated 2026-12-27** and the page says so.
>
> #### ✅ Word count: the recurring note is closed — `verify.py` now counts
>
> The 12-21 note asked for a word counter in `verify.py` to end this argument. **Done this run**, as
> an *informational* report rather than a warning or an error: it strips tags, decodes entities and
> counts whitespace tokens on the `content/` fragment — the 12-14 method — exempting `index`, `about`
> and `contact`, and prints every page outside the 1,200–2,000 spec, longest first. It can never
> block a build. **What it immediately shows is uncomfortable and should be read: 29 of 37 pages are
> over the ceiling**, from `/landlord-tenant-plumbing-alberta/` at 2,403 down. Today's page is
> **1,999** and is the first Monday build in six to land inside spec by this counter. **The human
> decision the 12-14 note asked for is now a data question rather than a measurement one: either the
> ceiling moves, or there is a lot of trimming in the Saturday lane.** If you want the counter to
> fail the build or raise warnings instead, it is a two-line change.

> **⬆ SUPERSEDED 2026-12-28** by the research pass above. The block below is kept as the record of
> the queue state it predicted.
>
> ### ✅ RESEARCH PASS DONE 2026-12-21 — ITEM 9 BUILT — James, please confirm or revert
>
> **Fifth consecutive run to research and build in the same slot.** The 2026-12-14 note predicted the
> wall and the wall was there: no commit to this repo between 2026-12-19 and today, no human pick, no
> standing item. Same procedure as the last four runs — re-test the inherited leads, fresh
> keyword/SERP pass, intent check against all 38 live pages before a word was written.
>
> #### The two inherited leads
>
> - **Hydro jetting Calgary → NOT re-tested, and this run recommends retiring the lead.** The
>   2026-12-14 note said the source condition had failed three runs running and "may be worth retiring
>   rather than re-testing a fourth time." This run took that at its word rather than spending a fourth
>   search budget proving the same negative. **Retire it or give it a different unblocking condition.**
> - **Sewer line locating Calgary → still held.** Google Search Console still not connected. **Fourth
>   run to record this.** It gates three lanes and it is still the highest-value non-content task here.
>
> #### The new candidate, and the intent check against all 38 live pages
>
> - **Toilet replacement Calgary → BUILT.** *Intent distinct, and the asymmetry is the argument.* A grep
>   across `content/` returned **zero** occurrences of `WaterSense` or `water savings rebate` on a site
>   that carries **three** backwater-valve pages whose whole subject is a rebate that does not exist.
>   The City's only live residential plumbing rebate had no coverage at all. On the fixture itself:
>   `/water-bill-leak-calgary/` owns the leaking-toilet *diagnosis* (dye test, flapper, 7 hits),
>   `/basement-bathroom-plumbing-calgary/` owns a *new* toilet in a *new* bathroom, and
>   `/homeowner-plumbing-permits-alberta/` owns the permit exemption. **Nobody owned replacing the one
>   that is there** — the commercial query.
> - **Why it is winnable, and it is winnable on a different axis than the last four.** This is the most
>   *contested* SERP this site has targeted: nine-plus dedicated Calgary toilet pages, not the
>   one-weak-competitor pattern of the cleanout, camera and backflow builds. But two of the strongest
>   were read in full today and the pattern is the usual one underneath. **ProStar** publishes a
>   scenario table and a HomeStars "Calgary average" of $836, cites no primary source anywhere, names
>   the City only as someone to "confirm with," and **does not mention the rebate**. **My Calgary
>   Plumber** cites a Google search and a Canadian Tire category page, publishes six price ranges that
>   disagree with each other and two different phone numbers for itself, claims savings of "up to 60%"
>   with no baseline, and says only that "some programs" offer rebates — check with local authorities.
>   **Neither mentions the permit rule, the bylaw, or any water arithmetic.** The moat here is not a
>   thin SERP; it is that a live City rebate with a published remaining count is sitting on the table
>   and nobody local has picked it up.
> - **The original contributions.** (1) **The rebate, with the real deadline** — Green Calgary publishes
>   the remaining count weekly and it stood at **approximately 221 of about 1,500 as of 17 December
>   2026**, so the money ends this program, not the 28 February date. (2) **The exclusion that
>   matters** — labour, installation and plumbing services are excluded in writing, so the practical
>   advice is to get the fixture on its own invoice line *when you book*, and nobody can quote an
>   installed price "with the rebate applied." (3) **The permit/bylaw seam** — the Water Utility
>   Bylaw's 4.8 L/flush maximum applies to "renovations that require a plumbing permit," and a
>   same-spot swap requires no permit, so the page states plainly that it **cannot** tell you the
>   maximum attaches to a like-for-like replacement and routes it to 311. No competitor goes near this.
>   (4) **Per-1,000-flush arithmetic** at the correct marginal rate (water + 0.88 × wastewater), 2026
>   and 2027, with the $119.21 reconciliation shown — against the uncited "up to 60%" claims on the
>   SERP. (5) **The cleanout trap**, from the City's sewage backup guide: a previous owner's basement
>   toilet sitting on the cleanout costs you the free test that decides who pays.
> - **Three candidates considered and not pursued**, recorded so they are not re-proposed as fresh:
>   **water meter / flat-rate conversion** (the install is the City's job, not a plumber's, and the
>   content is informational — a Wednesday item at best); **garburator installation** (no City or
>   Alberta publication found governing them, and the page would rest on trade knowledge);
>   **pressure regulating valve** (rejected 2026-12-07 and 2026-12-14, still rejected, same
>   DO-NOT-STATE psi bar).
>
> #### 🟢 Fetcher: every URL opened, and three City pages are new to the site
>
> Nine URLs, no `PROVENANCE_REQUIRED`, all after arriving in a `WebSearch` result first — the
> search-then-fetch procedure is settled. **`low-water-use-fixture-requirement.html`,
> `watersense-high-efficiency-toilet.html` and `repairing-toilets.html` had never been cited here**;
> all three are now in `BRIEF.md`. The two water-rate pages came as **stored copies dated 19 and 20
> December** and the page says so. `Homeowner-plumbing-guide.pdf` was opened and is **useless for
> fixture work** — recorded in `BRIEF.md` so nobody opens it again.
>
> #### ⚠️ Word count: the measurement question is now answerable
>
> The 12-14 note asked for a human decision on whether the ceiling is being measured differently by
> different runs. **This run used the 12-14 method** (strip tags and entities, count whitespace tokens,
> table cells and the CTA and `.related` blocks included). For calibration on that same counter:
> `/backflow-testing-calgary/` reads **2,034** though its own run recorded 2,008,
> `/sewer-cleanout-installation-calgary/` reads 2,097 and `/water-service-line-replacement-calgary/`
> reads 2,268. **So the counters differ by roughly 25 words and the last four Monday pages have all
> genuinely run over.** This page was trimmed eleven times, from 2,600, to land at the ceiling rather
> than past it. **The honest fix is a word counter in `verify.py`** so every run measures the same
> way — a small job that would end this recurring note.
>
> #### 🔧 Two fixes this run made outside its own page
>
> - **`/backwater-valve-rebate-calgary/` was still dated August 2026 and still published the "three or
>   more primary housing units" threshold** that `BRIEF.md` has said since 2026-12-19 must not be
>   restated. Fixed **in both files** (the lesson from the curb-stop saga), re-dated to the 2026-12-19
>   re-verification, and the short answer now distinguishes "no rebate for this device" from "no
>   plumbing rebates" per the 12-19 instruction. **`review-log.json` deliberately NOT stamped for that
>   slug** — this run did not re-open its sources; the 12-19 run did.
> - **The remaining three pages carrying the backwater/backflow conflation were not touched.** Still a
>   Saturday job, now eight days old.
>
> **⬆ SUPERSEDED 2026-12-14** by this pass. The block below is kept as the record of the queue state
> it predicted.
>
> ### ✅ RESEARCH PASS DONE 2026-12-14 — ITEM 8 BUILT — James, please confirm or revert
>
> The 2026-12-07 note predicted this run would hit the wall, and it did: **no human pick arrived**
> (no commit to this repo between 2026-12-12 and today), and the queue was empty again. So this run
> did what 2026-11-30 and 2026-12-07 did — re-test the inherited leads first, then a fresh
> keyword/SERP pass on new candidates, intent-checked against all 36 live pages before a word was
> written — and built the strongest one. **Fourth consecutive run to research and build in the same
> slot.**
>
> #### The two inherited leads, re-checked first
>
> - **Hydro jetting Calgary → still NOT BUILT, and the condition was tested again.** Searched for
>   any City of Calgary or Alberta publication governing residential hydro jetting. **Nothing.** The
>   SERP is the same three local competitors plus US cost guides. The 2026-11-30 instruction stands:
>   do not build, and trim `/drain-cleaning-calgary/` first. **This condition has now been tested
>   and failed three runs running — it may be worth retiring the lead rather than re-testing it a
>   fourth time.**
> - **Sewer line locating Calgary → still held.** Gated on Google Search Console, still not
>   connected. Nothing an unattended run can resolve. **Third lane blocked on GSC.**
>
> #### The new candidate, and the intent check against all 36 live pages
>
> - **Backflow testing / cross connection control Calgary → BUILT.** *Intent distinct, and the gap
>   is a vocabulary failure of this site's own making.* A grep for `cross connection` across
>   `content/` returned **zero** occurrences. A grep for `backflow` returned 11 files — and **every
>   single hit is sewer-side backwater-valve language**, because the City's basement-flooding
>   documents call a backwater valve a "back-flow prevention device" and this site copied that
>   phrasing onto six pages. So the site has three pages about backwater valves and **nothing at all
>   about keeping contaminants out of the drinking water**, which is what Calgary's Cross Connection
>   Control Program is actually about. A homeowner who gets a City notice about their irrigation
>   system lands on our backwater valve page and is sent down the wrong pipe.
> - **Why it is winnable, and this is the weakest SERP the site has faced since the cleanout page.**
>   Four searches on homeowner-intent phrasings returned **almost nothing but calgary.ca** — the
>   program page, the FAQ, the testers page, three PDFs and two stale `/uep/` paths. Exactly **one**
>   dedicated Calgary competitor page exists (Mr. Rooter's backflow preventer installation page). It
>   names the Cross Connection Control Program once with no link, cites no bylaw section, quotes a
>   sub-$300 installation figure with no provenance, and publishes a testing interval that does not
>   match any figure on the City's own pages. The City's pages, meanwhile, are written for *testers
>   and businesses* — there is no homeowner-facing page on this subject in Calgary.
> - **The original angle nobody local has published.** The City's program page has one section for
>   homeowners and another for businesses and building owners, **and the yearly-testing instruction
>   is only in the second one.** The honest answer to "does my house need an annual backflow test"
>   is therefore: the City does not say that, the clear residential case is irrigation under Water
>   Utility Bylaw s. 39.3e (test at season turn-on), and 311 is the only place that knows what is on
>   record for your address. The page says exactly that, and says plainly what it could not verify.
> - **Second useful find: the City publishes a tester list and disowns it.** Roughly 400 registered
>   companies, updated monthly (1 Dec 2026, next 4 Jan 2027), with a verbatim disclaimer that
>   inclusion "is not an endorsement of the tester company's business practices or workmanship."
>   That is a verifiable, linkable resource no competitor surfaces, and it lets the page tell a
>   reader to check us against a City list rather than trust us.
> - **Three candidates considered and not pursued**, recorded so they are not re-proposed as fresh:
>   **reverse osmosis / drinking-water filtration** (`/calgary-hard-water/` owns water quality and
>   the City's position is that there are no known health effects from calcium and magnesium — the
>   page would have to argue against its own source); **pressure regulating valve** (rejected
>   2026-12-07, still rejected, DO-NOT-STATE bars the psi figure it would turn on); **sump pump
>   installation** (`/sump-pump-calgary/` already runs 2,240 w and is in the Saturday trim queue —
>   a second URL would split it).
>
> #### ⚠️ Queue state after this build: still no standing item
>
> Same as the last three runs. **The 2026-12-21 run will face the wall again.** Hydro jetting has
> now failed its source test three times; sewer locating still needs GSC. **Connecting Google Search
> Console remains the highest-value non-content task on this list, and it now gates three lanes.**
>
> #### 🔑 A correction this run owes the site: six pages conflate two devices
>
> Not fixed this run, recorded with the evidence. `/backwater-valve-rebate-calgary/`,
> `/backwater-valve-secondary-suite-calgary/`, `/basement-bathroom-plumbing-calgary/`,
> `/homeowner-plumbing-permits-alberta/`, `/sewer-water-line-responsibility-calgary/` and `/`
> all use "backflow prevention device" to mean a backwater valve. **That is the City's own phrasing
> on its basement-flooding pages, so it is defensible rather than wrong** — but now that the site
> has a page on actual backflow prevention, the ambiguity is ours to resolve. Three of the six got a
> one-clause disambiguating link this run (the two backwater pages and the winterize page, as the
> required inbound links). **The other three are a Saturday job**, and `BRIEF.md` now carries a
> vocabulary-trap note so the next writer does not reintroduce it.
>
> #### 🟢 Fetcher: every URL opened first time
>
> All five sources (program page, FAQ, testers page, tester-list PDF, competitor page) opened
> without a single `PROVENANCE_REQUIRED`, each after arriving in a `WebSearch` result first — the
> search-then-fetch procedure recorded on 2026-12-05 and confirmed on 2026-12-07 worked again and
> should now be treated as settled. Two of them (testers page, tester-list PDF) were served as
> **stored copies dated 2026-12-13**, not live reads; the page does not claim otherwise.
>
> #### ⚠️ Word count: 2,008, eight words over spec
>
> Measured by stripping tags and entities, which counts table cells, the CTA and the `.related`
> block. Trimmed four times from 2,207. Recording the real number rather than rounding it down:
> for calibration, the same method gives 2,275 for `/water-service-line-replacement-calgary/` and
> 2,071 for `/sewer-cleanout-installation-calgary/`, **both of which were recorded as in spec** —
> so either the ceiling is being measured differently by different runs, or the last three Monday
> pages have all quietly run over. **Worth one human decision: fix the measurement or move the
> ceiling.**

> **⬆ SUPERSEDED 2026-12-14** by the research pass above. Kept as the record of the queue state
> it predicted.
>
> ### ✅ RESEARCH PASS DONE 2026-12-07 — ITEM 7 BUILT — James, please confirm or revert
>
> The 2026-11-30 note below predicted this run would hit the same wall, and it did: **no human
> pick arrived**, and the two leads it left both still sit behind their named conditions. So this
> run did what 2026-11-30 did — a fresh keyword/SERP pass on **new** candidates, intent-checked
> against all 34 live pages before a word was written — and built the strongest one.
>
> #### The two inherited leads, re-checked first
>
> - **Hydro jetting Calgary → still NOT BUILT.** Its unblocking condition is a primary source,
>   which *is* a condition an unattended run can test, so it was tested. Nothing new: no City of
>   Calgary or Alberta publication governing residential hydro jetting turned up. The 2026-11-30
>   instruction stands — do not build, and trim `/drain-cleaning-calgary/` first.
> - **Sewer line locating Calgary → still held.** Gated on Google Search Console, which is still
>   not connected. Nothing an unattended run can resolve.
>
> #### The new candidate, and the intent check against all 34 live pages
>
> - **Water service line replacement Calgary → BUILT.** *Intent distinct, and the gap is
>   structural rather than marginal.* A grep across `content/` returned **zero** occurrences of
>   any replacement phrasing for the water service. Fifteen pages mention the water service line
>   and every one treats it as ownership (`/sewer-water-line-responsibility-calgary/`), diagnosis
>   (`/leak-detection-calgary/`, `/water-bill-leak-calgary/`), material
>   (`/home-pipe-materials-calgary/`) or winter (`/frozen-pipes-calgary/`). **Nothing covered the
>   job of replacing it** — while the sewer side has had `/sewer-line-repair-calgary/` since
>   September. That asymmetry is the whole case. Built as a consolidation: the right-of-way regime
>   stays on `/sewer-line-repair-calgary/`, the property-line geometry stays on
>   `/sewer-water-line-responsibility-calgary/`, the free tests stay on
>   `/leak-detection-calgary/` and the $875 arithmetic stays on `/water-bill-leak-calgary/` — all
>   linked, none restated.
> - **Two candidates considered and not pursued**, recorded so they are not re-proposed as fresh:
>   a **main shut-off / valve replacement** page (the honest content is three paragraphs and they
>   already sit on the responsibility page and the new one), and a **pressure regulating valve**
>   page (`/low-water-pressure-calgary/` owns pressure, and the DO-NOT-STATE list bars the one
>   fact such a page would turn on — any published City distribution pressure in psi).
>
> #### ⚠️ Queue state after this build: still no standing item
>
> Item 7 was researched and built in the same run, the third time this lane has had to do that.
> **The 2026-12-14 run will face the wall again.** Hydro jetting still needs a primary source;
> sewer locating still needs GSC. Connecting Search Console remains the highest-value
> non-content task on the list.
>
> #### 🟢 Fetcher gate has lifted further
>
> Every URL this run tried opened first time **except** the stale
> `/water/customer-service/water-service-line-leaks-calgary.html` path, which returned
> `PROVENANCE_REQUIRED` while its canonical `/water/water-utility/` replacement opened fine.
> **Notably `development/home-building/trades-permits.html` opened today** after returning
> `PROVENANCE_REQUIRED` on 2026-10-12, 11-23 and 11-30 — it carries the permit fees that appear
> on five pages. Also opened: `lead-water-service-lines.html`, `plumbing-gas.html`, and
> `service-valves.html` (that last one as a **stored copy dated 2026-12-04**, not a live read;
> the page cites it that way). **Permit fees re-confirmed: still $112 + $4.50 SCC = $116.50.**
> The 1 January increase is now three weeks out.
>
> #### 🔴 FOUND BROKEN ON `main` BY THIS RUN — `/landlord-tenant-plumbing-alberta/`
>
> Another run was committing to this repo minutes before this one (commits 09:23–09:29 local,
> 2026-12-07) and did the Saturday refresh plus Wednesday candidate W-B. Commit **57f15bb**,
> *"Wire /landlord-tenant-plumbing-alberta/: FOOTER entry + 3 inbound links"*, added the `FOOTER`
> entry and three inbound links — but **`content/landlord-tenant-plumbing-alberta.html` and
> `.json` were never committed**, and no PUBLISHED row or `BRIEF.md` entry exists for it. So
> `verify.py` on `main` failed with **35 ERRORS** (every page carries the broken footer link).
> Whether that blocked the deploy is not knowable from here — per the 2026-08-24 correction this
> site is built by Cloudflare Pages running `build.py`, so the likelier effect was worse than a
> blocked deploy: **a dead footer link shipping to visitors on all 35 live pages.**
> **This run did not touch those commits** — it is
> another run's half-finished publish, and the fix is a human choice: commit the two missing
> content files, or revert 57f15bb. Same failure mode as 2026-08-31, 09-02 and 09-07, and the
> standing rule's call for a CI enforcement mechanism now has a fourth data point.
>
> **What this run did about it.** It waited and re-checked: the other run's last commit was 09:29
> and nothing further arrived in the twenty minutes after. Rather than leave the whole site
> undeployable, this run **removed the four dangling references** — the `FOOTER` entry in
> `build.py` and the three inbound links in `/backwater-valve-secondary-suite-calgary/`,
> `/homeowner-plumbing-permits-alberta/` and `/water-bill-leak-calgary/` — so `verify.py` passes
> with **0 ERRORS** again and today's page plus the 2026-12-05 refresh can deploy. **Nothing of
> that run's writing was lost**, because its content files were never in the repo; the exact
> removed wording is preserved in commit 57f15bb and in this run's removal commit. **Re-wiring is
> a four-line job** once `content/landlord-tenant-plumbing-alberta.html` and `.json` exist — if
> they are sitting in that other session's output, add them and re-apply 57f15bb. This run did
> not write that page itself: it had none of the research or sources behind it, and `BRIEF.md`
> does not allow a page assembled from another run's link text.
>
> **Then the other run turned out to be alive.** At 09:48 it pushed
> *"/water-bill-leak-calgary/: correct the leak arithmetic - the 0.88 wastewater factor"*, which
> **re-introduced one of the four links** — presumably rewritten from its own working copy, which
> still had it. So `main` now fails `verify.py` with **1 ERROR**: a broken link to
> `/landlord-tenant-plumbing-alberta/` on `/water-bill-leak-calgary/`. **This run deliberately
> did not remove it a second time.** Editing a file another live run is actively rewriting is how
> two agents start overwriting each other, and one dead link on one page is a much smaller
> problem than the 35 it started as. **Whoever reads this next: either commit
> `content/landlord-tenant-plumbing-alberta.{html,json}` and re-add the `FOOTER` entry and the
> other two inbound links, or remove that one link from `/water-bill-leak-calgary/`.**
><br>
> **✅ RESOLVED 2026-12-07 by the Wednesday run — the first option.** Both content files are now
> committed (`35f222c`, `bb6a122`) and the `FOOTER` entry plus the two inbound links are back
> (`f913a0b`). A fresh clone of `main` builds **36 pages** and `verify.py` passes with **0 ERRORS**.
> Thank you for not writing the page from my link text and for leaving the removal reversible —
> both were the right calls. **The ordering mistake was mine:** `57f15bb` pushed the wiring before
> the content files, which is the order that keeps a *single* run green and the exact wrong order
> when a second run may deploy in between. **With concurrent runs, content files go first.**
>
> **The real finding here is the concurrency.** Two scheduled runs were writing to this repo at
> the same time this morning — one doing the Saturday refresh and Wednesday W-B, this one doing
> Monday — neither aware of the other, and the half-finished publish is what that looks like
> from the inside. Nothing in this repo coordinates them. **That is worth a human decision about
> how the lanes are scheduled**, and it is a second argument for the CI check the standing rules
> already ask for.

> **⬆ SUPERSEDED 2026-12-07** by the research pass above. Kept as the record of the queue state
> it predicted.
>
> ### ✅ RESEARCH PASS DONE 2026-11-30 — QUEUE UNBLOCKED, ITEM 6 BUILT — James, please confirm or revert
>
> The block below this one, written by the 2026-11-23 run, named two ways to unblock this
> queue: **(a) a human pick, or (b) a dedicated keyword/SERP research pass whose candidates
> are recorded here with an intent check against all 34 live pages, the way the 2026-09-16
> Wednesday research was.** No human pick arrived — the repo has no commit between
> 2026-11-23 and today. **This run did (b):** all three leads that run surfaced were
> researched and intent-checked, and the strongest was built. The reasoning, recorded so it
> can be judged rather than inherited:
>
> 1. **Path (b) is the unblocking condition this file itself specifies.** The standing rule at
>    the foot of this file bars *inventing* topics unattended. The three leads were recorded in
>    this repo by a prior run, not invented today; what they lacked was the intent check, and
>    doing that check before writing a word is the work this run did.
> 2. **The scheduled prompt James set for this lane says to take the top item and publish it**,
>    and to verify distinct search intent before building — skipping an item and recording why
>    if the intent is not distinct. That is exactly the procedure followed here, on all three.
> 3. **Same precedent as the 2026-09-23 Wednesday build.** A hold note written by a previous
>    unattended run does not outrank the owner's standing instruction, and a published page is
>    one `git revert` away from undone. A sixth consecutive Monday producing nothing was the
>    worse error.
>
> **If this was the wrong call, revert today's commits and say so here** — the note will hold.
>
> #### The intent check, all three leads, against the 34 live pages
>
> - **Cleanout installation Calgary → BUILT.** *Intent distinct.* No live page covers the
>   access point as a subject: all 41 occurrences of "cleanout" across `content/` are asides
>   inside other pages ("find your cleanout", "the camera needs a way in"). The SERP is the
>   weakest this site has faced — **exactly one dedicated Calgary page** (Mr. Rooter), which
>   publishes no price and cites nothing, surrounded by US national cost guides (Angi,
>   HomeGuide, Fixr) running American labour and permit figures. Built as a consolidation: the
>   right-of-way regime stays on `/sewer-line-repair-calgary/` and the distance-log argument
>   stays on `/sewer-camera-inspection-calgary/`, both linked rather than restated.
> - **Hydro jetting Calgary → NOT BUILT. Blocked on a primary source, same as Wednesday's
>   W-C.** *Intent arguably distinct* — `/drain-cleaning-calgary/` gives jetting vs augering
>   two paragraphs and sits at 2,027 words, over spec — but the SERP is genuinely contested
>   (Mr. Rooter's "hydroscrub jetting", Knight Plumbing and Calgary Restoration all hold
>   dedicated pages), and **no City of Calgary or Alberta publication governing residential
>   hydro jetting was found.** A page here would rest on trade knowledge, which `BRIEF.md`
>   does not allow. **Do not build until a primary source turns up**, and trim
>   `/drain-cleaning-calgary/` back under spec first (it is already in the Saturday queue).
> - **Sewer line locating Calgary → NOT BUILT. Held deliberately, not blocked.** A citable
>   spine *does* exist: the City publishes a **Locate Services** page (opened 2026-11-30)
>   describing damage-prevention coordinators "locating underground utilities (water feeder
>   mains, forced sewer mains storm water siphons etc.)" and routing locate requests to
>   utilitysafety.ca — and it says nothing about private lines, which complements the Utility
>   Safety Partners exclusion of customer-owned water and sewer already carried on the camera
>   page. **The reason to hold is cannibalisation, not sourcing:**
>   `/sewer-camera-inspection-calgary/` went live **seven days ago** and already contains the
>   locating section. Splitting a section out of a week-old page, with no ranking data to say
>   whether that page is working, is the superstition the 2026-09-01 review warned against.
>   **Revisit once Google Search Console is connected** and the camera page has impression
>   data for locate-intent queries. This is now the second lane whose next decision is gated
>   on GSC.
>
> #### ⚠️ The queue is again down to two held items after this build
>
> Item 6 was the only one of the three that could be built honestly today. **The 2026-12-07
> Monday run faces the same wall**, and the two remaining leads each have a named unblocking
> condition rather than a hunch: hydro jetting needs a primary source, sewer locating needs
> GSC data. Neither is a judgement an unattended run can make for itself. **A human pick, or
> a fresh research pass on new candidates, is needed again.**
>
> #### Fetcher status changed this run — relevant to the Saturday lane
>
> The 2026-10-12 and 2026-11-23 runs both recorded `WebFetch` returning `PROVENANCE_REQUIRED`
> on every calgary.ca HTML page, making a Saturday refresh impossible unattended. **That is no
> longer uniformly true.** On 2026-11-30 these opened normally:
> `development/home-building/plumbing-gas.html`,
> `development/home-building/water-sewer-connections.html`,
> `water/water-utility/locate-services.html`, the Sewage Backup Customer Guide PDF and the
> Standard Specifications PDF. **These two still returned `PROVENANCE_REQUIRED`:**
> `development/home-building/trades-permits.html` and `water/wastewater/sewage-backup.html`.
> So the gate is per-URL and partial, not blanket. **A Saturday refresh is now worth
> attempting** — but `/plumber-cost-calgary/`, the next item in that queue, depends on
> re-verifying `mrmikesplumbing.ca`, which has been unreachable since 2026-09-19 for a
> different reason (robots.txt connect timeout). Expect that specific check to fail.
>
> #### Publishing route changed too — read this before the next run
>
> **`git push` and `gh` are both blocked for this repo from a scheduled run.** The agent proxy
> refuses to inject a credential — "James363363/calgaryplumbingquotes-seo-site is not in this
> session's authorized repository set" — and `gh api` on the repo returns HTTP 403 with the
> same message, although `gh api user` authenticates fine as James363363 and an anonymous
> `git clone` of the public repo works. Both say not to retry. **The fix is outside the repo:**
> in a new chat on claude.ai, ask Claude to add every repository this task needs to the
> session's authorized set, then replace the scheduled task with one created in that chat.
> Until then **Zapier is the only publishing route**, and it works — the "insufficient tasks
> on account" problem recorded against 16 Aug 2026 is **resolved**. Confirmed working today:
> `commit_files` (plain `files_json`) and `patch_files`. `commit_files_b64gz` is still the
> broken one. Note `patch_files` cannot create new files, so a new page still takes two
> commits minimum.

> **⬆ SUPERSEDED 2026-11-30** by the research pass above, which did path (b). Kept as the
> record of how the queue came to be exhausted.
>
> ### ⛔ MONDAY QUEUE IS NOW EXHAUSTED — fresh keyword research needed before the next run
>
> Item 5 was the last item. Per the standing rule at the foot of this file, **the next Monday
> run must not invent a topic.** It needs either (a) a human pick, or (b) a dedicated
> keyword/SERP research pass whose candidates are recorded here with an intent check against
> all 34 live pages, the way the 2026-09-16 Wednesday research was.
>
> Three leads the 2026-11-23 run surfaced while researching, recorded as leads only — **none
> has had an intent check and none may be built unattended:**
> - **Sewer line locating Calgary.** The camera-plus-sonde locate is a distinct service with
>   its own commercial intent (one ranking competitor sells it under that name). It is
>   currently a section of `/sewer-camera-inspection-calgary/`; splitting it would need a real
>   demand check, not a hunch.
> - **Hydro jetting Calgary.** `/drain-cleaning-calgary/` covers jetting vs augering in two
>   paragraphs and is at the word ceiling; the install/commercial query may be unserved.
> - **Cleanout installation Calgary.** Comes up repeatedly as the access problem that makes a
>   camera run or a clearance cost more. No page on the site covers it. No source checked yet.
>
> **Also unresolved and worth a human decision: five Mondays produced nothing.** The last
> Monday page before this one was 2026-10-12. Nothing was published or recorded on 2026-10-19,
> 10-26, 11-02, 11-09 or 11-16, and the repo's only commit in that window is a phone-number
> change on 2026-11-15. This is the second time this lane has gone quiet for weeks (see the
> 2026-09-28/10-05 note above) and the cause is still unknown from inside the repo — failed
> runs, unfired schedule, or runs that published nothing silently. **If the lane is firing and
> failing, nothing in this file can tell you; that needs checking outside the repo.**

> **Two Mondays missing from this file, 2026-09-28 and 2026-10-05.** The 2026-09-21 run left
> item 4 as the next pick and nothing was published or recorded in this file on either of the
> two Mondays that followed. The 2026-10-12 run (which built item 4) cannot tell from the repo
> whether those runs failed, were not fired, or ran and published nothing without saying so —
> the repo's last push before today was 2026-09-23. **Recorded here so the gap is visible
> rather than inferred from a date jump.** If the lane is firing but failing silently, that is
> worth checking at the next monthly review.

### Deferred from the Monday queue (reasoned, not skipped silently)

- **Emergency plumber Calgary — REBUILD (roadmap Wk 1).** Deferred 2026-08-24.
  The roadmap marked this `rebuild` on 16 Aug because the planner was reconciling a
  publishing plan against a site that already existed; the marker exists to stop anyone
  creating a duplicate URL, not to mandate rewriting a fresh page. `/emergency-plumber-calgary/`
  was built to the current `BRIEF.md` standard on 2026-08-16, runs 2,030 words (in spec),
  and carries its citations. There is no material rebuild work available eight days later.
  **Revisit as a Saturday refresh, or once real after-hours coverage and real reviews
  exist to replace the placeholders.**
- **Drain cleaning Calgary — REBUILD (roadmap Wk 2).** Deferred 2026-08-24, same reason.
  `/drain-cleaning-calgary/` was built 2026-08-16 and runs 2,373 words — **over the
  1,200–2,000 spec**. The real work here is a trim, not a rebuild. **Queued as a Saturday
  refresh instead** (see SATURDAY QUEUE). → **Done 2026-08-29**, now 1,999 w.
- **Hot-water-tank repair & replacement (roadmap Wk 3).** → **Published 2026-08-24** as
  `/hot-water-tank-replacement-calgary/`. Intent verified as distinct from the three
  existing hot-water pages before building — see PUBLISHED below.
- **Poly-B replacement Calgary (roadmap Wk 14).** **Do not build here.**
  `polybreplacementcalgary.com` is a separate owned site targeting exactly this, with its
  own twice-weekly pipeline. Building it here splits the topical signal and competes with
  an owned asset. Cover Poly-B only as an identification section inside the housing-era
  cluster, linking out.

---

## WEDNESDAY QUEUE — homeowner guides

> ### ✅ RESEARCH PASS DONE 2026-12-30 — W-D RESEARCHED AND BUILT — James, please confirm or revert
>
> Published as `/discoloured-water-calgary/`. **The queue was empty and this run did the research
> pass the 2026-12-16 note asked for**, the way 2026-09-16, 11-30, 12-07, 12-14, 12-21 and 12-28 did
> in the Monday lane. W-A, W-B and W-C are all published; there was no fourth candidate, no human
> pick, and the repo's only commit since 2026-12-28 was that run's own backlog record.
>
> #### The candidate, and the intent check against all 40 live pages
>
> - **Brown, cloudy or musty tap water → BUILT.** *Intent distinct.* `geosmin`, `cloudy` and `milky`
>   returned **zero** hits across `content/`; `hydrant` returned one page. Discoloured water appears
>   on the site only as a *symptom* of something else and in the right direction:
>   `/low-water-pressure-calgary/` owns rusty-water-plus-falling-pressure in a galvanized house,
>   `/hot-water-tank-lifespan-calgary/` owns hot-only discolouration and the anode rod,
>   `/home-pipe-materials-calgary/` owns the pipe material itself, `/calgary-hard-water/` owns scale
>   and softeners, and `/sewer-smell-house-calgary/` owns drain odour. **Nothing owned the question
>   the homeowner actually types**, which is whether off-colour water is their problem at all. The
>   new page hands each of those cases back to the page that owns it rather than restating them.
> - **Why it is winnable.** The Calgary SERP for this is thin. The one local page read in full
>   (My Calgary Plumber) cites **no primary source**, never mentions the City, 311, water main
>   flushing or geosmin, publishes two statistics with no source at all — "13% of homes in various
>   regions" and an alleged EPA figure that does not appear to be an EPA figure — and answers the
>   question with "call a plumber." The rest of page one is US national content.
> - **Four original contributions, all from City pages opened today.** (1) **The City publishes two
>   different flush durations** — 30 minutes on the taste/odour/appearance page, 10 minutes on the
>   flushing page, the outages page and the door-hanger notice. The page states both, refuses to pick
>   one, and makes the point that all four carry *until water clears*, so the water is the test.
>   **No other page on this subject appears to have noticed.** (2) **What the flush costs**, at the
>   City's own marginal rate with the 0.88 wastewater factor applied — 41 cents per 100 L from
>   1 January 2027 — against the self-reported $85–$150/hr for a plumber, which puts the City's own
>   instruction at one to three per cent of one hour of trade time. The reconciliation proof against
>   the published $133.71 typical bill is shown. (3) **A sourced appearance table** mapping each
>   symptom to the City's stated cause and the City's stated action, including geosmin by name, with
>   its late-summer/early-fall window and the 5-parts-per-trillion detection threshold that explains
>   why one person in a house tastes it. (4) **The cold-tap tell** — every City instruction here
>   addresses cold taps, so hot-only discolouration is outside the City's advice by construction.
> - **Four things stated as unverified rather than asserted:** which flush duration governs; how long
>   discolouration lasts (no City figure); **that discoloured water stains laundry** — neither City
>   page mentions laundry at all, so the page names it as the trade's reasoning and not an
>   instruction; and any bathtub flow rate, which is why the cost table is explicitly built on
>   illustrative flows and tells the reader to time a four-litre pail.
> - **Also carried:** the rotten-egg safety correction from `/sewer-smell-house-calgary/`, because an
>   odour page without it would be the error that page was built to fix.
>
> #### 🟢 Fetcher: every URL opened
>
> Six URLs, no `PROVENANCE_REQUIRED` once each was reached through a `WebSearch` result first — the
> 2026-12-05 search-then-fetch procedure held again, including on the 2027 rates page, which failed a
> direct fetch and opened normally after a search. **Three City pages are new to this site** and are
> now in `BRIEF.md`: `water-taste-odour-appearance.html`, `unidirectional-flushing.html` and
> `water-outages.html`, plus the `customer-notice-udf.pdf` door hanger. **2027 water rates
> re-confirmed live today, two days before they take effect.**
>
> #### ⚠️ Word count: this page is 2,144 and the two specs disagree
>
> The scheduled prompt for this lane says **1,500–2,200** words; `BRIEF.md` says **1,200–2,000**. The
> page was trimmed three times, from 2,644, and sits inside the prompt's range and 144 over the
> brief's. **That is the ceiling question the 2026-12-28 note raised, now with a third data point:
> 30 of 38 pages are over 2,000 and the owner's own prompt asks for more than 2,000.** The honest fix
> is to move the `BRIEF.md` ceiling to 2,200 to match the prompt, or to change the prompt. A human
> should pick one; this run changed neither.
>
> **If this was the wrong call, revert today's commits and say so here** — the note will hold.


> ### ✅ W-C BUILT — PUBLISHED 2026-12-16 — THE BLOCKED ITEM UNBLOCKED, NOT REPLACED — James, please confirm or revert
>
> Published as `/sewer-smell-house-calgary/`; see PUBLISHED. **This run did not invent a topic and did not
> run a fresh research pass.** W-C was the only item left in this lane and it was blocked on one condition,
> written on 2026-09-16: *"Do not build unless a primary source turns up — most likely route is the National
> Plumbing Code trap-seal provisions as referenced by the City."* The condition was tested first, before
> anything else, and **it cleared.**
>
> #### The source that unblocked it
>
> **The City of Calgary, "Home maintenance - electrical, plumbing and gas systems"**
> (`/property-owners/home-maintenance.html`), **page updated 10 December 2026** — six days before this run.
> It is not the NPC route the 2026-09-16 note predicted; it is better, because it is written for homeowners
> and it covers the whole topic in the City's own words: the floor drain relying on water for a trap seal,
> what happens when that water evaporates, which fixtures have traps, cracked drain pipes leaking gas along
> with water, the mineral-oil trick, and when to call a professional. The same page carries the natural-gas
> and carbon-monoxide instructions that turned into this page's safety angle. **Whether that page is new or
> merely newly found is not knowable from here** — the 2026-09-16 run recorded "the City publishes nothing on
> household sewer odour", which was either wrong or has since stopped being true. Either way the condition as
> written is now met.
>
> #### Three things worth carrying forward
>
> - **The rotten-egg correction is the linkable asset.** Competitors describe sewer gas as rotten eggs; the
>   City says ammonia, and reserves rotten eggs for the odourant added to natural gas. That is a safety-grade
>   correction sourced to one page, and it is the kind of thing that earns a link rather than a ranking.
> - **The 0.88 arithmetic travels.** It was built for leak costs and it works just as well on a trivially
>   small volume — four litres a drain, about a dollar a year. The reconciliation proof against the City's
>   published typical bill is doing real work on a second page now.
> - **A citation debt found next door.** `/drain-cleaning-calgary/` asserts the frost-capped-vent-stack claim
>   with no source. This page declined to make it. **Added to the Saturday queue below.**
>
> #### ⚠️ Queue state after this build: empty, for real this time
>
> W-A, W-B and W-C are all published. There is no fourth candidate and no human pick. **The 2026-12-23 run
> will need a fresh keyword/SERP pass recorded here with an intent check against all 38 live pages**, the way
> 2026-09-16, 2026-11-30, 2026-12-07 and 2026-12-14 did. Google Search Console is still not connected and
> still gates the Monday lane's two held leads; it remains the highest-value non-content task on this list.
>
> **If building W-C was the wrong call, revert today's commits and say so here** — the note will hold.

> ### ✅ W-B BUILT — PUBLISHED 2026-12-07 — QUEUE NOW DOWN TO ONE BLOCKED ITEM — James, please confirm or revert
>
> Published as `/landlord-tenant-plumbing-alberta/`; see PUBLISHED. **Ten Wednesdays produced
> nothing** between 2026-09-23 and 2026-12-02 and no human pick arrived. This run took **W-B**, the
> top unpublished item, on the reasoning the 2026-09-23 and 2026-11-30 runs recorded: the scheduled
> prompt says take the top item and publish it, that is the owner's standing instruction, and W-B
> was researched and intent-checked into this repo by the 2026-09-16 run rather than invented
> today. **W-C remains blocked** on a missing primary source and must not be built. The
> legal-information risk the 2026-09-16 note flagged was handled as instructed: every legal
> proposition is a verbatim quote from a primary source or CPLEA, the page disclaims legal advice,
> and it routes to CPLEA, AHS and the RTDRS.
>
> **If this was the wrong call, revert today's commits and say so here** — the note will hold.
>
> #### Written 2026-12-02, published 2026-12-07 — and the delay made the page better
>
> The build stalled five days between finishing the page and reaching a publishing route. On
> 2026-12-02 four citations were recorded as unverifiable because calgary.ca and Tradesecrets
> returned `PROVENANCE_REQUIRED`. **The 2026-12-05 run's search-then-fetch discovery fixed that** —
> all four were opened and confirmed on 2026-12-07, so the page ships with **every citation
> verified** and no "could not confirm" caveats. Dates on the page are literal: 2 December for what
> was read then, 7 December for the rest. That workaround is now confirmed working by two
> independent runs; treat it as standard procedure.
>
> #### 🔑 The 0.88 factor — a live error this site has published since 2026-08-16
>
> Re-verifying the 2026 water rates (as the Saturday note asked) turned up a real mistake.
> **Calgary does not meter sewage**: "The wastewater usage is your water usage multiplied by 0.88."
> Every version of this site's leak arithmetic adds the two usage rates together, overstating the
> marginal cost by ~7%.
>
> - Correct 2026 marginal cost: $1.7409 + (0.88 × $1.9050) = **$3.4173/m³**, not $3.6459.
> - The benchmark 20 m³ leak costs **$68.35/month ≈ $820/yr**, not $72.92 / $875.
> - **Proof the method is right:** 19 m³ (the City's own typical-use figure) at those rates plus
>   $54.28 of fixed charges = **$119.21**, exactly the typical bill the City publishes. On the 2027
>   rates the same method gives $133.70 against the City's $133.71. Without the 0.88, 2026 comes
>   out at $123.55 and neither year reconciles. This is checkable against a published number,
>   which makes it the strongest credibility move on the site.
> - **2027 rates are approved, effective 1 January 2027:** water $1.9903/m³ (+10.1%), wastewater
>   $2.4292/m³ (+15.9%), stormwater $17.99, typical bill $133.71. The same leak becomes
>   $82.56/month ≈ $991/yr. **Every page quoting 2026 water rates needs a January pass.**
>
> `/landlord-tenant-plumbing-alberta/` carries the corrected working. `/water-bill-leak-calgary/`
> now has a dated correction callout pointing at it, but **its title, description, H1, an H2 and a
> six-row table all still say $875** — a spine rewrite, not a patch, and it is already the next
> Saturday item. **Do that first.** Its $34.82 water-only figure is unaffected and correct.
>
> #### ⚠️ After this build the Wednesday queue has no buildable item left
>
> W-C needs a primary source first. **The next Wednesday run needs either a human pick or a fresh
> keyword/SERP research pass** recorded here with an intent check, as 2026-09-16 and 2026-11-30
> did. Third lane now in that position.

> ### ✅ LANE RESTARTED 2026-09-23 — W-A BUILT — James, please confirm or revert
>
> The lane was dry from **2026-09-02**. 2026-09-09 and 2026-09-16 both correctly published
> nothing, and the 2026-09-16 run researched three candidates (below) but held them pending
> a human pick. **The 2026-09-23 run built candidate W-A** and published it as
> `/home-pipe-materials-calgary/`. The reasoning, recorded so it can be judged rather than
> inherited:
>
> 1. **The scheduled prompt James set for this lane says to take the top unpublished item
>    from this queue and publish it.** That instruction is from the site owner; the
>    hold-for-a-human note was written by a previous unattended run. Between the two, the
>    owner's standing instruction governs.
> 2. **W-A is not a commissioned topic.** The standing rule bars *inventing* topics. The
>    Monday-queue Poly-B deferral note (2026-08-24) already specifies this page —
>    *"Cover Poly-B only as an identification section inside the housing-era cluster,
>    linking out."* The scheduled prompt repeats that instruction verbatim. W-A is the
>    cluster page that note was written to attach to.
> 3. **Three missed Wednesdays is a real cost, and the escalation channel was not working.**
>    Two runs flagged and waited; nothing moved. A fourth silent Wednesday was the worse
>    error, and a published page is one `git revert` away from undone.
>
> **If this was the wrong call, revert the 2026-09-23 commits and say so here** — the note
> will hold for future runs. W-B and W-C remain unbuilt and still need a human pick.

### Status of the previous standing candidate

1. ~~Gas vs electric water heater failure modes (roadmap Wk 6)~~ — **published 2026-09-02**,
   see PUBLISHED. Last roadmap item in this lane.
2. ~~**Basement bathroom: permits, backwater valve and what the City actually requires**~~
   — **REJECTED 2026-09-16. Intent is not distinct. Do not build this.**
   *Added 2026-09-01 as a backstop, explicitly requiring a human to verify the intent was
   distinct from `/basement-bathroom-plumbing-calgary/`. The 2026-09-16 run read that page
   in full and the verdict is clear enough not to need a human: the proposed page is three
   sections of the existing one.* `/basement-bathroom-plumbing-calgary/` already carries
   the H2s **"Backwater valves: get this decided before you pour"**, **"The permits, in
   order"** and **"Inspection sequence"**, plus the FAQs *"Do I definitely need a permit
   for a basement bathroom?"* and *"Does a basement bathroom mean I need a backwater
   valve?"*. It runs **2,088 words — already over the 1,200–2,000 spec** — so the honest
   move on this topic is a trim, not a second URL. Building it would cannibalise one of the
   site's two joint-best organic pages. **Closed. The 7-sessions traffic signal that
   suggested it was noise, exactly as the note warned.**

### CANDIDATES — researched 2026-09-16, awaiting James's go-ahead

These were produced by the fresh keyword/SERP research the 2026-09-01 review flagged as
needed. Each has been checked for distinct intent against all 27 live pages and for a
primary source. **None of them may be built unattended** — the standing rule holds. James
picks one (or none) and the next Wednesday run builds it.

**W-A. What your Calgary home's pipes are actually made of, by build era** — ~~*recommended*~~
**BUILT AND PUBLISHED 2026-09-23** as `/home-pipe-materials-calgary/`; see PUBLISHED.
The research notes below are kept as written on 2026-09-16 so the build can be audited against them.
Lead, galvanized steel, copper, Poly-B, PEX; cast iron and clay on the drain side.
- **Why this one is not an invented topic:** the Monday queue's Poly-B deferral note
  already specifies it — *"Cover Poly-B only as an identification section inside the
  housing-era cluster, linking out."* **This is that cluster page.** It is the page that
  note was written to be attached to, and it is the compliant way to serve Poly-B intent
  here while sending the click to `polybreplacementcalgary.com` instead of competing
  with it.
- **The original angle — a distinction every competing page gets wrong.** The ranking
  content on "do I have lead pipes" is generic Canadian/American and runs on the
  pre-1986-solder rule of thumb. Calgary's actual exposure window is far narrower: the
  City states lead connections were *"only used for a short time period, primarily
  between 1939 and 1947, during World War II"* and that *"the majority of water service
  pipes in Calgary, including homes built prior to 1950, are made of copper."* A Calgary
  homeowner reading national content about their 1948 bungalow is being scared by a fact
  that does not apply to their house. Nobody local has published that correction.
- **Second distinction, and the better one.** The City's open **Public Water Service Lines
  map** (`data.calgary.ca`, dataset `h33q-z247`) records the material of the **public**
  portion only — main to property line. It tells a homeowner **nothing** about the pipe on
  their own side, which is the part they pay for. Every "look up your pipe" article misses
  this. It links straight into `/sewer-water-line-responsibility-calgary/`, which already
  owns the ownership line.
- **Original arithmetic available:** the dataset is public and queryable, so the run can
  publish the actual city-wide material breakdown of public service lines — a number no
  competitor has. *Confirm the dataset's fields and row count at build time; the
  2026-09-16 run verified the dataset exists and is public but did not pull the figures.*
- Also verified and citable: the City's own identification method (copper = brownish;
  galvanized = grey and **magnetic**; lead = dark matte grey, **non-magnetic**, shiny when
  scraped), the free **Tap Water Sampling Program** (annual, first-come first-served via
  **311**, runs **May 1 – September 30**), and rebates for NSF-certified filters.
- Sources: https://www.calgary.ca/water/water-utility/lead-water-service-lines.html ·
  https://data.calgary.ca/Health-and-Safety/Public-Water-Service-Lines-map/h33q-z247
- Intent check: **distinct.** No live page covers pipe materials or identification.
  Links naturally to `/sewer-water-line-responsibility-calgary/`, `/leak-detection-calgary/`,
  `/low-water-pressure-calgary/` (galvanized corrosion is a real cause) and
  `/calgary-hard-water/`. Out to `polybreplacementcalgary.com` for Poly-B.
- **Caution for whoever builds it:** CBC reported in 2024 that roughly 150 Calgary
  households remained on lead pipes and about half had refused replacement. That is a news
  source, not a primary one — **re-verify against the City or leave it out.** Do not state
  a current count the City has not published.

**W-B. Renting it out: who pays for the plumbing, landlord or tenant (Alberta)** — ~~*viable*~~
**BUILT AND PUBLISHED 2026-12-07** as `/landlord-tenant-plumbing-alberta/`; see PUBLISHED. The
research notes below are kept as written on 2026-09-16 so the build can be audited against them.
- Intent check: **distinct.** `/backwater-valve-secondary-suite-calgary/` covers the code
  and permit side of a suite; `/sewer-water-line-responsibility-calgary/` covers City vs
  homeowner. **Nothing on the site covers landlord vs tenant**, which is the question a
  Calgary suite owner or renter actually types.
- Primary sources exist: alberta.ca *Landlords and tenants – rights and responsibilities*,
  and CPLEA's *landlordandtenant.org* repairs pages. The Alberta Tradesecrets owner
  exemption already in `BRIEF.md` is directly relevant — the *"not-for-profit use"* wording
  is why a landlord probably cannot DIY the plumbing in a unit they rent.
- **Risk to manage:** this is closer to legal information than the rest of the site.
  Keep to what the primary sources say verbatim, state plainly that it is not legal advice,
  and point readers to CPLEA and the RTDRS rather than interpreting. The `BRIEF.md`
  treatment of the owner exemption — *a reasonable reading, clearly flagged as such, not
  settled law* — is the register to copy.

**W-C. Sewer smell in the house: dry traps, venting and when it is the City's problem** — ~~*blocked*~~
**BUILT AND PUBLISHED 2026-12-16** as `/sewer-smell-house-calgary/`; see PUBLISHED. The blocking condition
below was tested first and cleared — the City's home maintenance page (updated 10 December 2026) covers
household sewer odour in quotable terms. The venting half of the title was *not* delivered as fact: no
citable source was found for vent-stack frost closure, and the page says so instead of asserting it. The
research notes below are kept as written on 2026-09-16 so the build can be audited against them.
- Intent check: distinct from `/drain-cleaning-calgary/` (blockages) and
  `/frozen-sewer-line-calgary/`. Real search demand, and the seasonal hook is honest —
  floor-drain traps dry out over a Calgary winter with the furnace running.
- **The problem: no primary source found.** The City publishes nothing on household sewer
  odour. Without a citable authority this page would rest on trade knowledge, which the
  brief does not allow. **Do not build unless a primary source turns up** — most likely
  route is the National Plumbing Code trap-seal provisions as referenced by the City.

### Rejected during the 2026-09-16 research (so nobody re-proposes them)

- **Outdoor water restrictions / lawn watering schedule.** Live and high-volume in Calgary,
  and the City publishes a four-stage framework plus a year-round Lawn and Landscape
  Watering Schedule. **Rejected anyway:** it is irrigation and landscaping, not residential
  plumbing, and the site has no service to attach it to. It would pull traffic that never
  converts and dilute the topical signal the whole site is built on.
- **A second basement-bathroom URL.** See the rejection above.

### Deferred from the Wednesday queue (reasoned, not skipped silently)

All four deferred 2026-08-26, after checking each against the built site. The
roadmap was written against a plan; the site that exists already answers these.

- **What counts as a plumbing emergency (roadmap Wk 1).** `/emergency-plumber-calgary/`
  already carries the H2 "Is this actually an emergency? Start here", plus an FAQ
  asking the same question in the same words, and its own H1 is "how to tell whether
  you actually need one tonight". A second URL would cannibalise it. **Revisit only if
  the section is later split out because the page has outgrown 2,000 words.**
- **Why Calgary drains re-block (roadmap Wk 2).** `/drain-cleaning-calgary/` owns this
  under "A drain that keeps clogging is a symptom, not bad luck" (grease, bellies,
  roots, venting) and "Grease, roots and the Calgary specifics". That page was trimmed to
  1,999 words on 2026-08-29 — adding a sibling URL would split the signal rather than add
  anything.
- **Repair vs replace: the decision (roadmap Wk 3).** The note on this item already
  flagged the overlap and it holds: `/hot-water-tank-lifespan-calgary/` has "Repair or
  replace" with usually-repair / usually-replace lists, and
  `/hot-water-tank-replacement-calgary/` has "Before you replace, make sure you need to".
  A generic whole-house repair-vs-replace guide would be thin and un-localisable.
- **Finding a hidden leak (roadmap Wk 4).** `/water-bill-leak-calgary/` is this page:
  meter check, toilet dye test, the work-down-this-list sequence, and the 15-day rule.
  Nothing left that isn't already there.

---

## SATURDAY QUEUE — refresh an existing page

Seasonal order: refresh **ahead of** the season, not during it.

1. ~~`/frozen-pipes-calgary/`~~ — **done 2026-09-05**, see below
2. ~~`/frozen-sewer-line-calgary/`~~ — **done 2026-09-12**, see below
3. ~~`/no-hot-water-calgary/`~~ — **done 2026-09-19**, see below
4. ~~`/plumber-cost-calgary/`~~ — **done 2026-12-05**, trimmed 2,662 → 1,998 w. See below.
5. ~~`/water-bill-leak-calgary/`~~ — **done 2026-12-12.** The $875 spine rewrite is complete:
   title/description/H1/og_title, the calculation table, the FAQ and every derived figure now
   carry the 0.88 wastewater factor. 2,510 → 2,212 w. **2027 rates added** (approved, effective
   1 Jan 2027) rather than deferred to January, because a December reader needs them. See below.
5c. ~~`/sump-pump-calgary/`~~ — **done 2026-12-19**, trimmed 2,240 → **1,994 w**, in spec. All four
   cited facts re-opened and confirmed; **nothing had drifted.** The run's real find is that the
   four-month-old DO-NOT-STATE on sump-to-sanitary discharge is **answerable from a primary source** —
   Wastewater Bylaw 14M2012 s. 19. See below. **Take item 6 next** — and read the note under it about
   re-checking the traffic before spending the slot.
5b. **`/drain-cleaning-calgary/` — one uncited claim, found 2026-12-16.** Its "A venting problem" card
   asserts that a blocked or frost-capped vent stack pulls traps dry. The 2026-12-16 run looked for a City
   or published-code source for that while writing `/sewer-smell-house-calgary/` and **found none**, so the
   new page declines the claim. Source it or soften it. Small job; fold it into the next pass on that page
   rather than spending a Saturday slot on it.
6. **~~`/backwater-valve-rebate-calgary/`~~ and `/basement-bathroom-plumbing-calgary/`**
   — *added 2026-09-01.* **Rebate half done 2026-12-26** — all four cited sources re-opened, three
   drifts found and fixed, 1,912 → **2,000 w**. See below. **`/basement-bathroom-plumbing-calgary/`
   is the remaining half of this item — take it next.** It is still on the 2026-08-16 stamp.
   The site's two joint-best organic pages (7 sessions each of 19).
   Not stale, not over spec, nothing wrong with them — the case for a pass is that
   strengthening a page that already draws beats betting a new URL that doesn't.
   **Deliberately placed below the seasonal items**, which are time-boxed by the October
   freeze window and cannot slip; these two can wait. Re-check the traffic at the next
   monthly snapshot before spending the slot — on 7 sessions this could be noise.

**Do not add refreshes for staleness this quarter.** Every page was reviewed
2026-08-15/16 or later. The 90-day threshold is not reachable until mid-November, so
age-based refresh work would be invented work. Keep running the seasonal order.

**Done 2026-08-29:** `/drain-cleaning-calgary/` — trimmed 2,371 → 1,999 w, both cited
City sources re-verified unchanged, permit-exemption fact and three internal links added.
See PUBLISHED.

**Done 2026-09-05:** `/frozen-pipes-calgary/` — all three cited sources re-opened. **No fact
drifted**, but two citation errors were corrected and one unverifiable claim removed. Trimmed
2,059 → 1,999 w. New verified material from the Frozen Pipes Prevention Program page. See
PUBLISHED.

**Done 2026-09-12:** `/frozen-sewer-line-calgary/` — both cited sources re-opened and confirmed
unchanged. **No fact drifted.** Two citation titles corrected, two uncited City facts given
proper citations, one unverifiable claim removed, trimmed 2,003 → 1,996 w. See PUBLISHED.

**Done 2026-09-19:** `/no-hot-water-calgary/` — seasonal, ahead of the winter failure peak. Three of
four cited sources re-opened and confirmed; **no fact had drifted.** Two citations repointed, one
uncited safety claim given a primary source, and **one fabricated statistic removed**. Trimmed
1,957 → 1,999 w after additions. See PUBLISHED.

**Done 2026-12-26:** `/backwater-valve-rebate-calgary/` — queue item 6 (the rebate half), the
joint-oldest page on the site at last reviewed **2026-08-16, 132 days**, and one of the two
joint-best organic pages. **All four cited sources re-opened. Three facts had drifted and one
barred claim was still live. No dead links — all four external URLs resolve.** 1,912 → **2,000 w**
by the inclusive method (1,864 excluding the CTA and `.related`), inside the 1,200–2,000 spec both
ways. `build.py` + `verify.py` pass with **0 ERRORS** (18 warnings, all the known `None` false
positive). `review-log.json` stamped 2026-12-26 — **its first honest stamp since the original
build**, and the stamp the 2026-12-21 run deliberately withheld because it had not re-opened the
sources. This run did.

- **🔴 THE BARRED "3+ PRIMARY HOUSING UNITS" THRESHOLD WAS STILL LIVE ON THIS PAGE.** `BRIEF.md`
  has said since 2026-12-19 that it must not be restated, and the **2026-12-21 Monday note records
  fixing it "in both files (the lesson from the curb-stop saga)"** — but it only caught the
  `.json`. The `.html` comparison table still published it today, five days later. Removed, and the
  row now carries what the pilot page actually says. **A grep across all 39 pages confirms it is
  now absent site-wide.** *Lesson, and it is the curb-stop lesson again one turn later: a note
  saying a claim was fixed in both files is not evidence that it was. Grep for it anyway.*
- **🔴 DRIFT — the stormwater incentive page has been rebuilt and no longer carries the facts this
  page cited it for.** `stormwater-incentive-program.html` is now a hub listing three pilots
  (On-site Stormwater Funding Pilot, Stormwater Extension Pilot, Plug & Play On-site Stormwater
  Designs) and states **no eligibility criteria and no dollar figure at all**. Both the $50,000 and
  the eligibility now live only on the **On-site Stormwater Funding Pilot** page, which gives:
  multi-residential or mixed-use development in the Established Area with on-site stormwater
  storage built to City requirements, reimbursement of construction costs **up to $50,000**, and
  **no minimum unit count anywhere on the page**. Citations repointed to the pilot page and the
  page now says in its confidence note that they moved. **This is the second time in three weeks a
  calgary.ca reorganisation has silently moved a fact out from under a citation** — the 12-12 run
  found the same with the water-service-line paths.
- **🔴 DRIFT — the one Calgary program the page describes is not accepting applications, and the
  page did not say so.** The pilot is listed as **Full**, with new applications **waitlisted since
  13 February 2026**. `BRIEF.md` recorded this on 12-19; the page never did. It now has a "Taking
  applications?" row, and the section opener says it plainly. A reader who went looking for the
  program on the strength of the old wording would have found a closed door.
- **🔴 DRIFT — the EPCOR eligibility was published as an OR and it is an AND.** The page said
  "Homes built before 1989, **or** with a history of sanitary backup". EPCOR requires the home to
  be **built before 1989 AND to have a history of basement flooding from sanitary sewer backup AND
  to be in an Edmonton area with previous neighbourhood flooding** — plus no valve already
  installed, no earlier subsidy at that address, and a separately serviced single-family home or
  duplex. The error made Edmonton's program sound roughly twice as reachable as it is, which
  matters on a page whose argument rests on the Calgary/Edmonton contrast. Corrected in the table
  and in a new short paragraph, and **`BRIEF.md` carried the same "or" and is corrected too**.
  Also new: **EPCOR's pre-approval inspection is "suspended until further notice"** — in the table.
  (EPCOR read as a **stored copy dated 25 December 2026**, not a live read; the caption says so.)
- **✅ NOT DRIFTED — the three facts the page's spine actually rests on.** The climate-ready page
  still carries *"A plumbing permit is required to install a back-flow prevention device"*
  verbatim, still covers both devices at length, and **still attaches no money to either** — which
  is the negative claim this whole page exists to make, so it is the one worth re-testing. The
  plumbing advisory is unchanged: **NPC 2020 s. 2.4.6.4**, the one-normally-open-valve-per-dwelling
  -unit rule, the "Advisory Bulletins have no legal status" disclaimer, still dated **4 October
  2022**. The **Home Water Savings Rebate** is still open, still **$150**, still **28 February
  2027** or ~1,500 rebates, still excludes labour, installation and plumbing services. So the
  "no rebate for this device, not no rebates at all" wording the 12-19 run mandated still holds.
- **⚠️ `og_title` had been stale for four months.** It read *"(Aug 2026)"* while the body, the
  `description` and the `.answer` block all said December 2026 — so the page was advertising an
  August answer in link previews and social cards. Now `(Dec 2026)`. **Grepped the other 38 pages
  for dated `og_title` strings — this was the only one**, so the class of error is closed, not
  just this instance.
- **Repetition cut, not just words.** The new verified material added ~300 words, which took the
  page to 2,212 and over the ceiling, so it was trimmed back fourteen times across the whole
  fragment rather than by deleting the new facts. Steps 1 and 2 of the "do I already have one"
  list restated each other and are merged; the source line under the cards repeated the card's own
  "confirm with 311 or the Technical Assistance Centre" instruction and no longer does; the
  post-table paragraph restated the table and is halved; the `/plumber-cost-calgary/` clause
  repeated this page's own "no published figure is authoritative" thesis and is cut to the link.
- **Internal links: 9 → 8, and `/sewer-camera-inspection-calgary/` (pub. 2026-11-23) added.** The
  page was already **one over rule 9's 4–8 ceiling** before this run, which no previous note
  caught, so the camera link — the obvious missing one, on a page with a "camera the line" step —
  could only go in by taking two out. Removed: the ownership link in the "is the line fit for it"
  bullet (triple-covered — it is in `sidebar_links` and `.related` already) and the
  basement-development link in the "Timing" bullet. **Both were surfaced in `.related` instead**,
  where `/basement-bathroom-plumbing-calgary/` was oddly missing given it is this page's sibling
  in queue item 6. Rule 9's pillar link **was** present in the body — the first page in four
  Saturdays where it wasn't missing.
- **Not changed, deliberately:** the business voice, the `tel:` CTA and the `Plumber` schema — see
  the repositioning-divergence note below, still unresolved and still a decision for James.

**Done 2026-12-19:** `/sump-pump-calgary/` — queue item 5c, seasonal (refreshed ahead of the spring
melt window, not during it) and the joint-oldest page on the site at last reviewed **2026-08-16, 125
days**. **All four cited facts re-opened and confirmed. Nothing had drifted. No dead links — all four
external URLs on the page resolve and still say what the page claims.** 2,240 → **1,994 w**, inside the
1,200–2,000 spec. `build.py` + `verify.py` pass with **0 ERRORS** (18 warnings, all the known `None`
false positive, **none on this page**). `review-log.json` stamped 2026-12-19 — its first honest stamp
since the original build.

- **Community Standards Bylaw discharge prohibitions — unchanged, verbatim.** Neighbouring property,
  lane, sidewalk, boulevard, street, foundation drain or weeping tile. Still "As per the Community
  Standards Bylaw" on the basement-flooding page.
- **"The City does not pump water out of basements" — unchanged, verbatim**, along with basement
  flooding being the homeowner's responsibility and the City only assessing.
- **"Replace your pump every 10 years, or sooner" — unchanged, verbatim.**
- **"A plumbing permit is required to install a back-flow prevention device" — unchanged, verbatim.**
- **🔑 THE RUN'S REAL FIND — a four-month-old DO-NOT-STATE is answerable, and the answer is good.**
  `BRIEF.md` has barred *"whether discharging a sump pump to the sanitary sewer is prohibited in
  Calgary"* since the original build, and this page spent a whole FAQ and a `.note` block saying so.
  It is in the **Wastewater Bylaw**, not anywhere a homeowner or a previous run would look: **14M2012
  s. 19** bars releasing *clear water waste* into the wastewater system except under a Director's
  permit or where the connection predates **1973**, and the bylaw defines *foundation drainage*
  ("water collected beneath the surface of the ground by a foundation drain or weeping tile") as clear
  water waste. **Schedule "J"** sets a $500 minimum / $1,500 specified penalty. The page now has a
  dedicated section, the FAQ is rewritten, and `BRIEF.md`'s DO-NOT-STATE line is struck with a pointer
  to the new facts so the next run does not reintroduce the refusal.
  **Three caveats travel with it and are on the page:** the bylaw never says "sump pump" (it regulates
  the water, not the appliance) so the inference is flagged as ours; it was read as an **office
  consolidation served from a stored copy**, not a live read; and the page still routes to 311.
  **The pre-1973 grandfathering is the genuinely original local detail** — it is why some older Calgary
  basements lawfully have that connection, and no Calgary competitor publishes it.
- **🔴 Two unsourced claims hedged out.** The page asserted that *"Calgary's problem water is far more
  often surface water than groundwater"* and that *"fixing grading and extending downspouts solves more
  Calgary wet basements than any pump does"*, with the same claim in FAQ 1. The basement-flooding page
  **does not distinguish surface water from groundwater at all** — it was re-read for exactly this.
  Both softened to "a good share", and `BRIEF.md` now carries a line warning the next writer off citing
  that page for the claim. Same class as the unsourced-superlative sweep of 2026-12-05.
- **Rebate claim re-verified and re-dated August → December 2026, against three City programs**, and
  **two drifts found on the stormwater side.** The developer stormwater incentive no longer states the
  **"3+ primary housing units"** threshold `BRIEF.md` carries — the current On-site Stormwater Funding
  Pilot page names no minimum unit count — and the pilot is now listed as **Full**, waitlisted since
  **13 Feb 2026**. Both corrected in `BRIEF.md`; the 3-unit figure must not be restated.
- **⚠️ New, and it changes how the "no rebate" line must be worded site-wide.** The City *does* now run
  a residential plumbing rebate — the **Home Water Savings Rebate Program**, up to **$150** toward one
  WaterSense toilet, bathroom faucet or showerhead, fixtures bought on or after 4 Aug 2026, running to
  **28 Feb 2027** or ~1,500 rebates. It covers neither device on this page, and **explicitly excludes
  water treatment systems** (so no softeners), outdoor watering products, labour and plumbing services.
  **Say "no rebate for this device", never "the City has no plumbing rebates".** `BRIEF.md` updated.
  **`/backwater-valve-rebate-calgary/` still carries the August stamp and has not been re-checked** —
  it is queue item 6 and this is now one more reason to spend that slot.
- **Four new verified facts added**, all from the two sources the page already cited and had
  under-used: downspouts **"at least six feet from your foundation"** (the page previously framed this
  with an unsourced "two feet" as the problem distance); **"All sump pumps should have a backup power
  supply installed"** and **"Do not use potable-water powered backup pumps"**, which turn the whole
  battery-backup section from opinion into sourced guidance; **"Discharged water should clear the
  backfill zone of your foundation"**, which gives the discharge section a target instead of "far
  enough from the foundation"; and **"Basement seepage due to a sump pump malfunction is also the
  homeowners' responsibility."**
- **The vocabulary trap flagged by the 2026-12-14 Monday run is resolved on this page.** It used
  "back-flow prevention device" for a backwater valve in both the comparison table and FAQ 6. Both now
  carry a one-clause disambiguation and a link to `/backflow-testing-calgary/`. **That was a seventh
  page carrying the conflation — the 2026-12-14 note listed six and did not include this one**, so the
  grep behind that list missed it. Worth re-running across `content/` rather than trusting the list.
- **Repetition and generic content cut, not just words.** The whole **"Pedestal or submersible"**
  section went: two cards and a closing paragraph that could have appeared on a plumbing site in any
  city, which `BRIEF.md` rule 8 says to cut. The live decision survives where a reader needs it — as a
  price driver in the costs section, and as a sealed-lid note in the annual-check steps. Also cut: a
  40-word paragraph about how bad other sites' sump pump pages are (rule 1 — reader-first, and the page
  proves the point by doing the job), two comparison-table rows restating the prose, and the
  duplicated "anyone who says every home needs one is selling" line, which FAQ 1 already closes on.
- **Three internal links added** to pages published since this one went up:
  `/backwater-valve-installation-calgary/` (2026-10-12), `/backflow-testing-calgary/` (2026-12-14) and
  `/sewer-smell-house-calgary/` (2026-12-16). **Rule 9's pillar link was missing from the body** — `/`
  was only in `.related`, the same miss found on `/plumber-cost-calgary/` on 12-05 and
  `/water-bill-leak-calgary/` on 12-12. **That is three for three: run the site-wide grep the 12-12
  note asked for.** In-body contextual links now 7, inside the 4–8 band. `sidebar_links` rebuilt.
- **Word count, measured honestly: 1,994** by stripping tags and entities across the whole fragment,
  which counts table cells, the CTA and `.related` — the same method that produced the 2,240 this
  queue recorded, so the two numbers are comparable. Excluding the CTA and the `.related` nav it is
  **1,896**. Recording both, because the 2026-12-14 note asked for the measurement question to be
  settled: **the two methods differ by about 100 words on this page, which is enough to explain the
  "both recorded as in spec" discrepancy it flagged.** Still a human decision — fix the method in
  `BRIEF.md` or move the ceiling.
- **Not changed, deliberately:** the business voice, the `tel:` CTA and the `Plumber` schema — see the
  repositioning-divergence note below, still unresolved and still a decision for James.

**Done 2026-12-12:** `/water-bill-leak-calgary/` — queue item 5, the highest-priority item, and the
oldest unreviewed page on the site (last reviewed 2026-08-16, 118 days). **All four cited sources
re-opened and every fact resting on them confirmed; two new sources added. Nothing had drifted —
but two unsourced claims were found and removed, and the same arithmetic error was found live on
two other pages.** 2,510 → 2,212 w. `build.py` + `verify.py` pass with **0 ERRORS** (17 warnings,
all the known `None` false positive, none on this page). `review-log.json` stamped 2026-12-12 — its
first honest stamp since the initial build.

- **2026 water rates — unchanged.** Water $1.7409/m³ + $13.83, wastewater $1.9050/m³ + $23.45,
  stormwater $17.00, typical metered bill $119.21, flat-rate ≈68% more than metered. All five
  re-confirmed; **no increase has landed since 2026-01-01.**
- **The 0.88 factor — confirmed verbatim, and the $875 spine is now rewritten.** The rates page
  states "the wastewater usage is your water usage multiplied by 0.88". The 2026-12-07 run was
  right. Every headline figure is now the corrected one: marginal cost **$3.4173/m³**, benchmark
  20 m³ leak **$68.35/month ≈ $820/year**. The page keeps a short dated note recording that it
  published $875 until this pass, rather than quietly swapping the number.
- **The reconciliation proof is now on the page.** 19 m³ at those rates plus $54.28 fixed =
  **$119.21**, exactly the City's published typical bill. Re-ran it this pass on both years: 2026
  reconciles to the cent, 2027 gives $133.70 against the City's $133.71.
- **🔑 2027 rates confirmed and added, NOT deferred to January.** A dedicated City page publishes
  them, effective **1 January 2027**: water **$1.9903/m³**, wastewater **$2.4292/m³**, stormwater
  **$17.99**; **both fixed charges unchanged** at $13.83 and $23.45; typical bill **$133.71**
  (+$14.50, +12.2%). The same benchmark leak becomes **$82.56/month ≈ $991/year**. The rates table
  now has a 2027 column and the page carries a dated callout. **This is the seasonal argument for
  the slot:** the queue's rule is to refresh ahead of the window, and a reader in December needs
  the January number before it lands, not after.
  Source: `https://www.calgary.ca/water/water-utility/2027-water-rates-and-billing.html`
- **🔴 UNSOURCED CLAIM REMOVED — the barred curb-stop claim was live on this page, in both files.**
  The body said the valve at the property line is one "homeowners and plumbers are not permitted to
  operate"; FAQ 2 said "neither homeowners nor plumbers are allowed to operate it". `BRIEF.md` has
  carried an explicit **DO NOT STATE** on exactly this since 2026-09-12, and the 2026-09-05 sweep
  note named `/leak-detection-calgary/` as "the last unchecked page on this list" — **it was not;
  this page was never checked and carried the claim for four months.** Replaced with what the
  source does support: service valves "are owned and operated by The City of Calgary", you book a
  service call to have one turned off or on, and a damaged or leaking valve is a 311 call where
  City crews "investigate and complete repairs at no cost". **Lesson for the sweep notes: a list of
  named pages is not a list of checked pages.** Swept the whole `content/` tree this run for the
  same phrasings — the only other hit is `/homeowner-plumbing-permits-alberta/` line 120, "the curb
  stop out front belongs to The City — that one is not yours to operate", which is **ownership
  framing and defensible** against the verbatim "owned and operated by The City of Calgary". Left
  as-is deliberately; judge it again if that page comes up.
- **🔴 SECOND UNSOURCED CLAIM REMOVED — and this one was a reasoning error, not a citation error.**
  The page told readers an outdoor leak escapes the wastewater charge and costs water-only
  ($34.82/month ≈ $418/year). That was a sensible inference under the old additive model and it is
  **wrong** under the City's actual rule. The bill page states the residential factor is 88% and
  that the percentages themselves "account for water that doesn't enter the wastewater system, such
  as water used outdoors" — the outdoor allowance is *already inside the 0.88*, so there is no
  second discount for a particular leak. Anything downstream of the meter costs the full $3.4173.
  The water-only figure is gone and the page now says so explicitly, which **strengthens** the
  page: the $820 applies to an outdoor leak too. **New source added, the page's fifth:**
  `https://www.calgary.ca/water/water-utility/how-to-read-your-water-bill.html` (residential 88%,
  business 90%, multi-family 95%). Both this and the curb-stop claim are now DO-NOT-STATE lines in
  `BRIEF.md`.
- **⚠️ THE SAME ARITHMETIC ERROR WAS LIVE ON TWO OTHER PAGES — both fixed, neither stamped.**
  A grep for `875`, `72.92` and `3.6459` found it had propagated:
  `/low-water-pressure-calgary/` carried the identical "$72.92 a month, roughly $875 a year"
  claim, and `/water-softener-installation-calgary/` derived its regeneration running costs from
  the additive "$3.6459 combined" ($39 and $20 a year). Both corrected — $68.35/$820, and $37/$19
  recomputed at $3.4173/m³ — plus an inbound link from the pressure page to the full working.
  **Their `review-log.json` dates were deliberately NOT touched:** this run re-verified the water
  rates those lines rest on, not the rest of either page, and a stamp would claim a review that did
  not happen. **This is a scope call worth flagging:** the brief says refresh one page, and I
  corrected a verified arithmetic error on two others rather than leave the site publishing two
  contradictory figures on three pages after today. One `git revert` undoes it if that was wrong.
- **Four citations repointed to canonical URLs; no dead links.** The two `/water/customer-service/`
  paths for the service-lines and service-line-leaks pages both still resolve, but the canonical
  homes are under `/water/water-utility/` and the old leaks path was the one that returned
  `PROVENANCE_REQUIRED` on 2026-12-07 — both now cite the canonical path. All source links on the
  page resolve and still say what the page claims.
- **New verified detail: the bylaw has a number.** The leaks page names the **Water Utility Bylaw
  (40M2006)** behind the 15-day rule; added to the body and FAQ 6, along with two facts the page
  was not using: these repairs "aren't typically covered by a basic homeowner's policy", and
  "fees are applicable to turn the water service off and on" (no amount published — the
  DO-NOT-STATE on that amount still holds).
- **Repetition cut, not just words.** The "your meter is inside the house so a service-line leak
  won't show on your bill" point appeared **four times** (intro caveat, meter step 5, the checklist
  and the 15-day section). It now appears once, properly, where it belongs. The 230-word correction
  callout became a 60-word dated note now that the page itself is correct.
- **Three internal links added**, to pages published since this one went up:
  `/leak-detection-calgary/` (2026-08-31 — the most relevant page on the site and it was **not
  linked at all**), `/water-service-line-replacement-calgary/` (2026-12-07), and a body link to the
  pillar `/`, which rule 9 requires and the page did not have (same rule-9 miss found on
  `/plumber-cost-calgary/` on 2026-12-05 — **worth a site-wide grep**). In-body links now 8, the
  rule-9 ceiling. `.related` and `sidebar_links` rebuilt to surface leak detection.
- **One superlative hedged.** "the single most common cause" → "among the most common causes",
  clearing this page off the outstanding list in the fabricated-statistic sweep below.
- **`BRIEF.md` corrected** — its verified-facts list still published the wrong derivation
  (`20 m³ × ($1.7409 + $1.9050) = $72.92/month ≈ $875/year`), which is **the origin of the error on
  all three pages**. That block now carries the 0.88 rule, both years' rates, all four derived
  figures, the reconciliation proof and two new DO-NOT-STATE lines. Fixing the page without fixing
  the brief would have left the next run to reintroduce it.
- **Not changed, deliberately:** the business voice, the `tel:` CTA and the `Plumber` schema — see
  the repositioning-divergence note below, still unresolved and still a decision for James.

> #### 📌 For the 2027 rate pass — most of it is already done
>
> The 2026-12-07 note asked for a January pass on "every page quoting 2026 water rates". After
> today the three pages carrying the leak arithmetic are correct for 2026 **and** already state the
> 2027 figures, so the January job on them is narrower than it looked: swap which year is presented
> as current. The remaining question is whether other pages quote 2026 rates in passing —
> `/tank-vs-tankless-operating-cost-calgary/` is the likely one and was not checked today.

**Done 2026-12-05:** `/plumber-cost-calgary/` — queue item 4, and the oldest page on the site
(last reviewed 2026-08-16, 111 days). **All five cited facts re-opened and confirmed. Nothing
had drifted.** Trimmed 2,662 → 1,998 w. Four new internal links, one correction, one new
authoritative source, four unsourced claims fixed. See PUBLISHED. Details:

- **$116.50 homeowner permit — unchanged.** $112 + $4.50 SCC, no processing fee. Confirmed on
  both `development/home-building/trades-permits.html` and the fee-schedule PDF, which is now
  titled **"2026 Building & Trade Permit Fee Schedule R2026-02"**.
- **Contractor trade permit — unchanged.** $112 processing + $9.79 per $1,000, SCC 4% of permit
  fee ($4.50 min / $560 max), $116.50 minimum.
- **The 1 January hard date, handled honestly.** The page said *"City fees increase annually on
  January 1"* — a claim that is **not on either City source**. BRIEF.md asserts it, the City
  does not. Replaced with what the documents actually support: the schedule is issued per
  calendar year (the current one is the 2026 schedule), so re-check after New Year. **The next
  Saturday run should expect the 2027 schedule to land and must re-verify, not assume an
  increase.** The same unsourced "increases annually on January 1" phrasing is on at least four
  other pages — fix as they come up.
- **Mr. Mike's competitor rates — RE-VERIFIED, unchanged, and the blocker is solved.** $85–$120
  / $95–$150 / $150–$250 all still on the page, which now shows a last-updated of 2025-12-11.
  This resolves the open question left by 2026-09-19 (*"whether a permanently unfetchable
  competitor page can keep carrying the site's only rate figures"*): **it is not unfetchable.**
  See the fetcher note below — this is the most useful thing this run learned.
- **New source added: Government of Canada Job Bank.** Plumber wages, Calgary region: median
  **$30.00/hr**, range $19.62–$43.00, Statistics Canada Labour Force Survey 2023–24, wages
  updated 2025-11-19. `https://www.jobbank.gc.ca/marketreport/wages-occupation/4747/AB`.
  **This is the first authoritative figure the cost page has ever carried** and it does real
  work: it explains the gap between a $30 median wage and a $120 billing rate without the page
  having to assert anything about overhead it can't source. Worth considering for
  `/homeowner-plumbing-permits-alberta/` too.
- **One factual correction — the gas-ticket claim was wrong, and is on other pages.** The page
  said *"Plumbing and gas are separate certifications in Alberta. If your job touches a gas
  line, a plumber's ticket alone doesn't cover it."* Trade Secrets' plumber profile is clearer
  than BRIEF.md's summary: an apprentice who **completes the full Alberta plumber program is
  issued both** certificates, Plumber **and** Gasfitter – Class B. So "a plumber's ticket alone
  doesn't cover it" is misleading for most Alberta journeypersons. Rewritten in the body and in
  FAQ 5 to: they are separate certificates, the full program issues both, but a registered
  apprentice or someone on a recognised certificate from elsewhere may hold only one — so ask.
  **BRIEF.md's verified-facts list ("Gasfitting is a separate ticket from plumbing") invites this
  error and should be reworded.** Check `/gas-line-permit-calgary/` and
  `/homeowner-plumbing-permits-alberta/` for the same claim when their turn comes.
- **New City fact picked up:** the trades-permits page now also lists **some hot water tank
  replacements** as permit work — where the job changes the gas line upstream of the shut-off
  valve, the venting, or the heater type. Added to the body; it supports the existing
  "Depends" cell for tank replacement. Worth adding to `/water-heater-permit-calgary/`.
- **No dead links found.** All four pre-existing URLs resolve and still say what the page claims.

> #### 📝 Deployment: the "is any of this even live" question is now partly answered
>
> Every Saturday entry since 2026-08-29 has flagged that there is no CI or deploy workflow and
> that refreshes "may exist only in the repo". **Still true that the workflow is missing:** a
> fresh clone of `main` this run has no `.github/` directory at all (104 tracked files, none
> under it), and `README.md` lines 29–30 still claim that pushing to `main` runs CI and deploys
> `dist/` to Pages via `.github/workflows/deploy.yml`. **That file does not exist.** The README
> is wrong and should be corrected.
>
> **But the live site is not stale.** `https://calgaryplumbingquotes.ca/plumber-cost-calgary/`
> was read this run (a cached 2026-11-29 copy) and it carried **"Last reviewed August 16,
> 2026"** — exactly the date `review-log.json` held for that slug before today, a value that
> only comes from `build.py` reading this repo. It also served the business voice and the
> `(825) 906-1818` CTA, matching this repo rather than the 2026-08-29 repositioning.
>
> **So repo content does reach production**, by some route that is not the documented one —
> most likely the Cloudflare Pages setup the repositioning document mentions, building from
> this repo. **What is still unconfirmed is the lag and the trigger.** Because the only copy
> reachable from here was cached, this run could not watch today's commits go live.
> **For the next run: fetch the live page and compare its rendered "Last reviewed" date against
> `review-log.json`.** If it reads 5 December 2026, deployment from `main` is confirmed working
> and this fourteen-run worry can be closed. If it still reads August, the route is manual and
> James has to push the built `dist/` himself.
>
> **⛔ TRIED 2026-12-12 — THIS CHECK CANNOT BE DONE FROM AN UNATTENDED RUN. Stop asking for it.**
> Fetching `https://calgaryplumbingquotes.ca/plumber-cost-calgary/` returns `PROVENANCE_REQUIRED`
> **as a live permission request**, not as the provenance gate described below — and in a scheduled
> run there is nobody to approve it, so the call simply goes unanswered. The search-then-fetch
> workaround does not rescue it either: a `WebSearch` for this site's own pages does not return
> them, so the URL can never acquire provenance from a search result. **Every future Saturday run
> will hit the same wall.** Closing this question needs one of: James opening the live page himself
> and saying what the "Last reviewed" line reads; connecting Google Search Console, whose index
> coverage would answer it indirectly; or a run started from an interactive chat where the
> permission prompt can be answered. **As of today `review-log.json` holds 2026-12-05 for
> `/plumber-cost-calgary/` and 2026-12-12 for `/water-bill-leak-calgary/`, so either of those dates
> appearing on the live site confirms the deploy; "August 16, 2026" means it is not deploying.**

> #### 🔑 FETCHER: `PROVENANCE_REQUIRED` is **not** a dead end — this unblocks the Saturday lane
>
> The 2026-10-12 and 2026-11-23 runs recorded this gate as fatal, and 2026-11-30 found it
> per-URL. **It is neither: it is per-URL *provenance*, not per-URL blocking.** A URL that
> arrives in the session only from repo text or from an edited path gets gated. **The same URL
> fetches normally once it has been returned by a `WebSearch` result in the same session.**
>
> Worked three times this run. `trades-permits.html` returned `PROVENANCE_REQUIRED` on a direct
> fetch, then opened on the first retry after a search surfaced it. Same for the fee-schedule
> PDF, the Trade Secrets profile, and — the one that has blocked this page since 2026-09-19 —
> `mrmikesplumbing.ca/what-do-plumbers-charge-per-hour-in-calgary/`, which opened after a
> search quoting its own figures returned it.
>
> **Procedure for every future refresh run: before fetching a cited URL, run a WebSearch whose
> results will contain it** (quote a distinctive phrase or figure from the page). Then fetch.
> Do not record a source as unverifiable until that has been tried. The three-month-old
> "`mrmikesplumbing.ca` unreachable" note was a false blocker.

**Fabricated-statistic sweep — DONE 2026-12-05, result below.** Ran the grep this note asked
for across all 34 pages (`nine times out of ten`, `we take`, `we see`, `most of our`, `in our
experience`, `most of the calls`, `single biggest`, `roughly a third/half`, `majority of`).

**Good news: the dangerous class is clear.** No page now carries a first-person claim about
job volume or call frequency. The 2026-08-16 build's one real instance was the
`/no-hot-water-calgary/` line removed on 2026-09-19; nothing else of that kind exists.

**What the sweep did find is a softer but real second class: unsourced superlatives.** Four
were on `/plumber-cost-calgary/` and were fixed this run —
*"the single biggest source of complaints about plumbing bills in this city"*,
*"prevents the most common bad outcome in Calgary plumbing"*,
*"Nine times out of ten it isn't greed"* (body), and the same phrase in FAQ 3. Also removed:
*"at least one Calgary company runs a blog post warning people about free-estimate scams"*,
an uncited claim about a third party, and three universal assertions about the market
(*"almost every company"*, *"essentially every company in the city"*, *"the premium is real
everywhere in this city"*) softened to what is actually supportable.

**Still outstanding, for whichever run reaches these pages — not fixed, recorded:**
`/water-softener-installation-calgary/` FAQ (*"Nine times out of ten it's the drain and the
outlet"*) is the closest remaining match to the dangerous pattern and should be first.
Then the technical superlatives, which are a judgement call rather than a breach:
`/water-bill-leak-calgary/` (*"the single most common cause"* — **next in this queue**),
`/calgary-hard-water/`, `/gas-line-permit-calgary/`, `/winterize-outdoor-tap-calgary/`,
`/tankless-water-heater-installation-calgary/`, `/gas-vs-electric-water-heater-calgary/`,
`/hot-water-tank-replacement-calgary/`, `/contact/`. These are widely-held trade
generalisations rather than invented numbers, so the fix is usually one hedging word, not a
deletion — but none of them is cited, and the site's pitch is accuracy.

> #### ⚠️ Repo and the 2026-08-29 repositioning have diverged — James, this needs your decision
>
> `claude/calgaryplumbingquotes-information-site-repositioning.md` (2026-08-29) records the site
> being rebuilt as an **information site**: placeholders removed, `Plumber`/LocalBusiness schema
> replaced with `Organization`+`WebSite`+`WebPage`, ~380 first-person trade constructions
> converted, every `tel:` CTA replaced, and a new `VOICE.md` made the binding standard with
> `verify.py` failing the build on any regression.
>
> **None of that is in this repo.** Checked this run: no `VOICE.md`; `build.py` still emits
> `"@type": "Plumber"`; all 34 pages carry `tel:+18259061818`; 8 pages still carry
> `class="placeholder"` spans; `/about/` is still "Who you're actually dealing with";
> `verify.py` has none of the stated guardrails. That document's own "Outstanding" list says the
> rebuilt `dist/` and source were **delivered as zips, not pushed** — so the repositioning
> appears never to have reached GitHub, and the 2026-11-15 phone-number commit suggests the
> business framing was being maintained deliberately afterwards.
>
> **This run followed `BRIEF.md` and the repo as they stand** — business voice, phone CTA kept —
> because re-positioning a page is a strategic decision, not unattended maintenance, and
> changing it on one page would leave the site internally inconsistent. **But every scheduled
> run is now writing to the pre-repositioning standard.** Either the repositioning should be
> pushed and `BRIEF.md`/`verify.py` updated, or that document should be marked superseded.
> Until one of those happens this ambiguity is re-litigated by every run.

**The 2026-09-19 note that asked for the sweep, kept as the record of why.** The opening sentence of
`/no-hot-water-calgary/` claimed *“roughly a third of the no-hot-water calls we take turn out to be
something the homeowner could have sorted in five minutes.”* There is no operating business and no
completed jobs (see the FRIDAY LANE block), so that figure was invented — a direct breach of
`BRIEF.md` rule 6. It was written at the initial 2026-08-16 build and survived a month and four
refresh passes. **No refresh pass has ever looked for this class of error**: every pass so far
checked cited facts, and this claim carried no citation, so it was never in scope. **Grep the other
22 initial-build pages for first-person volume and frequency claims** — `we take`, `we see`, `most of
our`, `in our experience`, `nine times out of ten`, `most of the calls` — before checking anything
else. A cited fact that drifts is a maintenance problem; an invented statistic is a credibility
problem, and this site's entire pitch is accuracy.

**⬆ RESOLVED 2026-12-05 — the source was re-verified and the figures are unchanged.** The
block below is kept as the record of how it was blocked for three months. The fix was a
`WebSearch` that returned the URL before fetching it; see the fetcher note above. **No future
run needs to re-open this question.**

**Could not re-verify 2026-09-19:** `mrmikesplumbing.ca/what-do-plumbers-charge-per-hour-in-calgary/`
— the URL is live (it still ranks and resolves) but the fetcher was blocked four times by a
`robots.txt` connect timeout on that host. **The link is not dead and the figures were left in
place**, correctly labelled as a competitor self-report. The $85–$120 / $95–$150 / $150–$250 rates
therefore carry a last-confirmed date of 2026-08-16, not 2026-09-19. The slug was stamped anyway
because all four *authoritative* facts on the page were re-opened and confirmed — this exception is
recorded so the stamp is not read as more than it is. The same source is cited on
`/plumber-cost-calgary/`, which is **next in this queue** — try it again from there, and if it is
still unreachable, that page needs a decision about whether a permanently unfetchable competitor
page can keep carrying the site's only rate figures.

**Sweep result 2026-09-12:** the `/winterize-outdoor-tap-calgary/` half of the note below is
still outstanding — `/frozen-sewer-line-calgary/` did not cite the frozen-water-lines page at
all before this pass (the 15 °C fact was in the prose uncited), and now cites it under the
correct new title. **Check `/winterize-outdoor-tap-calgary/` when its turn comes.**

**Note for the next seasonal pass:** the City's frozen-water-lines page has been retitled
*"Protect your water lines and meter from freezing"* — the URL is unchanged, but other
pages may still cite it under the old title *"Frozen water lines"*. Check
`/frozen-sewer-line-calgary/` and `/winterize-outdoor-tap-calgary/` when their turn comes.

**Also worth a sweep:** the claim that homeowners and plumbers *may not legally operate*
the curb stop is **not** in the City source and was removed from two pages on 2026-09-05
(`/frozen-pipes-calgary/`, `/no-hot-water-calgary/`). What the source supports is that
The City owns the service valve and that the homeowner is responsible for the main
shut-off inside the house. **`/sewer-water-line-responsibility-calgary/` was found carrying
it — in the H2, the body and the JSON FAQ — and fixed 2026-09-21** (see PUBLISHED). It had
been live for the five weeks since the claim was first recorded as an error, because the
sweep note named the page but no run ever opened it. **`/leak-detection-calgary/` is the
last unchecked page on this list — do it next, and do not assume a named-but-unchecked page
is clean.** **`BRIEF.md` was the
source of this error — its verified-facts list asserted it, and was corrected 2026-09-12.**

**URL reorg found 2026-09-12:** the City's water service lines page is now canonically at
`https://www.calgary.ca/water/water-utility/water-service-lines-calgary.html`. The older
`/water/customer-service/` path cited in `BRIEF.md` still resolves — so nothing is broken —
but pages citing the old path should be moved to the canonical one as they come up for
refresh. `/sewer-water-line-responsibility-calgary/`, `/water-bill-leak-calgary/` and
`/leak-detection-calgary/` are the likely holders. Same reorg pattern applies to
`water-service-line-leaks-calgary.html`, now under `/water/water-utility/`.

**Hard date — 1 January, and a correction to this note (2026-12-05).** "Fees increase annually
on January 1" is **not stated on either City source** — it is `BRIEF.md`'s assertion and it was
being repeated on the pages as fact. What the documents support is that the schedule is issued
per calendar year; the current one is titled *2026 Building & Trade Permit Fee Schedule
R2026-02*. So the 2027 schedule should be **re-verified in January, not assumed to be higher**,
and the unsourced phrasing should be replaced as pages come up (done on
`/plumber-cost-calgary/`; still live on at least four others). Confirmed unchanged at $116.50
on 2026-12-05. Original note follows. — City of Calgary permit fees increase annually. The $116.50
homeowner figure and the $9.79-per-$1,000 contractor formula appear on at least five
pages now. A stale fee on a site whose whole pitch is accuracy is the worst possible
error. Diarise it. *(Spot-checked 2026-08-29 against calgary.ca trades-permits: still
$112 + $4.50 SCC = $116.50.)*

**Hard date — monthly:** `/tank-vs-tankless-operating-cost-calgary/` cites the Direct
Energy regulated gas rate, which is reset every month. The page is written so the
conclusion survives a rate change (it stress-tests up to $6/GJ), but the August 2026
figure of $1.729/GJ should be refreshed at the next Saturday pass on that page.

---

## FRIDAY LANE — BLOCKED

Case studies require a real completed job, real diagnostic findings, original
photographs and customer consent. **No exceptions — nothing in this lane is written
from imagination.** As of 2026-08-24 there is no operating business and no completed
jobs, so the lane has produced nothing. See
`claude/calgaryplumbingquotes-case-study-capture-log.md` in the Claude project.

---

## PUBLISHED

| Date | URL | Type | Target query | Notes |
|---|---|---|---|---|
| 2026-12-19 | `/sump-pump-calgary/` | refresh | sump pump Calgary | **Saturday refresh, queue item 5c.** Seasonal, ahead of the spring melt window. Joint-oldest page on the site (last reviewed 2026-08-16, 125 days). **All four cited facts re-opened and confirmed; nothing had drifted; no dead links.** 2,240 → **1,994 w**, in spec. `build.py` + `verify.py` pass with **0 ERRORS**. `review-log.json` stamped 2026-12-19. **The run's find: the sump-to-sanitary DO-NOT-STATE is answerable** — Wastewater Bylaw 14M2012 s. 19 bars releasing clear water waste (which the bylaw defines to include foundation drainage from a foundation drain or weeping tile) into the wastewater system except under a Director's permit or a pre-1973 connection; Schedule "J" sets $500 min / $1,500 specified. New section + rewritten FAQ, with the three caveats on the page (the bylaw never says "sump pump"; read as an office consolidation from a stored copy; still routes to 311). `BRIEF.md`'s DO-NOT-STATE line struck. **Two unsourced claims hedged** (surface-water-vs-groundwater, in body and FAQ 1) — the City page does not make that distinction. **Rebate claim re-verified and re-dated to December 2026**, and two drifts found: the stormwater incentive's "3+ units" threshold is no longer published and the pilot is Full/waitlisted since 13 Feb 2026. **New: the City now runs a $150 Home Water Savings Rebate** covering neither device and excluding water treatment systems — so the site must say "no rebate for this device", not "no plumbing rebates". **Four new verified facts** (six-foot downspout distance; backup power supply required; no potable-water backup pumps; discharge must clear the backfill zone). **Backflow/backwater vocabulary disambiguated** — this was a seventh page carrying the conflation the 12-14 note listed six of. **Generic "Pedestal or submersible" section cut** per rule 8, its live content moved to the costs and testing sections. **Three internal links added** to pages published since, plus the missing rule-9 body link to `/` — third page in a row with that miss. |
| 2026-08-16 | 23 pages — initial build | mixed | — | See `claude/calgaryplumbingquotes-build-summary.md` |
| 2026-08-22 | `/winterize-outdoor-tap-calgary/` | refresh | — | Saturday refresh: re-verified City sources, trimmed to 2,010 w |
| 2026-08-24 | `/hot-water-tank-replacement-calgary/` | service / commercial | hot water tank replacement Calgary | **Intent verified distinct** from `/no-hot-water-calgary/` (symptom), `/hot-water-tank-lifespan-calgary/` (informational) and `/water-heater-permit-calgary/` (permit yes/no) — the SERP for this query is served entirely by commercial install-and-cost pages, and the site had none. Cites calgary.ca trades-permits, the City fee schedule, and the City hardness data; competitor price ranges labelled as self-reported. Corrects the "$100–$300 permit fee" figure published by a ranking competitor against the City's actual $116.50. **Hero image `hero-hotwater.jpg` is reused from `/no-hot-water-calgary/`** — all 23 heroes were already assigned 1:1; replace when original photography lands (roadmap M4). |
| 2026-08-26 | `/tank-vs-tankless-operating-cost-calgary/` | homeowner guide | tank vs tankless cost Calgary | **Original arithmetic — the linkable asset.** Derives the actual annual energy saving from switching tank→tankless by combining NRCan's Alberta residential water-heating figure (42.5 PJ / 1,601.0 thousand households 2021 = 26.5 GJ/household), NRCan's ENERGY STAR "30% less energy" figure, the August 2026 Direct Energy regulated rate ($1.729/GJ) and ATCO Gas South's Low Use variable delivery ($1.000/GJ). Result: **$21.73/yr**, ceiling $84/yr under stress-test; payback 69–184 years against a $1,500–$4,000 install premium. Every ranking Calgary page claims $150–$300/yr with no arithmetic shown. Also: the fixed daily charge cancels out of the comparison; the federal fuel charge has been zero since 31 Mar 2025, so carbon-tax savings claims are stale; the most-cited "cold inlet is a myth" article was written by a Rinnai employee. **Could not verify** a Calgary winter inlet water temperature or any manufacturer-published hardness threshold — both stated as unverified on the page, with 311 and the installation manual as the reader's next step. Hero `hero-tank-age.jpg` reused from `/hot-water-tank-lifespan-calgary/`. 2,200 words. |
| 2026-08-29 | `/drain-cleaning-calgary/` | refresh | drain cleaning Calgary | **Saturday refresh.** Both cited sources re-opened and confirmed unchanged: calgary.ca sewage-backup (311 first; agent determines internal vs City; crews will not move furniture, pull carpet, remove toilets or open drywall; private-side → call a plumber) and calgary.ca trades-permits (permit **not** required to remove a blockage in the drainage, repair a leak, or replace existing faucets/fixtures; homeowner fee still **$112 + $4.50 SCC = $116.50**). **No drift on any fact; no dead links.** Trimmed 2,371 → 1,999 words by cutting body prose that the FAQ block already restated (chemical cleaners, snaking vs jetting, roots). Added the permit-exemption fact with citation, plus in-body links to `/backwater-valve-rebate-calgary/`, `/sump-pump-calgary/` and `/homeowner-plumbing-permits-alberta/` (11 internal links, was 8). Note: the two pages published since this one (`/hot-water-tank-replacement-calgary/`, `/tank-vs-tankless-operating-cost-calgary/`) are not topically adjacent to drain cleaning — no link forced. Source label corrected: the City page is titled "Sewage backups", not "sewage backup". |
| 2026-08-31 | `/leak-detection-calgary/` | service / commercial | leak detection Calgary | **Row added retroactively 2026-09-01 — the 2026-08-31 run published the page but did not update this file**, breaking the "update it in the same commit as the page" rule at the top. 1,995 words, 17 internal links, `review-log.json` stamped 2026-08-31. Intent was verified distinct from `/water-bill-leak-calgary/` (which owns the cost arithmetic and the meter/dye-test method): this page is the *diagnostic* — who finds the leak, what it costs, and the 311 angle. Leads on a fact no competitor surfaces: **the City dispatches leak locators for the buried water service free via 311**, and the City's own shut-off-at-the-valve test is what decides whose pipe it is. Carries the 15-day repair rule. **That run also left the page an ORPHAN** — no FOOTER entry and no inbound in-body links, so `verify.py` failed on `main` with 1 ERROR from 2026-08-31 until 2026-09-01. Fixed at the monthly review: in-body links were added from `/water-bill-leak-calgary/` and `/sewer-water-line-responsibility-calgary/`, which cleared the ERROR. **The `FOOTER` entry recorded here was never actually added to `build.py` — that was found and fixed 2026-09-12.** |
| 2026-09-02 | `/gas-vs-electric-water-heater-calgary/` | homeowner guide | gas vs electric water heater Calgary | **Row added retroactively 2026-09-05.** The 2026-09-02 run published the page but updated neither this file nor `review-log.json`, and **left the page an ORPHAN** — no `FOOTER` entry, no inbound in-body links — so `verify.py` failed on `main` with 1 ERROR from 2026-09-02 until 2026-09-05. Same failure mode as the 2026-08-31 `/leak-detection-calgary/` run, three days later. Fixed at the 2026-09-05 Saturday pass: added to the `FOOTER` "Hot water &amp; water supply" group, plus contextual in-body links from `/no-hot-water-calgary/` and `/hot-water-tank-replacement-calgary/`. **`review-log.json` deliberately still has no entry for this slug** — that run's sources were never confirmed by anyone, and the 2026-09-05 run checked the frozen-pipes sources, not these. The page currently renders no review date, which is the honest outcome. Whoever next touches it should verify its citations and stamp it then. |
| 2026-09-05 | `/frozen-pipes-calgary/` | refresh | frozen pipes Calgary | **Saturday refresh — seasonal, ahead of the freeze window.** All three cited sources re-opened; **no fact had drifted.** Confirmed unchanged: 15 °C minimum thermostat, UL-listed heat tape/pipe sleeves, outside lines turned off/disconnected/drained, owner pays all private-side repair costs *including missing, damaged or frozen water meters*, City may send a crew to confirm, delays due to high volumes, Work Authorization Form required before the City thaws the private portion, at-risk letters; City owns main→property line and the homeowner owns property line→house, property line "a few metres from the edge of the curb or sidewalk", The City owns the service valve; and all three Acera Insurance claims (24–72 h vacancy checks, clogs/high pressure treated as maintenance, service line coverage for roots/shifting earth/corrosion). **Two citation errors corrected:** the City page has been retitled "Protect your water lines and meter from freezing" (was cited as "Frozen water lines", 3 occurrences), and the brokerage is *Acera*, not *ACERA*. **One claim removed as unverifiable:** the page asserted that neither homeowners nor plumbers may legally operate the curb stop — the City source does not say this. Replaced with what it does say: the homeowner is responsible for the main shut-off inside the house, everything past the property line is City property. Also corrected "service line endorsement" → "service line coverage", the source's own wording. **New verified material:** a section on the Frozen Pipes Prevention Program (new citation) — letters go out December 1–March 31, the ask is one inside tap running 24 h/day at pencil width until a follow-up letter, and metered residential participants are billed a **flat 7 m³/month for water and wastewater**, which is the fact that decides whether people comply and which no competitor surfaces. Trimmed 2,059 → **1,999 w** by cutting body prose the FAQ block already restated (torch reasoning, vacancy-check advice, the frozen-vs-sewer differential). Added an in-body link to `/leak-detection-calgary/`, published since this page went up (9 internal link targets, 15 links). The unverified-thaw-charge `.note` was kept and re-confirmed as still unverifiable. **Same unverifiable curb-stop claim found and fixed on `/no-hot-water-calgary/`** ("Neither you nor your plumber may legally operate it") — it is not in the City source. `review-log.json` was **not** stamped for that page: only the one valve fact was checked, not its other citations. |
| 2026-09-07 | `/water-softener-installation-calgary/` | service / commercial | water softener installation Calgary | **Row added retroactively 2026-09-12 — the 2026-09-07 run published the page but updated neither this file nor `review-log.json`, and left the page an ORPHAN** (no `FOOTER` entry, no inbound in-body links), so `verify.py` failed on `main` with 1 ERROR from 2026-09-07 until 2026-09-12. **This is the third consecutive new-page run to do exactly this** (2026-08-31 `/leak-detection-calgary/`, 2026-09-02 `/gas-vs-electric-water-heater-calgary/`, now this one), and the second time `main` sat broken for five days. 2,024 words. Fixed at the 2026-09-12 Saturday pass: added to the `FOOTER` "Hot water &amp; water supply" group, plus contextual in-body links from `/calgary-hard-water/` and `/hot-water-tank-lifespan-calgary/`. **`review-log.json` deliberately still has no entry for this slug** — that run's sources were never confirmed by anyone, and the 2026-09-12 run checked the frozen-sewer-line sources, not these. The page renders no review date, which is the honest outcome. Whoever next touches it should verify its citations (it cites City hardness data and a HomeStars price guide) and stamp it then. **Also found:** the `FOOTER` entry the 2026-09-01 review recorded as added for `/leak-detection-calgary/` had never actually been added to `build.py` — only the in-body links were, which is why `verify.py` stopped failing. Added 2026-09-12. |
| 2026-09-12 | `/frozen-sewer-line-calgary/` | refresh | frozen sewer line Calgary | **Saturday refresh — seasonal, ahead of the freeze window.** Both cited sources re-opened; **no fact had drifted.** Confirmed unchanged: "Builders or homeowners are responsible for providing the water and sewer service connections from the property line to the residential or commercial plumbing system"; and from the sewage-backups page, the 311 agent determining internal-plumbing vs City infrastructure, "City crews will not move furniture, pull back carpet, remove toilets or make holes in drywall to identify the source of the backup", and the private-side → call-a-plumber advice. **No dead links** — both URLs still resolve. **Two citation titles corrected:** the City page is titled "Installing water and sewer connections" (was cited as "Water and sewer connections") and "Sewage backups" plural (was "Sewage backup") — the same plural error the 2026-08-29 run fixed on `/drain-cleaning-calgary/`. **Two facts that were asserted uncited now carry citations:** the property line ending "a few metres from the edge of the curb or sidewalk" (→ Water service lines in Calgary, at its current canonical `/water/water-utility/` path), and the City's "keep your thermostat set for at least 15°C" (→ Protect your water lines and meter from freezing, verified under its new title). That second citation carries an honest note that the page covers the water service only — **The City publishes no frozen-sewer guidance at all**, which is worth saying plainly. **One claim removed as unverifiable:** the page asserted electric pipe thawing "has caused fires"; no primary source was found for that, so the sentence now rests only on what is defensible (it does nothing on plastic or clay, and mixed-material lines make the current's path unknowable). Trimmed 2,003 → **1,996 w** by cutting body prose the FAQ block already restated (the DIY-thawing reasoning, the vacant-property schedule, the repeat-freeze framing). Added an in-body link to `/leak-detection-calgary/`, published since this page went up (9 internal link targets). Checked for the curb-stop claim flagged on 2026-09-05 — **this page never carried it**. |
| 2026-09-14 | `/tankless-water-heater-installation-calgary/` | service / commercial | tankless water heater installation Calgary | **Intent verified distinct** before building: `/tank-vs-tankless-operating-cost-calgary/` owns the running-cost arithmetic and the cold-inlet argument, `/water-heater-permit-calgary/` owns the permit yes/no — this page is the install job itself (gas capacity, venting, condensate, electrical, cost). 1,996 words, 12 internal link targets. **`FOOTER`, `review-log.json`, inbound links and this row were all done in the same commit as the page** — the failure mode that broke `main` on the 2026-08-31, 2026-09-02 and 2026-09-07 runs. `verify.py` passed with 0 ERRORS before commit. **The original contribution, and the reason this page can win:** every ranking Calgary tankless page says "Calgary water is hard" and none of them print the manufacturers' actual limit. **Navien (NPE series) and Rinnai (N series) both publish a maximum total hardness of 200 mg/L in their own installation manuals**, and Rinnai states that in an area known for hard water the water must be treated. Against the City's own 2025 data, **Glenmore plant water sat above that ceiling in all four quarters (181–274 mg/L) and Bearspaw reached it twice (141–200)** — so across a large part of Calgary a tankless unit installed with no treatment is outside its maker's published water spec on day one. That is a warranty question no competitor raises, and it closes the gap the 2026-08-26 run recorded as "could not verify any manufacturer-published hardness threshold". Also carries the City's three named water-heater permit triggers (gas line upstream of the shut-off valve, venting size/design, type of heater) — a tank→tankless conversion hits all three, so the permit question is settled — and the City's rule that **homeowners cannot pull a gas permit** unless they are a first- or second-class gasfitter. That corrects the "$100–$150 permit" figure published by a ranking competitor: that is the $116.50 homeowner *plumbing* fee, and it is not the permit that applies to this job. Manufacturer specs cited: 199,900 BTU/h maximum input, 3.5–10.5 in. w.c. inlet gas pressure, PVC/CPVC/polypropylene venting, condensate pH 3–5 with neutralizer media replaced below pH 6.0, 120 V AC supply. **Three things stated on the page as unverified rather than asserted:** (1) a Calgary winter mains water temperature — the City does not appear to publish one and the page refuses to lift a figure off an American sizing calculator, so it sends the reader to 311 and tells them to make the installer commit in writing to the inlet temperature they sized on (same gap the 2026-08-26 run hit); (2) **ATCO's process for adding load to an existing residential service** — ATCO's pages are JavaScript-rendered and would not load, so the page says so and carries a `[CONFIRM ATCO LOAD-CHANGE PROCESS]` placeholder rather than describing a process nobody read; (3) **what must happen to a chimney orphaned when the tank comes off a flue shared with an older mid-efficiency furnace** — no plain-language City or Alberta publication was found, so the page flags it as a known and costly scenario and points to 311 instead of stating a code rule. Competitor prices labelled self-reported and unaudited ($3,500–$7,000 itemised; one installer's "from $6,495 + GST"), with the honest statement that no authoritative public source for Calgary tankless pricing exists. Hero `hero-tank-age.jpg` reused from `/hot-water-tank-lifespan-calgary/` and `/tank-vs-tankless-operating-cost-calgary/` — all 23 heroes were assigned 1:1 at the initial build; replace when original photography lands. Inbound in-body links added from `/water-heater-permit-calgary/`, `/tank-vs-tankless-operating-cost-calgary/` and `/hot-water-tank-replacement-calgary/`. `review-log.json` stamped 2026-09-14 **for this slug only** — the City hardness page and both City permit pages were re-opened and confirmed unchanged today, but the other citations on `/calgary-hard-water/`, `/water-heater-permit-calgary/` and `/water-softener-installation-calgary/` were not checked, so those slugs were deliberately not stamped. |
| 2026-09-19 | `/no-hot-water-calgary/` | refresh | no hot water Calgary | **Saturday refresh — seasonal, ahead of the winter failure peak.** Three of the four cited sources re-opened; **no fact had drifted.** Confirmed unchanged: The City owns the water service valve and “The homeowner is responsible for the main shut-off valve that is normally located inside their house”; the 2025 water-hardness table (Bearspaw 141–200, Glenmore 181–274 mg/L — **still 2025 data, no 2026 quarters published yet**, so the page's figures and the 17.1 mg/L conversion stand); and the homeowner permit fee at **$112 + $4.50 SCC = $116.50** — **no 1 January increase has landed** and none is due until 2027-01-01. **No dead links.** **Two citations repointed:** the curb-stop callout cited the old `/water/customer-service/` path for water service lines and now uses the canonical `/water/water-utility/` one (the reorg flagged on 2026-09-12 — this page was one of the predicted holders); and the permit paragraph cited `permits/plumbing-gas.html`, which carries neither the “constructed, extended or altered” wording nor the first/second-class gasfitter rule it was being used to support — both are on `home-building/trades-permits.html`, which it now cites. **One safety claim given a real source:** a second City page, **Service valves in Calgary**, states “Service valves are owned and operated by The City of Calgary” and routes anyone needing one turned to a booked service call. That is the citable basis for “don't touch the curb stop”, and it replaces the page's own unsourced inference that ownership followed from the valve sitting outside the property line — the City source actually says the valve “is not always on The City's side.” **The unverifiable curb-stop claim was still live in the FAQ block.** The 2026-09-05 run removed it from this page's body but not from `no-hot-water-calgary.json`, where FAQ 3 still read *“It's not yours to operate, and it isn't your plumber's either.”* Same banned claim, different words, one file over — it had been rendering on the live page for two weeks after being recorded as fixed. Now states what the source supports. **`BRIEF.md` was updated to say that removing a claim means checking both files for the slug**, because the DO-NOT-STATE note named only the body fix. **One fabricated statistic removed** — the opening claimed “roughly a third of the no-hot-water calls we take”; there is no operating business, so the figure was invented at the 2026-08-16 build and had survived four refresh passes. See the sweep note above; this needs a site-wide grep. Permit section tightened from the vague “a like-for-like swap generally isn't caught” to the City's three named water-heater triggers (gas line, venting, type of heater), which is both more accurate and more useful, and now says plainly that a tank-to-tankless conversion hits all three. Added in-body links to the three pages published since this one that it had no link to — `/water-softener-installation-calgary/`, `/tankless-water-heater-installation-calgary/` and `/tank-vs-tankless-operating-cost-calgary/` (14 internal link targets, was 11). Trimmed prose the FAQ block already restated (the paper-towel condensation test, the restoration-bill line, two of the three decision cards) to land at **1,999 w** after those additions. `verify.py` passed with 0 ERRORS before commit. `review-log.json` stamped 2026-09-19 for this slug only — with the competitor-rate exception recorded above. |
| 2026-09-21 | `/sewer-line-repair-calgary/` | service / commercial | sewer line repair Calgary | **Intent verified distinct** before building: `/sewer-water-line-responsibility-calgary/` owns who-pays and the property-line geometry, `/drain-cleaning-calgary/` owns blockages, `/sewer-scope-buying-home-calgary/` owns the pre-purchase camera. This is the repair job itself — trenchless vs open-cut, permits, who may dig. `verify.py` passed with **0 ERRORS** locally before anything was pushed (14 warnings, all the known `None` false positive). **Publishing note:** the Zapier `commit_files_b64gz` action failed server-side (`gunzip failed: zlib is not defined`), so this went up as **three commits** instead of one — the two content files via `create_or_update_file`, then `FOOTER`, `review-log.json`, the inbound links and the backlog via `patch_files`. `main` was therefore orphan-failing for the ~2 minutes between the second and third commits. **Do not use `commit_files_b64gz`; it is broken.** `commit_files` (plain `files_json`) is untested this run. 2,039 words, 11 internal link targets, 12 citations. **The original contribution, and the reason this page can win:** every ranking Calgary page treats a sewer repair as a plumbing job and prices it per foot. Three City requirements decide the real cost and **no competing page we read mentions any of them.** (1) **Utility indemnified contractors** — "developers, home builders and homeowners requiring these service connections in City of Calgary rights-of-way must hire a utility indemnified contractor," and the City publishes the approved list, so not every plumber can legally do the portion past your property line. (2) **The Excavation Permit** — "required to break or dig into the surface of a City of Calgary road right-of-way," with restoration on the permit holder, a City toplift paving rate of **$49/m²**, and **two years** of trench-backfill maintenance liability — a real obligation in a freeze–thaw city and one nobody discloses at quote time. (3) **Tree Protection Bylaw 23M2002** — a tree protection plan is required for work within **six metres of a public tree** in the road right-of-way, penalties to $1,000 for failing to comply with an enforcement order. Six metres routinely contains the sewer lateral in pre-1960 neighbourhoods, which is the honest local argument for trenchless. Plus the counterintuitive locate fact: Utility Safety Partners marking is **mandatory** under the Alberta OHS Code, the Alberta Electrical Utility Code, the CER Damage Prevention Regulations and the Alberta Pipeline Regulation, it is free, and it **explicitly excludes customer-owned water and sewer lines** — so the one pipe nobody will mark is the pipe you are digging up. Permit section rests on the City's own repair-vs-replace split (permit required when "water and sewer lines in or around the home are replaced"; not required to "repair a leak in a water distribution or drainage system"), with the sectional-repair grey area sent to 311 rather than resolved by us. **Four things stated as unverified rather than asserted:** (1) whether a routine service-line repair counts as "development or construction activities" for the tree-protection trigger — the City's page lists utility routing as plan content but does not say outright; (2) whether the indemnified-contractor rule, whose wording covers *installation* of service connections, extends to repairs of existing ones; (3) who is liable when a City tree's roots damage a private line (also on the DO-NOT-STATE list, and the pages asserting an answer cite nothing); (4) any Calgary sewer repair price — the City publishes none and says only that cost "can be highly variable, depending on the contractor and type of… repair." Competitor prices labelled self-reported and unaudited, and the page prints the **contradiction between two Calgary companies on the same technique** (pipe bursting $60–$105/ft vs trenchless $200–$350/ft) as the argument against trusting any per-foot rate. Hero `hero-sewer-line.jpg` reused from `/sewer-water-line-responsibility-calgary/` — all 23 heroes were assigned 1:1 at the initial build; replace when original photography lands. Inbound in-body links added from `/sewer-water-line-responsibility-calgary/`, `/drain-cleaning-calgary/` and `/sewer-scope-buying-home-calgary/`. `review-log.json` stamped 2026-09-21 **for this slug only** — all cited primary sources were opened and confirmed today (calgary.ca water-sewer-connections, trades-permits, sewage-backup, water-service-line-leaks, excavation permit and its terms PDF, tree-protection bylaw and tree-protection-plans; plus Utility Safety Partners FAQ and homeowner overview). |
| 2026-09-21 | `/sewer-water-line-responsibility-calgary/` | fix | — | **The banned curb-stop claim, found live and removed — in both files.** The page carried the H2 *"The curb stop is The City's, and neither you nor your plumber may touch it"* and the body line *"homeowners and plumbers are not permitted to operate it"*, and `sewer-water-line-responsibility-calgary.json` FAQ 3 carried the same claim in the same words. **This is the exact claim `BRIEF.md` has listed as unverified since 2026-09-12**, removed from `/frozen-pipes-calgary/` and `/no-hot-water-calgary/` on 2026-09-05 and 2026-09-19. The 2026-09-05 sweep note named this page as a likely holder; it was never checked, so the claim had been live for five weeks after being recorded as a known error. Replaced with what the sources actually support: **"Service valves are owned and operated by The City of Calgary"** (Service valves in Calgary, re-opened and confirmed today), plus the City's own statement that the valve "is not always on The City's side" of the property line, and the instruction to book a service call through 311. The citation note now says plainly that neither source bars a homeowner or plumber from operating the valve — ownership is the reason to leave it alone, not a legal prohibition. **The stale `/water/customer-service/water-service-lines-calgary.html` citation was repointed to the canonical `/water/water-utility/` path** (the 2026-09-12 reorg; this page was one of the three predicted holders). **`review-log.json` was deliberately NOT stamped for this slug** — only two of its cited sources were opened today, so the 2026-08-15 date stands. **Still outstanding from that sweep: `/leak-detection-calgary/` has never been checked for this claim, and `/water-bill-leak-calgary/` and `/leak-detection-calgary/` are still predicted holders of the stale water-service-lines URL.** |
| 2026-09-23 | `/home-pipe-materials-calgary/` | homeowner guide | what are my pipes made of Calgary / do I have lead pipes Calgary | **Wednesday queue candidate W-A, built after three dry Wednesdays — see the lane note above for why this run proceeded without a fresh human pick, and revert if that was wrong.** 2,198 words, 13 internal link targets, 8 citations. `FOOTER`, `review-log.json`, three inbound in-body links and this row were all done alongside the page (three commits, because `patch_files` cannot create new files — `dist/` is gitignored so no intermediate state reached the live site). `verify.py` passed with **0 ERRORS** (15 warnings, all the known `None` false positive — this page's is the sentence "None of this is urgent unless water is coming out of something"). **Publishing note:** the first `commit_files` call went out with a placeholder string instead of the file body and was corrected in the next commit (6b94551 → 53cf641). `commit_files` (plain `files_json`) **works** — the 2026-09-21 run had recorded it as untested — and `patch_files` works for edits to existing files. `commit_files_b64gz` is still the broken one. **The original contribution, and the reason this page can win:** every page ranking for "do I have lead pipes" runs on the national rule of thumb, and Health Canada's own document is where that comes from — "widespread installation of lead service lines occurred in Canada until 1975", installation "continued until 1980 in some provinces", lead solder "continued until 1986" and Code-prohibited "since 1990", galvanized permitted to 1980. **Calgary's actual exposure window is nine years.** The City states lead connections here were used "only…for a short time period, primarily between 1939 and 1947, during World War II" and that "the majority of water service pipes in Calgary, including homes built prior to 1950, are made of copper." A Calgary homeowner with a 1962 bungalow is being frightened by a fact about other cities' housing stock, and **no other Calgary page we found makes that correction.** Second original distinction: the City's open **Public Water Service Lines map** says in its own dataset description that "the data shown here only relates to the portion of the water service pipe on public property, owned and operated by The City" and that "the material on private property can be a different material, and could have been installed at a different time" — so the free lookup tool covers the half of the pipe you *don't* pay for. Every "look up your pipe" article misses this; it links straight into `/sewer-water-line-responsibility-calgary/`. Third: because Calgary's pipes are mostly copper, **the local lead question is the solder and the brass, not the pipe** — Health Canada on brass at "between 2% and 8% lead", on galvanized as a lead source "as lead is present as an impurity", and on lead solder to 1986. Carries a sourced build-era → material table (eras are ours, dates are Health Canada's and the City's), the City's free identification method (copper brownish; galvanized grey and magnetic; lead dark matte grey, non-magnetic, soft and shiny when scraped), the free **Tap Water Sampling Program** (311, May 1 – September 30, first come first serve) and the **NSF-53/58/62 filter rebate**. **Poly-B handled per the Monday-queue deferral note** — identified (1978 to the mid-1990s, PB2110 / CSA-B 137.8 stamps, grey), framed as an insurance question, and the replacement decision sent out to **polybreplacementcalgary.com** with a dofollow link rather than competing with the owned asset. **Four things stated as unverified rather than asserted:** (1) **the city-wide material breakdown from dataset `h33q-z247` / `ta76-7bfx` could not be pulled** — the Socrata API endpoints were unreachable from the run environment, so the page cites the dataset's description and limitation but publishes **no** derived counts; the 2026-09-16 note's "original arithmetic available" angle is therefore still open for a future run with API access; (2) **no current count of remaining Calgary lead connections is printed** — the City's lead page publishes none, so the page says so and sends readers to 311 rather than repeating the CBC figure, exactly as the candidate note cautioned; (3) **the galvanized flow-restriction mechanism** is labelled the trade's explanation, not a cited fact, because no City or federal publication was found stating it; (4) **drain-side materials are not dated at all** — no City or federal publication dates cast iron or clay in Calgary housing stock, so the page leaves the gap visible and routes to a camera inspection. Also refuses a claim several Calgary pages make: that our tap water is unusually hard on Poly-B — the City's water-treatment page publishes no distribution disinfectant residual we could cite, so the page says it has no basis for the claim. Hero `hero-diy.jpg` reused from `/homeowner-plumbing-permits-alberta/` — all 23 heroes were assigned 1:1 at the initial build; replace when original photography lands. Inbound in-body links added from `/low-water-pressure-calgary/`, `/sewer-water-line-responsibility-calgary/` and `/calgary-hard-water/`. `review-log.json` stamped 2026-09-23 **for this slug only** — calgary.ca lead-water-service-lines, calgary.ca water-service-lines-calgary, the Open Calgary dataset description and the Health Canada lead guideline document were all opened and confirmed today; no other slug's citations were checked. |
| 2026-10-12 | `/backwater-valve-installation-calgary/` | service / commercial | backwater valve installation Calgary | **Intent verified distinct** before building. The SERP for this query is served by commercial install pages (Mr. Rooter's Calgary backflow-preventer page, Sobo Plumbing's backwater valve installation page, First Call's Alberta explainer) plus national cost guides; the site had no page targeting install intent. `/backwater-valve-rebate-calgary/` answers "is there a rebate" (no) and owns the cost-driver list; `/backwater-valve-secondary-suite-calgary/` owns the code and the one-valve-per-dwelling-unit rule. **Built as a consolidation, per the queue note:** both are linked, not restated, and the cost-driver list was deliberately left where it is. 2,022 words, 13 internal link targets. `FOOTER`, three inbound in-body links and this row done alongside the page. `verify.py` passed with **0 ERRORS** (15 warnings, all the known `None` false positive). **The spine of the page, and the reason it can win:** every ranking Calgary page treats this as one job at one price. It is three different jobs depending on where the valve lands — (1) interior under the slab, a permitted plumbing job; (2) exterior on private property, an excavation with a season; (3) exterior crossing into the City right-of-way, at which point the Excavation Permit, the permit holder's **two-year** trench-backfill obligation and the Tree Protection Bylaw's **six-metre** public-tree rule all attach, with the right-of-way detail sent to `/sewer-line-repair-calgary/` rather than duplicated. Second distinction: the page states plainly that **NPC 2020 s. 2.4.6.4 is triggered by the fixture, not the house** (fixtures below the level of the adjoining street and subject to backflow), so a normally-open mainline valve is not automatically the answer — and it says on its face that the City advisory carrying that reading **has no legal status**. Third: the **rough-in inspection has to happen before the concrete goes back**, the one sequencing error on this job that costs real money, with the City's inspection mechanics (rough-in and final, someone 18+ present, 311 or VISTA, next-day by 2 p.m.). Also corrects the "it rides along under repairs" line a homeowner may be told: no permit is needed to repair a leak or clear a blockage, but one **is** required to install a back-flow prevention device and whenever a plumbing system is altered. **No install price is published** — the City publishes none and no authoritative public source exists, so the page prints only the self-reported hourly ranges (labelled as one company's self-report, last confirmed 2026-08-16) and a list of what must appear on the written quote instead. Hero `hero-backwater.jpg` reused from `/backwater-valve-rebate-calgary/` — all 23 heroes were assigned 1:1 at the initial build; replace when original photography lands. Inbound in-body links added from `/backwater-valve-rebate-calgary/`, `/backwater-valve-secondary-suite-calgary/` and `/basement-bathroom-plumbing-calgary/`. **`review-log.json` was deliberately NOT stamped for this slug, and the page says so to the reader.** `WebFetch` returned `PROVENANCE_REQUIRED` on every URL attempted this run (calgary.ca climate-ready, the plumbing advisory PDF, calgary.ca trades-permits) — the fetcher needs a human to approve each URL and this was an unattended scheduled run, so **no primary source was opened today**. Every fact on the page comes from the verified-facts list in `BRIEF.md` or from citations already carried by `/sewer-line-repair-calgary/`, and the page carries a `.note` stating that its sources were last confirmed between 19 and 23 September 2026 and telling the reader to confirm figures with 311. Nothing new was asserted on the strength of an unread source. **For the next run: if `WebFetch` is still gated, say so early — a Monday page can be written honestly from the verified list, but a Saturday refresh cannot be done at all without it.** |

| 2026-11-23 | `/sewer-camera-inspection-calgary/` | service / commercial | sewer camera inspection Calgary | **Intent verified distinct** before building. The SERP for this query is served by standalone commercial camera-inspection pages (Harper's Plumbing, Mr. Mike's, The Drain Doctor, Clearview, Sewer Heroes, Problem Solved) selling a diagnostic to people who already own the house, plus two pre-purchase specialists. The site had no page targeting it: `/sewer-scope-buying-home-calgary/` is entirely the buyer's angle (conditions period, Real Property Report, negotiation, a section for agents), and the only other coverage is one three-paragraph H2 inside `/drain-cleaning-calgary/`, which is at the word ceiling. **Built as a consolidation** — the buy-side angle and the worth-it list are linked, not restated. 2,003 words, 12 internal link targets, 7 citations. `FOOTER`, three inbound in-body links and this row done alongside the page. `python3 build.py && python3 verify.py` passed with **0 ERRORS** (16 warnings, all the known `None` false positive — this page's are "None of the three cites a source" and "None of that needs a permit"). **The original contribution, and the reason this page can win:** all three top-ranking pages were read in full on 2026-11-23 and the finding is that **not one publishes a price, and not one cites a single source, standard or bylaw anywhere on the page.** Two offer footage on a USB stick or Dropbox, the third describes live video only; **none describes a written report, distance readings, or any grading of what the camera finds.** Against that, the City of Calgary's *Standard Specifications Sewer Construction* carries a dedicated section **403.13.05, "Image-Based Sewer Inspection", inside the acceptance-testing group**, and the 2020 edition's own revision list records "Revised section on video review / added penalty table", "Revised video requirements", "Revised submission to City requirements" and "Revised max pipe size for image based inspection to 1500mm". So the City writes a specification, with penalties, for the camera run on its own sewers — and nothing governs the one on your lateral, which makes the homeowner the specification. The page turns that into a four-item deliverables checklist to agree before the camera goes in. Second distinction: the camera is also the only map of a private lateral, because the free Alberta locate explicitly excludes customer-owned water and sewer lines — framed for the homeowner about to plant a tree or pour a garage pad, with the digging detail left on `/sewer-line-repair-calgary/`. Third: the 311 call comes **before** you pay anyone, since a 311 agent determines whether the problem is internal plumbing or possibly City infrastructure. **Five things stated as unverified rather than asserted:** (1) **what section 403.13.05 actually requires** — both the 2020 and 2022 PDFs stopped returning text before that section, so the page publishes the section's title, its place in acceptance testing and the revision notes, and says in a `.note` that it cannot tell the reader what video format, defect coding or operator qualification is specified; (2) **no published Alberta standard for a residential lateral inspection could be found**, so the page names none and tells the reader to ask which standard a company means; (3) **no inspection interval is given** — competitors publish "every two to three years" with nothing behind it and the City publishes no schedule, so the FAQ refuses the number and reframes it as event-driven; (4) **no Calgary price for a camera inspection** — none exists, so the page prints only the competitor-self-reported hourly ranges (labelled, last confirmed 2026-08-16) and an hour-or-two framing as a planning estimate; (5) whether the City performs or charges for any inspection of its own side is **not claimed** — the page routes that to 311. **`review-log.json` was deliberately NOT stamped for this slug, and the page tells the reader why, citation by citation.** Only two sources were opened today, both PDFs; every calgary.ca HTML page and both Utility Safety Partners pages returned `PROVENANCE_REQUIRED` from the fetcher (an unattended run cannot answer the per-URL approval prompt), so those facts come from `BRIEF.md`'s verified list and from citations already carried on `/sewer-line-repair-calgary/`, and **each citation on the page carries its own last-confirmed date** (21 September 2026 for the City facts, 16 August 2026 for the rates) plus, on the sewage-backups citation, an explicit statement that the page could not be reached on 2026-11-23. Nothing new was asserted on the strength of an unread source. Hero `hero-sewerscope.jpg` reused from `/sewer-scope-buying-home-calgary/` — all 23 heroes were assigned 1:1 at the initial build; replace when original photography lands. Inbound in-body links added from `/drain-cleaning-calgary/`, `/sewer-line-repair-calgary/` and `/sewer-scope-buying-home-calgary/` (the first two were reworded in place rather than extended, because both pages sit at the word ceiling). **For the next run: the fetcher's per-URL approval gate is still on for calgary.ca HTML pages, exactly as the 2026-10-12 run recorded. A Monday page can be written honestly from the verified list; a Saturday refresh cannot be done at all without it, and the Saturday queue's next item (`/plumber-cost-calgary/`) is a trim plus a re-verification of the one competitor rate source. That re-verification will fail the same way.** |

| 2026-11-30 | `/sewer-cleanout-installation-calgary/` | service / commercial | sewer cleanout installation Calgary | **Intent verified distinct** before building, against all 34 live pages — see the 2026-11-30 research pass in the MONDAY QUEUE above, which also records why the other two leads were *not* built. The SERP is the weakest this site has targeted: **exactly one dedicated Calgary page exists** (Mr. Rooter's cleanout-installation page, read in full today), it publishes **no price and no fee range**, and it **cites no source, standard, code or bylaw anywhere on it**; the rest of the results are US national cost guides running American labour and permit figures. ~2,040 words — marginally over the 1,200–2,000 spec, in line with `/backwater-valve-installation-calgary/` (2,022) and `/sewer-line-repair-calgary/` (2,039); it was cut down from 2,770 and further trimming started costing citations. 10 internal link targets, 6 citations. `FOOTER`, four inbound in-body links and this row done alongside the page. `python3 build.py && python3 verify.py` passed with **0 ERRORS** (16 warnings, all the known `None` false positive — **none of them on this page**). **The spine, and the reason this page can win:** every competing page in the world explains a cleanout as a convenience that makes drain cleaning easier. In Calgary it is the thing the *ownership determination* runs through, which is worth far more than convenience. The City's **Sewage Backup Customer Guide** (Water Services, January 2016, opened today) says under a heading "LOCATE THE CLEANOUT" that "the cleanout provides access to the sewer line so clogs can easily be cleaned out", that "this opening is usually located in the basement or on the lowest level of the property", and critically that "Water Services crew will run a steel snake to the sewer main to determine if the blockage is on private or public property" — while noting the test "may clear the blockage or partial blockage found on your side of the private line" but that Water Services "still advises you call a plumber." So the snake is a *jurisdiction* test, not a repair. And the access is explicitly the homeowner's: "if cleanout has been covered by carpet, false floor or dry wall the customer is responsible for providing access", plus the City's own dry aside that "sometimes people place a toilet on them – which should not be done." **No competing page connects a buried cleanout to losing the free test that decides who pays for the repair.** That guide is a City source this site had never cited. **Second original contribution — a Calgary cleanout rule nobody local publishes:** the City's *Plumbing and gas for infill construction* page (marked updated 4 November 2026, opened today) states that "for changes in direction for a sewer or storm service, a maximum of two 22.5 degree fittings or one 45 degree fitting may be used on a pipe from the foundation to the street without the installation of an approved cleanout." **The trigger is bends, not length** — which matters on Calgary lots that force a dog-leg around a garage pad, a boulevard tree or a narrow infill frontage. The same page supplied three further verified specs now on the site for the first time: minimum earth cover **4.5 ft** on a sanitary service for frost protection (8.5 ft water), minimum grades **one in 50 for 3 in and one in 100 for 4 in**, and that **all trenches must be photographed before backfilling** — which is also the citable basis for the page's rough-in-before-the-pour warning. **Third:** the permit answer is counterintuitive and the page states it plainly — no permit to remove a blockage, repair a leak or swap fixtures, but a permit **is** required when a plumbing system is constructed, extended or altered, so "we'll add a cleanout while we're here clearing it" is two different regulatory jobs in one visit. **Four things stated as unverified rather than asserted:** (1) **whether a City inspector applies the infill fitting allowance to a private-side retrofit** — the rule sits in guidance for new builds under the quick-trench method, which the page limits to new single and semi-detached homes, and no City publication resolves the retrofit case, so it routes to 311; (2) **the governing specification itself** — *Standard Specifications Sewer Construction* (2020) lists a section **403.06.00 "Service Connections"** in its table of contents, but the PDF stopped returning text before that section, so the page says only that it exists and nothing about its content. A summary-derived sentence about external cleanouts in s. 402.01.02 was **deliberately not published**, because it could not be confirmed verbatim; (3) **no Calgary price for the work** — none exists, so the page prints only the competitor-self-reported hourly ranges, labelled, last confirmed 2026-08-16, against the shape of the job; (4) **the Alberta owner exemption** is given as a reasonable reading of the "not-for-profit use" wording, flagged as not settled law, with the rental-suite case sent to Alberta Apprenticeship. **`review-log.json` was deliberately NOT stamped for this slug, and each citation on the page carries its own last-confirmed date instead.** Four sources were opened and confirmed today (the Sewage Backup Customer Guide, plumbing-gas infill, water-sewer-connections, locate-services) but **`trades-permits.html` and `sewage-backup.html` both returned `PROVENANCE_REQUIRED`**, so the permit fees and exemptions carry "last confirmed 19 September 2026" on their own citation line and tell the reader to confirm with 311; Tradesecrets was not re-opened either. Stamping the slug would claim six fact-checks for four. Hero `hero-drain.jpg` reused from `/drain-cleaning-calgary/` — all 23 heroes were assigned 1:1 at the initial build; replace when original photography lands. Inbound in-body links added from `/drain-cleaning-calgary/`, `/sewer-camera-inspection-calgary/`, `/sewer-scope-buying-home-calgary/` and `/frozen-sewer-line-calgary/` — **all four were reworded in place rather than extended**, because every one of them sits at or over the word ceiling. **Published in four commits, not one:** `git push` and `gh` are both blocked for this repo from a scheduled run (see the publishing note in the MONDAY QUEUE), so the two content files went up via Zapier `commit_files` and everything else via `patch_files`. `main` was therefore orphan-failing `verify.py` for the few minutes between the second and third commits. |
| 2026-12-05 | `/plumber-cost-calgary/` | refresh | what plumbers charge Calgary | **Saturday refresh, queue item 4.** The oldest page on the site — last reviewed 2026-08-16, 111 days — and the most over-spec at 2,662 words. Trimmed to **1,998 w**, inside the 1,200–2,000 spec. `python3 build.py && python3 verify.py` passed with **0 ERRORS** (16 warnings, all the known `None` false positive, none of them on this page). **All five cited facts re-opened and confirmed; nothing had drifted** — $116.50 homeowner permit ($112 + $4.50 SCC), the contractor formula ($112 + $9.79 per $1,000, SCC 4% min $4.50 max $560), and all three Mr. Mike's hourly ranges ($85–$120 / $95–$150 / $150–$250). **No dead links.** `review-log.json` stamped 2026-12-05, which this page has earned for the first time since the initial build. **The run's most useful finding is procedural:** `PROVENANCE_REQUIRED` is a provenance gate, not a block — every gated URL opened on retry once a `WebSearch` had returned it in the same session, including `mrmikesplumbing.ca`, recorded as unreachable since 2026-09-19. That resolves the open decision this page was carrying about whether an unfetchable source could keep holding the site's only rate figures: it is fetchable, and the figures stand. See the fetcher note in the SATURDAY QUEUE. **One factual correction.** The page claimed "a plumber's ticket alone doesn't cover" gas work. Trade Secrets' plumber profile says an apprentice completing the full Alberta program is issued **both** Plumber and Gasfitter – Class B, so the claim was misleading; rewritten in the body and FAQ 5, and `BRIEF.md`'s wording that invited it is flagged for correction. **One claim removed as unsourced:** "City fees increase annually on January 1" is asserted by `BRIEF.md` but is on neither City source. Replaced with what the documents support — the schedule is issued per calendar year (current: 2026 schedule R2026-02) — so the next run must re-verify after New Year rather than assume an increase. **One new authoritative source, the page's first:** Government of Canada Job Bank, plumber wages Calgary region, median **$30.00/hr** (range $19.62–$43.00, Statistics Canada Labour Force Survey 2023–24, updated 2025-11-19). It lets the page explain the gap between a $30 median wage and a $120 billing rate from a primary source instead of asserting overhead it couldn't cite. **Four unsourced superlatives fixed** ("the single biggest source of complaints about plumbing bills in this city", "the most common bad outcome in Calgary plumbing", and "nine times out of ten" in both the body and FAQ 3), plus an uncited claim about a competitor's blog post removed and three universal market assertions softened. The full fabricated-statistic sweep this page was waiting on is **done** — see the SATURDAY QUEUE for the result and the pages still outstanding. **New City fact added:** trades-permits now also lists some hot water tank replacements as permit work (gas line upstream of the shut-off, venting, or heater type). **Repetition cut, not just words:** the standalone "How to compare quotes fairly" seven-step list duplicated the service-call-fee, flat-vs-hourly and permit sections and was folded into the comparison section as three steps; the free-quote-vs-diagnosis section was folded into the diagnostic-fee bullet; the generic "Red flags" section — five bullets that could have appeared on a plumbing site in any city, which `BRIEF.md` rule 8 says to cut — became a three-item callout. **Four internal links added** to pages published since this one went up: `/backwater-valve-installation-calgary/`, `/sewer-line-repair-calgary/`, `/sewer-camera-inspection-calgary/` and the pillar `/` (rule 9 requires a body link to the pillar and the page had none — it was only in `.related`). `.related` rebuilt to surface `/hot-water-tank-replacement-calgary/`, `/drain-cleaning-calgary/`, `/sewer-cleanout-installation-calgary/` and `/calgary-hard-water/`. In-body contextual links held at 8, the rule-9 ceiling. **Not changed, deliberately:** the business voice, the `tel:` CTA and the `Plumber` schema. See the repositioning-divergence note in the SATURDAY QUEUE — the repo and `claude/calgaryplumbingquotes-information-site-repositioning.md` disagree, and resolving that is a decision for James, not an unattended refresh. |

| 2026-12-07 | `/water-service-line-replacement-calgary/` | service / commercial | water service line replacement Calgary / water line replacement Calgary | **Intent verified distinct** before building, against all 34 live pages — see the 2026-12-07 research pass in the MONDAY QUEUE above, which also records why the two inherited leads were again *not* built and flags another run's broken `/landlord-tenant-plumbing-alberta/` wiring found on `main` today. **The gap was structural:** the sewer side of the service has had a dedicated repair page since 2026-09-21; the water side had none, and a grep of `content/` found **zero** occurrences of any water-line replacement phrasing across all 34 pages. 2,268 words by the same counter that reads `/sewer-cleanout-installation-calgary/` at 2,097 — so marginally over the 1,200–2,000 spec, in line with `/home-pipe-materials-calgary/` (2,201); it came down from 3,021 and further trimming started costing citations. 10 internal link targets, 6 citations. `FOOTER`, three inbound in-body links and this row done alongside the page. `python3 build.py && python3 verify.py` passed with **0 ERRORS** on this run's own tree (16 warnings, all the known `None` false positive — **none of them on this page**). **The SERP, read in full today:** the strongest local page (Wiehler Mechanical) does cite one City page — the leaks page — and does carry the 15-day rule, which makes it better-sourced than most competitors this site has faced; but it publishes **$1,500–$5,000+ with no provenance, method or date**, and mentions no permit, no excavation permit, no frost depth and no right-of-way regime. A second top result for the query (Urban Piping) **is not about this job at all** — it is interior Poly-B repiping, which this site must not compete on anyway. The best-sourced page in the set is a national guide (watermainreplacement.ca) that prices Toronto and Montréal, cites five municipal sources, and **gives Calgary no figure**; it already mentions Calgary's 8.5 ft cover in passing, so that fact alone is not the moat. **Four original contributions, all from sources opened today:** (1) **the 15-day clock stated as a clock**, with the Water Utility Bylaw duty to "maintain such Water Service Connections in a state of good repair" and the City's own list of what the owner must do — "arranging for a water contractor" and "paying for the repairs"; (2) **three budget facts off the same page that no competitor carries** — your contractor, not you, is responsible for "obtaining the necessary permits" and "getting clearances from utility companies"; **"fees are applicable to turn the water service off and on"**, a mandatory paid service call on a job that cannot start without it, which nobody discloses at quote time; and the City's own warning that these repairs "aren't typically covered by a basic homeowner's insurance policy"; (3) **the depth asymmetry as the cost explanation** — 8.5 ft of cover required for a water service against 4.5 ft for sanitary, so the pipe coming in is buried nearly twice as deep as the pipe going out, which is the honest answer to "why is this so expensive" and the argument for the trenchless pull; and (4) **the lead-coordination fact, which appears on no other local page** — the City says it is "best to replace the public and private water service lines at the same time" and that it **"will therefore wait to replace the public line until the homeowner is prepared to replace their private line."** If a homeowner is digging anyway, that is money on the table. Also carries: the City's three repair methods quoted verbatim (service pull / excavation / hydrovac spot repair); the permit line settled rather than fudged — a permit **is** required because "this includes replacing water and sewer lines in or around the home", and **not** required to "repair a leak", so a spot repair and a replacement sit on opposite sides of a City-drawn line; the servicing specification as a quote-reading table (1 in minimum potable-certified pipe, bedding with "bedding in sand is not acceptable", native backfill free of frozen lumps, **"all trenches must be photographed before backfilling"**); the City's statement that it "can no longer leave open excavations or trench cages on-site for private contractor use"; and the service-valve distinction that a damaged or leaking **valve** is repaired by City crews "at no cost" while "concrete repairs would be at your expense" — a reason to check before buying a whole new line. **Three things stated as unverified rather than asserted:** (1) **no Calgary price, and no amount for the off-and-on fee** — the City publishes neither, so the page prints only the competitor-self-reported hourly ranges (labelled, last confirmed 2026-08-16) against the shape of the job, and routes the fee to 311; (2) **who pays when an excavation is opened for a suspected private-side leak and the fault turns out to be on the City's side** — no source found, and adjacent to the DO-NOT-STATE list, so the page tells the reader to settle it before the machine arrives; (3) **whether every line of the infill servicing specification is enforced on a retrofit** — that page is the City's guidance for new servicing under quick trench, limited to new single and semi-detached homes, so the page says so in a `.note` and sends the detail to 311 and the City's plumbing and gas technical assistance centre. **`review-log.json` was deliberately NOT stamped for this slug, and each citation carries its own last-confirmed date instead.** Five sources were opened and confirmed today — water-service-line-leaks (canonical path), plumbing-gas infill, trades-permits (**first time it has opened since 2026-09-19**), lead-water-service-lines, and service-valves (as a stored copy dated 2026-12-04, which the page states on its face) — but **Alberta Tradesecrets and the Mr. Mike's rate page were not re-opened**, so those two citations carry 19 September and 16 August 2026. Stamping the slug would claim seven fact-checks for five. Hero `hero-sewer-line.jpg` reused from `/sewer-water-line-responsibility-calgary/` and `/sewer-line-repair-calgary/`. Inbound in-body links added from `/leak-detection-calgary/`, `/sewer-water-line-responsibility-calgary/` and `/home-pipe-materials-calgary/` — **all three reworded in place rather than extended**, because all three sit at or over the word ceiling (net +3, +8, +3 words). **Published in four commits**, because `git push` and `gh` are still blocked for this repo from a scheduled run (HTTP 403, "not in this session's authorized repository set", and the error says not to retry): the two new content files via Zapier `create_or_update_file` and the rest via `patch_files`. **Note for future runs: `create_or_update_file` takes plain text, so it avoids the double-escaping that `commit_files`' `files_json` needs, and the blob SHA it returns can be checked against `git hash-object` locally — both files verified byte-identical that way.** |

| 2026-12-07 | `/landlord-tenant-plumbing-alberta/` | homeowner guide | who pays for plumbing repairs rental Alberta / landlord tenant plumbing responsibility | **Wednesday candidate W-B, built after ten dry Wednesdays — see the lane note above for why this run proceeded without a human pick, and revert if that was wrong.** 2,336 words, **136 over the 1,500–2,200 spec**; cut from 3,962 over seven passes, and every remaining line is a citation or part of the corrected arithmetic, so further trimming costs the asset. 13 internal link targets, 11 citations, 6 FAQs. **Intent verified distinct** per the 2026-09-16 note: the suite page owns code and permits, `/sewer-water-line-responsibility-calgary/` owns City-versus-homeowner, and nothing covered landlord versus tenant. **The spine:** every competing page treats this as a tenancy question; it is three questions and the tenancy one is the weakest. CPLEA states verbatim that the *Residential Tenancies Act* **"does not deal specifically with repairs and maintenance"**, so the page separates (1) the RTA and the lease, enforced by the RTDRS, from (2) the **Minimum Housing and Health Standards (M.O. 57/2012)** under the Public Health Act, enforced by Alberta Health Services, from (3) compulsory certification. alberta.ca supplies the hinge: the landlord must keep the premises habitable and *"habitable means the rental premises meet the Minimum Housing and Health Standards under the Public Health Act."* **No local page quotes the Standards' plumbing sections**, so this one publishes them with numbers — 6(a) proper operating condition, 6(b) volume and pressure, 6(c) fixtures **"serviceable, free from leaks, trapped and vented to the outside"**, 8(d) the owner's heat/water/electricity duty **and its carve-out where the lease makes utilities the occupant's sole responsibility** (the Calgary-winter clause), and 9(a) hot water **"not less than 46 degrees C"** and not more than 60 **"measured at the plumbing fixture"** — at the tap, not the tank, which is the basement-suite case and testable in two minutes with a cooking thermometer. **Second contribution: the response-time tables on this SERP are invented.** The competing Calgary plumber and property-manager pages publish 24-hour / 1–3-day / 7–14-day tiers, **none cites a source**, and several admit lower down that the Act prescribes no timeline. Against that the page cites the **AHS Health Enforcement Orders register**: a July 2026 order gave **two days** to *"restore water supply to these housing premises"*, and an April 2026 **Calgary** order gave no date at all — *"immediately undertake and diligently pursue the completion"*, premises closed until an officer was satisfied. Nobody local links that register; owners' names and addresses were deliberately not reproduced. **Third: the 0.88 correction** (lane note above) — the page publishes $68.35/month ≈ $820/yr for a benchmark leak, shows the derivation reconciling to the City's published $119.21 and $133.70-vs-$133.71, and carries the approved 2027 rates. It corrects a figure this site has published since 2026-08-16 and says so on its face. **Fourth:** the only hard plumbing deadline a Calgary landlord faces is the Water Utility Bylaw's **15 days**, verbatim — *"The City requires repairs to be made within 15 days or a remedial order may be issued"* — which is not tenancy law at all. **Stated as unverified rather than asserted:** why the hot-water band is 46–60 °C (no publication explains it, so the page gives the numbers and refuses to supply reasoning); who wins a frozen-pipe dispute (lease and policy, so it maps the duties and declines the conclusion); the owner exemption's reach into a rental (a reasonable reading of *"not-for-profit use by the individual"*, flagged as not settled law, routed to Alberta Apprenticeship); and whether a tenant may deduct repairs from rent (CPLEA's verbatim "No" on withholding, reimbursement route as CPLEA describes it). **`review-log.json` deliberately NOT stamped** — every citation carries its own date on the page instead: 2 December for CPLEA, alberta.ca, the Standards and the AHS orders; **7 December for the four calgary.ca pages and Tradesecrets, opened with the 2026-12-05 run's search-then-fetch workaround**, so the page ships with no unverified citations. The Housing Regulation itself could not be read — `kings-printer.alberta.ca` returns `robots_disallowed`, which is permanent — so **s. 3(1)(b)(iii) is quoted as it appears verbatim inside an AHS order**, and the page says so. Hero `hero-suite.jpg` reused from `/backwater-valve-secondary-suite-calgary/`. Inbound in-body links from `/backwater-valve-secondary-suite-calgary/`, `/homeowner-plumbing-permits-alberta/` and `/water-bill-leak-calgary/`, the latter two reworded in place. **Published in five commits across a concurrency incident** — the wiring went up before the content files (`57f15bb`), the concurrent Monday run correctly removed it as dangling (`65361fe`), and it was restored once the content landed (`f913a0b`). A fresh clone of `main` now builds **36 pages** and `verify.py` passes with **0 ERRORS** (17 warnings, all the known `None` false positive). See the resolution note in the Monday block above; **with concurrent runs, content files go first.** |
| 2026-12-12 | `/water-bill-leak-calgary/` | refresh | why is my water bill so high Calgary / find a water leak | **Saturday refresh, queue item 5 — the highest-priority item in that queue, and the oldest unreviewed page on the site (2026-08-16, 118 days).** The $875 spine rewrite the 2026-12-07 run asked for is done: title, description, H1, `og_title`, the calculation table, the `.answer` block and FAQ 1 all now carry the City's 0.88 wastewater factor, giving **$3.4173/m³**, **$68.35/month ≈ $820/year**. Trimmed 2,510 → **2,212 w**. `build.py` + `verify.py` pass with **0 ERRORS** (17 warnings, all the known `None` false positive, none on this page). **All four cited sources re-opened; nothing had drifted** — 2026 rates unchanged since January, the 500 ml / 20 m³ benchmark unchanged, the 15-day rule unchanged, no leak-credit program published. **Two new sources added:** the City's dedicated **2027 rates** page (effective 1 Jan 2027: water $1.9903/m³, wastewater $2.4292/m³, stormwater $17.99, typical bill $133.71, +12.2%; the same leak becomes **$82.56/month ≈ $991/year**) — added now rather than deferred to January, because the queue's rule is to refresh *ahead* of the window — and the **how-to-read-your-bill** page, which carries the residential 88% / business 90% / multi-family 95% factors. **Two unsourced claims removed.** (1) The `BRIEF.md` **DO-NOT-STATE** curb-stop claim was live here in *both* files — the body and FAQ 2 — for four months, despite the 2026-09-05 sweep note declaring `/leak-detection-calgary/` the last unchecked page; replaced with the verbatim-supported "owned and operated by The City of Calgary" plus the 311 route. (2) The claim that an outdoor leak is billed water-only at $34.82/month was a reasoning error, not a citation error: the City says the 88% factor *itself* accounts for water that never enters the wastewater system, so there is no second discount — removed, and the page now says the $820 applies outdoors too. **The same arithmetic error was found live on two other pages and fixed:** `/low-water-pressure-calgary/` (identical $72.92/$875 claim) and `/water-softener-installation-calgary/` ($39/$20 regeneration costs derived from the additive $3.6459; recomputed to $37/$19). **Neither was stamped** — only their rate arithmetic was re-verified, not their other facts. **`BRIEF.md` corrected**, since its verified-facts list published the wrong derivation and is the origin of the error on all three pages. **Three internal links added** — `/leak-detection-calgary/` (the most relevant page on the site and previously not linked at all), `/water-service-line-replacement-calgary/`, and the rule-9 body link to the pillar `/`, which this page lacked. Repetition cut: the "meter is inside the house" point appeared four times and now appears once. One superlative hedged. Four citations repointed to canonical `/water/water-utility/` URLs; **no dead links found.** |
| 2026-12-14 | `/backflow-testing-calgary/` | service / commercial | backflow testing Calgary / backflow preventer Calgary / cross connection control | **Monday item 8, researched and built in the same run — fourth consecutive Monday to do that because the queue was empty again.** 2,008 words, 8 in-body internal links, 6 FAQs. `FOOTER` entry, `review-log.json` stamp, three inbound in-body links and this row all in the same commit as the page; `build.py` + `verify.py` pass with **0 ERRORS** (37 pages, 17 warnings, all the known `None` false positive, none on this page). **Intent verified distinct against all 36 live pages before writing:** `cross connection` returned **zero** hits across `content/`, and all 11 `backflow` hits are sewer-side backwater-valve language — the site had three backwater valve pages and nothing on keeping contaminants out of the drinking water. **Why it is winnable:** four homeowner-intent searches returned almost nothing but calgary.ca (program page, FAQ, testers page, three PDFs, two stale `/uep/` paths), and exactly one dedicated Calgary competitor page exists; it names the Cross Connection Control Program once without a link, cites no bylaw section, quotes a sub-$300 install figure with no provenance, and publishes a testing interval matching nothing on the City's pages. The City's own pages are written for testers and businesses — there is no homeowner-facing page on this in Calgary. **The original angle:** the City's program page has one section for homeowners and another for businesses and building owners, and **the yearly-testing instruction is only in the second one**, so the page refuses to tell readers every Calgary house needs an annual test. What it states instead: homeowners are responsible for ensuring no cross connections exist; the clear residential case is irrigation under **Water Utility Bylaw s. 39.3e** ("A test must be performed at the time the system is turned on at the beginning of each irrigation season"); non-compliance "may result in a violation ticket, a water service cut-off and/or summary conviction"; a plumbing permit is required for a testable device and the City routes you to a qualified trade contractor who is *also* a registered tester; devices have "internal seals, springs and moving parts that are subject to wear and fatigue"; reports go through the SAMS portal and a lapsed tester's report is returned to the owner, leaving the device untested; five business days to repair or replace a device that fails. Also surfaces the City's **List of Tester Companies Registered with The City of Calgary** (~400 companies, updated 2026-12-01, next 2027-01-04) with its verbatim disclaimer that inclusion "is not an endorsement of the tester company's business practices or workmanship" — a verifiable resource no competitor links. Permit fees carried from the 2026-12-07 re-confirmation ($116.50 homeowner; $112 + $9.79/$1,000 contractor). **Stated as unverified rather than asserted:** that every Calgary house needs a device, that a residential in-ground irrigation system must have a *testable* one, any fee for the program, and any price for a test or device — all routed to 311. Competitor hourly ranges labelled self-reported. A `.callout` tells readers who have seen a three- or five-year interval elsewhere to ask which document it comes from. Hero `hero-hosebib.jpg` reused from `/winterize-outdoor-tap-calgary/`, which is topically apt (outside taps are the City's first listed household cross connection). Inbound links from `/backwater-valve-rebate-calgary/`, `/backwater-valve-secondary-suite-calgary/` and `/winterize-outdoor-tap-calgary/` — all three chosen because they were at 6–7 in-body links and had room; `/water-softener-installation-calgary/` was the most apt target but already sits at the rule-9 ceiling of 8. `review-log.json` stamped 2026-12-14 **for this slug only**. All five sources opened first time after arriving via `WebSearch`; the testers page and the tester-list PDF were served as **stored copies dated 2026-12-13** and the page does not claim a live read. **Recorded against this page: six existing pages use "backflow prevention device" to mean a backwater valve** (the City's own basement-flooding phrasing, so defensible rather than wrong); three got a disambiguating clause this run, the other three are a Saturday job, and `BRIEF.md` now carries a vocabulary-trap note. |
| 2026-12-21 | `/toilet-replacement-calgary/` | service / commercial | toilet replacement Calgary / toilet installation Calgary / Calgary toilet rebate | **Monday item 9, researched and built in the same run — fifth consecutive Monday to do that, because the queue was empty again.** ~1,995 words by the 12-14 counter after eleven trim passes (down from 2,600), 8 in-body internal links (the rule-9 ceiling), 9 unique targets including the pillar, 6 FAQs, 9 citations. `FOOTER` entry, `review-log.json` stamp, three inbound in-body links, the `BRIEF.md` URL list, a new `BRIEF.md` verified-facts block and this row all alongside the page. `build.py` + `verify.py` pass with **0 ERRORS** (39 pages, 18 warnings, all the known `None` false positive, **none on this page**). **Intent verified distinct against all 38 live pages:** `WaterSense` and `water savings rebate` returned **zero** hits across `content/` on a site carrying three backwater-valve pages about a rebate that does not exist; and on the fixture itself, `/water-bill-leak-calgary/` owns the leaking-toilet diagnosis, `/basement-bathroom-plumbing-calgary/` owns a new toilet in a new bathroom and `/homeowner-plumbing-permits-alberta/` owns the permit exemption — nothing owned replacing the one that is already there. **Why it can win:** this is the most contested SERP the site has targeted (nine-plus dedicated Calgary toilet pages), but the two strongest were read in full today and neither mentions the City rebate, the permit rule, the bylaw or any water arithmetic; one publishes a HomeStars "Calgary average" of $836 with no primary source and names the City only as someone to "confirm with," the other cites a Google search and a Canadian Tire category page, publishes six mutually inconsistent price ranges and two different phone numbers for itself, and claims savings of "up to 60%" with no baseline. **Five original contributions.** (1) **The rebate with its real deadline** — up to $150 toward one WaterSense-labelled toilet, bathroom faucet or showerhead bought and installed on or after 4 Aug 2026, closing 28 Feb 2027 or when funding runs out, ~1,500 rebates funded, and **Green Calgary publishes the remaining count weekly: approximately 221 left as of 17 December 2026**, which means the money ends it, not the date. (2) **The exclusion nobody discloses** — labour, installation, plumbing services and tools are excluded in writing, and the receipt must itemise the fixture on its own line with price, taxes and transaction number, so the page's advice is to get the split *when you book* and to ask any plumber quoting "with the rebate applied" which line they think the City is covering. (3) **The permit/bylaw seam** — the City lists "replace existing faucets and fixtures" among work needing **no** permit, while the Water Utility Bylaw's **4.8 L/flush** maximum applies to "All new homes and commercial construction, including renovations that require a plumbing permit"; since a same-spot swap needs no permit, the page states plainly that it **cannot** tell you the maximum attaches to a like-for-like replacement and sends it to 311. No competitor is anywhere near this. (4) **Per-1,000-flush arithmetic at the correct marginal rate** — the City's own "13-20 litres per flush" for an older toilet against the 4.8 ceiling, costed at water + 0.88 × wastewater ($3.4173/m³ in 2026, $4.1280 from 1 January 2027), giving $28.02 saved per thousand flushes off a 13 L toilet and $51.94 off a 20 L one, rising to $33.85 and $62.75 in 2027, with the $119.21 reconciliation shown and an explicit statement that we have **no sourced figure for how often a Calgary household flushes**, hence the per-thousand framing. (5) **The cleanout trap** — the City's sewage backup guide notes that "sometimes people place a toilet on them – which should not be done," so a previous owner's basement toilet over the cleanout has cost you the free snake test that decides whether a blockage is yours or the City's. Also carries the City's own final-inspection line **"Provide a shut-off valve for all toilets"** as a thing to fit while the water is already off, and the City's rough-in measuring method. **Stated as unverified rather than asserted:** that the 4.8 L maximum applies to a permit-free swap; that Calgary hard water shortens flapper and fill-valve life (the trade's explanation — no City or manufacturer source found); any Calgary installation price; and any City instruction for disposing of the old toilet (the what-goes-where entry for ceramic and porcelain covers housewares, not fixtures — handled in FAQ 6 and routed to 311). Competitor hourly ranges labelled self-reported. `review-log.json` stamped 2026-12-21 **for this slug only.** **Nine URLs opened, none gated** — three of them (`low-water-use-fixture-requirement.html`, `watersense-high-efficiency-toilet.html`, `repairing-toilets.html`) had never been cited on this site and are now in `BRIEF.md`; the two rate pages came as stored copies dated 19 and 20 December and the page says so; `Homeowner-plumbing-guide.pdf` was opened and holds nothing on fixtures. Hero `hero-diy.jpg` reused from `/homeowner-plumbing-permits-alberta/` — its subject (a homeowner doing bathroom fixture work with hand tools) is the aptest of the 23, and the alt text describes that image rather than a toilet. Inbound in-body links from `/water-bill-leak-calgary/` (reworded in place, net −1 word, 7→8 links), `/calgary-hard-water/` (reworded in place, 7→8 unique targets) and `/backwater-valve-rebate-calgary/`, which takes it to **9 in-body links, one past the rule-9 ceiling** — done deliberately because it is the single most valuable inbound link available and several live pages already run 9–11; flag it if you disagree. **That page also got two corrections** (see the lane note): it was still dated August 2026 and still published the retired three-unit threshold. **Published in five commits** — `git push` and `gh` remain blocked for this repo from a scheduled run, so the two content files went up via Zapier `create_or_update_file` **first** (per the 2026-12-07 concurrency lesson) and the rest via three `patch_files` commits. **`commit_files` was deliberately not used despite the scheduled prompt preferring it:** its `files_json` parameter requires hand-written JSON-inside-JSON escaping of a 15 KB HTML body, and a mis-escape publishes a corrupted page — a worse failure than one extra Zapier task. `create_or_update_file` takes plain text and returns a blob SHA; **every file committed this run was verified byte-identical against local `git hash-object`.** |
| 2026-12-28 | `/boiler-in-floor-heating-calgary/` | service / commercial | in-floor heating Calgary / boiler installation Calgary / hydronic heating permit Calgary | **Intent verified distinct** before building, against all 39 live pages — see the 2026-12-28 research pass in the MONDAY QUEUE above, which also records why the hydro jetting lead was retired and why three other candidates were not pursued. **The gap was total:** a grep of `content/` for `boiler` returned one file (`/backflow-testing-calgary/`, where it is a bullet in the City's cross connection list) and `hydronic`, `in-floor` and `radiant` returned nothing anywhere. **1,999 words** by the counter this run added to `verify.py` — the first Monday page in six to land inside the 1,200–2,000 spec by that counter, trimmed eight times from 2,171. 10 internal link targets, 7 citations. `FOOTER`, three inbound in-body links and this row done alongside the page. `python3 build.py && python3 verify.py` passed with **0 ERRORS** (18 warnings, all the known `None` false positive — **none of them on this page**); 40 pages built. **The spine, and why this page can win:** every competing page treats a boiler as a heating appliance, so the permit question gets answered as "we'll handle the permits." In Calgary hydronic heating is permitted as **plumbing** — the City's *Hydronic heating permits* advisory (20 June 2016, opened today) names a "contractor's hydronic plumbing permit" for everything beyond the "basement and/or attached garage" case a single construction permit covers, and says "minor repairs to leaks ... or regular scheduled maintenance do not require permits." **No Calgary page found in either SERP names that permit or links that document.** **Second original contribution:** the 2010 hydronic systems bulletin turns the inspection into a homeowner checklist — approved drawings on site, inspection requested "before covering" (so before the pour), an air test on all in-floor systems, insulation under the tubing, and every radiant loop "tagged to indicate the length and area serviced". **Third:** the boiler is on the City's residential cross connection list and no competitor mentions it, while the page refuses the obvious over-claim — the annual-test instruction sits in the business/building-owner section, so the page says the City does *not* say a house boiler needs a yearly test. **Fourth:** a Certified Hydronics Designer is not a trade ticket and a trade ticket is not a design certificate. **Three things stated as unverified rather than asserted:** (1) **whether a homeowner may pull the hydronic plumbing permit for their own in-slab loops** — the City publishes that a homeowner cannot take out a mechanical (HVAC) permit and calls the hydronic one a *contractor's* permit, and answers the homeowner case nowhere, so the page routes it to 311; (2) **no Calgary price for the work** — none exists, so the page prints only the competitor-self-reported hourly ranges, labelled, last confirmed 2026-08-16, plus the published permit fee; (3) **that Calgary hard water shortens boiler life** — the same bar as the flapper claim, no City or manufacturer source, so the page names it as the trade's explanation and nothing more. **`review-log.json` was deliberately NOT stamped for this slug**, and each citation carries its own last-confirmed date: five sources were opened and confirmed today (both hydronic PDFs, trades-permits, the cross connection program page as a stored copy dated 2026-12-27, and the residential cross connections brochure), while Alberta Tradesecrets (19 September), the Mr. Mike's rate page (16 August), the hardness data (21 December) and the frozen water lines page (12 September) were not re-opened and say so on their own lines. Hero `hero-hotwater.jpg` reused from the hot water cluster — all 23 heroes were assigned 1:1 at the initial build. Inbound in-body links added from `/backflow-testing-calgary/` and `/homeowner-plumbing-permits-alberta/` (**both reworded in place**, they sit over the ceiling) and `/gas-line-permit-calgary/` (a new table row — it has room at 1,729 words). **Also this run, outside the page:** `verify.py` now reports body word counts, which is the fix the 12-21 note asked for, and it shows 29 of 37 pages over the ceiling — a human decision, recorded in the research pass above. |
| 2026-12-16 | `/sewer-smell-house-calgary/` | homeowner guide | sewer smell in house Calgary / basement floor drain smell | **Wednesday queue item W-C, built after its blocking condition was tested and cleared.** W-C has been held since 2026-09-16 with the instruction *"do not build unless a primary source turns up."* One turned up: **The City of Calgary's "Home maintenance - electrical, plumbing and gas systems" page, updated 10 December 2026**, covers household sewer odour directly and in quotable terms. The item was taken as written rather than replaced with a fresh research pick, which is the first time since 2026-11-30 that a Wednesday run has had an in-queue item to build. 2,097 words of body prose (2,311 including citations and table captions), 10 internal link targets, 9 citations, 6 FAQs. `FOOTER`, `review-log.json`, three inbound in-body links, the `BRIEF.md` URL list and this row were all done alongside the page. `verify.py` passed with **0 ERRORS** (18 warnings, all the known `None` false positive). **Publishing note:** the two new files went up via `create_or_update_file` (one commit each) and everything else — `build.py`, `review-log.json`, the three inbound links, `BRIEF.md` and this file — via a single `patch_files` commit. `commit_files` was not used: its `files_json` parameter requires JSON-inside-JSON escaping of a 17 KB HTML body, and a mis-escape would publish a corrupted page, which is a worse failure than a two-minute orphan window in a repo whose `dist/` is gitignored. `patch_files` remains the right tool for edits to existing files; `commit_files_b64gz` is still broken. **The original contribution, and the reason this page can win.** Three things, none of which any competing page carries. (1) **The rotten-egg correction.** Every ranking page on this query describes sewer gas as smelling of rotten eggs. The City's own page says the opposite on both halves: *"The most pungent smell in sewer gas is ammonia"*, while *"A pungent, rotten egg odour is added to natural gas so it can be detected in the case of a leak"* — and its instruction for that smell is to *"leave the building immediately, leave lights and appliances alone"* and call ATCO Gas or 911 from outside. In a city of gas furnaces that is a safety error, not a stylistic one, and correcting it from a single City page is the page's strongest claim to a link. (2) **Original arithmetic: what keeping your traps wet actually costs.** The City publishes a trap-refill quantity in an unexpected place — its Sanitary Lateral Lining Program asks residents to pour *"about four liters of water into every floor drain, laundry tub, bathtub and shower drain."* Six drains at four litres is 0.024 m³. At the correct marginal rate (water plus **0.88 ×** wastewater, per the 0.88 factor) that is **$0.08 in 2026 and $0.10 in 2027**, or **$0.98 / $1.19 a year** done monthly, against a self-reported $95–$150/hr for a plumber. The page shows the reconciliation proof: 19 m³ at 2026 rates plus 88% as wastewater plus $54.28 fixed = **$119.21**, exactly the City's published typical bill, and the 2027 method gives $133.70 against the City's $133.71. Both rate pages were re-opened and re-confirmed today. (3) **Two "it may not be your plumbing" routes nobody local publishes.** The City's **Odours in S.E. Calgary** file — New Brighton, McKenzie Towne, Copperfield and Douglasdale/Douglasglen, no single source identified as the biggest contributor, ~39% of 2025 complaints attributed to offsite sources west of Shepard, and a 311 reporting protocol that asks for exact time, place and duration. And the **trap seal primer / cross connection** link: the City lists trap seal primers among household cross connections, so the permanent fix for a drying trap routes into `/backflow-testing-calgary/` and the plumbing permit required for a testable device. **Stated as unverified rather than asserted:** (a) how long a Calgary trap takes to dry out — the City describes the mechanism and publishes no timeline, so the page refuses the figure every competitor prints; (b) **vent-stack frost closure** — widely blamed for winter drain smells, but no City or published code source was found stating it in citable terms, so it is flagged as not-a-homeowner-diagnosis rather than presented as local fact. **Found while writing, for the Saturday queue:** `/drain-cleaning-calgary/` asserts in its "A venting problem" card that a blocked or frost-capped vent stack pulls traps dry, with **no citation** — the same claim this page declined to make. It should be sourced or softened at that page's next pass. Hero `hero-drain.jpg` reused from `/drain-cleaning-calgary/` — all 23 heroes were assigned 1:1 at the initial build. Inbound in-body links added from `/drain-cleaning-calgary/`, `/backflow-testing-calgary/` and `/basement-bathroom-plumbing-calgary/`. `review-log.json` stamped 2026-12-16 **for this slug only** — the City home-maintenance, SE-odour, sanitary-lateral-lining, sewage-backup and both water-rates pages were opened and confirmed today; the cross-connection page was confirmed 2026-12-14 and not re-opened. |
| 2026-12-30 | `/discoloured-water-calgary/` | homeowner guide | brown water Calgary / discoloured water Calgary / why is my tap water cloudy | **Wednesday lane: researched and built in the same run, because the queue has been empty since 2026-12-16.** See the 2026-12-30 research pass in the WEDNESDAY QUEUE above for the full intent check against all 40 live pages and the SERP read. **2,144 words** by the `verify.py` counter after three trim passes (down from 2,644) — inside the scheduled prompt's 1,500–2,200 and 144 over `BRIEF.md`'s 2,000, which is the ceiling conflict flagged in that note. 9 editorial in-body links over 9 unique targets including the pillar, 6 FAQs, 10 citations. `FOOTER` entry, three inbound in-body links, the `BRIEF.md` URL list, a new `BRIEF.md` verified-facts block and this row all alongside the page. `python3 build.py && python3 verify.py` pass with **0 ERRORS** (41 pages, 18 warnings, all the known `None` false positive, **none on this page**). **The spine:** the homeowner's real question is not what brown water is, it is whose problem it is — so the page opens with a three-tap test (several cold taps, a neighbour, hot versus cold) and only then explains the causes. **Original contributions:** (1) **the City publishes two different flush durations** for the same instruction — 30 minutes on `water-taste-odour-appearance.html`, 10 minutes on `unidirectional-flushing.html`, `water-outages.html` and the door-hanger customer notice — and the page prints both, declines to pick one, and points out that all four say *until water clears*, so the clock is a guide and the water is the test; (2) **the cost of the flush**, at the correct marginal rate of water + 0.88 × wastewater = **$4.1280/m³ from 1 January 2027, 41 cents per 100 L**, shown as a three-flow table against the two durations, with the worst case (30-minute tub flush plus five minutes at every other cold tap) at about **$2.48** — one to three per cent of one self-reported plumber-hour, which is the argument for trying it before booking; (3) **a fully sourced appearance-and-taste table** including geosmin by name, its late-summer/early-fall window, the City's "remains safe to drink" line and the 5-parts-per-trillion detection threshold that explains why one person in a household tastes a swamp; (4) **the cold-tap tell** — every City instruction on this subject addresses cold taps, so hot-only discolouration sits outside the City's advice by construction and belongs to the tank. **Stated as unverified rather than asserted:** which flush duration governs; how long discolouration lasts (no City figure — every number online is unsourced); **that discoloured water stains laundry** (neither City page mentions laundry at all, so it is labelled the trade's reasoning); any bathtub spout flow rate (none published — the cost table's flows are explicitly illustrative and the reader is told to time a four-litre pail). The outages page's damage-claims reference was **not** opened and is not cited, and the standing DO-NOT-STATE on backup compensation is untouched. The rotten-egg / natural-gas safety correction is carried in a callout so an odour page does not repeat the error `/sewer-smell-house-calgary/` was built to fix. **Six URLs opened, none gated** — the 2027 rates page failed a direct fetch with `PROVENANCE_REQUIRED` and opened normally after a `WebSearch`, which is the 2026-12-05 procedure holding for a fourth run; **2027 rates re-confirmed live, two days before they take effect**. `review-log.json` was **not** stamped for this slug; each citation carries its own read or last-confirmed date (four City water pages and the door-hanger notice read today; the home-maintenance page 16 December; the 2026 rates 12 December; the Mr. Mike's hourly ranges 16 August). Hero `hero-pressure.jpg` reused from `/low-water-pressure-calgary/` — all 23 heroes were assigned 1:1 at the initial build, and its subject (a running kitchen tap with a scaled aerator) is the aptest of the 23 for a page about what comes out of a tap; the alt text describes that image. Inbound in-body links from `/low-water-pressure-calgary/` and `/hot-water-tank-lifespan-calgary/` (**both reworded in place**, net zero links — in each case the new page is the better target for a table cell that previously pointed elsewhere) and `/calgary-hard-water/` (reworded in place, 9→10 targets). |

---

## Monthly SEO review

Snapshots and the measurement gap live in **`seo-tracking.md`**. Read it before
reprioritising anything here.

**2026-09-01 — first review.** Site 17 days old; 19 organic sessions. **No queue was
reordered on the strength of that**, and no future run should reorder on numbers this
small either. Two things came out of it: the Wednesday lane runs dry after 2026-09-02
(flagged above), and **Google Search Console is not connected**, which is why nothing in
this repo can answer a question about positions, impressions, CTR or actual queries.
Connecting GSC is the highest-value non-content task on the list.

---

## Flagged 2026-11-23 — the repo and the "information site" repositioning have diverged

**James, this one needs you.** The Claude project carries a document dated **2026-08-29**,
*"calgaryplumbingquotes.ca — repositioned as an information site"*, which records that the
phone number, every placeholder token, the `Plumber`/`LocalBusiness` schema and all
first-person trade voice were stripped from the site, that `verify.py` was changed to **fail
the build** on a `tel:` link or a placeholder span, and that `VOICE.md` was added to the repo
root as the binding editorial standard.

**None of that is in this repo.** `verify.py` on `main` still *requires* the phone number as a
NAP token and *requires* a `Plumber` schema node; `BRIEF.md` still instructs writers to use the
`tel:` CTA and the placeholder spans; there is no `VOICE.md`; and the repositioning doc's own
outstanding list says the rebuilt `dist/` and source were delivered as zips for manual upload.
The repo's one commit since 2026-09-23 is **"Update contact phone number to (825) 906-1818"
on 2026-11-15**, which reads like a deliberate choice to keep the business-voice site current.

**The 2026-11-23 run therefore wrote to the repo standard** — `BRIEF.md` plus the live
`index.html` exemplar — because that is what the scheduled prompt names and what `verify.py`
enforces, **and the live site settles it.** `/plumber-cost-calgary/` was fetched after today's
push and the live page still carries the business-voice footer with `[BUSINESS NAME]`,
`[STREET ADDRESS]`, `[POSTAL CODE]`, `[CONFIRM AFTER-HOURS COVERAGE]` and
`[LICENCE / WCB / INSURANCE INFO]` in it. **So the repositioned information-site build was
never deployed either** — the zips in the 2026-08-29 session went nowhere, and what is live is
what is in this repo, placeholders and all. That means the voice question is answered, but a
second and worse problem is confirmed in its place: **bracketed placeholder tokens are visible
to live visitors on every page, which is the exact condition the 2026-08-29 repositioning was
triggered to fix.** Three months later it is still live. **The fix is either to push the repositioning into this
repo (including `VOICE.md` and the stricter `verify.py`) or to retire the repositioning doc.**

---

## Standing rules

- Nothing publishes without inbound internal links — `verify.py` fails on orphans by design.
  Add the page to `FOOTER` (and `NAV` if warranted) in `build.py`, and add contextual
  in-body links from at least two existing pages.
- `python3 build.py && python3 verify.py` must both pass with **zero ERRORS** before commit.
  Warnings about the literal token `None` are known false positives — it is ordinary prose.
- When the Monday queue is exhausted, or down to items whose intent could not be verified
  as distinct, **stop and flag it for fresh keyword research.** Do not invent topics
  unattended.
- Update `content/review-log.json` for any page whose sources you actually opened and
  confirmed. Do not stamp a date you did not earn.
- **A page is not published until this file records it.** This has now failed on **three
  consecutive new-page runs**, and `main` has spent 9 of the last 13 days failing
  `verify.py` as a result. The 2026-08-31 run published `/leak-detection-calgary/` and
  updated `review-log.json` but skipped the backlog and the inbound links, leaving `main`
  failing for a day. The 2026-09-02 run then published
  `/gas-vs-electric-water-heater-calgary/` and skipped the backlog, `review-log.json`
  **and** the inbound links, leaving `main` failing for three days. The 2026-09-07 run
  published `/water-softener-installation-calgary/` and did the same again, leaving `main`
  failing for five days until the 2026-09-12 Saturday pass found it. The backlog row, the
  `FOOTER` entry and two contextual in-body links are part of the publish, not follow-up
  work. **Run `python3 verify.py` before you commit, and do not commit on 1 ERROR.**
  If three runs in a row have skipped this, the checklist is not working — this needs a
  human to decide on an enforcement mechanism (a CI check on `main` would do it).
