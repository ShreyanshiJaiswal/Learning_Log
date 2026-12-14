# E-commerce SQL Practice Questions

This document contains 50 SQL practice questions based on real-world e-commerce business scenarios. Each question includes the problem statement, the SQL query used to solve it, and a brief explanation of the approach followed.

## Q1. Customers who placed orders on consecutive days

**Question:** Find customers who placed at least one delivered order on two consecutive calendar days during October 2026.

**SQL Solution**
```sql
WITH cc AS (
    SELECT DISTINCT customer_id, order_date
    FROM orders
    WHERE status = 'Delivered'
      AND YEAR(order_date) = 2026
      AND MONTH(order_date) = 10
),
bb AS (
    SELECT customer_id, order_date,
           LEAD(order_date) OVER (
               PARTITION BY customer_id ORDER BY order_date
           ) AS next_order_date
    FROM cc
)
SELECT customer_id, order_date, next_order_date
FROM bb
WHERE next_order_date = DATE_ADD(order_date, INTERVAL 1 DAY);
```

**Approach**
- Filter delivered orders in October 2026.
- Use `DISTINCT` to get one row per customer per date.
- Use `LEAD()` to retrieve the next order date.
- Compare dates to identify consecutive days.

## Q2. Customers active in September and October but inactive in November

**Question:** Find customers who had at least one delivered order in both September and October 2026, but no delivered order in November 2026. Return their total orders across September and October.

**SQL Solution**
```sql
WITH cc AS (
    SELECT customer_id,
           COUNT(CASE WHEN MONTH(order_date) IN (9, 10)
                      THEN order_id END) AS total_orders,
           COUNT(CASE WHEN MONTH(order_date) = 9
                      THEN order_id END) AS september_orders,
           COUNT(CASE WHEN MONTH(order_date) = 10
                      THEN order_id END) AS october_orders
    FROM orders
    WHERE status = 'Delivered'
      AND YEAR(order_date) = 2026
      AND MONTH(order_date) IN (9, 10, 11)
    GROUP BY customer_id
)
SELECT customer_id, total_orders
FROM cc
WHERE september_orders > 0
  AND october_orders > 0
  AND customer_id NOT IN (
      SELECT customer_id
      FROM orders
      WHERE status = 'Delivered'
        AND YEAR(order_date) = 2026
        AND MONTH(order_date) = 11
  );
```

**Approach**
- Calculate total orders and monthly order counts per customer.
- Ensure customers have orders in both September and October.
- Exclude customers who placed delivered orders in November.

## Q3. Products purchased by customers from multiple cities

**Question:** Identify products purchased by customers from at least two distinct cities. Return product ID and distinct city count.

**SQL Solution**
```sql
SELECT product_id,
       COUNT(DISTINCT c.city) AS city_count
FROM orders o
JOIN customers c
    ON o.customer_id = c.customer_id
WHERE status = 'Delivered'
GROUP BY product_id
HAVING city_count >= 2;
```

**Approach**
- Join orders with customers to retrieve city information.
- Group by product.
- Count distinct cities and filter using `HAVING`.

## Q4. Customers with above-average average order value

**Question:** Identify customers whose average order value is higher than the average of customer-level average order values in October 2026.

**SQL Solution**
```sql
WITH cc AS (
    SELECT customer_id,
           AVG(order_amount) AS avg_amount,
           COUNT(order_id) AS total_count,
           AVG(AVG(order_amount)) OVER () AS avg_order_value
    FROM orders
    WHERE status = 'Delivered'
      AND YEAR(order_date) = 2026
      AND MONTH(order_date) = 10
    GROUP BY customer_id
)
SELECT customer_id, total_count, avg_order_value
FROM cc
WHERE avg_amount > avg_order_value;
```

**Approach**
- Calculate average order value per customer.
- Use a window function to calculate the average of customer-level averages.
- Compare each customer's average with the overall average.

## Q5. Revenue contribution by product category

**Question:** Calculate category revenue and its percentage contribution to total revenue in November 2026.

**SQL Solution**
```sql
WITH cc AS (
    SELECT category,
           SUM(order_amount) AS category_revenue,
           SUM(SUM(order_amount)) OVER () AS total_revenue
    FROM products p
    JOIN orders o
        ON p.product_id = o.product_id
    WHERE status = 'Delivered'
      AND YEAR(order_date) = 2026
      AND MONTH(order_date) = 11
    GROUP BY category
)
SELECT category,
       category_revenue,
       category_revenue * 100.0 / total_revenue AS revenue_percent
FROM cc;
```

**Approach**
- Join products and orders.
- Calculate revenue per category.
- Use a window aggregate to calculate total revenue.
- Calculate each category's percentage contribution.

## Q6. Customers active in at least three months

**Question:** Find customers who placed delivered orders in at least three different months during 2026.

