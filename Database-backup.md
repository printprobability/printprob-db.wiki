Currently, the database backups are done using the following script on Vm012 - 

```
/data/backup_pg.sh
```

The destination for the backup is -

```
/ocean/projects/hum160002p/shared/db_backups/
```

because the `Ocean` storage mount is the largest capacity storage we have.