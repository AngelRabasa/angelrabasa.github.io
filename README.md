# 4 Numbers

A company scorecard built from annual accounts: net margin, return on equity, free cash flow margin, and price against an estimate of value.

Live site: https://angelrabasa.github.io/4-numeros.html

## Method

- Value per share is a 10-year discounted cash flow from the 3-year average free cash flow: 5% growth, 9% discount rate, 2% terminal growth.
- "Growth the price needs" runs the same model in reverse: it solves for the growth rate that makes value equal the price.
- Colour zones and verdict rules are listed on the [Learn page](https://angelrabasa.github.io/4n-learn.html#rules).

## How it works

Static HTML, no framework and no build step. `auto/update.py` writes `data.js` from Alpha Vantage, run by GitHub Actions: prices on weekdays after the US close, and a check for new annual accounts on Saturdays.

The six pages share one script, pasted into each file. A change to it has to be made in all six.

Educational content; not financial advice.
