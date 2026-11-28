# Receipt Photos to Excel Expense Report

**Type:** Claude skill

Chatbots read receipts fine, then add them up wrong or quietly guess the blurry ones. Here Claude reads each receipt and a script builds the Excel file, so every total is a live formula.

## What you get

- One row per receipt: date, vendor, total, printed VAT, category, payment, source file
- Totals per category and per month
- A "Check these" sheet: unreadable amounts, possible duplicates, other currencies
- Never guesses a blurry digit, never converts currencies without your rate

## Example (real test output, shortened)

> 4 receipts: EUR 69.89 and USD 14.99 total (kept separate, not converted).
>
> **Check these**
> - receipt3.jpg: the total line is blurred. The items add up to 15.70, but a tip may change that. Enter the real amount.
> - receipt4.jpg: paid in USD. Send me the rate or the amount your card was charged.
>
> **Skipped:** menu.jpg is a menu, not a receipt.

## How it was tested

A script test with tricky rows (comma decimals, a missing total, a duplicate, a USD row; formulas recalculated in LibreOffice) and a live run on 5 test images, including a blurred total and a menu.

Not tax advice: it sorts receipts; your accountant decides what is deductible.
