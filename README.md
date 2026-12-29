# MyEdgeWatch

A live web platform that monitors MetaTrader 5 trading accounts: **[myedgewatch.com](https://myedgewatch.com)**

This repository presents the product and its design. The source code is in a private repository because it runs a commercial service. All pictures use demo data.

## Pictures

| Home | Calendar |
|:-:|:-:|
| ![Home page](images/home-light.webp) | ![Calendar page](images/cal-light.webp) |
| **Open Trades & Their Risk** | **Portfolio Builder** |
| ![Open trades and the risk at their stop losses](images/open-trades-light.webp) | ![Portfolio Builder page](images/builder-light.webp) |
| **Lot Size & Risk Calculator** | **Public Portfolio Page** |
| ![Lot size and risk calculator](images/lot-size-light.webp) | ![Public page of a portfolio](images/public-light.webp) |

**On the phone**

<p>
<img src="images/home-ph-light.webp" width="30%" alt="Home page on a phone">
<img src="images/cal-ph-light.webp" width="30%" alt="Calendar on a phone">
<img src="images/public-ph-light.webp" width="30%" alt="Public portfolio page on a phone">
</p>

Videos: [MyEdgeWatch on YouTube](https://www.youtube.com/@MyEdgeWatch)

## What It Does

- Shows all accounts and portfolios in one place, with a trading calendar and reports.
- Keeps deposits, withdrawals and broker bonuses out of the profit. The growth curve and drawdown use time-weighted returns.
- Rebuilds each trade from its deals and measures it in R (profit divided by the money at risk).
- Compares live trading with the backtest of the same strategy, also trade by trade.
- Shows how much all open trades would lose together if every stop loss were hit.
- Joins accounts, strategies and backtests into one trial portfolio, with their correlations (Portfolio Builder).
- Works out the lot size from the balance, the risk % and the stop loss.
- Shares a portfolio on a public page with filters. The owner chooses what visitors see.
- Sends alerts by Telegram and e-mail, for example when an account goes offline or passes a drawdown limit.
- Works in 41 languages, including Arabic (right to left).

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
| Only trades count as profit | A deposit, withdrawal or bonus must never look like profit or loss. |
| Trades are matched by position ID | Matching by symbol mixes up trades that are open at the same time. |
| Each user's data is separate | People see only their own accounts, and automated tests check this. |
| Two-factor sign-in for everyone | Account data is private. |
| A release check on every version | Tests and a real browser look at every page, to keep fixed bugs from coming back. |

## Technologies

| Part | Built with |
|:--|:--|
| **Server** | Python, FastAPI, SQLAlchemy, PostgreSQL |
| **Collector** | MQL5 |
| **Web app** | HTML, CSS, JavaScript |
| **Operations** | Docker, Caddy (HTTPS), Linux, nightly backups |
| **Quality** | 480+ automated tests and a browser check of every page, run with GitHub Actions before each release |

## Who Builds It

Ahmed Ibrahim, founder and developer. I decide what the platform does, set the rules behind its numbers, test it with my own accounts and run the live service. The code is written with an AI coding tool (Claude Code) under my direction.

---

<sub>MyEdgeWatch is a monitoring and reporting tool, not financial advice. Trading carries a high risk of losing money. MyEdgeWatch is independent and is not affiliated with MetaQuotes. © 2026 MyEdgeWatch. All rights reserved.</sub>
