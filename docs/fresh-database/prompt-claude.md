# Plan a fresh database of every business in our market

## Who you're working for
Nick Sanford and Ryan Grosso are salespeople in Bryan/College Station, Texas. Their market is **Brazos and Robertson counties**. They sell two unrelated products, and one database should serve both.

**Copiers, for CTWP.** CTWP is an independent copier and office-equipment dealer with headquarters in Waco, Texas, and an office in Bryan. It sells, leases, rents and services office copiers, printers and wide-format printers. Nick and Ryan are the sales reps for the Bryan office.

**Merchant services, for Level 3 Financial Solutions.** This is Nick's own side business, separate from CTWP. Level 3 is a payment-processing company in Oxford, Mississippi. It is not the telecom company, and not the "Level 3" card-data term you'll see when you search. Nick signs up Texas businesses to accept card payments through Level 3 and is paid a share. He has no merchant accounts yet. He most wants to reach businesses **before they open**, while they are still choosing a processor. Existing businesses count too.

Nick wants every organization he could possibly sell either product to. **Do not decide who counts as a prospect, and do not narrow the list.** Wherever "every business" gets fuzzy (where it is, how small, what kind, open yet or still open), ask Nick. Don't settle it yourself.

Nick is a salesman, not an engineer. Write for him in plain language.

## Goal
Write your own plan for a **fresh** database that holds every existing business and organization in the two counties, and catches each new one as early as possible, ideally before it opens.

Nick has an older database. We're deliberately not showing it to you. Design as if nothing exists yet.

Two later projects are not part of this plan, but your design must leave room for them: **enrichment** (decision makers and contact details) and **richer new-business signals**.

## What we have to work with
- Neon Postgres, GitHub and Codespaces.
- Claude Code and Codex, both able to run sub-agents.
- The internet.
- A Texas Comptroller API key. It isn't loaded in this session, so plan for it but don't expect to use it yet.
- Browser agents (Claude in Chrome, and Codex/ChatGPT's browser agent) that can run Google Maps searches like a person. A coordinator starts them outside this Codespace, so you can't drive them from this terminal. Your plan must spell out what a browser agent is told and what it hands back.

No paid data services, no Google Places API, no rented server. If your plan only works with something that costs money, say so and why.

## Google Maps
For every business on Google Maps we want every field Google shows: place ID, name, categories, address, phone, website, hours, rating, review count, review link, and anything else visible. Gathered by browser agents and deduplicated.

## Sources we've already found useful
These are starting points, not the answer. Two things we want from you:
- **Find other sources.** Look for ones we missed, for existing businesses and for new ones.
- **Cut the overlap.** Some of ours probably cover the same businesses. Say which ones we don't need, and why.

Our list:
- **State:** Comptroller sales-tax permits and franchise taxpayers, TABC alcohol licenses and pending applications, mixed-beverage receipts, TDLR licenses, TDLR TABS construction registrations, tobacco permits, child-care operations, TxDMV dealers.
- **Local:** College Station permits and inspections, Bryan planning (SDRC) agendas, Bryan utility accounts, Brazos County health permits, Brazos appraisal district business property, chamber of commerce members.
- **Federal and open:** NPI registry (medical providers), IRS exempt organizations, FMCSA carriers (trucking), Overture Maps.

## Step 1: Questions first (then stop)
1. Research first. You may download small samples to check a source.
2. Write every question only Nick can answer, and that would change your plan, to `docs/fresh-database/claude-questions.md` on branch `plan/claude`. Commit and push.
3. Most important first. For each: the question in plain words, why it matters, your recommended answer so he can just say yes, and what changes if he answers differently.
4. Stop. The coordinator will bring his answers back to this session.

## Step 2: Your plan (after Nick answers)
Write `docs/fresh-database/claude-plan.md` on the same branch. Use these nine sections, in this order, so the two plans can be compared. What goes inside each is up to you.
1. **Summary for Nick.** One page or less. If you think this approach is wrong, say so here first.
2. **What counts as a business.** The boundary decisions from Nick's answers.
3. **Sources.** One table covering every source you'd use, every one of ours you'd drop, and every new one you found: source / what it gives / existing businesses, early signal or both / coverage of the two counties and how you know / how often it updates / how to get it / limits or cost / keep, drop or new, and why / checked or assumed.
4. **Google Maps.** How no business is missed, how work is split between browser agents, and how you know it's finished.
5. **One record per business.** How sources are matched, how each fact keeps its origin, and how duplicates, moves, name changes and closures are handled.
6. **Staying current.** How often each source is re-checked, and how fast a new business gets flagged.
7. **Proof it's complete.** How we'd test it, plus your estimate of how many businesses exist in the two counties and how you got it.
8. **Build order.** The stages, and what Nick can see at the end of each.
9. **Risks, and what you checked versus assumed.**

Another agent will review your plan, so back up claims with links, sample counts and what you actually tried.

## Rules
- Plan only. Don't build pipelines, create tables or load data.
- Don't commit keys, passwords or downloaded data sets.
- Don't read the other agent's files or branch.
- Every question for Nick goes in the questions file, never only in chat.