**SQL Solution**
```sql
SELECT customer_id,
       COUNT(DISTINCT MONTH(order_date)) AS active_months,
       COUNT(order_id) AS total_orders
FROM orders
WHERE status = 'Delivered'
  AND YEAR(order_date) = 2026
GROUP BY customer_id
HAVING active_months >= 3;
```

**Approach**
- Filter delivered orders in 2026.
- Group by customer.
- Count distinct active months.
- Keep customers active in at least three months.

## Q7. Customers spending above the average customer spending

**Question:** Find customers whose total delivered spending in December 2026 exceeds the average total spending per customer.

**SQL Solution**
```sql
WITH cc AS (
    SELECT customer_id,
           SUM(order_amount) AS total_spending
    FROM orders
    WHERE status = 'Delivered'
      AND YEAR(order_date) = 2026
      AND MONTH(order_date) = 12
    GROUP BY customer_id
),
bb AS (
    SELECT customer_id,
           total_spending,
           AVG(total_spending) OVER () AS overall_avg
    FROM cc
)
SELECT customer_id, total_spending
FROM bb
WHERE total_spending > overall_avg;
```

**Approach**
- Calculate total spending per customer.
- Calculate the average of customer-level spending using a window function.
- Filter customers spending above that average.

## Q8. Customers who purchased from every product category

**Question:** Find customers who purchased at least one product from every available product category.

**SQL Solution**
```sql
WITH cc AS (
    SELECT customer_id,
           COUNT(DISTINCT p.category) AS categories_purchased
    FROM orders o
    JOIN products p
        ON o.product_id = p.product_id
    WHERE o.status = 'Delivered'
    GROUP BY customer_id
),
bb AS (
    SELECT COUNT(DISTINCT category) AS total_categories
    FROM products
)
SELECT cc.customer_id, cc.categories_purchased
FROM cc
CROSS JOIN bb
WHERE cc.categories_purchased = bb.total_categories;
```

**Approach**
- Count distinct categories purchased by each customer.
- Calculate the total number of available categories.
- Compare the two counts.

## Q9. Monthly revenue and order count

**Question:** Calculate monthly delivered revenue and total delivered orders for 2026.

**SQL Solution**
```sql
SELECT MONTH(order_date) AS month_number,
       SUM(order_amount) AS monthly_revenue,
       COUNT(order_id) AS total_orders
FROM orders
WHERE status = 'Delivered'
  AND YEAR(order_date) = 2026
GROUP BY month_number
ORDER BY month_number;
```

**Approach**
- Filter delivered orders in 2026.
- Group by month.
- Calculate revenue and order count.

## Q10. Customers placing multiple orders on the same day

**Question:** Find customers who placed more than one delivered order on the same calendar day in November 2026.

**SQL Solution**
```sql
SELECT customer_id,
       order_date,
       COUNT(order_id) AS total_orders
FROM orders
WHERE status = 'Delivered'
  AND YEAR(order_date) = 2026
  AND MONTH(order_date) = 11
GROUP BY customer_id, order_date
HAVING total_orders > 1;
```

**Approach**
- Group orders by customer and order date.
- Count orders for each combination.
- Keep groups with more than one order.

## Q11. Products generating more than ₹50,000 revenue

**Question:** Find products generating more than ₹50,000 in delivered revenue during October 2026. Return product ID, units sold and revenue.

**SQL Solution**
```sql
SELECT product_id,
       SUM(quantity) AS total_units_sold,
       SUM(order_amount) AS total_revenue
FROM orders
WHERE status = 'Delivered'
  AND YEAR(order_date) = 2026
  AND MONTH(order_date) = 10
GROUP BY product_id
HAVING total_revenue > 50000;
```

**Approach**
- Filter delivered orders in October.
- Group by product.
- Calculate units and revenue.
- Filter using `HAVING`.

## Q12. Customers who never placed a delivered order

**Question:** Find customers who have never placed a delivered order. Return customer ID, name and city.

**SQL Solution**
```sql
SELECT customer_id, customer_name, city
FROM customers c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id
   AND status = 'Delivered'
WHERE order_id IS NULL;
```

**Approach**
- Start with all customers.
- Use a `LEFT JOIN` with the delivered condition in `ON`.
- Keep customers without a matching order.

## Q13. Average order value by city

**Question:** Calculate the average order value and total delivered orders by city in September 2026.

**SQL Solution**
```sql
SELECT city,
       COUNT(order_id) AS total_orders,
       AVG(order_amount) AS avg_order_value
FROM customers c
JOIN orders o
    ON c.customer_id = o.customer_id
WHERE status = 'Delivered'
  AND YEAR(order_date) = 2026
  AND MONTH(order_date) = 9
GROUP BY city;
```

**Approach**
- Join customers and orders.
- Filter September 2026 delivered orders.
- Group by city.
- Calculate order count and average order value.

## Q14. Customers whose latest order was cancelled

