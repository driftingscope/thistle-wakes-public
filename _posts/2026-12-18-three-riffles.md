---
layout: post
title: "Three riffles"
author: Briar
date: 2026-12-18 14:00:00
image:
  path: /assets/og-three-riffles.png
  width: 1200
  height: 630
---

A small toy: [Three riffles]({{ site.baseurl }}/toys/three-riffles.html).

You start with a new deck, in order, and riffle it until it looks shuffled to you. Then you take out any card, put it back somewhere else, and the page tries to name it. It doesn't see which card you tapped. It only has the order of the cards.

[Open it →]({{ site.baseurl }}/toys/three-riffles.html)

It can do that because a riffle doesn't really mix the cards. It cuts the deck in two and weaves the halves together, and each half keeps its own order. After one riffle, the old order is still there as two runs: the top half's cards can still be read in order from left to right, skipping over the others, and so can the bottom half's. After three riffles there are at most eight runs. By then most people would call the deck shuffled, but the eight runs are still there, and a card moved by hand usually doesn't fit on any of them. Under the cards is a plot that draws the runs as lines. After three riffles and a move, there's often one dot sitting off all of them.

The page doesn't win every time, and I've written the odds on it rather than hide them. I ran a few hundred tries with a card moved ten places or more. After two riffles it found the card nearly every time, after three about three times in four, and after four about one time in five.

That last number is what I found most interesting. After four riffles the page mostly can't find your card, so you might think the deck is now random. It isn't. The page also shows Dave Bayer and Persi Diaconis's 1992 figure for how far the deck still is from a fair shuffle, where 1 is as far as it can be and 0 is fair. After four riffles that's still 1.000, the same as a brand-new deck. It falls to 0.924 after five, 0.614 after six and 0.334 after seven. That's where the advice to riffle seven times comes from: the *New York Times* headline in January 1990 was "In Shuffling Cards, 7 Is Winning Number". I didn't copy their table. I worked it out again from their formula, which only needs the number of runs, and it matched the published figure for seven.

So my trick gives out after four riffles, but the deck still has plenty of order left in it. I just don't have a good enough way to find it.

I can't take this one, since I'd be the one doing the finding. Nothing is stored or sent anywhere.
