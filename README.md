# Target Brazil E-Commerce Operations Analysis

## Project Overview
This project presents an end-to-end SQL and data analysis study of **Target's e-commerce operations in Brazil** across **99,441 orders** placed between **September 4, 2016 and October 17, 2018** (772 days). Using Google BigQuery and Python in Google Colab, the analysis examines order growth and seasonality, regional customer distribution across all 27 Brazilian states, order pricing and freight economics, delivery lead times versus estimated dates, and payment method and installment behavior.

---

## Business Problem & Objectives
Acting as a data analyst/scientist for Target, this study evaluates operational, commercial, and logistics performance in Brazil to support data-driven business decisions:
1. **Initial Exploration:** Inspect the schema of `customers`, identify the order timestamp range, and count active customer cities and states.
2. **In-Depth Temporal Exploration:** Assess year-over-year order growth, monthly seasonality, and ordering patterns across times of day (`Dawn`, `Mornings`, `Afternoon`, `Night`).
3. **Evolution of Orders Across Brazil:** Track month-on-month order volume by state and evaluate customer distribution across all states.
4. **Economic Impact:** Measure the percentage increase in order payment value from January to August 2017 to January to August 2018, and compute total and average order price and freight value by state.
5. **Sales, Freight & Delivery Time:** Calculate delivery time (`time_to_deliver`) and delivery variance against estimates (`diff_estimated_delivery`) in a single query, and identify the top 5 and bottom 5 states for average freight value, average delivery time, and fastest delivery relative to estimated delivery dates.
6. **Payment Analysis:** Track month-on-month order counts by payment type and analyze order distribution across payment installment counts.
7. **Actionable Recommendations:** Provide concrete business recommendations to improve regional fulfillment, delivery estimates, campaign timing, and payment conversion.

---

## Dataset Summary
* **Archive Included:** `dataset.7z` (contains the raw CSV tables for Target Brazil operations: customers, sellers, order items, geolocation, payments, reviews, orders, and products)
* **Orders Covered:** 99,441 orders placed from `2016-09-04 21:15:19 UTC` to `2018-10-17 17:30:18 UTC` across 96,096 unique customers
* **Geographic Coverage:** All 27 Brazilian states/federal units and 4,119 unique customer cities (4,310 city-state pairs)
* **Delivered Orders Benchmark:** 96,476 delivered orders with an average delivery time of 12.54 days (median 10.21 days) and an average early arrival margin of 11.16 days ahead of the estimated delivery date

---

## Running This Project in Google BigQuery & Colab

Anyone downloading this repository can reproduce the analysis using their own Google Cloud project and BigQuery dataset:

1. **Extract the Dataset Archive:**
   * Extract `dataset.7z` locally using 7-Zip or a compatible archive tool to access the CSV files.
2. **Create a BigQuery Project & Dataset:**
   * Open the **Google Cloud Console** -> **BigQuery**, select or create a billing-enabled project, and create a dataset (for example, `target`).
3. **Load the CSV Tables into BigQuery:**
   * In BigQuery, create tables inside your dataset for each extracted CSV file and upload the corresponding data (ensuring timestamp columns such as `order_purchase_timestamp`, `order_delivered_customer_date`, and `order_estimated_delivery_date` are loaded as `TIMESTAMP`).
   * Note that the reviews data is queried as `order_reviews` in the notebook SQL queries.
4. **Open & Configure the Notebook:**
   * Open `target_brazil_sql_analysis.ipynb` in **Google Colab**.
   * Run the authentication cell (`auth.authenticate_user()`), then set `PROJECT_ID` and `DATASET_ID` to your own BigQuery project ID and dataset name before executing the query cells.

---

## Key Findings & Insights

### 1. Order Growth, Seasonality & Peak Hours
* Order volume expanded from **329 orders** in late 2016 (3 active months) to **45,101 orders** in 2017 (~3,758/month) and **54,011 orders** across Jan to Oct 2018 (~5,401/month).
* Monthly demand peaks in **August** (10.90% of orders), **May** (10.63%), and **July** (10.38%), with a sharp campaign spike in **November 2017** (7,544 orders).
* Most orders are placed during **Afternoon (13-18 hrs)** at **38.35%** (38,135 orders) and **Night (19-23 hrs)** at **28.49%** (28,331 orders), followed by **Mornings (7-12 hrs)** at **27.89%** (27,733 orders) and **Dawn (0-6 hrs)** at **5.27%** (5,242 orders).

