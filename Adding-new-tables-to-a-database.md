# Outline for uploading new tables
1. Decide on a schema (subdatabase) in which to upload your data.
2. If you need to, create this new schema and add it to your search path.
3. Create the table, defining all columns and data that will go into these columns. 
4. Load data into the table


## Schemas
Schemas can be considered "subdatabases" in which tables can be assigned. They are useful for (1) keeping the database tidy in that we can tell how dtaabases are grouped by looking at their schema, and (2) controlling access to databases that may fall under non-disclosure agreements etc. 

If starting a new project, please first create a schema in the bgrid database using the following command, then set the authorization to "bGrid" so that other members of the group can access it.  If you're planning on uploading sensitive data you will need to create a separate group for authorization. Authorizations can be changed after creation.

Here is the command for creading a new schema with an authorization (http://www.postgresql.org/docs/8.1/static/ddl-schemas.html)
```psql
CREATE SCHEMA schema_name AUTHORIZATION group_or_user_name; 
```

### Referencing tables in a schema
This is very simple, you just have to reference your table as ``schemaname.tablename``.

I.e., if you are uploading a table of California Zip Code Tabulation Area Polygons (ca_zcta_poly) to the schema containing GIS data (gis_data). You would reference the table as ``gis_data.ca_zcta_poly``.


### Referencing tables in a schema
This is very simple, you just have to reference your table as ``schemaname.tablename``.

I.e., if you are uploading a table of California Zip Code Tabulation Area Polygons (ca_zcta_poly) to the schema containing GIS data (gis_data). You would reference the table as ``gis_data.ca_zcta_poly``.


### Updating the "search_path" 
The search path is a list of schemas that you use, in order of importance. This list is important for a few reasons

* If you ever forget to include the schema name when creating a table is will be places in the first schema on your search path.
* If you ever forget to include the schema name when referencing a table, it psql will choose the first matching table in the search path.
* Many simple tools will only return values for schemas in your search path (i.e. \dt will only list tables for schemas in your search path). 

When you add a new schema you should add it to your search path. If it is going to be your primary schema it should go first. 

For example, first you can check the existing search path
```sql
SHOW search_path;
```
```
   search_path    
------------------
 public, topology
(1 row)
```

Then update it to include your new schema
```sql
SET search_path TO gis_data,public,topology;
```
```
SET
```

Then check again
```sql
SHOW search_path;
        search_path         
----------------------------
 gis_data, public, topology
(1 row)
```

## Creating and populating a table
This can be done easily in pgAdminIII, or from the command line. 
See this handy article:
http://web.archive.org/web/20101030205652/http://ensode.net/postgresql_csv_import.html
