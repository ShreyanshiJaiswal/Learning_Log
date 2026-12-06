
# Claude SQL Practice – Fintech

## About This Practice

A collection of 100 SQL practice questions that I solved using Claude Chat.

I chose Claude because it made practising SQL easier as a beginner. I could write queries, receive instant feedback, understand my mistakes, improve my approach, and move on to the next question without making the learning process complicated.

This repository documents my SQL practice journey, including the questions, queries, approaches, mistakes, and key learnings.

**Topics Covered:** Aggregations, Joins, Self Joins, CTEs, Subqueries, Window Functions, Date Functions, Conditional Aggregations, Ranking, Retention, and Transaction Analytics.

**Note:** Questions marked with `*` indicate that the final query was written with assistance.

---

## Fintech SQL Practice Questions

### Q1. Success Rate and Month-over-Month Change by Payment Method *

**SQL Solution:**

```sql
WITH monthly AS (
    SELECT
        MONTH(txn_timestamp) AS month,
        payment_method,
        COUNT(CASE WHEN status='SUCCESS' THEN 1 END)*100.0/COUNT(*) AS success_rate
    FROM transactions
    WHERE YEAR(txn_timestamp)=2025
    GROUP BY MONTH(txn_timestamp), payment_method
)
SELECT
    month,
    payment_method,
    success_rate,
    LAG(success_rate) OVER (PARTITION BY payment_method ORDER BY month) AS prev_month_rate,
    success_rate - LAG(success_rate) OVER (PARTITION BY payment_method ORDER BY month) AS change_in_points
FROM monthly;
```

**Approach:**
- Rate = successful transactions / all transactions × 100, per month and payment method.
- Keep rates in a CTE, then use `LAG()` per payment method.
- Change = current month's rate minus previous month's rate.

---

### Q2. Count and Total Amount of Successful Transactions in 2025

**SQL Solution:**

```sql
SELECT
    COUNT(*),
    SUM(amount)
FROM transactions
WHERE status='Success'
AND YEAR(txn_timestamp)=2025;
```

**Approach:**
- Filter using `WHERE`.
- No `GROUP BY` is required because the expected output is one row.

---

### Q3. Count and Average Amount per Payment Method, Highest Average First

**SQL Solution:**

```sql
SELECT
    payment_method,
    COUNT(*),
    AVG(amount)
FROM transactions
WHERE YEAR(txn_timestamp)=2025
AND status='Success'
GROUP BY payment_method
ORDER BY AVG(amount) DESC;
```

**Approach:**
- Group by payment method.
- Sort by average transaction amount in descending order.

---

### Q4. Distinct Verified-KYC Users with a Successful Transaction in 2025

**SQL Solution:**

```sql
SELECT
    COUNT(DISTINCT t.user_id) AS distinct_user
FROM users u
JOIN transactions t
    ON u.user_id=t.user_id
WHERE YEAR(txn_timestamp)=2025
AND kyc_status='Verified'
AND status='Success';
```

**Approach:**
- Inner join keeps users who have transactions.
- Use `COUNT(DISTINCT)` so each user is counted only once.

---

### Q5. 2025 Signups Who Never Made a Successful Transaction (Name, Last 4 Phone Digits)

**SQL Solution:**

```sql
SELECT
    full_name,
    RIGHT(phone_number,4) AS last_4_digits
FROM users u
LEFT JOIN transactions t
    ON u.user_id=t.user_id
    AND status='Success'
WHERE YEAR(signup_date)=2025
AND txn_id IS NULL;
```

**Approach:**
- For a "never did X" scenario, use `LEFT JOIN` with the success condition in `ON`.
- Keep rows where nothing matched using `IS NULL`.
- Use `RIGHT()` to extract the last four phone digits.

---

### Q6. First Successful Transaction Date per User

**SQL Solution:**

```sql
SELECT
    user_id,
    MIN(DATE(txn_timestamp)) AS first_success_date
FROM transactions
WHERE status='Success'
GROUP BY user_id;
```

**Approach:**
- Filter successful transactions.
- Group by user.
- Use `MIN()` to identify the first transaction date.

---

### Q7. Days from Each 2025 Signup to 31 December

**SQL Solution:**

```sql
SELECT
    full_name,
    DATEDIFF('2025-12-31', signup_date) AS days_since_signup
FROM users
WHERE YEAR(signup_date)=2025;
```

**Approach:**
- `DATEDIFF(later date, earlier date)` calculates the difference in days.
- Write dates in `YYYY-MM-DD` format.

---

### Q8. Days from Signup to First Successful Transaction

**SQL Solution:**

```sql
SELECT
    full_name,
    DATEDIFF(MIN(DATE(txn_timestamp)), signup_date) AS days_to_first_txn
FROM users u
JOIN transactions t
    ON u.user_id=t.user_id
    AND t.status='Success'
WHERE YEAR(signup_date)=2025
GROUP BY u.user_id, full_name, signup_date;
```

**Approach:**
- Join with the success condition in `ON`.
- Calculate the minimum transaction date per user.
- Use `DATEDIFF()` to calculate the days between signup and first successful transaction.

---

### Q9. Months of 2025 with More Than 1,000 Successful Transactions

**SQL Solution:**

```sql
SELECT
    MONTH(txn_timestamp) AS month,
    COUNT(txn_id) AS successful_txns
FROM transactions
WHERE YEAR(txn_timestamp)=2025
AND status='Success'
GROUP BY MONTH(txn_timestamp)
HAVING COUNT(txn_id)>1000;
```

**Approach:**
- Group transactions by month.
- Use `HAVING` to filter groups based on transaction count.

---

### Q10. Users with More Than 5 Successful Transactions on the Same Day

**SQL Solution:**

```sql
SELECT
    user_id,
    DATE(txn_timestamp) AS txn_date,
    COUNT(txn_id) AS txn_count
FROM transactions
WHERE status='Success'
GROUP BY user_id, DATE(txn_timestamp)
HAVING COUNT(txn_id)>5;
```

**Approach:**
- Group by user and transaction date together.
- Use `HAVING` to filter users with more than five transactions on the same day.

---

### Q11. Top 3 UPI Handles by Number of Users

**SQL Solution:**

```sql
SELECT
    SUBSTRING_INDEX(upi_id,'@',-1) AS handle,
    COUNT(user_id) AS user_count
FROM users
GROUP BY handle
ORDER BY COUNT(user_id) DESC
LIMIT 3;
```

**Approach:**
- Extract the text after `@` to identify the UPI handle.
- Group users by handle.
- Sort in descending order and retrieve the top three.

---

### Q12. Top 2 Spenders per Payment Method

**SQL Solution:**

```sql
WITH cc AS (
    SELECT
        payment_method,
        user_id,
        SUM(amount) AS total_spent,
        ROW_NUMBER() OVER (
            PARTITION BY payment_method
            ORDER BY SUM(amount) DESC
        ) AS rnk
    FROM transactions
    WHERE status='Success'
    GROUP BY payment_method, user_id
)
SELECT
    payment_method,
    user_id,
    total_spent
FROM cc
WHERE rnk IN (1,2);
```

**Approach:**
- Calculate total spending per user and payment method in the first layer.
- Use `ROW_NUMBER()` to rank users.
- Ranking restarts for each payment method using `PARTITION BY`.
- The second layer keeps rank 1 and 2.

---

