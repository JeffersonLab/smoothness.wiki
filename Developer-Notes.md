------
Docker Notes
- [Oracle Container](https://github.com/JeffersonLab/smoothness/wiki/Developer-Notes#oracle-container)
- [Keycloak Container](https://github.com/JeffersonLab/smoothness/wiki/Developer-Notes#keycloak-container)
- [Wildfly Container](https://github.com/JeffersonLab/smoothness/wiki/Developer-Notes#wildfly-container)
------
# Docker Notes

## Oracle Container

See: [Oracle XE Container Docs](https://hub.docker.com/r/gvenzl/oracle-xe)

The Oracle XE Docker Container has a few important considerations:
- It's over 1.5GB download
- It may take a minute to run "db setup" the first time
- To avoid the "db setup" time cost each time you run, it may not be practical to run the container fresh each time like most containers, and instead you may want to cache the built database files on a mount (this makes things more complicated though).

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
@/container-entrypoint-initdb.d/01_users.sql
```

**Note**: On Linux the "db setup" step results in the directory oradata at the volume mount point being created with root permission, then later the container will attempt to write to that directory as a different user (and fail).   This isn't an issue on Windows.   The workaround for now is to create the ordata directory in advance with `sudo chmod 777 oradata` permissions.  The owner must also be "oracle:oinstall", which corresponds to uid/gid 54321:54321: `chown -R 54321:54321 oradata`.  The errors that you get if you don't do this are not intuitive.  This appears to be a hotly debated topic in Docker, with some complex workarounds like custom entrypoint scripts / base containers that accept UID arguments to run the container with same UID as host user.

**Note**: The "IF NOT EXISTS" clause doesn't work in Oracle, so if you need to re-run a script that has already been run at startup/setup try to ignore the already exists errors.

**Note**: Oracle has several official images, but they require login to access from DockerHub, or are older versions with painful management on oracle private repo:  https://container-registry.oracle.com/

## Keycloak Container
We want to easily [import/export](https://www.keycloak.org/docs/latest/server_admin/index.html#assembly-exporting-importing_server_administration_guide) a test realm of "dummy" data.  The docker container will handle the import for us if you provide realm json file with the KEYCLOAK_IMPORT environment variable.   However, the export feature in the Keycloak admin GUI is basically worthless because it does a partial export, excluding all users, all passwords, and scrambles confidential client credentials.   However, you can run a separate instance of Keycloak on a different port that will do the export of all real data - they call this a "migration".  So once you've configured the test realm like you want, do the following to export:

1. Get shell on container
```
docker exec -it keycloak bash
```

2. Run a second instance of Keycloak just to do export (replace "test-realm" with your realm name if different)
```
/opt/jboss/keycloak/bin/standalone.sh \
-Djboss.socket.binding.port-offset=100 \
-Dkeycloak.migration.action=export \
-Dkeycloak.migration.provider=singleFile \
-Dkeycloak.migration.realmName=test-realm \
-Dkeycloak.migration.usersExportStrategy=REALM_FILE \
-Dkeycloak.migration.file=/tmp/realm.json
```

3. Wait for export to run then kill keycloak after it's started up and past export step
```
...
<ctrl-C>
```

4. From the host copy the file
```
docker cp keycloak:/tmp/realm.json .
```

## Wildfly Container

We need to add both configuration and a deployment artifact to the Wildfly container.  We can either:
  1. build a new container based off of a published wildfly container with copies of our config and deployment artifact already included or 
  1. mount configuration and deployment artifact at runtime (bind volume).   

Building your own container means any changes require re-building the container, whereas mounting configuration directories / files is more dynamic.  For development, having to rebuild the entire container each time is a no-go so it seems volume bind mount is the way to go.   

However, Windows bind mounts into Linux Container of Wildfly configuration and artifacts doesn't work, likely due to the hacky way Windows Subsystem for Linux (WSL) version 2 filesystem and Linux filesystem inside container communicate - the timestamps reported are often off by a tiny bit (milliseconds?), but enough to fool the Wildfly deployment scanner into deploying the artifact non-stop in an endless loop.  This phenomenon is hinted at in the [Microsoft WSL 2 Issue tracker](https://github.com/microsoft/WSL/issues/4114),  in the [Docker Desktop for Windows issue tracker](https://github.com/docker/for-win/issues?q=is%3Aissue+is%3Aopen+wsl+2+time+date), and [Wildfly Container issue tracker](https://github.com/jboss-dockerfiles/wildfly/issues/144).  It's not exactly a bug in that there are literally two separate "computers" running and their notion of time isn't absolutely exactly synced perfectly (and even the tiniest bit off confuses the heck out of the deployment scanner - container time may always differ by 1 millisecond in the future, which causes re-deployment loop).  The solution so far is literally to just use Linux.  Even on Windows - use Linux.  This means run Docker Desktop from within WSL 2, which thankfully some IDE's running in Windows support doing (Visual Studio Code and IntelliJ for example).

### standalone.xml File

It would be nice to simply volume mount just the standalone.xml file itself.  Docker allows single file mounts.  However, Wildfly occasionally will overwrite the standalone.xml with standalone.xml.tmp at runtime.  This is bad because deleting (moving and replacing) the root of a Docker volume mount causes Docker to get angry.   This results in:

```
java.nio.file.FileSystemException: /opt/jboss/wildfly/standalone/configuration/standalone.xml: Device or resource busy
```

The workaround is to mount the parent configurations directory.  Not great because it means you now must provide ALL the configuration files.  We have a `docker/wildfly` directory that has the static "template" of configuration to use.  However, instead of bind mounting that directory, we copy it (via Gradle task) to a `run` directory that is in .gitignore.  We do this because we want to separate static versioned files and files that are touched at runtime.  If you don't do this you'll have to constantly rollback changes to standalone.xml such as deployment entries, and if on a different OS than container then all line endings will have changed too. 

See: [Wildfly Docker standalone.xml mount](https://github.com/jboss-dockerfiles/wildfly/issues/70)

### Gradle War File Updating

Our Gradle build creates the war file in the build/libs directory.  We could simply mount build/libs as the bind volume, but this is problematic if you run Gradle "clean" target, as it will delete the build directory entirely.  This confuses the heck out of docker (when you delete the root of the volume mount).  To avoid this, we use a war.doLast directive to copy the war to a directory that isn't deleted on clean.

### Restarting Wildfly Container in Compose
Often you need to restart Wildfly without restarting the other containers (oracle database, keycloak).  The "docker compose down <service>" doesn't work as you'd expect (it removes ALL containers).  Use the following instead to restart wildfly container only:
```
docker-compose rm -svf wildfly && docker-compose up -d wildfly
```

Note: I'm currently constantly having to restart due to: [Wildfly Issue WFLY-16000](https://issues.redhat.com/browse/WFLY-16000)
