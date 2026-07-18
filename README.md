# claude-skill-congress-stock-trades-api

A [Claude and agent skill](https://agentskills.io/specification) that queries US Congressional stock trades and financial disclosures as structured JSON, powered by the [Congress Financial Disclosures and Stock Trades API](https://apify.com/johnvc/us-congress-financial-disclosures-and-stock-trading-data?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Give it a member name, a stock ticker, or a date range and it returns one row per disclosed transaction from House and Senate Periodic Transaction Reports: member, chamber, ticker, asset, transaction type, amount bracket, dates, and filing IDs, already parsed out of the source PDFs. Export to JSON or CSV, or feed the rows straight into a research pipeline.

## Install

```bash
npx skills add johnisanerd/claude-skill-congress-stock-trades-api
```

The skill lives in the `apify-congress-stock-trades-api/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Congress Financial Disclosures and Stock Trades API](https://apify.com/johnvc/us-congress-financial-disclosures-and-stock-trading-data?fpr=9n7kx3&fp_sid=skillrepo) (pay per transaction, MCP-ready)
- Companion skill: [claude-skill-congress-trading-tracker](https://github.com/johnisanerd/claude-skill-congress-trading-tracker)
