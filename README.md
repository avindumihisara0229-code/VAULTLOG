# VAULTLOG — Risk-Based Trading Journal

A fully self-contained trading journal built in a single HTML file.
No server, no database, no account required. Open it in any browser and start logging.

---

## Features

### Core Tracking
- Log trades by **Risk Amount** and **RR value** — no prices, no pips, no lot sizes
- Trade types: **Win · Loss · Breakeven · Missed · Withdrawal**
- Missed trades are tracked for review but excluded from all performance stats
- Withdrawals adjust your running balance without counting as losses

### Multi-Account
- Create unlimited accounts, each with its own **starting balance**
- Switch accounts from the sidebar in one click
- All Accounts page shows a combined portfolio overview

### Dashboard
- Live tiles: Balance, Total Profit, Win Rate, Total R, Avg RR, Streaks, Drawdown
- **Equity curve** starting from your real account balance
- Win/Loss/Breakeven/Missed pie chart
- R-per-trade bar chart
- Monthly performance chart

### Calendar
- Full monthly P&L calendar — green/red per day
- Weekly P&L sidebar panel
- Month summary: best day, worst day, trade count, win rate

### All Accounts Analytics
- Overlaid equity curves for every account on one chart
- Side-by-side comparison bars: Profit, Win Rate, Total R, Balance Growth %
- Summary table with **% Made** per account

### Export
- Smart export modal: pick format, pick accounts, toggle Missed / Breakeven / Withdrawals / Screenshots
- Exports as **JSON** or **CSV**
- Full backup and restore

### Screenshots
- Attach chart screenshots by **clicking**, **dragging**, or **pasting** (Ctrl+V)

### Themes — 9 built-in
| Theme | Style |
|---|---|
| Void | Deep dark · purple |
| Tokyo Neon | Dark navy · hot pink glow |
| Obsidian | Dark terminal · green |
| Crimson | Dark · blood red |
| Amber | Dark warm · gold |
| Caramel | Warm light · bronze |
| Sakura | Soft light · pink |
| Arctic | Clean light · blue |
| Slate | Professional · grey |

---

## Usage

1. Download `trading-journal.html`
2. Open it in any modern browser
3. Create an account, set your starting balance, and start logging

All data is saved in **localStorage** — it stays in your browser between sessions.
To back up, use the Export panel.

---

## Tech

- Vanilla HTML, CSS, JavaScript — zero dependencies bundled
- Chart.js (loaded from CDN)
- Google Fonts (Space Mono + Syne, loaded from CDN)
- No frameworks, no build step, no npm

---

## Philosophy

Professional traders track **R-multiples**, not pips.
VAULTLOG is built around that idea — every metric flows from Risk and RR,
giving you a clear picture of your edge independent of account size.
