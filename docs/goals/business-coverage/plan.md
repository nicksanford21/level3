# Plan: how we build it

This delivers [spec.md](spec.md). It merges the [Claude plan](https://github.com/nicksanford21/level3/blob/194eed0/docs/fresh-database/claude-plan.md) and the [Codex plan](https://github.com/nicksanford21/level3/blob/plan/codex/docs/fresh-database/codex-plan.md), using what the two reviews agreed on.

## Approach

1. **Lock away the test lists** so we can't fool ourselves later.
2. **Load public lists,** starting with the ones that add the most businesses.
3. **Match them** into one record per location.
4. **Sweep Google Maps,** first by area and then by type of business.
5. **Chase the gaps:** records missing from either side, and buildings with no known tenant.
6. **Test, fix and repeat** until the spec's tests pass.

Early clues save in the background from Task 2 on.

### Where things live

**This repo** holds the code, instructions and count-only progress reports.

**One private data repo, `level3-data`,** holds everything else:

| Folder | What's in it |
|---|---|
| `raw/` | Market rows as received, by source and date. Never edited |
| `matches/` | Permanent IDs, which rows belong together, and why |
| `lists/` | The finished lists Nick opens, split by town. Rebuilt by the code, never edited by hand |
| `private/` | The full version of each list, with home addresses and people named on permits |
| `maps/` | Maps tasks, returned files and a task index |
| `sealed-tests/` | The hidden test lists. The matching code can't read this folder |

**Why one repo is enough:** only Nick has access, and there are no merchant notes yet. A second repo makes sense when Ryan needs direct access, or when merchant notes begin.

### Working rules

- **Only market rows are saved.** Statewide files are filtered first. Files stay under 50 MB.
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

- **Same record seen again:** use the source's own full ID. For sales tax, that's the taxpayer number plus the location number.
- **Join automatically:** same address and suite with a very similar name and nothing conflicting. Or the same phone or website, a similar name and the same town, unless several businesses share that phone or website.
- **Everything else:** keep separate and add to the review list. An agent reviews it first, and Nick sees only what can't be settled.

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
5. **Answer the four open decisions** in spec.md (5 min). Merging this PR means yes to all four unless you comment otherwise.
6. **Before Task 10:** set up Claude Code or Codex with its browser tool on your own computer. The task will include exact steps.

## Build order

Each task is one small PR that leaves `main` working. Any PR that touches data also reports rows in, rows matched, rows new, and rows set aside. Data goes to `level3-data`, never into the PR.

**A task isn't finished until its work log entries are in and its commits are small and clear,** as described in "Keeping a record." A reviewer sends it back if either is missing.

| # | Task | What it must prove |
|---|---|---|
| **1** | **Hearne, start to finish.** Download active sales-tax locations for Hearne (about 216), save the raw rows, give each a permanent ID and publish `lists/hearne.csv` and a short count report | **Nick opens the Hearne list on his phone or computer.** Running it twice gives the same IDs. Home addresses show only town and ZIP here and stay complete in `private/`. The run stops if the data repo is public |
| **2** | **State early clues, daily.** Schedule sales tax, franchise, alcohol licenses, applications and moves, and state building projects for the five counties involved | Two scheduled runs save dated files. A forced failure is recorded and caught up |
| **3** | **City early clues, weekly.** College Station permits, Bryan site plans and Bryan's engineering log | The newest posted file is saved, and one project can be traced back to its source |
| **4** | **Market map and sealed tests.** Build the area boundaries and tags. Lock away the seven hidden lists | Known addresses inside, outside and near each edge are tagged correctly. The matching code fails if it tries to open a sealed list |
| **5** | **The big lists.** Sales tax, franchise, Overture, and Brazos and Grimes business property, for the whole market | Every row is accounted for. Spellings like "COLLEGE STA" and both county-code styles are caught |
| **6** | **Matching.** Apply the rules above, then build the review list, labels and town lists | Of 300 hand-checked pairs, at least 99% of automatic joins are right. Chain stores stay separate. Any join can be undone |
| **7** | **Lists that add the most.** TDLR shops and licensed people, child care, medical providers, nonprofits and trucking | The report shows how many new businesses each list added, by area |
| **8** | **Smaller lists.** Vehicle dealers, SAM.gov, SBA loans, engineering firms, nurseries, real estate and insurance firms, alcohol licenses, nursing homes, home health and tobacco. Check Codex's extra leads: BrazosEats, the Hearne chamber and USDA farm directories | Each list is loaded or rejected, with a reason. Blocked sites are listed for a person to open |
| **9** | **Organizations with many buyers.** A&M departments, private schools, city, county and state offices, and churches | Each has its own record and parent. Anything we couldn't list is named as a gap |
| **10** | **Maps pilot.** Write the agent instructions, task files and file checker. Test Hearne, one dense Bryan or College Station square and one rural square | We know the speed, the result limit, whether place IDs work, and which searches find new businesses. A stopped task resumes cleanly. Nick sees the size of the full job before we start it |
| **11** | **Maps sweep: Bryan and College Station** | Every task is complete or listed as blocked. New finds are in the town lists |
| **12** | **Maps sweep: everywhere else** | Same, including areas with no known businesses |
| **13** | **Chase the gaps.** Look up what's missing on either side, and check commercial buildings suite by suite | Every lookup is found, not found or uncertain. Open gaps are listed by area |
| **14** | **Proof.** Open the sealed lists, do the street walk and run every test in the spec | A pass or fail scorecard by area. The sealed lists are then loaded |
| **15+** | **Repair rounds.** One PR per cause, then retest with fresh samples | Every test passes, or Nick accepts the remaining gap in writing |

Tasks 2 and 3 start right after Task 1, because some sources show only what's current. Task 10 can start once Task 6 is merged, alongside Tasks 7 to 9.

Each sweep task can be split into several PRs if the pilot shows it's too big.

## Maps method

The [Claude plan, section 4](https://github.com/nicksanford21/level3/blob/194eed0/docs/fresh-database/claude-plan.md#4-google-maps), has the starting instructions, fields and search list. Task 10 turns them into files in this repo, with these changes:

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

## Main risks

| Risk | What we do |
|---|---|
| Google blocks the sweep | Public lists still work. The scorecard shows which areas are incomplete |
| The sweep is too big to finish | The pilot gives a measured size. Nick decides before Task 11 |
| Wrong joins hide businesses | Strict rules, hand checks and undo |
| Robertson and the small towns get less attention | Every report and test is split by area |
| Private data leaks | One private repo, one owner, count-only logs. Git keeps old versions, so anything saved there should be treated as permanent |
