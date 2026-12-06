
# Mistakes I Made & What I Learned

While solving these SQL questions, I made several mistakes and struggled with certain concepts and query patterns. Over time, I understood where I was going wrong and what I actually needed to do to get the correct results.

I've documented these mistakes along with the approach I learned to use, so I can refer back to them whenever I encounter similar problems.

Read this before every practice session.

1. **'Never did X' written as `status != 'Success'`**

   **Now:** Put the positive thing in the LEFT JOIN ON, then keep the rows where nothing matched (IS NULL).

2. **Condition on the right table put in WHERE after a LEFT JOIN (users or days vanish)**

   **Now:** Match rules go in the ON. WHERE only uses the left table's columns.

3. **Wrong PARTITION BY (per user / month / txn): LAG gave NULL, rank was always 1**

   **Now:** Partition only to restart per group. One list or one ranking needs no partition.

4. **Averaged raw rows instead of totals first**

   **Now:** Layer 1: total per user or day. Layer 2: average those totals.

5. **Window function on a raw column after GROUP BY**

   **Now:** Wrap it, `SUM(SUM(amount)) OVER (...)`, or build the totals in a CTE first.

6. **COUNT(*) instead of COUNT(DISTINCT user_id) after a join**

   **Now:** Use COUNT(DISTINCT user_id), or make one row per user in a first layer.

7. **COALESCE in the wrong place / maths on empty values**

   **Now:** COALESCE the SUM itself, in the layer where it appears. COUNT(column) already gives 0.

8. **Date mistakes: BETWEEN with times, '31-12-2025', DATEDIFF order**

   **Now:** Use DATE(ts), write dates as YYYY-MM-DD, put the later date first in DATEDIFF.

9. **HAVING vs WHERE mixed up; broken CASE shape**

   **Now:** WHERE for rows, HAVING for groups. One CASE, many WHENs, one END.

10. **MIN/MAX(amount) used for the 'first' or 'latest' txn**

    **Now:** Number rows by time with ROW_NUMBER (ascending or descending) and keep rank 1.

11. **Self join flipped; refunds joined on user_id**

    **Now:** My pointer = your ID (u1.referred_by = u2.user_id). Join refunds to txns on txn_id.

12. **Filtered a window function in the same step**

    **Now:** Create the window in a CTE and filter in the query on top.

13. **Over-complicating simple questions with layers**

    **Now:** Try one GROUP BY plus a WHERE first. Add a layer only if a number must exist per user or day first.

