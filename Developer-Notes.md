## Oracle Container

See: [Oracle XE Container Docs](https://container-registry.oracle.com/ords/f?p=113:4:17144232621584:::4:P4_REPOSITORY,AI_REPOSITORY,AI_REPOSITORY_NAME,P4_REPOSITORY_NAME,P4_EULA_ID,P4_BUSINESS_AREA_ID:803,803,Oracle%20Database%20Express%20Edition,Oracle%20Database%20Express%20Edition,1,0&cs=3SnuPyySjgrXWWn9QQzgGbQ2taC3atYnAcVOxDUiyXI4cauNrBmJaGruBM3_x-mddIZjA0H5kU3_9wsqUwksG5Q)

The Oracle XE Docker Container has a few important considerations:
- It's over 3GB download
- It takes over 5 minutes to run "db setup" the first time (on 2022 high-end hardware)
- To avoid the "db setup" time cost each time you run, it isn't practical to run the container fresh each time like most containers, and instead you must cache the built database files on a mount (this makes things more complicated).

1. Connect to container:
```
docker exec -it --user oracle oracle bash
```
2. Access SQL CLI
```
sqlplus / as sysdba
```
3. Execute script
```
@/docker-entrypoint-initdb.d/setup/01_users.sql
```

**Note**: The "IF NOT EXISTS" clause doesn't work in Oracle, so if you need to re-run a script that has already been run at startup/setup try to ignore the already exists errors.