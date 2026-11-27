# Churn risk dashboard

**Turns a model's churn scores into one page a sales manager can act on: who is at risk, how much revenue is exposed, and who owns the account.**

[![License: MIT](https://img.shields.io/badge/license-MIT-teal.svg)](LICENSE) · [Live app](https://customer-churn-risk-dashboard.vercel.app/) · [On kevinyy.com](https://www.kevinyy.com/#p-churn-dashboard)

<p align="center"><img src="docs/dashboard.png" alt="Dashboard: $16,200 MRR at risk, 3 at-risk clients, average churn risk 50.5%, risk by client and an at-risk table" width="760"></p>

## What it shows
- **The problem:** model output (a probability per customer) means little to a sales team on its own.
- **The approach:** a single Next.js page with three headline numbers, a ranked risk chart and a sortable table with each account's manager.
- **The result:** with the sample data, $16,200 of monthly revenue sits with 3 at-risk clients, and the average churn risk is 50.5%.

## Run it
```bash
npm install
npm run dev     # http://localhost:3000
```

## How it works
- `src/data.json` holds the scored clients (company, churn risk, MRR, account manager).
- `src/app/page.tsx` computes the headline numbers; `ChurnRiskChart` (Recharts) and `ClientTable` (MUI) render the rest.

## Data
Synthetic sample in `src/data.json`. Companies and people are fictional.

## Limits and next steps
- **Static data.** The scores are a JSON file, not read from a model or warehouse. Wiring it to the batch scoring job in [automated_batch_prediction_pipeline](https://github.com/Kevin-yyuan/automated_batch_prediction_pipeline) is the natural next step.
- **Six clients** is enough to show the layout, not to test it at scale.

MIT licensed. By [Kevin Y](https://www.kevinyy.com/).
