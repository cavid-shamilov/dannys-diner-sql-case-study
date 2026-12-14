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

















**1. What is the total amount each customer spent at the restaurant?**

```sql
select customer_id,
sum(price) as revenue
from sales as s
inner join menu as m
on s.product_id=m.product_id
group by customer_id
```

**2. How many days has each customer visited the restaurant?**

```sql
select customer_id,
count(distinct order_date) as revenue
from sales 
group by customer_id
```

**3. What was the first item from the menu purchased by each customer?**

```sql
with rank_table as(
select customer_id,
order_date,
product_name,
rank() over(partition by customer_id order by order_date asc) as rank_No
from sales as s
inner join menu as m
on s.product_id=m.product_id
)
select distinct
customer_id,
product_name
from rank_table
where rank_No=1
```

**4. What is the most purchased item on the menu and how many times was it purchased by all customers?**

```sql
select product_name,
count(s.product_id) as purchased
from sales as s
inner join menu as m
on s.product_id=m.product_id
group by product_name
order by purchased desc
````

**5. Which item was the most popular for each customer?**

```sql
WITH customer_purchases AS (
SELECT
s.customer_id,
m.product_name,
COUNT(*) AS purchase_count
FROM sales AS s
INNER JOIN menu AS m
ON s.product_id = m.product_id
GROUP BY
s.customer_id,
m.product_name
),
ranked_purchases AS (
SELECT
customer_id,
product_name,
purchase_count,
RANK() OVER (
PARTITION BY customer_id
ORDER BY purchase_count DESC
) AS rank_no
FROM customer_purchases
)
SELECT
customer_id,
product_name,
purchase_count
FROM ranked_purchases
WHERE rank_no = 1
ORDER BY customer_id;
```

**6. Which item was purchased first by the customer after they became a member?**

```sql
WITH rank_table AS (
SELECT
s.customer_id,
m.product_name,
s.order_date,
mb.join_date,
RANK() OVER (
PARTITION BY s.customer_id
ORDER BY s.order_date ASC
) AS rank_no
FROM sales AS s
INNER JOIN menu AS m
ON s.product_id = m.product_id
INNER JOIN members AS mb
ON s.customer_id = mb.customer_id
WHERE s.order_date >= mb.join_date
)
SELECT
customer_id,
product_name
FROM rank_table
WHERE rank_no = 1;
```

**7. Which item was purchased just before the customer became a member?**

```sql
WITH rank_table AS (
SELECT
s.customer_id,
m.product_name,
s.order_date,
mb.join_date,
RANK() OVER (
    PARTITION BY s.customer_id
    ORDER BY s.order_date DESC
) AS rank_no
FROM sales AS s
INNER JOIN menu AS m
ON s.product_id = m.product_id
INNER JOIN members AS mb
ON s.customer_id = mb.customer_id
WHERE s.order_date < mb.join_date
)
SELECT
customer_id,
product_name
FROM rank_table
WHERE rank_no = 1;
```

**8. What is the total items and amount spent for each member before they became a member?**

```sql
select s.customer_id,
sum(price) as revenue,
COUNT(*) AS total_items
from menu as me
inner join sales as s
on me.product_id=s.product_id
inner join members as m
on s.customer_id=m.customer_id
where m.join_date>order_date
group by s.customer_id
```

**9. If each $1 spent equates to 10 points and sushi has a 2x points multiplier - how many points would each customer have?**

```sql
select s.customer_id,
sum(
case
when product_name='sushi' then me.price * 20 
else me.price * 10
end ) as point
from menu as me
inner join sales as s
on me.product_id=s.product_id
group by s.customer_id
```

**10. In the first week after a customer joins the program (including their join date) they earn 2x points on all items, not just sushi - how many points do customer A and B have at the end of January?**


```sql
SELECT
s.customer_id,
SUM(
CASE
WHEN s.order_date BETWEEN m.join_date AND DATEADD(DAY, 6, m.join_date) THEN me.price * 20
WHEN me.product_name = 'sushi' THEN me.price * 20
ELSE me.price * 10
END) AS total_points
FROM sales AS s
INNER JOIN menu AS me
ON s.product_id = me.product_id
INNER JOIN members AS m
ON s.customer_id = m.customer_id
WHERE s.order_date <= '2021-01-31'
GROUP BY s.customer_id;
```

**Bonus Questions**

**1. Join All The Things**

```sql
CREATE VIEW dbo.customer_orders AS
SELECT
    s.customer_id,
    s.order_date,
    me.product_name,
    me.price,
    CASE
        WHEN mb.customer_id IS NOT NULL THEN 'Y'
        ELSE 'N'
    END AS member
FROM dbo.sales AS s
INNER JOIN dbo.menu AS me
    ON s.product_id = me.product_id
LEFT JOIN dbo.members AS mb
    ON s.customer_id = mb.customer_id;
GO
```

**2. Rank All The Things**

```sql
with customer_orders as (
select
s.customer_id,
s.order_date,
me.product_name,
me.price,
case
when s.order_date >= mb.join_date then 'Y'
else 'N' end as member
from sales as s
inner join menu as me
on s.product_id = me.product_id
left join members as mb
on s.customer_id = mb.customer_id
),
ranked_orders as (
select
customer_id,
order_date,
product_name,
price,
member,
case
when member = 'Y' then
rank() over (partition by customer_id order by case when member = 'Y' then 0 else 1 end,order_date)
end as ranking
from customer_orders
)
select *
from  ranked_orders
order by customer_id, order_date, product_name;
```