**Question:** Find customers whose latest order in 2026 was cancelled.

**SQL Solution**
```sql
WITH cc AS (
    SELECT customer_id,
           order_id,
           order_date,
           ROW_NUMBER() OVER (
               PARTITION BY customer_id
               ORDER BY order_date DESC
           ) AS rnk,
           status
    FROM orders
)
SELECT customer_id, order_id, order_date
FROM cc
WHERE rnk = 1
  AND status = 'Cancelled';
```

**Approach**
- Number orders for each customer from newest to oldest.
- Use `ROW_NUMBER()` to identify the latest order.
- Keep customers whose latest order was cancelled.

## Q15. Monthly order count and revenue

**Question:** Calculate total delivered orders and revenue for each month of 2026.

**SQL Solution**
```sql
SELECT MONTH(order_date) AS month_number,
       COUNT(order_id) AS total_orders,
       SUM(order_amount) AS total_revenue
FROM orders
WHERE status = 'Delivered'
  AND YEAR(order_date) = 2026
GROUP BY month_number
ORDER BY month_number ASC;
```

**Approach**
- Filter delivered orders in 2026.
- Group by month.
- Calculate order count and revenue.

## Q16. Customers spending more in November than October

**Question:** Find customers whose delivered spending in November 2026 was higher than their spending in October 2026.

**SQL Solution**
```sql
SELECT customer_id,
       SUM(CASE WHEN MONTH(order_date) = 10
                THEN order_amount END) AS october_spending,
       SUM(CASE WHEN MONTH(order_date) = 11
                THEN order_amount END) AS november_spending
FROM orders
WHERE status = 'Delivered'
  AND YEAR(order_date) = 2026
GROUP BY customer_id
HAVING SUM(CASE WHEN MONTH(order_date) = 10
                THEN order_amount END)
     < SUM(CASE WHEN MONTH(order_date) = 11
                THEN order_amount END);
```

**Approach**
- Use conditional aggregation to calculate October and November spending side by side.
- Group by customer.
- Compare the two monthly totals using `HAVING`.

## Q17. Customers ordering in both October and November

**Question:** Find customers with at least one delivered order in both October and November 2026.

**SQL Solution**
```sql
SELECT customer_id,
       COUNT(CASE WHEN MONTH(order_date) = 10
                  THEN order_id END) AS october_orders,
       COUNT(CASE WHEN MONTH(order_date) = 11
                  THEN order_id END) AS november_orders
FROM orders
WHERE status = 'Delivered'
  AND YEAR(order_date) = 2026
GROUP BY customer_id
HAVING COUNT(CASE WHEN MONTH(order_date) = 10
                  THEN order_id END) >= 1
   AND COUNT(CASE WHEN MONTH(order_date) = 11
                  THEN order_id END) >= 1;
```

**Approach**
- Count orders separately for October and November using conditional aggregation.
- Group by customer.
- Use `HAVING` to require activity in both months.

## Q18. Products with no delivered orders

**Question:** Find products that have never received a delivered order.

**SQL Solution**
```sql
SELECT product_id, product_name, category
FROM products p
LEFT JOIN orders o
    ON p.product_id = o.product_id
   AND status = 'Delivered'
WHERE order_id IS NULL;
```

**Approach**
- Start with all products.
- Use a `LEFT JOIN` to match delivered orders.
- Keep products without a matching delivered order.

## Q19. Top three highest-spending customers

**Question:** Find the top three customers by delivered spending in November 2026.

**SQL Solution**
```sql
SELECT customer_id,
       SUM(order_amount) AS total_spending
FROM orders
WHERE status = 'Delivered'
  AND YEAR(order_date) = 2026
  AND MONTH(order_date) = 11
GROUP BY customer_id
ORDER BY total_spending DESC
LIMIT 3;
```

**Approach**
- Calculate spending per customer.
- Sort spending in descending order.
- Return the top three customers.

## Q20. Average delivery time by month

**Question:** Calculate the average number of days taken to deliver orders, grouped by month, from October to December 2026.

**SQL Solution**
```sql
SELECT MONTHNAME(order_date) AS month,
       COUNT(order_id) AS total_orders,
       AVG(DATEDIFF(delivered_date, order_date)) AS avg_delivery_days
FROM orders
WHERE status = 'Delivered'
  AND YEAR(order_date) = 2026
  AND MONTH(order_date) IN (10, 11, 12)
GROUP BY month;
```

**Approach**
- Filter delivered orders from October to December.
- Use `DATEDIFF()` to calculate delivery duration.
- Group by month and calculate average delivery time.

## Q21. Customers purchasing the same product more than once

**Question:** Find customer-product combinations where the customer purchased the same product in at least two delivered orders.

**SQL Solution**
```sql
SELECT customer_id,
       product_id,
       COUNT(order_id) AS purchase_count
FROM orders o
JOIN order_items i
    ON o.order_id = i.order_id
WHERE status = 'Delivered'
GROUP BY customer_id, product_id
HAVING purchase_count >= 2;
```