### Q13. Users Spending Above the Average User

**SQL Solution:**

```sql
WITH cc AS (
    SELECT
        user_id,
        SUM(amount) AS total_spend
    FROM transactions
    WHERE status='Success'
    GROUP BY user_id
)
SELECT
    user_id,
    total_spend
FROM cc
WHERE total_spend > (
    SELECT AVG(total_spend)
    FROM cc
);
```

**Approach:**
- Calculate total spending per user first.
- Calculate the average of those user-level totals using a subquery.
- Retrieve users whose spending is above the average.

---

### Q14. High / Medium / Low Spend Segments

**SQL Solution:**

```sql
WITH cc AS (
    SELECT
        user_id,
        SUM(amount) AS total_spend
    FROM transactions
    WHERE status='Success'
    GROUP BY user_id
)
SELECT
    COUNT(*) AS user_count,
    CASE
        WHEN total_spend>=100000 THEN 'high'
        WHEN total_spend>=20000 THEN 'medium'
        ELSE 'low'
    END AS segment
FROM cc
GROUP BY segment;
```

**Approach:**
- Layer 1: Calculate total spending per user.
- Layer 2: Use one `CASE` statement to assign the segment.
- Group by the calculated segment to count users.

---

### Q15. Monthly Total and Running Total *

**SQL Solution:**

```sql
WITH monthly AS (
    SELECT
        MONTH(txn_timestamp) AS month,
        SUM(amount) AS monthly_amount
    FROM transactions
    WHERE status='SUCCESS'
    AND YEAR(txn_timestamp)=2025
    GROUP BY MONTH(txn_timestamp)
)
SELECT
    month,
    monthly_amount,
    SUM(monthly_amount) OVER (ORDER BY month) AS running_total
FROM monthly
ORDER BY month;
```

**Approach:**
- Calculate monthly totals first.
- Use `SUM() OVER (ORDER BY month)` to calculate the running total.
- Each month's amount gets added to the cumulative amount of previous months.

---

### Q16. Daily Successful Transaction Count and Running Total for December

**SQL Solution:**

```sql
WITH cc AS (
    SELECT
        DATE(txn_timestamp) AS txn_date,
        COUNT(txn_id) AS daily_txns
    FROM transactions
    WHERE YEAR(txn_timestamp)=2025
    AND status='Success'
    AND MONTH(txn_timestamp)=12
    GROUP BY DATE(txn_timestamp)
)
SELECT
    txn_date,
    daily_txns,
    SUM(daily_txns) OVER (ORDER BY txn_date) AS running_total
FROM cc;
```

**Approach:**
- Layer 1: Calculate transaction count per day.
- Layer 2: Calculate the running sum of those daily counts using a window function.

---

### Q17. Monthly Count, Previous Month's Count and Percentage Change

**SQL Solution:**

```sql
WITH cc AS (
    SELECT
        MONTH(txn_timestamp) AS month,
        COUNT(*) AS txn_count
    FROM transactions
    WHERE YEAR(txn_timestamp)=2025
    AND status='Success'
    GROUP BY MONTH(txn_timestamp)
),
bb AS (
    SELECT
        month,
        txn_count,
        LAG(txn_count) OVER (ORDER BY month) AS prev_month_count
    FROM cc
)
SELECT
    month,
    txn_count,
    prev_month_count,
    (txn_count-prev_month_count)*100.0/prev_month_count AS pct_change
FROM bb;
```

**Approach:**
- Use `LAG()` with `ORDER BY month` to retrieve the previous month's count.
- No `PARTITION BY` is required because all months belong to one list.
- Percentage change = (current count - previous count) × 100 / previous count.

---

### Q18. 7-Day Activation Rate for 2025 Signups

**SQL Solution:**

```sql
WITH cc AS (
    SELECT
        COUNT(DISTINCT u.user_id) AS total_users,
        COUNT(DISTINCT CASE
            WHEN t.status='Success'
            AND DATE(txn_timestamp) BETWEEN signup_date
            AND DATE_ADD(signup_date, INTERVAL 7 DAY)
            THEN t.user_id
        END) AS activated_users
    FROM users u
    LEFT JOIN transactions t
        ON u.user_id=t.user_id
    WHERE YEAR(u.signup_date)=2025
)
SELECT
    total_users,
    activated_users,
    activated_users*100.0/total_users AS activation_rate
FROM cc;
```

**Approach:**
- Start from the users table so everyone is included in the total.
- Count distinct users with a successful transaction within seven days of signup.
- Use `DATE_ADD()` to calculate the seven-day activation window.
- Divide activated users by total users to calculate the activation rate.

---

### Q19. Recovered Payments (Failed, Then Success Within 10 Minutes)

**SQL Solution:**

```sql
WITH cc AS (
    SELECT
        user_id,
        status,
        txn_id,
        txn_timestamp AS failed_time,
        LEAD(txn_timestamp) OVER (
            PARTITION BY user_id
            ORDER BY txn_timestamp
        ) AS next_txn_time,
        LEAD(status) OVER (
            PARTITION BY user_id
            ORDER BY txn_timestamp
        ) AS next_status
    FROM transactions
)
SELECT
    user_id,
    txn_id AS failed_txn_id,
    failed_time,
    next_txn_time
FROM cc
WHERE status='Failed'
AND next_status='Success'
AND next_txn_time BETWEEN failed_time
AND DATE_ADD(failed_time, INTERVAL 10 MINUTE);
```

**Approach:**
- Use `LEAD()` to bring the next transaction's timestamp and status onto the current row.
- Do not filter failed transactions before applying `LEAD()`.
- The second layer checks whether the current transaction failed, the next transaction succeeded, and the time difference was within 10 minutes.

---

### Q20. Transactions Above the Overall Average Successful Amount

**SQL Solution:**

```sql
SELECT
    txn_id,
    user_id,
    amount
FROM transactions
WHERE status='Success'
AND amount > (
    SELECT AVG(amount)
    FROM transactions
    WHERE status='Success'
);
```

**Approach:**
- Use a subquery to calculate the average successful transaction amount.
- Filter successful transactions whose amount is greater than this average.
- Apply the success filter inside the subquery as well.

---

### Q21. Each User with the Name of Who Referred Them (Self Join)

**SQL Solution:**

```sql
SELECT
    u2.full_name AS user_name,
    u1.full_name AS referrer_name
FROM users u2
LEFT JOIN users u1
    ON u1.user_id=u2.referred_by;
```

**Approach:**
- Use the same table twice: one copy represents the user and the other represents the referrer.
- Match `referred_by` with the referrer's `user_id`.
- Use `LEFT JOIN` to retain users who were not referred by anyone.

---

### Q22. Weekday vs Weekend Transaction Count and Amount

**SQL Solution:**

```sql
SELECT
    CASE
        WHEN DAYNAME(txn_timestamp)='Saturday'
        OR DAYNAME(txn_timestamp)='Sunday'
        THEN 'Weekend'
        ELSE 'Weekday'
    END AS day_type,
    COUNT(txn_id) AS txn_count,
    SUM(amount) AS total_amount
FROM transactions
WHERE YEAR(txn_timestamp)=2025
AND status='Success'
GROUP BY day_type;
```

**Approach:**
- Use `CASE` to create a weekday/weekend label for each transaction.
- Group by the calculated label.
- Calculate transaction count and total amount for each group.

---

