# Danny's Diner – SQL Case Study

## Project Overview

This project is based on Danny Ma's Danny's Diner case study from the 8 Week SQL Challenge.

The goal is to analyze customer purchasing behavior, sales performance, and loyalty program data using **Microsoft SQL Server**.

Throughout this project, I will solve SQL challenges, analyze query results, and derive actionable business insights.

## Dataset

The dataset consists of three tables:

- `sales` – Customer transactions and order dates.
- `menu` – Product names and prices.
- `members` – Customer membership information.

## Tools & Technologies

- Microsoft SQL Server
- SQL Server Management Studio (SSMS)

## Case Study & Dataset Sources

- [Danny's Diner – Case Study #1](https://8weeksqlchallenge.com/case-study-1/)
- [Original Dataset – DB Fiddle](https://www.db-fiddle.com/f/2rM8RAnq7h5LLDTzZiRWcd/138)

## Project Structure

- `dataset/` – Database creation and data insertion scripts.
- `solutions/` – SQL solutions for each challenge.
- `insights/` – Business insights and findings.





```sql
select customer_id,
sum(price) as revenue
from sales as s
inner join menu as m
on s.product_id=m.product_id
group by customer_id
```
