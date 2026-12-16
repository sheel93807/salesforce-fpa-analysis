# Salesforce FP&A | Financial Performance & Scenario Forecasting

**Tech stack:** Python (Pandas, NumPy) · Power BI · DAX

Finance teams need to understand whether revenue growth translates into profitability and cash generation. This project analyzes FY2024–FY2026 SEC 10-K financial statements and models three illustrative scenarios through FY2029. **Operating income increased 66.3% against 19.1% revenue growth, while FY2026 working capital fell to negative $8.90B.**

**Audience:** FP&A analysts, finance leadership and business intelligence teams.

## Dashboard

![Executive Overview](screenshots/01_Executive_Overview.png)

[Revenue & profitability](screenshots/02_Revenue_Profitability.png) · [Balance sheet](screenshots/03_Balance_Sheet_Liquidity.png) · [Cash flow](screenshots/04_Cash_Flow_Capital_Allocation.png) · [Forecast](screenshots/05_Forecast_Scenario_Analysis.png)

## Findings and business implications

| Evidence | Why it matters |
|---|---|
| FY2024–FY2026 revenue increased 19.1%, while operating income grew 66.3%. | Profitability improved faster than sales; investigate which expense ratios drove operating leverage. |
| Free cash flow increased from $9.50B to $14.40B, but working capital fell to negative $8.90B in FY2026. | Strong cash generation does not eliminate liquidity considerations; assess deferred revenue, debt and payment obligations together. |
| Shareholder distributions represented 98.48% of FY2026 free cash flow. | Capital allocation deserves review alongside liquidity needs and investment priorities. |
| FY2029 revenue ranges from $48.07B to $59.92B across three scenarios. | Different growth and margin assumptions materially change planning outcomes. |

**Recommended action:** Monitor operating leverage and liquidity together, and use scenario sensitivities to test capital allocation plans rather than relying on a single revenue forecast.

## Technical approach and validation

- **ChatGPT-assisted Python/Pandas:** Extracted SEC 10-K workbook values, standardized 231 financial facts and retained source-file, sheet and row provenance.
- **Quality checks:** Verified expected source labels, unique company/statement/metric/year keys and nonmissing values. The notebook passed 18 historical reconciliations, 29 cross-filing comparisons and 36 forecast arithmetic checks (83 total).
- **Example:** Recalculated assets as liabilities plus equity and gross profit as revenue less cost of revenue. These accounting identities test the results independently of AI-generated extraction code.
- **Power BI/DAX:** Built five analytical pages, fiscal-year relationships, KPI measures and a three-scenario forecast model. Four CSV queries share a configurable folder parameter.

## Project files

[Technical methodology and setup](METHODOLOGY.md) · [Data dictionary](DATA_DICTIONARY.md) · [Python notebook](notebooks/01_Salesforce_Data_Inspection.ipynb) · [Power BI report](powerbi/Salesforce_FPA.pbix) · [SEC source notes](data/raw/SOURCES.md) · [Python requirements](requirements.txt)

**Next analysis:** Examine subsequent filings to update scenario assumptions and investigate the composition of operating expense changes and short-term obligations.

## Limitations

Forecasts are illustrative, not company guidance. The analysis excludes FY2023 and subsequent quarterly releases. The 83 checks are project-specific, not an audit or prescribed industry standard. Reproduction and refresh succeeded on the author's computer; a separate computer has not been tested.

Independent portfolio project; not affiliated with Salesforce.
