# Superstore-Sales-Dashboard
## Title
A dynamic, interactive Power BI solution built to explore retail sales performance—focusing on regional revenue, product category profitability, customer purchasing behavior, and predictive sales forecasting.

## Description
The Superstore Sales & Forecasting Dashboard is a comprehensive Power BI report designed to transform raw retail transaction records into actionable business intelligence. The dashboard highlights core financial KPIs, geographic sales distribution, payment preferences, and time-series sales projections. This tool is intended for business analysts, retail managers, and supply chain planners seeking to optimize inventory, identify high-growth regions, and forecast future revenue.

## 🛠️ Tech Stack
The dashboard was built using the following tools and technologies:
* 📊 **Power BI Desktop** – Main data visualization platform used for report design and interactive storytelling.
* 📂 **Power Query** – Data transformation and cleaning layer used for reshaping raw CSV data, handling missing values, and standardizing data types.
* 🧠 **DAX (Data Analysis Expressions)** – Used for calculated measures (such as average delivery days), dynamic KPI cards, and custom date/summary tables.
* 📈 **Power BI Analytics & Forecasting** – Built-in predictive analytics used to project a 15-day sales forecast with confidence intervals.
* 🗺️ **Bing Maps Visual** – Integrated geospatial mapping for state-level sales and profit distribution across the U.S.
* 📁 **File Format** – `.pbix` for interactive development, `.pdf` for static export, and `.png` for dashboard previews.

## 🗄️ Data Source
* **Source:** Superstore Retail Sales Dataset (2019–2020 CSV files).
* **Structure:** Transactional order records containing Order Date, Ship Date, Ship Mode, Customer Segment, Region, State, Product Category, Sub-Category, Payment Mode, Sales, Quantity, and Profit.

## ✨ Features / Highlights

### • Business Problem
Retail teams manage thousands of orders across multiple U.S. regions, shipping tiers, and product lines, making it difficult to spot margin leaks or demand shifts from raw spreadsheets alone. Key questions such as:
* *How is current sales and profit performance trending year-over-year (2019 vs. 2020)?*
* *Which product categories, sub-categories, and customer segments generate the highest revenue?*
* *What shipping and payment methods do customers prefer, and what is our average delivery turnaround?*
* *What does projected sales demand look like over the next 15 days?*

…are difficult to answer quickly without centralized, interactive reporting.

### • Goal of the Dashboard
To deliver an interactive, single-view executive tool that:
* Enables stakeholders to monitor **$1.57M in total sales** and **$175.26K in total profit** at a glance.
* Supports operational decisions around shipping logistics, inventory allocation, and payment checkout options.
* Uncovers year-over-year seasonal growth patterns and short-term sales projections.

### • Walkthrough of Key Visuals
* **Region Filter Panel (Top Banner):** Interactive button slicers allow users to dynamically filter all visuals across **Central, East, South, and West** regions.
* **Key KPIs (Top Right):**
  * **Sum of Sales:** `1.57M`
  * **Sum of Quantity:** `22K` units sold
  * **Sum of Profit:** `175.26K`
  * **Average Delivery Time:** `3.93` days
* **Sales Forecasting of 15 Days (Line Chart with Zoom Slider):** Tracks historical daily sales from April 2019 to January 2021 and projects the next 15 days of expected sales with upper and lower confidence bounds.
* **Sum of Sales by Segment (Donut Chart):** Breaks down total revenue across **Consumer (48%)**, **Corporate (33%)**, and **Home Office (19%)**.
* **Sum of Sales by Payment Mode (Donut Chart):** Highlights customer checkout preferences led by **COD (43%)**, followed by **Online (35%)** and **Cards (22%)**.
* **Monthly Sales & Monthly Profit by YoY (Dual Line Charts):** Compares **2019 vs. 2020** performance side by side, featuring an interactive drill-down/zoom slider on Monthly Sales and seasonal profit peaks in late Q4 (November–December).
* **Sales by Ship Mode (Horizontal Bar Chart):** Ranks shipping tiers by revenue, showing **Standard Class (`0.91M`)** dominating over **Second Class (`0.31M`)**, **First Class (`0.24M`)**, and **Same Day (`0.10M`)**.
* **Sum of Sales and Sum of Profit by State (Map Visual):** Geospatial bubble map displaying regional sales and profit concentration across U.S. states.
* **Sales by Category & Sub-Category (Horizontal Bar Charts):** Shows **Office Supplies (`0.64M`)** leading **Technology (`0.47M`)** and **Furniture (`0.45M`)**, with **Phones (`197K`)**, **Chairs (`182K`)**, and **Binders (`175K`)** ranking as the top three sub-categories.

### • Business Impact & Insights
* **Customer & Payment Strategy:** Nearly half of all sales come from the **Consumer segment (48%)**, and **Cash on Delivery (43%)** remains the top payment method—indicating that maintaining flexible COD options while incentivizing digital/card payments can protect conversion rates.
* **Logistics & Shipping Optimization:** **Standard Class** accounts for roughly **58% (`0.91M`)** of total sales with an overall average delivery time of **3.93 days**, giving operations a clear baseline for carrier negotiations and SLA tracking.
* **Inventory & Merchandising Focus:** **Office Supplies** leads overall category revenue (`0.64M`), while high-ticket items like **Phones (`197K`)** and **Chairs (`182K`)** drive top sub-category volume—helping merchandising teams prioritize stock ahead of Q4 holiday surges.
* **YoY Growth & Short-Term Forecasting:** Year-over-year profit comparisons show strong 2020 outperformance in the second half of the year, while the **15-day sales forecast** equips managers with immediate visibility for short-term staffing and inventory replenishment.

## Screenshots / Demos
![Superstore Sales Dashboard]([screenshots/superstore_dashboard.png](https://github.com/fmirza93/Superstore-Sales-Dashboard/blob/main/Superstore%20Sales%20Dashboard.jpg))
