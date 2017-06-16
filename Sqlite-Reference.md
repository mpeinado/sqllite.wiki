# Common Command
## Database
**Connect to sqlite **
sqlite3 - connect to sqlite, master database


sqlite3 {Database Name} - connect to a given database 


**Disconnect from sqlite**

.quit

**Create Database**

sqlite3 Fitness.db

**List Databases**
.databases 

## Tables
**List Tables **

.tables

**View Table Structure**

.schema {TableName}

.schema Users


## Sqlite Scripts

**Execute sqlite script** 

.read {script.sql} - .read CreateUserTable.sql

