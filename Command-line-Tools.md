Notes based on talk by Josiah 

## Security!
For unsecured users.
Will make a checklist for 
1. Making sure that only the user has access to important files. 
2. Storing passwords in environment variables and using them in bash/python/R

## Handy tools
 - alias   - allows you to store a long command with a lot of 
 - crontab - show cron tasks (tasks which are run 
 - rsync   - synchronizes folders intelligently; note that trailing backslash after source folder will change its behavior- spend some time setting up a sample and trying it out.
 - screen  - like a remote desktop for the command line

## Watch your and other's CPU and Disk usage. 
 - df  - list of volumes and space
 - top - show active processes and amount of CPU and memory usage


## Notes on cluster computing for BIG jobs

Has not to date been enough of a demand to have a job management system to 

For good cluster computing, www.millenium.berkeley.edu - need a sponsor with a chartstring; roughly $0.08/CPU-hour
NSF scholarship gets automatic access to a network of clusters - Dan Sanchez coordinated access to that network.

Local db1 drive has 1TB; this does not get backed up. Attached Mac machine has partial backups, but we won't have access to this

Local db2 switch_gis databases get backups weekly; backups controlled from TIER server.  Checks the 

Data access within Postgres - 
 - If you put data in different databases, don't expect to be able to access it across databases
 - Schemas in Postgres work like databases in MySQL
 - GIS components from across schemas can get messy
 - Use Schemas to manage data
 - The command for using a schema is SET SEARCH PATH TO [SCHEMA(s)]
 - When creating a table need to specify a schema, otherwise it will be in the first schema in their search path, 
 - Best practice is to set the search path for each user so that if the user makes a mistake, the table will end up in the most likely correct schema. 


iPython -
Set up automated email alerts from servers - 
set up for system to check 