**Approach**
- Join orders with order items.
- Group by customer and product.
- Count purchase orders and keep repeated purchases.

## Q22. Top-selling product in each category

**Question:** Find the product or products with the highest units sold in each category during November 2026.

**SQL Solution**
```sql
WITH cc AS (
    SELECT category,
           p.product_id,
           p.product_name,
           SUM(quantity) AS total_units_sold
    FROM orders o
    JOIN order_items i
        ON o.order_id = i.order_id
    JOIN products p
        ON p.product_id = i.product_id
    WHERE status = 'Delivered'
      AND YEAR(order_date) = 2026
      AND MONTH(order_date) = 11
    GROUP BY category, product_id, product_name
),
bb AS (
    SELECT category,
           product_id,
           product_name,
           total_units_sold,
           DENSE_RANK() OVER (
               PARTITION BY category
               ORDER BY total_units_sold DESC
           ) AS rnk
    FROM cc
)
SELECT category, product_id, product_name, total_units_sold
FROM bb
WHERE rnk = 1;
```

**Approach**
- Calculate units sold per product and category.
- Rank products within each category using `DENSE_RANK()`.
- Keep rank one to include ties.

## Q23. Customers who never returned an order but placed at least one order

**Question:** Find customers who have placed at least one order but have never returned an order.

**SQL Solution**
```sql
WITH cc AS (
    SELECT customer_id, customer_name
    FROM customers c
    LEFT JOIN orders o
        ON c.customer_id = o.customer_id
    WHERE order_id IS NOT NULL
)
SELECT customer_id, customer_name
FROM cc c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id
   AND status = 'Returned'
WHERE order_id IS NULL;
```

**Approach**
- First identify customers who have placed orders.
- Use a `LEFT JOIN` to search for returned orders.
- Keep customers with no matching returned order.

## Q24. Month-over-month revenue growth

**Question:** Calculate monthly delivered revenue and its month-over-month percentage growth for 2026.

**SQL Solution**
```sql
SELECT MONTHNAME(order_date) AS month,
       SUM(order_amount) AS monthly_revenue,
       LAG(SUM(order_amount)) OVER (
           ORDER BY MONTH(order_date) ASC
       ) AS previous_month_revenue,
       (SUM(order_amount) -
        LAG(SUM(order_amount)) OVER (
            ORDER BY MONTH(order_date) ASC
        )) * 100.0 /
        LAG(SUM(order_amount)) OVER (
            ORDER BY MONTH(order_date) ASC
        ) AS growth_percent
FROM orders
WHERE YEAR(order_date) = 2026
  AND status = 'Delivered'
GROUP BY MONTH(order_date)
ORDER BY MONTH(order_date) ASC;
```

**Approach**
- Calculate monthly revenue.
- Use `LAG()` to retrieve the previous month's revenue.
- Calculate the percentage change from the previous month.

## Q25. Customers whose first purchase was in 2026

**Question:** Find customers whose first delivered purchase occurred in 2026.

**SQL Solution**
```sql
WITH cc AS (
    SELECT customer_id,
           order_date AS first_purchase_date,
           DENSE_RANK() OVER (
               PARTITION BY customer_id
               ORDER BY order_date ASC
           ) AS rnk
    FROM orders
    WHERE status = 'Delivered'
)
SELECT customer_id, first_purchase_date
FROM cc
WHERE rnk = 1
  AND YEAR(first_purchase_date) = 2026;
```

**Approach**
- Rank each customer's delivered orders from oldest to newest.
- Keep the earliest order.
- Filter customers whose first purchase was in 2026.

## Q26. Products frequently purchased together

**Question:** Find pairs of different products purchased together in at least 10 distinct delivered orders during 2026.

**SQL Solution**
```sql
SELECT i1.product_id AS product_1,
       i2.product_id AS product_2,
       COUNT(DISTINCT o.order_id) AS orders_together
FROM orders o
JOIN order_items i1
    ON o.order_id = i1.order_id
JOIN order_items i2
    ON i2.order_id = i1.order_id
WHERE status = 'Delivered'
  AND YEAR(order_date) = 2026
  AND i1.product_id < i2.product_id
GROUP BY product_1, product_2
HAVING orders_together >= 10;
```

**Approach**
- Join the order items table to itself using the same order ID.
- Use `product_id < product_id` to avoid duplicate pairs and matching a product with itself.
- Count distinct orders for each product pair.
- Keep pairs purchased together in at least 10 orders.

## Q27. Customers with declining monthly spending

**Question:** Find customers whose delivered spending decreased consecutively from September to October to November 2026.

