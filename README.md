# Sales Performance Analysis Dashboard

![Sales Dashboard Snapshot](Dashboard_Image.png)

### Project Overview & Business Problem

This project involves analyzing a full year of sales data for a retail company. The company experienced strong performance for the first three quarters, followed by a sudden and significant 20% drop in revenue in the final quarter (Q4).

**The primary business objective was to perform a deep-dive analysis to identify the root cause of this Q4 revenue decline.** The sales manager needs to know not just *what* happened, but *why* it happened.

---

### Data Cleaning & Preprocessing

The raw dataset (1,000+ rows) was intentionally messy to simulate real-world challenges. The data was loaded into Power Query for cleaning and transformation.

Key cleaning steps included:
* **Removing Duplicates:** Identified and removed 20+ duplicate order entries.
* **Handling Missing Values:** Addressed `Null` values in the `SalespersonID` column.
* **Correcting Inconsistencies:** Standardized text entries in `Region` (e.g., 'Cario' to 'Cairo') and `ProductCategory` (e.g., 'electronics' to 'Electronics').
* **Fixing Data Types:** Converted `UnitPrice` from a text/string format (e.g., "25000") to a numeric type.
* **Resolving Illogical Data:** Removed or corrected outliers and impossible values, such as `Quantity` of `-2` and `Discount` rates over `1.0` (100%).


### Exploratory Data Analysis (EDA) & KPIs

The dashboard provides an executive summary of performance using key performance indicators (KPIs) for the full year:

* **Total Revenue:** **20.98M**
* **Total Quantity Sold:** **2.60K**
* **Average Discount:** **8.9%**
* **Total Unique Customers:** **50**

---

### Deep Dive Analysis & Key Insights

This is the core of the project, answering the "why" behind the Q4 drop.

* **Insight 1: The "When"**
    The **"Total Sale by Month"** line chart clearly visualizes the problem. A stable trend is visible from January to September, followed by a sharp crash in October and November.

* **Insight 2: The "What" & "Where"**
    By filtering the dashboard for **Q4**, we can see which products and regions were most affected. The **"Total Sale by Product"** chart shows that high-value items like `Laptops` and `Mobile Phones` (which drive the most revenue) saw the biggest decline.

### Recommendations

Based on the analysis, the following actionable recommendations were presented to the Sales Manager:

1.  **Immediate Action:** Implement a **hard cap on discount percentages**, especially for high-value items in the `Electronics` category.
2.  **Investigation:** Investigate the "Unassigned" sales. This could be a flaw in the system or a specific sales channel that is giving away products at a loss.
3.  **Policy Change:** Review the commission structure. If salespeople are paid based on *quantity sold* or *gross revenue* (before discounts), this encourages this negative behavior. Shift incentives to be based on **net revenue** or **profit margin**.

**Tools Used:**
* **Power Query:** For all ETL (Extract, Transform, Load) processes.
* **Power BI (DAX):** For creating calculated measures and columns.
* **Power BI Desktop:** For building the interactive dashboard and visualizations.