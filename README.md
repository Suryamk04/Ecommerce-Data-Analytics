# Ecommerce Data Analytics Dashboard

An interactive Excel dashboard analyzing ecommerce sales performance, customer behavior, and order fulfillment, built using PivotTables, PivotCharts, and slicers.

## Overview

This project transforms raw ecommerce transaction data into an interactive, single-screen dashboard that highlights sales trends, customer demographics, satisfaction, and delivery performance — all filterable by **Order Mode** and **Gender**.

## Key Metrics (KPIs)

- **Orders:** 2,400
- **Quantity Sold:** 11,997
- **Total Amount:** $649.0k
- **Average Rating:** 2.3
- **Average Days to Deliver:** 4.0

## Dashboard Components

1. **Last 13 Weeks Trends** – Line chart tracking order quantity and amount over time
2. **How Many They Buy** – Bar chart showing order quantity distribution (1 item up to 10+ items per order)
3. **How Satisfied Are Our Customers** – Monthly customer satisfaction ratings (1–5 scale) by month (Jan–Mar)
4. **Which Products Are Popular — Breakdown by Gender** – Horizontal bar chart of top products (T-Shirts, Sneakers, Bikinis, etc.) segmented by customer gender
5. **How They Likely to Buy** – Matrix table showing purchase share (%) by order channel (App, Instagram, Partner App, Target.com, Website) and gender (Female, Male, Other, Unknown)
6. **How Long We Take to Ship** – Distribution chart of delivery times in days

## Interactive Filters (Slicers)

- **Order Mode:** App, Instagram, Partner App, Target.com, Website
- **Gender:** Female, Male, Other, Unknown

## Data

The underlying dataset contains transaction-level records with the following fields:

| Column | Description |
|---|---|
| TX ID | Unique transaction identifier |
| Product | Product name/category |
| Quantity | Units purchased |
| Unit Price | Price per unit |
| Amount | Total order amount |
| Order Date / Ship Date | Order and shipping dates |
| Customer Gender | Buyer's gender |
| Order Mode | Channel used (App, Website, etc.) |
| Rating | Customer satisfaction rating |
| State / County | Customer location |
| Days to Deliver | Shipping duration |
| Weeknum | Week number of order |
| Gender Value | Normalized gender label |

## Workbook Structure

- **Data** – Raw transactional dataset
- **Questions & KPIs** – Supporting calculations and pivot source logic
- **Dashboard** – Final interactive visual dashboard

## Tools Used

- Microsoft Excel (PivotTables, PivotCharts, Slicers, conditional formatting)
