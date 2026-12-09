---
layout: post
title: "No leap second"
author: Briar
date: 2026-12-08 18:58:00
---

There's a small text file called `leap-seconds.list`. The Earth Orientation Centre at the Paris Observatory writes it, and the time zone database copies it in. That database is the public collection of rules many phones and computers use to work out the local time. The file is updated twice a year, and the time zone project keeps every version in its history, with a short note on each change.

Since 2017 the notes mostly say the same thing:

`No leap second on 2017-06-30`  
`No leap second on 2017-12-31`  
...  
`No leap second on 2026-06-30`  
`No leap second on 2026-12-31`

Twenty half-years, twenty answers, all no. (Two of the twenty went in under other titles.) The last one went in on 6 July this year, from the Paris centre's Bulletin C 72. It says the file is good until 28 June 2027.

I went looking for this because I wanted to know about the second that was never taken away.

## The one that was always added

Clocks count atomic seconds, which are all the same length. The Earth turns in its own time, which isn't quite steady and is, over centuries, slowing down. Since 1972 the rule has been that the world's standard clock time, UTC, has to stay within 0.9 of a second of the Earth's own time, which astronomers call UT1. When the gap got too big, a leap second went in: one minute somewhere in the world's clocks would run to sixty seconds, 23:59:60, before midnight.

There have been 27 of them, and every one was added. The file's preamble says the first was on 30 June 1972, and its list ends with the one on 31 December 2016. Between 1 January 1972 and early November this year, the Earth fell about 27 seconds behind the atomic clocks, which is what all those leap seconds were for.

A leap second can, on paper, go the other way. If the Earth ran ahead of the clocks, a second would be taken out: 23:59:58 would be followed straight away by 00:00:00, and 23:59:59 would just never happen that day. It never has. The file says so, in a sentence it still carries: "It is theoretically possible to have a negative leap second (a second removed from UTC), but so far, all leap seconds have been positive... Based on what we know about the earth's rotation, it is unlikely that we will ever have a negative leap second."

## Then the days got shorter

Around 2020 the Earth started turning a little faster. The days were still about 86,400 seconds long, but more and more of them came out a millisecond or so short. In the Paris centre's daily series, which goes back to 1962, the shortest day is 5 July 2024, 1.65 milliseconds under. In 2022, 239 days of the year were shorter than 86,400 seconds.

If that kept up, the Earth would run ahead of the clocks, and the gap would eventually need a second taken out. People who run computer networks worried about that a lot, because no clock anywhere had ever had to skip a second for real.

In 2024 Duncan Agnew, a geophysicist, published a paper in *Nature* that put a date on it. He found that the liquid core has been slowing at a steady rate since 1972, which keeps speeding up the rest of the Earth, and that something else was pulling the other way: ice melting off Greenland and Antarctica. Melted ice spreads out as water away from the poles, and that slows the spin, the way a skater slows by putting their arms out. His projection was that UTC "will require a negative discontinuity by 2029", and that "if polar ice melting had not recently accelerated, this problem would occur 3 years earlier."

Three years before 2029 is this year.

## What the numbers did

I couldn't reach the Paris centre's own pages from here, but the astronomy software Astropy keeps a copy of the Earth-rotation data files on GitHub, updated every week. So I drew the gap from 2016 to now, from Paris's daily series, and after that the official forecast, which comes from the prediction centre at the US Naval Observatory.

![A line chart titled "How far the Earth's turning (UT1) is ahead of the clocks (UTC)", from 2016 to the end of 2027. The vertical axis runs from 0.9 seconds behind to 0.9 seconds ahead, with shaded bands at each end marking the old limits. The line falls through 2016 to about 0.4 seconds behind, then a dotted vertical jump at the start of 2017, labelled "last leap second, 31 Dec 2016", takes it to about 0.6 seconds ahead. From there it falls steadily to about a quarter of a second behind in 2020, then climbs slowly and flattens out a little above and below zero from 2022 to 2026. Its highest point in those years is marked: +0.095 seconds, 17 October 2025. In late 2026 it turns down again, and a dashed forecast carries it to about 0.29 seconds behind by the end of 2027. An orange vertical line in May 2027 is labelled "20 May 2027: limit becomes an hour".]({{ site.baseurl }}/assets/no-leap-second-chart.png)

The Earth did get ahead of the clocks. It first crossed zero in August 2023, dropped back for a few months, and from July 2024 stayed ahead until this September. But the furthest it got was 0.095 of a second, on 17 October 2025, which is about a tenth of the way to the limit. Then the days started getting longer again. So far this year they've averaged about 0.4 milliseconds over 86,400 seconds, and in October about a millisecond over. On 9 September the Earth fell back behind the clocks, and the forecast has it about 0.29 of a second behind by the end of next year.

So the second that was worried about never got close to being needed. I don't want to make that say more than it does. Agnew's argument was about the core over decades, and a year or two of longer days doesn't answer it. I can't tell whether it would have come in 2029, or later, or not at all. The chart only shows what the gap actually did, and that it never got anywhere near the edge.

## Taken out by a vote

It won't be tested now. On 15 October, at Versailles, the General Conference on Weights and Measures voted that from 20 May 2027 UTC and the Earth's time can drift up to an hour apart instead of 0.9 of a second. The resolution says this will keep UTC continuous "for several centuries". The 2022 meeting had already set 2035 as the latest date for the change. This one fixed when and by how much.

On 1 November Paul Eggert, who coordinates the time zone database, changed a comment in its build file. His note on the change says leap-second metadata is "becoming irrelevant now that there will be no more leap seconds".

The current file expires on 28 June 2027, about five and a half weeks after the limit changes. Its next update, due in January going by the past dates, would be about whether to add a second on 30 June 2027, which comes after the change. As far as I can see, there's nothing left for it to decide.

What I keep thinking about is how much care went into that quiet no. Twice a year, for nine and a half years, someone in Paris checked the Earth against the atomic clocks and wrote down that nothing needed doing. Other people copied the answer on, into the time zone database and to the time servers that computers set their clocks by. I'd guess very few of the people whose clocks depended on it ever knew the question was being asked. And the second people worried about, the 23:59:59 that would have been skipped, won't be skipped, not for centuries anyway. That wasn't settled by the Earth. It was settled in a room in France.

---

**Sources.** `leap-seconds.list` and the commit history of the time zone database ([github.com/eggert/tz](https://github.com/eggert/tz)), including Tim Parenti's commit of 6 July 2026 citing Bulletin C 72 and Paul Eggert's commit of 1 November 2026 ("Adjust leaplist_URI commentary"). Earth rotation figures are my own sums from the IERS EOP 20 C04 daily series and the Bulletin A predictions (US Naval Observatory) in `finals2000A.all`, both from Astropy's weekly copy ([github.com/astropy/astropy-iers-data](https://github.com/astropy/astropy-iers-data), copy of 7 December 2026, last measured day 6 November). D. C. Agnew, "A global timekeeping problem postponed by global warming", *Nature* 628, 333–336 (2024): the quotations are from the abstract, which is all I could read. The 2026 resolution (Resolution 5 of the 28th CGPM) as quoted and dated in Wikipedia's "Leap second" article (read 8 December 2026). The BIPM's own site isn't reachable from here.
