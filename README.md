# Logistics Optimization for Delivery Routes | SQL

## Project Overview
This project focuses on analyzing logistics and delivery operations using SQL to identify shipment delays, evaluate route performance, monitor warehouse utilization, and assess delivery agent efficiency.

The analysis uses SQL queries to identify operational bottlenecks and highlight opportunities for improving delivery performance.

## Dashboard Preview

![Logistics Performance Dashboard](./visuals/fedex_logistics_dashboard.png)

## Tools & Technologies
- MySQL
- SQL

## Key Analysis Areas

**1. Data Cleaning**
- Identified duplicate orders and shipments.
- Handled missing delivery delay values using route averages.
- Standardized date formats and validated delivery dates.
- Checked missing route, warehouse, and order references.

**2. Delivery Delay Analysis**
- Calculated delivery delays for individual shipments.
- Identified the top 10 delayed routes.
- Compared average delays across delivery types.
- Ranked shipments based on warehouse delays.

**3. Route Performance Analysis**
- Evaluated average transit time and delivery delays by route.
- Calculated distance-to-time efficiency ratios.
- Identified routes with more than 20% delayed shipments.
- Explored route and warehouse combinations for optimization.

**4. Warehouse Performance Analysis**
- Identified warehouses with the highest average delays.
- Compared total and delayed shipments across warehouses.
- Evaluated warehouse performance against the global average delay.
- Calculated warehouse utilization percentages.

**5. Delivery Agent Performance**
- Ranked agents based on on-time delivery percentages.
- Identified agents with on-time performance below 85%.
- Compared experience and ratings across top- and bottom-performing agents.

**6. Shipment Status & Exception Analysis**
- Analyzed the latest shipment statuses.
- Identified routes with high proportions of in-transit or returned shipments.
- Examined frequent shipment delay reasons.
- Identified shipments with exceptionally high delays exceeding 120 hours.

## Key Findings

- **Delivery Performance:** 6.8% on-time deliveries compared with 93.2% delayed deliveries.
- **Average Delay:** 21.41 hours across 1,000 shipments.
- **Source Country:** UAE recorded the highest average delivery delay at 41.04 hours.
- **Warehouse Utilization:** Johannesburg recorded the highest displayed utilization at 10.30%, followed by Toronto at 10.20%.

## Business Recommendations

- Prioritize investigation of routes with consistently high delivery delays.
- Optimize route allocation based on transit time and distance efficiency.
- Review warehouse capacity and shipment handling patterns.
- Provide targeted training to agents with lower on-time delivery rates.
- Monitor shipment exceptions and frequently reported delay reasons.

## SQL Concepts Used

- SELECT, WHERE, GROUP BY, ORDER BY
- Aggregate Functions
- Joins
- Subqueries
- Common Table Expressions (CTEs)
- Window Functions (RANK)
- CASE Statements
- Date and Time Functions
- Data Cleaning and Validation

## Project Files

- `Fedex SQL project.pptx` – SQL analysis and query documentation.
- `visuals/fedex_logistics_dashboard.png` – Consolidated logistics performance dashboard.

## Data Disclaimer
The dataset used in this project was obtained from a publicly available platform. All data rights and ownership belong to their respective original owners. This project is created solely for educational and portfolio purposes, and I do not claim ownership of the dataset.
