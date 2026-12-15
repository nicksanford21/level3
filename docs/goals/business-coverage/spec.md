# Spec: every business in our market

**Goal:** one list of every existing business and organization in our market that we can find, with proof of how complete it is. We also start saving early clues about new businesses on day one.

How it gets built is in [plan.md](plan.md).

## What Nick can do when this is done

- Open a list for any town and see each business's name, type, address, status and where each fact came from.
- Filter by type, such as churches, contractors or clinics.
- Open separate lists of licensed people, permits and projects, paper-only companies and closed businesses.
- See a scorecard by area that shows what we tested, what we missed and what we couldn't check.
- See dated early clues, such as new permits and alcohol applications, saved since the first week.

## Requirements

**Where**
1. The market is all of Brazos and Robertson counties, ZIP codes 77868 (Navasota), 77836 (Caldwell) and 77864 (Madisonville), and anything within five miles of those three towns' city limits.
2. Each record is tagged with why it's in: county, ZIP code or five-mile zone. Records we can't place stay on a visible "location unknown" list.

**What's included**

3. Include businesses of every size, home-based and mobile ones, farms, churches, schools, government offices, nonprofits and clubs. Nobody is dropped for being a poor prospect.
4. There is one record per location, or per department when departments buy on their own, as at Texas A&M. Each links to its parent company or organization.
5. Copier and card-processing decisions are tracked separately, because a chain may decide one centrally and the other by store. Both start as "unknown."
6. Each business is labeled open, likely open, coming soon, probably closed, closed or paper-only. Closed and paper-only records are kept, but left out of the main list. "Probably closed" stays visible until confirmed.
7. Licensed people, permits and projects are kept in their own lists, even when they aren't prospects.

**Trust**

8. Every fact shows its source and the date we saw it. Original rows are never edited.
9. Every record has a permanent ID that doesn't change when the list is rebuilt.
10. Two records are joined only when the evidence is strong. Uncertain pairs stay separate and go on a review list. Any join can be undone.
11. A shared tax number links locations to one company. It never merges them.
12. Missing from one list, or from a failed download, never marks a business closed.
13. Every row from every source is accounted for: matched, new, outside the market or set aside with a reason.

**Finding what's missing**

14. Google Maps is searched across the whole market, including areas where we know of no businesses.
15. Every likely-open public record missing from Maps is looked up by name. Every Maps business missing from public records is looked up in state data.
16. Every suite we can identify in a commercial building has a tenant, is marked vacant, or is marked unresolved. One tenant doesn't clear a whole plaza.

**Early clues**

17. From the first week, save new sales-tax permits, new companies, alcohol applications, state building projects, College Station permits and Bryan site plans.
18. If a download fails, the next run catches up where the source allows it. Any gap is recorded.

## Done when

| Test | Pass mark |
|---|---|
| **Hidden lists.** Banks, food stores that take SNAP, pharmacies, public schools and the Madison County chamber are locked away before we load anything, then compared | We found 95% of the active, in-market names on each list |
| **Hidden trades.** The same test with plumbing and pest control companies, which often have no storefront | 85% on each list |
| **Street walk.** Nick and Ryan write down every business on 35 random blocks, five in each of seven areas, before seeing our list | 95% overall, and at least 90% in each area |
| **Maps repeat.** A different agent re-searches a random 5% of the map with different words | No more than 2% new open businesses |
| **Buildings.** Commercial addresses on the Brazos tax roll, suite by suite | 95% have a tenant or a documented reason. The rest are listed |
| **Record quality.** 300 random records checked by hand | No more than 2% duplicates and 1% wrong joins |
| **Rebuild.** Rebuild the finished lists from the saved files | Same records, same IDs, same counts |
| **Early clues.** 14 days in a row | Every scheduled run succeeded or was caught up, with any gap recorded |

The seven areas are urban Brazos, rural Brazos, Robertson towns, rural Robertson, Navasota, Caldwell and Madisonville.

**If a test fails,** add what we missed, fix the cause and test again with a fresh sample. Once a hidden list has been opened, it can't be used as a blind test again.

**Passing doesn't prove we have 100%.** Someone working for cash with no listing, license or permit can't be found this way. My rough estimate is 16,000 businesses that leave a public trace, not counting every farm. It's a size guide, not a finish line.

## Constraints

- Use free online sources only. No paid data, records requests or outreach.
- Store data as files in one private GitHub repo. Neon comes later, so files must load into it without changing IDs.
- No business data goes in this repo. Progress reports here contain counts only.
- No passwords or keys in any repo.
- No CTWP customer data, accounts or computers.
- Merchant-services notes don't go in the data repo.
- Maps agents stop at any block or "prove you're human" check. They never try to get around one. Nick has accepted the risk that bulk collection breaks [Google's terms](https://maps.google.com/help/terms_maps/).

## Out of scope

These stay on the [later list](../../later.md): enrichment (finding decision makers and contact details), richer new-business signals, the two softwares, public-records requests, the paid state list and B2B ideas. Alerts and the move to Neon also come later.

We do keep a phone number or website when a source already shows it. We just don't go hunting for them yet.

## Owner decisions

| # | Decision | Recommended answer | If you say no |
|---|---|---|---|
| 1 | **Make this planning repo private?** It was public when I checked while writing this | **Yes, before any work starts** | Anyone can keep reading your plans |
| 2 | **Allow names, phone numbers and addresses from public sources in the private data repo?** `AGENTS.md` currently bans personal names, phones and emails in git | **Yes, in that one repo only** | We leave them out. Matching gets worse, and many one-person businesses would show only an ID |
| 3 | **Include the full Maps sweep in this goal?** It's on the later list, but we can't claim full coverage without it | **Yes** | We finish with public lists only and report a known gap |
| 4 | **Should only you have access to the data repo at first?** Anyone who can open it sees everything, including home addresses | **Yes.** You send Ryan the town lists, which show only town and ZIP for home businesses | We'd need a second repo to keep home addresses private |
| 5 | **Which computer runs the Maps searches?** | **Your own, signed out of Google.** Never a CTWP computer or account | We need another computer that isn't CTWP's |
| 6 | **Will you and Ryan walk the 35 blocks?** | **Yes, split between you** | We lose the only test that doesn't rely on online lists |
