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

### Layout

| Tab | What's there |
| --- | --- |
| **Positions** | Account chips (pick one or more), a search box (type a ticker to see it in every account), **Combine** (one row per ticker), **Display** (highlight levels and which columns to show), 4 key numbers, and the positions table. Click ▸ on a row to see its lots; tick a row or a lot to add it to the sell plan. |
| **Sell plan** | The lots you picked (change the share count for partial sales), a summary panel with estimated tax and after-tax proceeds, **Tax settings**, wash sale checks, and **Get to zero net gain**: *One ticker* (which lots of a ticker to sell for $0 net gain) or *Offset my gains* (losing lots elsewhere that cancel the plan's gains). |
| **Targets** | Type a target price per ticker to see the value at target, the change from today, and the gain over cost. |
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
- This is an estimate, not tax advice.

### Saving your work

- Everything (positions, lots, targets, sell plan, settings) saves on its own inside the browser on that computer.
- **Save backup** downloads `portfolio-backup-YYYY-MM-DD.json` to your Downloads folder. **Load backup** brings it back, or moves your setup to another computer or browser.
- Browser data can be wiped if someone clears the browser history, so save a backup now and then.

### Privacy

- The page blocks all internet requests (Content-Security-Policy), so it can't send your data anywhere.
- The website copy (GitHub Pages) can't open files at all. Real data only goes into a copy saved on your computer, which can't change unless you replace the file yourself.
- `.gitignore` keeps CSV files and backup files out of this GitHub repository.

### If a file doesn't load

If the dashboard can't tell what a column means (for example, a lot export with different column names), it opens a "Help me read this file" window. Pick the row with the column names and match each column. Schwab doesn't publish the exact column names of its web exports, so this window covers any differences.

### Files

| File | Purpose |
| --- | --- |
| `dashboard.html` | The whole app (HTML, CSS and JavaScript in one file). |
| `index.html` | Opens the demo. Used as the landing page for a shared link. |
| `README.md` | This guide. |
| `.gitignore` | Keeps personal data files out of the repository. |
