## Backup database (using 'mongodump')
- In shell, type the following
```
mongodump -h <hostname> --port <port_number> -d <backup_db_name> -o <backup_output_path>
```



## Restoring database (using 'mongorestore')
- In shell, type the following
```
mongorestore -h <hostname> --port <port_number> -d <restore_db_name> (--drop) <database_dump_path>
```