### Q23. Users and Total Successful Amount per KYC Status, Zero Included *

**SQL Solution:**

```sql
SELECT
    u.kyc_status,
    COUNT(DISTINCT u.user_id) AS user_count,
    COALESCE(
        SUM(CASE WHEN t.status='SUCCESS' THEN t.amount END),
        0
    ) AS total_amount
FROM users u
LEFT JOIN transactions t
    ON u.user_id=t.user_id
GROUP BY u.kyc_status;
```

**Approach:**
- Use `LEFT JOIN` to retain users with no transactions.
- Use `COUNT(DISTINCT)` to count users.
- Use `COALESCE()` to convert an empty sum into zero.

---

### Q24. Phone Numbers Shared by More Than One User

**SQL Solution:**

```sql
SELECT
    RIGHT(phone_number,10) AS phone_10,
    COUNT(*) AS users_sharing
FROM users
GROUP BY RIGHT(phone_number,10)
HAVING COUNT(*)>1;
```

**Approach:**
- Use `RIGHT()` to make different phone number formats look the same by extracting the last ten digits.
- Group by the extracted phone number.
- Use `HAVING COUNT(*) > 1` to identify shared phone numbers.

---

### Q25. Users with a Successful Transaction but Never a Failure

**SQL Solution:**

```sql
WITH cc AS (
    SELECT DISTINCT user_id
    FROM transactions
    WHERE status='Success'
)
SELECT
    u.user_id
FROM cc u
LEFT JOIN transactions t
    ON u.user_id=t.user_id
    AND status='Failed'
WHERE txn_id IS NULL;
```

**Approach:**
- First identify users with at least one successful transaction.
- Look for a failed transaction using `LEFT JOIN`.
- Keep users where no failed transaction was found using `IS NULL`.

---

### Q26. Users with Failures but Never a Successful Transaction

**SQL Solution:**

```sql
WITH cc AS (
    SELECT DISTINCT user_id
    FROM transactions
    WHERE status='Failed'
)
SELECT
    u.user_id
FROM cc u
LEFT JOIN transactions t
    ON u.user_id=t.user_id
    AND status='Success'
WHERE txn_id IS NULL;
```

**Approach:**
- First identify users with at least one failed transaction.
- Use `LEFT JOIN` to look for successful transactions.
- Keep users where no successful transaction was found.
- This follows the same pattern as Q25, with the roles reversed.

---

### Q27. Pairs of Users Who Signed Up on the Same Date (Self Join)

**SQL Solution:**

```sql
SELECT
    u1.full_name AS user_1,
    u2.full_name AS user_2,
    u1.signup_date
FROM users u1
JOIN users u2
    ON u1.user_id>u2.user_id
    AND u1.signup_date=u2.signup_date;
```

**Approach:**
- Join the users table with itself using the same signup date.
- Use `u1.user_id > u2.user_id` to show each pair only once and skip self-pairs.

---

### Q28. Churn: Last Successful Transaction More Than 30 Days Before 31 December

**SQL Solution:**

```sql
SELECT
    user_id,
    MAX(DATE(txn_timestamp)) AS last_success_date,
    DATEDIFF(
        '2025-12-31',
        MAX(DATE(txn_timestamp))
    ) AS days_inactive
FROM transactions
WHERE status='Success'
GROUP BY user_id
HAVING days_inactive>30;
```

**Approach:**
- Use `MAX()` to identify the last successful transaction date per user.
- Use `DATEDIFF()` to calculate the number of inactive days from the reference date.
- Use `HAVING` to filter users with more than 30 inactive days.

---

### Q29. Second Highest Successful Transaction Amount

**SQL Solution:**

```sql
SELECT DISTINCT
    amount AS second_highest_amount
FROM transactions
WHERE status='Success'
ORDER BY amount DESC
LIMIT 1 OFFSET 1;
```

**Approach:**
- Use `DISTINCT` so ties do not count twice.
- Sort amounts in descending order.
- Use `OFFSET 1` to skip the highest amount and retrieve the second-highest distinct amount.

---

### Q30. Largest Successful Transaction per User

**SQL Solution:**

```sql
WITH cc AS (
    SELECT
        user_id,
        txn_id,
        amount,
        ROW_NUMBER() OVER (
            PARTITION BY user_id
            ORDER BY amount DESC
        ) AS rnk
    FROM transactions
    WHERE status='Success'
)
SELECT
    user_id,
    txn_id,
    amount
FROM cc
WHERE rnk=1;
```

**Approach:**
- Number each user's successful transactions starting with the highest amount.
- Use `PARTITION BY user_id` to restart the ranking for every user.
- Keep rank 1 in the outer query.

---
## Questions 31–60

### 31. Names of users with a successful txn above 50,000

**SQL Query**
```sql
SELECT full_name
FROM users u
JOIN transactions t ON u.user_id=t.user_id
WHERE status='Success' AND amount>50000
GROUP BY u.user_id, full_name;
```

**Approach**
- Row conditions go in WHERE, not HAVING
- GROUP BY gives one row per user

---

### 32. Top 3 distinct amounts, ties kept

**SQL Query**
```sql
WITH cc AS (
    SELECT txn_id, amount,
           DENSE_RANK() OVER (ORDER BY amount DESC) AS rnk
    FROM transactions
    WHERE status='Success'
)
SELECT txn_id, amount
FROM cc
WHERE rnk<=3
ORDER BY rnk;
```

**Approach**
- DENSE_RANK gives tied amounts the same rank
- No gaps, so rank <= 3 means 3 distinct amounts

---

### 33. Users who had a successful txn or a refund (UNION)

**SQL Query**
```sql
(SELECT user_id
 FROM transactions
 WHERE status='Success')
UNION
(SELECT user_id
 FROM refunds);
```

**Approach**
- UNION stacks two lists
- UNION removes duplicates (UNION ALL would not)

---

### 34. Users with a successful UPI txn but never a successful CARD txn

**SQL Query**
```sql
WITH cc AS (
    SELECT user_id
    FROM transactions
    WHERE status='Success' AND payment_method='UPI'
)
SELECT DISTINCT cc.user_id
FROM cc
LEFT JOIN transactions t
    ON cc.user_id=t.user_id
    AND status='Success'
    AND payment_method='Card'
WHERE t.txn_id IS NULL;
```

**Approach**
- UPI users on the left
- Search for a successful card txn in the ON
- Keep where nothing was found; DISTINCT

---

### 35. Retention: January first-timers who came back in February *

**SQL Query**
```sql
WITH cc AS (
    SELECT user_id, MIN(DATE(txn_timestamp)) AS first_date
    FROM transactions
    WHERE status='Success'
    GROUP BY user_id
    HAVING MIN(DATE(txn_timestamp)) BETWEEN '2025-01-01' AND '2025-01-31'
),
bb AS (
    SELECT user_id
    FROM transactions
    WHERE status='Success'
      AND DATE(txn_timestamp) BETWEEN '2025-02-01' AND '2025-02-28'
    GROUP BY user_id
)
SELECT COUNT(cc.user_id) AS jan_users,
       COUNT(bb.user_id) AS retained_in_feb,
       COUNT(bb.user_id)*100.0/COUNT(cc.user_id) AS retention_rate
FROM cc
LEFT JOIN bb ON cc.user_id=bb.user_id;
```

