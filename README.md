# Machii Bazzar

An Indian stock market screener covering NSE and BSE equities.

- **Live Website:** https://machiibazzar.vercel.app/
- **GitHub Repository:** https://github.com/satyearth/project-machiibazzar

## Features

- Stock ranking
- Search
- Sector filters
- Market capitalization
- Watchlist
- Stock comparison
- Historical prices
- Automated EOD data refresh

## Tech Stack

HTML, CSS, Vanilla JavaScript, Node.js, Supabase Storage, GitHub Actions and Vercel.

## Data Sources

NSE and BSE official exchange data, along with applicable supplementary financial data sources.

## Local Development & Verification

```bash
npm start
npm run test:unit
npm run verify:dataset
npm run lint
npm test
```

## Documentation

- [Architecture & Data Pipeline](docs/ARCHITECTURE.md)
- [External Storage Setup (Supabase)](docs/EXTERNAL_STORAGE_SETUP.md)

## Disclaimer

Built for educational purposes. Data is end-of-day, not real-time, and does not constitute investment advice.
