# Cryptocurrency Market Analysis

An interactive cryptocurrency market analysis project built in **Microsoft Power BI** using a market snapshot of the top 100 cryptocurrency assets. The report explores prices, market capitalization, trading volume, supply metrics, fully diluted valuation, and risk labels.

## Project Structure

```mermaid
flowchart TD
    A["crypto_market_analysis/"] --> B["README.md"]
    A --> C["Dataset/"]
    A --> D["Analysis/"]
    A --> E["Result/"]

    C --> C1["crypto_market_data.csv"]
    C --> C2["crypto_market_data_source.json"]
    C --> C3["data_description.csv"]

    D --> D1["CRYPTO2.pbix"]

    E --> E1["dashboard_pages.md"]
```

The repository is organized into the three requested working folders:

- **Dataset** — the tabular dataset, the preserved JSON source snapshot, and the field-level data dictionary.
- **Analysis** — the Power BI report file.
- **Result** — a concise inventory of the report pages and the analysis they contain.

## Dataset Overview

| Item | Details |
|---|---|
| Records | 100 cryptocurrency assets |
| Raw fields | 28 |
| Unique asset IDs | 100 |
| Rank coverage | 1 to 100 in the supplied snapshot |
| Data snapshot date | 27 November 2026 |
| Update timestamps | 2026-11-27T09:43:22.000Z, 2026-11-27T09:46:48.000Z |
| Source branding | CoinGecko |
| Data format | CSV and JSON |

The JSON source file contains one array of cryptocurrency market objects. `crypto_market_data.csv` is the flattened tabular version used for convenient inspection and analysis. The nested `roi` object is preserved as compact JSON text in the CSV cell.

**Currency note:** The supplied export does not include the original API request parameters or an explicit `vs_currency` setting. Price, market-cap, and volume fields appear to be USD-denominated, but confirm the quote currency against the original extraction request before using these values in any financial comparison.

### Main Field Groups

- **Asset identity:** `id`, `symbol`, `name`, `image`
- **Market price and movement:** `current_price`, `high_24h`, `low_24h`, `price_change_24h`, `price_change_percentage_24h`, `price_change_percentage_24h_in_currency`, `price_change_percentage_7d_in_currency`
- **Market size and liquidity:** `market_cap`, `market_cap_rank`, `fully_diluted_valuation`, `total_volume`, `market_cap_change_24h`, `market_cap_change_percentage_24h`
- **Token supply:** `circulating_supply`, `total_supply`, `max_supply`
- **Historical extremes:** `ath`, `ath_change_percentage`, `ath_date`, `atl`, `atl_change_percentage`, `atl_date`
- **Snapshot metadata:** `roi`, `last_updated`

See [`Dataset/data_description.csv`](Dataset/data_description.csv) for definitions, data types, units/formats, null notes, and whether a field belongs to the raw dataset or the Power BI model.

## Power BI Report

Open [`Analysis/CRYPTO2.pbix`](Analysis/CRYPTO2.pbix) in Microsoft Power BI Desktop.

The supplied PBIX contains nine report pages:

| Report page | Analysis included |
|---|---|
| Dashboard | Coin count, earliest record update timestamp, market overview table, and risk labels |
| Price Table | Current price, 24-hour price movement, daily high/low, and percentage movement |
| Crypto Table | Market-cap rank, market capitalization, trading volume, fully diluted valuation, and current price |
| Top 5 by Market Cap | Top-five cryptocurrencies ranked by market capitalization |
| Max Supply vs Total Supply | Comparison of maximum and total token supply |
| Supply Total | Total and maximum supply comparison |
| Fully Diluted Valuation | Fully diluted valuation by cryptocurrency |
| Sum of Current Price | Current-price table, quantity input slicer, and a total-amount card |
| Risk Table | Risk labels and minimum/average/maximum cards based on the model's `RANGE` field |

The report uses standard Power BI table, clustered-column chart, card, and slicer visuals.

### Power BI-Only Fields

Some fields referenced by the PBIX are not present in the supplied raw 28-column dataset:

- `RISK` — risk label shown in report tables.
- `RANGE` — numeric field aggregated by the risk-page KPI cards.
- `TOTAL _AMOUNT` — measure used on the Sum of Current Price page.
- `QUANTITY_INPUT[Value]` — slicer parameter field.

These are documented in `data_description.csv` as Power BI model fields. Their exact DAX/business-rule definitions are not asserted here because the provided report metadata does not establish those formulas.

## Data Quality Notes

- `max_supply` is blank for 48 records. A blank may indicate that no maximum supply is defined or that the value is unavailable.
- `roi` is blank for 90 records. Where present, it remains a JSON object in the CSV.
- One record has missing 24-hour change values (`price_change_24h`, `price_change_percentage_24h`, `market_cap_change_24h`, `market_cap_change_percentage_24h`, and `price_change_percentage_24h_in_currency`).
- The individual `last_updated` timestamps are not identical; use the row-level timestamp when assessing freshness.

Blank CSV cells represent null/missing values from the supplied snapshot. They have not been replaced with zero.

## How to Use

1. Clone or download this repository.
2. Open `Analysis/CRYPTO2.pbix` in Microsoft Power BI Desktop to explore the interactive report.
3. Review `Dataset/crypto_market_data.csv` for the raw tabular snapshot.
4. Refer to `Dataset/data_description.csv` when interpreting field meanings, data types, units, and nulls.
5. See `Result/dashboard_pages.md` for a quick guide to the report pages.

## Data Source and Limitations

The report is branded CoinGecko and the raw data uses CoinGecko-style market fields and asset image URLs. The original API endpoint, request parameters, and extraction code were not included in the supplied files, so this repository documents the provided snapshot rather than claiming a reproducible live API pull.

This is a point-in-time snapshot, **not live market data**. Cryptocurrency prices are volatile; this project is for data-analysis and portfolio demonstration purposes only and is not investment advice.

## Tools

- Microsoft Power BI Desktop
- CSV / JSON data
- CoinGecko-branded market data snapshot