**Approach**
- cc: users whose first success was in January
- bb: users with a success in February
- LEFT JOIN keeps those who did not return; count matches

---

### 36. Top 5 spenders

**SQL Query**
```sql
SELECT user_id, SUM(amount) AS total_spent
FROM transactions
WHERE status='Success'
GROUP BY user_id
ORDER BY SUM(amount) DESC
LIMIT 5;
```

**Approach**
- Total per user, sort desc, LIMIT 5

---

### 37. New signups per month of 2025

**SQL Query**
```sql
SELECT MONTH(signup_date) AS month,
       COUNT(user_id) AS new_users
FROM users
WHERE YEAR(signup_date)=2025
GROUP BY MONTH(signup_date)
ORDER BY MONTH(signup_date);
```

**Approach**
- Group by month of signup
- Count users

---

### 38. Failed txns per payment method

**SQL Query**
```sql
SELECT payment_method, COUNT(txn_id) AS failed_txn
FROM transactions
WHERE status='Failed'
GROUP BY payment_method;
```

**Approach**
- Filter failed, group by method

---

### 39. Each user's successful txn count, zero included

**SQL Query**
```sql
SELECT full_name, COUNT(txn_id) AS successful_txns
FROM users u
LEFT JOIN transactions t
    ON u.user_id=t.user_id
    AND status='Success'
GROUP BY u.user_id, full_name;
```

**Approach**
- Success check in ON so users with none stay
- COUNT(txn_id) gives 0 for no match

---

### 40. Users active in 3 or more months of 2025

**SQL Query**
```sql
WITH cc AS (
    SELECT user_id, MONTH(txn_timestamp) AS month
    FROM transactions
    WHERE status='Success' AND YEAR(txn_timestamp)=2025
    GROUP BY user_id, MONTH(txn_timestamp)
)
SELECT user_id, COUNT(month) AS active_months
FROM cc
GROUP BY user_id
HAVING COUNT(month)>=3;
```

**Approach**
- Layer 1: one row per user and month
- Layer 2: count months per user, HAVING >= 3

---

### 41. Names of users with at least one failed txn

**SQL Query**
```sql
SELECT full_name
FROM users u
JOIN transactions t ON u.user_id=t.user_id
WHERE status='Failed'
GROUP BY u.user_id, full_name;
```

**Approach**
- Inner join + failed filter
- GROUP BY for one row per user

---

### 42. Each successful txn with its user's total

**SQL Query**
```sql
SELECT txn_id, user_id, amount,
       SUM(amount) OVER (PARTITION BY user_id) AS user_total
FROM transactions
WHERE status='Success';
```

**Approach**
- Window SUM keeps every row
- PARTITION BY user gives each user's total

---

### 43. First date, last date and days between per user

**SQL Query**
```sql
SELECT user_id,
       MIN(DATE(txn_timestamp)) AS first_date,
       MAX(DATE(txn_timestamp)) AS last_date,
       DATEDIFF(MAX(DATE(txn_timestamp)), MIN(DATE(txn_timestamp))) AS days_between
FROM transactions
WHERE status='Success'
GROUP BY user_id;
```

**Approach**
- MIN and MAX of the date
- DATEDIFF(max, min)

---

### 44. Successful txns of pending-KYC users

**SQL Query**
```sql
SELECT txn_id, t.user_id, amount
FROM users u
JOIN transactions t
    ON u.user_id=t.user_id
    AND status='Success'
WHERE kyc_status='Pending';
```

**Approach**
- Join on user, success check in ON
- KYC filter in WHERE

---

### 45. Users with no transactions at all

**SQL Query**
```sql
SELECT full_name
FROM users u
LEFT JOIN transactions t ON u.user_id=t.user_id
WHERE txn_id IS NULL;
```

**Approach**
- Start from users
- Keep rows with nothing matched

---

### 46. Successful txns per hour of the day, busiest first

**SQL Query**
```sql
SELECT HOUR(txn_timestamp) AS hour_of_day,
       COUNT(txn_id) AS txn_count
FROM transactions
WHERE status='Success'
GROUP BY HOUR(txn_timestamp)
ORDER BY COUNT(txn_id) DESC;
```

**Approach**
- Group by HOUR()
- Sort by the count

---

### 47. Users and % share per KYC status

**SQL Query**
```sql
SELECT kyc_status,
       COUNT(user_id) AS user_count,
       COUNT(user_id)*100.0/(SELECT COUNT(user_id) FROM users) AS pct_of_users
FROM users
GROUP BY kyc_status;
```

**Approach**
- Group count over the overall count
- Subquery gives the whole as one number

---

### 48. Repeat rate (users with more than one successful txn)

**SQL Query**
```sql
WITH cc AS (
    SELECT user_id, COUNT(txn_id) AS txn_count
    FROM transactions
    WHERE status='Success'
    GROUP BY user_id
)
SELECT COUNT(txn_count) AS users_with_txn,
       COUNT(CASE WHEN txn_count>1 THEN 1 END) AS repeat_users,
       COUNT(CASE WHEN txn_count>1 THEN 1 END)*100.0/COUNT(txn_count) AS repeat_rate
FROM cc;
```

**Approach**
- Layer 1: count per user
- Layer 2: all users, repeat users, divide

---

### 49. New customers per month (month of first successful txn)

**SQL Query**
```sql
WITH first_month_txn AS (
    SELECT user_id,
           DATE_FORMAT(MIN(txn_timestamp),'%Y-%m') AS first_txn_month
    FROM transactions
    WHERE status='Success'
    GROUP BY user_id
)
SELECT first_txn_month, COUNT(*) AS new_customers
FROM first_month_txn
GROUP BY first_txn_month
ORDER BY first_txn_month;
```

**Approach**
- Layer 1: first month per user
- Layer 2: count users per month

---

### 50. Peak month per payment method

**SQL Query**
```sql
WITH cc AS (
    SELECT payment_method,
           MONTH(txn_timestamp) AS month,
           SUM(amount) AS total_spent
    FROM transactions
    WHERE status='Success' AND YEAR(txn_timestamp)=2025
    GROUP BY payment_method, MONTH(txn_timestamp)
),
bb AS (
    SELECT payment_method, month, total_spent,
           ROW_NUMBER() OVER (
               PARTITION BY payment_method
               ORDER BY total_spent DESC
           ) AS rnk
    FROM cc
)
SELECT payment_method, month, total_spent
FROM bb
WHERE rnk=1;
```

**Approach**
- Layer 1: amount per method and month
- Layer 2: rank months within each method
- Keep rank 1

---

### 51. Users whose December spend is above November spend *

**SQL Query**
```sql
WITH cc AS (
    SELECT user_id,
           COALESCE(SUM(CASE WHEN MONTH(txn_timestamp)=11 THEN amount END),0) AS nov_spend,
           COALESCE(SUM(CASE WHEN MONTH(txn_timestamp)=12 THEN amount END),0) AS dec_spend
    FROM transactions
    WHERE status='SUCCESS' AND YEAR(txn_timestamp)=2025
    GROUP BY user_id
)
SELECT user_id, nov_spend, dec_spend
FROM cc
WHERE dec_spend>nov_spend;
```

**Approach**
- CASE inside SUM gives each month side by side
- COALESCE so a missing month is 0, not empty
- Compare in the layer above

---

### 52. Failure rate by KYC status