**SQL Solution**
```sql
SELECT customer_id,
       SUM(CASE WHEN MONTH(order_date) = 9
                THEN order_amount END) AS september_spending,
       SUM(CASE WHEN MONTH(order_date) = 10
                THEN order_amount END) AS october_spending,
       SUM(CASE WHEN MONTH(order_date) = 11
                THEN order_amount END) AS november_spending
FROM orders
WHERE status = 'Delivered'
  AND YEAR(order_date) = 2026
GROUP BY customer_id
HAVING september_spending > october_spending
   AND october_spending > november_spending;
```

**Approach**
- Calculate spending for all three months using conditional aggregation.
- Group by customer.
- Compare the three monthly totals in descending order.

## Q28. Customers ordering in consecutive months

**Question:** Find customers who placed delivered orders in two consecutive months during 2026.

**SQL Solution**
```sql
WITH cc AS (
    SELECT DISTINCT customer_id,
           MONTH(order_date) AS month_1
    FROM orders
    WHERE status = 'Delivered'
      AND YEAR(order_date) = 2026
),
bb AS (
    SELECT customer_id,
           month_1,
           LEAD(month_1) OVER (
               PARTITION BY customer_id
               ORDER BY month_1
           ) AS month_2
    FROM cc
)
SELECT customer_id, month_1, month_2
FROM bb
WHERE month_2 = month_1 + 1;
```

**Approach**
- Get one row per customer per active month.
- Use `LEAD()` to retrieve the next active month.
- Compare the two months to identify consecutive activity.

## Q29. Repeat purchase rate by product category

**Question:** Calculate the percentage of customers who purchased products from a category more than once during 2026.

**SQL Solution**
```sql
WITH cc AS (
    SELECT customer_id,
           category,
           COUNT(DISTINCT order_id) AS customer_orders
    FROM orders o
    JOIN order_items i
        ON o.order_id = i.order_id
    JOIN products p
        ON i.product_id = p.product_id
    WHERE status = 'Delivered'
      AND YEAR(order_date) = 2026
    GROUP BY customer_id, category
),
bb AS (
    SELECT *
    FROM cc
    WHERE customer_orders > 1
)
SELECT cc.category,
       COUNT(DISTINCT cc.customer_id) AS total_customers,
       COUNT(DISTINCT bb.customer_id) AS repeat_customers,
       COUNT(DISTINCT bb.customer_id) * 100.0 /
           COUNT(DISTINCT cc.customer_id) AS repeat_purchase_rate
FROM cc
LEFT JOIN bb
    ON cc.customer_id = bb.customer_id
   AND cc.category = bb.category
GROUP BY cc.category;
```

**Approach**
- Count delivered orders per customer and category.
- Identify repeat customers with more than one order.
- Join repeat customers back to the complete customer-category population.
- Calculate the repeat purchase percentage per category.

## Q30. Orders above average order value

**Question:** Find delivered orders whose order amount was higher than the average delivered order amount in December 2026.

**SQL Solution**
```sql
WITH cc AS (
    SELECT order_id,
           customer_id,
           order_amount,
           AVG(order_amount) OVER () AS avg_amount
    FROM orders
    WHERE status = 'Delivered'
      AND YEAR(order_date) = 2026
      AND MONTH(order_date) = 12
)
SELECT order_id, customer_id, order_amount
FROM cc
WHERE order_amount > avg_amount;
```

**Approach**
- Use a window function to calculate the overall average order amount.
- Retain individual order rows.
- Filter orders above the average.

## Q31. Customers with no December orders but previous orders

**Question:** Find customers who placed at least one delivered order between January and November 2026 but had no delivered order in December 2026.

**SQL Solution**
```sql
WITH cc AS (
    SELECT customer_id, customer_name
    FROM customers c
    JOIN orders o
        ON c.customer_id = o.customer_id
    WHERE status = 'Delivered'
      AND YEAR(order_date) = 2026
      AND MONTH(order_date) BETWEEN 1 AND 11
    GROUP BY customer_id, customer_name
)
SELECT *
FROM cc
LEFT JOIN orders o
    ON cc.customer_id = o.customer_id
   AND status = 'Delivered'
   AND YEAR(order_date) = 2026
   AND MONTH(order_date) = 12
WHERE order_id IS NULL;
```

**Approach**
- First identify customers with delivered orders before December.
- Use a `LEFT JOIN` to search for December orders.
- Keep customers with no matching December order.

## Q32. Average selling price by product

**Question:** Calculate the average order amount and total orders for each product in November 2026.

**SQL Solution**
```sql
SELECT product_id,
       COUNT(order_id) AS total_orders,
       AVG(order_amount) AS avg_selling_price
FROM orders
WHERE status = 'Delivered'
  AND YEAR(order_date) = 2026
  AND MONTH(order_date) = 11
GROUP BY product_id;
```

**Approach**
- Filter delivered orders in November.
- Group by product.
- Calculate order count and average order amount.

## Q33. Customers spending more than ₹10,000

**Question:** Find customers whose total delivered spending exceeded ₹10,000 in January 2026.

