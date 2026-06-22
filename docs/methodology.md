# Methodology - DCF Valuation of Sage Group plc

## 1. Data Collection

Financial statement data and market data were collected from Bloomberg Terminal. The main Bloomberg screens used were:

- `SGE LN Equity DES <GO>` for company overview and market data.
- `SGE LN Equity FA <GO>` for income statement, balance sheet and cash flow statement data.
- `SGE LN Equity WACC <GO>` for cost of capital and capital structure inputs.
- Bloomberg estimates data for forecast years.

## 2. Forecasting

The model uses Bloomberg estimate years where available and then extends forecasts using reasonable assumptions for revenue growth, margins and free cash flow generation.

## 3. Free Cash Flow

Free cash flow is estimated from operating performance and cash flow assumptions. The model focuses on cash available to all capital providers before financing effects.

## 4. Discount Rate

The discount rate used in the model is WACC. The Bloomberg WACC screen provided a WACC of 9.6%, based on Sage's market capital structure, cost of equity and after-tax cost of debt.

## 5. Terminal Value

Terminal value is calculated using the Gordon Growth Method:

`Terminal Value = Final Year FCF x (1 + g) / (WACC - g)`

The base case terminal growth rate is 2.5%.

## 6. Enterprise Value to Equity Value

Enterprise value is calculated as the present value of forecast free cash flows plus the present value of terminal value. Equity value is calculated after adjusting for net debt.

## 7. Implied Share Price

Implied share price is calculated as:

`Implied Share Price = Equity Value / Shares Outstanding`

## 8. Sensitivity Analysis

The model includes sensitivity analysis for WACC and terminal growth rate to show how valuation changes under different assumptions.
