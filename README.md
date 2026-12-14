# Salesforce Financial Planning & Analysis

An independent financial analytics portfolio project built with Python, Power BI and DAX. It examines Salesforce's FY2024–FY2026 annual financial statements and projects FY2027–FY2029 under three illustrative scenarios. All monetary amounts are USD millions unless otherwise stated.

## Business questions

- How has revenue growth translated into operating profitability?
- How have working capital, leverage and cash generation changed?
- How much free cash flow is being used for shareholder distributions?
- How sensitive are future revenue, operating income and cash flow to alternative growth and margin assumptions?

## Key findings

| Metric | FY2024 | FY2025 | FY2026 |
|---|---:|---:|---:|
| Revenue | 34,857 | 37,895 | 41,525 |
| Operating income | 5,011 | 7,205 | 8,331 |
| Operating margin | 14.38% | 19.01% | 20.06% |
| Free cash flow | 9,498 | 12,434 | 14,402 |
| Working capital | 2,443 | 1,747 | -8,896 |

Operating income grew 66.3% over the two-year period versus 19.1% revenue growth, while free cash flow increased 51.6%. FY2026 working capital turned negative and debt increased; unearned revenue and operating cash generation provide important liquidity context. Shareholder distributions represented 98.48% of FY2026 free cash flow.

## Report pages

1. Executive Overview — revenue, profitability and cash generation.
2. Revenue & Profitability — revenue mix, expense efficiency and operating income variance bridge.
3. Financial Position & Liquidity — balance sheet composition, current assets/liabilities, debt and cash.
4. Cash Flow & Capital Allocation — operating cash flow, free cash flow, capital deployment and distribution ratio.
5. Forecast & Scenario Analysis — interactive fiscal-year and scenario selections, assumptions and FY2029 comparisons.

The hidden Data Validation page is retained for technical review.

### Dashboard preview

*The complete project package, including dashboard previews, is prepared for upload.*



Previews are captured from the development review; the Financial Position preview uses FY2024, and the Revenue & Profitability preview predates the final neutral reference-label color adjustment.

## Scenario assumptions

| Assumption | Bear | Base | Bull |
|---|---:|---:|---:|
| Annual revenue growth | 5% | 9% | 13% |
| Gross margin | 76% | 78% | 80% |
| Annual operating margin change | -0.50 pp | +1.00 pp | +1.50 pp |
| FCF margin | 30% | 35% | 38% |
| FY2029 revenue | 48,070 | 53,776 | 59,916 |

The model compounds revenue annually from FY2026 and adjusts operating margin by the stated percentage-point assumption each year. Gross profit and free cash flow are derived from the assumed margins. These are deterministic sensitivity scenarios, not statistical predictions or official company guidance.

## Repository contents

- `data/raw/` — original financial-statement workbooks and source notes.
- `data/processed/` — 231 financial facts, 58 KPI fields across three years, nine scenario-year forecasts and three sets of assumptions.
- `notebooks/` — extraction, transformation, reconciliation and forecasting notebook.
- `powerbi/` — interactive PBIX and report theme.
- `screenshots/` — report-page previews captured during final review.

## Reproduce the analysis

1. Download or clone the repository and open a terminal in its root.
2. Run `python -m pip install -r requirements.txt`.
3. Launch `jupyter notebook` and run `notebooks/01_Salesforce_Data_Inspection.ipynb` from top to bottom. This regenerates the four CSVs in `data/processed/`.
4. Open `powerbi/Salesforce_FPA.pbix` using Power BI Desktop. The existing imported report can be viewed without refreshing. For refresh, use **Home > Transform data > Data source settings > Change Source** to point each of the four CSV sources at the local `data/processed/` directory. Apply changes and refresh; verify all five analytical pages and the nine scenario selections.

## Data quality and limitations

The original notebook implements 18 historical statement reconciliations, 29 cross-filing comparisons and 36 forecast arithmetic checks. During packaging, the 18 reconciliations and 36 forecast checks were rerun against the supplied CSVs, and regenerated KPI, forecast and assumptions tables matched their original exports. The full workbook extraction and cross-filing comparison were not rerun because `xlrd` was unavailable in the packaging environment. The PBIX is unchanged and has not been refreshed outside the author's machine. FY2024 YoY comparisons are unavailable because FY2023 is outside the dataset; the waterfall may display an empty zero total for FY2024. Forecasts use the FY2026 annual baseline and do not incorporate subsequent quarterly releases. The FY2025 accession was added to 29 source metadata rows without changing any financial amounts.

## Sources

- [Salesforce FY2025 Form 10-K](https://www.sec.gov/Archives/edgar/data/1108524/000110852425000006/0001108524-25-000006-index.htm)
- [Salesforce FY2026 Form 10-K](https://www.sec.gov/Archives/edgar/data/1108524/000110852426000060/0001108524-26-000060-index.htm)
- Original financial workbook filenames and provenance are recorded in `data/raw/SOURCES.md` and the facts table.

Independent educational portfolio project; not affiliated with Salesforce. Forecasts are illustrative and not investment advice.