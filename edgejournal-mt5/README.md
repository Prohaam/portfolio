# EdgeJournal Habit Analyzer (MetaTrader 5)

**Get it:** [MQL5 Market](https://www.mql5.com/en/market/product/210827) · 39 USD · version 1.11

Most trading journals ask you to type notes after every trade. EdgeJournal starts from the history you already have and shows which habits are costing you money.

## What it does

- Reads your closed MT5 positions and flags four habits:
  - **Revenge trade:** opened within a set number of minutes after a loss
  - **Overtrading day:** more trades than your daily limit
  - **No stop-loss:** no stop at entry and at exit
  - **Oversized lot:** well above your own average on that symbol
- Shows trades, win rate and net result per habit, plus **your net result without the flagged trades**
- **Cooling-off alert:** after a losing trade, a banner counts down a short break and turns red if you open a new trade inside it
- Optional emotion and setup tags (Calm, FOMO, Revenge, Fear...) when a position opens
- Tabs for overview stats, habits, tags and time of day; CSV export

It is read-only: it never opens, modifies or closes trades. Data stays on your computer.

## How it was tested

- **Strategy Tester:** a test EA planted 106 trades with known habits. The panel found every planted no-stop-loss and oversized trade, and its net result matched the balance change exactly.
- **Live demo account:** 7 manual trades. Net result, win rate, profit factor, drawdown, losing streak, revenge and overtrading flags all matched the account and the exported CSV. One bug found (oversized lots on rarely traded symbols) and fixed in 1.11.

## Built with

MQL5. Compiled with 0 errors and 0 warnings.

> An analysis tool, not a signal. Past results do not predict future results.
