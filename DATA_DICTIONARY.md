# Data dictionary

All monetary amounts are USD millions unless otherwise indicated. Rates are decimal fractions (0.09 = 9%); annual operating-margin expansion of 0.01 means one percentage point. Historical years are Salesforce fiscal years ending January 31. Forecast years are illustrative, not company guidance.

| File | Grain | Rows | Columns | Key |
|---|---|---:|---:|---|
| `salesforce_financial_facts.csv` | Statement metric per fiscal year | 231 | 18 | statement, metric, fiscal_year |
| `salesforce_financial_kpis.csv` | Historical fiscal year | 3 | 59 | fiscal_year |
| `salesforce_financial_forecast.csv` | Scenario and forecast fiscal year | 9 | 14 | scenario, fiscal_year |
| `salesforce_scenario_assumptions.csv` | Scenario | 3 | 5 | scenario |

## Financial facts

- `company`, `ticker`, `cik`: company identifiers; read CIK as text to retain leading zeros.
- `statement`, `metric`: financial statement category and normalized metric identifier.
- `fiscal_year`, `period_end`, `period_type`: fiscal-period identifiers.
- `reported_value`, `unit`: reported financial amount and unit.
- `source_form`, `source_filing_year`, `source_filing_date`, `source_accession`: SEC filing provenance; accession is an identifier, not a numeric measure.
- `source_file`, `source_sheet`, `source_excel_row`, `source_label`: original workbook location and label.

## Historical KPIs

- Revenue and profitability: `revenue`, `subscription_revenue`, `professional_services_revenue`, `gross_profit`, `operating_income`, `net_income`.
- Expense measures: `research_and_development`, `sales_and_marketing`, `general_and_administrative`, `total_operating_expenses`, `stock_based_compensation`.
- Cash flow: `operating_cash_flow`, `capital_expenditures`, `free_cash_flow`.
- Balance sheet: `total_assets`, `total_liabilities`, `total_equity`, `total_debt`, `cash_and_marketables`, `net_debt`, `working_capital`.
- Capital allocation: `business_combinations`, `stock_repurchase`, `dividends`, `debt_issuance_proceeds`, `debt_repayments`, `shareholder_distributions`, `net_debt_issuance`.
- Ratios and margins: `subscription_revenue_mix`, `gross_margin`, `operating_margin`, `net_margin`, `rd_pct_revenue`, `sm_pct_revenue`, `ga_pct_revenue`, `opex_pct_revenue`, `free_cash_flow_margin`, `operating_cash_flow_margin`, `sbc_pct_revenue`, `current_ratio`, `debt_to_equity`, `liabilities_to_assets`, `distributions_pct_fcf`.
- Fields ending `_yoy` represent year-over-year relative change. Fields ending `_change_pp` represent margin changes in percentage points (1.0 = one percentage point). FY2024 prior-year comparisons are unavailable and intentionally blank.

## Forecast and assumptions

`fiscal_year`, `scenario`, `data_type`, and `baseline_fiscal_year` identify the forecast period and FY2026 actual baseline. `revenue`, `cost_of_revenue`, `gross_profit`, `operating_expenses`, `operating_income`, and `free_cash_flow` are modeled amounts. `revenue_growth`, `gross_margin`, `operating_margin`, and `free_cash_flow_margin` are rates. The scenario table supplies `revenue_growth`, `gross_margin`, `operating_margin_expansion`, and `free_cash_flow_margin` for each Bear, Base, and Bull case.

## Core calculations

- Free cash flow = operating cash flow less capital expenditure (outflow magnitude).
- Working capital = current assets minus current liabilities.
- Current ratio = current assets / current liabilities.
- Operating margin = operating income / revenue.
- Shareholder distributions = share repurchases plus dividends (outflow magnitudes).
- Forecast revenue compounds annually from FY2026; gross profit and free cash flow use scenario margins. Operating margin changes annually by the scenario expansion assumption.

The notebook is the authoritative implementation of the transformations and reconciliations.
