# Large & Mid Cap Mutual Fund Performance Analysis (2021–2025)

## Project Overview

This project presents a comparative performance and risk analysis of three Indian Large & Mid Cap mutual fund schemes over a five-year period from January 2021 to December 2025.

The analysis compares the allotted HDFC Large and Mid Cap Fund with two peer schemes, ICICI Prudential Large & Mid Cap Fund and Kotak Large & Midcap Fund. All three schemes are evaluated against the Nifty LargeMidcap 250 TRI benchmark.

The objective is to understand whether the selected funds outperformed their benchmark and which scheme delivered the most attractive combination of return and risk.

## Schemes Covered

| Mutual Fund Scheme | Role |
|---|---|
| HDFC Large and Mid Cap Fund | Allotted Scheme |
| ICICI Prudential Large & Mid Cap Fund | Peer 1 |
| Kotak Large & Midcap Fund | Peer 2 |

**Benchmark:** Nifty LargeMidcap 250 TRI

## Analysis Period and Data

- Analysis period: January 2021 – December 2025
- Return frequency: Daily
- Historical date observations: 1,229
- Daily return observations: 1,228
- Risk-free rate: 5.32% per annum

### Data Sources

- Mutual fund NAV data: Association of Mutual Funds in India (AMFI)
- Benchmark historical data: NSE/BSE historical index data
- Risk-free rate: Average 3-month (91-day) Indian Treasury Bill yield, sourced from Investing.com

The risk-free rate is held constant at 5.32% throughout the analysis.

## Performance Measurement

The following six measures are used to evaluate the selected schemes:

| Metric | Purpose |
|---|---|
| Annualised Return | Measures compounded annual investment performance |
| Annualised Standard Deviation | Measures the volatility of returns |
| Beta | Measures sensitivity to benchmark movements |
| Sharpe Ratio | Evaluates excess return relative to total risk |
| Treynor Ratio | Evaluates excess return relative to systematic risk |
| Jensen's Alpha | Measures return above the CAPM-based expected return |

### Calculation Methodology

**1. Annualised Return**

Calculated by compounding daily returns and annualising over the elapsed calendar period.

Annualised Return = [Product of (1 + Daily Returns)] ^ (365 / Elapsed Calendar Days) − 1

**2. Annualised Risk**

Annualised Standard Deviation = Daily Standard Deviation × √252

**3. Beta**

Calculated as the slope of the regression of scheme daily returns against benchmark daily returns.

**4. Sharpe Ratio**

(Annualised Return − Risk-Free Rate) / Annualised Standard Deviation

**5. Treynor Ratio**

(Annualised Return − Risk-Free Rate) / Beta

**6. Jensen's Alpha**

Annualised Return − [Risk-Free Rate + Beta × (Benchmark Return − Risk-Free Rate)]

## Key Findings

The analysis produced the following results:

| Measure | HDFC | ICICI Prudential | Kotak | Benchmark |
|---|---:|---:|---:|---:|
| Annualised Return | 22.41% | 23.68% | 19.72% | 18.01% |
| Annualised Risk | 15.04% | 13.43% | 14.12% | 14.82% |
| Beta | 1.00 | 0.87 | 0.93 | 1.00 |
| Sharpe Ratio | 1.14 | 1.37 | 1.02 | 0.86 |
| Treynor Ratio | 17.12% | 21.21% | 15.52% | 12.69% |
| Jensen's Alpha | 4.42% | 7.37% | 2.63% | 0.00% |

### Major Observations

- All three mutual fund schemes generated higher annualised returns than the benchmark during the selected period.
- ICICI Prudential Large & Mid Cap Fund delivered the highest annualised return of 23.68%.
- ICICI Prudential also recorded the lowest annualised risk at 13.43%.
- Its Sharpe ratio of 1.37 was the highest among the three schemes.
- All three schemes recorded positive Jensen's Alpha under the calculation methodology used.
- HDFC ranked second in annualised return and all three risk-adjusted ratios.
- Kotak had lower volatility than HDFC, although its return and risk-adjusted ratios were lower.

### Overall Assessment

ICICI Prudential Large & Mid Cap Fund was the strongest performer among the three selected schemes during the analysis period. It combined the highest annualised return with the lowest volatility and the strongest reported risk-adjusted ratios.

HDFC also delivered returns above the benchmark, while Kotak generated the lowest annualised return among the three schemes.

## Excel Workbook Structure

The Excel workbook contains six worksheets:

| Worksheet | Description |
|---|---|
| Assumptions | Scheme details, benchmark, risk-free rate and analysis period |
| Raw_Data | Historical NAV and benchmark data |
| Returns | Daily return calculations for all schemes and benchmark |
| Performance_Metrics | Calculation of return, risk, beta, Sharpe, Treynor and Jensen's Alpha |
| Comparative_Summary | Side-by-side comparison and ranking of the schemes |
| Charts | Visual comparison of return, risk and risk-adjusted performance |

## Limitations and Assumptions

- The analysis covers a historical five-year period. Past performance does not guarantee future returns.
- The risk-free rate is assumed to remain constant at 5.32% throughout the analysis.
- Annualised return is calculated using geometric compounding and elapsed calendar days, while volatility is annualised using 252 trading days.
- Sharpe and Treynor ratios use annualised geometric returns in their numerators. Conventional implementations generally use average periodic excess returns with consistent annualisation.
- Jensen's Alpha is calculated using the annualised CAPM-based formula documented above, rather than the conventional periodic excess-return regression intercept.
- The results should therefore be interpreted in the context of the stated calculation methodology.
- Historical NAV and benchmark observations are based on the sources identified in the project; they have not been independently audited against every original provider record.
- AUM and expense ratio information in the report is indicative and is not used in the five-year performance calculations.

## Project Files

- `Mutual_Fund_Performance_Analysis.xlsx` – Excel workbook containing historical data, calculations, comparisons and charts.
- `Mutual_Fund_Analysis_Report.docx` – Detailed report covering the analysis, interpretation and recommendation.

## Disclaimer

This project has been prepared for academic and portfolio demonstration purposes only. It is not investment advice or a recommendation to buy or sell any mutual fund scheme.

The analysis reflects historical data and the assumptions documented in the workbook and report.
