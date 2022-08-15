# Deduping with SQL

Using `ROW_NUMBER()` in a CTE to dedupe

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