**SQL Query**
```sql
SELECT kyc_status,
       COUNT(txn_id) AS total_txns,
       COUNT(CASE WHEN status='Failed' THEN txn_id END) AS failed_txns,
       COUNT(CASE WHEN status='Failed' THEN txn_id END)*100.0/COUNT(txn_id) AS failure_rate
FROM users u
LEFT JOIN transactions t ON u.user_id=t.user_id
GROUP BY kyc_status;
```

**Approach**
- One layer: total and failed counts per group
- Failed / total x 100

---

### 53. Share of each method's amount from txns above 10,000

**SQL Query**
```sql
SELECT payment_method,
       SUM(amount) AS total_amount,
       SUM(CASE WHEN amount>10000 THEN amount END) AS high_value_amount,
       SUM(CASE WHEN amount>10000 THEN amount END)*100.0/SUM(amount) AS high_value_pct
FROM transactions
WHERE status='Success'
GROUP BY payment_method;
```

**Approach**
- CASE inside SUM picks out the big ones
- Divide by the method's total

---

### 54. Daily active users for December

**SQL Query**
```sql
SELECT DATE(txn_timestamp) AS txn_date,
       COUNT(DISTINCT user_id) AS dau
FROM transactions
WHERE status='Success'
  AND YEAR(txn_timestamp)=2025
  AND MONTH(txn_timestamp)=12
GROUP BY DATE(txn_timestamp);
```

**Approach**
- Group by date
- COUNT(DISTINCT user)

---

### 55. Refund rate on successful txns

**SQL Query**
```sql
SELECT COUNT(t.txn_id) AS successful_txns,
       COUNT(r.txn_id) AS refunded_txns,
       COUNT(r.txn_id)*100.0/COUNT(t.txn_id) AS refund_rate
FROM transactions t
LEFT JOIN refunds r ON t.txn_id=r.txn_id
WHERE t.status='Success';
```

**Approach**
- LEFT JOIN on txn_id (not user_id)
- COUNT(r.txn_id) skips the empty ones

---

### 56. Signup-to-transaction conversion by signup month

**SQL Query**
```sql
SELECT MONTH(signup_date) AS signup_month,
       COUNT(DISTINCT u.user_id) AS users_signed_up,
       COUNT(DISTINCT CASE WHEN status='Success' THEN t.user_id END) AS users_converted,
       COUNT(DISTINCT CASE WHEN status='Success' THEN t.user_id END)*100.0/COUNT(DISTINCT u.user_id) AS conversion_pct
FROM users u
LEFT JOIN transactions t ON u.user_id=t.user_id
WHERE YEAR(signup_date)=2025
GROUP BY MONTH(signup_date);
```

**Approach**
- LEFT JOIN from users
- COUNT(DISTINCT) because a user repeats after the join

---

### 57. Users whose largest txn is more than 3x their own average

**SQL Query**
```sql
SELECT user_id,
       MAX(amount) AS max_amount,
       AVG(amount) AS avg_amount
FROM transactions
WHERE status='Success'
GROUP BY user_id
HAVING MAX(amount)>AVG(amount)*3;
```

**Approach**
- Both numbers are per-user aggregates
- So the condition goes in HAVING

---

### 58. Average days from signup to first txn, by signup month

**SQL Query**
```sql
WITH cc AS (
    SELECT u.user_id,
           MONTH(signup_date) AS month,
           DATEDIFF(MIN(DATE(txn_timestamp)), signup_date) AS diff_days
    FROM users u
    JOIN transactions t ON u.user_id=t.user_id
    WHERE YEAR(signup_date)=2025
      AND status='Success'
    GROUP BY u.user_id, MONTH(signup_date), signup_date
)
SELECT month, AVG(diff_days) AS avg_days_to_first_txn
FROM cc
GROUP BY month;
```

**Approach**
- Layer 1: days per user
- Layer 2: average per signup month

---

### 59. Average gap between a user's consecutive txns

**SQL Query**
```sql
WITH cc AS (
    SELECT user_id,
           DATE(txn_timestamp) AS txn_date,
           LEAD(DATE(txn_timestamp)) OVER (
               PARTITION BY user_id
               ORDER BY DATE(txn_timestamp)
           ) AS next_txn_date
    FROM transactions
    WHERE status='Success'
)
SELECT user_id,
       AVG(DATEDIFF(next_txn_date, txn_date)) AS avg_gap_days
FROM cc
GROUP BY user_id
HAVING AVG(DATEDIFF(next_txn_date, txn_date)) IS NOT NULL;
```

**Approach**
- LEAD brings the next date per user
- AVG of the gaps per user
- Users with one txn have no gap, so they drop out

---

### 60. Total successful amount by UPI handle

**SQL Query**
```sql
SELECT SUBSTRING_INDEX(u.upi_id,'@',-1) AS handle,
       SUM(t.amount) AS total_amount
FROM users u
JOIN transactions t ON u.user_id=t.user_id
WHERE status='Success'
GROUP BY handle
ORDER BY SUM(t.amount) DESC;
```

**Approach**
- Handle from the text after @
- Join, sum, sort
```

## Questions 61–100

### 61. Pending txns stuck for over 24 hours *

**SQL Query**
```sql
SELECT payment_method,
       COUNT(txn_id) AS stuck_txns,
       SUM(amount) AS stuck_amount
FROM transactions
WHERE status='PENDING'
  AND txn_timestamp<'2025-12-30 23:59:59'
GROUP BY payment_method;
```

**Approach**
- Cut-off = reference time minus 24 hours
- One timestamp comparison, year-first format

---

### 62. First payment method used per user

**SQL Query**
```sql
WITH cc AS (
    SELECT user_id, payment_method,
           ROW_NUMBER() OVER (
               PARTITION BY user_id
               ORDER BY txn_timestamp
           ) AS rnk
    FROM transactions
    WHERE status='Success'
)
SELECT payment_method, COUNT(rnk) AS first_txn_users
FROM cc
WHERE rnk=1
GROUP BY payment_method;
```

**Approach**
- Number each user's txns by time
- Keep the first, count by method

---

### 63. Users active in every month of Q4 *

**SQL Query**
```sql
SELECT user_id, COUNT(txn_id) AS q4_txns
FROM transactions
WHERE status='SUCCESS'
  AND txn_timestamp>='2025-10-01'
  AND txn_timestamp<'2026-01-01'
GROUP BY user_id
HAVING COUNT(DISTINCT MONTH(txn_timestamp))=3;
```

**Approach**
- Date range with >= start and < next start
- Count distinct months per user, must equal 3

---

### 64. Monthly txn count per payment method, one column each

**SQL Query**
```sql
SELECT MONTH(txn_timestamp) AS month,
       COUNT(CASE WHEN payment_method='UPI' THEN 1 END) AS upi_txns,
       COUNT(CASE WHEN payment_method='CARD' THEN 1 END) AS card_txns,
       COUNT(CASE WHEN payment_method='NETBANKING' THEN 1 END) AS netbanking_txns,
       COUNT(CASE WHEN payment_method='WALLET' THEN 1 END) AS wallet_txns
FROM transactions
WHERE status='Success'
  AND YEAR(txn_timestamp)=2025
