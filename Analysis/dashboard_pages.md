# Dashboard Results Guide

This folder documents the output contained in `../Analysis/CRYPTO2.pbix`. The interactive visuals remain in the Power BI file.

| Page | Main visual(s) | Purpose |
|---|---|---|
| Dashboard | Cards and table | High-level asset count, update timestamp, market fields, and risk labels |
| Price Table | Table | Compare current prices and 24-hour movement |
| Crypto Table | Table | Compare market cap, trading volume, FDV, rank, and current price |
| Top 5 by Market Cap | Clustered column chart | Identify the five highest market-cap assets |
| Max Supply vs Total Supply | Clustered column chart | Compare maximum supply with total supply |
| Supply Total | Clustered column chart | Review total and maximum token supply |
| Fully Diluted Valuation | Clustered column chart | Compare FDV across assets |
| Sum of Current Price | Card, table, slicer | Explore the current-price table and quantity input |
| Risk Table | Table and KPI cards | View risk labels and the model's RANGE aggregations |

## Notes

- `RISK`, `RANGE`, `TOTAL _AMOUNT`, and `QUANTITY_INPUT[Value]` are referenced by the PBIX but are not columns in the raw CSV.
- The exact calculation logic for these model-only fields should be checked in the Power BI model before interpreting them as formal financial or risk measures.
- Exported screenshots or PDF snapshots of the report can be added to this folder when available.
