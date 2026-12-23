# India Stock Watchlist

A public, read-only screen of NSE-listed companies for long-term research.

- **Page:** `index.html`, a single static page served by GitHub Pages.
- **Data:** read live from a Supabase (PostgreSQL) database through its public, read-only API:
  - Financials from Screener.in, loaded by a Supabase function and refreshed after each results season (20 Feb, May, Aug, Nov).
    For each company it uses whichever page, consolidated or standalone, has the most recent quarter.
  - Prices from NSE's official end-of-day file, loaded each trading evening.
  - Scores worked out in the database (view `mv_site`, refreshed every 20 minutes).
- **Scores:** 40% quality (ROCE, debt, cash conversion, promoter selling), 30% growth (5- and 3-year sales and profit),
  30% valuation (P/E against the industry median and against 3-year profit growth). Financial companies are not scored.

For research only, not investment advice.
