# 📊 Sales Performance & Revenue vs Target Dashboard | Power BI | Nov 2025 – Dec 2026

## 📌 Project Overview

An interactive Power BI project designed to analyse sales performance, revenue trends, seller productivity and target achievement across 2021–2023.

- Project period: November 2025 – December 2026
- Status: Completed (only if you have finished the project)

The project uses a dimensional data model (star schema), DAX measures and time-intelligence calculations to transform sales and target data into actionable commercial insights. It provides visibility into revenue performance, identifies target gaps and evaluates contributions across sellers, managers, products and segments.

> **Data Note:** This project uses a sample dataset for learning and portfolio demonstration purposes. It does not represent real company data.

## 🎯 Business Questions

- How is revenue trending month over month (MoM), week over week (WoW) and year over year (YoY)?
- Which sellers, managers, products and segments contribute most to revenue?
- How does actual revenue compare with assigned targets?
- Which sellers and product segments have the largest revenue gaps?
- What opportunities exist to improve sales performance and target achievement?

## 📈 Dashboard Previews

### 1. Sales Overview

![Sales Overview](images/sales-overview.png)

Provides an overview of key sales KPIs, revenue trends, sales volume, average ticket value, product performance and category distribution.

### 2. Revenue vs Target

![Revenue vs Target](images/revenue-vs-target.png)

Evaluates actual revenue against assigned targets, highlighting target achievement, revenue variances, manager performance and product segment contributions.

## 🔍 Key Performance Highlights

| KPI | Result |
|---|---:|
| Total Revenue | $17.87M |
| Sales Volume | 259,349 |
| Average Ticket | $341 |
| Total Target | $36.07M |
| Target Achievement | 50% |
| Revenue Variance | -$18.20M |
| Products Analysed | 774 |

## 🗂️ Data Model

### Star Schema Architecture

The data model consists of fact and dimension tables designed to support analytical reporting and filtering.

| Table | Type | Purpose |
|---|---|---|
| `fSales` | Fact | Invoice lines: date, invoice, product, seller, quantity, unit value and total |
| `fTarget` | Fact | Revenue targets by seller and date |
| `dCalendar` | Dimension | Date, year, month, month name and week of year |
| `dProduct` | Dimension | Product, product group and product segment |
| `dVendors` | Dimension | Seller, supervisor, manager and sales team |
| `dManagers` | Dimension | Manager reference list |
| `dPermissions` | Dimension | User-to-manager mapping for row-level security |

- Established many-to-one relationships between fact and dimension tables.
- Connected `dVendors` to `dManagers`.
- Connected `dPermissions` to `dManagers`.
- Designed the model to support consistent filtering and analytical reporting.

## 📊 Scope of the Data

- Approximately 259,000 sales records and 52,000 invoices.
- 774 products.
- 12 sellers.
- 2 managers.
- January 2021 – March 2023 (2023 represents a partial year).

## 🔐 Row-Level Security (RLS)

Implemented row-level security using the `dPermissions` table and user-to-manager mapping.

The security model is designed to restrict data visibility according to the assigned manager scope, supporting controlled access to sales performance information.

## ⚙️ DAX Measures & Calculations

Developed approximately 30 DAX measures within a dedicated measures table.

**Core Measures**
- Total Revenue (`UnitValue × Quantity`)
- Items Sold
- Total Invoices
- Average Ticket

**Time Intelligence**
- Previous Month Revenue
- Month-over-Month (MoM) Change
- MoM Percentage Change
- Year-over-Year (YoY) Analysis
- Same Period Last Year
- Week-over-Week Performance

**Target & Variance Analysis**
- Total Target
- Variance to Target
- Target Achievement %
- Conditional Formatting Measures
- Dynamic Tooltip Helpers

**Advanced DAX Concepts**
- `ALL`
- `ALLSELECTED`
- `FILTER`
- `SUMMARIZE`
- `VAR`

## 🛠️ Skills & Technologies Demonstrated

- Microsoft Power BI Desktop
- DAX & Time Intelligence
- Data Modelling & Star Schema
- KPI Development & Performance Reporting
- Revenue & Target Variance Analysis
- Row-Level Security (RLS)
- Data Visualisation
- Conditional Formatting
- Business Intelligence & Commercial Analysis

## 💡 Business Value

The dashboard provides a consolidated view of sales performance and target attainment, helping decision-makers:

- Monitor revenue performance against business targets.
- Identify underperforming sellers and product segments.
- Understand revenue contributions across managers and categories.
- Track historical sales trends and performance gaps.
- Support evidence-based commercial planning and decision-making.

## 🚀 How to Open the Project

1. Clone or download this repository.
2. Download the `.pbix` Power BI file.
3. Open the file using Microsoft Power BI Desktop.
4. Explore the dashboards, filters, KPIs and analytical measures.

## 👤 Author

**Prince Owusu Agyare**

Data Analyst | Power BI | SQL | Python | Commercial Analytics | Business Intelligence

🔗 **LinkedIn:** https://www.linkedin.com/in/prince-o-agyare-data-bi-reporting-analyst/

🔗 **GitHub Portfolio:** https://github.com/Pri-OA
