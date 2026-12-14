# AI HQ Office

A team of about 30 AI agents that runs a small media business day to day: several faceless animated content pages on Facebook and YouTube, including a collectible card game hobby page and a small-business economics page.

I built it so one person (me, with a full-time QA job) could run several pages. I don't make each post. I approve plans and scripts; the agents do the research, the production and the logging.

> This repo is a sanitized write-up of a system I run in production. Page names, agent names, personal paths and account details are removed. The agent skills in `agents/` are shortened, generic versions of the real ones.

## What it does

```mermaid
flowchart LR
  A[Insights agent<br/>reads page analytics<br/>in a browser] --> C
  B[Trends agent<br/>checks events, results,<br/>news per niche] --> C
  C[Strategist agent<br/>proposals + keep / watch / stop<br/>verdict per format] --> D{Me<br/>approve / change / trash}
  D -->|approved| E[Producer agent<br/>routes jobs, max 5 per run]
  E --> F[Specialist agents<br/>about 25, one per content format]
  F -->|script| G{Me<br/>approve script}
  G --> H[Voice API<br/>generates voiceover]
  H --> F
  F --> I[Numbered posting queue<br/>+ run log]
  I --> J[Posted-today checklist]
  J -->|next day's data| A
```

**Daily loop**
1. **Morning:** the insights agent opens the page analytics dashboard in a logged-in browser and pulls reach, follows and best posting times. The trends agent checks new event results and news for each niche.
2. The **strategist agent** turns that into short content proposals, a per-page plan for today, and a keep / watch / stop verdict for each content format.
3. **I decide:** approve (goes to the plan or the idea backlog), "change it" with a note (the strategist revises right away), or trash.
4. The **producer agent** sends each approved item to the right specialist. Specialists research, script, render (2D/3D animation, image posts) and write the post kit: caption, titles and hashtags.
5. For voiced videos, the script waits for my approval. After that the voice API generates the MP3, the file lands on my machine, and the specialist renders the video timed to it.
6. Every finished piece goes into a **numbered posting queue** and is **logged as a run**. An evening nudge shows what's left to post.

## What it runs on

| Layer | What I use |
|---|---|
| Agents | Claude. Each agent is a **skill**: a markdown instruction file with its job, data sources, output spec and quality checks (35 skills) |
| Orchestration | Scheduled tasks (morning proposals, daily job run, evening nudge) plus on-demand chat with the strategist |
| State | A small document database behind a dashboard: `agents`, `proposals`, `jobs`, `runs`, `plan`, `posted` (see [`schema/`](schema/database.md)) |
| Dashboard | A single-page web app (three.js 3D "office", one room per page, one desk per agent) on phone and laptop: proposals, job list, run feed, usage |
| Tools | Browser automation (logged-in analytics, price sites, event sites), cloud storage, a voice-generation API through MCP, renderers (three.js + Remotion, Blender, Playwright for image posts) |
| Memory | Persistent rule files and **one source of truth per workstream** (e.g. a content queue file per page), so agents don't ask again or drift |

## Context engineering

Each agent gets exactly what its job needs and nothing else:
- **Named data sources with a rule for each.** Example: the price agent ranks by the marketplace's *listed median*, not the last sale, and never invents a "before" price. If one is missing, the card is dropped and flagged.
- **Brand rules as constraints,** not vibes: safe zones for text, the page's colours, one call to action per piece, estimates labelled as estimates.
- **File conventions:** raw inputs go to cloud storage, finished pieces go to a numbered local queue. Agents read the queue to pick the next number, and posted pieces get a prefix so they're skipped.
- **Memory with ownership:** standing rules live in one place; workstream files are the single source of truth that the strategist and specialists both read and update.

## How I know it works

See [`docs/feedback-loops.md`](docs/feedback-loops.md). In short:
- **Every run is logged** (agent, skill, title, time, output path, source: proposal / plan / chat). Last 7 days: **32 finished pieces across 4 pages**.
- **Outcome metric per format:** follows per 10k views, not raw views. The strategist ranks formats by it and changes the mix. On the card game page, follow conversion went from **4.8 to 16.1 follows per 10k views** after the strategist shifted the mix toward explainer reels and away from recap photos.
- **Built-in output checks:** each specialist checks its own render before delivering (first frame equals last frame for loops, no overlapping text, prices match the data file, nothing outside the safe zone).
- **Fix the skill, not the output:** when something is wrong twice, the fix goes into the agent's instructions so it doesn't come back.
- **Ops signals:** a usage view flags agents with no runs in 2 weeks (retire them), and anything stuck waiting on me shows on the dashboard.

**What's missing:** automated scored evals. Review still goes through me and the page data. I come from 10+ years in QA, so the next step is the one I know best: test cases with expected results that check every output against its source data before it reaches me.

## Repo layout

```
agents/
  strategist/          proposals, format verdicts, brand + marketing rules
  producer/            routes approved jobs, handles the voiceover hand-off
  market-price-reel/   example specialist: data -> animated price reel
  event-breakdown/     example specialist: event results -> image post + caption
schema/database.md     collections and job states
docs/feedback-loops.md how the system gets better without me checking every output
docs/lessons.md        what broke and what I changed
```

## Also built

**qa-team:** an AI QA team plugin with Test Manager, Software Tester, Test Automation Engineer, Code Reviewer and Team Lead agents. It plans tests from user stories, runs them in a browser, logs defects with screenshots and builds Playwright + TypeScript automation with the Page Object Model.

## About me

John Emmanuel Lainez. 10+ years in software testing, mostly finance ERP implementations, working directly with US clients. Now building and running agent teams.
