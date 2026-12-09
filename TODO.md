# TODO
- marketing first: blog post hacker news, linkedin, flyers (10x21cm, din lang)
- marketing: find blogs similar to the Weddingweiser (Berlin, practical city/everyday tips) and write to them (the Weddingweiser post of 27.10. is the template); angle: the VÖBB catalogue is cluttered on mobile, BibBlitz is free, needs no account and sorts libraries by distance. Targets (researched 04.11.2026, activity and contact routes not fully verified):
  - [~] loky.news (pitch mailed 05.11.2026 with `?ref=loky`; **the newsletter ran on 13.11. with `?ref=loky.news`: 70 visits between 05:06 and 07:56Z**, review 10; alias `loky.news` → `loky` added in `scripts/umami/campaigns.json` on 13.11. and the report refreshed; **review 11: 159 more visits on 13.-15.11., 229 in all; review 13: 6 more on 18.-20.11., 5 of them single page views; review 14: 6 more on 20.-22.11. (241 in all), 2 of them single page views; review 15: 10 more on 23.-25.11. (251 in all), 4 of them single page views; review 16: 4 more on 26.-29.11. (255 in all), 2 of them single page views; review 17: 2 more on 30.11.-01.12. (257 in all), both single page views; review 19: 2 more on 04.-05.12. (259 in all), both single page views**; reply from the editor not confirmed) (Pankow, Prenzlauer Berg, Weißensee, Mitte): active newsletter, reading thread "Das liest loky*land" (8.10., readers recommend books); editor-in-chief Juliane Schader, `redaktion@loky.news` (Kontakt page, checked 05.11.2026), also an anonymous "Themen-Briefkasten" on /community/; use `?ref=loky`
  - [ ] Prenzlauer Berg Nachrichten: editorial address `redaktion@prenzlauerberg-nachrichten.de` is from a 2016 document, check it on the site first
  - [ ] Tagesspiegel Leute district newsletters (Charlottenburg-Wilmersdorf ~35k, Spandau ~21k, Neukölln ~17k subscribers; 12 editions, 247k subscriptions in all): editorial, so a short story tip, not a guest post; each issue invites readers to write to the district address. Contacts read from the web versions on 17.11.2026 (`<district>@tagesspiegel.de` is the editorial address; the author changes, re-check the sign-off before writing). Start with the districts where loky* worked (Pankow, Mitte, Friedrichshain-Kreuzberg, Neukölln); without a Plus subscription only every second issue is full length
    - [ ] Pankow (Thu): Christian Hönicke, `pankow@tagesspiegel.de`, `christian.hoenicke@tagesspiegel.de`
    - [~] Mitte (Wed): **pitch mailed 17.11.2026 with `?ref=tagesspiegel`** (registered in `scripts/umami/campaigns.json`; reply not confirmed; **no visit with the ref up to 20.11. (review 13) and none on 23.11.-07.12. (reviews 15 to 19)**; one ref `tagesspiegel` for all districts, so they are not separable; no reply by 24.11., follow-up mailed 24.11. to her own address with the desk in cc; next after Friedrichshain-Kreuzberg: Pankow, Neukölln), Masha Slawinski, `mitte@tagesspiegel.de`, `masha.slawinski@extern.tagesspiegel.de` (freelancer)
    - [~] Friedrichshain-Kreuzberg (Thu): **pitch mailed 24.11.2026 with `?ref=tagesspiegel`** to the desk and the author, reply not confirmed; Robert Klages, `friedrichshain-kreuzberg@tagesspiegel.de`, `robert.klages@tagesspiegel.de`
    - [ ] Neukölln (Wed): Madlen Haarbach, `neukoelln@tagesspiegel.de`
    - [ ] Charlottenburg-Wilmersdorf (Fri): Cay Dobberke, `charlottenburg-wilmersdorf@tagesspiegel.de`, `cay.dobberke@tagesspiegel.de`
    - [ ] Spandau (Tue): André Görke, `spandau@tagesspiegel.de`
    - [ ] Steglitz-Zehlendorf (Thu): Alexander Conrad, `steglitz-zehlendorf@tagesspiegel.de`, `Alexander.Conrad@tagesspiegel.de`
    - [ ] Tempelhof-Schöneberg (Tue): Alexander Conrad, `tempelhof-schoeneberg@tagesspiegel.de`, `Alexander.Conrad@tagesspiegel.de`
    - [ ] Lichtenberg (Mon): Dominik Lenze, `lichtenberg@tagesspiegel.de`, `dominik.lenze@extern.tagesspiegel.de` (freelancer)
    - [ ] Marzahn-Hellersdorf (Tue): Julia Schmitz, `marzahn-hellersdorf@tagesspiegel.de`, `julia.schmitz@extern.tagesspiegel.de` (freelancer)
    - [ ] Treptow-Köpenick (Mon): Julia Schmitz, `treptow-koepenick@tagesspiegel.de`, `julia.schmitz@extern.tagesspiegel.de` (freelancer)
    - [ ] Reinickendorf (Wed): Nick Wilcke, `reinickendorf@tagesspiegel.de`
  - [ ] Kreuzberger Chronik (https://www.kreuzberger-chronik.de/): Kreuzberg monthly with its own newsletter, active (issue 284, Nov 2026); only a Kontakt/Impressum page, no stated submission route
  - [ ] Kiez und Kneipe (https://www.kiezundkneipe.de/): Friedrichshain-Kreuzberg monthly (print and PDF), October 2026 issue out; publisher and contact are on the Impressum / Über uns pages
  - [ ] moazin (https://www.moazin.de/, "Das Magazin für Moabit"): active, newest posts 10.-21.10.2026; no email or tip form on the start page, but a "Mitmachen" page invites people to open editorial meetings (check it plus Über Uns / Impressum for a contact)
- [ ] (I18 e-mail route, once the mail provider is set up) let Gmail send as `info@bibblitz.de` through the provider's SMTP relay, so a reply to a watch mail does not show the private Gmail address (optional; steps in `docs/shelf-watch.md`, "Domain and DNS")
- [ ] (I18) renew the Brevo API key `bibblitz-wecker` by 12.11.2027 (it also expires after 90 days without use): new key in Brevo "SMTP & API", then `fly secrets set NUXT_WATCH_BREVO_API_KEY=… -a bibblitz`
- [ ] (I18 Wecker, live since 12.11.2026, timer runs at 11:30 and 16:30 Berlin) the open todos (mail providers, health cron, legal, cleanups, review on 10.12.) are in the I18 block below

# Priorities
Three lanes, because "the app shows wrong or stale information", "visitors hit friction" and "we want the app to be better" cannot be compared on one score. Revised 04.11.2026 (Johannes). The old score (reach × severity ÷ effort) ranked the stale opening hours (I4, reach `2%*`) as a small item, because nobody could see the damage, and ranked covers (I2) last, because reach only counts visitors who hit friction and stayed (51% bounce, and bounces never show up as a problem) and effort measured Claude's coding time, which is cheap. What stays expensive is Johannes' time (decide, verify, review) and what the feature costs to keep alive afterwards.

**Order of work** (`next-todo` follows it; naming an id overrides it):
1. **Trust**: the top row that is not blocked.
2. Then alternate: the next step of the **active bet**, then the best **friction** item, then the bet again.
3. Move items between lanes when the picture changes: a friction item that turns out to show wrong information goes to Trust; a bet that session data now supports goes to Friction.

## Lane 1: Trust (wrong or stale information)
People act on it and lose trust, so no scoring and no reach: order by judgement (how many pages show it, how wrong it is). **An item is only done when it has a decay check**, something that notices when it rots again; the opening hours were fixed once and still went stale. Rule of thumb for the monthly Pi job ping (1st of the month): ask "what else can silently rot?" and add a row. Candidates: `libraries.json`, the showcase tiles (I24), VÖBB markup the scrapers depend on (selectors, the maintenance page), the filter lists in `utils/filterOptions.ts`, `server/utils/mockDetail.ts`.

| ID | Item | Seen by | Decay check | Status |
|---|---|---|---|---|
| I4 | Opening hours of the libraries (every library with a readable page, about 68 of 88, checked and fixed 02.11.; 16 were wrong) | up to ~7% of visits (library pages), none observed | monthly Pi job with ntfy (`docs/library-data.md`), first scheduled run 01.12. Open: a heartbeat, a dead job or an off Pi is silent | data fixed; decay check half done |
| I25 | Non-public school libraries (Humboldtschule, Schulbibliothek Carlo Schmid in Spandau, probably more) are not in `libraries.json`: the page says "Keine Exemplare gefunden." although VÖBB lists a copy. Moved above I23 on 05.11. (seen again, this time on a popular title) | 3 records ("Parzival" ×2, a Deadpool DVD box set), 2 libraries, 2 visits | unmarked dropped rows are logged once per name (`[availability] no libraries.json entry`), weak: the Fly logs are noisy (I32). Missing: monthly Pi check of VÖBB's library list against `libraries.json` (option B) | built 23.11. (message, badge); **25.11. Johannes: no comparison with VÖBB's library list**, the warning log is the check (readable since I32); see I37 (done) |
| I23 | Service hours (staffed times) were missing for 19 libraries whose pages list service-free times; the page said "geöffnet" while nobody is at the desk | 96 of 1209 visits (8%) opened a library page of one of them, 27% of library page views (measured 23.11.) | Gemini reads the pages, guards check the answer (`docs/library-data.md`, "Service hours"); built 23.11., runs on the Pi (monthly) | data written 23.11. (18 libraries); decay check **deployed to the Pi 23.11., dry run passed 24.11.** (20 same, silent); closes after the first scheduled run on 01.12. |
| I11 | Availability fails on SAK35371610 | one record | none: no sweep over scraped records | open |
| I12 | Title fails on SAK34234459 | one record | none | open |
| I13 | "Vollanzeige" as title on SAK15831927 | one record | none | open |

## Lane 2: Friction (problems visitors hit)
Scored, because the session reviews give real counts here. **Score = reach tier × severity ÷ build**, higher first. Re-score after each review (counts change, new items arrive); the ranking is only a guide.
- **Reach**: printed as the raw count ("n of N visits", pooled over the reviews where it appeared) and a tier: **3** = 5% or more of visits, **2** = 2-4%, **1** = under 2% or no data. The tiers are coarse on purpose: the review windows hold 39-317 visits (52 in review 3, 39 in review 4, 122 in review 5, 54 in review 6, 68 in review 7, 36 in review 8, 96 in review 9, 174 in review 10, 317 in review 11, 85 in review 12, 80 in review 13, 40 in review 14, 71 in review 15, 71 in review 16, 36 in review 17, 37 in review 18, 76 in review 19), so one visit moves a percentage by 1-3 points.
- **Severity**: 1 = extra step / convenience, 2 = dead end or wasted effort. Anything that shows wrong information is Trust.
- **Build**: 1 = one session with Claude (about 1 h incl. test), 2 = a few sessions (up to a day), 4 = more than a day, or a product decision or research comes first. The `effort:` line in the details says why and what the risk is. Rows converted from the old S/M/L keep their size (S → 1, M → 2, L → 4); re-check an S row when it comes up, the old S was "up to 2 h".
- **Carry**: what it costs to keep alive. `-` = nothing, `watch` = can break quietly (scraper heuristics, a new dependency), `chore` = needs recurring upkeep. Not part of the score; a `chore` item needs a named decay check before it is built.
- Scores within about 30% of each other are a tie, then the smaller build goes first.

| ID | Item | Reach | Tier | Sev | Build | Carry | Score |
|---|---|---|---|---|---|---|---|
| P1 | Detail page fails to load the copies: **direct landings end in the red error box in 5 of 36 cases in review 11 (14%)**, mostly iOS re-checks (I18), then in review 12 3 click-path `failed` within 10 minutes, all 2-8 s after a search, **none in review 13 (0 of 61 real views, 9 direct landings)**, **review 15: 1 of 104 views, 3 s after a search, loaded fine on re-check; 0 of about 10 direct landings; review 16: 0 of 95 views; review 17: 3 of 50 views, two `error` boxes on direct landings of one record 40 min apart and one click path 5 s after a search, all loaded fine on re-check; review 18: 1 of 40 views, 3 s after a search, loaded fine; review 19: 1 of 38 views, an `error` box on a reload 9 s after a ZIP save, loaded fine on re-check** (retry button done; 5 of 144 views failed in review 10, 3 of them before the move to Fly.io; the covers proxy is not the cause). **Severity 1 → 2 in review 11** | 26 of 1454 | 1 | 2 | 1 | - | 2 |
| P9 | "Zurück" loops between the book and the library page after a shared library link (verified 02.11.; **seen again in review 11**: a 9-press loop in 6 s on a desktop visit and a 4-view loop on an iOS one, **an 11-press loop in review 12 on the same iOS bookmark, and a fourth loop in review 13 (5 presses in 3 s, the same book again), **a fifth in review 17 (five presses in 4 s on a desktop visit that began on a library link), a sixth in review 18 (eight presses in 18 s), a seventh in review 19 (three round trips in 6 s, iOS, began on a library link)**; 12 of 317 visits in review 11 began on a library link, so the link is bookmarked, not only shared) | 7 of 773 | 1 | 2 | 1 | - | 2 |
| P16 | A search or filter tap ends in the error state because VÖBB's start page came back without a session token (5 error events in 2 visits, a retry 2 s later failed again; transient on production, cause is a hypothesis: a per-IP burst throttle; none in review 11, one each in reviews 12 and 13, both cleared by a manual retry, none in reviews 15 to 19) | 4 of 947 | 1 | 2 | 1 | watch | 2 |
| P10 | A typographic apostrophe in the query gives 0 hits ("Greg’s Tagebuch"; verified 03.11.; not seen in review 7) | ~1% | 1 | 2 | 1 | - | 2 |
| P14 | "Zurück" zig-zags between the book and the library pages: the book link on a library page adds history entries, so after comparing two libraries it takes 5 taps to reach the results (verified 09.11.; one visit pressed it 4 times in 8 s; not seen in reviews 10 to 13 and 15; review 16: one visit compared five libraries through the book link, 11 history entries, and left before pressing it) | 2 of 1043 | 1 | 2 | 1 | - | 2 |
| P4 | No useful result and no way out (0 hits, junk rows, junk rows above the real title, hits that are only e-media, "Weitere Treffer laden" that adds nothing; review 11: pasted full titles with subtitles and a load-more that stays empty seen in sessions; review 13: a whole shop page pasted into the box, an English title from a bibliography that VÖBB does not hold; review 14: a name typed without its diacritic and a pasted title with one word changed, both fixed in under 20 s; review 15: initials without dots, "Nk Jemisin" 0 hits, "N.K. Jemisin" 7, fixed in 6 s, and a two-part name with no hit; review 16: title and author in one query ("Red City by Marie Lu" 0 hits, "Red City" 14), a pasted reference and a pasted shop page, a typo that gives 18 junk rows instead of 0 hits; review 19: a pasted checklist line with a quoted title and a French title with a typo and then with its accent, both 0 hits and not held, an author not held, two typos that give junk rows, fixed in 10 and 17 s) | 48 of 1454 | 2 | 2 | 2 | watch | 2 |
| I24 | Showcase tile opens a record with one branch and nothing free (2 of 3 tiles have a single branch; verified 03.11.; tile 3 clicked in 3 of 711 visits, none since 05.11.; the 06.11. keep-or-remove decision is still open, review 11: 3 clicks, all tile 1, review 12: none, review 13 and 15: one each on tile 1, none in review 16, two in review 18, none in review 19, see the block) | 6 of 1167 | 1 | 1 | 1 | - | 1 |
| P8 | Visitors doubt the result list is complete | 17 of 1362 | 1 | 1 | 1 | - | 1 |
| P15 | Tapping the cover on the detail page does nothing (7 `cover-click` events from 5 visits in review 11, one visitor tapped three times in 15 s, none in review 12, one visit with two taps 5 s apart in review 13, none in review 15, two taps 11 s apart in review 16, one tap in review 18, none in review 19; the cover looks tappable and is not) | 10 of 1043 | 1 | 1 | 1 | - | 1 |
| I1 | People look for tools and for papers: **the catalogue does lend tools** (media type "Gerät", "BdD Werkzeug" at the Humboldt-Bibliothek, verified in review 13, see I35); an academic article by DOI (review 8) and English academic titles (review 13; review 15: one visit sent 14 of them, up to four searches a second, so probably an AI agent, a weak case; review 16: a pasted journal reference and an English data-viz reading list from ChatGPT; review 19: two pasted titles from police studies, 0 hits) it does not hold; hint only | 11 of 1414 | 1 | 1 | 1 | - | 1 |
| I21 | A ZIP typed into the search box (5 cases, verified; the third and fourth are Potsdam ZIPs, the fifth a Berlin ZIP behind an author name) | 5 cases | 1 | 1 | 1 | - | 1 |
| P5 | Filter dead ends (0 hits; one in review 10, "Azrael" + Blu-ray, two in review 11, "Siedler von Catan" + Konsolenspiel and "Känguru Chroniken" + MP3; review 12: a filter left over from the previous search; review 13: none, and a visitor who applied Deutsch on three searches in a row, the other side of that stickiness; grey-out idea would have prevented the last five; review 15: no `filter-apply` at all; review 16: 10 applies, none empty, the one flagged dead end was a typo that gives 0 hits after the reset too; review 17: "Moomin" + Computerspiel and + Konsolenspiel, both 0, tried one after the other, verified; review 19: 4 applies, none empty) | 9 of 1362 | 1 | 2 | 2 | - | 1 |
| P7 | Back button while the filter page is open leaves the results (first clean case in review 9, a weaker second one in review 10, none in review 11, a clean one and a weak one in review 12, a clean one in review 13, none in reviews 15 to 19) | 7 of 1362 | 1 | 2 | 2 | - | 1 |
| I18 | Shelf watch: people keep a standing "is it on the shelf now?" view and re-check it by hand, by re-opening the same record or search by URL (bookmark or an open tab that iOS reloads; review 9: 22 of 96 visits, review 10: about 30 of 174, review 11: about 65 of 317, review 12: about 14 of 85, review 13: about 22 of 80, review 14: about 11 of 37 real visits, seven of them on one search URL, review 15: about 21 of 71 visits, six of them on one search URL again, three iOS records re-opened 3-4 times each, review 16: about 14 of 71 visits, one iOS record re-opened three more times (six visits in two reviews), library pages re-opened from bookmarks; **Wecker 13.-23.11.: 12 opens, 5 submits, 3 confirmed, none in reviews 14 and 15, review 16: 2 opens from one browser on one record 2 h apart, no submit; 15 detail views with nothing free, review 17: no opens, 11 views with nothing free**; review 17: about 6 of 36 visits, one record re-opened for the third time in a week; review 18: about 6 of 37 visits, 1 Wecker open, no submit, 6 views with nothing free; review 19: about 10 of 76 visits, no Wecker open, 4 views with nothing free). Merged 09.11. with I8 notifications, I10 recent searches and I17 Merkliste matrix; everything in `docs/shelf-watch.md`; **live since 12.11.2026, open todos in the I18 block** | about 242 of 1402 | 3 | 1 | 4 | - | 0.75 |
| P13 | The ZIP is hard to find and unclear whether it is active: no entry on the home page, results do not say which ZIP the distances use (Reddit 04.11.; with I21 the same expectation from sessions) | 1 comment | 1 | 1 | 2 | - | 0.5 |
| I15 | Merge different versions of the same book/game (verified again: Hannibal DVDs, "Die Lücken" in reviews 7 and 10, a wall of 16 identical "Darm mit Charme" rows in review 8; **re-scored in review 10**: counted over all windows it is 8 of 589 visits, not ~3%, the old count only listed the reviews where a case was written down; two more in review 15, two in review 16, one in review 17 and one in review 19: four editions of one title, three opened back and forth) | 15 of 1402 | 1 | 2 | 4 | watch | 0.5 |
| P6 | Multi-volume series are awkward to browse (TV series are one record per disc, "Monk" in review 9; review 15: two visits looked up volumes 4, 5, 6 of "My hero academia" one search each; review 16: "Harry Potter 4", four records in two minutes; review 19: "Band 2 – Die Jagd beginnt" finds the volume at row 5 behind other series' volume 2s) | 12 of 1454 | 1 | 2 | 4 | - | 0.5 |

## Lane 3: Bets (making the app better)
Not scored: no session can ask for what it has never seen, and the value is appeal, not removed friction. **One active bet at a time**, picked by Johannes on a written hypothesis with a metric and a timebox; the rest are an unordered backlog. The evidence column says where the idea came from; check `npm run umami` once in a while whether session data now supports one (then it moves to Friction). Build and Carry as in lane 2, first guesses to revisit when a bet is picked.

**Active bet: none.** I2 (covers) was closed on 23.11.2026 (Johannes): see `# DONE` and the I2 block. Pick the next bet from the backlog below when there is room for one, with a written hypothesis, a metric and a timebox.

| ID | Idea | Evidence / source | Build | Carry | Status |
|---|---|---|---|---|---|
| I9 | Open Graph tags for link previews | inferred: the marketing push (blogs, Reddit) shares links | 1 | - | backlog |
| I16 | Store the records the app has seen (lazy catalogue); enabler for I20 | none | 2 | chore: stored availability goes stale | backlog |
| I20 | List of new Blu-rays / UHDs in my library (alerts would be 4) | Reddit comment 01.11. | 2 | chore; depends on the lazy catalogue | backlog |
| I27 | Favourite libraries ("Stammbibs"): pick a few once, show or filter only those | Reddit comment 02.11. | 2 | - | backlog |
| I19 | Loans overview with due dates and renewal (needs the VÖBB login) | Reddit request 01.11. | 4 | watch | backlog, see competitors |
| I14 | Standort column in availability | VideLibri comparison | 2 | - | backlog |
| I5 | Sort by publication date | none | 2 | - | backlog |
| I6 | Wildcard search with `*` | none; not sure VÖBB supports it | 2 | - | backlog |
| I26 | Move hosting from Vercel to a Hetzner VPS | Johannes 04.11.; Vercel 10 s limit, US host in the privacy text, cost at scale | 3 | chore: OS patches, uptime watch, own CDN cache | **done 10.11.** on Fly.io instead of Hetzner, see block |
| I29 | Vercel quota nearly used up: cache pages and `/api/detail` (Hobby: 3 h 45 min of 4 h Active CPU, 28% is bibblitz) | Johannes 06.11.; Vercel observability, 12 h | 1 | watch: cached availability is up to 5 min old | **obsolete 10.11.**: moved to Fly.io (I26), no CPU quota there |
| I30 | Dark mode (today the browser darkens the page itself and breaks contrast) | Fabian's screenshot 07.11. (DuckDuckGo, Android) | 3 | watch: every UI change in two themes, contrast audit twice | backlog; stopgap first, see block |
| I34 | AI assistants send visitors: 26 visits in 3 weeks with `?utm_source=chatgpt.com`, 20 searched a book within 30 s; the campaign report reads only `?ref=`, so they count as untagged | observation, reviews 12-16 (26 of 496 visits; 5 of 76 in review 19, one switched between ChatGPT and BibBlitz ten times in 13 minutes; 5 of 37 in review 18, one loaded the ChatGPT link nine times between titles; 2 of 36 in review 17, one person opening the link twice in a second; 4 of 71 in review 16, three of them long visits; 3 of 71 in review 15; 6 of 165 in reviews 12-13, as many as loky.news or reddit in review 13) | 1 | - | backlog, investigated 23.11.: about 11 visits in 2 months, all ChatGPT, all landing on `/`; cheap steps only (count, ask ChatGPT, Bing + `llms.txt`), see block |
| I35 | Tools are in the catalogue ("Bibliothek der Dinge", type "Gerät") and visitors search for them; nothing tells them it exists, and the row shows a tablet icon | review 13 (one visit: 3 tool searches, 6 records), review 16 (one visit: "Wasserwaage", none opened) plus the cases under I1 | 1-2 | watch: the tool stock is VÖBB's | backlog, see block |
| I38 | Students as an audience: a burst of 24 iOS sessions in 90 minutes searching English-language classics (hypothesis: a class with a reading list) | review 16 (26 of 71 visits, 26.11.), see block | 1-2 | - | backlog, hypothesis only, see block |
| I39 | Library pages with `?media=` are indexed as separate URLs (no canonical tag): two search-engine visits landed on one library page with a record in the URL | review 19 (2 of 76 visits), see block | 1 | - | backlog, hypothesis only, see block |
| I28 | Monetisation: tip jar, book affiliate links, funding, Pro mode, sponsors, libraries as customers | Johannes 05.11. | 1-4 per option | see block | backlog, not scored; first the legal and plan checks |
| I7 | Rare finds / most borrowed media for a newspaper article | marketing | | | not scored |

Details per item (labels, use the ones that apply): `evidence:` counts, queries, record IDs · `cause:` · `repro:` · `plan:` / `ideas:` · `effort:` why this size (= build), risk · `carry:` what keeps it alive · `decay:` how we notice it rotting (Trust) · `hypothesis:` / `metric:` (bets) · `open:` what to find out next · `status:`. Raw journeys: `npm run umami -- --from <date> --out <dir outside data/umami>`. **Keep this file short** (decision 25.11.2026, Johannes): a detail block holds only the most important things, **at most about 6 lines and 1,200 characters** (status, evidence in one line with the pooled count, cause, plan or open question, effort); no per-review lines, the counts live in the `Reach` cell of the lane table; a new kind of case adds one sentence at most. Closed items move to `docs/archive.md` with a one-line stub here. Skills read the priorities and one block, never the whole file. The longer texts from before the shortening are in git (`git show 81ff317:TODO.md`).

## Problems

- **P1** detail page fails to load the copies (first read as "false Keine Exemplare", which was wrong)
  - status: retry button ("Erneut versuchen") and the `failed` vs `empty` split in `detail-view` done 29.10.; **decision 29.10. (Johannes): measure first**.
  - evidence: transient VÖBB timeouts under parallel requests (limit 4.5 s in `recordFetch.ts`, large records take ~3.4 s), 26 of 1454 visits. Direct landings failed 5 of 36 in review 11 (mostly iOS re-checkers), the click path 3 of 55 in review 12, 1 of 104 in review 15, 1 of 50 in review 17 plus two `error` boxes on direct landings of one record, 1 each in reviews 18 and 19, clean in reviews 13, 14 and 16. Every failing id loads later.
  - cause: a failed fetch leaves the row without `availability` ("Standorte konnten nicht geladen werden."); `fetchDetails` awaits the row-badge fetch and makes no second attempt.
  - open: (2) one own attempt in `fetchDetails` when the awaited fetch left no copies (worst case ~9 s skeleton); (5) on a direct landing retry once on the client before the red box. Also `/media/99999999` returns a news page that we show as "Keine Exemplare gefunden." (fix: no `#R06` markup = "Eintrag nicht gefunden").
  - effort: build 1-2
- **P2** "← Zurück" does nothing on a directly opened detail page (review 29.10.2026) - done 29.10. — **closed, details in `docs/archive.md`**
- **P3** results get lost when going back via the logo (review 28.10.2026, quantified 29.10.) - resolved 29.10., decision: the logo keeps clearing the results — **closed, details in `docs/archive.md`**
- **P4** searches with no useful result and no way out
  - evidence: 48 of 1454 visits. Kinds: over-specified queries (VÖBB needs every word: pasted subtitles, a diacritic typed plain, initials without dots "Nk Jemisin", title and author in one query, extra words), a pasted reference or shop page, a typo that gives junk rows, junk rows instead of or above the real title ("Die Lücken", "Bretmam"), hits that are only e-media (page says "Keine Treffer", no hint), "Weitere Treffer laden" that adds nothing ("Accelerando": pages 2-4 hold 0, 1, 0 rows), whole shop pages pasted. Most visitors recover within 20 s by dropping words.
  - ideas: rank rows containing all query words first; on 0 hits retry without the subtitle or trailing words and say so (saves only some cases); hint when no row contains a query word; fetch the next page when a page yields no row (bounded, 2 requests).
  - effort: build 2, carry watch (a retry costs another ~3 s VÖBB request; VÖBB has no spell check)
- **P5** filter dead ends
  - status: "Spiel" renamed "Gesellschaftsspiel" 28.10.
  - evidence: 7 dead ends (0 hits) in 1111 visits (0.7%); the filter is opened in 17-30% of searching visits. A filter stays on for the next typed search (German titles with Englisch + Buch gave 0), while another visitor re-applied Deutsch three times: both sides of "should a new query keep the language filter?" are open. Nothing says a filter is active; one apply changed nothing (19 of 19).
  - open: grey out (not hide) chips with 0 hits (`resolveFilterIds` knows); merge Konsolenspiel + Computerspiel into "Videospiel"; decide the stickiness.
  - effort: build 2
- **P6** multi-volume series are awkward to browse
  - evidence: 12 of 1454 visits: "Yona Prinzessin 1." lists volumes in relevance order (1, 26, 11, 33, 22), "My hero academia 4" has the volume at row 15 of 17 (one visitor typed the ISBN, two in review 15 searched volumes 4, 5, 6 one by one, one with VÖBB's own ". - 4." notation), TV series are one record per disc ("Monk"). Related to I15.
  - ideas: strip the ". - <volume>." suffix and show the volume as a label (build 1, `catalogText.ts` + test); sorting volumes follows VÖBB's order (build 4).
- **P7** the back button while the filter page is open leaves the results
  - evidence: 7 of 1071 visits; verified 30.10.: open the filter, `history.back()` closes it together with the results page (the dialog is not a history entry).
  - ideas: push a history state (or `?filter=1`) when the dialog opens and close it on `popstate`.
  - effort: build 2 (`FilterPage.vue` + test); risk: double history entries when closed with "Schließen"
- **P8** visitors doubt that the result list is complete
  - evidence: the FAQ item `fewer-results` is the most opened one (13% of visits in review 4, 17 of 1249 after a result list). A list shows nothing about what is left out (e-media, box sets, multi-volume records, see docs/search-and-filters.md), so a short list reads as "not found". Cause is a hypothesis.
  - ideas: one-line hint under the list pointing to that FAQ item (build 1); a count of hidden rows ("3 weitere Treffer (E-Medien, Boxsets) ausgeblendet", build 2); first ask whether having no hint was deliberate.
- **P9** "Zurück" loops between the book and the library page after a shared library link (a hole in the P2 fix)
  - evidence: 4 loops in 482 visits (up to 11 presses in 13 s), all iOS or bookmark users; the same bookmarked book at one library three times in three weeks.
  - cause (verified 02.11.): the fallback in `AppNavbar.vue` `router.push`es the book from a library page without history, so "Zurück" flips between the two pages.
  - plan: `router.replace` for the fallback (one line plus a test in `test/nuxt/navbar-back.test.ts`; "Zurück" on the book then goes to `/`); also covers P14. Build 1, open.
- **P10** a typographic apostrophe in the query gives 0 hits
  - evidence: ~1% of visits. iOS and some Android keyboards turn `'` into `’`: "Greg’s Tagebuch" gives 0 hits, "Gregs Tagebuch" 11 rows (verified 03.11. via `/api/search`).
  - plan: in `search.get.ts` map U+2018, U+2019, U+02BC and U+00B4 to `'` (typographic quotes „ “ ” are the same family), unit test with this title. Build 1, open.
- **P11** the search says "keine Treffer" for ordinary words, probably when VÖBB answers with a page that is not a result list (review 7, 04.11.2026; **unverified**) — **closed, details in `docs/archive.md`**
- **P12** "Ausgeliehen (2 Tage)" can be read as "out for 2 days" instead of "back in 2 days" (Reddit comment, 04.11.2026, r/berlin launch thread) — **closed, details in `docs/archive.md`**
- **P13** the ZIP entry is hard to find and it is unclear whether the ZIP is active (Reddit comment, 04.11.)
  - problem: distances and the "Verfügbar (3 km)" badges depend on the ZIP, but nothing on the home page or the result list says which ZIP applies (10178 by default, silently); wrong-looking distances read as a bug. 54% of detail views run on the default ZIP.
  - cause (verified in code): `ZipCode.vue` is mounted only on the detail page.
  - ideas: one line under the search once results exist ("Entfernung ab PLZ 10178 · ändern", "Standard-PLZ" when default) that opens the existing `ZipCode` input; build it with I21. Alternative: a ZIP chip in the navbar.
  - effort: build 2; open: placement on mobile, baseline of `zip-save` first
- **P14** "Zurück" zig-zags between the book and the library pages (same family as P9)
  - problem: after comparing libraries for one book, "Zurück" takes 5 taps to reach the results (library, book, library, book, results). 2 of 894 visits; verified 09.11. The compare-by-book-link habit is real: one visit did it five times in 55 s (review 16).
  - cause: the book link on the library page (`library/[id].vue`) pushes a new history entry and `goBack` does `router.back()`.
  - plan: in the same change as P9: when the link points to the page the visitor came from, go back instead of pushing (or `router.replace`); test both. Build 1.
- **P15** tapping the cover on the detail page does nothing
  - evidence: 8 of 752 visits (`cover-click`, up to three taps in 15 s); the event exists to decide on a lightbox.
  - idea: a tap opens `/api/cover/<id>?size=l` (~56 kB) in a `<dialog>` (check that `l` exists whenever `s` does). Build 1, carry none; build when next in line.

- **P16** a search or filter tap ends in the error state: VÖBB's start page came back without a session token
  - evidence: 4 of 656 visits, always transient (production answers every replay). On localhost about 6 searches in 20 s gave HTTP 500 `Session-Token oder Action-URL nicht gefunden.` for ~10 min.
  - cause (hypothesis): a per-IP burst throttle; every tap is a fresh session of 3+ requests, and on Fly all visitors share one IP.
  - plan (open): log the page title and size when the token is missing; one automatic retry after ~1.5 s; read the `error: 1` share in `npm run umami`. Build 1, carry watch.
  - open: per IP or per session, and how long the throttle lasts

# Contemplating / Ideas
- **I1** people look for tools and for papers
  - evidence: 7 of 1123 visits. The premise "the catalogue holds no tools" was wrong (verified 20.11.): VÖBB lends tools as media type "Gerät" ("Bibliothek der Dinge", shelf mark "BdD Werkzeug", e.g. Humboldt-Bibliothek: "Stichsäge" 7 rows); the tool searchers were served, see I35. Academic articles by DOI and English academic titles the catalogue does not hold.
  - idea: a hint that VÖBB holds media only; watch whether it recurs. Build 1.
- **I2** covers for books, e.g. https://www.voebb.de/vlb/cover/<isbn-wo-dashes>/m 200ms or open library https://covers.openlibrary.org/b/isbn/0385472579-M.jpg 600ms — **closed, details in `docs/archive.md`**
- **I4** keep opening hours and service hours of the libraries up to date
  - status: data fixed 02.11. (16 of ~68 libraries had wrong hours; `npm run libraries:check` reads every library's page). Monthly Pi job (1st, 09:00; ntfy on differences, dead links, crash) installed 02.11., first scheduled run 01.12. Convention in `docs/library-data.md`: `opening_hours` = building open, `service_hours` = staffed.
  - weak spot: a dead cron job or an off Pi is silent. **Decision 16.11. (Johannes): wait for the first run on 01.12., no heartbeat now.** On 01.12.: read `~/bibblitz-check/run.log` and ntfy; if it ran, pick a heartbeat (1: healthchecks.io ping from `run.sh`, build 1, recommended; 2: heartbeat via the Fly timer + Supabase, build 2; 3: monthly "all fine" ntfy, not a real decay check); if not, fix the cron line first. The row stays open until a heartbeat exists.
- **I5** sort by publication date
  - VÖBB's results page sorts by Relevanz, Titel, Verfasser, Jahr abwärts/aufwärts (publication year only, no acquisition date), so it would be a new scrape step (press the sort button after the search, like the filter). Sorting only the loaded rows would mislead. Build 2, no evidence.
- **I6** wildcard search with `*` / `?`
  - checked 20.11. on production: VÖBB treats `?` and `*` as wildcards ("Berliner Wasserstr*" 11 rows, "Berliner Wasserstra?en" 19, plain 16). What `?` stands for and whether `*` works only at the end is untested; no visitor asked. Next: one proper test (build 1), then decide.
- **I7** seltenes fundstück / meistausgeliehene medien für artikel in der zeitung (marketing, not scored)
- **I8** instant notifications when available: merged into I18 on 09.11.2026 (options 5-7 in `docs/shelf-watch.md`)
- **I9** Open Graph tags for link previews
  - evidence: about 32 of 335 visits begin on a record, partly shared links; whether a preview mattered is not measurable. Build 1.
- **I10** show people their recent searches: merged into I18 on 09.11.2026 (option 3 in `docs/shelf-watch.md`; dropped 29.10., reopen condition met in reviews 8 and 9)
- **I11** wrong availability text on records with a "Zusatzinfos" column (SAK35371610, SAK03125393)
  - cause (verified 25.11.): `parseAvailabilityTable` reads the status from the last cell; with a 6th column "Zusatzinfos" the badge shows "Notizen" or "Sammlung KiJu DDR" instead of "Verfügbar", `daysToWait` is 999 (a Wecker never fires). 1 of 99 sampled records (ZLB special collections). The order column is read correctly.
  - proposed (option 1, waiting for Johannes' pick): status from the "Verfügbarkeit" column by header, plus a once-per-text warning for unknown states (the decay check); tests with both real rows. Build 1.
- **I12** title fails on SAK34234459: what exactly is wrong is not noted, re-check first (`catalogText.ts`, a real record into the unit tests). Build 1-2.
- **I13** "Vollanzeige" shown as title on SAK15831927: re-check first (`catalogText.ts`, a real record into the unit tests). Build 1-2.
- (I11–I13) effort: M each, scraping edge cases in `utils/shelfmark.ts` / `catalogText.ts`; a real record goes into the unit tests
- **I14** Standort column / shelf mark in availability
  - evidence: one visit searched by shelf mark ("Signatur: Ja 536", 0 hits); VideLibri lists the signature as a search field. Unclear what it should show (the signature is not unique for Magazin, see DROPPED). Build 2, floor.
- **I15** merging different versions of the same book/game
  - evidence: 15 of 1402 visits. "Lieben knausgard": 4 look-alike rows, the one with copies is row 5; "Yeasteryear": six rows of one novel, all six opened in 33 s, the last has the copies; "Darm mit Charme": 16 identical rows; later: "Die Brüder Löwenherz" about 14 records in 100 s, "Never Let Me Go" five rows in 40 s, "The yellow wallpaper" four in 25 s, "Malina" nine in 60 s, "Dungeon Crawler Carl" four look-alikes, all lent out (two visitors in a week, no Wecker opened).
  - cheap first step (build 1): load the badges of the first 10-12 rows in the background (~12 instead of ~6 VÖBB requests per search), then see whether people still click through look-alikes. Real merge (build 4): group by title + author + media type ("5 Ausgaben · 22 verfügbar"); open: which id the row links to, risk of merging different works. Sorting rows by availability was rejected (rows jump while badges load).
- **I25** copies only in non-public (school) libraries were hidden ("Keine Exemplare gefunden.")
  - done 23.11. (Johannes, option A): the detail page says "Nur in einer Schulbibliothek ohne öffentlichen Zugang." plus "Laut VÖBB bestellbar, bitte im VÖBB-Katalog prüfen." or "Nicht bestellbar." (from VÖBB's order cell); the row badge says "Nur in Schulbibliothek". Dropped rows with the marker "(nicht oeffentlich)" are counted by `summarizeDroppedBranches`. Records: "Parzival" ×2, a Deadpool DVD box.
  - decision 25.11. (Johannes): no Pi comparison of VÖBB's library list; the decay check is the `[availability] no libraries.json entry` warning (readable since I32).
  - open: Johannes to try a real order of a Carlo Schmid copy (`/media/35297029`); if it fails, change the text to the "nicht bestellbar" wording. The row badge was only unit-tested.
- **I16** store the records the app has seen (lazy catalogue)
  - idea: upsert id, title, author, year, ISBN, media type (no availability) whenever search or detail return a record. Gives ISBN dedupe for I15, SEO pages, typo hints (P4) and the base for I20. A full copy of VÖBB (~3 million titles, no bulk export) is not worth it.
  - open: ask VÖBB/Open Data Berlin for a dump (none found); storage (Supabase free tier is enough). Build 2, carry: stored availability goes stale; catalogue data only, no GDPR issue.
- **I17** wishlist (Merkliste) connection and a "which library is worth a visit" overview (drongo, 30.10. and 09.11.2026): merged into I18 on 09.11.2026 (quotes, the two jobs and options 4 and 8 in `docs/shelf-watch.md`)
- **I18** shelf watch (Wecker): returning visitors re-open the same record or search as a standing "is it on the shelf now?" view. **Details, evidence, options: `docs/shelf-watch.md`**
  - evidence: about 185 of 1111 visits (17%) re-check by URL, all mobile, mostly iOS. Of 21 classifiable record re-checkers about 10 keep a title that is free near them, 11 wait for a near copy. Cause is a hypothesis (bookmark, or a tab iOS reloads). Wecker funnel 13.-23.11.: 12 opens, 5 submits, 3 confirmed.
  - status: **live since 12.11.2026** (e-mail route with Brevo + Supabase, timer 11:30 and 16:30 Berlin in `server/plugins/watch-timer.ts`, ntfy after runs and on confirm, Umami events `watch-*`, privacy text deployed). Constraint (Johannes 09.11.): a loan can be renewed 2-3 times, so a due date is only the earliest return.
  - open todos: look at the confirmation mail in Protonmail, Gmail, iCloud (spam, SPF/DKIM, `List-Unsubscribe`); Pi cron for `GET /api/watch/health` (daily); legal check of the processing agreements (Supabase, Brevo) and Brevo's tracking; cleanups (`MOCK_VOEBB=0` in the local `.env`, old `SUPABASE_*` vars, dead `server/routes/robots.txt.ts`); renew the Brevo key by 12.11.2027; **review on 10.12.2026**: 5+ confirmed watches = keep the timer, 2-4 = by hand, fewer than 2 = remove the button.
  - effort: build 4 (a product decision first)
- **I19** loans overview with due dates and renewal (needs the VÖBB login)
  - evidence: one Reddit comment 01.11. (floor); the commenter probably uses VÖPP (free unofficial iPhone/Mac app, no servers, credentials in the Keychain). Related: I17 (drongo). Standing position: no login (credentials would pass through our server, the scraper breaks on every VÖBB change); a browser-side variant is unlikely (CORS).
  - open: say consciously "search without login" (Reddit reply, a line in the FAQ `data-storage`) or open the product decision. Build 4, carry watch.
- **I20** list or alert for new Blu-rays / UHDs in my library (Reddit comment 01.11.)
  - evidence: one comment (floor). VÖBB has no usable "new" source: the Neuerwerbungen page is a ~16-title teaser per category without dates, results sort only by publication year, record ids grow roughly with creation but probing is too heavy.
  - plan if built: a daily job searches Medienart "Ultra HD Blu-ray" / "Blu-ray Disc" for the current year ("Jahr abwärts"), stores ids with a first-seen date in the I16 table, new = not seen before; a page "Neu im Bestand" per type and library; alerts later (shared with I18). Limits: the date is first-seen, no baseline on the first run.
  - effort: build 2 for the pull view (needs I16), 4 for alerts; carry chore
- **I21** a ZIP typed into the search box
  - evidence: 5 cases in 958 visits (0.5%), verified (also a ZIP behind a name, "Markus Gabriel, 13086"; two Potsdam ZIPs). Cause: the search box reads as the one input; the ZIP entry exists only on the detail and library page.
  - idea: a query that is only a ZIP from `app/assets/berlinZipCodes.json` is not sent to VÖBB; offer "PLZ speichern" (same validation as `ZipCode.vue`) and say why; build it with P13. Risk: a numeric title that is also a ZIP ("trotzdem suchen"). Build 1.

- **I23** service hours (staffed times) missing for libraries with service-free times
  - problem: a library page said "geöffnet" while nobody was at the desk (no registration, no card extension, no printing): wasted trip. 96 of 1209 visits (8%) opened an affected library page.
  - built 23.11. (Johannes: "do all automatically, I only check what is suspicious"): Gemini reads the page text twice on two models, guards decide (quotes appear in the page, opening hours match, service-free times inside the opening time, one staffed range, both runs agree; `scripts/libraries/serviceHours.mjs`, 19 tests). 18 libraries written to `libraries.json`; "eingeschränkter Service" counts as no staff; a changed result is reported, never overwritten. Details in `docs/library-data.md`.
  - decay check: monthly Pi step (deployed and dry-run 23./24.11.: 24 of 24 read, 20 same, silent). **Open:** the row closes when the first scheduled run on 01.12. ran by itself and shows `same` (`~/bibblitz-check/run.log`); a `changed` message means: read the page, update `libraries.json`, deploy and `scp` it to the Pi. The three ZLB libraries and temporary schedules are not compared; Gemini's free quota is shared with fungio.
- **I36** opening hours of Stadtteilbibliothek Adlershof Stefan Heym differ from its page (found 23.11.2026 by a manual `npm run libraries:check`, 3 weeks after the I4 fix) — **closed, details in `docs/archive.md`**
- **I37** VÖBB's "Tempelhof-Schoeneberg: Bibliothek Schöneberg" was shown as Stadtteilbibliothek Schöneberg-Nord (found 25.11.2026 while looking at I25) — **closed, details in `docs/archive.md`**
- **I24** a showcase tile opens a record with one branch and nothing free
  - problem: the showcase is a first-time visitor's first click; its third tile (07235286) shows one branch, borrowed, the least useful demo. Verified 03.11. 4 clicks in 47 home landings (9%) then; 0 clicks in 37 real visits in review 14.
  - done 04.11.: tile 2 swapped to 01354361 (6 branches, 5 free, cover). Tile 3 is still the one-branch record.
  - open: moot if the showcase goes at the 06.11. re-check (rule in `docs/analytics.md`: keep at about 3-5% of home sessions); otherwise swap tile 3 for a title with many branches (build 1; availability changes daily, so a good tile can turn bad).
- **I26** move hosting from Vercel to a cheaper, more scalable host (Hetzner VPS), idea 04.11.2026 — **closed, details in `docs/archive.md`**
- **I27** favourite libraries ("Stammbibs"): save a few once, then show or filter only those (Reddit comment 02.11.)
  - problem: someone who borrows at 1-3 libraries sees all branches sorted by distance from a ZIP, which fails when the library of choice is not the nearest. Evidence: one comment (u/Klongbro: "man sucht sich einmal seine Stamm bibs raus und die merkt er sich") plus one session (an Android visitor pressed "Weitere Treffer laden" 20 times and opened the library page of one library for six records, the job "which of these does my library hold"). Related: I17, I20, P13.
  - idea: a star on a branch row or library page saves it in `localStorage` (like `bibblitz_zip`); starred branches go on top or a toggle "Nur meine Bibliotheken"; the row badge counts only starred branches when any exist. No new VÖBB request.
  - open: filter or remembered favourites as the real need; interaction with ZIP sorting; the privacy page should name the stored IDs. Build 2, carry none, backlog.
- **I28** how could BibBlitz earn money (Johannes' ideas 05.11.)
  - frame: an operator item; every option is judged against the pitch (free, no account, no tracking, sorted by distance). Traffic is small (~370 visitors in 90 days at 09.10.), so per-visit income is cents; only funding or a customer is a different order of magnitude. First demand signal 09.11.: Fabian asked unprompted "Wo kann man das Projekt unterstützen?" (no support link exists yet).
  - options: (1) tip jar (Ko-fi, Liberapay, PayPal.me), build 1, cheapest test, event `support-click`, drop if fewer than 5 clicks in 4 weeks; (2) affiliate links for buying the book, weak fit, only in the "nothing free nearby" state, marked as ad, build 2, earns under €1/month today; (3) Pro mode (alerts, loans overview, synced favourites), breaks "no account", build 4; (4) Patreon/Steady, build 1-2, not before a tip jar shows demand; (5) funding/grants (Prototype Fund needs an open licence: the repo is public but has no LICENSE file; Berlin civic-tech programmes), the only route that pays a real sum; (6) libraries or VÖBB as customers (widget, anonymised "searched but not found" report), long sales cycles, needs VÖBB's consent; (7) one local bookshop as flat-fee sponsor, build 1; (8) portfolio piece for the move into product management, no revenue; rejected for now: display ads, selling data.
  - preconditions for any: read the VÖBB terms and ask VÖBB (scraping, cover sources, commercial use); Vercel Hobby is non-commercial (moot since Fly, check Fly's terms); Gewerbe/tax adviser (donations); every outbound partner needs a privacy-page line.
  - suggested order: clear VÖBB terms and plan; tip jar as a 1-hour experiment; check Prototype Fund and Berlin funding in parallel (needs a licence decision); affiliate only after that and only in the "nothing free nearby" state; Pro mode only with I8/I19 and a login decision; talk to one library contact.
  - open: the goal (cover hosting, about €0-20/month, or pay Johannes' time), the licence, whether to run a business at all. Backlog, nothing built.
- **I29** Vercel quota (Fluid Active CPU, Hobby) nearly used up: cache pages and detail responses (analysis 06.11.2026) — **closed, details in `docs/archive.md`**
- **I30** dark mode (Fabian's screenshot, 07.11.)
  - problem: a dark phone theme gets a page the browser darkened by itself (Android "algorithmic darkening", DuckDuckGo): the "Zurück" arrow and location icon are dark blue on near-black, the VÖBB arrow almost disappears. That breaks the WCAG AA rule for these visitors. Reach unknown (Umami does not record the colour scheme).
  - options: (1) stopgap, `<meta name="color-scheme" content="only light">` in `nuxt.config.ts`, build 1, **not verified** that DuckDuckGo's Android WebView honours it (check on a real phone; commit 884641f set `color-scheme: light` on `html` for the Claude browser pane only); (2) real dark mode with `dark:` variants, dark map tiles, build 3, best together with the design tokens (`docs/design-backlog.md` item 6).
  - carry: every UI change in both themes, `scripts/contrast-audit.js` for both. Order: 1 now, 2 after the tokens. Backlog.
- **I31** cover cache on the server (10.11.2026, after the move to Fly.io) — **closed, details in `docs/archive.md`**
- **I32** Fly logs are unreadable: a debug line floods them (found 13.11.2026 while looking for the cause of P16) — **closed, details in `docs/archive.md`**
- **I33** the Wecker token ends up in Umami (review 11, 16.11.2026; Trust lane, listed here because the detail blocks sit by id) — **closed, details in `docs/archive.md`**
- **I34** AI assistants send visitors
  - evidence: about 30 visits in 3 weeks carry `?utm_source=chatgpt.com` (7 in 23.-30.11., 2 on 01.12., 5 on 01.-02.12., 5 on 03.-06.12.; the longest: ten searches, ten library maps, the ChatGPT link loaded nine times between titles), all landing on `/`, so people retype titles; 22 of 29 searched within seconds; no other assistant sets a tag, the campaign report reads only `?ref=`. Untagged direct landings on `/?q=<title>` (4 of 36 visits in review 17) and on a record with `?q=yellowface` match ChatGPT's deep links, so the real AI traffic may be larger (hypothesis).
  - tested 23.11. (Johannes, five German prompts): ChatGPT names BibBlitz in 5 of 5 answers and deep-links `/?q=<title>`; Gemini 2 of 5, Perplexity and Claude 1 of 5, from third-party pages (Weddingweiser, forum.zlb.de). The lever is mentions on other sites, not on-site markup.
  - decisions 23.11. (Johannes): no "VÖBB" in the page title or description (do not reopen); no Search Console/Bing Webmaster; `llms.txt` and JSON-LD dropped; mentions are worked as campaigns (Tagesspiegel), keep tagging `?ref=`; one more home-page FAQ item ("Was ist der Unterschied zur VÖBB-Suche?" or "Gibt es eine App?"), Johannes writes it, short true sentences because assistants quote the FAQ.
  - plan: count `utm_source` in `campaigns.mjs` as an "AI assistants" row (build 1); repeat the prompt test quarterly; later: ask Claude, ChatGPT, Perplexity to open `https://www.bibblitz.de/` (Claude "could not open bibblitz.de"; 200 for their agents, bare domain 308 to www, no `<h1>`). **Revisit when AI visits reach 5 a week for two weeks (looks met on 01.12.: about 6, then 8 a week, 5 more by 02.12., 5 by 06.12.), or on 10.12.**
  - status: backlog, watch; not a campaign
- **I35** tools ("Bibliothek der Dinge") are in the catalogue and visitors look for them (reframes I1)
  - evidence: one visitor (18.11.) searched three tools, opened six "Gerät" records (Humboldt-Bibliothek, Reinickendorf, "BdD Werkzeug"); verified 20.11. Another (26.11.) typed "Leitungsfinder" (typo, 0 hits), then "Wasserwaage": 17 rows with real tools (verified), none opened. Nothing tells visitors tools exist: no chip, no quick search, and the row shows a tablet icon shared with Tonie boxes (`utils/mediaTypeMapping.ts`). Lending tools is probably little known (marketing angle, hypothesis).
  - ideas (none built): a "Werkzeug" quick-search chip or a "Gerät" filter chip (not among the 14 chips today); a tool icon for shelf marks starting with "BdD"; a line on the library pages of libraries that lend tools.
  - open: how many Geräte and in which libraries (not measured); whether "Gerät" works as a VÖBB facet value (`utils/mediaTypeFacet.ts`). Build 1-2, carry watch, backlog, not scored.
- **I38** students as an audience (observation, review 16)
  - evidence: on 26.11., 11:51-13:17Z, 26 visits from 24 sessions, all iOS and direct, searched English classics ("The yellow wallpaper", "East of Eden", "Metamorphosis", "The house on mango street", "Gigi"); several phones opened the same records within minutes. The filter was used (10 applies) and 21 `voebb-click` events came against 95 detail views. Hypothesis only: a class with a reading list.
  - why it matters: an audience that needs English editions, the filter and a quick way to VÖBB; VÖBB files English classics under German titles ("Der Tod des Iwan Iljitsch" for "Ivan Ilych"), so English spellings find nothing (P4).
  - open: whether it repeats; a teacher or school contact would be a campaign target. Build 1-2 if anything (a hint for English titles).

- **I39** library pages with `?media=` look like separate pages to search engines (observation, review 19)
  - evidence: two first-time visits from DuckDuckGo and Google landed on a library page whose URL carries `?media=<id>` (the same record both times, not a search for it), both left at once. `grep canonical app nuxt.config.ts` finds nothing, so every record/library pair is its own URL.
  - why it matters: the same library page can rank many times and the visitor lands next to a record they did not look for.
  - plan: a `<link rel="canonical">` to `/library/<id>` without the query on the library page (the `?media=` param itself stays, the book link on the library page needs it, see P9). Build 1; re-count such landings in the reviews.

# Competitors

## VideLibri (videlibri.de, checked 30.10.2026)
Read from the website, the F-Droid changelog and the aDISWeb templates in `benibela/videlibri` on GitHub (`data/libraries/templates/aDISWeb`). The app itself was not run, so everything below comes from the docs and the code, not from using it. Open whether VÖBB uses the generic aDISWeb template or its own (changelog says "aDIS/VÖBB").
- **What it is**: a client for the user's library account (GPL, one developer, Linux/Windows/Android), not a catalogue. It logs in and scrapes voebb.de like BibBlitz does. Updates break when VÖBB changes its pages (2.958 on 23.05.2026 fixed "search and ordering" for aDIS/VÖBB; the user quoted in I17 said it only renews loans now, probably an old version).
- **What it does for the user**: automatic renewal of all loans, due-date warnings from local data, catalogue search with reserve/order when logged in, a local book list (wish/reading list), search across 1,000+ libraries and 20 OPAC systems, Linux e-mail reports, statistics, BibTeX export.
- **Search**: structured fields (title, author, keyword, ISBN, free text, signature, year) plus filters (media type, branch, location, language); same VÖBB ranking as ours, no own index or typo tolerance. The result row status comes from VÖBB's traffic-light image (green/red/info) for the whole catalogue, not per branch and not by distance. The detail page reads per copy: branch, Standort, signature, barcode, loan type, status; no due date field.
- **What it cannot do**: compare libraries, show a map, say which library is worth a visit, rank by distance to the user; no browser version (install needed, reduced Android feature set); the book list is local, not VÖBB's Merkliste (not confirmed in the code, not looked for).
- **Where BibBlitz is ahead**: no install, availability per branch with distance to the user's ZIP, cleaned titles/authors/media types, language and media-type filter in one dialog, ISBN normalisation.
- **Where VideLibri is ahead**: account functions (renewal, reserve, order), targeted search fields and year/branch filters, Standort and signature per copy.
- **Ideas for BibBlitz** (not scored): branch filter "only in my library" (check first whether VÖBB offers the branch as a facet, fits I17); Standort/signature per copy (I14); targeted author/year search only if the data asks for it (author click had 2 events in 90 days). The gap VideLibri leaves is the one in I17: wishlist crossed with availability per library on a map.
- **Not to copy**: account/login features. Credentials would pass through our server, and VideLibri shows that this breaks with every VÖBB change.

## VÖPP (voepp.de, checked 01.11.2026)
Read from the iphone-ticker.de article (17.07.2026), the r/berlin post as an archived mirror (about 06.07.2026, 22 points, 4 comments) and the comments there. The app and its GitHub repo (`noestreich/voebbar`) were not run or read, so everything below is what the sources say.
- **What it is**: a free, unofficial iPhone (iOS 16+) and Mac app for the user's VÖBB account, by one developer (u/-drengen-, "mostly vibecoded"; the App Store lists aketo GmbH), open source. Like VideLibri it reads voebb.de directly, so it breaks when VÖBB changes its pages and shows the last loaded data when VÖBB is down.
- **What it does for the user**: loans of several accounts in one list sorted by due date and coloured by urgency, open fees, renewal of eligible items (it checks first whether renewal is possible), a reminder before the due date, cards added by barcode scan. No own servers, no ads, no tracking, no account; card number and password stay in the iPhone Keychain.
- **What the sources do not mention**: catalogue search or availability per branch (it looks like an account tool, not a search), Android, a web version.
- **Reactions in the thread**: u/6ohm found the features not relevant and asked for alerts about new Blu-rays/UHDs in the library (I20); u/Philip10967 liked the macOS menu bar app but said pasting into the login fields is blocked, so a password manager cannot be used.
- **Relation to BibBlitz**: complementary, not a rival. VÖPP serves "what do I have and when is it due" after borrowing, BibBlitz "which library has it now" before borrowing. I19 (a Reddit commenter, probably about VÖPP) asks for both in one place. Its model, credentials only on the device, works because it is a native app; a website cannot copy it (see I19).
- **Ideas for BibBlitz** (not scored): a FAQ entry "Kann ich hier verlängern?" that says no and points to VÖPP and VideLibri (S, links only; check first that the apps stay maintained); watch whether people ask for account features again after that.

# DONE
- I37 (25.11.): VÖBB's "Bibliothek Schöneberg" (9% of sampled records) is matched to Mittelpunktbibliothek Schöneberg instead of Schöneberg-Nord; exact-name matching with `voebb_name` aliases replaces the "contains" fallback, snapshot test over VÖBB's 80 library names; the unknown-name warning is the decay check
- I32 (25.11.): the empty-media-type line (93 of the last 100 Fly log lines, 6 per home-page render from the server-rendered showcase tiles) is gone, unknown non-empty types are logged once. Closed by Johannes: the server-render search error and the scraper failure lines are not built. I25's list comparison dropped by decision, I37 added (Schöneberg match)
- I36 (24.11.): Adlershof opening hours corrected (Tue, Thu 12:00, Fri 10-16); the monthly Pi job covers it; the temporary closure 09.11.-07.12. (move) is modelled since 24.11. as `closures`, filled by hand for 25 libraries (Christmas, Schäfersee from 14.12., single days); the check does not read them
- I23 (23.11.): service hours for 18 libraries filled by Gemini (two models, guarded: quotes in the text, opening hours match, one staffed range, runs agree) with no manual table; monthly Pi step built (`run.sh`, `service.mjs`), not yet deployed to the Pi; the Trust row stays open until the first scheduled run shows `same`
- I25 (23.11.): records whose only copies sit in non-public school libraries say so ("Nur in einer Schulbibliothek ohne öffentlichen Zugang", bestellbar or not by VÖBB's order cell) instead of "Keine Exemplare gefunden.", row badge "Nur in Schulbibliothek"; the Trust row stays open until the Pi check of VÖBB's library list exists
- I2 covers closed (23.11.2026, Johannes): live since 04.11. as built (VÖBB image through our proxy). **Decided: no ask to VÖBB** (the Referer workaround stays, the legal risk is accepted, no DNB switch) and **no bet read-out** (people asked for covers and it looks better, that is enough). Not open any more: the legal check, the before/after read-out, DNB as primary source. Dropped with it (23.11.): I31 (server cover cache), a fallback source for the 27% of book ISBNs VÖBB lacks, a counter for proxy failures. Still backlog: P15 (cover tap). Revisit the legal point only if I28 (income) is picked up
- I2 covers documented (16.11.): `docs/covers.md` describes the live implementation (cover id from the result rows, proxy with Referer, caching, UI, tests) and what is open (legal check, no fallback source, I31); CLAUDE.md and the design backlog point to it; design-backlog item 9 removed
- I33 (16.11.): the Wecker token is stripped from the URL and referrer before Umami sends (`data-before-send`, inline head script), decay flag `token-in-url` in `npm run umami:journeys`; live check after the deploy still open
- P11 dropped (04.11.): the 5 "keine Treffer" searches of 03.11. evening look like a VÖBB episode (no deploy, no second case, not reproducible); no code change, investigation and the guard plan stay in the P11 block, reopen if another zero-hit cluster shows up
- library hours and links (I4, I22, 02.11.): `npm run libraries:check` compares all libraries with their websites; 16 libraries with wrong opening hours corrected, 2 added, 8 dead website links replaced (7 Tempelhof-Schöneberg pages moved from `/bibliotheken/<name>/` to `/<name>/`, plus the Kleiner Bücherbus in Reinickendorf), 7 links that pointed at a district front page now point at the library (Drewitz, Benn, Lankwitz, Fahrbibliothek Steglitz-Zehlendorf, Helene-Nathan, Hauptbibliothek Spandau, Humboldt), all redirected links updated to their final https URL, ZLB links point at `zlb.de/standorte/`; tests for the parser and for format and https in `libraries.json`; `docs/library-data.md`. Note: the Schöneberg-Nord library (Gertrud-Kolmar-Bibliothek, Pallasstr. 27) currently has no premises according to its page; the entry stays (VÖBB may still list copies) and has no hours
- detail page: "Erneut versuchen" when the copies could not be loaded (store fetch failed, direct landing), `detail-view` logs `failed` instead of `empty` for failed fetches (P1 plan items 1 and 3, 29.10.)
- P3 resolved without a logo change (29.10.): the navbar "Zurück" keeps the results, the logo keeps clearing them on purpose (a logo that returns to old results is unusual behaviour)
- navbar: "Zurück" on the left of every page but `/`, logo centred, replaces the page-level back buttons; falls back to `/` (or the book on a shared library link) when there is no history; events `back-click` and `logo-click` (P2, 29.10.)
- marketing: blog post in the Weddingweiser, https://weddingweiser.de/bibblitz-optimal-bibliotheksbestaende-durchforsten/ (27.10.)
- language filter + filter page (27.10.): "Filter <n>" button under the search opens a fullscreen page with language (Deutsch, Englisch, Französisch) and media type (14 chips), fixed lists, single-select each. Both are applied by VÖBB's own facets in one request (`?lang=` / `?type=`), so they filter all hits, not just the loaded rows; e-media are never offered and left out when filtering; no counts on the chips (VÖBB's counts do not match the visible list); zero-hit and error states keep the filter and offer a way out. Language line on the detail page. Decision on 22.12.2026 (see CLAUDE.md feature inventory). Open: no URL/back-button handling for the open page, no total count ("1.457 Treffer") although VÖBB reports one, result rows of box sets / multi-volume records stay hidden
- detail + library page: copies that are "Nur Lesesaal" or only "bestellbar" (Magazin) get a note next to the unchanged "Verfügbar" pill, read from VÖBB's Bestellmöglichkeit column (`parseAccess` in `utils/shelfmark.ts`, 27.10.). Open: the result-row badge still counts them as available (option B: own pill/tone and exclusion from the badge)
- library page redesign: text-only header (district eyebrow, 3xl title, open-now pill with today's hours), flat sections with dividers, no icon tiles or nested boxes, map after the address (h-48, centred on the library at zoom 15, no wheel zoom), today highlighted in the hours lists, "Kein Service" days folded into one line, back link falls back to `/` (design backlog, 20.10.)
- intro: AI illustration replaced by an own photo (phone at the library shelf, `public/hero-am-regal.webp`, 4:5, 106 KB, EXIF stripped, originals stay in gitignored `res/photos/`) and three icon bullets by the headline "Ist es gerade im Regal?" with one concrete sentence; "Über BibBlitz" portrait replaced by `public/johannes.webp` (design backlog, 19.10.)
- detail page redesign: text-only header with stacked subtitle, flat branch list with dividers instead of cards (design backlog, 16.10.)
- detail page: long status texts and library names no longer break the layout: status split into pill (state or days) + note, district split from the library name, pill under the text on mobile; a note containing "ausleihbar" no longer marks a loaned copy as available, due-date days correct across DST (16.10.)
- text contrast to WCAG AA on all pages and states (gray-400 → gray-500, coloured text to -700/-800, placeholders), audit script in `scripts/contrast-audit.js` (16.10.)
- loading and empty states: result and detail skeletons, badge placeholder instead of a gap, "Verfügbarkeit nicht abrufbar" with retry when a detail fetch fails (design backlog, 16.10.; the labelled VÖBB button was tried and reverted)
- one content width (`max-w-2xl` in layout and header, pages no longer set their own), single-tab "Suche" nav removed; no header search field (design backlog, 16.10.)
- ISBN search (ISBN-10/13, normalized server-side) and ISBN on the detail page (plain text, clicks tracked to decide on a search by ISBN)
- one icon set (Lucide via @nuxt/icon) instead of emoji in nav, intro, library page, quick-search chips, ZIP box and favicon (design backlog, 12.10.)
- clean titles and authors: author + year from the search row, format notes stripped, platform shown, no more "Unbekannter Autor"; library addresses get a space before the ZIP (design backlog, 12.10.)
- one status pill (`StatusPill.vue`, tones near/good/wait/hard/bad/neutral) in list and detail page (design backlog, 12.10.)
- detail page: distance per branch, heading without wrap (design backlog, 12.10.)
- 2nd page search
- showcase: popular books/games/tonies
  - july: 34112359 01392424 07235286 34971091 35168840 00224031 06115009
- filter: improve media type filter: filter labels (Dvd->DVD), aggregate (DVD+DVD-ROM)
- libraries page: add to google search console via sitemap
- what to do with merkliste. nobody uses it
  - throw merkliste route raus. throw account sync raus. throw bookmarkbutton raus
- filter by media type
- search should not reset when coming from watchlist (user request)
- map: green dot sometimes gets overlayed
- about section (why do people visit the imprint)
- a share button on the detail page
- events for click on library and clicking on author
- consistent back button styling
- buy domain
  - check in google search console
- where is schiller library: address on click
  - add data to libraries: district,opening horus, website
  - nice map illustration
- check/change email
- set zip code in search somehow
- better aggregation if zip code is default
- clicking on navbar / or pressing x in search does not clear the results
- reduce bounce rate before searching: suggestions for searches or sth
  - 40% (61/146) of people only go to home page and never search i.e. bounce
  -  popkultur (dune wüstenplanet) / spiele (siedler von catan) / hörbücher kinder (tonie eiskönigin)
- input numeric zip code
- icons for different media types
- zip code save validation
- add login to merkliste page as "Sync option"
- saving user location and watchlist w/o account
- better sorting of branches (see branchSorter)
- bookmark button on detail page
- navbar overflow mobile
- contact email
- display due days
- timeout while fetching Availabilitybadge -> id page -> back. does not get resolved
  - better caching handling. ask if data available, if not, get it and store it
  - detail: send 500. VÖBB Fetch Failed
- plz refresh does only work after relogin
- better analytics for ref=sticker
- docker ausbauen, falls alles stabil im backend läuft
- nette illustration, die erklärt, was die app macht
- kein detail fetch, wenn schon im store
- suchperformance verbessern / playwright ablösen
- Standort-Abfrage dynamisieren: Die HTML5 Geolocation API im Frontend integrieren, um die Distanzen zu den Bibliotheken anhand deiner echten aktuellen Koordinaten zu berechnen, statt feste Werte zu nutzen.
  - users have to input their district
- empty result state
- watchlist
- availability score in der ergebnisliste
- deploy
- save records for later
- crawl first page of results
- display media type

# DROPPED
- I31 cover cache on the server (23.11.2026, Johannes): covers stay as built after I2 was closed; accepted that VÖBB gets every first cover request on Fly (no CDN). Block kept under I31
- cover fallback source (23.11.2026, Johannes): Google Books / Open Library / DNB behind VÖBB for the roughly 27% of book ISBNs VÖBB has no image for; not built, rows show the media-type tile. Numbers from the spike in the I2 block
- cover proxy failure counter (23.11.2026, Johannes): a changed VÖBB Referer rule would turn every cover into the tile silently; accepted, no counter
- I3 events of libraries (readings, workshops) on the library page (30.10.): only one person asked for it, library pages had 14% of visitors (09.10. snapshot), so demand is unproven. Investigated 30.10., feasible but not worth it now. Data: the berlin.de state calendar (`https://www.berlin.de/land/kalender/`) has an RSS feed filtered by location, `index.php?rss&v_ort=<location id>` (tested: AGB 21 events in ~0.7 s, with title, start time, description; the `ls=` parameter is paging, not a location filter). zlb.de has no feed, but the AGB events are also in the berlin.de calendar. A name match found a location id for 46 of 88 libraries (5 with several ids), the other 42 (bookmobiles, Berlin-Sammlungen, Außenmagazin, renamed ones) need manual mapping and upkeep. Open before building: reuse terms of the calendar are not stated (check the Impressum or ask BerlinOnline, skip the event images, they carry copyright notices). Effort M with the RSS feed (id map, cached server route, section on the library page, test with real items), L if district pages or zlb.de need their own scrapers. Score ~1. Reopen if library pages get more engagement or more people ask; a start would be the next 3 events, only for libraries with an id
- I10 recent searches (29.10.): covered by the navbar "Zurück" that keeps the results; details under I10
-  Performance-Optimierung (Caching): Ein Server-Caching (z.B. mit Nuxt nitroStorage) für die Detailansichten einbauen, damit bereits geladene Bestandsdaten für einige Minuten zwischengespeichert werden und die Seiten blitzschnell laden. Für jetzt reicht erstmal pinia store und optimierte sucheperformance
  - search
    - cold (deployed): 50s
    - warm (deployed): 5s
  - detail
    - deployed: 4s
- job to check them regularly: watchlist is convenient enough
- show bestellmöglichkeit für magazin
  - signature is not unique for magazin stuff (see http://bibblitz.de/media/12485080). I would need to pass Standort (Magazin/Außenmagazin) or Bestellmöglichkeit (bestellbar)
- add link to google maps to library selection: not likely that people don't know the library they want to go to
- zip code visualiziation: there are just too many zip codes. better label with district
- search by clicking on author
  - no one did it yet
- rework navbar to header and menubar. authmodal as page. 
  - minimal navbar for now
- contact form for faster feedback?
  - needs Mail-Versand-Service (Resend, Mailgun) oder Supabase-Tabelle, DSGVO-Pflichtfelder, Spam-Schutz. lots of work
- korrekten footer anzeigen auf allen seiten (impressum, datenschutz, kontakt)
