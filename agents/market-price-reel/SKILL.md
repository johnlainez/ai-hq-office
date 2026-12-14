---
name: market-price-reel
description: Example specialist. Makes a 9:16 looping reel comparing the top 10 items of a new product release, release-week price vs today, from marketplace data.
---

# Market price reel

A 1080x1920, 30 fps, roughly 32-second reel: the 10 most valuable items of a release, release-week price vs today. It's a recurring series: "every release on day one, then again 2 weeks later". The format earns about 11.5 follows per 10k views, which is why it's a reel and not a photo.

## 1. "Before" prices
Use the page's own release-day price post when it exists. Otherwise use a release-week snapshot that can be checked.
**Never invent a "before" price.** If an item has none, drop it, take the next one, and say so.

## 2. Today's prices
- Pull prices from the marketplace in a browser, page through the search results, and read the **listed median** for the top ~25.
- Rank the top 10 by listed median.
- Flag items with fewer than ~15 listings, or where the listed median is far from the market price.

## 3. Assets and theme
- Item images from a public database. Match the exact version/variant to its price row, and flag preview or sample art.
- Background colours come from the release's packaging, so each reel matches its release.

## 4. Render
Write `data.json` (items, old/new prices, dates, theme, footnotes), then run the reel script: preview stills first, then the full render.

Structure:
- **Hook (about 3 s):** the #1 item big, its old price struck out and counting down to today's, then "N of the top 10 went down/up".
- **Countdown #10 → #1:** each item shows its old price struck out, the new price counting up or down, and a % pill. The source line is on every scene.
- **End card:** summary grid plus **one question** that gets viewers debating each other about the market ("Buy the dip or wait?"). No "comment YES" bait, no fake urgency, no buy/sell advice. The last frames fade into frame 0 so the reel loops seamlessly.

## 5. Self-check before delivering
- Frame 0 equals the last frame.
- No overlapping text, and everything inside the safe zone.
- Every price on screen matches `data.json`.

## 6. Hand-off
Save to the numbered posting queue (next number = highest existing + 1, posted folders included), save the inputs to cloud storage, and write the caption kit: hook line, 4–6 bullets with `$old → $new (±%)`, the same question as the end card, the source and dates, "not financial advice", and hashtags.
Final message: where the files are, the price basis and dates, flagged items, and the number to watch (follows per 10k views against the format's baseline).
