## Backup and Restore Manually 
Backups and restores are run from the bash command line instead of within PostgreSQL directly. 

To create a backup file run the bash command `pg_dump`, shown below.  The backup file is a list of sql commands that, when run in psql, restore all of the tables in the database, it is useful to store this file with a `.psql` suffix. It is useful to backup before running any major changes to the database structure. 
```bash 
pg_dump dbname > outfile.psql
```



A handy tutorial is provided here: http://www.postgresql.org/docs/8.1/static/backup.html
More detail is included here: http://www.postgresql.org/docs/9.1/static/app-pgdump.html