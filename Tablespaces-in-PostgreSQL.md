## What is a tablespace? 
A tablespace is a pointer to a directory on your machine where PostgreSQL stored the data in a table or indes.   On Peter's bgrid.lbl.gov server there are effectively two disks, one fast solid state drive (SSD), and four spinning hard drive that are mounted (using RAID5) as one hard drive with redundancies. 

## Tablespaces on bgrid
We will have two tablespaces in PSQL on the bgrid server
1. 'ts_harddisk' is the tablespace pointing to a directory on the hard disk and 
2. 'ts_ssd'      is the tablespace pointing to a directory on the SSD. 

Following the advice on a message board (link below) we will store all data on the spinning drive and the indexes on the SSD. If we have a table with relatively little data (to the storage space of the SSD) which get read and written to a lot, we can store it on the SSD as needed. Tables can also be moved to the SSD temporarily "as needed." 

##