<p align="center"><a href="https://themempooltimes.com"><img src="assets/front-page.webp" width="100%" alt="The front page on December 24, 2026. The lead reads: $9.41 billion of bitcoin options expire Friday, 40% of all there are on Deribit. Below it, a gold paper boat on a dotted sea."></a></p>

# The Mempool Times

**Bitcoin, counted block by block.** A news site that reads the network and the market, writes one briefing a day from its own numbers, and publishes itself.

**[Read it at themempooltimes.com](https://themempooltimes.com)** · live since December 2026

## How a briefing gets made

1. **Measure.** It reads every Bitcoin block of the day before, the payments still waiting, and thirty sets of market data.
2. **Compare.** Each figure is set against its week, its month and the past year. The most unusual one leads.
3. **Write.** The numbers pick the sentences from templates in the code. The charts are drawn from the same figures.
4. **Check.** Eight groups of checks go over every piece, and one fault holds it back.
5. **Publish.** It goes out with its sources, how each number was worked out and the exact time. Then the software opens the live page and compares it with what was meant to go out.

No language model writes anything while the site is running. The same data always produces the same words, so a sentence can be traced back to the number behind it. AI tools helped write the software, its templates and the first drafts of the guides, and [the About page](https://themempooltimes.com/about/) says so.

## What's in it

<p align="center"
><a href="https://themempooltimes.com/brief/"><picture><source media="(max-width: 620px)" srcset="assets/briefing-phone.webp" width="100%"><img src="assets/briefing.webp" width="50%" align="top" alt="A daily briefing. The headline reads: Bitcoin's miners earned $17 million on Wednesday, 0.7% of it from fees."></picture></a
><a href="https://themempooltimes.com"><picture><source media="(max-width: 620px)" srcset="assets/night-edition-phone.webp" width="100%"><img src="assets/night-edition.webp" width="50%" align="top" alt="The night edition of the front page, printed in white and gold on black"></picture></a
></p>

<p align="center"
><a href="https://themempooltimes.com/charts/heatmap/"><picture><source media="(max-width: 620px)" srcset="assets/market-map-phone.webp" width="100%"><img src="assets/market-map.webp" width="50%" align="top" alt="The market map: the 50 biggest coins drawn as tiles, sized by what they're worth and gold when the price is up"></picture></a
><a href="https://themempooltimes.com/charts/"><picture><source media="(max-width: 620px)" srcset="assets/chart-viewer-phone.webp" width="100%"><img src="assets/chart-viewer.webp" width="50%" align="top" alt="The chart viewer: bitcoin's price from June to December with two moving averages"></picture></a
></p>

| Section | What you get |
|---|---|
| **[The daily briefing](https://themempooltimes.com/brief/)** | The day's blocks, fees and miners, then prices, fund flows, options and what's due next |
| **Stories** | Only when a reading passes a fixed line, such as a rare price move, a difficulty change or a theft |
| **Week in Review and Monthly Report** | What changed, set against earlier weeks and months |
| **The Mempool 20** | The site's own index of 20 large coins, weighted by market value |
| **[25 chart pages](https://themempooltimes.com/charts/)** | ETF flows, funding, halving cycles, a market map and more |
| **A day and a night edition** | One button prints the whole paper in white on black |

## Rules it keeps

- Every number has a named source.
- It never forecasts a price or says what to buy.
- It takes no payment for coverage.
- If a source is down, whatever needs a fresh reading from it waits.
- A quiet day gets a briefing and nothing else.

## Under the hood

- Node.js with no dependencies, about 24,000 lines including tests
- Static pages on Cloudflare Pages, built and published by GitHub Actions
- 662 unit tests, plus 419 runs that break the data sources in different ways and check the site still builds
- A watchdog that checks the live site and starts an update if one is late

The source code is private. Nothing here or on the site is financial advice.
