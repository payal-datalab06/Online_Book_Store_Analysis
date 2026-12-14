::: {align="center"}
# 📚 Online Book Store Data Analysis

### SQL • PostgreSQL • Power BI

An end-to-end portfolio project exploring book publishing patterns,
global customer distribution, and online bookstore order performance.
:::

------------------------------------------------------------------------

## Project Overview

This project analyses an online bookstore dataset using SQL and
PostgreSQL for querying and Microsoft Power BI for interactive
reporting. The three-page report moves from the book catalogue to
customer geography and order behaviour.

## Objectives

-   Explore books by genre, author, publication decade, and price.
-   Understand customer reach across countries and cities.
-   Analyse order volume, quantity purchased, monthly trends, and
    weekday activity.
-   Examine repeat-customer activity and high-activity customers.
-   Present findings through KPIs, charts, and interactive filters.

## Tools

-   **PostgreSQL** --- relational database
-   **SQL** --- data exploration and analysis
-   **Microsoft Power BI Desktop** --- data modelling, DAX calculations,
    and dashboarding
-   **GitHub** --- version control and portfolio presentation

## Dataset Overview

The project uses three main data entities:

  Table         Role
  ------------- ----------------------------------------------------------
  `books`       Book details, genre, author, publication year, and price
  `customers`   Customer details and geographic attributes
  `orders`      Order records and quantities purchased

The dashboard displays 500 books, 493 authors, 7 genres, 500 customers,
and 500 orders. Customer records span 215 countries and 489 cities.

> Add the original dataset source and licence before publishing. Only
> upload raw data if redistribution is permitted.

## Dashboard Pages

### 1. Books & Publishing Overview

-   Total books, authors, genres, average book price, and authors with
    multiple books
-   Books by genre and top five genres
-   Authors with two published books
-   Books published by decade
-   Author distribution by genre

### 2. Global Customer & Country Analysis

-   Total countries, cities, customers, orders, and quantity ordered
-   Average quantity per order
-   Top countries by customer count and quantity ordered
-   Top cities by orders
-   Country, city, and order-year filters

### 3. Order & Quantity Performance

-   Average orders per customer, highest monthly quantity, highest
    monthly orders, and repeat customers
-   Monthly order trends and monthly quantity sold
-   Orders by day of week
-   Top 10 customers by orders

## Selected Dashboard Findings

These are snapshot values visible in the supplied report and may change
when filters are applied.

**Catalogue** - 500 books across 7 genres and 493 authors. - Average
book price displayed: 27.37 (confirm currency before adding a symbol). -
Top five genres account for 375 books (75%). - Science Fiction is the
largest genre, with 84 books.

**Customers & Geography** - 500 customers and 500 recorded orders. - 215
countries and 489 cities. - 2,697 books ordered; average quantity per
order is 5.39.

**Order Behaviour** - 307 customers placed orders; 139 repeat
customers. - Average orders per customer: 1.63. - Highest monthly order
count: 27. - Highest monthly quantity: 167 books. - Saturday recorded 83
orders; Thursday recorded 63.

## Analytical Workflow

1.  Load the source data into PostgreSQL.
2.  Explore the books, customers, and orders tables using SQL.
3.  Connect Power BI Desktop to PostgreSQL.
4.  Prepare the data model and calculations used by report visuals.
5.  Build the three dashboard pages and configure filters.
6.  Validate KPI values against query results and filter context.

## Suggested Repository Structure

``` text
online-book-store-analysis/
├── README.md
├── data/                 # Include only if the data licence permits
├── sql/                  # Your actual SQL scripts
├── powerbi/
│   └── Online_Book_Store_Dashboard.pbix
├── screenshots/
│   ├── books-publishing-overview.png
│   ├── global-customer-country-analysis.png
│   └── order-quantity-performance.png
└── docs/
    └── Online_Book_Store_Project_Documentation.pdf
```

Adjust the filenames to match your actual files. Keep your original SQL
filenames.

## How to Explore

1.  View the dashboard screenshots in `screenshots/`.
2.  Open the PBIX file in Power BI Desktop.
3.  Review the SQL scripts in `sql/`.
4.  To reproduce the analysis, create a PostgreSQL database, import the
    source tables, run the SQL scripts, and connect Power BI.

## Notes & Limitations

-   KPI values are filter-dependent snapshot values.
-   Confirm the currency for the average book price.
-   Add the dataset source and licence before publishing.
-   Do not upload database credentials or private customer information.
-   Do not commit raw data unless redistribution is permitted.

## Author

**Payal Patil**\
Aspiring Data Analyst \| SQL \| PostgreSQL \| Power BI

-   GitHub: https://github.com/payal-datalab06
-   LinkedIn: https://www.linkedin.com/in/payalpatildataanalytics

------------------------------------------------------------------------

*Learning • Building • Analysing • Improving*
