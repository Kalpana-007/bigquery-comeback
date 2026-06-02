# BigQuery SQL Dialect Workbook — Phase 1 Reactivation

A working reference + exercise set focused on what makes **BigQuery SQL different**
from generic SQL, plus graded interview problems. Work top to bottom. Type every query
by hand into the BigQuery console — don't copy-paste. Solutions are at the bottom; try
each problem cold first.

All exercises use **public datasets** (free under the sandbox 1 TB/month allowance):
- `bigquery-public-data.google_analytics_sample.ga_sessions_*`
- `bigquery-public-data.stackoverflow.*`
- `bigquery-public-data.austin_bikeshare.*`
- `bigquery-public-data.london_bicycles.cycle_hire`

> ⚠️ Cost habit: always click "More → Query settings" or check the validator's
> "This query will process X" estimate before running. On public data, prefer
> `WHERE` filters on partitioned columns and avoid `SELECT *` on wide tables.

---

## Part A — What's genuinely different in BigQuery

### A1. It's Standard SQL, but Google-flavoured
- Backtick-quoted, fully-qualified names: `` `project.dataset.table` ``.
- No traditional indexes/primary keys. Performance comes from **partitioning**,
  **clustering**, and not scanning columns you don't need (columnar storage).
- You pay by **bytes scanned**, not rows returned. `LIMIT` does *not* reduce cost on a
  non-clustered scan — the engine still reads the columns.

### A2. Arrays (`ARRAY<T>`) — first-class, not a hack
A column can hold a repeated value. To turn array elements into rows, use `UNNEST`.

```sql
-- A row with an array, exploded into one row per element
SELECT name, hobby
FROM UNNEST([
  STRUCT('Asha' AS name, ['reading','cycling'] AS hobbies)
]) AS person, UNNEST(person.hobbies) AS hobby;
```

Key idea: `UNNEST` in the `FROM` clause is a **correlated cross join** between the row
and its array. This is the single most BigQuery-specific concept and shows up constantly
in interviews (GA data is nested arrays of `hits`).

Build arrays back up with `ARRAY_AGG`:
```sql
SELECT customer_id, ARRAY_AGG(order_id ORDER BY order_ts) AS orders
FROM orders GROUP BY customer_id;
```

### A3. Structs (`STRUCT`) — a record inside a column
Access nested fields with dot notation: `device.operatingSystem`, `totals.pageviews`.
GA sample data is heavily nested — `hits` is an array of structs, each with its own
nested structs. Mastering `UNNEST(hits) AS h` then `h.page.pagePath` is the core skill.

### A4. `QUALIFY` — filter on a window function without a subquery
Generic SQL forces a subquery/CTE to filter on `ROW_NUMBER()`. BigQuery lets you do it
inline:
```sql
SELECT user_id, session_id, session_start
FROM sessions
QUALIFY ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY session_start DESC) = 1;
```
`QUALIFY` is to window functions what `HAVING` is to `GROUP BY`. Interviewers love asking
"latest row per group" — `QUALIFY` is the clean BigQuery answer.

### A5. Date/time + partition pseudo-columns
- Wildcard tables + `_TABLE_SUFFIX` to scan a date range of sharded tables:
```sql
SELECT COUNT(*)
FROM `bigquery-public-data.google_analytics_sample.ga_sessions_*`
WHERE _TABLE_SUFFIX BETWEEN '20170701' AND '20170731';
```
- `DATE`, `DATETIME`, `TIMESTAMP` are distinct types — know the difference (TIMESTAMP is
  absolute/UTC; DATETIME is wall-clock, no zone).
- `EXTRACT`, `DATE_TRUNC`, `DATE_DIFF`, `FORMAT_DATE` for grouping by period.

### A6. Approximate + analytic helpers BigQuery ships natively
- `APPROX_COUNT_DISTINCT(x)` — fast cardinality on huge tables.
- `APPROX_QUANTILES(x, 100)[OFFSET(50)]` — median without sorting everything.
- `COUNTIF(condition)` — cleaner than `SUM(CASE WHEN ... THEN 1 END)`.
- `SAFE_DIVIDE(a, b)` — returns NULL instead of erroring on divide-by-zero.
- `SAFE.` prefix on functions (e.g. `SAFE.PARSE_DATE(...)`) to null-out errors.

