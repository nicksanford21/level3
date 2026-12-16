# Spec: every business in our market

**Goal:** one list of every existing business and organization in our market that we can find, with proof of how complete it is. We also start saving early clues about new businesses on day one.

How it gets built is in [plan.md](plan.md).

## What Nick can do when this is done

- Open a list for any town and see each business's name, type, address, status and where each fact came from.
- Filter by type, such as churches, contractors or clinics.
- Open separate lists of licensed people, permits and projects, paper-only companies and closed businesses.
- See a scorecard by area that shows what we tested, what we missed and what we couldn't check.
- See dated early clues, such as new permits and alcohol applications, saved since day one.

## Requirements

**Where**
1. The market is all of Brazos and Robertson counties, ZIP codes 77868 (Navasota), 77836 (Caldwell) and 77864 (Madisonville), and anything within five miles of those three towns' city limits.
2. Each record is tagged with why it's in: county, ZIP code or five-mile zone. The boundary is built and tested before any row is filtered. A row we can't place is never thrown away. It goes on a visible "location unknown" list for review.

**What's included**

3. Include businesses of every size, home-based and mobile ones, farms, churches, schools, government offices, nonprofits and clubs. Nobody is dropped for being a poor prospect.
4. Each location gets a record, and so does each department that buys on its own, as at Texas A&M. Each links to its parent company or organization.
5. Buying decisions are separate records. Each one covers one product, copiers or card processing, and links to every location it covers. One office buying copiers for four stores is one copier decision linked to four locations. If we don't know who decides, it says "unknown." We never guess.
6. Each business is labeled open, likely open, coming soon, probably closed, closed or paper-only. Closed and paper-only records are kept, but left out of the main list. "Probably closed" stays visible until confirmed.
7. Licensed people, permits and projects are kept in their own lists, even when they aren't prospects.
8. Ryan's copy has the shared facts and copier decisions. Home street addresses are masked, and it contains no card-processing decisions or notes.

**Trust**

9. Every fact shows its source and the date we saw it. Original rows are never edited.
10. Every record has a permanent ID that doesn't change when the list is rebuilt.
11. Two records are joined only when the evidence is strong. Uncertain pairs stay separate and go on a review list. Any join can be undone.
12. A shared tax number links locations to one company. It never merges them.
13. Missing from one list, or from a failed download, never marks a business closed.
14. Every row we read is counted in exactly one of four groups: matched, new, outside the market, or set aside with a reason. The four must add up to the number read.

**Finding what's missing**

15. The full Google Maps sweep covers the whole market, including areas where we know of no businesses. Blocked or unvisited work counts as incomplete.
16. Every likely-open public record missing from Maps is looked up by name. Every Maps business missing from public records is looked up in state data.
17. Every suite we can identify in a commercial building has a tenant, is marked vacant, or is marked unresolved. One tenant doesn't clear a whole plaza.

**Early clues**