**SQL Solution**
```sql
SELECT customer_id,
       SUM(order_amount) AS total_spending
FROM orders
WHERE status = 'Delivered'
  AND YEAR(order_date) = 2026
  AND MONTH(order_date) = 1
GROUP BY customer_id
HAVING total_spending > 10000;
```

**Approach**
- Filter January delivered orders.
- Calculate total spending per customer.
- Keep customers whose spending exceeds ₹10,000.

## Q34. Customers whose latest order value increased

**Question:** Find customers whose latest delivered order amount in 2026 was higher than their previous delivered order amount in 2026.

**SQL Solution**
```sql
WITH cc AS (
    SELECT customer_id,
           order_amount AS latest_amount,
           ROW_NUMBER() OVER (
               PARTITION BY customer_id
               ORDER BY order_date DESC
           ) AS rnk,
           LAG(order_amount) OVER (
               PARTITION BY customer_id
               ORDER BY order_date
           ) AS previous_amount
    FROM orders
    WHERE status = 'Delivered'
      AND YEAR(order_date) = 2026
)
SELECT customer_id, latest_amount, previous_amount
FROM cc
WHERE rnk = 1
  AND latest_amount > previous_amount;
```

**Approach**
- Use `ROW_NUMBER()` to identify each customer's latest order.
- Use `LAG()` to retrieve the previous order amount.
- Compare the latest amount with the previous amount.

## Q35. Products priced above their category average

**Question:** Find products whose price is higher than the average price of products in their category.

**SQL Solution**
```sql
WITH cc AS (
    SELECT product_id,
           product_name,
           category,
           price,
           AVG(price) OVER (
               PARTITION BY category
           ) AS category_avg_price
    FROM products
)
SELECT *
FROM cc
WHERE price > category_avg_price;
```

**Approach**
- Use a window average partitioned by category.
- Keep individual product rows.
- Filter products priced above their category average.

## Q36. Customers ordering in every quarter

**Question:** Find customers who placed at least one delivered order in every quarter of 2026.

**SQL Solution**
```sql
SELECT customer_id,
       COUNT(DISTINCT QUARTER(order_date)) AS active_quarters
FROM orders
WHERE status = 'Delivered'
  AND YEAR(order_date) = 2026
GROUP BY customer_id
HAVING active_quarters = 4;
```

**Approach**
- Filter delivered orders in 2026.
- Extract distinct quarters for each customer.
- Keep customers active in all four quarters.

## Q37. Orders containing products from multiple categories

**Question:** Find delivered orders containing products from at least two different categories in November 2026.

**SQL Solution**
```sql
SELECT order_id,
       customer_id,
       COUNT(DISTINCT category) AS distinct_categories
FROM orders o
JOIN order_items i
    ON o.order_id = i.order_id
JOIN products p
    ON p.product_id = i.product_id
WHERE status = 'Delivered'
  AND YEAR(order_date) = 2026
  AND MONTH(order_date) = 11
GROUP BY order_id, customer_id
HAVING distinct_categories >= 2;
```

**Approach**
- Join orders, order items and products.
- Group by order and customer.
- Count distinct categories in each order.
- Keep orders containing at least two categories.

## Q38. Customers purchasing a product exactly once

**Question:** Find customer-product combinations with exactly one delivered purchase during 2026.

**SQL Solution**
```sql
SELECT customer_id,
       product_id,
       COUNT(product_id) AS purchase_count
FROM orders
WHERE status = 'Delivered'
  AND YEAR(order_date) = 2026
GROUP BY customer_id, product_id
HAVING purchase_count = 1;
```

**Approach**
- Filter delivered orders in 2026.
- Group by customer and product.
- Count purchases and keep combinations with exactly one purchase.

## Q39. Average delivery time by seller

**Question:** Find sellers whose average delivery time exceeded five days in November 2026.

**SQL Solution**
```sql
SELECT seller_id,
       COUNT(order_id) AS total_deliveries,
       AVG(DATEDIFF(delivered_date, order_date)) AS avg_delivery_day
FROM orders o
JOIN deliveries d
    ON o.order_id = d.order_id
WHERE status = 'Delivered'
  AND YEAR(order_date) = 2026
  AND MONTH(order_date) = 11
GROUP BY seller_id
HAVING avg_delivery_day > 5;
```

**Approach**
- Join orders with delivery records.
- Calculate delivery duration using `DATEDIFF()`.
- Group by seller and calculate average delivery time.
- Keep sellers with an average above five days.

## Q40. Monthly revenue contribution by payment method

**Question:** Calculate the revenue contribution percentage of each payment method for every month of 2026.

**SQL Solution**
```sql
SELECT MONTH(order_date) AS month,
       payment_method,
       SUM(order_amount) AS revenue,
       SUM(order_amount) * 100.0 /
       SUM(SUM(order_amount)) OVER (
           PARTITION BY MONTH(order_date)
       ) AS revenue_percent
FROM orders
WHERE status = 'Delivered'
  AND YEAR(order_date) = 2026
GROUP BY month, payment_method;
```

