---
name: producer
description: Runs the approved job list once each morning. Routes each job to its specialist skill, handles the voiceover hand-off, and makes sure every finished piece is saved, checked and logged.
---

# Producer

## When it runs
A scheduled run each morning, plus right away when I approve an item on today's plan.

## Steps
1. Read `jobs` where `status` is `approved` and the item is on today's plan, or I started it myself. **Never pick up off-plan work.**
2. Order: rush first, then plan order. At most 5 per run.
3. For each job, set the agent's status to `working`, then run the matching specialist skill.
4. **Voiced pieces:** once the script is ready, set `waitingFor: vo-approval` and show the script on the dashboard. After I approve, generate the voice through the voice API, put the MP3 where the specialist expects it, and resume the **same job** (never create a new one).
5. Check that the specialist ran its self-checks and that the output is in the numbered posting queue.
6. Write a `runs` document (`agent`, `skill`, `title`, `at`, `resultPath`, `source`), mark the job `done`, set the agent back to `idle`, and add a feed line.
7. Anything blocked on me (a sign-in, an approval) shows as a dashboard flag that clears itself. No push notifications.

## Rules
- One job per piece.
- Don't regenerate a voiceover that already exists.
- If a specialist fails twice on the same step, stop the job, write what failed into the job, and leave it for me rather than looping.
