---
title: Bargain Hunt Daily
summary: A daily puzzle made from real Bargain Hunt lots. Pick the three you think made the most at auction, then see how you did.
img: /assets/img/portfolio/bargain-hunt-daily.png
link: https://bargain-hunt-daily.pages.dev/
order: 7
date: 2026-11-22
tags: [Games, JavaScript, Python, Docker]
---

A Wordle-style daily game built on the data from [Bargain Hunt in numbers](https://bargains.forkthis.co.uk).
Each day there are eight lots from the show, each with its picture and what the team paid.
Pick the three you think made the most at auction, then watch them go under the hammer.

## How to play

- **Pick three lots.** Tap a card to pick it, and again to drop it.
- **Take them to auction.** Your three are revealed one at a time and your score is the
  total profit or loss. If all three made a profit, you win a **Golden Gavel**, as on the show.
- **Share.** Copy a short result, with a coloured square per lot, to send to friends.
- **Yesterday's sale.** Like Wordle, the rest of the day's results stay hidden until
  tomorrow, when you can see every lot, the best possible three and whether you found them.
- **Keep going.** A running total, a gavel count and a daily streak are kept in the browser.

## How it works

1. **Pictures.** The item pictures come from the scraper's video frames. Each one has the
   show's result banner painted over, and is then checked with OCR: if a result or price
   can still be read, the lot is left out so the picture can't give the answer away.
2. **Schedule.** Days are only ever added to a schedule file, never changed, so everyone
   gets the same sale on the same day. Lots that have been on sale only come back after a
   long rest.
3. **Site.** A plain static page with no build step or dependencies. It works out the day
   from the player's clock in UK time, and is published to Cloudflare Pages. Nothing runs
   daily: each player's page opens the day by itself.
