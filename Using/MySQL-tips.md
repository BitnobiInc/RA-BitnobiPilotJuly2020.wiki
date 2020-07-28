
### How to rename a database

create the new empty database, then rename each table in turn into the new database. Deleted the old database when done.
```
CREATE DATABASE new_db;
RENAME TABLE old_db.table TO new_db.table;
DROP DATABASE old_db;
```

### List databases and tables
```
# list all tables from database 'sakila':
SELECT table_name FROM information_schema.tables WHERE table_type = 'base table' AND table_schema = 'sakila' ;

# list all databases and tables:
SELECT table_schema, table_name FROM information_schema.tables WHERE table_type = 'base table' ;

# list all database names:
SELECT schema_name FROM information_schema.schemata;
```


