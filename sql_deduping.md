# Deduping with SQL

## Using `ROW_NUMBER()` in a CTE to dedupe

Pattern:
```sql
WITH RN as
(
   SELECT  [some columns], ROW_NUMBER() OVER (PARTION BY [some columns] ORDER BY [some columns]) AS RN
           FROM [some tables]
)
SELECT RN.*
   JOIN ...
   WHERE RN = 1
;
```

The `ROW_NUMBER()` function adds a column where every row in a partition has a unique number.   The "partition" is
similar to grouping.   You give columns, or an expression, and the rows the results from the query are split
into "partitions" (some people say "buckets").

## `GROUP BY` and `DISTINCT`

This is the single most fundamental type of deduping.  If you group by some columns, the query returns
one row for each permutation of values  in that row.  `Null` is considered a single value.

`DISTINCT` is similar logic, it lists permutations with a shorter syntax and is less flexible.

In particular, `GROUP BY` lets you get aggregate information about columns for the rows that are in the groups.
E.g. if you have a table of end-of-month balances for accounts, you can say

`SELECT ACCOUNT, AVG(EOMB), MAX(EOMB), MIN(EOMB), COUNT(*)
FROM END_OF_MONTH_BALS`

`DISTINCT` can't get similar stuff, it can only list permutations of columns. Saying
```sql
SELECT DISTINCT x, y, z FROM T
```
Is the same as
```
SELECT x, y, z FROM T GROUP BY x, y, z
```

`DISTINCT` is more often used in interactive data exploration than in production code,  but there  is
nothing wrong with using it.  On some databases, it will be faster than an equivalent `GROUP BY`.