### A7. The new **pipe syntax** (2024+) — know it exists, can read it
A linear, top-to-bottom alternative to nested SQL. Each step is `|>`:
```sql
FROM `bigquery-public-data.austin_bikeshare.bikeshare_trips`
|> WHERE duration_minutes > 0
|> AGGREGATE COUNT(*) AS trips, AVG(duration_minutes) AS avg_min
   GROUP BY start_station_name
|> ORDER BY trips DESC
|> LIMIT 10;
```
You won't be required to write it yet, but being able to read it and explain *why* it
exists (readability, composability) is a "you're current" signal in interviews.

---

## Part B — Graded exercises (BigQuery dialect drills)

Do these in order. Each targets a specific concept above.

**B1 (arrays/UNNEST).** Using the GA sample, count total `hits` across all sessions on
`20170801`. (Hint: `UNNEST(hits)`.)

**B2 (struct access).** For the same day, return the top 10 `hits.page.pagePath` by
number of hits.

**B3 (QUALIFY).** From `london_bicycles.cycle_hire`, for each `start_station_name` return
the single longest trip (one row per station) using `QUALIFY`.

**B4 (COUNTIF + SAFE_DIVIDE).** From `austin_bikeshare.bikeshare_trips`, per
`start_station_name`, compute the share of trips longer than 30 minutes as a percentage.
Avoid divide-by-zero.

**B5 (date bucketing).** From `austin_bikeshare.bikeshare_trips`, count trips per month
using `DATE_TRUNC`, ordered chronologically.

**B6 (wildcard + _TABLE_SUFFIX).** Count sessions in the GA sample for the first week of
August 2017 using a wildcard table and `_TABLE_SUFFIX`.

**B7 (APPROX).** Get the approximate median `duration_minutes` from the Austin trips
table using `APPROX_QUANTILES`.

**B8 (ARRAY_AGG).** From `london_bicycles.cycle_hire`, for the 5 busiest start stations,
build an array of their 3 most common end stations. (Hint: `ARRAY_AGG(... LIMIT 3)` inside
a windowed/grouped query.)

---

## Part C — Common interview problems (graded)

These mirror real data-engineer SQL screens. Difficulty: 🟢 warm-up, 🟡 standard, 🔴 senior.

**C1 🟢 Second-highest value.** Return the station with the 2nd-highest total trips.
Discuss why `DENSE_RANK` vs `ROW_NUMBER` matters with ties.

**C2 🟡 Latest record per group.** Given an events table `(user_id, event_ts, status)`,
return each user's most recent status. Solve it two ways: with `QUALIFY` and with a
self-join/subquery. Explain which scans less.

**C3 🟡 Sessionization.** Given `(user_id, event_ts)`, group events into sessions where a
gap > 30 minutes starts a new session. Assign a session number per user. (Hint:
`LAG`, a gap flag, then a running `SUM`.)

**C4 🟡 Running total / cumulative.** Daily signups → cumulative signups over time using a
window frame (`ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`).

**C5 🔴 Month-over-month growth.** Revenue per month, plus % change vs previous month
using `LAG`. Handle the first month (NULL) gracefully.

**C6 🔴 Funnel / conversion.** From nested GA `hits`, compute how many sessions reached
each step: viewed product → added to cart → purchased. Return counts and step-to-step
conversion rates. (This is the classic "show me you understand UNNEST + COUNTIF" question.)

**C7 🔴 De-duplication.** A table has duplicate rows from a bad load. Keep exactly one row
per natural key (latest by load timestamp), explain how you'd do it as a `MERGE` to clean
the table in place.

**C8 🔴 Gaps and islands.** Given daily activity flags per user, find each user's longest
consecutive-active streak. (Classic hard window problem.)

---

## Part D — Talk-track prompts (for interviews)

