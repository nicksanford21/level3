# Claude's review of Codex's plan

**Verdict:** Use my source list and Maps method as the base. Add Codex's coverage checks, its buying-decision rule and its fairer testing. No new research was done for this review.

## 1. What Codex does better

- **Blank areas get searched on purpose.** Every square has a job, even where no business is known. Agents also pan the map and open labels without typing a search.
- **Buying decisions are per product.** A chain can have one copier decision and five card-processing decisions. My single record per location can't show that.
- **Farms are counted.** It adds 2,454 farms in the two counties from the USDA census. I left them out of my estimate.
- **Testing is fairer to small places.** It draws 20 street segments from each of seven area groups. My 20 blocks for the whole market are too few.
- **It found leads I missed.** These include BrazosEats (a site showing 1,395 food establishments), a Hearne chamber page reporting 138 members, Franklin's agendas, USDA farm directories and Spanish searches.

## 2. What is wrong or risky in it

| Problem | Evidence | Effect |
|---|---|---|
| **Maps waits for permission** | It says to use the instructions "once collection rights are established." Nick already accepted the risk | The biggest source may never start |
| **The Maps workload isn't added up** | Two counties are about 1,440 square miles, or at least 90 four-mile squares. With about 60 starter phrases, two wordings and two passes, that's over 21,000 searches before any smaller town squares (my arithmetic) | Likely to stall |
| **It may save few Google IDs** | It records a place ID only when "actually displayed" | Harder to remove duplicates. My way, reading it from the link, is also untested |
| **The largest free list wasn't counted** | Overture is marked "local density untested." I counted 14,839 places in the market | The Maps squares aren't sized from real data |
| **Useful sources are missing** | No SAM.gov (546 local organizations), SBA loans, Grimes tax roll, engineering firms, pharmacies, pest control list or Bryan engineering log | Fewer existing businesses found |
| **Some sources look weaker than they are** | Brazos business property is "untested," but I counted 9,220 accounts. State building projects had "no bulk test," but the search returns usable data without a login | Easy wins could be put off |
| **Five-mile rings are hard to apply** | Many state lists have an address or ZIP but no map position | Every record needs a map position before we know if it's in |

Its 27,000 estimate is a fair rough size for the two counties, but not a reachable target: it includes side jobs that appear on no list.

## 3. What I'd put in the merged build spec

| Topic | From Claude | From Codex |
|---|---|---|
| **Area** | Two counties plus three whole ZIP codes | Also keep anything within five miles of the three towns once it has a map position |
| **Sources** | The full list, loaded in order of how many businesses each adds | BrazosEats, Hearne chamber, Franklin agendas, farm directories. Check every spelling, such as "COLLEGE STA" |
| **Maps searches** | 335 squares with 25 broad searches, then about 4,100 searches by type | A job for every blank area, a no-search look at dense areas, and Spanish terms in the pilot |
| **Closing gaps** | Look up every unmatched record by name, and check commercial buildings for missing tenants | Keep an open list of every unexplained gap, by town and trade |
| **Records** | Tax number links a company but never merges its locations | Separate copier and card-processing decisions |
| **Tests** | Street walk by Nick and Ryan, and a 5% Maps re-sweep | Equal samples by area. Hide the test lists before loading anything |

**Build order:** set aside the test lists, load and match the public lists, run the Maps pilot, run the full sweep, then look up what's missing, test and repeat. Start saving early clues alongside the public lists.

### What changes with files in GitHub first

- **The repo must be private before any data goes in.** It was public when I checked during round 1.
- **Nick needs to approve a rule change.** `AGENTS.md` bans personal names, phone numbers and emails in git. Business lists contain all three. I recommend an exception for private data repos only. Passwords and keys stay banned everywhere.
- **Use three private repos, separate from this planning one:**
  - **Shared business data.**
  - **Google Maps data**, so it can be removed whole. Git keeps old versions of deleted rows.
  - **Merchant-services notes and home addresses**, for Nick only. Anyone who can open a GitHub repo can read all of it, so Ryan can't share that one.
- **Home addresses need their own plan.** Files can't hide a column from someone with access. Keep exact home addresses in the Nick-only repo, and show only the town and ZIP in the shared one.
- **Keep files small and plain.** Save only market rows, split by source and date. GitHub rejects very large files (100 MB, from memory). Statewide downloads stay out.
- **Use three layers:** original rows that never change, match decisions, and a finished business list rebuilt from the first two. Every record gets a permanent ID from day one, so the files can load into Neon later without starting over.
- **Files can't lock a task.** The coordinator assigns each Maps task to one agent in advance, and each agent writes only its own files. One agent builds the finished list.

## 4. What I'd change in my own plan now

1. **Storage:** replace the database-first steps with the file setup above, and remove my "never put data in it" rule for the private data repos.
2. **Buying decisions:** split them by product, as Codex does.
3. **Size estimate:** add farms as their own line, and report businesses, farms and paper companies separately.
4. **Maps:** add blank-area jobs, a no-search look at dense areas, and Spanish terms. Keep whatever finds new places in the pilot.
5. **Pilot:** add a dense town square, because Hearne alone won't show how crowded areas behave.
6. **Tests:** use larger, equal samples by area, and set the test lists aside before loading.
7. **Tobacco permits:** I said they add nobody. Codex's exact ID check matched 287 of 289, so load the list once and look at the two leftovers.

**Decisions needed from Nick:** make the repo private, approve the rule change for private data repos, and approve the three-repo split. I recommend yes to all three.
