### 1. Record your Bitnobi Version Numbers.
If you already have Bitnobi deployed, upgrading to a new version with minor changes should only require stopping Bitnobi, pulling in new docker images and staring it again.

Every once in a while a new Bitnobi version may have structural changes in the backend image that require some migration steps. These are listed in the  [Release Log](#release-log) at the bottom of this page keyed by build date and version number.

Retreive the version numbers your Bitnobi to see if a migration step will be required after upgrading your Bitnobi images.
The steps are:
* Log into your Bitnobi UI as any user.
* Click on the user icon in the upper right hand corner of the UI and select `About App`. This will pop up a dialog box.
* Record the build date, Frontend version number (e.g. 0.2.3) and Backend version number (e.g. 0.5.6)

For the following steps use SSH to log into the server hosting Bitnobi, open a terminal window and change to the directory where Bitnobi is installed (e.g. `~/ra-bitnobi`) 

### 2. Backup Bitnobi

It is recommended that you backup the current state of Bitnobi just to be safe:
```
./stop.sh  # in older versions might be named ./stop-all.sh
sudo ./backup-bitnobi.sh
```
This will create a new xxx.tar.gz file in your backup directory.

### 3. Pull updated docker images
Login to the dockerhub repository using your assigned userid/password and then pull the desired image version to your server. The bitnobi-jupter and bitnobi-mongodb images rarely need to be replaced, but check [Release Log](#release-log) to confirm.
```
docker login
docker pull pvytas/ra-bitnobi-backend
docker rmi ra-bitnobi-backend
docker image tag pvytas/ra-bitnobi-backend ra-bitnobi-backend
docker pull pvytas/ra-bitnobi-frontend
docker rmi ra-bitnobi-frontend
docker image tag pvytas/ra-bitnobi-frontend ra-bitnobi-frontend
```

### 4. Run Migration if Needed
Check the [Release Log](#release-log) at the end of this page to see if the migration needed for this update and if any additional scripts need to be replaced. It is OK to skip versions (e.g. upgrade from BE v0.5.4 to v0.5.6) but it any of the intermediate versions have migration steps you will need to apply them.

To run the migration command:
```
./migrate-bitnobi-be.sh
```
Verify that migration was successful by looking at the log files:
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

### 5. Start Bitnobi
Restart the Bitnobi processes in the usual way:
```
./start.sh
```
Go to the logs directory and examine the server-out.log file. The start of this file should show a successful connection to MongoDB, and a vault status of "sealed":false. There should be no error messages.

# Release Log
The releases are summarized below based on build date:

**Friday July 10, 2020; FE 0.3.5; BE 0.5.6**
* bitnobi-jupyter and bitnobi-mongodb images unchanged
* New query builder for Workflow Canvas Select element. Added logic for AND and OR
* Hiding enterprise Bitnobi features not needed for Replica Analytics
* Improved horizontal scrolling in Preview pane

***

**Wednesday July 8, 2020; FE 0.3.4; BE 0.5.5**
* bitnobi-jupyter and bitnobi-mongodb images unchanged
* fixed and streamlined deployment scripts. Prior to migration delete old `.sh` scripts and replace with new versions:
```
cd
docker run --name temp-container-name ra-bitnobi-backend /bin/true
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts ra-bitnobi-v0.5.5
docker rm temp-container-name
cd ~/ra-bitnobi
rm *.sh
cp ../ra-bitnobi-v0.5.5/*.sh .
cd
rm -rf ra-bitnobi-v0.5.5
```
* rewrote the Workflow Canvas Importer to allow selecting column datatypes.
* Data Transfer (download) of .CSV creates filename of <export name><export description>.csv in your browser downloads directory.
* External directory restructured. migration required when moving from previous version by running `./migrate-bitnobi-be.sh`

***

**Friday June 22, 2020; FE 0.3.2; BE 0.5.4**
* Initial build customized for Replica Analytics for live demo on June 24, 2020.


