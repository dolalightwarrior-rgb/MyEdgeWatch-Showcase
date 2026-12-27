# MyEdgeWatch

A live web platform that monitors MetaTrader 5 trading accounts: **[myedgewatch.com](https://myedgewatch.com)**

This repository presents the product and its design. The source code is in a private repository because it runs a commercial service. All pictures use demo data.

## Pictures

| Home | Strategies |
|:-:|:-:|
| ![Home page](images/home-light.webp) | ![Strategies page](images/strats-light.webp) |
| **Calendar** | **Portfolios** |
| ![Calendar page](images/cal-light.webp) | ![Portfolio page](images/pf-light.webp) |

**On the phone**

<p>
<img src="images/home-ph-light.webp" width="30%" alt="Home page on a phone">
<img src="images/acc-ph-light.webp" width="30%" alt="Accounts page on a phone">
<img src="images/strats-ph-light.webp" width="30%" alt="Strategies page on a phone">
</p>

## What It Does

- Shows all accounts and portfolios in one place, with a trading calendar and reports.
- Calculates time-weighted returns, so deposits and withdrawals do not change the percentage.
- Rebuilds each trade from its deals and measures it in R (profit divided by the money at risk).
- Compares live trading with the backtest of the same strategy.
- Sends alerts by Telegram and e-mail, for example when an account goes offline or passes a drawdown limit.
- Works in Arabic (right to left), English and other languages.

## How It Works

```mermaid
flowchart LR
  A[MetaTrader 5 + read-only collector, MQL5] -->|HTTPS| B[API, FastAPI]
  B --> C[(PostgreSQL)]
  C --> D[Worker: checks and alerts]
  D --> E[Telegram, e-mail]
  B --> F[Web app, phone and computer]
```

## Design Decisions

| Decision | Reason |
|:--|:--|
| The collector has no trading code | It can only read. It never opens, changes or closes a trade, and needs no trading password. |
| Time-weighted returns | A deposit or withdrawal must never look like profit or loss. |
| Trades are matched by position ID | Matching by symbol mixes up trades that are open at the same time. |
| Each user's data is separate | People see only their own accounts, and automated tests check this. |
| Two-factor sign-in for everyone | Account data is private. |

## Technologies

| Part | Built with |
|:--|:--|
| **Server** | Python, FastAPI, SQLAlchemy, PostgreSQL |
| **Collector** | MQL5 |
| **Web app** | HTML, CSS, JavaScript |
| **Operations** | Docker, Caddy (HTTPS), Linux, nightly backups |
| **Quality** | 340+ automated tests, run on every change with GitHub Actions |

## Who Builds It

Ahmed Ibrahim, founder and developer. I decide what the platform does, set the rules behind its numbers, test it with my own accounts and run the live service. The code is written with an AI coding tool (Claude Code) under my direction.

---

<sub>MyEdgeWatch is a monitoring and reporting tool, not financial advice. Trading carries a high risk of losing money. MyEdgeWatch is independent and is not affiliated with MetaQuotes. © 2026 MyEdgeWatch. All rights reserved.</sub>
