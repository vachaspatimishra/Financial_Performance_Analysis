# Financial Performance Analysis

An end-to-end financial analysis project combining **Excel, MySQL, Python, statistical analysis, and Power BI** to evaluate business performance across revenue, expenses, profitability, budgets, business units, and workforce costs.

## Project Workflow

The project follows nine stages:

1. **Business Understanding & Analytical Planning** – Define the business problem, objectives, key questions, and analysis approach. See [Step 1 – Business Understanding & Analytical Planning](<Step 1 - Business Understanding & Analytical Planning.pptx>).
2. **Data Validation in Excel** – Review the source datasets, inspect structure and data quality, and validate the data before loading. See [Step 2 – Data Validation using Excel](<Step 2 - Data Validation using Excel.xlsx>).
3. **Database Design** – Create the `financial_performance` MySQL database and relational tables for customers, vendors, headcount, budgets, and financial transactions.
4. **SQL Data Loading & Validation** – Import the CSV files, define primary/foreign-key and check constraints, and run record-count, duplicate, and referential-integrity checks. See [Steps 3 & 4 – SQL](<Step 3 & 4 SQL.sql>).
5. **Python–SQL Integration** – Connect Python to MySQL using SQLAlchemy and mysql-connector-python, then load the tables into Pandas DataFrames.
6. **Data Cleaning, Transformation & EDA** – Validate data types and missing values, prepare revenue and expense datasets, calculate monthly profit and budget variances, examine headcount costs, and explore trends and distributions.
7. **Statistical Analysis & Hypothesis Testing** – Apply independent t-tests, one-way ANOVA, and chi-square testing to evaluate revenue trends, budget differences, business-unit performance, and expense-category patterns. See [Steps 5–7 – Jupyter Notebook](<Step 5, 6 & 7.ipynb>).
8. **Power BI Dashboard** – Build an interactive dashboard to present financial KPIs and performance trends. See [Step 8 – Dashboard](<Step 8 Dashboard.pbix>).
9. **Strategic Insights & Recommendations** – Summarise findings and translate the analysis into business recommendations. See [Step 9 – Strategic Insights and Recommendations](<Step 9 - Strategic Insights and Recommendations.pdf>).

## Dataset

The project uses five CSV files stored in **Dataset - Financial Performance Analysis**:

| File | Records |
|---|---:|
| Financial_Transactions.csv | 10,400 |
| Customers.csv | 400 |
| Vendors.csv | 120 |
| Headcount.csv | 200 |
| Budget.csv | 72 |

The data covers monthly financial activity across 2022–2023 and includes transaction, customer, vendor, employee, and budget information.

## Tech Stack

- **Excel** – Initial data validation
- **MySQL** – Relational database, constraints, data loading, and SQL validation
- **Python** – Pandas, SQLAlchemy, Matplotlib, and SciPy
- **Statistics** – t-test, one-way ANOVA, and chi-square test
- **Power BI** – Interactive financial dashboard
- **Jupyter Notebook** – Analysis documentation

## How to Run

1. **Clone the repository**

   ```bash
   git clone https://github.com/vachaspatimishra/Financial_Performance_Analysis.git
   cd Financial_Performance_Analysis
   ```

2. **Set up MySQL**
   - Install and start MySQL.
   - Open `Step 3 & 4 SQL.sql` in MySQL Workbench.
   - Update each `LOAD DATA LOCAL INFILE` path to the location of the downloaded CSV files on your system.
   - Enable local data loading if required, then execute the script to create the database, tables, and load the data.

3. **Set up Python**

   ```bash
   python -m venv .venv
   ```

   Activate the environment, then install the required packages:

   ```bash
   pip install pandas sqlalchemy mysql-connector-python matplotlib scipy jupyter
   ```

4. **Configure the database connection**
   - Open `Step 5, 6 & 7.ipynb`.
   - Update the MySQL host, port, database name, username, and password for your local setup. Keep credentials private; do not commit passwords to the repository.
   - Run the notebook cells in order to connect to MySQL, perform data preparation, EDA, and statistical tests.

5. **Open the Power BI report**
   - Open `Step 8 Dashboard.pbix` in Power BI Desktop.
   - If prompted, configure the data source connection for your environment and refresh the data.

6. **Review the final findings**
   - Refer to `Step 9 - Strategic Insights and Recommendations.pdf` for the business conclusions and recommendations.

## Key Areas of Analysis

- Revenue, expenses, and monthly profit trends
- Actual vs. budgeted revenue and expenses
- Financial performance by business unit
- Expense distribution by category
- Headcount and employee cost analysis
- Statistical significance of selected financial comparisons
