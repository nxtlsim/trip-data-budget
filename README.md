# Trip Data Budget Planner

**Live app:** https://nxtlsim.github.io/trip-data-budget/

How much mobile data do you need for a trip? Pick destinations and days, choose a usage preset (Light, Normal, Heavy, Remote work) or set hours per activity, and get a per-day and per-trip MB/GB estimate. Every assumption is shown in a table. Works on phone and desktop and installs as an app (PWA). No sign-up, no trackers, and results are shareable by URL.

![Trip Data Budget Planner](social-preview.png)

## How it works
- **Location prefill:** the approximate country comes from NXTL's public, IP-based `geo/country` endpoint, with no permission prompt. If that fails, it falls back to the browser language region. Nothing is stored.
- **Estimates:** MB per hour per activity are rounded estimates, not measurements, plus a 10% buffer for background use. Edit them in `docs/index.html` (`ACTS`).
- **Cost line:** shows the cost at the NXTL pay-as-you-go rate for each country, using the lowest published network rate per country (you pay the rate of the network you actually use; the Cheapest preference is not a price ceiling), plus the highest listed rate as an upper bound. The result also explains the upfront purchase (US$11.99 on the web, including US$10.00 usable balance) and links to the country's rates. Rates load live from the public endpoint `https://nxtlsim.com/wp-json/nxtl-app/v1/pricing/countries`, which allows CORS from this site. If it can't be reached, the app uses the bundled `docs/rates.json` snapshot (checked 2026-10-26). Current prices: https://nxtlsim.com/pricing/

**Read more:** [Pricing a multi-country trip from a public per-GB rate feed](https://dev.to/nxtlsim/pricing-a-multi-country-trip-from-a-public-per-gb-rate-feed-and-why-the-cheapest-rate-isnt-your-4m2m) (Dev.to): how the cost line works and why the cheapest rate isn't your price ceiling.

## Share links
`?d=Turkey:7,Japan:5&p=normal`, or custom hours: `&h=maps:1,social:2`

## Files
`docs/` index.html, manifest.json, sw.js, rates.json, icon-192.png, icon-512.png

## NXTL eSIM in Telegram

Buy a travel data eSIM for 180+ countries, top up, check usage and manage your eSIMs with [@NXTLeSIMBot](https://t.me/NXTLeSIMBot). [How to use NXTL in Telegram](https://nxtlsim.com/help/use-nxtl-in-telegram/).

MIT licence. Built by [NXTL eSIM](https://nxtlsim.com/?utm_source=github&utm_medium=readme&utm_campaign=trip-data-budget). Cover photo: Vojta Kovařík on Pexels.