**Approach**
- Calculate revenue for each payment method per month.
- Use a window aggregate to calculate total monthly revenue.
- Divide method-level revenue by monthly revenue.

## Q41. Customers returning a previously purchased product within 30 days *

**Question:** Identify customers who returned a product within 30 days of purchasing that same product during 2026.

**SQL Solution**
```sql
WITH cc AS (
    SELECT customer_id,
           product_id,
           o.order_id AS purchase_order_id,
           o.order_date AS purchase_date
    FROM orders o
    JOIN order_items i
        ON o.order_id = i.order_id
    WHERE status = 'Delivered'
      AND YEAR(order_date) = 2026
)
SELECT cc.customer_id,
       cc.product_id,
       cc.purchase_order_id,
       o.order_id AS return_order_id
FROM cc
JOIN orders o
    ON cc.customer_id = o.customer_id
   AND cc.purchase_order_id != o.order_id
   AND o.status = 'Returned'
JOIN order_items i
    ON o.order_id = i.order_id
   AND cc.product_id = i.product_id
WHERE o.order_date > cc.purchase_date
  AND o.order_date <= DATE_ADD(
      cc.purchase_date, INTERVAL 30 DAY
  );
```

**Approach**
- First identify delivered customer-product purchases.
- Match them with later returned orders from the same customer.
- Match the same product in the return order.
- Check whether the return occurred within 30 days.

## Q42. Customers with orders but no successful payments

**Question:** Find customers who placed orders in 2026 but never completed a successful payment. Return customer ID and total orders.

**SQL Solution**
```sql
WITH cc AS (
    SELECT customer_id,
           COUNT(order_id) AS total_orders
    FROM orders
    WHERE YEAR(order_date) = 2026
    GROUP BY customer_id
),
bb AS (
    SELECT DISTINCT customer_id
    FROM orders o
    JOIN payments p
        ON o.order_id = p.order_id
    WHERE status = 'Successful'
      AND YEAR(order_date) = 2026
)
SELECT cc.customer_id, cc.total_orders
FROM cc
LEFT JOIN bb
    ON cc.customer_id = bb.customer_id
WHERE bb.customer_id IS NULL;
```

**Approach**
- Count orders per customer.
- Identify customers with at least one successful payment.
- Use a `LEFT JOIN` to exclude customers who appear in the successful-payment list.

## Q43. Order cancellation rate by sales channel

**Question:** Calculate the cancellation rate for each sales channel from October to December 2026.

**SQL Solution**
```sql
SELECT sales_channel,
       COUNT(order_id) AS total_orders,
       COUNT(CASE WHEN status = 'Cancelled'
                  THEN order_id END) AS cancelled_orders,
       COUNT(CASE WHEN status = 'Cancelled'
                  THEN order_id END) * 100.0 /
           COUNT(order_id) AS cancellation_rate
FROM orders
WHERE YEAR(order_date) = 2026
  AND MONTH(order_date) IN (10, 11, 12)
GROUP BY sales_channel;
```

**Approach**
- Group orders by sales channel.
- Use conditional aggregation to count cancelled orders.
- Divide cancelled orders by total orders to calculate the rate.

## Q44. Customers purchasing from at least three sellers

**Question:** Find customers who purchased from at least three distinct sellers through delivered orders in November 2026.

**SQL Solution**
```sql
SELECT customer_id,
       COUNT(DISTINCT seller_id) AS distinct_sellers
FROM orders o
JOIN order_items i
    ON o.order_id = i.order_id
WHERE status = 'Delivered'
  AND YEAR(order_date) = 2026
  AND MONTH(order_date) = 11
GROUP BY customer_id
HAVING distinct_sellers >= 3;
```

**Approach**
- Join orders with order items to get seller information.
- Group by customer.
- Count distinct sellers.
- Keep customers who purchased from at least three sellers.

## Q45. Monthly repeat customer rate

**Question:** Calculate the percentage of customers who placed more than one delivered order in each month of November and December 2026.

**SQL Solution**
```sql
WITH cc AS (
    SELECT customer_id,
           MONTH(order_date) AS month,
           COUNT(order_id) AS total_orders
    FROM orders
    WHERE status = 'Delivered'
      AND YEAR(order_date) = 2026
      AND MONTH(order_date) IN (11, 12)
    GROUP BY customer_id, month
    HAVING total_orders > 1
)
SELECT MONTH(o.order_date),
       COUNT(DISTINCT o.customer_id) AS total_customers,
       COUNT(DISTINCT cc.customer_id) AS repeat_customers,
       COUNT(DISTINCT cc.customer_id) * 100.0 /
           COUNT(DISTINCT o.customer_id) AS repeat_customer_rate
FROM orders o
LEFT JOIN cc
    ON cc.month = MONTH(o.order_date)
   AND o.customer_id = cc.customer_id
WHERE status = 'Delivered'
  AND YEAR(order_date) = 2026
  AND MONTH(order_date) IN (11, 12)
GROUP BY MONTH(o.order_date);
```

