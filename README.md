# Housing Market Analysis

### Dashboard Link

[Open in Power BI](https://app.powerbi.com/groups/me/reports/247882e4-8d01-43d5-9c46-15d0bf5025c3/7fc4bfef774b45bdc506?redirectedFromSignup=1&experience=power-bi) · Power BI may require sign-in. [View screenshots below](#report-snapshot).

## Problem Statement

How do asking prices compare with final purchase prices, and does sales growth look the same across sale types?

This **Power BI** report compares **asking prices and final purchase prices** across regions, house types and sales categories.

**Power BI | Google BigQuery | SQL | DAX | Power Query**

### Steps followed

- **Step 1.** Loaded housing records and copied the source table for testing. In the test table, three-room properties were assigned an area of 100 m².

- **Step 2.** Checked column quality and distributions in Power Query before building the report.

- **Step 3.** Used DAX measures and house-type filters to compare sales growth, offer prices and purchase prices.

**How to check the result**

Select a house type and region. Compare offer and purchase prices for that selection before checking sales growth by category.

**Calculation**

```text
Price gap = Purchase price − Asking price
```

## Report Snapshot

- [**Housing market overview**](Dashboard-Screenshots/Page-1.jpg)
- [**Sales performance**](Dashboard-Screenshots/Page-2.jpg)
- [**House type analysis**](Dashboard-Screenshots/Page-3.jpg)

![Housing market overview](Dashboard-Screenshots/Page-1.jpg)

![Sales performance](Dashboard-Screenshots/Page-2.jpg)

![House type analysis](Dashboard-Screenshots/Page-3.jpg)

## Insights

### [1] Growth by sale type

Sales rose in some categories and fell in others. A single growth rate for the whole market hides those opposing trends.

### [2] Floor area in the test data

Every three-room home in the test table has an assigned area of **100 m²**. For these homes, price per square metre tracks purchase price directly. Use original floor areas to study actual differences in size.

## Project Files

- [`Power BI report (.pbix)`](./Project%202%20%28Housing%20Overview-google%20big%20query%29%20End%20to%20End%20PowerBI.pbix) — Open the model and visuals in Power BI Desktop.
- [`Dashboard-Screenshots/`](Dashboard-Screenshots/) — 3 report pages available without signing in.

### Author

**Abhishek Singh Janawa**

🔗 [**GitHub Repository**](https://github.com/Abhisingh-code/Project-2-Housing-Overview-PowerBI-GoogleBIGQuery) · [LinkedIn](https://www.linkedin.com/in/abhishek-singh-janawa-6b717415a/)