GROUP BY MONTH(txn_timestamp);
```

**Approach**
- Pivot: one COUNT(CASE) per method
- Group by month

---

### 65. Share of the total from the top 10 spenders *

**SQL Query**
```sql
WITH cc AS (
    SELECT user_id,
           SUM(amount) AS total_spent,
           ROW_NUMBER() OVER (
               ORDER BY SUM(amount) DESC
           ) AS spend_rank
    FROM transactions
    WHERE status='SUCCESS'
    GROUP BY user_id
)
SELECT SUM(CASE WHEN spend_rank<=10 THEN total_spent END) AS top10_amount,
       SUM(total_spent) AS total_amount,
       SUM(CASE WHEN spend_rank<=10 THEN total_spent END)*100.0/SUM(total_spent) AS top10_pct
FROM cc;
```

**Approach**
- Layer 1: total and rank per user
- Layer 2: top-10 sum over overall sum

---

### 66. Users with a big success (above 10,000) and also a failure

**SQL Query**
```sql
WITH cc AS (
    SELECT user_id
    FROM transactions
    WHERE status='Success' AND amount>10000
    GROUP BY user_id
)
SELECT DISTINCT cc.user_id
FROM cc
JOIN transactions t ON cc.user_id=t.user_id
WHERE t.status='Failed';
```

**Approach**
- Layer 1: users with a big success
- Inner join to their failed txns, DISTINCT

---

### 67. Txns above their own user's average

**SQL Query**
```sql
WITH cc AS (
    SELECT txn_id, user_id, amount,
           AVG(amount) OVER (PARTITION BY user_id) AS user_average
    FROM transactions
    WHERE status='Success'
)
SELECT txn_id, user_id, amount
FROM cc
WHERE amount>user_average;
```

**Approach**
- Window average keeps every row
- Filter in the layer above

---

### 68. Day-0 activation: success on the signup day

**SQL Query**
```sql
SELECT full_name
FROM users u
JOIN transactions t ON u.user_id=t.user_id
WHERE status='Success'
  AND YEAR(signup_date)=2025
  AND DATE(txn_timestamp)=signup_date
GROUP BY u.user_id, full_name;
```

**Approach**
- Compare the txn's date with the signup date
- Group for one row per user

---

### 69. Users active in December but not in November

**SQL Query**
```sql
WITH cc AS (
    SELECT user_id
    FROM transactions
    WHERE status='Success'
      AND YEAR(txn_timestamp)=2025
      AND MONTH(txn_timestamp)=12
)
SELECT DISTINCT cc.user_id
FROM cc
LEFT JOIN transactions t
    ON cc.user_id=t.user_id
    AND t.status='Success'
    AND YEAR(txn_timestamp)=2025
    AND MONTH(txn_timestamp)=11
WHERE t.txn_id IS NULL;
```

**Approach**
- December users first
- Search November success in the ON
- Keep where nothing was found

---

### 70. Users whose latest txn was a failed one *

**SQL Query**
```sql
WITH cc AS (
    SELECT user_id, MAX(txn_timestamp) AS recent_txn
    FROM transactions
    GROUP BY user_id
)
SELECT t.user_id, t.txn_id, t.amount, t.txn_timestamp
FROM cc
JOIN transactions t
    ON cc.user_id=t.user_id
    AND cc.recent_txn=t.txn_timestamp
WHERE t.status='FAILED';
```

**Approach**
- Latest time per user
- Join back to find that exact txn
- Select columns from the txn table

---

### 71. Users who used 3 or more payment methods

**SQL Query**
```sql
SELECT user_id,
       COUNT(DISTINCT payment_method) AS methods_used
FROM transactions
WHERE status='Success'
GROUP BY user_id
HAVING COUNT(DISTINCT payment_method)>=3;
```

**Approach**
- COUNT(DISTINCT method) per user
- HAVING >= 3

---

### 72. Payment methods whose average is above the overall average

**SQL Query**
```sql
SELECT payment_method, AVG(amount) AS avg_amount
FROM transactions
WHERE status='Success'
GROUP BY payment_method
HAVING AVG(amount)>(
    SELECT AVG(amount)
    FROM transactions
    WHERE status='Success'
);
```

**Approach**
- Method average in HAVING
- Subquery for the overall average

---

### 73. Last-day-of-month share of the month's amount

**SQL Query**
```sql
SELECT MONTH(txn_timestamp) AS month,
       SUM(CASE WHEN DATE(txn_timestamp)=LAST_DAY(txn_timestamp) THEN amount END) AS last_day_amount,
       SUM(amount) AS month_amount,
       SUM(CASE WHEN DATE(txn_timestamp)=LAST_DAY(txn_timestamp) THEN amount END)*100.0/SUM(amount) AS last_day_pct
FROM transactions
WHERE status='Success'
  AND YEAR(txn_timestamp)=2025
GROUP BY MONTH(txn_timestamp);
```

**Approach**
- LAST_DAY marks the month's last day
- CASE inside SUM, divide by the month's total

---

### 74. Average spend per user by signup month (non-spenders count as 0)

**SQL Query**
```sql
WITH cc AS (
    SELECT u.user_id,
           MONTH(signup_date) AS month,
           COALESCE(SUM(amount),0) AS total_spend
    FROM users u
    LEFT JOIN transactions t
        ON u.user_id=t.user_id
        AND status='Success'
    WHERE YEAR(signup_date)=2025
    GROUP BY u.user_id, MONTH(signup_date)
)
SELECT month,
       COUNT(user_id) AS users,
       AVG(total_spend) AS avg_spend_per_user
FROM cc
GROUP BY month;
```

**Approach**
- Layer 1: total per user, zeros kept
- Layer 2: count and average per month

---

### 75. Average days between a user's first and second successful txn *

**SQL Query**
```sql
WITH x AS (
    SELECT user_id,
           txn_timestamp,
           ROW_NUMBER() OVER (
               PARTITION BY user_id
               ORDER BY txn_timestamp
           ) AS rn,
           LEAD(txn_timestamp) OVER (
               PARTITION BY user_id
               ORDER BY txn_timestamp
           ) AS next_txn
    FROM transactions
    WHERE status='SUCCESS'
)
SELECT AVG(DATEDIFF(next_txn, txn_timestamp)) AS avg_days_to_second_txn
FROM x
WHERE rn=1
  AND next_txn IS NOT NULL;
```

**Approach**
- Row 1 plus LEAD gives the second txn on the same row
- Average the day gaps

---

### 76. Payment methods with December failure rate above 5%

**SQL Query**
```sql
WITH cc AS (
    SELECT payment_method,
           COUNT(txn_id) AS dec_txn_count,
           COUNT(CASE WHEN status='Failed' THEN txn_id END) AS failed_txn_count
    FROM transactions
    WHERE YEAR(txn_timestamp)=2025
      AND MONTH(txn_timestamp)=12
    GROUP BY payment_method
)
SELECT payment_method,
       failed_txn_count*100.0/dec_txn_count AS failure_rate
FROM cc
GROUP BY payment_method
HAVING failure_rate>5;
```

**Approach**
- Failed and total counts per method
- Rate, then HAVING > 5

---

### 77. Month-over-month revenue change

**SQL Query**
```sql
WITH cc AS (
    SELECT MONTH(txn_timestamp) AS month,
           SUM(amount) AS total_amount
    FROM transactions
    WHERE status='Success'
      AND YEAR(txn_timestamp)=2025
    GROUP BY MONTH(txn_timestamp)
)
SELECT month,
       total_amount,
       (total_amount-LAG(total_amount) OVER (ORDER BY month))*100.0/LAG(total_amount) OVER (ORDER BY month) AS pct_change
