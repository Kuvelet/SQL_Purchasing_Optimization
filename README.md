# Vendor Cost Comparison

A SQL-based purchasing analysis workflow that brings dated vendor quotes into a common structure, identifies the latest recorded price for each part, and compares suppliers using estimated landed costs.

I developed this around an automotive parts purchasing workflow in which supplier quotes arrive in different files and formats. The aim is to give purchasing staff a consistent view of current quoted prices and their history before choosing which supplier to investigate or negotiate with.

## The business problem

A quoted part price is only one part of a purchasing decision. Buyers also need to know when that price was quoted, how it compares with earlier quotes, and what additional costs apply to bringing the part into stock.

When those details are spread across successive vendor spreadsheets, comparing suppliers requires repeatedly finding the relevant part, checking the quote date, and applying cost assumptions.

This project brings those steps together in SQL. The output supports a purchasing decision; the lowest calculated cost is one input alongside commercial considerations such as availability, quality, and delivery requirements.

## What I built

The workflow combines quote history, latest-price selection, and a supplier comparison query.

| Output | What it provides |
| --- | --- |
| Vendor quote history | Part number, quoted price, date, and the source quote table |
| Vendor price summary | Latest recorded price and date, alongside historical prices in date-based columns |
| Cost comparison | Available vendor prices, vendor cost factors, estimated landed costs, and the lowest calculated cost with its vendor |

The original project calls the quoted base price **FOB**, or Free On Board, and uses an **LDP**, or Landed Duty Paid, factor to estimate the additional costs associated with a supplier. In this implementation, that factor is a stored multiplier rather than a detailed freight or customs calculation.

For a part quoted by several suppliers, the comparison multiplies each supplier's latest recorded price by its factor. It displays the resulting costs side by side and identifies the lowest available result. A lower quoted price can therefore produce a higher estimated landed cost when its supplier factor is higher.

## How it works

1. **Prepare quote files.** Relevant part numbers, prices, and dates are extracted from vendor spreadsheets into a consistent CSV layout.
2. **Load dated quotes.** SQL import statements load quote snapshots into separate tables.
3. **Build a vendor history.** A consolidation query combines those snapshots and records the originating table for traceability.
4. **Select the latest recorded price.** A stored procedure ranks rows by quote date within each part number. A dynamic pivot places the historical quote dates into separate columns beside the latest price.
5. **Compare suppliers.** The comparison query combines the vendor summaries, joins each vendor's cost factor, and calculates estimated landed costs and a minimum-cost vendor.

```mermaid
flowchart LR
    A[Vendor quote files] --> B[Prepared CSV snapshots]
    B --> C[SQL quote history]
    C --> D[Latest prices and historical columns]
    E[Vendor cost factors] --> F[Supplier comparison query]
    D --> F
    F --> G[Cost comparison for purchasing review]
```

## Technologies and design

| Technology or technique | Role |
| --- | --- |
| Microsoft Excel | Prepare the relevant fields from differently formatted vendor quotes |
| CSV and SQL bulk import | Move consistent quote snapshots into SQL Server |
| Microsoft SQL Server and T-SQL | Consolidate history, select active prices, and calculate comparison results |
| Window functions and dynamic pivoting | Rank quotes by date and generate history columns from the available dates |
| Microsoft Access | Documented internal tool for distributing insights and exploratory analysis |

Keeping the quote date and source-table name makes the history traceable to a particular imported snapshot. Full outer joins retain parts that are available from only some suppliers. Left joins attach the vendor factors while keeping the quoted prices visible.

The cost factors are stored separately from quote history. This makes the pricing assumption explicit and allows the comparison query to use the factor values present when it runs.

## My contribution

I developed the data-preparation and SQL analysis workflow: consolidating vendor quote histories, selecting the latest recorded prices, reshaping history for comparison, and calculating estimated supplier costs. I also used Microsoft Access to distribute insights and explore the data.

Vendor quotations remain external inputs. The cost factors are business assumptions supplied to the comparison, rather than values calculated from live logistics services.

## Why it matters

The output gives purchasing staff a consistent basis for comparing the same part across suppliers. Historical columns provide context for reviewing a quote, while the landed-cost estimate makes supplier-specific cost assumptions visible.

The repository demonstrates the analysis logic. It does not contain measured savings, verified purchasing outcomes, or performance benchmarks.

## Current scope

The published SQL includes quote import and consolidation examples, a Vendor A price-summary procedure, and a comparison query for Vendors A, B, and C. The procedure illustrates the per-vendor summarization pattern.

“Latest” means the most recent date loaded into the database. New quote files must be prepared and imported, and the summaries refreshed, before they appear in the comparison. The published implementation does not include a scheduled ingestion service.

The comparison is based on quoted prices and stored multipliers. It does not optimize order quantities, predict future prices, or evaluate supplier delivery performance. Equal minimum costs resolve according to the vendor order in the query's `CASE` expression.

## Technical review

The [preserved implementation reference](docs/implementation-reference.md) contains the original SQL and detailed examples:

- [Data preparation](docs/implementation-reference.md#data-cleaning--preparation): quote tables, CSV import, and history consolidation.
- [Analysis](docs/implementation-reference.md#analysis): latest-price selection, dynamic history columns, and the landed-cost comparison.

The original vendor names, part numbers, and prices were anonymized. The repository documents the company-specific SQL workflow; it does not include the original quote files, database deployment, or Access application.

One schema detail matters when reviewing the excerpts: the history-table example names its date column `QuoteDate`, while the summary procedure refers to `Date`. These examples need consistent schema naming before execution. The repository includes no automated test suite, so the published excerpts establish the approach rather than a tested standalone installation.
