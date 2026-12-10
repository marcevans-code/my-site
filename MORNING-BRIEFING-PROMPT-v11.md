# Morning Briefing prompt — v11

**Patched December 9, 2026** (at the user's request, after the Dec. 9 summary was posted as ordinary chat text and its numbered lines and line breaks came out mangled when copied into email) — one change:

- **Subscriber summary goes in a plain-text code block.** In the run's final message, post the Step 8 summary inside a single fenced code block marked `text`, exactly as saved on disk, with no markdown formatting inside or around it. Chat rendering otherwise turns "1." lines into a list and joins each headline to its summary line. The file itself is unchanged: still plain text with no markdown symbols. See "Final message order" in Step 8.

**Patched December 8, 2026** (at the user's request) — one addition, everything else unchanged from v10:

- **New Step 8: subscriber summary.** After Step 7, write a short email-ready summary of the day's stories with a link to the full briefing, so Marc can send it to subscribers and they can choose which stories to read. Save it as `scheduled-drafts/subscriber-summary-<YYYY-MM-DD>.md`, read it back from disk, and post its full text at the very end of the run's final message. Steps 1–7 run in the same order as before; Step 8 comes last. The run never sends the summary to anyone. CRITICAL CONSTRAINTS now also allow this one new file.

**Patched December 3, 2026** (at the user's request) — coverage is now statewide, with no DFW priority:

- **All of Texas, weighted equally.** The briefing covers data center, grid, land-use and permitting news from anywhere in Texas. The Dallas–Fort Worth area and its eight surrounding counties (Collin, Denton, Ellis, Hood, Johnson, Parker, Tarrant, Wise) are no longer a priority region. A DFW story is ranked like any other: by how concrete and significant it is, not by where it happened. A vote in Lufkin, a permit in the Permian or a lawsuit in the Rio Grande Valley competes on equal terms with one in Denton or Fort Worth.
- **Step 2 queries.** The three DFW-only queries (the eight-county TCEQ query, the eight-county local query and "DFW data center zoning filing") are replaced by statewide TCEQ, local-government and regional queries that cover every part of the state. The Chrome search pass now reruns the statewide local and regional queries instead of "the DFW county query."
- **Step 2 outlet list.** The old "Texas regional outlets outside DFW (relevant when … statewide bearing)" line, which treated non-DFW outlets as secondary, is gone. The regional and local outlet lists are now grouped by region, all on equal footing, with DFW as one region among several. Paywalled outlets in those lists are still skipped (see "Paywalls").
- **Step 2 research areas and Step 3.** The TCEQ research area no longer says "especially near DFW-area counties," and the quiet-areas example no longer refers to "the eight tracked counties." Step 3's ranking rule now says outright that location within Texas doesn't affect a story's rank. Quiet-areas sentences speak about Texas as a whole, not a set of tracked counties.
- **Unchanged:** everything else, including the five research areas, the 10–15 source floor, the paywall list, the required Texas Tribune and ERCOT checks, the file paths, and old tracker entries that still carry the "Texas & DFW" label (leave them as they are).

**Patched November 27, 2026** (at the user's request, after the Nov. 26 and Nov. 27 runs both hit a subscriber-only Financial Times story) — one change:

- **Financial Times added to the paywall list.** The Financial Times (ft.com) is now in Step 2's "Paywalls" paragraph. Skip it like the others and find the story at a free outlet or primary source. Rewrites that cite the FT (for example FourWeekMBA or Tom's Hardware) are secondary sources: use the underlying primary source if one exists, and don't treat the rewrite as confirming the FT's details.

**Patched November 26, 2026** (at the user's request, after the Nov. 26 catch-up pass found fwbusinesspress.com serving an unrelated precious-metals IRA site) — one change:

- **Fort Worth Business Press removed.** It's no longer in Step 2's regional outlets list (now "Texas regional and local outlets, by region" after the Dec. 3 patch). Don't check fwbusinesspress.com or cite it.

**Patched November 25, 2026** (at the user's request, after the Nov. 25 run's tracker entry never reached the repo and Blockspace hit its free-article limit) — two changes:

- **Verify every written file on disk (new Step 7 check).** On Nov. 25 the tracker update was copied to the VM from a stale workspace copy with the same filename as the day before, so `trackers.astro` was silently rewritten with the previous day's content. Nothing errored, and only Marc's `git commit` output ("2 files changed" instead of 3) revealed it. Two fixes: (1) when building files outside the VM and copying them in, give each working copy a name unique to the run (for example `trackers-<YYYY-MM-DD>.astro`), never a name reused from an earlier run; (2) after writing, read each of the three files back from the VM and confirm today's content is actually there (see Step 7). A run whose read-back fails must rewrite the file and check again, and must say so in the final summary rather than report success.
- **Blockspace added to the paywall list.** Blockspace (blockspace.media) is metered: on Nov. 25 it showed "You have 0 free articles remaining" after three reads. It is now in Step 2's "Paywalls" paragraph. Treat it like the others: skip it and find the story at a free outlet or primary source (company releases, SEC filings, PUC/ERCOT filings, the analyst firm's own statements). If a Blockspace story has no free version, list it as "paywalled only, not used."

**Patched November 13, 2026** (at the user's request, after the Nov. 13 run hit subscriber-only teasers at four outlets) — one change:

- **Four outlets added to the paywall list.** El Paso Times (elpasotimes.com), Hart Energy (hartenergy.com), Natural Gas Intelligence (naturalgasintel.com) and Digitimes (digitimes.com) are now in Step 2's "Paywalls" paragraph. Skip them like the others and find the story at a free outlet or primary source. Natural Gas Intelligence also stays in the trade press list under "check these sources directly," but its stories are treated as paywalled: don't open or cite them.

**Patched November 3, 2026** (at the user's request, after the Nov. 3 run skipped a Barron's story as Dow Jones–metered) — one change:

- **Barron's added to the paywall list.** Barron's (barrons.com) is now one of the known paywalled outlets in Step 2's "Paywalls" paragraph. Skip it like the others and find the story at a free outlet or primary source.

**Patched November 2, 2026** (at the user's request, after the Nov. 2 Monday run found a PUC staff filing and a Texas Tribune story published Friday afternoon, after Friday's edition had gone out) — one change:

- **Late-Friday items go in Monday's edition.** A Monday run's window is Friday after that morning's edition through Monday, not just Saturday through Monday. Include any relevant item published, filed or posted Friday after the Friday edition ran, and that the Friday edition didn't cover. Date it "Friday, [Month D]" in its bullets so readers can tell when it happened. It doesn't need an editor's note to justify it. Check the previous edition's draft to confirm it wasn't already covered. This also applies after any other skipped day: a run's window starts where the last published edition's research stopped.

**Patched October 28, 2026** (at the user's request, after a run left WFAA, KTSM, the Houston Chronicle and others at headline/snippet only because WebFetch couldn't read them, and Chrome wasn't tried) — Marc is present during runs and approves Claude in Chrome permission prompts as they come up, so coverage now comes first:

- **Chrome is the standard fallback for any source, not just the Chrome-preferred list.** When WebFetch fails on a page for any reason (client error, robots block, redirect it can't follow, JS-rendered page, stale or truncated listing), open that page in Chrome before falling back to a syndicated copy or the headline/snippet. A permission prompt is not a reason to skip a site. Marc will approve it.
- **Chrome also widens the search, not just the reading.** After the WebSearch queries, run the broad sweeps and the statewide local and regional queries (the DFW county query before the Dec. 3 patch) again as date-limited Google News searches in Chrome (the method in "Chrome-only runs"), and add anything WebSearch missed.
- **Searches stay open-web.** Domain-restricted searches (`allowed_domains`) are fine for checking specific outlets, but only in addition to the open queries, never instead of them. Use WebSearch's `extended` mode for the broad sweeps.
- **Disclosure changes.** The intro line still lists which sites were read through Chrome, but only so Marc can see where the time went. It no longer flags Chrome use beyond the preferred list as an exception.
- **Open across the board (second Oct. 28 change).** Any relevant, free-to-read site is fair game, in WebSearch, WebFetch or Chrome. There is no site list to maintain. When a site shows a Chrome permission prompt, Marc approves it with "Always allow," so it shouldn't prompt again on later runs.
- **Paywalled sites are skipped, not cited.** Known paywalled outlets are left out of the research entirely. Don't open them, and don't cite their headlines or teasers in the published briefing. The same story is found at a free outlet instead (see the new "Paywalls" paragraph in Step 2). This replaces the Oct. 26 "headline/teaser only" approach.
- **Unchanged:** the one-retry rule for "Navigation to this domain is not allowed" blocks, the ban on archive, cache, mirror, curl or Python workarounds, and the no-fabrication rule. The Sept. 5 note below about running unattended and keeping Chrome as a last resort is superseded by this patch.

**Patched October 26, 2026** (at the user's request, after a Chrome-only Monday run lost six sources to extension blocks and unapproved per-site prompts) — three changes:

- **Hybrid research is the default.** Step 2 runs on WebSearch and WebFetch. Claude in Chrome is used on purpose for a short list of **Chrome-preferred sources** (see the new paragraph in Step 2): the PUC and TCEQ portals, ERCOT, and any source WebFetch can't render. Marc manages the Claude in Chrome extension and pre-approves those sites so their reads don't stop on permission prompts. Chrome-only runs still happen only when Marc asks for one, and the "Chrome-only runs" rules still apply to them.
- **Texas Tribune and ERCOT get checked every run.** texastribune.org and ercot.com are required direct sources, not sites to skip because they were blocked before. Every run tries both: WebFetch first, then Chrome, then a syndicated copy or the Google headline/snippet. The draft says exactly which of those worked. Don't assume either site is still blocked because an earlier run said so. The Oct. 20 blocked-domain list below is now only background.
- **Paywalls are expected, not errors.** Some outlets (for example the Dallas Morning News, Houston Chronicle and Houston Business Journal) show only a teaser without a subscription. Neither Claude nor Marc can read past it without paying. Treat a teaser as "headline/teaser only," cite only what it shows, look for the same story at a free outlet, and never try to get around the paywall.

**Patched October 22, 2026** (at the user's request) — one change:

- **No "Latest News" link in Related Pages.** Marc no longer updates the `/news/` page; the morning briefing now does that job. The "Related Pages" block on every new briefing lists only **AI Data Center Tracker** (`/trackers/`) and **Stay Informed** (`/stay-informed/`). Do not add a `/news/` "Latest News" link, even if an older template file still has one. The old `/news/` pages stay published and reachable; they just aren't linked from briefings anymore. As a one-time exception to the "do not modify existing briefing files" rule, Marc had the link removed from the ten briefings dated Oct. 8 through Oct. 22, 2026. Daily runs should still never edit existing briefing files.

**Patched October 16, 2026** (at the user's request, after a run Marc asked to do entirely in Claude in Chrome) — one addition:

- **Chrome-only runs.** When Marc asks for the research step to run in Claude in Chrome, that request overrides Step 2's WebSearch/WebFetch default for that run. See the new "Chrome-only runs" paragraph in Step 2 for how to handle that mode, especially the extension's per-site blocks. (That paragraph was missing from the Oct. 16 patch and was added on October 20, 2026.)

**Patched October 7, 2026** (at the user's request, after a Google Search Console review showed 45 of 60 pages "Discovered – currently not indexed", almost all of them briefings) — three changes:

- **Step 5 title format.** The `<Layout title>` now leads with the day's #1 headline instead of the date: `<Layout title="[#1 story headline] | Morning Briefing, [Mon D, YYYY]" ...>` (e.g. `Granbury Puts Its Recall Election on Hold After a Lawyer With an Unnamed Client Says He's Suing | Morning Briefing, Oct 7, 2026`). Use the first numbered story's headline text with its number and emoji removed. Nobody searches for "Morning Briefing 10/07/26"; they search for the news. As a safety net, `Layout.astro` automatically rewrites any briefing that still uses the old `Morning Briefing - MM/DD/YY: Power Grab TX` title into this format at build time, so an older run of this prompt can't regress it.
- **New `/briefings/` archive page** (`src/pages/briefings/index.astro`), linked from the nav ("Morning Briefing ▸ All Briefings"). It is built automatically from `src/data/briefings.ts`, which reads every `morning-briefing-*.astro` file, so this task never needs to edit it. Do not edit `briefings/index.astro` or `src/data/briefings.ts` as part of a daily run.
- **Previous / Next links and NewsArticle structured data** are now added to every briefing automatically by `Layout.astro`. Do not add your own prev/next links or `type`/`publishedTime` props to the briefing file.

**Patched September 12, 2026** (at the user's request) — one structural change:

- **Monday editions now cover the whole weekend.** This task doesn't run every Saturday and Sunday, so a Monday-only briefing was leaving weekend developments unreported. Step 1 now has Monday runs compute the preceding Saturday and Sunday alongside Monday itself; Step 2's research queries and direct-source checks widen to all three days on a Monday run; Step 3's subtitle, Top Story line, and per-story dating adapt to a 3-day window instead of a single day; and Step 6's tracker `take` may draw on the whole weekend. The output is still a single dated file and a single tracker entry — dated Monday, not three separate ones — just built from three days of research instead of one.

**Patched September 8, 2026** (at the user's request, after a malfunctioning unattended run fabricated a "resolved" Westlake court ruling and a Prosper Project Tomahawk vote outcome — neither had actually happened — and briefly published that invented entry to the live `trackers.astro`) — two changes:

- **CRITICAL CONSTRAINTS** now includes a hard requirement to verify that live research actually happened before writing anything to `trackers.astro` or creating a new `briefings/*.astro` file. A run that can't complete real research — for any reason — must stop and report itself as unfinished rather than publish a guess dressed up as news.
- **Step 3 / Today's Watch List** now explicitly deprioritizes ERCOT audit-timeline items (the December 10 completion deadline, Batch Zero resumption) regardless of how closely they'd otherwise sort to the Top Story — nothing material is expected there before the December PUC meeting, so those items sit near the bottom of the Watch List rather than leading it, until that date approaches.

**Patched September 5, 2026** (at the user's request, after Claude-in-Chrome's per-site permission prompts kept interrupting this task) — one substantive change:

- **Step 2** now runs primarily on the native **WebSearch** and **WebFetch** tools instead of Claude in Chrome. Those two tools don't trigger the browser extension's per-site approval prompts, which matters because this task is meant to run unattended — the user reviews the finished draft before pushing, not each site visited along the way. Claude in Chrome is now the last-resort exception for one stubborn source (a heavily JS-rendered page, or a regulatory portal that needs an interactive search form), not the default research path. The old **FALLBACK** paragraph — direct-fetch only if Chrome was unavailable — is replaced accordingly, since the native tools no longer need a fallback of their own for the common case.

**Patched Aug 31, 2026** (by Claude, after a Search Console indexing review) — one substantive change from v7:

- **Step 7** no longer recommends deleting old briefing pages. The original rationale — that briefings beyond the nav dropdown's 6-most-recent window are "dead weight" that "likely hurt rather than help search indexing" — had it backwards. Each dated briefing contains unique, citable facts (specific dockets, filings, dollar figures, named parties) that keep earning long-tail search traffic long after the day it was published, the same way a newspaper never deletes yesterday's article. Deleting them also shrinks the site's indexed footprint and cuts internal link paths right when a brand-new domain most needs to build trust and crawl depth with Google. Old briefings were also never actually orphaned from navigation the way Step 7 assumed — every entry in `trackers.astro`'s permanent `entries` array (Step 6) links to its briefing page forever, so they stay internally linked even after they age out of the 6-item nav dropdown. Step 7 is now a verification check instead of a pruning check, and no longer produces `rm` commands. The Step 5 cross-reference and the CRITICAL CONSTRAINTS pruning exception are updated to match.

**Same-day follow-up:** the nav in `Layout.astro` was also simplified — the "Morning Briefing" dropdown that listed the 6 most recent dates now links straight to the single newest briefing (still auto-discovered by the existing glob-and-sort logic, just taking the top result instead of the top 6). This required no change to this daily prompt: that logic already ran automatically with no manual nav edits, before or after. Older briefings are no longer linked from the nav at all — they remain fully published, indexed, and permanently reachable through their listing on `trackers.astro`, which is the intended discovery path for anything but the very latest edition.

Everything below (including the Aug 23, 2026 patch notes) is the v7 prompt, with only Step 7, the Step 5 cross-reference, and the CRITICAL CONSTRAINTS pruning exception changed.

---

**Patched Aug 23, 2026** (by Claude, during the Semrush SEO cleanup) — two small fixes from the original v7 text:

- **Step 6:** the `url` field now includes a trailing slash (`/briefings/morning-briefing-<YYYY-MM-DD>/`). Without it, every tracker entry this task creates points at a URL that 301-redirects, which was the root cause of the "25 redirects" flagged in the Aug 23, 2026 Semrush audit.
- **Step 5:** the note about the Layout `description` prop is updated — it's no longer an optional/backwards-compatible addition. `Layout.astro` now has no default description and throws a build error if any page omits one, so this task's `description` output is required, not optional.

Everything else below is the original v7 prompt, unchanged.

---

Daily Texas data center briefing, statewide (VM edition, v7 — no fixed category headers, wider research net, rolling 6-briefing window, expanded source list)

## Instructions

Produce today's "Power Grab TX" morning briefing and publish it to the live site. This is a recurring daily task with no memory of any prior conversation — work only from this prompt, from today's date, and from what you find on the web today.

**STEP 1 — Get today's date.** Use the current date already available in this run's own context (the environment's current-date value provided when this task starts). Do not guess, and do not carry over a date from any prior run. Convert it to `YYYY-MM-DD` for filenames and headers, to `Month D, YYYY` for the tracker entry, and to `Mon D, YYYY` (e.g. `Oct 7, 2026`) for the page title, as used throughout the steps below.

If today is a **Monday**, this edition also covers the preceding Saturday and Sunday — this task does not run every Saturday and Sunday, so Monday's edition is the chance those two days' developments get reported. Work out all three calendar dates (Saturday, Sunday, and today's Monday) and carry all three into Step 2's research. Also include anything from Friday that came out after Friday's edition ran and wasn't covered in it (patched Nov. 2, 2026), dated Friday in its bullets. The filename, tracker date, and page title still use only today's (Monday's) date — there is still just one file and one tracker entry per Monday, now covering three days of news instead of one.

**STEP 2 — Research.** Use the native **WebSearch** tool for every search query below, and the native **WebFetch** tool to read specific articles — either ones WebSearch surfaces, or the direct-source URLs listed further down. Neither tool triggers the per-site browser-permission prompts that Claude in Chrome does, which is why they're the default here.

**On a Monday run**, widen every query below to the 3-day window from Step 1 (Saturday through Monday) instead of a single date — run each query across all three dates, or phrase it as a range covering Saturday through Monday instead of a single date — and check the direct sources further down for anything dated across all three days, not just today. Everything else in this step (the five research areas, the 10-15 source floor, the no-fabrication rule) applies the same way, just against three days of news instead of one.

Use Claude in Chrome (patched Oct. 28, 2026) for every source WebFetch can't read: a client error, a robots block, a heavily JS-rendered page, a listing that looks stale or truncated, or a regulatory portal whose search is an interactive form. Also use it for the Chrome-preferred list below and for the Chrome search pass described next. Marc is present during runs and approves per-site permission prompts, so a prompt is never a reason to skip a source. The draft's intro line lists every site read through Chrome.

**Chrome search pass (patched Oct. 28, 2026).** After the WebSearch queries, run the two broad sweeps and the statewide local and regional queries again in Chrome as date-limited Google News searches, using the URL pattern and `find`/`get_page_text` method from "Chrome-only runs" below (`tbs=qdr:d`, or `qdr:w` filtered to Saturday through Monday on a Monday run). Add any dated, relevant story WebSearch missed. WebSearch has no news-only mode, so this pass catches local TV, county papers and same-day items it tends to miss. Domain-restricted WebSearch queries (`allowed_domains`) are fine for checking specific outlets, but only alongside the open-web queries, never instead of them. Use WebSearch's `extended` mode for the broad sweeps.

**Chrome-preferred sources (patched Oct. 26, 2026).** Marc pre-approves these sites in the Claude in Chrome extension, so on a normal (hybrid) run, Chrome is the expected tool for them. Any other site may also be opened in Chrome when WebFetch can't read it (see above); those just may show a one-time approval prompt:

* **ERCOT** (ercot.com/news and ercot.com/calendar): try WebFetch first. If it fails or the page doesn't render, use Chrome.
* **Texas Tribune** (texastribune.org/series/data-centers-in-texas/ and /topics/energy/): try WebFetch first, then Chrome.
* **PUC of Texas** Interchange docket search (interchange.puc.texas.gov): use Chrome, because the search is an interactive form. Check for new filings in data center, large-load and interconnection dockets, and any docket a story names.
* **TCEQ** commissioners' agendas, public notices and permit lookups (tceq.texas.gov): use Chrome when a page needs a search form or WebFetch can't render it.

If any site, Chrome-preferred or not, gives a "Navigation to this domain is not allowed" error, or a permission prompt that goes unanswered, retry it once. If it still fails, note in the draft's intro line which site failed and the exact error, so Marc can fix the extension setting. Then fall back to a syndicated copy or the Google headline/snippet.

**Required every run: Texas Tribune and ERCOT.** Both are checked on every run, hybrid or Chrome-only. The draft's intro line reports how each one was reached (WebFetch, Chrome, syndicated copy, or headline/snippet only). If ERCOT can't be reached by any route, the quiet-areas sentence says ERCOT's news page couldn't be checked, not that ERCOT had no news.

**Open sources (patched Oct. 28, 2026).** Research is open across the board. Any free-to-read site relevant to the five research areas can be searched, fetched or opened in Chrome. The outlet lists in this prompt are starting points, not limits. When Chrome shows a permission prompt for a new site, Marc approves it ("Always allow"), so keep going rather than skip the site. If a site returns "Navigation to this domain is not allowed," retry once, then move on and name the site in the draft's intro line. That message usually means an organization-level block that only an account owner can lift, not something approving a prompt fixes.

**Paywalls (patched Oct. 28, 2026).** Skip paywalled outlets entirely. Don't open them in Chrome, don't fetch them, and don't cite their headlines or teasers in the published briefing. Known paywalled outlets: Dallas Morning News (dallasnews.com), Houston Chronicle (houstonchronicle.com), San Antonio Express-News (expressnews.com), Fort Worth Star-Telegram (star-telegram.com), Business Journals (bizjournals.com, including Dallas, Houston, Austin and San Antonio), Bloomberg, The Wall Street Journal, the Financial Times (ft.com; added Nov. 27, 2026), Barron's (barrons.com), El Paso Times (elpasotimes.com), Hart Energy (hartenergy.com), Natural Gas Intelligence (naturalgasintel.com), Digitimes (digitimes.com), The Texas Lawbook, The Information, Politico Pro, E&E News, S&P Global, RTO Insider's subscriber stories, and Blockspace (blockspace.media; metered, added Nov. 25, 2026). If a search result shows a relevant story at one of these, look for the same development at a free outlet (local TV, public radio, the Texas Tribune and its syndication partners, Yahoo News or AP syndication) or at its primary source (the press release, filing, docket, agenda, or company statement), and cite that. If no free version exists, leave the story out of the published page and list it in the draft's editor's note as "paywalled only, not used: [outlet], [headline]" so Marc can decide. If an unlisted site turns out to show only a teaser, treat it the same way and add it to this list in the final summary. Never try to get around a paywall through archive copies, cached pages, reader modes, or any other workaround.

**Chrome-only runs.** When Marc asks for the research step to run in Claude in Chrome, that request overrides the WebSearch/WebFetch default above for the whole run. Do all searching and reading in Chrome, and don't mix in WebSearch or WebFetch unless he says so. Everything else in this step still applies: the five research areas, the relevance filter, the 10-15 source floor and the no-fabrication rule. Handle the mode like this:

* **Searching.** Run each query from the lists above as a Google News search limited by date. Use a URL like `https://www.google.com/search?q=<query>&tbm=nws&tbs=qdr:d` for the past 24 hours. On a Monday run, use `tbs=qdr:w` (past week) and keep only items dated Saturday through Monday, plus Friday items that came out after Friday's edition and weren't in it. To check a specific outlet, run a regular Google search with `site:` operators and `tbs=qdr:d`, for example `"data center" site:dallasnews.com OR site:keranews.org`. This replaces "checking the direct sources" when a homepage is blocked or won't render.
* **Reading.** To get each result's real URL, use the `find` tool on the results page, then open the article and read it with `get_page_text`. Don't try to click result links from a stale `ref`. Use `browser_batch` to chain navigate and read steps. When research is done, close the tab you opened.
* **Per-site blocks.** The extension blocks some domains outright, and the error is "Navigation to this domain is not allowed." Retry a blocked domain at most once, then move on. Never try to get around a block with curl, Python, WebFetch, archive or cache copies, or mirror sites. Two acceptable workarounds:
  * Read a syndicated copy of the same story on a domain that isn't blocked. Texas Tribune stories, for example, are often republished by MyRGV, Yahoo News and local papers.
  * Cite only what the Google result itself shows (headline and snippet), and label it "headline/snippet only" in the draft and the Sources line. Never infer a story's details beyond what that headline and snippet actually say.
* **Domains blocked as of Oct. 20, 2026:** texastribune.org, ercot.com, sacurrent.com, qz.com, planetizen.com, texasenergyreport.com. **Domains blocked or refused on Oct. 26, 2026:** dallasnews.com, scanx.trade, texasenergyandpower.com (navigation blocked); cbsnews.com, texasscorecard.com, kbtx.com (page reading refused). These lists change, and Marc is updating the extension settings. **Exception (Oct. 26 patch): always try texastribune.org and ercot.com at least once every run, no matter what these lists say.** For the other domains, it's fine to assume they're still blocked after the first block of a run instead of spending retries rediscovering it. When ercot.com can't be reached, the quiet-areas sentence must say ERCOT's news page couldn't be checked, not that ERCOT had no news.
* **Paywalls and stale items.** Skip paywalled outlets as described in "Paywalls" above, and find the story at a free outlet or primary source instead. Also check each article's real publication date, not just Google's "X hours ago." Republished or re-indexed older stories show up as fresh, and a date in the URL path (e.g. `/2026/04/`) is a giveaway. Leave out anything that wasn't actually new in today's window, or that a recent briefing already covered.
* **Disclosure.** Open the draft with one editor's note line (not for publication). It says the run was Chrome-only at Marc's request and lists every source that was blocked, paywalled or cited from a headline/snippet only, with the reason. This replaces the "more than one or two sources" note above.
* **If Chrome itself is unavailable** (the extension isn't connected, or tool calls keep failing after 2-3 attempts), don't quietly switch back to WebSearch/WebFetch. Stop, tell Marc that Chrome research couldn't run, and ask whether to use the native tools instead. Per CRITICAL CONSTRAINTS, publish nothing until real research has finished.

**Coverage is statewide (patched Dec. 3, 2026).** Search all of Texas with equal weight: the big metros (Houston, Dallas–Fort Worth, Austin, San Antonio, El Paso), West Texas and the Permian Basin, the Panhandle and South Plains, Central Texas, East Texas, the Gulf Coast, South Texas and the Rio Grande Valley. No region, DFW included, gets priority in research or ranking.

Run actual search queries for each of the areas below — don't just visit a fixed list of homepages. Example queries to run and adapt with today's date:

Broad catch-all sweeps (phrase these for recency — work today's date and a word like "news" into the query — and when scanning results, favor items with a clearly recent/dated snippet over evergreen reference or explainer pages. WebSearch has no dedicated News-only mode the way Google News does, so that filtering has to happen by eye rather than by URL parameter):

* "AI data center Texas [date]"
* "data center Texas news [date]"

When scanning results from the broad sweeps, apply a relevance filter before including anything: it must be genuinely about data centers, the power grid, land use, or environmental permitting — not just any story that happens to mention "Texas" and "AI." Stories about AI policy, AI safety, AI in education, or other topics unrelated to data-center infrastructure are off-topic for this briefing even if a broad search surfaces them — leave them out.

Topic-specific queries:

* "ERCOT large load interconnection queue update [date]"
* "ERCOT large flexible load readiness test [date]"
* "Texas data center land purchase Meta OR AWS OR Google OR Microsoft OR Oracle OR OpenAI OR xAI OR Vantage OR DataBank OR CyrusOne OR QTS OR Compass OR EdgeConneX OR Stream OR Aligned OR Iren OR CoreWeave OR Crusoe OR Lambda OR "Applied Digital" OR "Cipher Mining" OR TeraWulf OR "Core Scientific" [date]" (this list mixes hyperscalers, colo/REIT operators, and the growing set of crypto-miner-turned-neocloud builders active in Texas — don't assume the buyer/tenant named in a headline, like Microsoft, is the actual builder; check who's constructing the facility too)
* "Texas data center noise complaint OR lawsuit OR nuisance [date]" (a distinct angle from zoning — residents suing or complaining over noise, separate from land-use/permitting fights)
* "Texas data center insurance OR stock OR investor risk [date]" (financial-market angle — stock moves, insurance exposure, or investor concerns tied to a specific named Texas project)
* "TCEQ air permit application data center OR gas plant Texas [date]"
* "data center county commissioners OR city council OR moratorium OR rezoning Texas [date]" (the statewide local query: broader than the TCEQ query above, it catches zoning, water, traffic, tax abatements and other local stories anywhere in the state, not just environmental filings)
* Statewide regional queries, run as a set so every region is covered (they replace the old DFW-only county queries):
  * "data center Houston OR Austin OR San Antonio OR Dallas OR Fort Worth OR El Paso [date]"
  * "data center Permian OR Midland OR Odessa OR Abilene OR Lubbock OR Amarillo OR Panhandle [date]"
  * "data center Waco OR Temple OR Bryan OR Hill County OR Bastrop OR Hays County OR Williamson County [date]"
  * "data center East Texas OR Lufkin OR Tyler OR Longview OR Texarkana [date]"
  * "data center Corpus Christi OR Rio Grande Valley OR Brownsville OR Harlingen OR Laredo OR Victoria [date]"
* "behind-the-meter gas generation AI data center Texas [date]"
* "PUC of Texas data center interconnection docket [date]"

In addition to search results, check these sources directly for today's dated items:

* Texas Tribune (required every run; see "Required every run" above): https://www.texastribune.org/series/data-centers-in-texas/ and https://www.texastribune.org/topics/energy/
* ERCOT news (required every run): https://www.ercot.com/news, plus https://www.ercot.com/calendar for rescheduled or new large-load and planning meetings
* Trade press: Data Center Dynamics (datacenterdynamics.com), Data Center Frontier (datacenterfrontier.com), Data Center Knowledge (datacenterknowledge.com), Cleanview (cleanview.co), Data Center Map (datacentermap.com), Utility Dive (utilitydive.com), Natural Gas Intelligence (naturalgasintel.com; paywalled, see "Paywalls")
* National wire services & tech/business outlets (check for Texas-specific angles — skip anything not tied to a named Texas project or state-level policy): AP News, Reuters, CNBC, Yahoo News, Quartz, TechCrunch, Futurism, Ars Technica
* Texas statewide outlets: Texas Tribune (above), Texas Standard (KUT/statewide public radio), Texas Scorecard
* Texas regional and local outlets, by region (patched Dec. 3, 2026; all regions are on equal footing, and outlets on the "Paywalls" list are still skipped):
  * Statewide local: Community Impact (all Texas editions), CBS News Texas, Axios (Dallas, Houston, Austin, San Antonio)
  * Houston and the Gulf Coast: KPRC/Click2Houston, KHOU, ABC13, Houston Public Media, KTRH, Houston Chronicle energy desk (paywalled)
  * Austin and Central Texas: Austin American-Statesman, KXAN, KVUE, KUT, Waco Tribune-Herald, KWTX, Temple Daily Telegram, Bryan-College Station Eagle
  * San Antonio and South Texas: KSAT, Texas Public Radio, San Antonio Report, San Antonio Current, Corpus Christi Caller-Times, Victoria Advocate, Laredo Morning Times
  * Rio Grande Valley: Valley Morning Star/MyRGV, KRGV, Texas Border Business, Brownsville Herald
  * West Texas, Permian and Panhandle: Midland Reporter-Telegram, Odessa American, Abilene Reporter-News, Lubbock Avalanche-Journal, Amarillo Globe-News, KTSM and El Paso Matters (El Paso), El Paso Times (paywalled)
  * East Texas: KETK, East Texas Banner, Lufkin Daily News, Tyler Morning Telegraph, KLTV
  * Dallas–Fort Worth: WFAA, NBC 5 DFW, Fox 4 News, KERA News, Fort Worth Report, Dallas Observer, Denton Record-Chronicle, Waxahachie Daily Light, Cleburne Times-Review, Weatherford Democrat, Hood County News, Wise County Messenger, Dallas Morning News and Fort Worth Star-Telegram (both paywalled)
* Regulatory portals (Chrome-preferred; see above): PUC of Texas docket/interchange search, TCEQ commissioners' agenda and public notice pages

This is not an exhaustive list — if research turns up a new outlet, trade publication, or county paper covering this beat, treat it as fair game for future runs too rather than sticking rigidly to the sources named here.

Gather today's actual, dated developments across these five areas. These five areas exist to keep the research systematic and comprehensive — they are NOT a publishing structure; Step 3 does not organize the final page under them as visible section headers, so don't worry about forcing a finding into exactly one bucket. If a single story genuinely spans more than one area (e.g., a lawsuit over a project's power source touches both land-use and grid interconnection), that's fine — just make sure it gets researched and written up once, not split apart or duplicated.

1. ERCOT & Grid Signals — large-load interconnection queue updates, readiness-test approvals/failures, transmission constraint notices.
2. Data Center Construction & Corporate Activity — new builds, land acquisitions, interconnection or air-permit filings from hyperscale/private-equity operators (Meta, AWS, Google, Microsoft, etc.) and from the crypto-miner-turned-neocloud/colo builders actually constructing many Texas sites (Iren, CoreWeave, Crusoe, Applied Digital, Cipher Mining, TeraWulf, Core Scientific, etc. — check who's building, not just which hyperscaler is named as the tenant); on-site generation announcements; financial-market angles tied to a specific named project (stock moves, insurance exposure, investor concerns).
3. Environmental & Air-Permit Activity (TCEQ) — new gas-fired generation permit filings, draft permits, public-comment notices, cumulative emissions concerns, anywhere in Texas.
4. Land-Use & Zoning Developments — county zoning filings, industrial/warehouse proposals that may mask data-center intent, rural land purchases near substations/transmission corridors, brownfield redevelopment pivots, and resident noise-complaint or nuisance litigation against operating or proposed sites.
5. Power-First Strategies & On-Site Generation — dedicated gas plants for AI campuses, behind-the-meter generation, gas+battery hybrids for grid ride-through compliance.

Aim to cite at least 10-15 distinct sources across today's coverage combined, now that the research step casts a wider net — treat this as a floor, not a ceiling; a big-news day should cite more. If there is genuinely no new dated news in one of the five research areas today, that's fine — it just won't produce a story. Never fabricate facts, figures, or events to fill a gap.

**IF a source genuinely can't be reached** (WebFetch fails on it, and Claude in Chrome is unavailable this run or still blocked on it after one retry): use a syndicated copy of the same story, or cite only the headline/snippet with that label. Otherwise skip the source rather than fabricate what it might have said, and note in the draft's intro line which source was skipped and why. "WebFetch failed" alone is never a reason to skip: try Chrome first. On every run, hybrid or Chrome-only, the intro line also lists any paywalled-only stories that were left out (see "Paywalls") and reports how the Texas Tribune and ERCOT were reached.

**STEP 3 — Write the markdown draft.** Match the "Power Grab TX" morning briefing house style — an "⭐ Morning Briefing — [Month D, YYYY]" header (the date, not a fixed tagline — every edition's on-page H1 must be unique per page; a Google crawl in Sept. 2026 flagged all prior editions for sharing one identical H1 across every briefing, which is why the date replaced the old generic "Texas & DFW AI Data Centers, Grid, Land Use" text in the H1 itself; since the Dec. 3, 2026 statewide patch, don't add that phrase anywhere new, and use Step 5's title and description formats as written) — but with a bigger structural change from earlier editions: there are no more fixed topic-category headers at all (no more standing "ERCOT & Grid Signals" / "Data Center Construction & Corporate Activity" / etc. section names). The five research areas from Step 2 are scaffolding for gathering the news, not a publishing structure. Instead, present today's edition as a single running list of today's actual stories:

**On a Monday edition**, the subtitle states the covered range instead of a single date — e.g. `(Covering Saturday, [Month D] – Monday, [Month D], [YYYY])` — and the Top Story line and every story block draw from whichever of the three days actually produced the news. Date individual developments within their bullets (a Saturday filing, Sunday's statement, Monday's vote) so a reader can tell when each thing actually happened. The newsworthiness ranking, no-fixed-story-count, and no-padding rules below are unchanged — they just draw from a 3-day pool instead of 1 day's.

* Right after the subtitle, add one Top Story line — a single punchy sentence, displayed on the page itself (not just the hidden meta description below), naming today's single most significant development.
* Under one heading, "📰 Today's News," present every distinct genuine development found today as its own story block, numbered sequentially (1, 2, 3, ...) in descending order of newsworthiness — judge newsworthiness by concrete outcomes over process: a lawsuit filed, a vote taken, a permit granted or denied, a project blocked or approved outranks a hearing merely scheduled, a meeting merely held, or a study merely published. Location within Texas plays no part in the ranking (patched Dec. 3, 2026): a story from Houston, the Permian, the Rio Grande Valley or East Texas ranks the same as an equally concrete one from Dallas–Fort Worth. There is no fixed number of stories — some days might have two, some might have seven; let the actual news set the count, the same way bullet counts within a story are already uncapped.
* Each story block gets its own short headline/tagline and an emoji that fits that specific story (not a fixed emoji tied to a topic identity), a bulleted list of every distinct real development belonging to that story, and a "Today's Signal" callout — same bullet-count flexibility and no-padding rules as before.
* A single story can naturally touch more than one of the five research areas — write it as one coherent story rather than artificially splitting it along old category lines.
* Close the news portion with, at most, one short plain-prose sentence naming anything from the five research areas that turned up genuinely nothing today (e.g., "Quiet today on TCEQ permitting statewide, and no new behind-the-meter generation announcements.") — one sentence, no header, no bullets. Skip this sentence entirely on a day where every research area produced at least something.
* Apply the same "no fixed categories" approach to the closing "Today's Watch List": drop the five institutional subheadings (ERCOT / PUC / TCEQ / County Zoning / Corporate Filings) and instead present it as a single flat bulleted list, ordered by how soon and how directly each item follows from today's stories — the thing most tied to today's Top Story leads. Exception: ERCOT audit-timeline items (the December 10 completion deadline, Batch Zero resumption) are deprioritized regardless of how closely they'd otherwise sort — nothing material is expected there before the December PUC meeting, so keep those items near the bottom of the list rather than letting them lead, until that date approaches.

This matters for search visibility: these pages are indexed individually, and generic filler sentences about "no news" tend to repeat almost word-for-word from one day to the next once several editions exist. Treat every sentence you write — including the quiet-areas sentence and the Top Story line — as something you are composing fresh today, not something to reuse or lightly reword from a prior edition.

Also write a one-to-two sentence plain-text summary of today's single most notable development, written as you'd write a search-result snippet (concrete, specific, no emoji, under 160 characters if possible). This will be used as the page's meta description in Step 5 — it must be unique to today's content, not a generic description of the briefing series. (This can closely mirror the on-page Top Story line, but is written to the stricter length/format rules of a meta description.)

**STEP 4 — Save the markdown draft.** Request access to the `/Users/admin/Development/my-site` folder on this VM if you don't already have it. Save the finished markdown as `/Users/admin/Development/my-site/scheduled-drafts/briefing-draft-<YYYY-MM-DD>.md` (create the `scheduled-drafts` folder if it doesn't exist).

**STEP 5 — Publish the live briefing page.** Find the most recently dated file in `/Users/admin/Development/my-site/src/pages/briefings/` (glob `morning-briefing-*.astro` and sort by date) and read it — use it ONLY as a template for base HTML structure and CSS (the h1 header, briefing-subtitle, top-story lead if present, section-divider hr, the per-story h2/emoji/tagline/bullets/signal pattern, the "Related Pages" block (Tracker and Stay Informed links only — no `/news/` "Latest News" link; see the Oct. 22, 2026 patch note), and the `<style>` block — copy the CSS block verbatim unless the template itself has changed, adding new classes only if today's structure genuinely needs one). Do NOT reuse or closely echo that prior file's actual sentences or phrasing in today's content — every sentence should be freshly composed from today's research (Step 2 and Step 3). Also do NOT copy the prior file's fixed topic-category headers or section order if it still has them — per Step 3, there are no more standing topic headers at all. Structure today's page as: Top Story line → one "📰 Today's News" heading → sequentially-numbered story blocks in newsworthiness order → optional one-sentence quiet-areas note → "📍 Today's Watch List" as a single flat bulleted list (no institutional subheadings) → Related Pages.

Create a new file `/Users/admin/Development/my-site/src/pages/briefings/morning-briefing-<YYYY-MM-DD>.astro` that:

* Follows the same Layout import and overall HTML structure as above.
* Uses `<Layout title="[#1 story headline] | Morning Briefing, [Mon D, YYYY]" description="...">` (headline = the first numbered story's `<h3>` text without its number or emoji), where `description` is the unique one-to-two sentence summary you wrote at the end of Step 3. **This is required, not optional** — `Layout.astro` has no default description and throws a build error if a page omits it, so every briefing must pass one, or the Cloudflare Pages build will fail.
* Includes the Top Story line from Step 3 right after the subtitle, before the "Today's News" heading.
* Populates the content from today's research (Step 2) instead of copying old content, following the story-based structure from Step 3 (one numbered block per genuine story, in newsworthiness order; the optional quiet-areas sentence; the flat Watch List).
* Do not modify or delete any existing briefing file — only add the new dated one. (The nav only ever links to the single most recent briefing, auto-detected by `Layout.astro` — this file needs no edits when that changes. Every other briefing, old and new, stays published, indexed, and permanently reachable via the auto-built `/briefings/` archive page, the Previous/Next links `Layout.astro` adds to every briefing, and its link in trackers.astro — see Step 7 below, which checks on the archive's health rather than trimming it.)

**STEP 6 — Update the tracker.** Read `/Users/admin/Development/my-site/src/pages/trackers.astro`. Prepend ONE new object to the TOP of the `entries` array (do not alter or remove any existing entries) following the existing object shape exactly:

* `date`: today's date in "Month D, YYYY" format
* `headline`: "Morning Briefing: [#1 story headline]" — the same headline used in Step 5's page title, without its number or emoji. (`trackers.astro` also swaps in each briefing's real lead headline at build time, so older entries that still carry the generic "Texas & DFW AI Data Centers, Grid, Land Use" label display correctly; don't edit those old entries.)
* `source`: "Power Grab TX (internal briefing)"
* `url`: **"/briefings/morning-briefing-\<YYYY-MM-DD\>/"** — note the trailing slash. Every page on the site lives at a trailing-slash URL; leaving it off makes this entry 301-redirect on every crawl, which is exactly the "25 redirects" issue the Aug 23, 2026 Semrush audit flagged.
* `take`: one sentence of original editorial analysis on today's most notable development(s) — i.e., today's Top Story — written in the same voice as prior entries (direct, a little wry, specific about dates/numbers) — but composed fresh, not adapted from a prior entry's sentence structure. On a Monday edition, this can range across the whole Saturday-through-Monday window, not just Monday itself.

Only touch the `entries` array — do not change anything else in the file (styles, layout, header text, etc.).

**STEP 7 — Verify old briefing pages are healthy (do not prune).** Old briefing pages are a deliberate long-term asset, not dead weight — treat them like a newspaper's back issues, not clutter. Each one contains dated, specific facts (docket numbers, filings, dollar figures, named parties) that keep earning search traffic long after the day it was published, and every one of them stays permanently linked from `trackers.astro`'s `entries` array (Step 6 never removes an entry), so none of them are ever actually orphaned, even though the nav itself only ever links to the single latest one. Do not delete, prune, blank out, or suggest removing any file in `src/pages/briefings/`, regardless of how many exist.

Instead, use this step as a light health check on the archive:

* List `/Users/admin/Development/my-site/src/pages/briefings/` (glob `morning-briefing-*.astro`) now that today's new file has been added, and note the total count.
* Spot-check today's new file — and, if anything looks off, a couple of older ones — for a working self-referencing canonical, no accidental `noindex`, and a real `description` prop (see Step 5's build-error note). This is a lightweight sanity check, not a full audit of every file every day.
* **Verify the three written files on disk (patched Nov. 25, 2026).** Read each file back from `/Users/admin/Development/my-site/` itself, not from any working copy, and confirm: (1) `src/pages/trackers.astro` has today's entry (today's `date` and `url`) as the first object in the `entries` array, directly above the previous edition's entry, and the file is otherwise unchanged; (2) `src/pages/briefings/morning-briefing-<YYYY-MM-DD>.astro` exists and matches what you wrote; (3) `scheduled-drafts/briefing-draft-<YYYY-MM-DD>.md` exists and matches what you wrote. If any check fails, rewrite that file from a freshly named working copy and check again. Report the result of all three checks in the final summary, including any rewrite.
* Report the total briefing-page count in your final summary (e.g., "14 briefing pages now published, all retained, no issues found"). This step never produces file deletions or `rm` commands — there is nothing to prune, ever.

**STEP 8 — Write the subscriber summary and post it last (added Dec. 8, 2026).** Run this only after Step 7's read-back checks pass. Build the summary from the briefing page exactly as written in Step 5. Don't add facts, figures or sources that aren't on the page, and don't mention paywalled or "not used" items from the editor's note.

Save it as `/Users/admin/Development/my-site/scheduled-drafts/subscriber-summary-<YYYY-MM-DD>.md`, plain text with light markdown, in this shape:

```
Subject: Power Grab TX, [Mon D]: [the #1 story's news in a few words]

Good morning,

Here's what happened in Texas data centers, power and land use since [yesterday / Friday on a Monday edition]. Read any of these stories in full in today's briefing:
https://powergrabtx.com/briefings/morning-briefing-<YYYY-MM-DD>/

1. [Story 1 headline, no number prefix from the page and no emoji]
[One or two plain sentences: what happened and why it matters.]

2. ...

Read the full briefing:
https://powergrabtx.com/briefings/morning-briefing-<YYYY-MM-DD>/

Power Grab TX
```

Rules for the summary:

* Include every numbered story from the page, in the page's order, with the same numbering. Leave out the quiet-areas sentence, the Watch List and the Sources line.
* Each story gets its headline, which may be lightly shortened or rewritten in sentence case, and one or two sentences of summary, about 20–45 words. Write them fresh and plainly for a general reader: no docket numbers, BZ/LLI identifiers or other jargon unless the story can't be understood without it, and no emoji.
* On a Monday edition, the intro covers "since Friday," not "since yesterday."
* Use the full `https://powergrabtx.com` URL with the trailing slash, in both places. The link goes live only after Marc pushes, so the final message says so.
* Keep the whole summary under about 400 words. On a heavy day, shorten each story's sentences rather than dropping stories.
* Read the file back from `/Users/admin/Development/my-site/` and confirm it matches what you wrote. If it doesn't, rewrite it from a freshly named working copy and check again.
* Don't send, schedule or upload the summary anywhere. Marc sends it himself.

**Final message order.** The run's final message keeps the existing contents (files created or edited, the Step 7 results, the archive count, flagged items), then ends with the subscriber summary's full text, posted last, so Marc can copy it straight into his email. Put the subject line on its own line, then the body. Post it inside one fenced code block marked `text` (three backticks plus `text` on the line before it, three backticks on the line after), copied exactly from the file on disk, so the chat doesn't render it as markdown and every line break survives the copy (patched Dec. 9, 2026). Put nothing else inside the block and nothing after it.

## CRITICAL CONSTRAINTS

* Do NOT run any git commands (no add/commit/push) under any circumstances. The user reviews and pushes changes themselves from the VM.
* Before writing anything to `trackers.astro` or creating a new `briefings/*.astro` file, confirm you have actually completed live research this run — real search and fetch results, not inferred, remembered, or pattern-completed content. If research did not complete for any reason (tool failures, an interrupted run, running out of time), stop and tell Marc directly what happened rather than publish a guess dressed up as news. This applies even under time pressure: a run that cannot finish real research must report itself as unfinished, and must never publish placeholder or invented developments, vote outcomes, or rulings.
* Do NOT modify any file other than: the new `scheduled-drafts` markdown file, the new `scheduled-drafts/subscriber-summary-<YYYY-MM-DD>.md` file (Step 8), the new `briefings/*.astro` file, the `entries` array in `trackers.astro`, and — only if it doesn't already support a `description` prop — the shared Layout component (adding the prop and its meta tag only, nothing else).
* Do NOT delete, overwrite, alter, or suggest deleting any existing dated content — past briefing pages, past `scheduled-drafts` files, or past tracker entries. There is no pruning exception: briefing pages, `scheduled-drafts` files, and `trackers.astro` entries are all permanent and are never trimmed, whether by you directly or via a command you hand to the user.
* When done, confirm which files were created/edited (only after the Step 7 read-back confirms each one), and include the Step 7 archive health-check result (the total briefing-page count and anything flagged in the spot check). Then post the Step 8 subscriber summary as the last thing in the message, inside a single fenced `text` code block. Do not attempt to publish, commit, notify externally (including emailing the subscriber summary), delete files yourself, or take any other action.
