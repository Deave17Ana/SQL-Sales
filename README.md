# Retail Sales Analysis (SQL)

**Problem:** Understand sales by category, customer and time of day.

**Approach:** Cleaning and exploratory queries in SQL (`Sales.sql`, PostgreSQL-style syntax).

**Result:**
- 1,987 clean transactions, 155 customers, total sales 908,230
- Electronics (311,445) and Clothing (309,995) led; Beauty followed (286,790)
- Best months by average sale: July 2022 and February 2023
- Orders by time: Morning 548, Afternoon 377, Evening 1,062

**Known issue:** The best-month query ranks in ascending order, so it returns the weakest month. It needs `order by avg(total_sale) desc`.

**Files:** `Sales.sql` (queries), `SQL - Retail Sales Analysis_utf .csv` (data)
