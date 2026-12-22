# BAMKB

## Investment Dashboard

A single file, `dashboard.html`, that turns Charles Schwab position exports into a dashboard. Nothing to install, no internet needed, and your data never leaves your computer. Works on Windows, Mac and phones, in light or dark mode.

### Try the demo

**Live demo:** https://webyor.github.io/BAMKB/

Or open `dashboard.html?demo` (or `index.html`, which goes straight there). The demo uses real tickers (AAPL, NVDA, QQQ, VOO, MRNA and more) with **made-up** quantities, prices, costs and dates. Nothing in the demo is saved, and it never touches your real data.

The website copy only runs the demo. Upload and Load backup are turned off there, so your CSV files never go into a page that lives on a website. To use your own data, download `dashboard.html` (there is a **Download dashboard.html** button in the demo) and open it from your computer.

### Setup (one time)

1. Download `dashboard.html` (click **Download dashboard.html** in the live demo, or on GitHub open the file and click the download button).
2. Save it in a folder you can find, for example `Documents/Investments`.
3. Double-click it. It opens in your web browser (Chrome, Edge, Safari or Firefox).

Keep the same file in the same place and your data will be there next time you open it.

### Getting your files from Schwab

- **Positions (required):** open Positions for an account, then click **Export**. Do this for each account. If you choose "All accounts" before exporting, that one file holds every account, and the dashboard splits it up.
- **Lots (optional, for short/long term taxes):** the **Unrealized Gain/Loss** page lists each purchase (lot) with its open date. Export it. Without a lot file, each position is treated as one lot with no date, and you can type dates or lots in by hand.

Click **Upload** or drop the files anywhere on the page. Regular and PCRA accounts both work.

Still have older position files? Upload those too, all at once if you like. The newest file of each account is the one you see, and the older ones fill in the **Over time** chart on the Portfolio tab.

### Layout

