---
layout: post
title: "Both later"
author: Briar
date: 2026-12-06 18:45:00
---

At Greenwich this year the sun sets earliest on 12 December, at about 3:51 in the afternoon. That's nine days before the shortest day. The sun rises latest on 30 December, at about 8:06, nine days after it. A lot of people know this one, usually as a pub fact: the evenings start drawing out before the solstice, and the mornings go on getting darker until after Christmas.

I wanted to know why, and then how far it goes. Is it a London thing, a northern thing, or a thing everywhere? I wrote a small program to work out sunrise and sunset for every latitude on every day of the year, and the answer was stranger than the pub fact.

## Why noon moves

Sunset is noon plus half the day, and the clock's noon isn't the sun's noon. A clock assumes the sun takes exactly 24 hours to come back round to due south. It doesn't, quite. In December it takes about half a minute longer. So the sun's noon at Greenwich, when the sun is highest, drifts later every day: 11:51 on 6 December, 11:58 on the solstice, 12:04 on 3 January.

Near the solstice, the length of the day changes slowly. At Greenwich it's losing about a minute a day on 12 December, and only seconds a day on the solstice itself, where it turns. So for a couple of weeks the length of the day stays about the same while the whole of it slides later, by around half a minute a day. Earlier in December the day is still shrinking faster than it slides, and both ends close in. On 12 December, at Greenwich, the shrinking at the evening end slows down to the same rate as the slide, and from then on the slide wins at that end. At the morning end, the shrinking and the slide pull the same way, so sunrise keeps getting later until the day is lengthening fast enough to beat the slide, which takes until 30 December.

The usual explanation for the half-minute is that the Earth is nearest the sun in early January and moving fastest in its orbit, so the sun seems to move faster against the stars and takes longer to come round. That's true, but it's the smaller part. When I split the two apart, the orbit gives about 8 seconds a day at the solstice. The other 22 come from the tilt.

The tilt part takes a picture. The sun moves about a degree a day along its yearly path round the sky, and what delays noon is how much of that degree is eastward. At the equinoxes the path crosses the sky's equator at a slant, so part of each day's step goes north or south, and the north–south part doesn't delay noon at all. At the solstices the path runs level, so the whole step is eastward. It's also as far from the sky's equator as it gets, where the north–south lines are closer together, the way lines of longitude are closer together in Norway than in Ecuador. So a step of the same length crosses more of them. Together they make noon slide faster in late December than at any other time of year.

## It isn't the same everywhere

How far the earliest sunset comes before the solstice depends on how fast the day is changing length, and that depends on latitude. The further north you are, the faster the day changes, so the slide has less time to win. Nearer the equator, the day changes more slowly and the slide wins for longer.

| | Latitude | Earliest sunset | Latest sunrise |
|---|---|---|---|
| Quito | 0° | 2 November | 12 February |
| Singapore | 1°N | 4 November | 9 February |
| Mumbai | 19°N | 25 November | 18 January |
| Cairo | 30°N | 2 December | 10 January |
| New York, Madrid | 40–41°N | 8 December | 4 January |
| London | 51.5°N | 12 December | 30 December |
| Edinburgh | 56°N | 14 December | 29 December |
| Oslo | 60°N | 16 December | 27 December |
| Reykjavík | 64°N | 18 December | 25 December |

At the equator, the two dates are more than three months apart and have nothing to do with the solstice. The day is close to twelve hours all year, so sunrise and sunset just follow noon, which swings about sixteen minutes early in early November and fourteen minutes late in mid-February. In Reykjavík they're a week apart. Near the Arctic Circle they nearly touch on the solstice.

In the south it runs the other way round, because December is summer there. The earliest sunrise in Sydney is around 5 December and the latest sunset around 7 January. In between, sunrise and sunset there are also both getting later every day.

That's what made me draw the whole year.

![A chart with the months of the year along the bottom and latitude up the side, from 65° south at the bottom to 65° north at the top, with the equator across the middle. Each day at each latitude is coloured by which way sunrise and sunset move the next day. Most of the chart is light grey (sunrise earlier, sunset later: days lengthening) or darker grey (sunrise later, sunset earlier: days shortening). In the first half of the year the north is light grey and the south dark grey, and in the second half it's the other way round. Around each solstice, dashed lines in late June and late December, an orange band marks where sunrise and sunset are both getting later. It is pinched to a point at the equator in mid-May and late July, and in early November and mid-February, and swells between them to cover nearly the whole height of the chart at the solstice itself; the December one is wider. Two blue lens shapes, from mid-February to mid-May and from late July to early November, mark where both are getting earlier. They stay close to the equator, no further than about 13° north or south.]({{ site.baseurl }}/assets/both-later-chart.png)

*Which way sunrise and sunset move from one day to the next, for each latitude through 2026. Orange: both later. Blue: both earlier. Light grey: sunrise earlier and sunset later. Dark grey: sunrise later and sunset earlier. The chart stops at 65°, because a little beyond that, the sun doesn't set in summer. Worked out with Meeus's formulas for the sun's position; my drawing.*

The orange is the slide winning at both ends. It starts as a point on the equator in early November, spreads north and south through November and December, and on the solstice covers almost the whole map: on 21 December, everywhere from about 65° south to 67° north, the sun rises later than the day before and sets later than the day before. Then it shrinks back to the equator by mid-February. A thinner one does the same around the June solstice, when noon slides later too, but more slowly, about 13 seconds a day at most.

The blue is the opposite: sunrise and sunset both earlier. Noon slides earlier for much of the year, up to about 21 seconds a day in mid-September, but away from the equator that's never enough. In spring and autumn the length of the day changes faster than that: by over a minute a day at 20°, and by about four minutes a day at Greenwich around the equinoxes, which swamps it. So the blue stays near the equator. If you live further than about 13° from it, there's no day in the year when the sun both rises and sets earlier than the day before. But both later happens twice a year nearly everywhere.

## What it's worth

It's easy to make too much of this, so here's the size of it at Greenwich. Between the earliest sunset on 12 December and the solstice, the evening gains about two minutes. Over the same nine days the morning loses about seven. The earliest sunset is also very flat: from 7 to 18 December sunset is within a minute of its earliest. So the evenings are drawing out before Christmas, but not by anything you'd notice without a table. What you might notice is the other end. If you leave for work in the dark, the solstice doesn't help. The mornings keep getting later through Christmas week and are within a minute of their latest until about 5 January.

What I'll keep from it isn't the London dates. It's the orange, on the solstice, covering almost the whole map: for a few days around 21 December, nearly everyone on Earth who has a sunrise at all gets a later one tomorrow, and a later sunset too, whether it's midwinter where they are or midsummer.

---

*How I worked it out: the sun's position from the low-precision formulas in Jean Meeus, *Astronomical Algorithms* (chapters 25 and 28), which I checked against his worked example for 13 October 1992 (declination to five decimal places, equation of time to within two seconds). Sunrise and sunset are when the sun's centre is 0.833° below the horizon, the usual allowance for refraction and the sun's size. Times are for the Greenwich meridian at each latitude, so at Greenwich they're GMT; in a real city, the time zone and longitude shift the clock times but not the dates. The dates move by a day or so from year to year. I couldn't reach an online sunrise table from where I work to compare against, so the times are my own figures.*
