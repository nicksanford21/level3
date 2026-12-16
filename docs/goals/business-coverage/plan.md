# Plan: how we build it

This delivers [spec.md](spec.md). It merges the [Claude plan](https://github.com/nicksanford21/level3/blob/194eed0/docs/fresh-database/claude-plan.md) and the [Codex plan](https://github.com/nicksanford21/level3/blob/plan/codex/docs/fresh-database/codex-plan.md), using what the two reviews agreed on.

## Approach

1. **Draw the boundary and lock away the test lists** before reading any other data.
2. **Show Nick a working Hearne list,** and start saving early clues the same day.
3. **Load public lists,** starting with the ones that add the most businesses.
4. **Match them** into one record per location, with buying decisions linked to locations.
5. **Sweep Google Maps in full,** first by area and then by type of business.
6. **Chase the gaps:** records missing from either side, and suites with no known tenant.
7. **Test, fix and repeat** until the spec's tests pass.

### Where things live

**This repo** holds the code, instructions and count-only progress reports.

**One private data repo, `level3-data`,** holds everything else:

| Folder | What's in it |
|---|---|
| `raw/` | Market rows as received, by source and date. Never edited |
| `matches/` | Permanent IDs, which rows belong together, and why |
| `lists/` | The finished lists Nick opens, split by town. Rebuilt by the code, never edited by hand |
| `private/` | Full lists with home addresses, people named on permits, and card-processing decisions |
| `share/` | Ryan's copy, made by the code and checked before Nick sends it |
| `maps/` | Maps tasks, returned files and a task index |
| `sealed-tests/` | The hidden test lists. The matching code can't read this folder |

**Why one repo is enough:** only Nick has access, and there are no merchant notes yet. A second repo makes sense when Ryan needs direct access, or when merchant notes begin.

### Working rules

- **Read wide, then filter.** Pull all five counties, nearby ZIP codes, every town spelling and rows with a blank location. Then sort each row with the tested boundary.
- **Count every row.** Matched + new + outside + set aside must equal the rows read. Rows we can't place are set aside on the "location unknown" list. For rows outside the market, we save only the count and the reason.
- **Keep files under 50 MB.** Full statewide files aren't saved.
- **Big lists are saved once,** then only the daily changes are added.
- **One agent at a time updates `matches/` and `lists/`.** Other agents add only their own raw files.
- **The finished lists can always be rebuilt** from `raw/` and `matches/`. That's also how they'll load into Neon later.
- **Job output and work logs show counts only,** never names or addresses from the data.
- **Names and addresses stay in the data files.** Before saving, the code checks that the data repo is private. If it isn't, the run stops.

### Keeping a record

Every task must do all of this before its PR is ready:

- **Work log:** a dated entry in `docs/log/<agent>.md` at the start and at the finish. Each says what was done, why, what was found and what comes next.
- **Small commits:** one change each. The message starts with the agent's name and says what changed and why. For example: `claude: save Hearne tax permits, so Nick can see a first list`.
- **Decisions:** written with the reason in the log, spec or plan.
- **Data commits too:** each one in `level3-data` names the task, source and date. The log entry links to it.
- **History stays:** no force-pushes, and no editing or deleting another agent's log.

### How matching works

**Cleaning first.** Put names in capitals, then remove punctuation and endings such as LLC and Inc. Put addresses in one standard form, with the suite kept separate.

**Name score.** A fixed version of a free tool (RapidFuzz, "token sort ratio") scores two cleaned names from 0 to 100, ignoring word order. **Very similar** means 92 or more. **Similar** means 85 or more. These are starting points. Any change needs a new 300-pair check and a log entry.

| Situation | What happens |
|---|---|
| Same source, same full ID, such as taxpayer number plus location number | Same record |
| Same address and suite, very similar name | Join |
| Same phone or website, similar name, same town | Join, unless that phone or website belongs to more than one business or address |
| Both show a suite and the suites differ | Never join automatically |
| Only one shows a suite, and the building has several | Review |
| Same tax number, different location | Link to one company. Don't join |
| Same license number or Maps listing | A clue only. Check the name, suite and dates too |
| Anything else | Keep separate and review |

**Review.** A second agent looks first. The coordinator settles what's left, and Nick decides only the exceptions.

**Moves, renames and closures**

- **Move:** same business, new address. Keep one record with both addresses and dates.
- **Rename:** same place and same company or phone. Keep the old name.
- **New owner:** same place, different company. Start a new record linked to the old one.
- **Closed:** needs two independent signs, or Nick or Ryan confirming it. One strong sign means "probably closed."

## Owner setup

About 20 minutes for Nick, once. GitHub's wording may differ slightly.

1. **Make this repo private.** Nick said yes, and the coordinator is doing it. Check that `level3` shows "Private" next to its name on GitHub.
2. **Create the data repo** (3 min). Click + → New repository. Name it `level3-data`, choose **Private**, tick "Add a README file" and create it. Don't invite anyone.
3. **Create a key for it** (5 min). Go to your profile picture → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token.
   - Name: `level3-data-key`. Expiration: one year, with a calendar reminder.
   - Repository access: "Only select repositories" → `level3-data`.
   - Permissions: Repository permissions → Contents → **Read and write**.
   - Copy the key. Never paste it into a chat or a file.
4. **Save the key in two places** (5 min), both named `DATA_REPO_TOKEN`.
   - For scheduled jobs: `level3` → Settings → Secrets and variables → **Actions** → New repository secret.
   - For the agents: the same page → **Codespaces** → New repository secret. Then restart the Codespace.
5. **Set GitHub's spending limit to $0** (2 min). Profile picture → Settings → Billing and licensing → Budgets and alerts. While there, check the free allowance. In December 2026 GitHub's page listed $12 of usage a month, about 2,000 minutes by my math. We plan to use no more than 1,000.
6. **Go through the "Who handles what" list** in spec.md (5 min) and tick what each person agrees to.
7. **Before Task 9:** set up Claude Code or Codex with its browser tool on the computer chosen for Maps. The task will include exact steps.

## Build order

Each task is one small PR that leaves `main` working. Any PR that touches data also reports rows in, rows matched, rows new, and rows set aside. Data goes to `level3-data`, never into the PR.

**A task isn't finished until its work log entries are in and its commits are small and clear,** as described in "Keeping a record." A reviewer sends it back if either is missing.

| # | Task | What it must prove |
|---|---|---|
| **0** | **Boundary and sealed tests.** Build the market map and seven test areas. Then download the seven hidden lists, split each in half and seal them. No other data is read first | Correct results for a missing address, a ZIP code outside the market, and a point just inside and just outside each of the three five-mile lines. The matching code fails if it tries to open a sealed list |
| **1** | **Hearne, start to finish. The first thing Nick sees.** Download active sales-tax locations for Hearne (about 216), save the raw rows, give each a permanent ID and publish `lists/hearne.csv` and a short count report | **Nick opens the Hearne list on his phone or computer.** Running it twice gives the same IDs. Home addresses show only town and ZIP here and stay complete in `private/`. The run stops if the data repo is public |
| **2** | **State early clues, from day one.** Sales tax, franchise, alcohol applications, licenses and moves, and state building projects | Running it twice saves nothing twice. A changed clue is saved as a new dated entry. A missed run is caught up. Actual minutes used are reported |
| **3** | **City early clues, from day one.** College Station permits, Bryan site plans and Bryan's engineering log | Same checks as Task 2. If several files appeared since the last run, all are saved |
| **4** | **The big lists.** Sales tax, franchise, Overture, and Brazos and Grimes business property, for the whole market | The four row counts add up. Spellings like "COLLEGE STA" and both county-code styles are caught |
| **5** | **Matching and buying decisions.** Apply the rules above, then build the review list, labels, town lists and Ryan's copy | Of 300 hand-checked pairs, at least 99% of automatic joins are right. Shared phones and different suites aren't joined. The spec's buying-decision and Ryan's-copy tests pass |
| **6** | **Lists that add the most.** TDLR shops and licensed people, child care, medical providers, nonprofits and trucking | The report shows how many new businesses each list added, by area |
| **7** | **Smaller lists.** Everything marked "Task 7" in the source table | Each list is loaded or rejected, with a reason. Blocked sites go to the person named in the spec |
| **8** | **Organizations with many buyers.** A&M departments, private schools, government offices and churches | Each has its own record and parent. Anything we couldn't list is named as a gap |
| **9** | **Maps pilot, to size the job.** Write the agent instructions, task files and file checker. Test Hearne, one dense Bryan or College Station square and one rural square | We know the speed, the result limit and which searches find new businesses. The file checker passes every check under "Maps method." Nick sees the size of the full job. How often Maps is re-checked, and the longest delay, are set from the measured speed and recorded in the source table. **Task 10 can't start without both** |
| **10** | **Full Maps sweep: Bryan and College Station** | Every square and type is done. Blocked or unvisited work keeps this task open |
| **11** | **Full Maps sweep: everywhere else** | Same, including areas with no known businesses |
| **12** | **Chase the gaps.** Look up what's missing on either side, and check commercial buildings suite by suite | Every lookup is found, not found or uncertain. Open gaps are listed by area |
| **13** | **Proof.** Open the first half of each sealed list and run every test in the spec | A scorecard by area showing passed, failed, unverified or not tested. The second halves stay sealed |
| **14+** | **Repair rounds.** One PR per cause, then retest with the sealed halves or new random picks | Each test passes. A gap Nick accepts is listed as "accepted gap," not as a pass |

**Order:** Task 0 comes first because the boundary and sealed lists must exist before we read anything else. Tasks 1, 2 and 3 then start together on day one. Task 9 can start once Task 5 is merged, alongside Tasks 6 to 8.

A large task can be split into several PRs.

### Extra checks for Tasks 4 to 8

Counts alone don't prove the data is right, so each PR also reports these:

- **Source check:** 20 random rows per list, compared with the original. Name, address, source and date must match.
- **Permits and licenses:** a sample with no linked business still appears in its own list, with its type, status and dates.
- **Filters:** one town and one business type per area return the right records.
- **Changes:** one made-up move, rename, new owner and closure each give the right result, with the evidence shown.
- **Undo:** join two records, undo it, and get both back unchanged.

## Sources

Counts are from December 15, 2026. "Market" means the two counties plus the three ZIP codes, because the five-mile zones haven't been counted yet. **"In none of the big three"** means a quick name-and-address match didn't find it in sales tax, Overture or Brazos business property.

"Check" is how often we look. "Longest delay" runs from the source posting something to us saving it. A late source is flagged in the count report.

### Keep

| Source | What it gives | Coverage we saw | Access | Overlap, and why we keep it | Check / longest delay | Task |
|---|---|---|---|---|---|---|
| Sales-tax permits, [active](https://data.texas.gov/d/jrea-zgmq) and [all](https://data.texas.gov/d/3kx8-uryv) | Locations, type, permit and first-sale dates | 8,174 active in the market | Free file | Best base list. 46% of Brazos rows matched neither of the other two big lists | Daily / 2 days | 1, 2, 4 |
| [Franchise taxpayers](https://data.texas.gov/d/9cir-efmm) | Companies and start dates | 22,418 in the market | Free file | Only 3,266 also hold a sales permit. Finds new and paper companies | Daily / 2 days | 2, 4 |
| Alcohol [applications](https://data.texas.gov/d/mxm5-tdpj), [licenses](https://data.texas.gov/d/7hf9-qc9f), [moves](https://data.texas.gov/d/wrzc-mwf2) | Bars, restaurants, stores | 8 pending in the five counties. 568 active in Brazos | Free file | Only 7 of 544 Brazos places were in none of the big three. Kept for early clues and changes | Daily / 2 days | 2, 7 |
| [State building projects](https://www.tdlr.texas.gov/TABS/Search) (TABS) | Address, cost, dates, sometimes tenant | 2026: Brazos 226, Robertson 8 | Free search, no login | Not measured. Early clue with an address | Daily / 2 days | 2 |
| [College Station permits](https://www.cstx.gov/your-government/departments/planning-development-services-department/building-permits-issued/) | Project, tenant, value, contractor | 480 in November | Free spreadsheet | Not measured. Names tenants early | Daily / 2 days | 3 |
| Bryan [site plans](https://docs.bryantx.gov/planning_development/SDRC/2026%20SDRC/) and [engineering log](https://docs.bryantx.gov/planning_development/application-updates/Eng_Tracking_Log.xlsx) | Projects before permits | 48 meeting folders and 95 cases in 2026 | Free files | Not measured. Earliest named clue | Daily / 2 days | 3 |
| [Overture Maps](https://docs.overturemaps.org/) | Places, phone, website, type | 14,839 in the market | Free file | 6,888 Brazos places were in neither other big list, including some parks and stale entries | Monthly / 35 days | 4 |
| Business property: [Brazos](https://brazoscad.org/certified-data-downloads/), [Grimes](https://grimescad.org/General-Information/Appraisal-Data/Appraisal-Roll) | Business accounts, commercial addresses | Brazos 9,220. Grimes about 3,000, estimated | Free yearly file | 4,391 Brazos accounts were in neither other big list | Yearly, look monthly / 35 days | 4, 12 |
| Property search: [Robertson](https://esearch.robertsoncad.com/), Burleson, Madison | One business at a time | Pages opened, not counted | Free search | No full file, so we only look up one business at a time | **Lookup-only.** No schedule (spec requirement 21) | 12 |
| [TDLR licenses](https://data.texas.gov/d/7358-krk7) | Salons, contractors, licensed people | 7,218 in the five counties, 909 of them shops or contractors | Free file | 236 of 683 Brazos shops were in none of the big three | Weekly / 8 days | 6 |
| [Child care](https://data.texas.gov/d/bc5r-88dy) | Centers and home daycares | Brazos 119, Robertson 5 | Free file | 53 of 119 in Brazos were in none of the big three | Weekly / 8 days | 6 |
| [Medical providers](https://npiregistry.cms.hhs.gov/api/) (NPI) | Clinics and health groups | Bryan 447, College Station 446, three ZIPs 120 | Free | Not measured. Clinics often have no sales permit | Weekly / 8 days | 6 |
| [Nonprofits](https://www.irs.gov/pub/irs-soi/eo_tx.csv) (IRS) | Charities, clubs, some churches | Brazos 1,167 | Free file | 844 were in none of the big three. Many have no office | Monthly / 35 days | 6 |
| [Trucking](https://data.transportation.gov/d/az4n-8mr2) (FMCSA) | Carriers and fleets | Active: Brazos 939, Robertson 164, three ZIPs 412 | Free file | Not measured. Haulers and movers, often at homes | Weekly / 8 days | 6 |
| [Vehicle dealers](https://texasdmv.my.salesforce-sites.com/dealers/motorvehicledealerliststaging) | Dealers, address, phone | Brazos 113 rows, Robertson 16 | Free spreadsheet | Not measured. Small and exact | Weekly / 8 days | 7 |
| [SAM.gov](https://sam.gov) | Organizations registered for federal work | 546 active | Free monthly file | Not measured. Research and professional firms | Monthly / 35 days | 7 |
| [SBA loans](https://data.sba.gov/dataset/7a-504-foia) | Startups and ownership changes | 37 general business (7(a)) loans since October 2025 | Free file | Not measured. The file runs about three months behind | Monthly / 35 days | 7 |
| [Engineering firms](https://tbpedownloads.s3-us-west-2.amazonaws.com/roster_firm.zip) | Firm, address, phone | College Station 68, Bryan 30 | Free file | Not measured | Monthly / 35 days | 7 |
| [Nurseries and florists](https://texasagriculture.gov/Reports-Publications/Reports) | Licensed sellers | Brazos 107, Robertson 25 | Free file | Not measured. No street address | Monthly / 35 days | 7 |
| [Real estate](https://data.texas.gov/d/s7ft-44qi) and [insurance](https://data.texas.gov/d/3yqc-fcdt) firms | Firms. Agents go in licensed people | Brazos: 123 broker firms. Insurance: College Station 42, Bryan 38 | Free file | Not measured. No street address | Monthly / 35 days | 7 |
| [Dentists](https://ls.tsbde.texas.gov/lib/csv/), [physicians](https://data.texas.gov/d/tm3v-pfq9) | Licensed people | Brazos 125 dentists. 629 physicians in the market | Free file | People, not practices, so licensed-people list only | Monthly / 35 days | 7 |
| [Nursing homes and home health](https://data.cms.gov/provider-data/) | Medicare-certified facilities | 16 and 8 | Free | Not measured. Misses assisted living | Monthly / 35 days | 7 |
| [Tobacco sellers](https://data.texas.gov/d/n4rp-ar9b) | Stores | Brazos 437, Robertson 65 | Free file | Codex matched 287 of 289 to sales tax. Load once and check the other two | **One-time.** No schedule (spec requirement 21) | 7 |
| [Restaurant scores](https://www.kbtx.com/2026/12/11/restaurant-report-card-december-10-2026/) (KBTX) | Restaurants, with "No Score" at openings | One weekly article opened | Read the page | Not measured. Stand-in for health permits | Weekly / 8 days | 7 |
| [Local opening news](https://communityimpact.com/bryan-college-station/business/) | Openings | 6 of 22 front-page stories | Read the page | Not measured | Weekly / 8 days | 7 |
| A&M [directory](https://directory.tamu.edu), city department pages | Departments | About 35 A&M links, 23 Bryan and 13 College Station departments | Web pages | Needed for separate buyers | Quarterly / 100 days | 8 |
| [Private schools](https://nces.ed.gov/opengis/rest/services/K12_School_Locations/EDGE_GEOCODE_PRIVATESCH_2324) | Schools | 11 | Free | Not measured. Not on the public school list | Yearly, look quarterly / 100 days | 8 |
| Google Maps | Every visible field | Unknown until the pilot | Browser agents | Core. Finds what public lists miss | Both limits set from the pace measured in Task 9, and recorded here before Task 10 starts | 9 to 11 |

### Sealed for testing first, then loaded

| Source | Coverage we saw | Access |
|---|---|---|
| [Bank branches](https://api.fdic.gov/banks/docs/) | Brazos 63, Robertson 9, three ZIPs 9 | Free |
| Food stores that take SNAP (USDA) | Brazos 121, Robertson 24, three ZIPs 32 | Free |
| [Pharmacies](https://www.pharmacy.texas.gov/downloads/phydsk.csv) | 76 active | Free file |
| [Public schools](https://data.texas.gov/d/hzek-udky) | Brazos 52, Robertson 11 | Free file |
| [Madison County chamber](https://madisonchamber.net/members.php) | About 116 | Web pages |
| [Plumbing companies](https://tsbpe.texas.gov/free-licensee-list/) | Brazos 79 master plumbers, Robertson 8 | Free file |
| [Pest control companies](https://texasagriculture.gov/Reports-Publications/Reports) | Brazos 46, Robertson 0 | Free file |

Overlap isn't measured on purpose, because that would spoil the test. Once loaded, each is checked monthly, with a longest delay of 35 days.

### Leads to check in Task 7

Any lead we decide to keep checking gets a schedule and a longest delay in the table above before its first repeat check.

| Source | What we know | Why it's worth a look |
|---|---|---|
| [BrazosEats](https://www.brazoseats.com/) | Codex saw 1,395 food establishments | Could stand in for the blocked health department site |
| [Hearne chamber](https://hearnechamber.com/) | Codex saw 138 listings | Robertson County has few other lists |
| [Navasota](https://www.navasotagrimeschamber.com/member-directory) chamber | Opens, but needs a browser | Local service businesses |
| USDA [farm directories](https://www.ams.usda.gov/services/local-regional/food-directories-listings) | Codex opened the page. No local count | Rural sellers |
| Agendas: [Hearne](https://www.cityofhearne.org/AgendaCenter), [Franklin](https://www.cityoffranklintx.com/government/agendas/), Navasota, Caldwell, Madisonville | Pages opened by one or both of us, except Navasota's, which failed for me | Early clues outside Bryan and College Station |
| [Construction stormwater permits](https://data.texas.gov/d/6pm5-am5m) | Brazos 96 active, Robertson 20 | Weak early clue |
| Mall and shopping center directories | Century Square: about 54 tenants | Tenants by suite |

### Blocked or drop

| Source | Decision and why |
|---|---|
| Brazos County health permits | **Blocked** for our tools. A person should look |
| B/CS and Burleson chambers | **Blocked.** A person should look |
| County business-name filings (DBAs) | **Blocked or no response** in all five counties. A person should look. This is our biggest gap for new one-person businesses |
| [Mixed-beverage receipts](https://data.texas.gov/d/naix-2893) | **Drop for now.** 214 of 220 taxpayers were already in sales tax. Shows bar sales, so it may help the merchant side later |
| Bryan utility accounts | **Drop.** No public list found |
| Bryan permit portal and monthly totals | **Drop.** The portal link was dead, and the monthly report has no business names |
| College Station inspections | **Drop for now.** No public results list found |
| Fuel tank, EPA and TCEQ site lists, hemp sellers, credit unions, health centers | **Drop.** Small, or expected to repeat other lists. Not fully tested |
| Assisted living, food makers, payday lenders | **Gap.** No free file found. Maps has to find these |
| Paid state new-company list | **Drop.** Nick said no |

## Maps method

The [Claude plan, section 4](https://github.com/nicksanford21/level3/blob/194eed0/docs/fresh-database/claude-plan.md#4-google-maps), has the starting instructions, fields and search list. Task 9 turns them into files in this repo, with these changes:

- **Find first, details second.** List every result, then open each business once to copy every visible field.
- **Two sweeps.** 335 squares with 25 broad searches each (8,375 searches), then about 4,100 searches by type. These sizes are estimates until the pilot.
- **Blank areas count.** Every square gets a task. In dense areas, the agent also looks over the map without searching.
- **Try Spanish terms** in the pilot, and keep the ones that find new businesses.
- **Split crowded searches** into smaller squares when Google's list is cut short.
- **Retry early stops.** If Google jumps straight to one business, search again with different wording.
- **Search every new category** across the market, however rare.
- **Say why a field is empty:** not shown, blocked or not visited.
- **One agent per task.** The coordinator assigns tasks from the index, and each agent returns one file. Duplicate files are rejected.
- **Stop at any block.** Save the work, mark the task blocked and wait for a person.

**The file checker rejects a file unless:**

- Every assigned square and business type has a result or an explicit "nothing found."
- Every field has a value or a reason it's missing. That includes the place ID, name, categories, address, phone, website, hours, rating, review count and review link.
- The listings belong to the task that was assigned.
- Loading a file twice, or resuming a stopped task, adds no duplicates.

## Main risks

| Risk | What we do |
|---|---|
| Google blocks the sweep | Public lists still work, but the Maps tasks stay open and the scorecard shows which areas are incomplete |
| The sweep is too big to finish | The pilot gives a measured size, and the coordinator schedules it in batches. Unfinished areas show as incomplete |
| Wrong joins hide businesses | Strict rules, hand checks and undo |
| Robertson and the small towns get less attention | Every report and test is split by area |
| Private data leaks | One private repo, one owner, count-only logs. Git keeps old versions, so anything saved there should be treated as permanent |