18. Saving starts on day one, alongside the first task: new sales-tax permits, new companies, alcohol applications, state building projects, College Station permits and Bryan site plans.
19. Each run saves everything posted since the last good run, even if several files appeared. The same clue isn't saved twice. A changed site, opening date or status is saved as a new dated entry.
20. If a run is missed, the next one catches up where the source allows it. Any gap is recorded.
21. Every source we keep checking has a set checking schedule and a longest allowed delay, listed in [plan.md](plan.md#sources). There are two exceptions: the Robertson, Burleson and Madison property searches are lookup-only, and tobacco permits are loaded one time. Google Maps gets both limits from the pilot, before the full sweep starts.

**A record of the work**

22. Every task adds dated entries to the agent's work log in `docs/log/` when it starts and when it finishes: what was done, why, what was found and what comes next.
23. Commits are small. Each does one thing, and its message starts with the agent's name and says what changed and why.
24. Every decision is written down with its reason, in the log, spec or plan. History is never rewritten or deleted.

## Done when

Every result is shown as a count, such as "57 of 60," for each area.

| Test | What we divide by | Pass mark |
|---|---|---|
| **Hidden lists.** Banks, food stores that take SNAP, pharmacies, public schools and the Madison County chamber | Eligible names **in the half opened for that round**. Eligible means active and in the market when the list was sealed | 95% found on each list |
| **Hidden trades.** Plumbing and pest control companies, which often have no storefront | Same: only the half opened for that round | 85% found on each list |
| **Maps repeat.** A different agent re-searches random squares with different words: 5% of each area's squares, and at least three | All open businesses in those squares, old and new | No more than 2% are new |
| **Buildings.** Commercial addresses on the Brazos tax roll | **Suites, not addresses.** Each address counts as at least one suite, plus every other suite any source shows | 95% have a tenant, or proof they're vacant or not a business. "Unresolved" counts as a miss |
| **Record quality.** 300 records checked by hand: 43 in each of six areas and 42 in the seventh. The logged starting number picks which area gets 42 | The 300 records | No more than 2% duplicates and 1% wrong joins |
| **Buying decisions.** A made-up chain with one copier buyer and three separate card buyers, and two departments that buy on their own | Every link in the example | All correct, with unknowns left as "unknown" |
| **Ryan's copy** | Every column and row in the file | No home street addresses, and no card-processing decisions or notes |
| **Rebuild.** Rebuild the finished lists from the saved files | All records | Same records, IDs and counts |
| **Paper trail.** Five finished tasks and five business records, picked at random | The ten picked | Each task leads from log to commits to PR. Each record leads to its original source rows |
| **Early clues.** 14 days in a row | Every scheduled run | Each run succeeded or was caught up, with any gap recorded |
| **Street walk (optional).** Nick and Ryan write down every business on random blocks before seeing our list. 35 blocks, five per area, is ideal | Every open business they saw | 95% overall. **If it's skipped, the scorecard says "not tested"** |

**The seven areas**

| Area | Boundary |
|---|---|
| Urban Brazos | Inside the Bryan or College Station city limits |
| Rural Brazos | The rest of Brazos County |
| Robertson towns | Inside the Hearne, Franklin, Calvert or Bremond city limits |
| Rural Robertson | The rest of Robertson County |
| Navasota, Caldwell, Madisonville (three areas) | Each town's ZIP code and five-mile zone, outside the two counties. Any overlap goes to the nearest town |

**How random picks are made.** The computer picks them using a starting number written in the work log before the pick. Anyone can rerun it and get the same picks.

**Fair retests.** Before any other data is read, each hidden list is split at random into two halves. The first half is for the first test, and only that half is scored. For example, finding 48 of its 50 eligible names scores 96%. The second half stays sealed until a retest, which is scored the same way. Maps and building retests use new random picks. If no unseen sample is left, the result is marked **"unverified,"** not passed.

**If a test fails,** we add what we missed, fix the cause and retest. If Nick decides to live with a gap, it's reported as **"accepted gap,"** never as a pass.

**What can't be tested:** Robertson, Grimes, Burleson and Madison counties have no commercial building list we can use the same way, so that test covers Brazos only.

**Passing doesn't prove we have 100%.** Someone working for cash with no listing, license or permit can't be found this way.

### Where the 16,000 estimate comes from

This is a size guide, not a finish line. It doesn't fully count farms.

| Part | Count |
|---|---|
| Locations with employees (Census, 2023) | 6,091 |
| Businesses with no employees (Census, 2024): about 25,100, of which I guess 35% leave a public trace | about 8,800 |
| Government offices, A&M departments and others the Census leaves out (my guess) | 1,000 |
| **Total** | **about 15,900** |

The 25,100 includes my estimate of 4,430 for the three ZIP codes, because the Census doesn't publish that number. Using 25% or 50% instead of 35%, and 500 or 1,500 for the last line, gives a range of about 12,900 to 20,200.

## Constraints

- Use free online sources only. No paid data or paid services, no rented servers, no Google Places API, no records requests and no outreach.
- Scheduled jobs must fit GitHub's free allowance, with the spending limit set to $0.
- Store data as files in one private GitHub repo. Neon comes later, so files must load into it without changing IDs.
- No business data goes in this repo. Progress reports and logs here contain counts only.
- Names, phone numbers and addresses are kept in full in the data files. The data repo must stay private. If it ever becomes public, data work stops until that's fixed.
- Normal lists show only the town and ZIP for home businesses, as Nick asked earlier. The full address stays in the data.
- No passwords or keys in any repo.
- No CTWP customer data, accounts or computers.
- Merchant-services notes don't go in the data repo.
- Maps agents stop at any block or "prove you're human" check. They never try to get around one. Nick has accepted the risk that bulk collection breaks [Google's terms](https://maps.google.com/help/terms_maps/).

## Out of scope

These stay on the [later list](../../later.md): enrichment (finding decision makers and contact details), richer new-business signals, the two softwares, public-records requests, the paid state list and B2B ideas. The daily alert email and the move to Neon also come later. Early clues are saved with their changes, so the alerts can use them from the start.

We do keep a phone number or website when a source already shows it. We just don't go hunting for them yet.

## Owner decisions

### Answered by Nick on December 15, 2026

| # | Decision | Answer |
|---|---|---|
| 1 | Make this planning repo private? | **Yes.** The coordinator is changing it. It must show as private before Task 1 starts |
| 2 | Keep names, phone numbers and addresses in the business data? | **Yes. Don't strip them.** They're allowed in data files only while the repo holding them is private. They stay out of commits, PRs, logs and docs. `AGENTS.md` now says this |
| 3 | Document the work so it can be traced later? | **Yes.** Requirements 22 to 24 cover it |
| 4 | Run the full Google Maps sweep? | **Yes.** Nick decided this in round 1. The pilot only measures how big the job is |

### Who handles what

Merging this PR approves the spec for building. It doesn't sign anyone up for the items below. Tick each one when the person agrees.

| OK? | Job | Recommended person |
|---|---|---|
| ☐ | Open blocked sites in a normal browser and report what's public | Coordinator |
| ☐ | Settle matches the reviewing agent can't | Coordinator. Nick decides only the exceptions |
| ☐ | Check and send Ryan's copy | Nick, after the automatic check passes |
| ☐ | Turn the pilot results into a Maps schedule and assign the tasks | Coordinator. Nick sees the size first |
| ☐ | Provide the computer for the Maps searches: not CTWP's, and signed out of Google | Nick |
| ☐ | Accept or reject any remaining gap | Nick only |
| ☐ | Control who can open the data repo. Only Nick at first, because it holds home addresses | Nick |
| ☐ | Street walk (optional) | Nick and Ryan. If they skip it, that test shows "not tested" |
