---
title: Word games
summary: Three simple phonics games for early readers, with no ads, accounts or app to install.
img: /assets/img/portfolio/word-game.png
link: https://forkthis.co.uk/word-game/
order: 7
date: 2026-11-21
tags: [Kids, JavaScript, Fun]
---

Most reading apps for small children are cluttered with adverts, rewards and upsells. These
are the opposite: three small games with big, clear words and no scores, timers or buzzers.

## The games

- **Word cards.** One word at a time, big enough to read from across the table. Words are
  grouped by short vowel (*cat*, *bed*, *pig*, *dog*, *bug*), plus *sh*, *ch* and *th* words
  and four-letter blends like *frog* and *jump*. The vowels can be coloured to help find the
  middle sound.
- **Picture match.** Read the word, then tap the right picture out of three. Pictures that
  could be mistaken for each other, like a cup and a mug, never appear together.
- **Finish the sentence.** Read a short sentence and choose the word that fills the gap. Only
  one of the three makes sense, so it takes understanding as well as sounding out.

A wrong answer just fades, so there's always another try. A speaker button reads the word or
sentence aloud, but only when asked, so children get to try first.

## How it works

Each game is a single HTML file with no dependencies beyond a web font
([Andika](https://software.sil.org/andika/), designed for beginning readers, with the
single-storey *a* and *g* that children learn to write). The pictures are emoji, and speech
uses the browser's built-in voices. The site is published to GitHub Pages by a small Actions
workflow whenever a game changes.
