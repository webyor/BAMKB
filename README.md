# BAMKB

## Investment Dashboard

A single file, `dashboard.html`, that turns Charles Schwab position exports into a dashboard. Nothing to install, no internet needed, and your data never leaves your computer.

### Setup (one time)

1. Download `dashboard.html` (on GitHub: open the file, then click the download button).
2. Save it in a folder you can find, for example `Documents/Investments`.
3. Double-click it. It opens in your web browser (Chrome, Edge, Safari or Firefox all work on Windows and Mac).

That's it. Keep the same file in the same place and your data will be there next time you open it.

### Getting your files from Schwab

- **Positions (required):** open Positions for an account, then click **Export** (top right of the positions table). Do this for each account. If you choose "All accounts" before exporting, that one file holds every account, and the dashboard splits it up.
- **Lots (optional, for short/long term taxes):** the **Unrealized Gain/Loss** page lists each purchase (lot) with its open date. Export it. Without a lot file, each position is treated as one lot with no date, and you can type dates or lots in by hand.

Drop all the files into the upload box at once. Both regular accounts and PCRA accounts work (PCRA files have fewer columns).

### What it does

| Feature | Where |
| --- | --- |
| Combine many CSV files (one per account, or one all-accounts file) | Upload box |
| Pick one or more accounts, one ticker, or both | Filter bar |
| One row per ticker across accounts | "Combine same ticker across accounts" |
| Light green rows for gains at or above your %, light red for losses at or below your % | Settings |
| Expand a position to see its lots (open date, short/long term, cost, gain) | ▸ next to each row |
| Pick positions or single lots to sell (full or partial) | Sell boxes, Sell plan tab |
| Tax estimate with short-term and long-term rates and IRS netting | Sell plan tab |
| Tool 1: which lots of a ticker to sell so the net gain is $0 | Sell plan tab |
| Tool 2: which losing lots elsewhere would cancel the gains in your sell plan | Sell plan tab |
| Wash sale warnings (recent buys within 30 days, dividend reinvestment on, lot flagged by Schwab) | Sell plan tab |
| Target price per ticker and what your shares would be worth | Target prices tab |

### How the numbers are worked out

- **Prices** are the ones in your CSV files. Upload newer files to update them. (Live prices are planned for later.)
- **Short vs. long term:** long term when the planned sale date is more than one year after the open date. The sale date is today unless you set one.
- **Netting (IRS order):** short-term gains and losses net together, long-term net together, then a loss on one side offsets a gain on the other. A net loss reduces ordinary income up to the limit you set ($3,000, or $1,500 if married filing separately). The rest carries forward.
- **Tax from these sales** = tax on (your other gains this year + the sell plan) minus tax on your other gains alone, using your short-term and long-term rates. Lots with no date are counted as short term, and you'll see a warning when that happens.
- **Retirement accounts** (PCRA, IRA, 401k and similar, guessed from the account name) don't pay capital gains tax when you sell, so they're left out of the tax estimate and the zero-gain tools. You can change this for each account.
- **Zero net gain, one ticker:** sells every losing lot, then adds gaining lots (smallest gain per share first) until the gains cancel the losses. The last lot can be partial. Whole shares unless you allow fractional ones.
- **Offset my plan:** picks the biggest losing lots in taxable accounts (short-term losses first when you have a short-term gain) until the plan's net gain reaches $0.
- This is an estimate, not tax advice.

### Saving your work

- Everything (positions, lots, targets, sell plan, settings) saves on its own inside the browser on that computer.
- **Save backup** downloads a file named `portfolio-backup-YYYY-MM-DD.json` to your Downloads folder. Use **Load backup** to bring it back, or to move your setup to another computer or browser.
- Browser data can be wiped if someone clears the browser history, so save a backup now and then.

### Privacy

- The page blocks all internet requests (Content-Security-Policy), so it can't send your data anywhere.
- `.gitignore` keeps CSV files and backup files out of this GitHub repository. Don't put your Schwab files in the repo folder unless you need to; if you do, they still won't be committed.

### If a file doesn't load

If the dashboard can't tell what a column means (for example, a lot export with different column names), it opens a "Help me read this file" window. Pick the row with the column names and match each column. Schwab doesn't publish the exact column names of its web exports, so this window covers any differences.
