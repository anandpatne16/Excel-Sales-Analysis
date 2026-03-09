# Excel-Sales-Analysis

“This project demonstrates how retail sales data can be transformed into meaningful business insights using Microsoft Excel through data cleaning, pivot table analysis, and an interactive dashboard.”

# Project Objective

The goal of this project is to analyze the yearly sales performance of Shreemart Store using Excel.
The dataset is first cleaned and organized, after which pivot tables and charts are created to analyze trends and patterns.
This dashboard helps businesses make data-driven decisions to improve sales and marketing strategies.

# Key KPIs

 - Total Revenue Generated
 - Total Number of Orders
 - Sales Contribution by Gender (%)
 - Orders Distribution by Sales Channel
 - Top 5 States by Sales
 - Monthly Orders and Sales Trend
 - Orders by Age Group and Gender
 - Order Status Distribution

# Key Insights

- Women customers contribute a higher percentage of purchases compared to men, accounting for roughly 64% of total sales.
- The top performing states in terms of revenue are Maharashtra, Karnataka, and Uttar Pradesh, contributing a large portion of overall sales.
- The adult age group represents the largest share of total orders among all age segments.
- Major online platforms such as Amazon, Flipkart, and Myntra generate the highest number of orders.
- Most orders are successfully delivered, with a very small percentage being cancelled, returned, or refunded.

# Recommendations to Improve Sales

- Marketing campaigns should focus on women customers, as they represent the largest customer segment.
- Businesses should strengthen their presence in high-performing states such as Maharashtra and Karnataka to maximize revenue.
- More promotional campaigns, discounts, and advertisements should be offered on popular e-commerce platforms such as Amazon, Flipkart, and Myntra.
- Companies can also introduce targeted promotions for the adult age group, which contributes the highest number of orders.

# Project Workflow

1. **Data Import**
The retail sales dataset containing more than 30,000 order records is imported into Excel.
Initial inspection is performed to review:
Column names
- Data types
- Total rows and columns
- This step helps understand the structure and quality of the dataset.

2. **Data Formatting & Cleaning**

The dataset was cleaned and formatted to prepare it for analysis.
Incorrect data formats such as dates, numbers, and text were corrected. Blank rows and columns were removed, and missing values were handled by either replacing or removing them. Text values were standardized (for example, converting M and W into Men and Women). Additional columns such as Age Group and Month (from the order date) were also created to support better analysis.

3. **Data Processing & Pivot Tables**
 - **Pivot 1 — Orders vs Sales**
   - Values: Order ID (Count) and Sales Amount (Sum) Rows: Month
   - A column chart is created to visualize monthly sales performance and order volume throughout the year.
- **Pivot 2 — Sales by Gender**
   - Rows: Gender Values: Sales Amount (Sum)
   - A pie chart is used to show the sales distribution between men and women customers.
- **Pivot 3 — Order Status**
   - Rows: Order Status Values: Order ID (Count)
   - A pie chart is created to display the percentage of delivered, cancelled, returned, and refunded orders.
- **Pivot 4 — Top 5 States by Sales**
   - Rows: Ship-State Values: Sales Amount (Sum)
   - A filter is applied to display the top five states generating the highest sales revenue, and a bar chart is used for visualization.
- **Pivot 5 — Orders by Age Group and Gender**
   - Rows: Age Group  Columns: Gender Values: Order ID (Count) shown as percentage of total
   - A column chart is created to compare order contributions by different age groups and genders.
- **Pivot 6 — Orders by Sales Channel**
   - Rows: Channel  Values: Order ID (Count) displayed as percentage
   - A pie chart is used to compare the order contribution from different sales platforms.

4. **Dashboard Creation**

A new worksheet named Shreemart Store Annual Report 2025 is created to build the dashboard.
Charts from all pivot tables are copied and arranged in a structured layout.
Formatting improvements are applied such as:
Removing Excel gridlines
- Adding a styled dashboard header
- Adjusting chart colors and labels
- Interactive slicers are added for:
    - Month
    - Channel
    - Category
These slicers are connected to all pivot tables using Report Connections, allowing the dashboard to dynamically update based on user selections.


