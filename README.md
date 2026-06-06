# 🛡️ Vaultlog — Premium Risk-Based Trading Journal

[![License: MIT](https://img.shields.io/badge/License-MIT-purple.svg)](https://opensource.org/licenses/MIT)
[![Stack: Vanilla HTML/JS](https://img.shields.io/badge/Stack-HTML--CSS--JS-orange.svg)](#-tech-stack)
[![Style: Premium Themes](https://img.shields.io/badge/Themes-9--Builtin-blueviolet.svg)](#-aesthetic-themes)

**Vaultlog** is a highly polished, fully self-contained, risk-focused trading journal application engineered inside a single HTML file. By prioritizing **R-multiples** over monetary sizes or pips, Vaultlog empowers professional traders to isolate their edge, analyze risk profile exposure, and manage portfolio metrics without complex backend servers or database integrations.

> [!IMPORTANT]
> **Zero Setup & Complete Privacy:** Open `trading-journal.html` in any modern web browser to start. No registration, no databases, and no external tracking. All data is securely persistenced client-side in the browser's `localStorage` and can be exported as a full JSON backup at any time.

---

## 🚀 Key Features

* **Risk & R-Multiple Centric Logging:** Log trades using **Risk Amount** and **RR Value**. Vaultlog strips away distracting pip counts, contract sizes, and raw cash amounts to focus purely on execution quality and statistical edge.
* **Granular Trade Categorization:** Track **Win**, **Loss**, **Breakeven**, **Missed**, and **Withdrawal** events. 
  * *Missed* trades are logged for psychological review but excluded from core performance calculations.
  * *Withdrawals* adjust account equity without distorting win-rate or average RR statistics.
* **Interactive Analytical Dashboard:**
  * Real-time metrics: Running Balance, Net Profit, Win Rate, Total R, Average Risk-to-Reward, Longest Streaks, and Max Drawdown.
  * Live **Equity Curve** and monthly P&L visualization using Chart.js.
  * Dynamic win/loss distribution charts and R-distribution bar charts.
* **P&L Calendar & Weekly Heatmap:** Fully interactive calendar showing daily green/red P&L summaries, accompanied by weekly summaries to identify day-of-week performance patterns.
* **Multi-Account Manager:** Create and maintain unlimited independent accounts, each with its own starting balance, currency, and trade list. Compare accounts side-by-side or analyze overlaid equity curves on a master chart.
* **Visual Screenshots Integration:** Attach chart setup screenshots instantly via copy-paste (`Ctrl+V`), dragging, or file selector.
* **Flexible Data Export & Backup:** Smart export dialog allows exporting to **JSON** or **CSV** formats, filtering by account, and toggling specific trade types (e.g. excluding withdrawals or screenshots to save space).

---

## 🎨 Aesthetic Themes

Vaultlog comes out-of-the-box with **9 meticulously crafted themes** to suit every workspace environment and lighting setup:

| Theme Name | Style Description | Color Accents |
| :--- | :--- | :--- |
| **Void** (Default) | Deep space dark mode | Purple & Neon |
| **Tokyo Neon** | Cyberpunk cyberpunk dark | Hot Pink & Cyan Glow |
| **Obsidian** | Terminal-style matrix dark | Cyber Green |
| **Crimson** | High-contrast dark red | Blood Red |
| **Amber** | Warm dark gold | Amber / Gold |
| **Caramel** | Premium light mode | Warm Bronze & Cream |
| **Sakura** | Soft, elegant light mode | Blossom Pink |
| **Arctic** | Clean, professional light mode | Deep Blue & Ice |
| **Slate** | Minimalist corporate grey | Cool Slate |

---

## 🛠️ Tech Stack

Vaultlog is designed under a minimalist, ultra-high-performance philosophy:
* **Core:** Vanilla HTML5, CSS3 Variables, and modern ES6 JavaScript.
* **Charts:** Chart.js (async CDN execution) for fluid, responsive charts.
* **Fonts:** Google Fonts (*Space Mono* & *Syne*) for standard premium styling.
* **Storage:** Client-side HTML5 `localStorage`.
* **Zero Dependencies:** No frameworks, no build steps, no Node modules, and no configuration required.

---

## 📦 How to Use

1. **Clone or Download** the repository:
   ```bash
   git clone https://github.com/avindumihisara0229-code/vaultlog.git
   ```
2. Open [trading-journal.html](file:///c:/Users/Mihisara29/Documents/Vaultlog/trading-journal.html) in your browser (Double-click the file or drag it into Chrome, Brave, Firefox, or Safari).
3. Create your first account, set your starting balance, and start logging your trades immediately!

> [!TIP]
> Use the **Full Backup** button under the Settings tab periodically to export your data. It saves a single `.json` file containing your entire history across all accounts, protecting against local browser cache clearance.

---

## ⚖️ License

Distributed under the MIT License. See `LICENSE` for more information.
