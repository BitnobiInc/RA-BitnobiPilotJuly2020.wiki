### 1. Backup Bitnobi
Change to the directory where Bitnobi is installed (e.g. `!/ra-bitnobi`). It is recommended that you backup the current state of Bitnobi just to be safe:
```
./stop-compose.sh
sudo ./backup-bitnobi.sh
```
This will create a new xxx.tar.gz file in your backup directory.

### 2. Pull updated docker images
Login to the dockerhub repository using your assigned userid/password and then pull the following images to your server.
```
docker login
docker pull pvytas/ra-bitnobi-backend
docker pull pvytas/ra-bitnobi-frontend
docker pull pvytas/bitnobi-jupyter
docker pull pvytas/bitnobi-mongodb
```
The pull requests can take a few minutes to complete. Once they are available use the following docker commands to give them an alternative set of tags:
```
docker image tag pvytas/ra-bitnobi-backend ra-bitnobi-backend
docker image tag pvytas/ra-bitnobi-frontend ra-bitnobi-frontend
docker image tag pvytas/bitnobi-jupyter bitnobi-jupyter
docker image tag pvytas/bitnobi-mongodb bitnobi-mongodb
```

### 3. Run Migration

If your Bitnobi installation does not have a `migrate-bitnobi-be.sh` command, extract it from the `ra-bitnobi-backend` image:
```
docker run --name temp-container-name ra-bitnobi-backend /bin/true
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts/migrate-bitnobi-be.sh .
docker rm temp-container-name
```
Now run the migration command:
```
./migrate-bitnobi-be.sh
```
Verify that migration was successful by printing out the log files:
```
more logs/migration-error.log
more logs/migration-out.log
```
The migration-error.log should be empty and the migration-out.log file should display something like:
```
info: executing require() on all .js files in app/models ...
info: executing require() on all .js files in migration/migration-scripts ...
info: Checking if migration required for 'export fix' for Issue #342
info: Empty source collection or OwnerId's already exists in the documents - Skipping migration for 'export fix' for Issue #342
info: ====================================================================
info: All migrations completed
info: ====================================================================
```
Note that the migrations test if an action is needed before performing it. Running the migration a second time will have no effect.

### 4. Start Bitnobi
Restart the Bitnobi processes in the usual way:
```
./start-compose.sh
```
Go to the logs directory and examine the server-out.log file. The start of this file should show a successful connection to MongoDB, and a vault status of "sealed":false. There should be no error messages.