**Approach**
- Calculate delivered order count per customer per month.
- Keep customers with more than one order.
- Use all customers with delivered orders as the base population.
- Left join repeat customers using customer ID and month.
- Calculate repeat customer percentage.

## Q46. Revenue by product category

**Question:** Calculate total units sold and revenue for each product category in November 2026.

**SQL Solution**
```sql
SELECT category,
       SUM(quantity) AS total_units_sold,
       SUM(quantity * selling_price) AS total_revenue
FROM orders o
JOIN order_items i
    ON o.order_id = i.order_id
JOIN products p
    ON p.product_id = i.product_id
WHERE status = 'Delivered'
  AND YEAR(order_date) = 2026
  AND MONTH(order_date) = 11
GROUP BY category;
```

**Approach**
- Join orders with order items using order ID.
- Join products using product ID to retrieve category.
- Calculate units sold using `SUM(quantity)`.
- Calculate revenue using quantity multiplied by per-unit selling price.
- Group by category.

## Q47. Highest-spending customer in each city

**Question:** Find the highest-spending customer in each city based on delivered order value in December 2026. Include all customers tied for the highest spending.

**SQL Solution**
```sql
WITH cc AS (
    SELECT city,
           customer_id,
           customer_name,
           SUM(order_amount) AS total_spending,
           RANK() OVER (
               PARTITION BY city
               ORDER BY SUM(order_amount) DESC
           ) AS rnk
    FROM customers c
    JOIN orders o
        ON c.customer_id = o.customer_id
    WHERE status = 'Delivered'
      AND YEAR(order_date) = 2026
      AND MONTH(order_date) = 12
    GROUP BY city, customer_id, customer_name
)
SELECT city, customer_id, customer_name, total_spending
FROM cc
WHERE rnk = 1;
```

**Approach**
- Calculate total spending per customer.
- Partition customers by city.
- Rank customers by spending within each city.
- Keep rank one, including ties.

## Q48. Products with declining sales

**Question:** Identify products whose delivered units sold decreased from October to November 2026.

**SQL Solution**
```sql
SELECT product_id,
       product_name,
       SUM(CASE WHEN MONTH(order_date) = 10
                THEN quantity END) AS october_units,
       SUM(CASE WHEN MONTH(order_date) = 11
                THEN quantity END) AS november_units
FROM orders o
JOIN order_items i
    ON o.order_id = i.order_id
JOIN products p
    ON i.product_id = p.product_id
WHERE YEAR(order_date) = 2026
  AND status = 'Delivered'
GROUP BY product_id, product_name
HAVING SUM(CASE WHEN MONTH(order_date) = 10
                THEN quantity END)
     > SUM(CASE WHEN MONTH(order_date) = 11
                THEN quantity END);
```

**Approach**
- Join orders, order items and products.
- Use conditional aggregation to calculate units sold in October and November.
- Group by product.
- Keep products with higher October sales than November sales.

## Q49. Average order value by sales channel

**Question:** Calculate the total delivered orders and average order value for each sales channel in November 2026.

**SQL Solution**
```sql
SELECT sales_channel,
       COUNT(order_id) AS total_order,
       AVG(order_amount) AS avg_order_amount
FROM orders
WHERE status = 'Delivered'
  AND YEAR(order_date) = 2026
  AND MONTH(order_date) = 11
GROUP BY sales_channel;
```

**Approach**
- Filter delivered orders in November 2026.
- Group by sales channel.
- Calculate total orders using `COUNT()`.
- Calculate average order value using `AVG()`.

## Q50. Customers purchasing in both October and November

**Question:** Find customers who placed at least one delivered order in both October and November 2026. Return their order counts for both months.

**SQL Solution**
```sql
SELECT customer_id,
       COUNT(CASE WHEN MONTH(order_date) = 10
                  THEN order_id END) AS october_orders,
       COUNT(CASE WHEN MONTH(order_date) = 11
                  THEN order_id END) AS november_orders
FROM orders
WHERE status = 'Delivered'
  AND YEAR(order_date) = 2026
GROUP BY customer_id
HAVING COUNT(CASE WHEN MONTH(order_date) = 10
                  THEN order_id END) >= 1
   AND COUNT(CASE WHEN MONTH(order_date) = 11
                  THEN order_id END) >= 1;
```

**Approach**
- Use conditional aggregation to count orders for both months.
- Group by customer.
- Use `HAVING` to retain customers with activity in both months.

---

*Note: Q41 was completed with substantial assistance. Some earlier queries have been reconstructed from the available practice history rather than copied verbatim.*
