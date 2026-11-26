# 🏡 Property Sales Analysis

![Power BI](https://shields.io)
![Power Query](https://shields.io)
![DAX](https://shields.io)

## 📌 Project Overview

The **Property Sales Analysis** project focuses on preparing, transforming, and organizing real estate sales data using **Microsoft Power BI**. 

The objective of this project is to build a clean, scalable **Star Schema** data model by sanitizing raw property records, filtering out invalid entries, separating transactional facts from descriptive property dimensions, and creating a dynamic Date table using DAX.

---

## 🎯 Project Objectives

- Clean and transform the raw property sales dataset using Power Query.
- Remove invalid entries containing zero bedrooms or zero bathrooms.
- Structure the dataset into dedicated **Fact** and **Dimension** tables.
- Eliminate duplicate property IDs in the Dimension table while preserving repeat sales in the Fact table.
- Generate a dynamic **Date Dimension** table using DAX.
- Deliver an optimized, analysis-ready data model for business intelligence reporting.

---

## 🛠️ Tools & Technologies

| Tool / Technology | Purpose |
| :--- | :--- |
| **Microsoft Power BI** | Data modeling, schema design, and reporting |
| **Power Query (M)** | ETL, data cleaning, filtering, and query transformations |
| **DAX** | Calculated tables and time-intelligence date columns |
| **Star Schema** | Fact and Dimension relational data modeling |

---

## 📊 Data Model Structure

The data model is organized into a **Star Schema** consisting of one central Fact table and two Dimension tables:

```text
   ┌─────────────────┐          ┌───────────────────┐          ┌─────────────────┐
   │   DimProperty   │ 1      * │ FactPropertySales │ *      1 │     DimDate     │
   ├─────────────────┤─────────▶├───────────────────┤◀─────────├─────────────────┤
   │ id (PK)         │          │ id (FK)           │          │ Date (PK)       │
   │ bedrooms        │          │ SaleDate (FK)     │          │ Year            │
   │ bathrooms       │          │ price             │          │ Month Number    │
   │ sqft_living     │          │ PropertyAge       │          │ Month Name      │
   │ ...             │          │ PricePerSqFt      │          │ Quarter         │
   └─────────────────┘          └───────────────────┘          │ Day             │
                                                               └─────────────────┘
```

### 1. `FactPropertySales` *(Fact Table)*
Stores property sales transaction metrics and foreign keys.
- **Columns:** `id`, `SaleDate`, `price`, `PropertyAge`, `PricePerSqFt`

### 2. `DimProperty` *(Dimension Table)*
Stores unique, descriptive attributes for each property.
<details>
<summary><b>Click to view all 20 columns</b></summary>

- **Identifiers & Size:** `id`, `bedrooms`, `bathrooms`, `floors`
- **Square Footage:** `sqft_living`, `sqft_lot`, `sqft_above`, `sqft_basement`, `sqft_living15`, `sqft_lot15`
- **Property Features & Condition:** `waterfront`, `view`, `condition`, `grade`
- **Age & Location:** `yr_built`, `yr_renovated`, `PropertyAge`, `zipcode`, `lat`, `long`
</details>

### 3. `DimDate` *(Dimension Table)*
A dynamic calendar table generated via DAX for time-series analysis.
- **Columns:** `Date`, `Year`, `Month Number`, `Month Name`, `Quarter`, `Day`

---

## 🧹 Data Cleaning & Transformation

The following ETL steps were executed in **Power Query**:

1. **Query Setup:** Renamed the base cleaned query to `FactPropertySales` and created a reference query for `DimProperty`.
2. **Column Pruning:** Selected only relevant analytical columns for each table to optimize model performance.
3. **Data Filtering:** Applied filters (`bedrooms > 0` and `bathrooms > 0`) to exclude incomplete or invalid records.
4. **Deduplication:** Removed duplicate `id` records from `DimProperty` to maintain a strict one-to-many (`1:*`) relationship.
5. **Transaction Retention:** Preserved repeated property sales records in `FactPropertySales` to accurately track historical resales.

---

## 📈 Data Validation

| Description | Record Count |
| :--- | :---: |
| **Original Dataset** | 21,613 |
| Zero-bedroom records | 13 |
| Zero-bathroom records | 10 |
| Records removed *(overlap counted once)* | 16 |
| **Final Cleaned Fact Records** | **21,597** |
| **Distinct Property IDs (`DimProperty`)** | **21,420** |

---

## ⭐ Key Highlights

- **End-to-End ETL Pipeline:** Automated data cleaning and transformation workflow in Power Query.
- **Star Schema Architecture:** Clean separation of transactional metrics (`Fact`) and descriptive attributes (`Dimension`).
- **Accurate Granularity Handling:** Properly handled properties sold multiple times without duplicating dimension records.
- **Dynamic Time Intelligence:** Automated DAX calendar table ready for YoY, QoQ, and MoM analysis.

---
