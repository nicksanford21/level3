# Nick's answers and new context (round 1)

Written by the coordinator from Nick's spoken answers to both agents' questions. Where it says "you propose", decide it yourself and explain your choice in the plan.

## Top priority
Complete coverage. The first thing Nick wants is your plan for how we get every business. Everything else comes after.

## Answers
1. **Google Maps.** Full sweep, and Nick accepts the risk under Google's terms. Plan the whole thing. You can't drive a browser from this terminal, so write exact instructions that a browser agent (Claude in Chrome or Codex) can follow: what to search, how the area and categories are split, every field to capture, how results are saved to the database, and how we know it's finished. Browser agents will not solve "prove you're human" checks or work around a block, so plan for stopping and resuming.
2. **Market.** Brazos and Robertson counties, plus Navasota, Caldwell and Madisonville. You propose how far around each of those three towns to go.
3. **Who sees what.** Nick owns the database, and it stays off CTWP systems. Nick and Ryan both see the business facts. Only Nick sees the merchant-services side. No CTWP customer data goes in unless CTWP agrees. Home addresses are hidden from normal lists.
4. **Public-records requests.** Not now. Use online sources only. This is on the later list.
5. **Alerts.** You propose, and be specific: what Nick receives, when, and what one alert looks like.
6. **Companies that may exist only on paper.** Keep them all, labeled, and hidden by default.
7. **Home-based and one-person businesses.** You propose.
8. **Licensed people.** Keep them as real data, not only as possible prospects. See "Data as a free service" below.
9. **What counts as one prospect.** One record per buying decision. Texas A&M departments usually buy on their own, so each is its own record. You propose the full rule.
10. **Organizations that aren't businesses.** Include them. Churches, schools and government offices are great copier prospects.
11. **How early.** Show everything, however early or uncertain. Nick wants to know.
12. **Which changes deserve a new alert.** You propose.
13. **Closed businesses.** Never delete. Label them and hide them by default.
14. **Paid state new-company list.** No for now.

## New context
- **Two softwares.** Nick plans two separate products on top of this data: one for day-to-day CTWP copier work with Ryan, and one for his Level 3 merchant-services business. Design the database so both can use it.
- **Data as a free service.** For Level 3, the best accounts are business-to-business companies. Nick may offer them free help in return for processing their payments. One example is a daily email of who is doing work nearby by permit type, or a list of licensed contractors. So permit activity, licensed people and similar records have value of their own. Keep them organized and structured, even when the person or company is not a prospect.
- **This repo.** It is for planning right now and will be renamed. The database setup comes soon.

## Step 2: write your plan now
Follow Step 2 in your prompt file. Add two sections after the nine:

10. **Still unclear.** Anything you still need from Nick, each with your recommended answer. Do not stop and wait. Assume your recommendation and keep going.
11. **New ideas.** Anything better than what was asked, including other uses of this data.

Commit and push when done, then stop.