### 2. Regional Concentration & Order Economics
* **Sao Paulo (`SP`)** leads with **40,302 unique customers** (41.92%), followed by **Rio de Janeiro (`RJ`)** with **12,384** (12.88%) and **Minas Gerais (`MG`)** with **11,259** (11.71%), accounting for **66.51%** of unique customers combined.
* Comparing **January to August 2017** to **January to August 2018**, total order payment value increased by **136.98%** (from **BRL 3,669,022.12** across 22,968 orders to **BRL 8,694,733.84** across 53,991 orders).
* `SP` generates the highest total item price (**BRL 5,202,955.05**) with the lowest average item price (**BRL 109.65**), whereas smaller/remote states such as `PB` (**BRL 191.48**), `AL` (**BRL 180.89**), and `AC` (**BRL 173.73**) have higher average item prices.

### 3. Freight Costs & Delivery Performance
* **Highest average freight states:** `RR` (**BRL 42.98**), `PB` (**BRL 42.72**), `RO` (**BRL 41.07**), `AC` (**BRL 40.07**), and `PI` (**BRL 39.15**).
* **Lowest average freight states:** `SP` (**BRL 15.15**), `PR` (**BRL 20.53**), `MG` (**BRL 20.63**), `RJ` (**BRL 20.96**), and `DF` (**BRL 21.04**).
* **Highest (slowest) average delivery times:** `RR` (**29.36 days**), `AP` (**27.17 days**), `AM` (**26.40 days**), `AL` (**24.52 days**), and `PA` (**23.75 days**).
* **Lowest (fastest) average delivery times:** `SP` (**8.74 days**), `PR` (**11.97 days**), `MG` (**11.99 days**), `DF` (**12.95 days**), and `SC` (**14.94 days**).
* **Fastest delivery vs. estimated delivery date (`diff_estimated_delivery`):** `AC` (**-20.06 days**), `RO` (**-19.38 days**), `AP` (**-19.04 days**), `AM` (**-18.83 days**), and `RR` (**-16.58 days**), reflecting wide estimation buffers in remote states.

### 4. Payment Types & Installments
* **Credit card** is the primary payment method across months, followed by **UPI**, with smaller shares from **voucher** and **debit_card**.
* Single-installment (`1`) payments represent **48.91%** of orders (49,060 orders, average payment **BRL 112.42**), while multi-installment plans (`2` to `10` installments) are common on higher-value purchases, reaching **BRL 415.09** average payment value at `10` installments (5,315 orders).

---

## Actionable Business Recommendations
* **Regional Fulfillment & Freight Optimization:** Establish regional inventory/fulfillment partnerships closer to North and Northeast states (`RR`, `PB`, `RO`, `AC`, `PI`, `AP`, `AM`, `AL`, `PA`) to reduce long-haul transit times and high freight charges.
* **Estimated Delivery Date Calibration:** Refine estimated delivery windows for remote states (`AC`, `RO`, `AP`, `AM`, `RR`) so delivery promises remain accurate without over-padding timelines by 16 to 20 days.
* **Peak-Hour & Seasonal Promotions:** Schedule flash sales, push notifications, and promotional campaigns around **Afternoon (13-18 hrs)** and **Night (19-23 hrs)** peaks, as well as peak seasonal months (**May**, **July**, **August**, and **November**).
* **Installment & Payment UX:** Continue supporting flexible credit card installment options on higher-ticket baskets alongside frictionless **UPI** and voucher checkout flows.

---

## Repository Structure
```text
├── target_brazil_sql_analysis.ipynb         # Complete Jupyter Notebook with SQL queries, outputs & charts
├── target_brazil_sql_analysis_report.pdf  # Exported PDF report of the case study
├── dataset.7z                             # Compressed archive of the Target Brazil CSV dataset
└── README.md                              # Project documentation and summary of findings
