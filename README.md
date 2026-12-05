# HR Employee Analysis Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Data Analytics](https://img.shields.io/badge/HR%20Analytics-8B2635?style=for-the-badge)

## Project Overview
An end-to-end **HR & Workforce Analytics** dashboard built in **Microsoft Power BI**. This 3-page interactive report analyzes **500 employees** across four core departments (**Marketing, IT, Sales, and HR**) to uncover actionable insights into compensation structures, hiring seasonality, overtime expenditure, leave utilization, and managerial performance ratings.

---

## Executive KPIs
| Metric | Value |
| :--- | :--- |
| **Total Workforce** | 500 Employees |
| **Total Basic Salary** | $41.00M |
| **Total Earnings** | $47.99M |
| **Total Net Salary** | $44.00M |
| **Total Overtime Payment** | $3.76M |

---

## Key Analytical Insights

### 1. Workforce & Hiring Trends (Page 1)
* **Departmental Distribution:** Headcount is evenly balanced across **Marketing (132)**, **IT (128)**, **Sales (126)**, and **HR (114)**.
* **Salary Benchmarking:** **IT** leads with the highest average basic salary (**$85K**), followed by **Sales ($82K)**, **HR ($82K)**, and **Marketing ($81K)**.
* **Hiring Velocity:** Recruitment peaked in **2017 (63 hires)** and saw a noticeable dip in **2023 (41 hires)**. Seasonally, **February** and **July** recorded the highest hiring volumes (**45 hires each**), while **April** had the lowest (**37 hires**).

### 2. Overtime, Deductions & Performance (Page 2)
* **Overtime Costs:** **Marketing** accounted for the highest share of overtime payments at **$1.03M (27.46%)**, followed closely by **Sales ($0.98M / 25.99%)** and **IT ($0.96M / 25.52%)**.
* **Bonus Allocation by Location:** Bonuses are split fairly evenly between **Delhi (52.03%)** and **Mumbai (47.97%)**.
* **Deductions & Gender Parity:** Total deductions are distributed across **Male (35.06% / $965K)**, **Female (34.52% / $950K)**, and **Other (30.41% / $837K)** employee groups.
* **Performance Ratings:** Employee ratings (scale 1–5) remain well-distributed across all departments, with **IT** recording the highest concentration of top-tier (Rating 5) performers.

### 3. Compensation, Experience & Management (Page 3)
* **Net Salary by Gender:** **Female ($16M / 35.53%)** and **Male ($16M / 35.14%)** employees account for nearly identical shares of total net salary, reflecting strong compensation parity.
* **Departmental Experience:** **IT (5.28 years)** and **Marketing (5.25 years)** retain the most experienced staff, whereas **HR (4.99 years)** and **Sales** have slightly lower average tenure.
* **Total Earnings & Deductions:** **Marketing ($12.6M)** and **IT ($12.5M)** generate the highest total departmental earnings, while **IT** sees the highest average deductions (**$5.7K** per employee).
* **Manager Performance:** Average team performance ratings across managers are tightly clustered between **2.93 (Robert Johnson)** and **3.11 (John Doe)**, showing consistent evaluation standards.

---

## Dashboard Previews
*(Tip: Export each page of your PDF as a PNG image into the `assets/` folder and uncomment the links below)*

* **Page 1 – Executive Overview & Hiring Trends:** `assets/page1_overview.png`
* **Page 2 – Overtime, Bonuses & Performance Breakdown:** `assets/page2_operations.png`
* **Page 3 – Compensation, Tenure & Manager Analysis:** `assets/page3_compensation.png`

---

## Tools & Techniques Used
* **Microsoft Power BI:** Data modeling, interactive visualizations (KPI cards, stacked column charts, donut charts, area charts, and bar charts), and multi-page report layout.
* **DAX (Data Analysis Expressions):** Custom measures for Total Earnings, Net Salary, Overtime Share %, and departmental averages.
* **Data Cleaning & Transformation:** Standardized employee records, formatted currency metrics, and categorized performance/tenure dimensions.

---

## How to Use
1. Clone this repository:
   ```bash
   git clone [https://github.com/your-username/HR-Employee-Analytics-Dashboard.git](https://github.com/your-username/HR-Employee-Analytics-Dashboard.git)
