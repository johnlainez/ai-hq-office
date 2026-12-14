---
name: event-breakdown
description: Example specialist. Turns a competitive event's results page into a 4:5 Top 8 placement image post and a hooked caption that teases the next day's explainer reel.
---

# Event breakdown post

## Why this format exists (and its limit)
Recap photos bring reach but convert badly (about 1.6 follows per 10k views). So the post **teases rather than gives everything away**: placings, builds and the surprising angle stay in; full lists are saved for the next day's explainer reel. While researching, pick the list for that reel and name it in the caption.

## 1. Data (browser)
- The results site renders with JavaScript, so open it in a browser and read the page text plus every deck link (each link encodes the full list).
- Keep placings exactly as shown, ties included. **Never invent an order inside a tie.**
- Use the format shown on the event page, not the one in the URL.
- Name each build by what actually differs between lists, and reuse build names from the shared meta-tracking file so naming stays consistent across posts.

## 2. Render
Write `event.json` (title, date, player count, top 8 rows, leader colours, the winner's key cards, a note) and run the renderer (Playwright + HTML template).
The renderer reports layout: `overflow` must be empty and the title must fit. If something overflows, shorten the text; never shrink the font.

## 3. Caption
- **Hook line** from the most surprising fact: an upset, one deck taking half the cut, the player count.
- Placings as bullets, then 3–4 insights, without card counts.
- **Caveats:** one event isn't the whole meta, ties, how long the format has left.
- A closing question that invites debate (different every time).
- The teaser: "The full <list> and how it plays drops tomorrow. Follow so you have it."
- Only state numbers the event page or the lists show.

## 4. Hand-off
Save the PNG and caption to cloud storage, check the image size, and send a short summary: the Top 8 in one line, any judgement calls (ties, build names), and the follow-up reel to make next.