For each, be able to answer in 2–3 sentences out loud:
- Why does `LIMIT` not reduce query cost in BigQuery?
- When would you partition vs cluster a table? Can you do both?
- What's the difference between `TIMESTAMP` and `DATETIME`?
- Why is `UNNEST` needed, and what kind of join is it?
- When would you reach for `APPROX_COUNT_DISTINCT` over `COUNT(DISTINCT ...)`?
- What problem does `QUALIFY` solve, and what's the pre-`QUALIFY` workaround?
- What's a materialized view, and when does BigQuery refresh it?

---

## Solutions

> Try cold first. These are reference answers; multiple correct forms exist.

**B1**
```sql
SELECT SUM(ARRAY_LENGTH(hits)) AS total_hits
FROM `bigquery-public-data.google_analytics_sample.ga_sessions_20170801`;
```

**B2**
```sql
SELECT h.page.pagePath AS path, COUNT(*) AS hits
FROM `bigquery-public-data.google_analytics_sample.ga_sessions_20170801`,
     UNNEST(hits) AS h
WHERE h.page.pagePath IS NOT NULL
GROUP BY path
ORDER BY hits DESC
LIMIT 10;
```

**B3**
```sql
SELECT start_station_name, rental_id, duration
FROM `bigquery-public-data.london_bicycles.cycle_hire`
QUALIFY ROW_NUMBER() OVER (
  PARTITION BY start_station_name ORDER BY duration DESC) = 1;
```

**B4**
```sql
SELECT
  start_station_name,
  ROUND(SAFE_DIVIDE(COUNTIF(duration_minutes > 30), COUNT(*)) * 100, 1) AS pct_long
FROM `bigquery-public-data.austin_bikeshare.bikeshare_trips`
GROUP BY start_station_name
ORDER BY pct_long DESC;
```

**B5**
```sql
SELECT DATE_TRUNC(DATE(start_time), MONTH) AS month, COUNT(*) AS trips
FROM `bigquery-public-data.austin_bikeshare.bikeshare_trips`
GROUP BY month
ORDER BY month;
```

**B6**
```sql
SELECT COUNT(*) AS sessions
FROM `bigquery-public-data.google_analytics_sample.ga_sessions_*`
WHERE _TABLE_SUFFIX BETWEEN '20170801' AND '20170807';
```

**B7**
```sql
SELECT APPROX_QUANTILES(duration_minutes, 100)[OFFSET(50)] AS approx_median
FROM `bigquery-public-data.austin_bikeshare.bikeshare_trips`
WHERE duration_minutes IS NOT NULL;
```

**B8**
```sql
WITH ranked AS (
  SELECT start_station_name,
         COUNT(*) AS station_trips
  FROM `bigquery-public-data.london_bicycles.cycle_hire`
  GROUP BY start_station_name
  ORDER BY station_trips DESC
  LIMIT 5
),
pairs AS (
  SELECT c.start_station_name, c.end_station_name, COUNT(*) AS n
  FROM `bigquery-public-data.london_bicycles.cycle_hire` c
  JOIN ranked r USING (start_station_name)
  GROUP BY 1, 2
)
SELECT start_station_name,
       ARRAY_AGG(end_station_name ORDER BY n DESC LIMIT 3) AS top_end_stations
FROM pairs
GROUP BY start_station_name;
```

---

**C1**
```sql
SELECT start_station_name, trips
FROM (
  SELECT start_station_name, COUNT(*) AS trips
  FROM `bigquery-public-data.austin_bikeshare.bikeshare_trips`
  GROUP BY start_station_name
)
QUALIFY DENSE_RANK() OVER (ORDER BY trips DESC) = 2;
```
`DENSE_RANK` returns all stations tied for 2nd; `ROW_NUMBER` would arbitrarily pick one.
Use the one that matches the question's intent.

**C2**
```sql
-- With QUALIFY (one scan)
SELECT user_id, event_ts, status
FROM events
QUALIFY ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY event_ts DESC) = 1;

-- With subquery (typically more work / extra scan)
SELECT e.*
FROM events e
JOIN (SELECT user_id, MAX(event_ts) AS mx FROM events GROUP BY user_id) m
  ON e.user_id = m.user_id AND e.event_ts = m.mx;
```
The `QUALIFY` version scans once; the join scans the table twice. Mention ties:
`ROW_NUMBER` guarantees one row; the join can return duplicates if two rows share `mx`.

