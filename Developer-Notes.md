------
Docker Notes
- [Oracle Container]()
- [Wildfly Container]()
------
# Docker Notes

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

## Wildfly Container

We need to add both configuration and a deployment artifact to the Wildfly container.  We can either:
  1. build a new container based off of a published wildfly container with copies of our config and deployment artifact already included or 
  1. mount configuration and deployment artifact at runtime (bind volume).   

Building your own container means any changes require re-building the container, whereas mounting configuration directories / files is more dynamic.  For development, having to rebuild the entire container each time is a no-go so it seems volume bind mount is the way to go.   

However, Windows bind mounts into Linux Container of Wildfly configuration and artifacts doesn't work, likely due to the hacky way Windows Subsystem for Linux (WSL) version 2 filesystem and Linux filesystem inside container communicate - the timestamps reported are often off by a tiny bit (milliseconds?), but enough to fool the Wildfly deployment scanner into deploying the artifact non-stop in an endless loop.  This phenomenon is hinted at in the [Microsoft WSL 2 Issue tracker](https://github.com/microsoft/WSL/issues/4114),  in the [Docker Desktop for Windows issue tracker](https://github.com/docker/for-win/issues?q=is%3Aissue+is%3Aopen+wsl+2+time+date), and [Wildfly Container issue tracker](https://github.com/jboss-dockerfiles/wildfly/issues/144).  It's not exactly a bug in that there are literally two separate "computers" running and their notion of time isn't absolutely exactly synced perfectly (and even the tiniest bit off confuses the heck out of the deployment scanner - container time may always differ by 1 millisecond in the future, which causes re-deployment loop).  The solution so far is literally to just use Linux.  Even on Windows - use Linux.  This means run Docker Desktop from within WSL 2, which thankfully some IDE's running in Windows support doing (Visual Studio Code and IntelliJ for example).