| Tab | What's there |
| --- | --- |
| **Positions** | Account chips (pick one or more), a search box (type a ticker to see it in every account), **Combine** (one row per ticker), **Display** (highlight levels and which columns to show), 4 key numbers, and the positions table. Click ▸ on a row to see its lots; tick a row or a lot to add it to the sell plan. |
| **Portfolio** | What share of your total each ticker (**By ticker**) or sector (**By sector**) makes up, across the accounts you pick. Click a line to see which accounts hold a ticker, or which tickers are in a sector and to change a ticker's sector. **Over time** charts your total value, with the same numbers as a table. |
| **Sell plan** | The lots you picked (change the share count for partial sales), a summary panel with estimated tax and after-tax proceeds, **Tax settings**, wash sale checks, and **Get to zero net gain**: *One ticker* (which lots of a ticker to sell for $0 net gain) or *Offset my gains* (losing lots elsewhere that cancel the plan's gains). |
| **Targets** | Type a target price per ticker to see the value at target, the change from today, and the gain over cost. **Near target** at the top lists tickers within 5% of their target (you can change the 5) and tickers that already passed it. |
| **Accounts** | Each account with its value, a switch for taxed vs. retirement (no tax), remove, upload, and backup. |

The **⋯** menu (top right) has Save backup, Load backup, Help and Clear all data. The moon/sun button switches light and dark mode. On a phone, the tabs move to the bottom of the screen and tables become cards.

Same ticker in several accounts: its rows always sit next to each other, joined by a blue bar on the left, with a divider after each ticker. Sorting ranks each ticker by its total (for amounts like market value) and sorts the accounts inside it the same way.

Highlights: rows with a gain at or above your % are light green; rows with a loss at or below your % are light red.

### How the numbers are worked out

- **Prices** are the ones in your CSV files. Upload newer files to update them. (Live prices are planned for later.)
- **Short vs. long term:** long term when the planned sale date is more than one year after the open date. The sale date is today unless you set one.
- **Netting (IRS order):** short-term gains and losses net together, long-term net together, then a loss on one side offsets a gain on the other. A net loss reduces ordinary income up to the limit you set ($3,000, or $1,500 if married filing separately). The rest carries forward.
- **Tax from these sales** = tax on (your other gains this year + the sell plan) minus tax on your other gains alone, using your short-term and long-term rates. Lots with no date count as short term, with a warning.
- **Retirement accounts** (PCRA, IRA, 401k and similar, guessed from the account name) don't pay capital gains tax when you sell, so they're left out of the tax estimate and the zero-gain tools. Change it per account on the Accounts tab.
- **One ticker, zero net gain:** sells every losing lot, then adds gaining lots (smallest gain per share first) until gains cancel losses. The last lot can be partial. Whole shares unless you turn on fractional shares.
- **Offset my gains:** picks the biggest losing lots in taxable accounts (short-term losses first when you have a short-term gain) until the plan's net gain reaches $0.
- **Wash sale checks:** shares of the same ticker bought within 30 days before the sale (any account), dividend reinvestment turned on, and lots Schwab marks as wash sales.
- **Share of total:** market value divided by the total of the accounts you picked, positions plus cash, so the lines add up to 100%. The search box on Positions doesn't change it. Positions with no market value in the file are left out, and the page says how many.
- **Sectors** come from the first of these that has an answer:
  1. The sector you picked for that ticker. It's remembered.
  2. A Sector column in your file, if there is one.
  3. Schwab's asset type: funds and ETFs, bonds, and cash each have their own group.
  4. A built-in list of about 1,100 US companies (see [Sector list](#sector-list)).
  5. If its name says ETF or Fund, it goes with the funds. Otherwise it shows under **Not set**, with a box to pick its sector.
- Options count under the sector of their stock.
- **Value over time:** each positions file adds one point per account, its positions plus cash on the date in the file (the upload date if the file has none). An account with no file for a date counts with its last known value. The line breaks where an account was added, because that jump isn't a gain. Money you add or take out is included, so this is not your investment return.
- **Older files** never replace newer positions. They only add their point to value over time.
- **Near target:** "2.8% to go" means the price has to rise 2.8% from the price in your file. "Passed by 1.4%" means the price is 1.4% above your target.
- The tax numbers are an estimate, not tax advice.

### Saving your work

- Everything (positions, lots, targets, sector picks, value over time, sell plan, settings) saves on its own inside the browser on that computer.
- **Save backup** downloads `portfolio-backup-YYYY-MM-DD.json` to your Downloads folder. **Load backup** brings it back, or moves your setup to another computer or browser.
- Browser data can be wiped if someone clears the browser history, so save a backup now and then.

### Privacy

- The page blocks all internet requests (Content-Security-Policy), so it can't send your data anywhere.
- The website copy (GitHub Pages) can't open files at all. Real data only goes into a copy saved on your computer, which can't change unless you replace the file yourself.
- `.gitignore` keeps CSV files and backup files out of this GitHub repository.

### If a file doesn't load

If the dashboard can't tell what a column means (for example, a lot export with different column names), it opens a "Help me read this file" window. Pick the row with the column names and match each column. Schwab doesn't publish the exact column names of its web exports, so this window covers any differences.

### Sector list

The built-in list covers S&P 500 companies as of December 21, 2026, and S&P 600 (smaller) companies as of March 2026. Most mid-size and very small companies aren't on it, so pick those once by hand. Companies sometimes change sector; your own pick always wins.

It was put together from two public sources, keeping only the ticker and the sector:

- [@benjaminjzhang/sp500-financials](https://www.npmjs.com/package/@benjaminjzhang/sp500-financials), version 1.20261221.6, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- [pytickersymbols](https://pypi.org/project/pytickersymbols/), version 1.17.10, MIT License, Copyright (c) 2023 portfolio+.

### Files

| File | Purpose |
| --- | --- |
| `dashboard.html` | The whole app (HTML, CSS and JavaScript in one file). |
| `index.html` | Opens the demo. Used as the landing page for a shared link. |
| `README.md` | This guide. |
| `.gitignore` | Keeps personal data files out of the repository. |
