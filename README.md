# DCF valuation tool

**[Open the live tool](https://julianp-123.github.io/DCF-Valuation-Tool/)**

An interactive discounted cash flow model for any company. Enter the financials, move the sliders, and see at once how each assumption changes the value per share and the decision.

## How it works

1. **History.** Enter up to five years of financials. The tool calculates growth, margins and reinvestment ratios.
2. **Assumptions.** Those ratios set a baseline forecast, which you adjust with sliders for bear, base and bull cases.
3. **Forecast.** Actual and forecast years sit side by side, and any year's growth, margin or tax rate can be typed over.
4. **Valuation.** WACC (set directly or built with CAPM) and a terminal value turn the cash flows into a value per share, with a sensitivity table and a buy, hold or pass call.
5. **Score.** Weighs the three cases by probability and scores a whole-company offer from 0 to 100, including the most the company is worth paying.

**Export to Excel** downloads the model as a workbook with working formulas, so every number can be traced.

## Method

- Free cash flow = EBIT × (1 − tax) + D&A − capex − increase in working capital
- Terminal value by perpetual growth or exit EV / EBITDA multiple
- Optional mid-year discounting and part-year valuation dates
- EBIT should be after stock-based compensation

The sample company is fictional. Case probabilities, score weights and cutoffs are judgment calls, and all but the cutoffs can be edited. Nothing here is investment advice.

## Run it

Open `index.html` in a browser. There is nothing to install, and the figures you enter stay in your browser.

Excel files are built with [ExcelJS](https://github.com/exceljs/exceljs) (MIT license, in `vendor/`).
