# Elevate Labs Coaching — Task Submissions

This folder holds the work I completed during the Elevate Labs technical coaching program. It covers a mix of data cleaning, exploratory data analysis, SQL, and Power BI dashboarding, done across a few different datasets — auto sales, a Superstore-style sales/forecasting set, an e-commerce orders table, and the classic Titanic dataset.

Note: Task 4 isn't part of this submission — just Tasks 1, 2, 3, 5, 6, and 7.

## What's inside

- **task1.ipynb** — Data cleaning (Python/pandas)
- **task2.pbix** — Power BI sales & profit dashboard
- **task3_pdf.pdf** — SQL queries, exported from MySQL Workbench
- **task5.ipynb** — Titanic EDA (Python/pandas, seaborn, matplotlib)
- **task6.pdf** — More SQL queries, exported from MySQL Workbench
- **task7.pbix** — Power BI chart dashboard

## Task 1 — Cleaning the Auto Sales dataset

Started with the raw `Auto Sales data.csv` file and worked through the basics of getting it analysis-ready: checked the shape of the data, looked for missing values and duplicate rows, lowercased the `STATUS` column into a cleaner `NEW_STATUS` field, and converted `ORDERDATE` from plain text into an actual datetime column so it can be used properly for any time-based analysis later.

## Task 2 — Sales & Profit dashboard in Power BI

A four-page report:
- A summary/landing page with navigation buttons
- A charts page with a pie chart, column chart, line chart, and a slicer to filter the data
- A KPI page with a KPI visual and Total Sales / Total Profit cards
- A time-series page tracking trends over time

## Task 3 — SQL practice on the sales/forecasting data

Ran a set of queries against a `stores_sales_forecasting` table — things like average profit by segment, and filtering orders down to a specific state (Florida). Exported as a PDF straight from MySQL Workbench so the queries and results are visible together.

## Task 5 — Exploring the Titanic dataset

This one's more of a full EDA pass on `train.csv`. Started with the standard `.describe()`, `.info()`, and `.value_counts()` to get a feel for the data, then used a heatmap to spot missing values and a pairplot to look at relationships between variables. Converted a few categorical columns to numeric so I could build a correlation heatmap, and finished with some visual digging — a scatterplot of siblings/spouses against passenger ID, a histogram of age split by survival, and a boxplot of age. Wrapped it up with a short written summary of what each step actually showed.

## Task 6 — SQL practice on e-commerce order data

Similar format to Task 3, but on an `ecommerce.order_items` table. Covers basic exploration, pulling the order year out of a shipping date with `EXTRACT(YEAR FROM ...)`, and a join between the `orders` and `order_items` tables.

## Task 7 — A second Power BI dashboard

A single-page report with a line chart, a 100% stacked bar chart, a donut chart, and a slicer — a smaller, more focused exercise compared to Task 2.

## A few notes on opening these files

- The `.pbix` files need Power BI Desktop.
- The notebooks need Jupyter (or VS Code with the Jupyter extension), plus pandas, seaborn, and matplotlib.
- The PDFs are just exported SQL Workbench sessions — query on top, results below — meant as a record of the work rather than something to run.
