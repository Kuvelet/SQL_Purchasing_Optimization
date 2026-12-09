# Vendor Cost Comparison: Implementation Reference

This reference preserves all five SQL blocks from the original README, in their original order, alongside selected input and output examples. See the [project README](../README.md) for the business context and current scope.

The excerpts use the original database, table, and file-path names. They document the company's analysis workflow rather than a standalone deployment package. The history-table definition uses `QuoteDate`, while the summary procedure refers to `Date`; those names need to be aligned before execution.

## Data Cleaning & Preparation

### Dated quote imports

Vendor quote preparation extracts the part number, quoted price, and date into CSV snapshots. This original Vendor A example defines and imports a separate table for each dated quote.

```sql
USE Master;

CREATE TABLE Vendor_A_Quote_03152024 (
    PartNumber NVARCHAR(50),
    VendorA_FOB DECIMAL(10,2),
    Date DATE
);
BULK INSERT Vendor_A_Quote_03152024
FROM 'C:\CSV_Imports\Vendor_A_Quote_03152024.csv'
WITH (FORMAT = 'CSV', FIRSTROW = 2, FIELDTERMINATOR = ',', ROWTERMINATOR = '\n');

CREATE TABLE Vendor_A_Quote_07262024 (
    PartNumber NVARCHAR(50),
    VendorA_FOB DECIMAL(10,2),
    Date DATE
);
BULK INSERT Vendor_A_Quote_07262024
FROM 'C:\CSV_Imports\Vendor_A_Quote_07262024.csv'
WITH (FORMAT = 'CSV', FIRSTROW = 2, FIELDTERMINATOR = ',', ROWTERMINATOR = '\n');

CREATE TABLE Vendor_A_Quote_11182024 (
    PartNumber NVARCHAR(50),
    VendorA_FOB DECIMAL(10,2),
    Date DATE
);
BULK INSERT Vendor_A_Quote_11182024
FROM 'C:\CSV_Imports\Vendor_A_Quote_11182024.csv'
WITH (FORMAT = 'CSV', FIRSTROW = 2, FIELDTERMINATOR = ',', ROWTERMINATOR = '\n');

CREATE TABLE Vendor_A_Quote_08292024 (
    PartNumber NVARCHAR(50),
    VendorA_FOB DECIMAL(10,2),
    Date DATE
);
BULK INSERT Vendor_A_Quote_08292024
FROM 'C:\CSV_Imports\Vendor_A_Quote_08292024.csv'
WITH (FORMAT = 'CSV', FIRSTROW = 2, FIELDTERMINATOR = ',', ROWTERMINATOR = '\n');

CREATE TABLE Vendor_A_Quote_01052025 (
    PartNumber NVARCHAR(50),
    VendorA_FOB DECIMAL(10,2),
    Date DATE
);
BULK INSERT Vendor_A_Quote_01052025
FROM 'C:\CSV_Imports\Vendor_A_Quote_01052025.csv'
WITH (FORMAT = 'CSV', FIRSTROW = 2, FIELDTERMINATOR = ',', ROWTERMINATOR = '\n');

CREATE TABLE Vendor_A_Quote_02212025 (
    PartNumber NVARCHAR(50),
    VendorA_FOB DECIMAL(10,2),
    Date DATE
);
BULK INSERT Vendor_A_Quote_02212025
FROM 'C:\CSV_Imports\Vendor_A_Quote_02212025.csv'
WITH (FORMAT = 'CSV', FIRSTROW = 2, FIELDTERMINATOR = ',', ROWTERMINATOR = '\n');

CREATE TABLE Vendor_A_Quote_03052025 (
    PartNumber NVARCHAR(50),
    VendorA_FOB DECIMAL(10,2),
    Date DATE
);
BULK INSERT Vendor_A_Quote_03052025
FROM 'C:\CSV_Imports\Vendor_A_Quote_03052025.csv'
WITH (FORMAT = 'CSV', FIRSTROW = 2, FIELDTERMINATOR = ',', ROWTERMINATOR = '\n');
```

### Quote-history consolidation

The consolidation query combines the dated tables with `UNION ALL` and stores the originating table name with each quote.

