# European Financial Intelligence Platform

A 12-page Power BI report covering fraud detection, anti-money laundering, payments analytics, credit risk and financial statements across European markets.

![Executive Overview](https://github.com/user-attachments/assets/ef06555b-890a-4438-8999-b0a82ed65318)

📄 [View all 12 pages (PDF)](https://github.com/user-attachments/files/36756217/European.Financial.Intelligence.Platform.pdf)

## Video walkthrough

[Full 12-minute walkthrough on YouTube](https://youtu.be/7-6OPUKM-Ow)

## Report pages

| # | Page | Focus |
|---|------|-------|
| 1 | Executive Overview | Headline KPIs, budget vs actuals waterfall, revenue by country |
| 2 | Fraud & AML Overview | Fraud rate by country, confirmed fraud accounts by event type |
| 3 | Fraud Network & Anomaly Detection | Account-to-account links ranked by anomaly score |
| 4 | Payments Overview | Payment value by instrument, fraud loss by liability bearer |
| 5 | Payments Losses & Liability | Loss bridge and country breakdown |
| 6 | Credit Risk Overview | EAD, PD, ECL, NPE ratio, PD vs LGD scatter |
| 7 | Credit Risk Heatmap & Vintage | Exposure by country and DPD bucket, default rate by months on book |
| 8 | Expected Credit Loss Detail | ECL by country and institution |
| 9 | Financial Statements Overview | Revenue, net profit, margin, quarterly trend |
| 10 | Budget vs Actuals Deep-Dive | Variance bridge by line item |
| 11 | Country & Regional Comparison | Cross-domain KPI matrix and country ranking |
| 12 | Data Governance & Methodology | Source register and data-scenario tagging |

## Data and methodology

This report uses synthetic demonstration data generated in the shape of published
ECB payments statistics, EBA Pillar 3 disclosures and UK Companies House filings.

Every fact row carries a data-scenario tag. Synthetic rows are never presented as
real financial data, and the expected-credit-loss calculation is a simplified
model, not an IFRS 9 implementation.

## Build notes

- Built in Power BI Desktop
- Native Power BI visuals only, no custom or third-party visuals
- DAX measures for all fraud, credit-risk and financial-statement metrics
- Field parameters for switching the ranked KPI on the comparison page
- Custom theme applied across all 12 pages

## Opening the file

Download `European Financial Intelligence Platform.pbix` and open it in
Power BI Desktop. All data is embedded, so no data source setup is needed. 

## License

MIT
