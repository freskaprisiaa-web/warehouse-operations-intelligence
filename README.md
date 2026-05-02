# Warehouse Operations Intelligence Dashboard

## Overview
This project simulates a warehouse operations environment and builds an end-to-end data pipeline to monitor performance, ensure data integrity, and support operational decision-making.

The solution integrates data processing, KPI monitoring, and dashboard visualization to provide real-time operational insights.

---

## Objectives
- Enable real-time visibility of warehouse operations
- Monitor key performance indicators (GR TAT, Delay Rate, WO Cycle Time)
- Identify bottlenecks in suppliers and products
- Ensure inventory accuracy and track mismatches
- Monitor operational exceptions (MRB, damaged, expired)

---

## Dataset Description

### 1. Inbound Data
Tracks goods receiving performance:
- arrival_time
- gr_time
- supplier
- product
- quantity

### 2. Outbound Data
Tracks work order processing:
- wo_created
- wo_completed
- product

### 3. Inventory Data
Tracks stock accuracy:
- system_stock
- actual_stock

### 4. Exception Data
Tracks operational issues:
- type (MRB, damaged, expired)
- status (Open / Closed)
- date

---

## Data Pipeline

Built using Python (Pandas):

- Data loading & validation
- Data cleaning & transformation
- Feature engineering:
  - GR Turnaround Time (GR TAT)
  - Delay classification
  - Work Order Cycle Time
- Data quality checks
- Export clean datasets for visualization

---

## Key Performance Indicators (KPIs)

- **GR TAT**: Time from arrival to goods receipt
- **Delay Rate**: % of GR exceeding 2 hours
- **WO Cycle Time**: Work order processing duration
- **Inventory Mismatch**: Difference between system and actual stock
- **Open Exceptions**: Unresolved operational issues

---

## Dashboard Insights

The Power BI dashboard provides:

- KPI overview for warehouse performance
- Supplier-level bottleneck analysis
- Product-level delay analysis
- GR TAT trend monitoring with threshold
- Exception distribution and status tracking

---

## Key Findings

- Certain suppliers significantly increase GR turnaround time
- Specific products contribute more to delays
- Inventory mismatches indicate data integrity gaps
- Open exceptions highlight operational risks requiring action

---

## Tools & Technologies

- Python (Pandas, NumPy)
- Power BI
- Data Visualization & Dashboarding

---

## Business Impact

This solution demonstrates how data-driven insights can:
- Improve operational efficiency
- Reduce cycle time
- Enhance inventory accuracy
- Support faster decision-making

---

## Project Structure


---
## 📊 Dashboard Preview

![Warehouse Dashboard](Dashboard/dashboard-preview.png)
---

## Author

Freska Prisia Putri  
Aspiring Data Analyst | Data-Driven Problem Solver
