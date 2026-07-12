# Customer Insights & Sales Trend Analysis (AdventureWorks)

## 📌 Executive Summary
As a Data Analyst, I built this repository to demonstrate exactly how I approach a real-world business problem from scratch. 

Instead of relying on pre-cleaned datasets, I extracted and transformed over **50,000+ raw transactional records** from the **AdventureWorks database** using **SQL Server**, staged and audited the metrics via **MS Excel**, and built an interactive **Power BI** application to deliver actionable insights.

---

## 💼 Core Skills Demonstrated
If you are looking for a collaborative team member who can bridge the gap between technical code and business operations, here is a breakdown of what I brought to life in this project:

* **Business Ingestion & Pipeline Strategy:** Understood how data flows out of transactional schemas into dimensional reporting structures (**Star Schema** logic).
* **Data Hygiene:** Filtered out system noise, handled NULL parameters, engineered clean string formats, and validated record counts at database and spreadsheet tiers.
* **Actionable Business Translation:** Didn't just display historical charts—I used data patterns to build explicit corporate strategy recommendations for inventory and marketing pipelines.

---

## 🛠️ Technical Implementation Walkthrough

### 1. Data Extraction & Architecture (SQL Server)
To ensure optimal database performance, I filtered and transformed primary variables directly at the storage level using relational SQL scripts:
* **`DIM_Customer.sql`:** Cleansed consumer lists, merged structural profile metrics, and handled localized attributes for regional grouping.
* **`DIM_Product.sql`:** Audited item statuses and cleanly organized product categories to simplify executive self-serve filtering.
* **`FACT_InternetSales.sql`:** Extracted fundamental sales lines, matching granular transaction details to standardized date keys and currency dimensions.

### 2. Quality Assurance & Staging (MS Excel)
* Exported query outputs into structured Excel tables to isolate key dimensions.
* Performed lookups, row-count cross-verification, and structural integrity audits to guarantee zero tracking errors prior to model ingestion.

### 3. Business Intelligence & Modeling (Power BI)
* Established explicit relationships between Fact and Dimension files to build an agile data model.
* Constructed dynamic DAX measures and deployed time-intelligence functions to visualize comparative timelines.

---

## 📊 Business Insights & Recommendations Developed

### 🏢 1. Executive Sales Overview Dashboard
* **The Data Pattern:** Discovered a major, repeating sales anomaly concentrated heavily in **April**, where total volume surged sharply up to a $1M run-rate across timelines.
* **The Actionable Advice:** Supply chain teams and marketing channels should aggressively front-load target acquisition budgets into Q1 to capture this predictable consumer wave smoothly.

<img width="2071" height="1156" alt="sales_overview png" src="https://github.com/user-attachments/assets/652eb82c-6349-4941-a700-2c1a4246a05b" />


### 👥 2. Customer Deep-Dive Interface
* **The Data Pattern:** Segmented physical consumer preferences, matching specialized design parameters (e.g., contrasting demand patterns for Black vs. Red bikes across core target cities).
* **The Actionable Advice:** Retail operations can optimize localized distributions, reducing storage overhead costs by stocking item variations dynamically according to geographic demand indices.

<img width="2073" height="1159" alt="customer_details png" src="https://github.com/user-attachments/assets/7d203946-a413-467a-ab19-bd5aa43df618" />

---

## 📂 Repository Breakdown
* 📂 **`SQL_Queries/`**: Contains the source SQL transformation code.
* 📂 **`Data/`**: Filtered staging datasets.
* 📂 **`Dashboards/`**: Complete `.pbix` interactive file.
* 📂 **`Images/`**: Visual captures for quick evaluation.

---

## 👋 Let's Connect!
I am actively looking for Data Analyst roles where I can apply my problem-solving skills to real business challenges. If you like the structure of this project, I would love to connect!

* **LinkedIn:** [https://www.linkedin.com/in/k-yogesh-sathvik-0225ab371/]
* **Email:** [yogeshsai2005@gmail.com]


