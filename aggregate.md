# Aggregate function
We cannot select other column that is not in group by or aggregate function.
## AVG
```sql
SELECT AVG(column_name) FROM table_name
```
## MAX
```sql
SELECT MAX(column_name) FROM table_name
```
## MIN
```sql
SELECT MIN(column_name) FROM table_name
```
## SUM
```sql
SELECT SUM(column_name) FROM table_name
```
## COUNT
```sql
SELECT COUNT(DISTINCT column_name) FROM table_name
```
## GROUP BY & ORDER BY & HAVING
```sql
SELECT column_name(s) FROM table_name
WHERE condition
GROUP BY column_name(s)
HAVING condition
ORDER BY column_name(s) DESC | ASC
```