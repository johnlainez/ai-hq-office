# Feedback loops

How the system gets better without me checking every output.

## 1. Outcome loop: page data changes the plan

The insights agent reads the analytics every morning. The strategist keeps a running table of **follows per 10k views by format**. That's the metric that matters for growing a page, and raw views would mislead.

What that table showed on the card game page, over roughly a month:

| Format | Follows per 10k views |
|---|---|
| Sealed-product price reels | ~48 |
| Strategy explainer reels | ~38 |
| Decklist reels | ~20 |
| Meme / skit reels | ~5 |
| Event recap photos | ~1.6 |

What changed because of it:
- Explainer reels became a fixed 2–3 per week. Recap photos are capped at one per weekend, and they now tease the next day's reel instead of giving everything away.
- Follow conversion went from **4.8 to 16.1 follows per 10k views** in the following period.
- Evening posts underperformed, so posting moved to morning and afternoon slots, with the next morning's post picked the evening before.
- One event was missed because its results were posted late, so the trends agent now checks event results every day, not only on weekends.

Each format gets a **keep / watch / stop** verdict. The strategist flags and suggests; I make the call.

## 2. Correction loop: fix the agent, not the output

When an output is wrong, the fix goes into the agent's skill file so the mistake can't come back. Examples:
- 3D characters clipping through tables and counters → a placement rule and a check in the 3D skills.
- Voiceover scripts using a tag on every line → a credit-saving script format (tags only when the emotion changes, the whole script on one line). This cut voice-generation cost.
- Price reels using the wrong price basis → one named basis (listed median) for every price agent.

## 3. Self-checks before delivery

Each specialist checks its own output before it reaches me:
- Looping videos: the first and last frames must match.
- Text: nothing overlaps, and everything sits inside the platform's safe zone.
- Data: every number on screen matches the data file, and anything uncertain (few listings, preview art, ties in placings) is flagged in the hand-off message.
- Image posts: the renderer reports overflow, and the agent shortens text instead of shrinking it.

## 4. Ops loop

- **Usage view:** runs per agent over 7 days and 4 weeks. Agents with no runs in 2 weeks get flagged, and I retire or rehire them.
- **Stuck view:** anything waiting on me (a script to approve, a sign-in) shows on the dashboard and clears itself once it's done.

## What's next: real evals

Today the loop runs through page data, self-checks and my corrections. The next step is automated evals, scored and run before an output reaches me:
- **Data evals:** re-pull the source and diff every number on screen against it.
- **Render evals:** frame checks (loop, safe zone, overlap) as scripted tests with pass/fail, not just instructions.
- **Content evals:** a rubric (hook in the first 2 seconds, one call to action, claims backed by data) scored on a sample, tracked over time.

That's where 10+ years of QA comes in: an eval is a test case with an expected result.
