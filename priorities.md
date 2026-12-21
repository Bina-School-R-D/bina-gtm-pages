# priorities.md — bina-gtm-pages

## /petaluma — share page for Petaluma families (`noindex`)

Now (after the Akis + Noam call, 2026-12-08): hero (title → the 5 Why bina cards → accreditations) → results (63 of 100 dots; time at bina; math curve) → one comparison table (bina vs public, private, "your teachers start a school"; no expanders) → a model school day + week per grade group (TK–4th, 5th–8th) → Subjects (from the Toronto /local level cards) → About bina (business-model + family-numbers cards, team with headshots). Open before sharing with Chris:
- **Model day times** (8:00 pickup → 8:15 sport → 9:00 live classes → 12:00 lunch → 12:45 live classes → 2:00 out into Petaluma → 3:00 home, optional 5:00): built from the families' current school's public hours (classes ~8:30–3:00, care to 5:00). Ask Chris for their exact start time, drop-off window, lunch/recess times and field trips per year, then adjust `schedule.ages` in `petaluma.json`.
- **Pickup promise**: "We pick them up from home or a stop near you" (8:00) and "We bring them home" (3:00) still commit us to rides ("We drive" tag and "You don't drive anywhere all day" removed). Confirm before sharing.
- **Comparison table**: no sources on the page since the expanders went (they stay in `petaluma.json`); add a one-line "Sources" row? "Non-religious options are 35+ minutes away" is unsourced (the drive-time sources say 28–34 min off-peak). Teachers cell under "Global, accredited curriculum" says "Unclear…" but keeps a × mark. Keep or drop the cost row; sign off on the "Your teachers start a school" column (its header still says "start a school"; the intro now says "managing the school on their own").
- **Results, Juli's order** (2026-12-08): the four October 2026 cards come from her slide (Fall 2026 was marked provisional in the Explorer, export Oct 27): Ian verifies each figure and the student counts. Cards (2+ years: 85 of 100, a median) and bars (2–3 years: 69 of 100, spring 2026, percentile of the average NCE) differ in date, cohort and statistic; the footnotes say so, but an OCD reader may still ask. The math curve is back (Akis, 2026-12-08): it's raw growth, and the Explorer showed 2025–26 math −4.5 NCE vs peers; expect Ian to flag it.
- **Sample report** (`/reports/sample-clara/`, embedded): two photos show one child each (face blurred / no face) — the imagery rule says never alone; the letter is signed 'Ian Sato, Head of School' (team section: Chief School Officer); some labels are 10–12 px (page rule: 14 px minimum); 'Coming up next: Freshwater' is a biome. Confirm with Juli.
- **"63 of 100"** (now only in the comparison table): derived from the tenure groups' weighted NCE mean (57.06 → percentile 63; the build checks the math). Confirm the school-wide spring 2026 reading figure in the explorer.
- **Noam's two lines need data from Ian**: "whether or not English is their first language" (reading split by EAL status) and "even if they start behind, a year later they're ahead" (percentile at the first STAR test, or for students under 3 months).
- **FAQs** (rewritten as benefits 2026-12-08, 17 items): Juli reviews the wording → Noam → Ian checks the final facts. Same link. The safeguarding answer needs one concrete digital-safety practice from Noam/Juli; "70+ people", "40+ clubs" and "up to 12 in a class" carried over from the old answers, confirm them.
- **Open (Akis)**: retitle "Frequently asked questions" now that the rows are benefits? (Cards heading: none, Akis 2026-12-08.)
- **Reading comparison**: bina's national STAR vs schools' state CAASPP is a cross-test comparison; the caveat now lives only in `_openQuestions` (the "How to read these numbers" expander was removed).
- **Subjects**: heading is now "All the academics your child needs, and more" (no count, Noam); the 11 still listed. Confirm "US Common Core and England's National Curriculum are our references" is how bina describes it for US families.
- **Local experiences**: confirm providers and slots before the page promises any.
- **Guides section**: now shows what guides do (support · guide · organize · be there) + a guide's day. The open-door card no longer says "Nothing here is an offer of employment"; confirm that's fine (legal), and that the guide's day matches the model-day times once Chris confirms them.
- **About bina, family bars**: 2020–23 (13 · 24 · 43) are back-projections shown as plain figures (Akis asked to drop the estimate marks); 2026–27 shows 260 → 350. Akis said "kids", the other years count families: confirm 260/350 are families or relabel the chart.
- **Team lines**: Stanford first and highlighted; Ian "led Stanford's design of AI-driven and education-focused programs, held education roles at EF, and most recently led academics at a top international school" (his bio doesn't name EF): confirm EF. Akis's agency (400+ schools, acquired) isn't named: name + link? Ian and Kelly named from their internal bios: OK with them?
- **High school label** ("High school · Ages 14–18 · Launching 2027–28", dashed, after the grade tabs): confirm the wording ("9th–12th grade"?) and that 2027–28 is public.
- **Text can't be selected** on the page (Akis): not investigated yet.
- Open (Akis): name real locations or say "selected locations"; keep the closing block's 2 buttons? All links in a new tab, or only the week cards?

## /local — Toronto page (`live: true`: public on go.bina.school since #72, but `noindex` until these checks pass)

Confirm before the page goes live (details in `_openQuestions` of `local-markets.json` / `testimonials.json`):
- **Toronto pods**: the hero call-out names them, the Community section still marks the pod PENDING.
- **"11 subjects at every grade"**: confirm with the curriculum lead that all 11 run from age 4.
- **70% card**: which family survey (A, 103 families, is assumed) and the exact question; "learns differently at bina" overstates what the survey measured.
- **Trustpilot score**: tile shows 4.5/5 (Akis); `reviews.json` says 4.2.
- **Testimonial photos**: Mary Kate's portrait is `portrait-amina-2` on the main site; confirm it's her, and that consent covers the hero headshot crops.
- Open: shorten the 3 level-card lines that wrap on phones; accreditation heading centred vs left on phones.
- Open: navbar highlight switches a section late (back bar not counted in the offset); grades table has 12 age CTAs with arrows (lemon on hover): check with design.

## /esa — open items

- **Wyoming 2027–28 dates not published** — WDE has announced nothing. The page says so and points at
  early July 2027 based on the 2026–27 cycle. Replace with real dates the day they land.
- **Re-verify all five application windows each August**, before the next cycle opens. Per-state
  provenance for the current dates is in `src/data/esa-states.json` under `_dates`.
- **Step 4 "Enroll at bina" email flow** — copy says the admissions contact emails the parent everything
  (invoice, enrollment letter, accreditation). Confirm with the admissions team that this matches the
  real process and wording.
- **The 45 retired state redirects are indefinite.** They exist because PR #36 briefly published a page
  per state. Once those URLs are out of Google and off any live link, the redirect block in
  `astro.config.mjs` and `allStates` in `esa-states.json` can both go. Review in ~6 months.

## /esa — competitive teardown + merge (2026-10-29)

Full write-up: Notion → Growth → [ESA Pages — Competitive Teardown & Recommendations (Oct 2026)](https://app.notion.com/p/408a520a69f38128a901d13817291d34).
Nothing below is built yet — change queue, build only on "apply changes".

**Open decisions (Akis)**
- Canonical home for the merged ESA hub — recommended `thebinaschool.com/esa`, built from go's content
  (go stays for ad hoc test pages; permanent pages live on the main site). The other domain redirects.
- Class size: main site says "8 kids max", go says "average 6–8, cap 12". One number everywhere.
- Allow a secondary "Book an ESA call" CTA next to `Visit bina`? (Today: main-site CTA only.)
- Source of our ClassWallet / Odyssey listing names, vendor IDs and Cognia ID.
- Which S/O rows below to queue.

**Fix before the merge — main site contradicts go**
- `/esa/arizona` step 1 says "notice of intent… homeschool". Wrong: the real path is the state ESA portal → ClassWallet.
- FAQ says "zero tuition cost" (the remainder is $231–314/mo). 5 of 7 FAQ answers are empty in the served HTML.
- `/esa/new-hampshire`, `/utah`, `/idaho` (any slug) return 200 with the homepage — soft 404s.
- Duplicate `<title>` and canonical tags (www vs non-www) on `/esa` and `/esa/arizona`.
- go: `[state].astro` reuses chooser copy ("settled in these five states") — make it state-specific.
- go: no `sitemap.xml` (404) and no og:image.

**State pages — S1–S10**
- S1 "Approved ESA school" hero badge + exact ClassWallet/Odyssey listing name (Acellus, GT Anywhere, Bridgeway).
- S2 Visible "Facts checked on [date]" per state, from `_dates` in `esa-states.json` (Sora, Outschool).
- S3 FAQPage + EducationalOrganization + BreadcrumbList JSON-LD (Legacy, Brilliant, Laurel).
- S4 "You and bina must both be approved — apply for both at the same time" (Sora, Laurel).
- S5 "What we do / don't do for your application" (Brilliant).
- S6 Real "Book a 15-min ESA call" link — needs the CTA decision (Bridgeway, Novatio, Sora).
- S7 Portal walkthrough with screenshots, or a 1-page PDF per state (Outschool, Bridgeway, Prenda).
- S8 A parent quote about the ESA process itself — needs Family Success (Sora).
- S9 "Enter your award → see your monthly remainder" calculator (nobody has it).
- S10 Rewrite the shared copy per state (see the bug above).

**Overview — O1–O6**
- O1 Proof numbers on `/esa`, imported from the existing data files.
- O2 "What you pay after ESA" on each state card (Primer).
- O3 Name the big other states and why we can't take them, e.g. TX, FL, AR (Sora).
- O4 Cross-state FAQ + FAQPage schema.
- O5 Cognia accreditation ID next to the badges (Brilliant).
- O6 One canonical domain, redirects, soft-404 fixes.

**Positioning:** Novatio and K12 claim "$0 in Arizona". Our page must state the $231–314/mo remainder
up front and justify it (class size, results, reviews).

**Next:** Part 2 — compare competitors' ESA blog posts with ours.

## SEO data — Search Console + Semrush (2026-10-29)

- **Search Console = our real numbers** (clicks, impressions, position, CTR per URL and query), free.
  **Semrush = market data only** (volumes, difficulty, competitor rankings, keyword gaps, AI Overview,
  backlinks) — its traffic is modelled and near zero for a small subdomain. GA4/PostHog = conversions.
- **Chosen setup:** Search Console + Semrush MCP (`https://mcp.semrush.com/v2/mcp`). Skip the Trends API (separate paid plan).
- **Budget (Akis): stay within the ~$200/month plan.** Pro/Guru include 50k API units per cycle, usable via the MCP.
  Cost = rows returned × units per row; units are part of the plan, not dollars.
  - Month 1 setup ≈ 47k: our pages' keywords + history (7.4k), 15 competitor URLs (7.5k), top 10 for
    30 terms (3k), volume for 200 terms (2k), difficulty for 100 (5k), keyword gap 200 rows (16k),
    questions for 5 topics (6k).
  - Monthly refresh ≈ 15.5k (our pages, competitor URLs, top 10), leaving ~34k for new research.
  - Check the unit balance after every pull — never exceed the plan.
- **Blockers:** confirm the Semrush plan (Pro, Guru or Semrush One); connect the MCP
  (`claude mcp add semrush https://mcp.semrush.com/v2/mcp -t http`, then `/mcp`); Search Console access for
  thebinaschool.com and go.bina.school.
- **Then:** add an "SEO performance" section to the Notion teardown page.

## Upstream corrections owed to other teams (not this repo's to fix)

- `thebinaschool.com` still says ESA funding "covers tuition in full" for Utah, Arizona and Wyoming. It
  does not — the largest base award is $8,000 against $10,769 yearly tuition.
- `thebinaschool.com`'s homepage still names only Utah, Arizona and Wyoming. Five states are live.
- `bina-gtm/notes/ESA_State_Database.xlsx` never got the Wyoming and New Hampshire approvals, and still
  has New Hampshire as income-capped — the 350% FPL cap was removed by SB 295 in 2025.

## Notes

- ESA data source of truth = `bina-gtm/notes/ESA_State_Database.xlsx`. Sync `src/data/esa-states.json`
  from it; never invent numbers or dates.
- A state becomes a page the day its approval lands — never while it is pending. Add it to `programs` in
  `esa-states.json` and to `states` in `esa-landing.json`; the redirect for it disappears automatically.
