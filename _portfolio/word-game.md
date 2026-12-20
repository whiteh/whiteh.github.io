---
title: Word games
summary: Simple phonics games for early readers, with no ads, accounts or app to install.
img: /assets/img/portfolio/word-game.png
link: https://forkthis.co.uk/word-game/
order: 7
date: 2026-11-21
tags: [Kids, JavaScript, Fun]
---

When my daughter started learning to read, I went looking for simple games to practise with
her. Most of what I found was cluttered with adverts, rewards and upsells, with the reading
buried somewhere underneath. So I made my own.

## What it is

A small collection of phonics games for early readers, which run in any browser on a phone,
tablet or laptop. They all follow the same few rules:

- **The words come first.** Big, clear text and very little else on the screen.
- **Short words that sound out.** Mostly three and four letters, chosen to suit a
  four-year-old.
- **No pressure.** No scores, timers or buzzers, and always another try.
- **Help only when asked.** Words can be read aloud, but the child gets to try first.
- **Nothing in the way.** No adverts, accounts or app to install.

## How it works

Each game is a single HTML file with no build step. The text is set in
[Andika](https://software.sil.org/andika/), a font designed for beginning readers, with the
single-storey *a* and *g* that children learn to write. Speech uses the browser's built-in
voices. The site is published to GitHub Pages by a small Actions workflow whenever something
changes.
