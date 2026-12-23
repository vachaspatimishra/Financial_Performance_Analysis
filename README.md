# Financial Performance Analysis

An end-to-end financial analysis project combining **Excel, MySQL, Python, statistical analysis, and Power BI** to evaluate business performance across revenue, expenses, profitability, budgets, business units, and workforce costs.

## Project Overview

The project follows a structured analytical workflow consisting of nine stages:

1. **Business Understanding & Analytical Planning** – Define the business problem, objectives, key questions, and analysis approach.
2. **Data Validation using Excel** – Inspect datasets, validate structures, and identify potential data-quality issues.
3. **Database Design** – Create a MySQL database with relational tables for customers, vendors, headcount, budgets, and financial transactions.
4. **SQL Data Loading & Validation** – Import datasets, define database constraints, and perform data integrity checks.
5. **Python–SQL Integration** – Connect Python to MySQL using SQLAlchemy and load tables into Pandas DataFrames.
6. **Data Cleaning, Transformation & EDA** – Validate data types, examine missing values, calculate financial metrics, and explore business trends.
7. **Statistical Analysis & Hypothesis Testing** – Apply t-tests, one-way ANOVA, and chi-square tests to evaluate financial performance.
8. **Power BI Dashboard** – Develop an interactive dashboard to present financial KPIs and performance trends.
9. **Strategic Insights & Recommendations** – Translate analytical findings into actionable business recommendations.

## Dataset

The project uses five datasets covering financial activity from 2022–2023.

| Dataset | Records |
|---|---:|
| Financial Transactions | 10,400 |
| Customers | 400 |
| Vendors | 120 |
| Headcount | 200 |
| Budget | 72 |
| **Total** | **11,192** |

## Tech Stack

- **Excel** – Data validation
- **MySQL** – Database design, SQL queries, and data validation
- **Python** – Pandas, SQLAlchemy, Matplotlib, and SciPy
- **Statistics** – t-test, one-way ANOVA, and chi-square test
- **Power BI** – Interactive dashboard
- **Jupyter Notebook** – Data analysis and documentation

## Key Insights & Findings

- Monthly profit showed an overall upward trend, reaching approximately **₹46.5 million** in December 2023.
- Average monthly revenue increased from **₹31.45 million in 2022** to **₹40.60 million in 2023**.
- Actual revenue exceeded budgeted revenue across all 72 business-unit-month combinations.
- Actual expenses generally exceeded their allocated budgets, highlighting an opportunity to review expense planning and control.
- Online generated the highest total revenue among the three business units, followed closely by Retail.
- Statistical testing identified significant differences in average revenue across business units.
- Expense-category distribution showed no statistically significant association with business unit.

## Project Deliverables

| Stage | Deliverable |
|---|---|
| 1 | Business Understanding & Analytical Planning |
| 2 | Data Validation using Excel |
| 3–4 | MySQL Database Design, Data Loading & Validation |
| 5–7 | Python Integration, EDA & Statistical Analysis |
| 8 | Power BI Dashboard |
| 9 | Strategic Insights & Recommendations |

---

**Note:** The budget analysis identified substantial differences between actual and budgeted figures. These should be reviewed for possible differences in budget assumptions or data scales before drawing final business conclusions.
