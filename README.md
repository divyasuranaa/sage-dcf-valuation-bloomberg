# Bloomberg-Based DCF Valuation of Sage Group plc

This repository presents a **discounted cash flow (DCF) valuation model** for **The Sage Group plc (SGE LN Equity)**. The project uses financial statement data and market inputs collected from the **Bloomberg Terminal** to estimate intrinsic equity value, implied share price, upside/downside, and an investment recommendation.

![Final Valuation Snapshot](images/final_valuation_snapshot.png)

## Project Objective

The objective of this project is to value Sage Group plc using a DCF approach and compare the model-derived implied share price with the current market price.

## Key Valuation Output

| Metric | Value |
|---|---:|
| WACC | 9.6% |
| Terminal Growth Rate | 2.5% |
| Current Share Price | £8.12 |
| Implied Share Price | £9.37 |
| Upside / Downside | 15.4% |
| Recommendation | Buy |

## Files in This Repository

| Folder | File | Purpose |
|---|---|---|
| `model/` | `Sage_Group_DCF_Valuation_Model.xlsx` | Main Excel DCF valuation model |
| `docs/` | `project_summary.pdf` | One-page project summary for interviews/recruiters |
| `docs/` | `project_summary.md` | Markdown version of the project summary |
| `docs/` | `methodology.md` | Explanation of valuation method and assumptions |
| `data/` | `data_sources.md` | Notes on Bloomberg data sources used |
| `images/` | `final_valuation_snapshot.png` | Final valuation output image |
| `images/` | `dcf_model_preview.png` | Preview of the DCF model |

## Methodology Summary

The valuation model forecasts free cash flows and discounts them using WACC. A terminal value is calculated using the Gordon Growth Method. Enterprise value is then converted into equity value by adjusting for net debt, and the implied share price is calculated using shares outstanding.

Key steps followed:

1. Collected Sage Group financial statements and market data from Bloomberg Terminal.
2. Built historical financial analysis using income statement, balance sheet, cash flow, and profitability data.
3. Forecasted free cash flows using revenue growth and operating assumptions.
4. Applied WACC of 9.6% and terminal growth rate of 2.5%.
5. Calculated enterprise value, equity value, implied share price, and upside/downside.
6. Created sensitivity analysis around WACC and terminal growth assumptions.

## Skills Demonstrated

- Bloomberg Terminal data extraction
- Financial statement analysis
- Discounted cash flow valuation
- Free cash flow forecasting
- WACC and terminal value calculation
- Sensitivity analysis
- Investment recommendation writing
- Excel-based financial modelling

## Project Conclusion

Based on the DCF valuation, Sage Group plc has an implied share price of **£9.37**, compared with a current market price of **£8.12**, indicating an estimated upside of **15.4%**. Based on this result, the model supports a **Buy** recommendation.

## Important Note

This project is for educational and portfolio purposes only. It is not investment advice.
