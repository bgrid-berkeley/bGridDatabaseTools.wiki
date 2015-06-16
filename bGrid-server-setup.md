## Installing Postgresql 
Followed instruction under PostgreSQL Apt Repository on http://www.postgresql.org/download/linux/ubuntu/. 

## Installing PostGIS
This had to be done separately for some reason. 
```bash 
sudo apt-get install postgresql-9.4-postgis-2.1
```

## Dumping data from switch 
First I had to dump the database to a file:
```bash
pg_dump -u [username] -h [hostname] 
```
