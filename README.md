# Data Cleaning & Reporting Automation using Power BI

## Project Overview

This project demonstrates how Power BI can be used to automate data cleaning and generate interactive business reports. A raw sales dataset containing missing values, duplicate records, and inconsistent entries was imported into Power BI, cleaned using Power Query, and transformed into an interactive dashboard for business analysis.

The project highlights the complete workflow from data preprocessing to report automation, enabling users to analyze sales performance efficiently.

---

## Objectives

* Import raw sales data from Excel.
* Clean and preprocess the dataset using Power Query.
* Remove duplicate records.
* Handle missing values.
* Standardize inconsistent data.
* Create DAX measures for business analysis.
* Build an interactive dashboard with KPIs and charts.
* Automate reporting through Power BI refresh.

---

## Tools & Technologies

* **Power BI Desktop**
* **Power Query**
* **DAX (Data Analysis Expressions)**
* **Microsoft Excel**

---

## Dataset

The dataset contains sales transaction details with the following fields:

* Order ID
* Customer Name
* Gender
* State
* Product
* Category
* Quantity
* Price
* Order Date
* Sales Person

The dataset intentionally included:

* Duplicate records
* Missing customer names
* Missing quantity values
* Missing price values
* Inconsistent gender values
* Inconsistent state names

---

## Data Cleaning Process

The following cleaning operations were performed using Power Query:

* Removed duplicate Order IDs.
* Removed records with missing Customer Names.
* Removed records with missing Quantity.
* Removed records with missing Price.
* Standardized Gender values (Male/Female).
* Standardized State names (Tamil Nadu).
* Corrected data types.
* Created a Sales column using:

Sales = Quantity × Price

---

## DAX Measures Created

* Total Sales
* Total Orders
* Total Customers
* Average Sales

These measures are used throughout the dashboard for dynamic reporting.

---

## Dashboard Features

### Page 1 – Sales Dashboard

* KPI Cards

  * Total Sales
  * Total Orders
  * Total Customers
  * Average Sales

* Sales by State

* Sales by Category

* Monthly Sales Trend

* Sales by Sales Person

* Sales Details Table

* Interactive Slicers

  * State
  * Gender
  * Category
  * Sales Person

### Page 2 – Data Cleaning Summary

* Records After Cleaning
* Total Customers
* Total Orders
* Total Sales
* Data Cleaning Summary Table
* Cleaning Process Description

---

## Automation

Power Query stores every transformation as an Applied Step.

Whenever new data is added to the Excel source file and the report is refreshed:

* Duplicate records are removed automatically.
* Missing values are handled automatically.
* Standardization rules are applied automatically.
* Dashboard visuals and KPIs update automatically.

This eliminates repetitive manual work and improves reporting efficiency.

---

## Key Insights

* Tamil Nadu generated the highest sales.
* Electronics contributed the majority of total revenue.
* Interactive slicers allow users to analyze sales across different categories, states, and salespersons.
* KPI cards provide a quick summary of business performance.

---

## Learning Outcomes

Through this project, I learned:

* Data Cleaning using Power Query
* Data Transformation techniques
* Handling missing and inconsistent data
* Creating calculated columns
* Writing DAX measures
* Designing interactive dashboards
* Report automation in Power BI
* Business data visualization

---

## Project Outcome

This project successfully demonstrates an end-to-end Power BI workflow for cleaning raw data, automating transformations, and generating interactive reports that support business decision-making.

---

