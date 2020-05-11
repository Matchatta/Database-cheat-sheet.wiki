# Trigger, View, Store procedure
## Trigger
### Create
```sql
CREATE TRIGGER trigger_name
ON table_name | view_name
{AFTER, FOR, INSTEAD OF} UPDATE | INSERT | DELETE
AS
BEGIN
    DECLARE @valiable
    SET @varliable = ....--up to you
    --Your code
END
```
### Alter
```sql
ALTER TRIGGER trigger_name
ON table_name | view_name
{AFTER, FOR, INSTEAD OF} UPDATE | INSERT | DELETE
AS
BEGIN
    DECLARE @valiable
    SET @varliable = ....--up to you
    --Your code
END
```

### Delete
```sql
DROP TRIGGER trigger_name
```
---
## View
### Create
```sql
CREATE VIEW view_name AS
SELECT *
FROM table_name
WHERE condition
```
### Update
```sql
REPLACE VIEW view_name AS
SELECT *
FROM table_name
WHERE condition
```
### Delete
```sql
DROP VIEW view_name
```
---
## Store procedure
### Create
```sql
CREATE PROCEDURE procedure_name [@variable type]
AS
sql_statement
GO
```
### use
```sql
EXEC procedure_name @variable = data
```
### Delete
```sql
DROP PROCEDURE procedure_name
```