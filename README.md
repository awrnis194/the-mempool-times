# The Mempool Times

**Crypto news, led by the numbers.** A news site that measures the market, writes its own stories and publishes itself every four hours.

**[themempooltimes.com](https://themempooltimes.com)** · live since December 17, 2026

![The front page, with a lead story about bitcoin options](assets/front-page.jpg)

## How a story gets made

1. **Measure.** Every four hours it reads about 40 large coins and some 30 market series.
2. **Look for what's rare.** A reading only counts if it's unusual against its own history.
3. **Write.** The figures go into sentence templates that were written by hand.
4. **Check.** An automated copy desk reads every story, and one that fails a check is dropped.
5. **Publish.** The story goes out with its chart and its source.

No language model writes anything while the site is running. The same data always produces the same words, so a sentence can be traced back to the number behind it.

## What's on it

| Section | What you get |
|---|---|
| **Data stories** | A record, a first in months, a streak that won't end. Each story says how rare the event is and what followed earlier cases |
| **The Lede** | The morning briefing: prices, flows, sentiment and derivatives in one read |
| **The Mempool 20** | The site's own index of 20 large coins, weighted by market value |
| **25 live charts** | ETF flows, funding, halving cycles, a market map and more |
| **The wire** | Headlines from 18 publishers, grouped by story, credited and linked |

| Market map | Chart viewer |
|---|---|
| ![The 50 biggest coins drawn as tiles](assets/market-map.jpg) | ![A bitcoin chart with moving averages](assets/chart-viewer.jpg) |

## Rules it keeps

- Every number has a named source.
- It never forecasts a price or says what to buy.
- It takes no payment for coverage. Ads are labeled and have no say in what gets published.
- If a source is down, any story that needs a fresh reading waits for it.

## Under the hood

- Node.js with no dependencies, about 26,000 lines including tests
- Static pages on Cloudflare Pages, built and published by GitHub Actions
- 694 unit tests, plus a suite that breaks every data source and checks the site still builds
- A watchdog that checks the live site and republishes if it has fallen behind

The source code is private. Nothing here or on the site is financial advice.
