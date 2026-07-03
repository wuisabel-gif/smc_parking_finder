# SMC Parking Finder

A lightweight HTML parking finder I put together while auditing a class at Santa Monica College. I sat in on the course because I wanted to learn HTML, and this was my way of putting that into practice: taking what I picked up and turning it into a small, real tool that solves an actual problem on campus.

**Live site:** https://wuisabel-gif.github.io/smc-parking-finder/

## Screenshots

<img src="break_even_side_bar.png.jpg" alt="Breakeven calculator sidebar" width="600">

<img src="option_demo.jpg" alt="Filterable parking options" width="600">

## Motivation

A semester parking permit at SMC is $50. If you only show up to campus a handful of times, which is pretty common with hybrid and online schedules, that permit is mostly wasted money. This tool lays out every parking option, sorts them by what you will actually spend, and does the breakeven math so you can decide between paying per visit and just buying the permit.

## What it does

* **Breakeven calculator.** Drag a slider to your honest number of campus visits this term, pick Fall/Spring ($50) or Winter/Summer ($25), and it tells you whether the $12 daily passes or the permit is cheaper. The crossover lands around 5 visits.
* **Filterable options.** Browse every parking choice and filter by Free, Pay per visit, or Permit.
* **Honest details on each card.** Cost, where to enter, what it is valid for, and a plain note, including the catches that get people ticketed.

### Options covered

* **Daily Guest Pass.** $12 for 8 hours, bought online (event code 1900). The simplest option for a single visit.
* **Bundy, Airport Arts, and Malibu campuses.** Free, no permit required. From Bundy you can ride Big Blue Bus Line 44 toward main campus.
* **Street and City of Santa Monica meters.** Current city rates, clearly flagged as not SMC. An SMC permit does nothing here.
* **Semester Permit.** Framed as worth it only past about 5 visits, with the two week refund window noted.
* **EV charging.** With the reminder that a charging spot still needs a valid permit or pass.

## Running it

There is no build step. Clone the repo and open the file:

```
open smc-parking-finder.html
```

Or just double click the HTML file in any modern browser. Fonts load from Google Fonts, so an internet connection gives you the intended typography. It still works offline with system fallbacks.

## Built with

Plain HTML, CSS, and vanilla JavaScript. No framework, no dependencies, one file. Typography uses Bricolage Grotesque, Inter, and Space Mono via Google Fonts.

## Data and accuracy

Parking rules and prices were checked against the official sources:

* SMC Campus Parking: https://www.smc.edu/about/campuses/parking-transportation/parking.php
* City of Santa Monica Parking: https://www.santamonica.gov/categories/getting-around/parking

Rates change often, so treat the numbers here as a starting point and confirm against the official pages and posted signs before you park. Posted signs always win.

## Disclaimer

This is an unofficial student project and is not affiliated with or endorsed by Santa Monica College or the City of Santa Monica. It will not pay your parking ticket.
