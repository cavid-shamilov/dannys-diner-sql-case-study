# Danny's Diner – SQL Case Study

## Project Overview

This project analyzes Danny's Diner's customer transactions using SQL Server. The analysis focuses on customer spending, visit frequency, product popularity, loyalty program behavior, and customer reward points.

The goal is to transform raw transaction data into meaningful business insights and actionable recommendations.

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

**Questions**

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

# Business Insights & Recommendations


## Key Business Insights

### Customer Spending

Total spending by customer:

| Customer | Total Spending |
|---|---:|
| A | $76 |
| B | $74 |
| C | $36 |

**Insights:**
- Customer A generated the highest revenue with $76.
- Customer B followed closely with $74.
- Customer C generated $36 despite not being enrolled in the loyalty program.
- Customers A and B together contributed $150 out of the total $186 revenue.

### Customer Visit Frequency

Number of distinct restaurant visit days:

| Customer | Visit Days |
|---|---:|
| A | 4 |
| B | 6 |
| C | 2 |

**Insights:**
- Customer B visited most frequently, with 6 visit days.
- Customer A visited on 4 distinct days.
- Customer C visited on 2 distinct days.
- Customer B visited more frequently than A, although A generated slightly more revenue.

### Product Performance

Total purchases by product:

| Product | Purchases |
|---|---:|
| Ramen | 8 |
| Curry | 4 |
| Sushi | 3 |

**Insights:**
- Ramen was the most popular product, accounting for 8 of 15 transactions.
- Curry ranked second with 4 purchases.
- Sushi had the lowest purchase volume, with 3 purchases.
- Ramen represents the strongest product in terms of transaction frequency.

### Customer Product Preferences

Most frequently purchased products by customer:

| Customer | Most Purchased Product(s) | Purchases |
|---|---|---:|
| A | Ramen | 3 |
| B | Curry, Ramen, Sushi | 2 each |
| C | Ramen | 3 |

**Insights:**
- Ramen was Customer A's and Customer C's most frequently purchased product.
- Customer B purchased all three products equally, with 2 purchases each.
- Ramen was popular across all three customers.

### Loyalty Program Behavior

First purchase after joining the loyalty program:

| Customer | First Post-Membership Purchase |
|---|---|
| A | Curry |
| B | Sushi |

Last purchase before joining the loyalty program:

| Customer | Last Pre-Membership Purchase(s) |
|---|---|
| A | Curry and Sushi |
| B | Sushi |

Spending before joining the loyalty program:

| Customer | Items Purchased | Total Spending |
|---|---:|---:|
| A | 2 | $25 |
| B | 3 | $40 |

**Insights:**
- Both A and B made purchases before joining the loyalty program.
- Customer B spent $40 before membership, compared with $25 for Customer A.
- Both customers continued purchasing after joining the program.
- Their first purchases after enrollment were different: A purchased curry, while B purchased sushi.

### Customer Reward Points

Under the standard reward system, customers earn 10 points per $1 spent, while sushi earns 20 points per $1.

| Customer | Total Points |
|---|---:|
| A | 860 |
| B | 940 |
| C | 360 |

**Insights:**
- Customer B earned the highest number of points, with 940.
- Customer A earned 860 points.
- Customer C earned 360 points despite not being a loyalty member.
- Sushi's double-points multiplier increases the reward value of sushi purchases.

### First-Week Loyalty Bonus

During the first week after joining the program, including the join date and the seventh day after it, all products earn double points.

Points earned by the end of January:

| Customer | Points |
|---|---:|
| A | 1,370 |
| B | 940 |

**Insights:**
- Customer A earned 1,370 points through the first-week bonus and sushi multiplier.
- Customer B earned 940 points.
- The first-week promotion rewards newly enrolled customers and can encourage early engagement with the loyalty program.

### Membership Purchase Ranking

Purchases made before membership receive a `NULL` ranking. Purchases made after enrollment are ranked by purchase date for each customer.

- Customer A's post-membership purchases received rankings 1, 2, 3, and 3.
- Customer B's post-membership purchases received rankings 1, 2, and 3.
- Purchases made on the same date receive the same rank.

This analysis demonstrates how window functions can be used to track customer activity after loyalty program enrollment.

---

## Business Recommendations

### Encourage Non-Members to Join the Loyalty Program

Customer C generated $36 in revenue and visited the restaurant on 2 distinct days without joining the loyalty program.

**Recommendation:**
- Introduce the loyalty program to customers who have not enrolled.
- Offer a small welcome bonus or an incentive for their first membership purchase.
- Use transaction history to identify non-members who may be interested in joining.

### Maintain Ramen's Strong Performance

Ramen was the most purchased product, with 8 transactions out of 15.

**Recommendation:**
- Maintain consistent ramen availability and product quality.
- Monitor inventory to avoid stock shortages.
- Use ramen in promotional campaigns to attract repeat purchases.
- Analyze its profitability before considering price or promotion changes.

### Use Personalized Customer Promotions

Customer A showed a preference for ramen, while Customer B purchased all three products equally.

**Recommendation:**
- Consider ramen-focused offers for customers with a similar purchasing pattern to A.
- Test product recommendations and combination offers for customers like B.
- Use customer purchase history to develop more relevant promotions.

### Strengthen the First-Week Loyalty Experience

The first-week double-points promotion provides an additional incentive for new members.

**Recommendation:**
- Continue evaluating the effectiveness of the first-week bonus.
- Encourage newly enrolled members to make additional purchases during the promotional period.
- Compare purchase frequency and spending before and after enrollment to measure the promotion's impact.

### Monitor Customer Engagement

Customer B visited more frequently than Customer A, but their total spending was slightly lower.

**Recommendation:**
- Track both visit frequency and average spending per visit.
- Identify customers who visit frequently but spend less.
- Test relevant product bundles or personalized offers to increase average transaction value.

---

## Final Conclusion

The analysis highlights several important aspects of Danny's Diner's business:

- Ramen is the most popular product.
- Customer B has the highest visit frequency and earns the most standard reward points.
- Customer A generates the highest total revenue.
- Both loyalty members made purchases before and after enrollment.
- The first-week double-points promotion provides additional rewards and creates an opportunity to encourage early customer engagement.
- Non-members represent a potential opportunity for loyalty program growth.

Although the dataset is small and contains only three customers, the case study demonstrates how SQL can be used to analyze customer behavior, evaluate product performance, and support data-driven business decisions.



