**E-Commerce Sales Analytics | SQL + Power BI + Python**

**Project Overview**

This project performs end-to-end exploratory and business analytics on an e-commerce transactional dataset. The analysis focuses on revenue drivers, product performance, customer distribution, and order behavior using SQL for data extraction, Power BI for dashboarding, and Python for advanced visual analytics.

The goal was to simulate a real-world analytics workflow — from database querying to insight-driven dashboard development.

---

**Tech Stack**

* **Database:** MySQL
* **Querying & Transformation:** SQL
* **Visualization & Dashboarding:** Power BI
* **Advanced Analytics:** Python

  * pandas
  * matplotlib
  * seaborn
  * networkx

---

**Data Workflow**

1. Raw dataset imported into MySQL.
2. SQL queries used for:

   * Revenue aggregation
   * Category-wise analysis
   * Order status distribution
   * City-level customer counts
   * Product ranking
3. Cleaned and transformed dataset connected to Power BI.
4. Advanced Python visuals embedded inside Power BI.

---

**Key Business Metrics**

| Metric              | Value  |
| ------------------- | ------ |
| Total Customers     | 300    |
| Total Revenue       | 10.88M |
| Total Orders        | 125    |
| Total Quantity Sold | 381    |

---

**Analytical Components**

**1. Revenue Analysis**

* Identified category-wise revenue contribution.
* Observed strong positive correlation between selling price and total revenue.
* Detected seasonal revenue spike in September via time-series analysis.
* Revenue concentration identified among select high-value products.

---
**2. Product Performance Analysis**

* Ranked Top 10 best-selling products by quantity.
* Analyzed sub-category distribution.
* Identified revenue skew across product categories.
* Evaluated price-to-revenue relationships using pair plots and 3D visualization.

---

**3. Customer & Regional Analysis**

* City-level customer distribution.
* Heatmap used to evaluate category popularity by city.
* Regional variation in demand patterns observed.

---

**4. Order & Payment Analysis**

* Order status distribution analysis.
* COD identified as dominant payment mode.
* Percentage contribution of order statuses calculated.

---

**Advanced Python Analytics Implemented**

To extend beyond standard BI visuals, the following were implemented:

* **Violin Plot:** Revenue distribution spread by category
* **Pair Plot:** Multivariate relationship exploration
* **Heatmap:** City-category interaction matrix
* **3D Scatter Plot:** Quantity–Price–Revenue interaction
* **Network Graph:** Customer–Product purchase connectivity
* **Animated Scatter Plot:** Revenue evolution over time
* **Time-Series Line Graph:** Monthly revenue trend

These helped in deeper pattern detection beyond static dashboards.

---

**Key Analytical Insights**

* Furniture drives the highest revenue share.
* Revenue is strongly influenced by pricing strategy.
* A small subset of products accounts for a significant portion of revenue.
* Demand varies geographically across cities.
* Transaction success rate is high with low cancellation impact.

---

**Business Implications**

* Optimize inventory planning for high-revenue categories.
* Focus pricing strategy on high-margin products.
* Implement targeted marketing in high-performing cities.
* Reduce dependency on single payment mode.

---

**Potential Enhancements**

* RFM-based customer segmentation.
* Revenue forecasting using time-series models.
* Customer lifetime value (CLV) estimation.
* Association rule mining for product bundling.
* Conversion funnel analysis.

---

**Repository Structure**

```
/SQL
   ecommerce_queries.sql

/PowerBI
   ecommerce_dashboard.pbix

/Python_Visuals
   3D_plot.py
   network_graph.py
   heatmap.py
   pairplot.py

README.md
```

---

**What This Project Demonstrates**

* Strong SQL querying skills
* Ability to translate business questions into analytical queries
* Experience with BI dashboard design
* Capability to extend BI tools using Python
* Understanding of multivariate data relationships
* End-to-end analytics workflow execution

---