```sql
USE Master;

CREATE TABLE Vendor_A_Quotes_Master (
    PartNumber NVARCHAR(50),
    VendorA_FOB DECIMAL(10,2),
    QuoteDate DATE,
    SourceTable NVARCHAR(50)
);

INSERT INTO Vendor_A_Quotes_Master (PartNumber, VendorA_FOB, QuoteDate, SourceTable)
SELECT PartNumber, VendorA_FOB, Date, 'Vendor_A_Quote_03152024' FROM Vendor_A_Quote_03152024
UNION ALL
SELECT PartNumber, VendorA_FOB, Date, 'Vendor_A_Quote_07262024' FROM Vendor_A_Quote_07262024
UNION ALL
SELECT PartNumber, VendorA_FOB, Date, 'Vendor_A_Quote_11182024' FROM Vendor_A_Quote_11182024
UNION ALL
SELECT PartNumber, VendorA_FOB, Date, 'Vendor_A_Quote_08292024' FROM Vendor_A_Quote_08292024
UNION ALL
SELECT PartNumber, VendorA_FOB, Date, 'Vendor_A_Quote_01052025' FROM Vendor_A_Quote_01052025
UNION ALL
SELECT PartNumber, VendorA_FOB, Date, 'Vendor_A_Quote_02212025' FROM Vendor_A_Quote_02212025
UNION ALL
SELECT PartNumber, VendorA_FOB, Date, 'Vendor_A_Quote_03052025' FROM Vendor_A_Quote_03052025;
```

The following original example shows the part, price, and date fields from the consolidated history. It omits the source-table column from the display.

| PartNumber | VendorA_FOB |  Date  |
|------------|------------|------------|
| P1001      | 120.19     | 2024-03-15 |
| P1001      | 119.58     | 2024-07-26 |
| P1001      | 121.34     | 2025-01-05 |
| P1002      | 210.45     | 2024-03-15 |
| P1002      | 209.78     | 2024-11-18 |
| P1002      | 212.36     | 2024-08-29 |
| P1002      | 210.89     | 2025-01-05 |
| P1003      | 175.32     | 2024-03-15 |
| P1003      | 176.89     | 2024-07-26 |
| P1003      | 177.12     | 2024-08-29 |

## Analysis

### Latest-price selection and historical columns

The stored procedure ranks each part's quotes by date and builds dynamic columns from the available quote dates. It recreates the summary table with the latest recorded price and its date beside the historical prices.

The procedure ranks by date alone. Same-day duplicate quotes therefore need a defined source-data rule if their prices differ.

```sql
USE [Master]
GO

SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO

-- Creating a new stored procedure named Vendor_A_FOB_Update
CREATE PROCEDURE [dbo].[Vendor_A_FOB_Update]
AS
BEGIN
    -- Prevents extra result sets from interfering with SELECT statements
    SET NOCOUNT ON;

    -- Declaring variables to store dynamic SQL query
    DECLARE @columns NVARCHAR(MAX), @sql NVARCHAR(MAX);

    -- Dynamically generating column names for pivoting, based on unique dates in Vendor_A_Quotes_Master
    SELECT @columns = STRING_AGG(QUOTENAME(CONVERT(VARCHAR(10), Date, 120) + '_FOB'), ',')
    FROM (SELECT DISTINCT Date FROM Vendor_A_Quotes_Master) AS Dates;

    -- Constructing the dynamic SQL query
    SET @sql = '
    -- Check if the table Vendor_A_FOB already exists, and drop it if it does
    IF OBJECT_ID(''dbo.Vendor_A_FOB'', ''U'') IS NOT NULL
        DROP TABLE dbo.Vendor_A_FOB;

    -- Using a Common Table Expression (CTE) to assign row numbers for ranking
    WITH RankedData AS (
        SELECT 
            PartNumber,  -- The unique identifier for parts
            VendorA_FOB, -- The FOB (Freight On Board) cost from Vendor A
            Date,        -- Date of the FOB entry
            ROW_NUMBER() OVER (PARTITION BY PartNumber ORDER BY Date DESC) AS rn
            -- Assigns a row number for each PartNumber, ordering by Date in descending order
            -- The most recent date will have rn = 1
        FROM 
            Vendor_A_Quotes_Master
    )
    -- Creating the final result table Vendor_A_FOB
    SELECT 
        r.PartNumber,           -- The part number
        r.VendorA_FOB AS FOB_VendorA_Active, -- The latest FOB price from Vendor A
        r.Date AS Most_Recent_Date,          -- The most recent date for the FOB price
        ' + @columns + '                     -- Dynamically generated columns for pivoted FOB values
    INTO dbo.Vendor_A_FOB  -- Saving results into a new table
    FROM 
        RankedData r
    LEFT JOIN 
        (SELECT 
             PartNumber, 
             VendorA_FOB, 
             CONVERT(VARCHAR(10), Date, 120) + ''_FOB'' AS Date_FOB
             -- Creating a new column Date_FOB in format YYYY-MM-DD_FOB
         FROM Vendor_A_Quotes_Master) AS SourceTable
    PIVOT
        (MAX(VendorA_FOB) FOR Date_FOB IN (' + @columns + ')) AS PivotTable
        -- Pivoting FOB values based on dates, so each date becomes a separate column
    ON r.PartNumber = PivotTable.PartNumber
    WHERE 
        r.rn = 1  -- Ensures that we only take the most recent FOB price per PartNumber
    ORDER BY 
        r.PartNumber;  -- Sorting the results by PartNumber
    ';

    -- Executing the dynamically constructed SQL query
    EXEC sp_executesql @sql;
END;
GO
```

