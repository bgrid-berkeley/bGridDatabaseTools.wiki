## Backup and Restore Manually 
Backups and restores are run from the bash command line instead of within PostgreSQL directly. 

To create a backup file run the bash command `pg_dump`, shown below.  The backup file is a list of sql commands that, when run in psql, restore all of the tables in the database, it is useful to store this file with a `.psql` suffix. It is useful to backup before running any major changes to the database structure. 
```bash 
pg_dump dbname > outfile.psql
```
For the bgrid database this looks like
```bash 
pg_dump bgrid > bgrid_bkup_[yourusername]_[dateandtime].sql
```


To restore the database call PostgreSQL to run the backup file into the database from the bash command line: 
```bash 
psql dbname < infile
```
You may need to adjust the above command to include appropriate hosts or users. 

A handy tutorial is provided here: http://www.postgresql.org/docs/8.1/static/backup.html
More detail is included here: http://www.postgresql.org/docs/9.1/static/app-pgdump.html

## Automated backups of bgrid
I will set up automated backups using the pgAgent addon to pgAdminIII. For now I will back up bgrid to a personal server. We will need to write a more sophisticated script (python?) to check and make sure that backups are complete and to delete old, unneeded backups. Hopefully Javier has some ideas for this. 
http://www.pgadmin.org/download/pgagent.php