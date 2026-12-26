# Stock Portfolio Tracker

A command-line stock portfolio tracker written in Python, built as **CodeAlpha Task 2**.

Enter the stocks you own and their quantities to see the value of each holding and your total investment. Stock prices are fixed in the code and are not live market data.

## Features

- Lists available stocks and their prices
- Accepts stock names in upper or lower case
- Validates stock names and quantities
- Adds up quantities when the same stock is entered more than once
- Shows a formatted summary with total shares and total investment
- Optionally saves the report to `portfolio.txt`

## Available Stocks

| Symbol | Price |
|--------|-------|
| AAPL   | $180  |
| TSLA   | $250  |
| GOOGL  | $140  |
| MSFT   | $330  |
| AMZN   | $125  |

## Requirements

- Python 3.6 or later
- No external libraries

## How to Run

1. Clone or download this repository.
2. Open a terminal in the project folder.
3. Run:

```bash
python stock_tracker.py
```

On some systems, use `python3 stock_tracker.py`.

## Usage

Enter a stock symbol, then the number of shares. Type `done` when finished.

```text
Stock name: aapl
Quantity: 10
✅ Added 10 shares of AAPL

Stock name: tsla
Quantity: 5
✅ Added 5 shares of TSLA

Stock name: done
```

## Sample Output

```text
=============================================
         STOCK PORTFOLIO SUMMARY
=============================================
Stock       Qty    Price        Value
---------------------------------------------
AAPL         10 $    180 $       1800
TSLA          5 $    250 $       1250
---------------------------------------------
Total Shares:             15
Total Investment:         $3050
=============================================
```

## Concepts Used

- Dictionaries
- Functions
- Loops and conditions
- Input validation
- String formatting
- File handling

## Customization

Edit the `STOCK_PRICES` dictionary at the top of the script to add stocks or change prices.
