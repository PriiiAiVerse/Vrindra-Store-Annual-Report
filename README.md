# Vrinda Store Data Analysis - Annual Report 2022 📊

## 📌 Project Overview
**Vrinda Store** wants to create an annual sales report for 2022 to better understand its customer base and boost sales in 2023. This end-to-end data analytics project uses **Microsoft Excel** to clean, process, analyze, and visualize online sales data across multiple e-commerce channels.

---

## 🎯 Business Objectives
The primary goal of this analysis is to answer key business questions:
1. How do **sales and orders** compare across different months?
2. Which month recorded the **highest sales and order volume**?
3. Who purchased more in 2022: **Men or Women**?
4. What is the breakdown of different **order statuses** (Delivered, Cancelled, Returned, Refunded)?
5. Which **top 5 states** contributed the most to total sales?
6. What is the relationship between **age groups and gender** in terms of order volume?
7. Which **sales channels** (Amazon, Flipkart, Myntra, etc.) contributed the most to overall sales?

---

## 🛠️ Project Workflow

### 1. Data Cleaning
* Checked all columns (`Order ID`, `Customer ID`, `Amount`, `City`, `State`) for missing, null, or duplicate values.
* Standardized inconsistent values in the **Gender** column (replaced `M` with `Men` and `W` with `Women`).
* Verified date formats and ensured numeric fields were properly formatted.

### 2. Data Processing
* **Age Group Bucketing:** Created a new `Age Group` column using nested `IF` formulas to categorize customers into **Teenager** (<30), **Adult** (30–50), and **Senior** (>50).
* **Month Extraction:** Extracted three-letter month names (e.g., `Jan`, `Feb`, `Mar`) from the `Date` column using the `=TEXT(Date, "mmm")` formula.

### 3. Data Analysis & Visualization
Built multiple **Pivot Tables** and **Pivot Charts** to explore the data:
* **Combo Chart:** Monthly Sales (Column) vs. Order Count (Line with Secondary Axis).
* **Pie Charts:** Sales distribution by Gender, Order Status breakdown, and Channel contribution.
* **Horizontal Bar Chart:** Top 5 revenue-generating states.
* **Clustered Column Chart:** Order distribution across Age Groups and Gender.

### 4. Interactive Dashboard
* Combined all visualizations onto a single clean report sheet (`Vrinda Store Annual Report 2022`).
* Added interactive **Slicers** (`Month`, `Channel`, and `Category`) and linked them across all Pivot Tables via *Report Connections* for dynamic filtering.

---

## 💡 Key Insights
* **Gender Dominance:** **Women** are much more likely to buy compared to men (~65% of total sales).
* **Peak Sales Month:** **March** generated the highest sales and order count.
* **Top Performing States:** **Maharashtra, Karnataka, and Uttar Pradesh** are the top three states contributing to revenue.
* **Prime Target Demographic:** **Adult women (ages 30–49)** contribute the largest share (~35%) of total orders.
* **Leading Channels:** **Amazon, Flipkart, and Myntra** together account for roughly **80%** of total sales, with Amazon leading at ~35%.

---

## 🚀 Business Recommendations 
To maximize sales growth in 2023:
* **Target Audience:** Focus marketing campaigns on **women aged 30–49**.
* **Geographic Focus:** Prioritize ad spend and promotions in **Maharashtra, Karnataka, and Uttar Pradesh**.
* **Channel Strategy:** Run exclusive offers, ads, and discount coupons primarily on **Amazon, Flipkart, and Myntra**.

