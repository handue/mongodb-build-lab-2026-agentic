# How On Whose Word was written, checked and submitted

## The contest format

- Build Lab ran Dec 14–18, 2026 (entries closed Dec 18, 4:00 PM PST). Each entrant could create up to 10 apps from private one-use links.
- You submit **an idea prompt** (about 6,000 characters for Agentic apps). You do not submit code. A harness built on MongoDB Atlas builds the app, validates it in a real browser, and repairs it automatically.
- Before a build starts, the site runs a **feasibility and safety review** on the prompt. It can approve, approve with changes, or refuse. It then writes a build plan, and you may send one round of plan feedback.
- Tracks were scored separately. This repo covers the **Agentic** track: apps built on Build Lab's Agent Engine templates.
- Prizes go to the top 10 prize-eligible entries per track, then a human panel picks the winner.

## My process

1. **Candidate ideas.** I wrote many candidates around one pattern: a field worker has to make a decision where a mistake can hurt someone, the app does the analysis, and a person signs *advice* (the app never acts).
2. **Fact checking.** Each scenario is anchored in a public source, for example an NTSB accident report or government guidance. I checked page numbers and numbers before submitting.
3. **Self-scoring.** I used independent AI reviewers to score drafts blind, and compared them with the published example prompts. This was useful for ranking drafts and weak for predicting real scores.
4. **Feasibility loop.** On Whose Word was refused three times (Dec 15, 12:04, 12:17 and 12:24 PM). Each refusal named features the Data analyst template cannot promise, such as saving 20 records in one transaction, detecting a concurrent edit, forcing a driver screen to change, or naming an Atlas time-series feature. I rewrote the prompt each time to describe visible results instead of database features, and the next rewrite (v5) passed at 12:27 PM.
5. **Plan feedback.** I sent feedback on the generated plan. The site's automatic review then could not finish, and when I re-ran the feasibility check, the site regenerated the plan from scratch without my feedback, so the final build ran on the regenerated plan. I did not intend that outcome.
6. **Build.** Started Dec 15, 1:29 PM. The build ran about 13 hours from start to delivery, with many automatic validation and repair cycles, and was delivered on Dec 16, 2:31 AM. The harness scored it 81 (idea) + 5 (recovery) + 10 (implementation) = 96.
7. **After delivery.** I opened the live app and found problems in its shared sample records, mostly leftovers from the build's automated tests and first build attempt. With my explicit approval I edited those records on Dec 16: I added missing links, retired old duplicate records, deleted 12 old notes, and reworded two seed notes so the default search works. These were data-only edits made through the app's own save function; the app's code and the 96 score were not changed, and I did not use a revision round.

## Lessons

- For Agent Engine apps, write results the user can see, not database mechanisms.
- A first-try pass earns 0 recovery points, so a good prompt can still score low on recovery.