The original invocation is preserved below:

```sql
EXECUTE Vendor_A_FOB_Update;
```

This original illustrative output corresponds to the quote-history example above. `NaN` is the example table's display notation for a missing quote at that date.

| PartNumber | FOB_VendorA_Active | Most_Recent_Date | 2024-03-15_FOB | 2024-07-26_FOB | 2024-08-29_FOB | 2024-11-18_FOB | 2025-01-05_FOB |
|------------|---------------|------------------|----------------|----------------|----------------|----------------|----------------|
| P1001      | 121.34        | 2025-01-05       | 120.19         | 119.58         | NaN            | NaN            | 121.34         |
| P1002      | 210.89        | 2025-01-05       | 210.45         | NaN            | 212.36         | 209.78         | 210.89         |
| P1003      | 177.12        | 2024-08-29       | 175.32         | 176.89         | 177.12         | NaN            | NaN            |

### Vendor factors and comparison

The comparison query uses one stored factor per vendor. It multiplies each available latest price by that vendor's factor, identifies the minimum calculated cost, and selects its vendor through a `CASE` expression. Equal minimum costs resolve in the vendor order written in that expression.

The original factor example is:

| **Vendor** | **LDP Factor** |
|------------|----------------|
| Vendor A |   2.32         |
| Vendor B |   1.83         |
| Vendor C |   1.84         |

Full outer joins retain part numbers appearing in only some vendor summaries. Left joins attach the factors. The query returns the base prices, factors, calculated costs, and minimum-cost fields together for review.

```sql
SELECT
    COALESCE(a.PartNumber, b.PartNumber, c.PartNumber) AS PartNumber,

    -- Original FOB Prices
    a.FOB_VendorA_Active,
    b.FOB_VendorB_Active,
    c.FOB_VendorC_Active,

    -- LDP Factors
    fa.LDP_Factor AS LDP_Factor_VendorA,
    fb.LDP_Factor AS LDP_Factor_VendorB,
    fc.LDP_Factor AS LDP_Factor_VendorC,

    -- LDP Costs
    a.FOB_VendorA_Active * fa.LDP_Factor AS LDP_VendorA,
    b.FOB_VendorB_Active * fb.LDP_Factor AS LDP_VendorB,
    c.FOB_VendorC_Active * fc.LDP_Factor AS LDP_VendorC,

    -- Minimum LDP Cost
    LEAST(
        a.FOB_VendorA_Active * fa.LDP_Factor,
        b.FOB_VendorB_Active * fb.LDP_Factor,
        c.FOB_VendorC_Active * fc.LDP_Factor
    ) AS Min_LDP_Cost,

    -- Vendor with Minimum LDP Cost
    CASE 
        WHEN (a.FOB_VendorA_Active * fa.LDP_Factor) = LEAST(
            a.FOB_VendorA_Active * fa.LDP_Factor,
            b.FOB_VendorB_Active * fb.LDP_Factor,
            c.FOB_VendorC_Active * fc.LDP_Factor
        ) THEN 'Vendor A'
        WHEN (b.FOB_VendorB_Active * fb.LDP_Factor) = LEAST(
            a.FOB_VendorA_Active * fa.LDP_Factor,
            b.FOB_VendorB_Active * fb.LDP_Factor,
            c.FOB_VendorC_Active * fc.LDP_Factor
        ) THEN 'Vendor B'
        WHEN (c.FOB_VendorC_Active * fc.LDP_Factor) = LEAST(
            a.FOB_VendorA_Active * fa.LDP_Factor,
            b.FOB_VendorB_Active * fb.LDP_Factor,
            c.FOB_VendorC_Active * fc.LDP_Factor
        ) THEN 'Vendor C'
        ELSE NULL
    END AS Min_LDP_Vendor

FROM 
    master.dbo.Vendor_A_FOB AS a
FULL OUTER JOIN 
    master.dbo.Vendor_B_FOB AS b ON a.PartNumber = b.PartNumber
FULL OUTER JOIN 
    master.dbo.Vendor_C_FOB AS c ON COALESCE(a.PartNumber, b.PartNumber) = c.PartNumber

-- Joining with LDP Factors
LEFT JOIN master.dbo.LDP_factors AS fa ON fa.Vendor = 'Vendor A'
LEFT JOIN master.dbo.LDP_factors AS fb ON fb.Vendor = 'Vendor B'
LEFT JOIN master.dbo.LDP_factors AS fc ON fc.Vendor = 'Vendor C';
```

The examples explain the intended input and output shapes. No new database execution, automated test result, or purchasing outcome is represented here.