**C3**
```sql
WITH flagged AS (
  SELECT user_id, event_ts,
         IF(DATETIME_DIFF(event_ts,
              LAG(event_ts) OVER (PARTITION BY user_id ORDER BY event_ts),
              MINUTE) > 30
            OR LAG(event_ts) OVER (PARTITION BY user_id ORDER BY event_ts) IS NULL,
            1, 0) AS new_session
  FROM events
)
SELECT user_id, event_ts,
       SUM(new_session) OVER (PARTITION BY user_id ORDER BY event_ts) AS session_num
FROM flagged;
```

**C4**
```sql
SELECT day,
       SUM(signups) OVER (ORDER BY day
         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS cumulative
FROM daily_signups
ORDER BY day;
```

**C5**
```sql
WITH monthly AS (
  SELECT DATE_TRUNC(order_date, MONTH) AS month, SUM(amount) AS revenue
  FROM orders GROUP BY month
)
SELECT month, revenue,
       ROUND(SAFE_DIVIDE(revenue - LAG(revenue) OVER (ORDER BY month),
                         LAG(revenue) OVER (ORDER BY month)) * 100, 1) AS mom_pct
FROM monthly
ORDER BY month;
```
First month's `mom_pct` is NULL by design (no prior month) — `SAFE_DIVIDE` keeps it clean.

**C6**
```sql
WITH steps AS (
  SELECT
    fullVisitorId, visitId,
    MAX(IF(h.eCommerceAction.action_type = '2', 1, 0)) AS viewed_product,
    MAX(IF(h.eCommerceAction.action_type = '3', 1, 0)) AS added_to_cart,
    MAX(IF(h.eCommerceAction.action_type = '6', 1, 0)) AS purchased
  FROM `bigquery-public-data.google_analytics_sample.ga_sessions_20170801`,
       UNNEST(hits) AS h
  GROUP BY fullVisitorId, visitId
)
SELECT
  SUM(viewed_product) AS viewed,
  SUM(added_to_cart) AS carted,
  SUM(purchased) AS purchased,
  ROUND(SAFE_DIVIDE(SUM(added_to_cart), SUM(viewed_product)) * 100, 1) AS view_to_cart_pct,
  ROUND(SAFE_DIVIDE(SUM(purchased), SUM(added_to_cart)) * 100, 1) AS cart_to_purchase_pct
FROM steps;
```
(Action type codes: 2 = product view, 3 = add to cart, 6 = purchase — verify against the
GA schema; the point is the pattern: collapse hits to one row per session, then aggregate.)

**C7**
```sql
-- Keep latest row per natural key, clean the table in place
MERGE INTO target t
USING (
  SELECT * EXCEPT(rn) FROM (
    SELECT *, ROW_NUMBER() OVER (
      PARTITION BY natural_key ORDER BY load_ts DESC) AS rn
    FROM target
  ) WHERE rn = 1
) deduped
ON FALSE  -- force the WHEN NOT MATCHED path after clearing
WHEN NOT MATCHED THEN INSERT ROW;
-- In practice: write deduped to a staging table, then atomically replace target
-- (CREATE OR REPLACE TABLE target AS SELECT ... QUALIFY rn = 1). Explain the tradeoff.
```
The clean, honest interview answer: `CREATE OR REPLACE TABLE ... AS SELECT ... QUALIFY
ROW_NUMBER() ... = 1`. Mention that MERGE is for ongoing upserts, full-replace is for a
one-off dedupe.

**C8**
```sql
WITH marked AS (
  SELECT user_id, activity_date,
         DATE_SUB(activity_date,
           INTERVAL ROW_NUMBER() OVER (
             PARTITION BY user_id ORDER BY activity_date) DAY) AS grp
  FROM activity
  WHERE is_active
)
SELECT user_id, MAX(streak) AS longest_streak
FROM (
  SELECT user_id, grp, COUNT(*) AS streak
  FROM marked GROUP BY user_id, grp
)
GROUP BY user_id
ORDER BY longest_streak DESC;
```
The trick: subtracting a row number (as days) from consecutive dates yields a constant
`grp` for each unbroken run — the "gaps and islands" pattern. Be ready to explain *why*
that works; it's the whole point of the question.
