# AAtrain Sports · bet365 edition

A copy of [AAtrain Sports](https://23aatrain.github.io/prop-card/) where bet365 is the only sportsbook:
https://23aatrain.github.io/aatrain-bet365/

- `book-only.js` (first script on every page, set up by `book.json`): data loads live from prop-card; bet sheets keep bet365 rows only;
  every sportsbook price (game lines and player props, from Action Network) is bet365's; Novig, Kalshi and Polymarket are removed;
  the NFL pre-game board is re-priced at bet365's live lines.
- `tools/build_book.py` copies prop-card's pages and applies the per-page changes. `.github/workflows/sync.yml` runs it every 3 hours.
- Not copied: prop-card's workflows (alerts, model runs), the golf DFS tracker and the Novig Maker lab.
