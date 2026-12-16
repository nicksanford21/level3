# Work log: Claude

Newest entry at the bottom. Times are UTC, taken from the commits. The entries for December 15 were written at the end of that day, when the log rule was added.

## 2026-12-15

### 22:44 to 22:49 · Round 1: questions for Nick
- **Did:** tested state, local and federal sources with small samples, then wrote 13 questions, each with a recommended answer.
- **Why:** the answers decide the size and shape of the database.
- **Found:** no single list is enough. Of 19,392 active franchise-tax companies in the two counties, only 2,768 also had an active sales-tax permit. Google's terms forbid bulk copying from Maps.
- **Result:** `docs/fresh-database/claude-questions.md` on `plan/claude`, commits `4c47370` and `844d4f8`, [PR 1](https://github.com/nicksanford21/level3/pull/1).

### 23:19 to 23:49 · Round 1: the plan
- **Did:** read Nick's answers, measured how the lists overlap, sized the Maps sweep and wrote the plan. Sub-agents checked sources and wrote a raw draft. I decided the approach and wrote the final version, reusing the draft's Maps search terms.
- **Why:** Nick's top priority is complete coverage.
- **Found:** in Brazos, 2,913 of 6,372 sales-tax locations matched neither Overture nor the business property list. The matching was quick, so that figure is approximate. This repo was public.
- **Decided:** combine public lists with a two-part Maps sweep, then test against lists and streets we haven't used.
- **Not checked:** Maps speed, result limits and place IDs. Several local sites blocked our tools.
- **Result:** `docs/fresh-database/claude-plan.md`, commit `194eed0`.

### 23:53 · Round 2: review of Codex's plan
- **Did:** compared the two plans and listed what to take from each.
- **Found:** Codex was stronger on blank areas, separate copier and card decisions, farms, and testing small towns fairly. Its Maps sweep waited for permission and its workload wasn't added up.
- **Result:** `docs/fresh-database/claude-review-of-codex.md`, commits `7f0254e`, `2115a2d` and `10ca076`.

### 23:56 · Round 3: build spec
- **Did:** read Codex's review and merged both plans into one spec and a numbered build plan.
- **Decided, and why:**
  - One private data repo, not the three I suggested in my review. Only Nick needs access at first, and there are no merchant notes yet.
  - Both counties, three full ZIP codes and five-mile zones around the towns, so neither plan's area is lost.
  - Lock seven lists away before loading anything, so the tests are fair.
  - Include the full Maps sweep, although it's on the later list, because coverage can't be claimed without it. Nick still needs to confirm this.
- **Result:** `docs/goals/business-coverage/` on `spec/business-coverage`, commit `bd6b3a9`, [PR 3](https://github.com/nicksanford21/level3/pull/3).

### 23:58 · Spec updated with Nick's answers
- **Did:** merged `main`, marked Nick's three answers in the spec, and made log entries and small commits a requirement of every task. Started this log.
- **Why:** Nick wants the work to be traceable later.
- **Decided, and why:** names and addresses stay complete in the data files. Normal lists still show only the town and ZIP for home businesses, because Nick asked for that earlier. Data runs stop if the data repo isn't private, since the new rule depends on it.
- **Found:** GitHub still showed this repo as public when I checked. The coordinator is changing it.
- **Next:** Nick answers the four open decisions in `spec.md` and does the owner setup in `plan.md`. Then Task 1, the Hearne list, can start. Nothing has been built yet.

## 2026-12-16

### 00:06 · Start: fix round for Codex's review of the spec
- **Doing:** answering all seven findings in `origin/review/codex-spec`, following the coordinator's rulings.
- **Why:** Codex's verdict was "changes needed."
- **Next:** fix the spec first, then the plan, then record the result here.
