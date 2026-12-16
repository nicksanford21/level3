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
| **9** | **Maps pilot, to size the job.** Write the agent instructions, task files and file checker. Test Hearne, one dense Bryan or College Station square and one rural square | We know the speed, the result limit and which searches find new businesses. The file checker passes every check under "Maps method." Nick sees the size of the full job |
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