FROM cc;
```

**Approach**
- No partition: all months in one list
- Subtraction in brackets first, then x 100 / previous

---

### 78. Top 5 users by failed txns in December

**SQL Query**
```sql
SELECT user_id, COUNT(txn_id) AS failed_txn
FROM transactions
WHERE status='Failed'
  AND YEAR(txn_timestamp)=2025
  AND MONTH(txn_timestamp)=12
GROUP BY user_id
ORDER BY COUNT(txn_id) DESC
LIMIT 5;
```

**Approach**
- Filter failed in December
- Group by user, sort desc, LIMIT 5

---

### 79. Successful txn count and amount by KYC status

**SQL Query**
```sql
SELECT kyc_status,
       COUNT(txn_id) AS successful_txns,
       SUM(amount) AS total_amount
FROM users u
JOIN transactions t ON u.user_id=t.user_id
WHERE status='Success'
GROUP BY kyc_status;
```

**Approach**
- Inner join: the metric is about txns
- Count and sum per KYC

---

### 80. Activity levels: Heavy / Regular / Light

**SQL Query**
```sql
WITH cc AS (
    SELECT user_id, COUNT(txn_id) AS txn_count
    FROM transactions
    WHERE status='Success'
      AND YEAR(txn_timestamp)=2025
    GROUP BY user_id
)
SELECT COUNT(user_id) AS user_count,
       CASE
           WHEN txn_count>=20 THEN 'Heavy'
           WHEN txn_count BETWEEN 5 AND 19 THEN 'Regular'
           ELSE 'Light'
       END AS segment
FROM cc
GROUP BY segment;
```

**Approach**
- Layer 1: count per user
- Layer 2: CASE label, group by it

---

### 81. Average txns per active user, by month

**SQL Query**
```sql
SELECT MONTH(txn_timestamp) AS month,
       COUNT(DISTINCT user_id) AS active_users,
       COUNT(txn_id)/COUNT(DISTINCT user_id) AS txns_per_active_user
FROM transactions
WHERE status='Success'
  AND YEAR(txn_timestamp)=2025
GROUP BY MONTH(txn_timestamp);
```

**Approach**
- Total txns / distinct users, per month
- One layer is enough

---

### 82. Share of successful txns by payment method

**SQL Query**
```sql
SELECT payment_method,
       COUNT(txn_id) AS txn_count,
       COUNT(txn_id)*100.0/(SELECT COUNT(txn_id)
                            FROM transactions
                            WHERE status='Success'
                              AND YEAR(txn_timestamp)=2025) AS share_pct
FROM transactions
WHERE status='Success'
  AND YEAR(txn_timestamp)=2025
GROUP BY payment_method
ORDER BY txn_count DESC;
```

**Approach**
- Group count over a subquery total
- Same filters in both

---

### 83. Recency groups: Recent / Cooling / Dormant

**SQL Query**
```sql
WITH cc AS (
    SELECT user_id,
           DATEDIFF('2025-12-31', MAX(DATE(txn_timestamp))) AS days_ago
    FROM transactions
    WHERE status='Success'
    GROUP BY user_id
)
SELECT COUNT(user_id) AS user_count,
       CASE
           WHEN days_ago<=30 THEN 'Recent'
           WHEN days_ago BETWEEN 31 AND 90 THEN 'Cooling'
           ELSE 'Dormant'
       END AS segment
FROM cc
GROUP BY segment;
```

**Approach**
- Layer 1: days since last success per user
- Layer 2: CASE into groups, count

---

### 84. Possible double charges

**SQL Query**
```sql
SELECT user_id,
       DATE(txn_timestamp) AS txn_date,
       payment_method,
       amount,
       COUNT(txn_id) AS times_charged
FROM transactions
WHERE status='Success'
GROUP BY user_id, DATE(txn_timestamp), payment_method, amount
HAVING COUNT(txn_id)>1;
```

**Approach**
- Rows that look the same go in one pile
- Piles with more than one row are the repeats

---

### 85. Weekly active users and amount for December

**SQL Query**
```sql
SELECT WEEK(txn_timestamp) AS week_no,
       COUNT(DISTINCT user_id) AS weekly_active_users,
       SUM(amount) AS total_amount
FROM transactions
WHERE status='Success'
  AND YEAR(txn_timestamp)=2025
  AND MONTH(txn_timestamp)=12
GROUP BY WEEK(txn_timestamp);
```

**Approach**
- Group by WEEK()
- Distinct users and sum

---

### 86. Running spend and days since previous txn, per user

**SQL Query**
```sql
SELECT user_id,
       txn_id,
       DATE(txn_timestamp) AS txn_date,
       amount,
       SUM(amount) OVER (
           PARTITION BY user_id
           ORDER BY txn_timestamp
       ) AS spent_so_far,
       DATEDIFF(
           DATE(txn_timestamp),
           LAG(DATE(txn_timestamp)) OVER (
               PARTITION BY user_id
               ORDER BY txn_timestamp
           )
       ) AS days_since_previous
FROM transactions
WHERE status='Success';
```

**Approach**
- Both windows partition by user, order by the full timestamp
- LAG gives the previous date

---

### 87. Pending-KYC share of each month's amount

**SQL Query**
```sql
SELECT MONTH(txn_timestamp) AS month,
       SUM(amount) AS total_amount,
       SUM(CASE WHEN kyc_status='Pending' THEN amount END) AS pending_kyc_amount,
       SUM(CASE WHEN kyc_status='Pending' THEN amount END)*100.0/SUM(amount) AS pending_pct
FROM transactions t
LEFT JOIN users u ON t.user_id=u.user_id
WHERE status='Success'
  AND YEAR(txn_timestamp)=2025
GROUP BY MONTH(txn_timestamp);
```

**Approach**
- Join to get KYC
- CASE inside SUM, divide by the month's total

---

### 88. Signup funnel by signup month: signed up, KYC done, transacted

**SQL Query**
```sql
SELECT MONTH(signup_date) AS signup_month,
       COUNT(DISTINCT u.user_id) AS signed_up,
       COUNT(DISTINCT CASE WHEN kyc_status='Verified' THEN u.user_id END) AS kyc_done,
       COUNT(DISTINCT CASE WHEN txn_id IS NOT NULL THEN u.user_id END) AS transacted,
       COUNT(DISTINCT CASE WHEN txn_id IS NOT NULL THEN u.user_id END)*100.0/COUNT(DISTINCT u.user_id) AS transacted_pct
FROM users u
LEFT JOIN transactions t
    ON u.user_id=t.user_id
    AND status='Success'
WHERE YEAR(signup_date)=2025
GROUP BY MONTH(signup_date);
```

**Approach**
- LEFT JOIN with success in ON keeps every signup
- txn_id not empty means transacted
- COUNT(DISTINCT) at each step

---

### 89. Busy days: December days with more than 3,000 successful txns

**SQL Query**
```sql
SELECT DATE(txn_timestamp) AS txn_date,
       COUNT(txn_id) AS txn_count,
       AVG(amount) AS avg_amount
FROM transactions
WHERE status='Success'
  AND YEAR(txn_timestamp)=2025
  AND MONTH(txn_timestamp)=12
