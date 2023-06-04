# Required Permissions

The folder currently has permissions for my username, needs to be changed - 

* `sudo` permissions for systemctl services - nginx & postgres-12 - on Vm012

* Front-end deployment artifacts - `/data/vue` - 

* IIIF server - on Vm013
```
/ocean/projects/hum160002p/shared/iiif-server/lab-iiif/nginx
```

*  `sudo` permisssions for scripts in `/usr/local/bin` - mainly to start/stop the backend app (`start_printprob` & `kill_gunicorn` respectively).  We no longer use the script for postgres from this directory - it is a systemctl service now, there's a separate page for this in this wiki.  No longer need the `backup_pg.sh` from this directory as well - refer to the separate page in this wiki for DB backups.