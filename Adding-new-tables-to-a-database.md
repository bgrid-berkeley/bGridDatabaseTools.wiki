# General outline for uploading new tables
1. Decide on a schema (subdatabase) in which to upload your data.
2. If you need to, create this new schema and add it to your search path.
3. Create the table, defining all columns and data that will go into these columns. 
4. Load data into the table

## Creating a table and loading in a file 
This can be done in pgAdminIII, or from the command line. 
I will post some general code for creating tables at a later date
See this handy article:
http://web.archive.org/web/20101030205652/http://ensode.net/postgresql_csv_import.html

## Copy the results of a selection to a new table
The ```CREATE TABLE schemaname.tablename AS``` syntax will copy any output into a new table. For example, to copy the first 1000 rows of the hourly weather data into a user's personal scratch table:

```sql 
CREATE TABLE username."hourlyDataScratch" AS 
SELECT * FROM weather_forecastio."hourlyData" LIMIT 1000;
```

Creating new tables from selection may also be useful for time consuming queries on large tables that would need to be run often.  