GROUP BY DATE(txn_timestamp)
HAVING COUNT(txn_id)>3000;
```

**Approach**
- Group by day
- HAVING on the count

---

### 90. Per payment method: successful txns and how many were never refunded

**SQL Query**
```sql
SELECT payment_method,
       COUNT(txn_id) AS successful_txns,
       COUNT(CASE WHEN refund_id IS NULL THEN txn_id END) AS never_refunded,
       COUNT(CASE WHEN refund_id IS NULL THEN txn_id END)*100.0/COUNT(txn_id) AS never_refunded_pct
FROM transactions t
LEFT JOIN refunds r ON t.txn_id=r.txn_id
WHERE status='Success'
GROUP BY payment_method;
```

**Approach**
- successful_txns counts all successful txns
- never_refunded is the part with no refund row
- LEFT JOIN on txn_id

---

### 91. Users active in both November and December

**SQL Query**
```sql
WITH cc AS (
    SELECT user_id
    FROM transactions
    WHERE status='Success'
      AND MONTH(txn_timestamp)=11
      AND YEAR(txn_timestamp)=2025
    GROUP BY user_id
)
SELECT COUNT(DISTINCT cc.user_id) AS user_count
FROM cc
JOIN transactions t ON cc.user_id=t.user_id
WHERE status='Success'
  AND MONTH(txn_timestamp)=12
  AND YEAR(txn_timestamp)=2025;
```

**Approach**
- November users in a CTE
- Inner join to their December successes
- Distinct count

---

### 92. Top 10 longest-idle 2025 signups with no successful txn

**SQL Query**
```sql
SELECT full_name,
       DATEDIFF('2025-12-31', signup_date) AS days_idle
FROM users u
LEFT JOIN transactions t
    ON u.user_id=t.user_id
    AND status='Success'
WHERE YEAR(signup_date)=2025
  AND txn_id IS NULL
GROUP BY user_id, full_name
ORDER BY DATEDIFF('2025-12-31', signup_date) DESC
LIMIT 10;
```

**Approach**
- Never-did-X pattern
- Days idle from signup, sort desc, LIMIT 10

---

### 93. Top 3 payment methods by failures, with share of all failures (2025)

**SQL Query**
```sql
SELECT payment_method,
       COUNT(txn_id) AS failed_txns,
       COUNT(txn_id)*100.0/(SELECT COUNT(txn_id)
                            FROM transactions
                            WHERE status='Failed'
                              AND YEAR(txn_timestamp)=2025) AS failed_pct
FROM transactions
WHERE status='Failed'
  AND YEAR(txn_timestamp)=2025
GROUP BY payment_method
ORDER BY COUNT(txn_id) DESC
LIMIT 3;
```

**Approach**
- Count failed per method over total failed (subquery)
- Same filters in both
- Sort desc, LIMIT 3

---

### 94. Users with 5+ txns whose largest is more than 5x their average

**SQL Query**
```sql
WITH cc AS (
    SELECT user_id,
           COUNT(txn_id) AS txn_count,
           AVG(amount) AS avg_amount,
           MAX(amount) AS max_amount
    FROM transactions
    WHERE status='Success'
    GROUP BY user_id
    HAVING COUNT(txn_id)>=5
)
SELECT user_id, txn_count, avg_amount, max_amount
FROM cc
WHERE max_amount>avg_amount*5;
```

**Approach**
- Layer 1: count, average, max per user (HAVING >= 5)
- Layer 2: max > 5 x average

---

### 95. Pending-KYC users with more than 3 successful txns

**SQL Query**
```sql
SELECT full_name,
       COUNT(txn_id) AS successful_txns,
       SUM(amount) AS total_amount
FROM users u
JOIN transactions t ON u.user_id=t.user_id
WHERE status='Success'
  AND kyc_status='Pending'
GROUP BY u.user_id, full_name
HAVING COUNT(txn_id)>3;
```

**Approach**
- Row filters in WHERE
- Count condition in HAVING

---

### 96. Comebacks: txns more than 60 days after the user's previous one

**SQL Query**
```sql
WITH cc AS (
    SELECT user_id,
           DATE(txn_timestamp) AS txn_date,
           LAG(DATE(txn_timestamp)) OVER (
               PARTITION BY user_id
               ORDER BY DATE(txn_timestamp)
           ) AS prev_txn_date,
           DATEDIFF(
               DATE(txn_timestamp),
               LAG(DATE(txn_timestamp)) OVER (
                   PARTITION BY user_id
                   ORDER BY DATE(txn_timestamp)
               )
           ) AS gap_days
    FROM transactions
    WHERE status='Success'
)
SELECT user_id, txn_date, prev_txn_date, gap_days
FROM cc
WHERE gap_days>60;
```

**Approach**
- Layer 1: previous date and gap per txn
- Layer 2: keep gap > 60

---

### 97. Favourite payment method per user

**SQL Query**
```sql
WITH cc AS (
    SELECT user_id,
           payment_method AS favorite_method,
           COUNT(txn_id) AS txn_count
    FROM transactions
    WHERE status='Success'
    GROUP BY user_id, payment_method
),
bb AS (
    SELECT user_id, favorite_method, txn_count,
           ROW_NUMBER() OVER (
               PARTITION BY user_id
               ORDER BY txn_count DESC
           ) AS rnk
    FROM cc
)
SELECT user_id, favorite_method, txn_count
FROM bb
WHERE rnk=1;
```

**Approach**
- Count per user and method
- Rank methods within each user
- Keep rank 1

---

### 98. Average spend per user by KYC status (non-spenders count as 0)

**SQL Query**
```sql
WITH cc AS (
    SELECT u.user_id AS users,
           kyc_status,
           COALESCE(SUM(amount),0) AS total_spent
    FROM users u
    LEFT JOIN transactions t
        ON u.user_id=t.user_id
        AND status='Success'
    GROUP BY u.user_id, kyc_status
)
SELECT kyc_status,
       COUNT(users),
       AVG(total_spent) AS avg_spend_per_user
FROM cc
GROUP BY kyc_status;
```

**Approach**
- COALESCE in layer 1 so the average includes zeros
- Layer 2 averages the user totals per KYC

---

### 99. Top 3 methods by average amount (at least 100 txns)

**SQL Query**
```sql
SELECT payment_method,
       COUNT(txn_id) AS txn_count,
       AVG(amount) AS avg_amount
FROM transactions
WHERE status='Success'
  AND YEAR(txn_timestamp)=2025
GROUP BY payment_method
HAVING COUNT(txn_id)>100
ORDER BY AVG(amount) DESC
LIMIT 3;
```

**Approach**
- HAVING for the 100-txn minimum
- Sort by average, LIMIT 3

---

### 100. Top 3 users per KYC status by total spend

**SQL Query**
```sql
WITH cc AS (
    SELECT kyc_status,
           full_name,
           SUM(amount) AS total_spent,
           ROW_NUMBER() OVER (
               PARTITION BY kyc_status
               ORDER BY SUM(amount) DESC
           ) AS rnk
    FROM users u
    LEFT JOIN transactions t
        ON u.user_id=t.user_id
        AND status='Success'
    GROUP BY u.user_id, full_name, kyc_status
)
SELECT kyc_status, full_name, total_spent
FROM cc
WHERE rnk<=3;
```

**Approach**
- Total per user in layer 1
- Rank within each KYC status (partition by KYC)
- Keep rank <= 3

