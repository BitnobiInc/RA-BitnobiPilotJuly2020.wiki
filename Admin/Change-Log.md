The releases are summarized below based on build date. Unless otherwise noted, docker images for `bitnobi-jupyter` and `bitnobi-mongodb` remain unchanged.

To check the build version of Bitnobi that you are currently using:
* Log into your Bitnobi UI as any user.
* Click on the user icon in the upper right hand corner of the UI and select About App. This will pop up a dialog box with version details. 

***

**Thursday October 20, 2022; FE:0.8.9-hf5; BE:0.8.9-hf8 built from replica-synthesis-2.4 branch**
* fixed a defect that allowed a workflow to be edited while still running [BITP-1069]. Certain editing operations while the workflow is running could cause unexpected failures if any underlying files (e.g. uploaded .csv, uploaded synthesis plan, etc.) are modified. In previous releases Bitnobi had a test that prevented this action, but this was accidentally removed while reworking the Workflow List display.

***

**Friday October 14, 2022; FE:0.8.9-hf4; BE:0.8.9-hf7 built from replica-synthesis-2.4 branch**
* the previous fix for issue [BITP-1068][BIT-268] that deleted the temporary files before sending Preview Data to Synthesis block still resulted in the Synthesis input file being deleted during workflow execution on Joy's server. For some inexplicable reason the file deletion is being delayed by many seconds. Instead of renaming the input file for Synthesis Preview Data generation, we now put in a new temporary folder so that the name in the synthesis_plan file will still match the input file name. This temporary folder is not used during Workflow execution so this should fix the “ENOENT: no such file or directory“ error.

***

**Wednesday October 12, 2022; FE:0.8.9-hf4; BE:0.8.9-hf6 built from replica-synthesis-2.4 branch**
* the previous fix for issue [BITP-1068][BIT-268] was causing ReplicaSynthesis validation errors when the synthesis plan file name did not match the input file name. Reverted the input file name workflow editor preview data generation to previous scheme, but moved the temporary file clean up to happen before preview data is returned to the UI. This fixes the file name validation issue.

***

**Friday October 7, 2022; FE:0.8.9-hf4; BE:0.8.9-hf5 built from replica-synthesis-2.4 branch**
* fixed issue "workflow with synthesis fails intermittently on edit and run" [BITP-1068][BIT-268]. Problem was caused by a temporary file used for the Synthesis block in the workflow editor preview data generation conflicting with a file name used during workflow execution. These files now have different names.

***

**Monday October 3, 2022; FE:0.8.9-hf4; BE:0.8.9-hf4 built from replica-synthesis-2.4 branch**
* fixed workflow canvas save behaviour to update the "Last Modified Date" property of the workflow [BITP-1074][BIT-264]. Previously saving the workflow canvas did not update the modified date.
* fixed issue "If the description in the workflow list is too large it pushes the other fields off the screen" [BITP-1048]. Modified the Workflows list display to truncate the "name" and "description" columns after 25 characters. Editing the workflow properties displays the complete "name" and "description" strings.

***

**Friday September 30, 2022; FE:0.8.9-hf3; BE:0.8.9-hf3 built from replica-synthesis-2.4 branch**
* fixed behaviour of "Last Execution Date" column in Workflow section [BITP-1074][BIT-264]. If a workflow has not been run successfully, the "Last Execution Date" will be displayed as "---". Still working on the "Last Modified Date" column issues.
* added a button in the UI Data Transfer section to Download Logs [BITP-1073]. 
This button is visible only to admin users and downloads a text file containing the last 100 lines from each log file. 
The number of lines can be adjusted with the new environment variable `BITNOBI_LOG_REPORT_LAST_NUM_LINES`. 
* fixed issue "Data Transfer for utility report should only show sources that have utility reports" [BITP-1070][BIT-267]. 

***

**Thursday July 28, 2022; FE:0.8.9-hf2; BE:0.8.9-hf2 built from replica-synthesis-2.3 branch**
* hid the "Number of preview rows" field for the Simulator configuration dialog. [BIT-265]

***

**Wednesday July 27, 2022; FE:0.8.9-hf1; BE:0.8.9-hf2 built from replica-synthesis-2.3 branch**
* fix for "preview rows setting not working for Simulator block" [BITP-1029, BIT-265]. This issue was caused by a typo in composing the path of a temporary .csv file thereby messing up Preview Data creation. For the Simulator block the default is 50 preview rows, and user input for this field is clipped to [1..50].
* fix for "default number of records for Synthesis doubles the number of rows" [BITP-1030, BIT-266]. Normally each Workflow block will delete its temporary input collection after the block operation is complete. But this was removed for Synthesis block because if it is attached to a Privacy Assessment block this needs the temporary input collection from Synthesis too. Because the temporary collection was not deleted, it kept growing with each workflow execution. The fix was to add an extra call at the end of workflow execution to delete all temporary collections for that workflow. Also added an action on Bitnobi startup to delete any temporary collections (with names having the prefix "data-") that might have been created from previous releases.
 
***

**Wednesday July 20, 2022; FE:0.8.9-hf1; BE:0.8.9-hf1 built from replica-synthesis-2.3 branch**
* fix for "entitites.name in uploaded synthesis plan does not match cell.id" [BITP-1026, BIT-249]
* fix for description text for "Audit" and "Result" blocks in Workflow Canvas [BIT-252, 253]

***

**Wednesday July 13, 2022; FE:0.8.9; BE:0.8.9 built from developer branch**
* updated base images for ra-bitnobi-backend and ra-bitnobi-frontend to reduce Snyk vulnerabilities.
* fixed "Synthesis should create fake preview if input fails validation" [BITP-900][BIT-213]

***

**Tuesday July 12, 2022; FE:0.8.8; BE:0.8.7 built from developer branch**
* fixed "Select Sampling Method should be populated from Variables response" [BITP-1024][BIT-243]. 
The previous implementation "hard wired" the values for the "Select Sampling Method" dropdown list in Synthesis Plan > Variables.
This is now populated dynamically from the `setting_properties.values_allowed` array returned in the rs-api call 
to `GET /v1/jobs/{job_id}/synthesis-variables`. 

***

**Monday July 11, 2022; FE:0.8.7; BE:0.8.7 built from developer branch**
* implemented "add additional User Content input parameter to Re-identification Risk block" [BITP-1023][BIT-247]
* fixed Data Transfer to JupyterHub to support larger files [BITP-734]. Previously this was limited to about 10 MB. 
We found a JupyterHub extension that allows a file to be uploaded in “chunks” using multiple API calls per file.
Tested by uploading a MEDIUMFILE.csv result set (350 MB).

***

**Monday June 27, 2022; FE:0.8.4; BE:0.8.4 built from developer branch**
* fixed "Data Transfer to JupyterHub adds extra comma on every 20th line of .csv file." [BITP-995]

***

**Wednesday June 22, 2022; FE:0.8.3; BE:0.8.3 built from developer branch**
* updated User Management section of Admin manual to describe the new user expiry date feature (https://github.com/BitnobiInc/RA-BitnobiPilotJuly2020/wiki/User-Management#set-an-expiry-date-for-a-user).
* added new Deployment Diagram to Deployment manual (https://github.com/BitnobiInc/RA-BitnobiPilotJuly2020/wiki/Deployment-Diagram)
* fixed "old workflows display misleading elapsed time values" [BITP-980] [BIT-245]. At Bitnobi startup, we search for the workflow execution blocks that do not have the new format introduced in 0.8.0 and set their Elapsed Time to 0.
* Add environment variable for frequency of polling for user expiry [BITP-979]. At startup Bitnobi checks environment variable EXPIRE_USER_SERVER_POLLING_INTERVAL_SEC to set the polling period in seconds. If not specified a 10 second interval is used. Updated Admin manual section on Backend configuration ( https://github.com/BitnobiInc/RA-BitnobiPilotJuly2020/wiki/Backend-Configuration )

***

**Monday June 20, 2022; FE:0.8.2; BE:0.8.2 built from developer branch**
* fixed "Error editing user attributes in UI" BITP-985. An unexpected side effect of adding an new expiryDate element to the user object was an API validation failure after editing user attributes and attempting to save. This is now fixed.
* updated command line tools section of Admin manual to describe the new expiry date feature for `bulk-create-user.sh` command (https://github.com/BitnobiInc/RA-BitnobiPilotJuly2020/wiki/Command-Line-Tools#bulk-user-create-command)

***

**Wednesday June 15, 2022; FE:0.8.1; BE:0.8.1 built from developer branch**
* modified Bitnobi start and stop scripts to work with new "docker compose" [BITP-984]
* set Auto expiration for a new user[BITP-359][BIT-23]
* Implemented a calendar for user expiry date. [BITP-921]
* fixed "health status tab should display ReplicaSynthesis icon" [BITP-902][BIT-146]
* fixed "add a "Sampling method" dropdown in the Synthesis Plan > Variables dialog" [BITP-918][BIT-243]
* fixed "execution time set to zero when workflow hits an error" [BITP-983][BIT-193]
* Add user expiry field to bulk-user-create command [BITP-978]. You may want to update the "~/ra-bitnobi/tools" directory with the latest
sample file and commands. This can be done while the ra-bitnobi containers are running:
```
cd ~/ra-bitnobi
rm -rf tools
docker cp ra-bitnobi-backend:/home/Bitnobi-V1/hostScripts/tools .
```

***

**Tuesday June 7, 2022; FE:0.8.0; BE:0.8.0 built from developer branch**
* fixed issue "Local element allows selecting workflow in Ready state." [BITP-886]
* fixed issue "'Select a Delimiter or Type Custom' box showing in red color after clicking on it" [BITP-896][BIT-242]
* fixed issue "Description field in Create Workflow should be marked as mandatory" [BITP-877][BIT-234]
* improved workflow progress display [Epic BITP-834][BIT-193,237] 
  * Replaced the workflow progress bar with an "Elapsed time" column that is updated every 10 seconds.
  * Clicking on workflow status for an “In Progress” workflow opens a “Workflow Progress” dialog displaying a vertical status tracker showing the sequence of workflow steps, which ones are complete and which one is currently running.
  * The status field in the workflow progress dialog displays more detail for the currently executing workflow element (e.g. current Job status for a Synthesis element execution).
  * added columns for workflow “modified date”, “last run date”. These are hidden by default but the user can enable them if desired.
  * if there is a workflow execution error, the workflow status dialog shows an error status for the step that failed. Error details are displayed at the bottom of the dialog
* fixed issue "Update Audit hint message" [BITP-903][BIT-144]
* fixed issue "update Replica product info link on signin page" [BITP-920]. Changed the Replica product link to https://replica-analytics.com/solutions/
* fixed issue "Select Operation not able to handle whitespace in row matching string" [BITP-853][BIT-219]
* fixed issue "The input options dropdown menu in the script block should be alphabetized to match the order of the preview" [BITP-885]
* fixed issue "Restrict Workflow Canvas to allow only one Synthesis operator." [BITP-901][BIT-188]

***

**Tuesday May 17, 2022; FE:0.7.15; BE:0.7.15 built from developer branch**
* fixed issue "persist workflow last_error in workflows collection" [BITP-874]. 
Previously when a workflow execution failed, the error details were sent to the FE, but not persisted to MongoDB.
As a result when the browser page was refreshed, Options > Info only displayed a generic error with no details of where it failed.
* fixed issue "vault unseal sometimes fails on ra-bitnobi startup" [BITP-876]. Now that backend is build from an Alpine base, bash shell is no longer available inside the container. I noticed that sometimes after restarting ra-bitnobi that the vault does not get unsealed. The first symptom is that the "About App" says that replicasynthesis is not available. The `server-out.log` shows that there is an error fetching the bearerToken from vault and the initialization shows that the vault is still sealed. Tracked down the issue to `startScript.sh` which is run after container startup, then noticed that it was still using bash style syntax for "if" statements and "for" loops. Converted to the syntax supported by the busybox shell in Alpine linux.

***

**Monday May 16, 2022; FE:0.7.14; BE:0.7.14 built from developer branch**
* fixed issue "disable 'Create Synthesis Plan' button until process is complete" [BITP-875]. Previously a user could launch multiple cloned workflows from the same Synthesis > Variables tab. 
* changed the base image for ra-bitnobi-backend to node:16-alpine to reduce Snyk vulnerability count. Alpine is a very stripped down version of linux that does not have Glibc and GNU Core utilities. This required changing not just the build scripts but also initialization and runtime scripts to work without bash and finding a version of OPA component that works without glibc libraries.

***

**Friday May 13, 2022; FE:0.7.13; BE:0.7.13 built from developer branch**
* determined the root cause of the memory leak behind "Mac Chrome crashes with 'Aw, Snap!' while waiting for Synthesis Plan to be created" [BITP-865][BIT-220] and provided a better fix.
* fixed "display clone workflow for 'In Progress' or 'Error' status" [BITP-872]. 
* changed the base image for ra-bitnobi-frontend to nginx:1.21-alpine to reduce Snyk vulnerability count.

***

**Thursday May 12, 2022; FE:0.7.12; BE:0.7.12 built from developer branch**
* fixed "Workflow column headings scroll off the screen" [BITP-864]
* fixed "Running a workflow after creating Synthesis Plan sometime displays a bogus Cloned workflow entry" [BITP-869][BIT-223, 236]
* quick fix for "Mac Chrome crashes with 'Aw, Snap!' while waiting for Synthesis Plan to be created" [BITP-865][BIT-220]. 
We have not determined the root cause of the memory leak, but this seems to fix it.

***

**Tuesday May 10, 2022; FE:0.7.11; BE:0.7.11 built from developer branch**
* fixed typo in one-input Privacy tooltip [BITP-829][BIT-211]
* fixed "refreshing Dashboard page should display idle loop and blank page while reinitializing" [BITP-862][BIT-232]
* fixed "Notification amount flashes to "over 30" on screen reload" [BITP-857][BIT-207]


***

**Friday May 6, 2022; FE:0.7.10; BE:0.7.10 built from developer branch**
* fixed "Workflows that create a simulator should have an accessible result set" [BITP-836][BIT-189]
* fixed "fetch Re-identification Assessment report as .zip file" [BITP-863][BIT-230]. Version 2.2.0a1 of replicasynthesis API requires that the Re-ID Privacy report now be retreived as a .zip file instead of the previous .html format.

***

**Monday May 2, 2022; FE:0.7.9; BE:0.7.9, bitnobi-mongodb:0.7.9 built from developer branch**
* fixed "Incorrect spelling for 'Description' in Error Messages" [BITP-859][BIT-158]
* fixed "typo in Simulator selection error message" [BITP-860][BIT-190]
* fixed "Update Upload block hint message" [BITP-858][BIT-222]
* implemented "Data Transfer for Utility Assessment reports" [BITP-852][BIT-224]. 
* added new Re-ID Risk element in workflow editor to perform Re-Identification Risk Assessment. [BITP-864][BIT-225]. Note that when upgrading a previous Bitnobi deployment, migration is necessary to add the new element to the Policy Resources. Otherwise the "Re-ID Risk" block will not be visible in the workflow palette. 
Run the `./migrate-bitnobi-be.sh` command and you will be presented with 3 options
```
0 - clean-up-collections-and-external-folder.js
1 - update-preloaded-simulators.js
2 - update-user-resources.js
```
Select option 2 to fix up the Resources for existing Policies. The other two options should not be used at this time. Running option 0 will delete all Bitnobi contents except for user accounts and policies. This is sometimes useful for testing purposes Running option 1 should have no effect unless you have a really old build (before October 18, 2021).
The admin user will then need to use the Resource Editor to enable the "Re-ID Risk" block for specific Policies.

***

**Friday April 22, 2022; FE 0.7.8; BE 0.7.8 built from developer branch**
* fixed "Uploader dialog Apply fails on second edit of headless property" [BITP-702]
* fixed "simulator not ready when workflow is complete" [BITP-835]
* fixed "after upload attachment error, Synthesis element stuck in error state" [BITP-797]
* fixed "main pages do not persist column selection" [BITP-803][BIT-145]
* fixed "workflow status icons not refreshing correctly." [BITP-710][BIT-173]
* fixed "cannot display a shared report from another user" [BITP-669]
* fixed “access tokens should be hidden in browser“ [BITP-825][BIT-204, 205]. Access token is no longer being persisted to browser Local Storage. 
* fixed vulnerabilities reported by dockerhub scan of ra-bitnobi-backend [BITP-817] [BIT-196, 228]. Now uses node:16-bullseye-slim as a base image in the Dockerfile and also installs OS patches during docker build.
* fixed vulnerabilities reported by dockerhub scan of ra-bitnobi-frontend [BITP-818][BIT-196, 227]. Now uses nginx:1.21-alpine as a base image in the Dockerfile.

***

**Friday April 1, 2022; FE 0.7.6; BE 0.7.6  built from developer branch**
* fixed up error handling and error messages for Privacy Assurance operations.
* this build will be used as a basis for Replica Synthesis 2.1. 
A new branch "replica-synthesis-2.1" was created based on this code
and the new branch be used for delivering any "hotfixes" needed for ReplicaSynthesis 2.1

***

**Tuesday March 29, 2022; FE 0.7.5; BE 0.7.5  built from developer branch**

* fixed issue "Replica Dashboard shows incorrect number of Running Workflow" [BITP-830][BIT-206]. Note that the Dashboard counts do not auto-update, but show a snapshot of the workflow status at the time the screen is opened.
* updated Policy Assessment Workflow element tooltips [BITP-829][BIT-211]
* fixed issue "Workflow status not updated automatically" [BITP-828][BIT-200]. Note that there may be a delay of 1 to 5 seconds for updating workflow status after launching a workflow.
* added feature flag (env var) to enable Add/Link cells buttons in Workflow canvas editor [BITP-827]. Currently the Replica Analytics build disables our Accessibility enhancement buttons (Add/Link cells). Without these buttons, it is difficult to create Cypress tests that use the Workflow Canvas editor. Added new environment variable BITNOBI_ADD_LINK_CELLS to enable/disable this feature.
* fixed issue When logging out of one account and into another account on the same browser, the workflow list has bogus workflows from the previous user’s account. [BITP-821]
* fixed "Unary & Binary Privacy elements missing in Resources Management" [BITP-824]. 
When upgrading existing an existing `ra-bitnobi` deployment, the Resources for existing Policies will not have the
new Unary and Binary Privacy Assessment elements. A migration is required to fix this, with the following steps:
First two script files need to be updated:
```
cd ~/ra-bitnobi
./stop.sh
docker run --name temp-container-name ra-bitnobi-backend /bin/true
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts/migrate-bitnobi-be.sh .
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts/common.sh .
docker rm temp-container-name
```
Next run the updated `./migrate-bitnobi-be.sh` command and you will be presented with 3 options
```
0 - clean-up-collections-and-external-folder.js
1 - update-preloaded-simulators.js
2 - update-user-resources.js
```
Select option 2 to fix up the Resources for existing Policies. 
The other two options should not be used at this time.
Running option 0 will delete all Bitnobi contents except for user accounts and policies. This is sometimes useful for testing purposes
Running option 1 should have no effect unless you have a really old build (before October 18, 2021)

***

**Friday March 25, 2022; FE 0.7.4; BE 0.7.4  built from developer branch**
* new "unary Privacy Assessment" and "binary Privacy Assessment" elements added to Workflow Canvas and Data Transfer for Privacy Assessment report [Epic BITP-787]. **Note:** there is a issue that these new elements will not be visible for users matching existing Policies. We are working on a migration script to update existing Policy Resources. Workaround is for admin user to create a new Policies and then "Unary Privacy Assessment" and "Binary Privacy Assessment" will appear in the corresponding Resources selection list. (migration added in FE 0.7.5; BE 0.7.5)

***

**Tuesday March 22, 2022; FE 0.7.3; BE 0.7.3  built from developer branch**
* fixed "csv Data Transfer only works for first download" [BITP-816]
* fixed "remove '/v1' from Replica Analytics Base URL" [BITP-814]

***

**Wednesday March 16, 2022; FE 0.7.2; BE 0.7.2  built from developer branch**
* fixed "running a workflow causes UI to expand all Groups" [BITP-806]
* implemented "store RA bearerToken in vault" [BITP-808]. Previously each of the 7 Bitnobi processes that make calls to the Replica API were each doing their own login (i.e. `POST /v1/token`) and managing their own copy of a bearerToken. Unfortunately when one process created a new token, it invalidated the tokens of all the other processes, causing HTTP 401 errors and frequent Replica logins. This fix persists the bearerToken in the central Hashicorp Vault so that all Bitnobi processes can share it and eliminates un-necessary Replica logins.
* implemented "remove '/v1' from Replica Analytics Base URL" [BITP-814]. In the previous Replica Synthesis API, all the API calls began with ‘/v1’ so we made this part of the base URL which is set in an environment variable, for example:
```
REPLICA_ANALYTICS_BASE_URL=https://35.171.249.68/v1
```
In the latest Replica Synthesis 2.1.0 API Draft document there is now a call that starts with ‘/v2’ -  '/v2/jobs/processing/preview'. We modified the Bitnobi code to append the '/v1' or '/v2' suffix as appropriate to the base URL. If upgrading an existing Bitnobi installation you will need to edit your `~/ra-bitnobi/config/bitnobi_env.list` file to remove the trailing '/v1' then restart Bitnobi:
```
REPLICA_ANALYTICS_BASE_URL=https://35.171.249.68
```

***

**Friday March 11, 2022; FE 0.7.1; BE 0.7.1  built from developer branch**
* fixed “can create user with single char but cannot login” [BITP-793]
* fixed “No error when attempting to download expired Data Source.“ [BITP-805]
* fixed “state of Data Transfer not being persisted“ [BITP-807]
* fixed “Pressing Save in Synthesis Plan dialog deletes Preview Data“ [BITP-801]. Part of this change hides the "Synthesis Plan" button until a successfull "Select Operation" on the Synthesis element has generated some preview data. Once there is preview data, the "Synthesis Plan" button becomes available.
* fixed “workflow status not updated if in another UI section“ [BITP-799]
* display workflow name in Option dialog box titles [BITP-677]
* fixed “csv Data Transfer shows no progress while downloading file.“ [BITP-750] by replacing the Data Transfer progress bar with a “status” column that is dynamically updated. Also fixed “state of Data Transfer not being persisted“ [BITP-807]
* implemented "Data Transfer create button should automatically start the transfer" [BITP-694]

***

**Friday February 11, 2022; FE 0.7.0; BE 0.7.0  built from developer branch**
* now uses a worker pool to run workflows. If upgrading an existing Bitnobi installation the following steps are required.

First upgrade docker-compose to version 1.29.2:
```
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```
Then stop bitnobi and pull in new docker images for `ra-bitnobi-backend` and `ra-bitnobi-frontend` then copy over the new `docker-compose-bitnobi.yml` file. If you customized the `docker-compose-bitnobi.yml` (e.g. added a signed certificate) then make a backup copy for reference, and you will need to edit your new `docker-compose-bitnobi.yml` file in the same way:
```
cd ~/ra-bitnobi
./stop.sh

docker rmi ra-bitnobi-backend 
docker pull bitnobico/ra-bitnobi-backend
docker tag bitnobico/ra-bitnobi-backend ra-bitnobi-backend
docker rmi bitnobico/ra-bitnobi-backend

docker rmi ra-bitnobi-frontend 
docker pull bitnobico/ra-bitnobi-frontend
docker tag bitnobico/ra-bitnobi-frontend ra-bitnobi-frontend
docker rmi bitnobico/ra-bitnobi-frontend

docker run --name temp-container-name ra-bitnobi-backend /bin/true
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts/docker-compose-bitnobi.yml .
docker rm temp-container-name

./start.sh
```

***

**Tuesday February 01, 2022; FE 0.4.59; BE 0.6.59  built from developer branch**
* implemented first pass of Grouping Workflows. [Epic BITP-712]

***

**Thursday January 20, 2022; FE 0.4.58; BE 0.6.58  built from developer branch**
* BE uplifted to node.js 16.13.1 and latest npm module versions [BITP-737, 738]
* FE uplifted to Angular 12.5 and node.js 16.13.1 and latest npm module versions [BITP-736]
* delete result set data after an “age out” period [BITP-644]. 
When a workflow expires, its result set is deleted and its status will remain Expired until you run it again to re-create the result set.

***

**Monday January 10, 2022; BE 0.6.54-hf12, FE 0.4.54-hf12, built from replica-synthesis-2.0 branches**
* fixed issue "workflow call to create synthesis plan fails for large dataset" [BITP-740]
* fixed issue "When uploading a synthesis plan an error is displayed even though the upload is succesful" [BITP-739]
* fixed issue "preserve Synthesis parameters when input link re-established" [BITP-676][BIT-172]

***

**Tuesday January 4, 2022; BE 0.6.54-hf11, FE 0.4.54-hf11; built from replica-synthesis-2.0 branches**
* fixed issue ".csv DataTransfer appends header to everry 20th row" [BITP-733] [BIT-186]
* fixed issue "after download, new Data Transfer download greyed out" [BITP-735]

***

**Thursday December 16, 2021; BE 0.6.54-hf10, FE 0.4.54-hf10; built from replica-synthesis-2.0 branches**
* fixed issue "Error while trying to upload LARGEFILE.zip" [BITP-725] [BIT-185]

***

**Friday December 10, 2021; BE 0.6.54-hf9, FE 0.4.54-hf8; built from replica-synthesis-2.0 branches**
* fixed issue "download of .csv Data Transfer of a large data set fails" [BITP-720] [BIT-183]

***

**Thursday December 9, 2021; BE 0.6.54-hf8, FE 0.4.54-hf8; built from replica-synthesis-2.0 branches**
* fixed issue "Create Synthesis Plan progress bar never completes" [BITP-721] [BIT-181]

***

**Friday December 3, 2021; BE 0.6.54-hf7; built from replica-synthesis-2.0 branches**
* completed fix for unzip problem for large zip file that was causing workflows with 3M row datasets to never finish [BITP-711][BIT-177]
* fixed workflow status icons not refreshing correctly [BITP-710][BIT-173]

***

**Wednesday December 1, 2021; BE 0.6.54-hf6, FE 0.4.54-hf6; built from replica-synthesis-2.0 branches**
* partial fix for unzip problem for large zip file that was causing workflows with 3M row datasets to never finish [BITP-711][BIT-177]
* fixed workflow status icons not refreshing correctly [BITP-710][BIT-173]

***

**Tuesday November 30, 2021; BE 0.6.54-hf5 built from replica-synthesis-2.0 branches**
* fixed authentication and other errors when Uploading large Zipped CSV file. [BITP-704, 706] [BIT-175, 176]
* fixed excessive memory consumption when sending large dataset to replica for Synthesis [BITP-705] [BIT-174]
* added env variable to enable memory use logging during workflow execution. See user manual for details in section in "Bitnobi Administration > Backend Configuration >  Miscellaneous Backend settings"

***

**Saturday November 26, 2021; BE 0.6.54-debug5 built from replica-synthesis-2.0 branches**
* Alan still reported a problem with "workflow call to synthesis fails for large dataset" [BITP-705][BIT-174] so added a call GET /info in the workflow prior to any Synthesis or Simulator calls to guarantee a bearerToken refresh prior to the calls that send large form data to Replica. 

***

**Friday November 25, 2021; BE 0.6.54-debug4 built from replica-synthesis-2.0 branches**
* increased the timeout when communicating with replicas-synthesis-api from 30 seconds to 90 seconds. This appears to fix the problem "workflow call to synthesis fails for large dataset" [BITP-705][BIT-174]
* added some new Replica Synthesis states for workflow to check when Synthesis is complete.

***

**Thursday November 25, 2021; BE 0.6.54-debug2 built from replica-synthesis-2.0 branches**
* temporarily disabled token expiry date checking for upload API call. This allows larger zipped CSV files to be uploaded without hitting a timeout [BITP-706, 704][BIT-175]

***

**Wednesday November 17, 2021; BE 0.6.54-hf4 and FE 0.4.54-hf4 built from replica-synthesis-2.0 branches**
* support upload of user zipped .csv file [BITP-701]. The zip file must contain exactly one .csv file.

***

**Wednesday November 17, 2021; BE 0.6.54-hf4 and FE 0.4.54-hf4 built from replica-synthesis-2.0 branches**
* support upload of user zipped .csv file [BITP-701]. The zip file must contain exactly one .csv file.

***

**Monday November 1, 2021; FE 0.4.54-hf3 built from replica-synthesis-2.0 branch**
* hide the "rerun workflows" checkboxes in the UI [BITP-675]

***

**Saturday October 30, 2021; BE 0.6.54-hf1 built from replica-synthesis-2.0 branch**
* fixed DISABLE_EMAIL option [BITP-674]

***

**Friday October 29, 2021; FE 0.4.54-hf2 built from replica-synthesis-2.0 branches**
* fix for UI idle spinner intermittently getting stuck during Preview on Result element.

***

**Thursday October 28, 2021; FE 0.4.54-hf1; BE 0.6.54 built from replica-synthesis-2.0 branches**
* implemented disable upload to Jupyter Data Transfer type in Workflows page if no JupyterHub available [BITP-671]
* reverted Option names for Workflows and Reports to use Edit/Rename instead of Open/Edit. [BITP-673]
* update pop-up help for Multi Result element. [BITP-670]

***

**Thursday October 21, 2021; FE 0.4.54; BE 0.6.54**
* fixed inadequate error message when Workflow name or description max length exceeded [BITP-638]
* fixed cannot change just Report name or just description [BITP-647]
* fixed longitudinal simulator should only link to Multi Result [BITP-659]
* display simulator type in Preloaded Simulators page [BITP-658]
* fixed Reports and Data Transfer should not allow "placeholder" workflows as datasource [BITP-660, 661]
* Data Transfer transfer Longitudinal result to JupyterHub [BITP-636]
* require Simulator name and description before allowing attachments or Apply operation [BITP-662]
* fixed workflow progress not being updated in UI [BITP-656]

***

**Monday October 18, 2021; FE 0.4.53; BE 0.6.53**
* fixed "Send synthesis plan" cannot be disabled once enabled and saved. [BITP-615]
* fixed Back button in Synthesis Plan dialog must preserve edits. [BITP-605]
* fixed data preview fails for 640K rows by 352 column Upload. [BITP-640]
* increased Workflow max description length to 500 chars. [BITP-639]
* add Longitudinal Simulator support to Preloaded Simulators Management [BITP-632] Not yet tested end-to-end, waiting for replicasynthesis build and sample simulator that supports longitudinal simulators. If upgrading a Bitnobi that already has pre-loaded simulators, it is necessary to migrate these entries.
Bitnobi must be stopped before running `migrate-bitnobi-be.sh`. when you run the `migrate-bitnobi-be.sh` command it will present you with two options:
```
0 - clean-up-collections-and-external-folder.js
1 - update-preloaded-simulators.js
```
Running option 1 will migrate the workflow preloaded simulator attributes to their new format.
Running option 0 will delete all Bitnobi contents except for user accounts and policies. This is sometimes useful for testing purposes.
* Data Transfer download Longitudinal result as zip file [BITP-635]

***

**Wednesday August 25, 2021; FE 0.4.51; BE 0.6.51**
* now using "generate_preview=true" parameter in the call to the replica-synthesis-api when generating Simulator preview data in the Workflow Editor. This provides a much faster response time with complex simulators, typically around 5 seconds. [BITP-628][BIT-165]

***

**Monday August 16, 2021; FE 0.4.50; BE 0.6.50**
* fixed additional issues in Synthesis Save and Apply actions conflicts [BITP-609]
* fixed Script element failure when used for "Create Synthesis Plan" (i.e. conflict with cloned workflow execution) [BITP-611]

***

**Friday August 13, 2021; FE 0.4.49; BE 0.6.49**
* fixed Synthesis Save and Apply actions conflicts [BITP-609]
* re-enable status display in Workflow info block [BITP-610]

***

**Thursday August 12, 2021; FE 0.4.48; BE 0.6.48**
* fixed verification of Synthesis Plan Variables on Save operation [BITP-607] [BIT-155]
* fixed unexpected failures in Create Synthesis Plan creating zombie clone-workflow-xxx entries [BITP-608][BIT-151, 140]
* fixed Save button not enabled when synthesis plan file is uploaded. [BIT-157]

***

**Wednesday August 11, 2021; FE 0.4.47; BE 0.6.47**
* Save button in Synthesis Plan Dialog must not call synthesis [BITP-603] [BIT-152]
* Synthesis Plan cancel operation must clear the cached state. [BITP-604] [BIT-152]
* Apply for Result element must be greyed out until an input is attached. [BITP-606]

***

**Tuesday August 10, 2021; FE 0.4.46; BE 0.6.46**
* make Replica scopes configurable in Bitnobi [BITP-565]. Now requires setting new environment variable in `~/ra-bitnobi/config/bitnobi_env.list`.
```
REPLICA_API_SCOPES="read:job write:job delete:job read:simulator write:simulator delete:simulator read:usage_license read:info"
```
* hide "sources" column in Data Transfer page [BITP-584][BIT-122]
* fixed Access Control Policy list problems when > 10 policies [BITP-569]
* fix error message for email already in use when creating a new user [BITP-587] [BIT-93]
* disable JupyterHub Data Transfer and Open JupyterHub button if JupyterHub disabled [BITP-588] [BIT-148]
* when DISABLE_EMAIL set, email actions are now greyed out [BITP-589] [BIT-149]. If password reset attempted, will now get a warning that this feature is disabled.
* fixed Clicking "Send Synthesis Plan" checkbox does not activate "Apply" button [BITP-600] [BIT-150]

***

**Friday August 06, 2021; FE 0.4.45; BE 0.6.45**
* Simulator dialog too small for default [BITP-583] [BIT-143]
* add adjustable width to Simulator dialog and columns [BITP-560]
* change label to "send synthesis plan" [BITP-559]
* clear Script editor when language is changed [BITP-546] [BIT-]
* message displayed continuously after Data Transfer with CSV. [BITP-579] [BIT-135]
* message flashes during Data Transfer download operation [BITP-567][BIT-135]
* update the link point to https://www.replica-analytics.com/Replica-Synthesis-Software in the login page [BITP-580][BIT-142]
* add column for "Active" in User Attributes Management UI [BITP-557]
* removed Elapsed Time from Workflow info block [BITP-582][BIT-141]

***

**Wednesday August 04 , 2021; FE 0.4.44; BE 0.6.44**
* Should warning about Synthesis Plan not being uploaded or created be automatically removed when Synthesis Plan Status: ready  [BITP576][BIT-139]
* Spelling mistake in Synthesis Plan panel [BITP-575][BITP-138]
* Delete cloned workflow when error occur and `stop` workflow is pressed [BITP-574]
* Apply button in Variables step should be disabled when file is generating [BITP-577]
* X ( CLOSE BUTTON ) does not close Create Data Transfer dialog [BITP-566][BITP-135]
* When uploading customized synthesis plan should override generated synthesis plan , if exist,  and display associated variables set accordingly[BITP-578]

***

**Thursday July 29, 2021; FE 0.4.43; BE 0.6.43**
* implements the four step of the new "Synthesis Plan" dialog as discussed in our meeting on July 13, 2021. A Synthesis Plan file, if not uploaded, can be generated by using the full data set that is downloaded by running a cloned workflow of the current workflow which the user is editing. 
The original workflow cannot be run until the file is generated.
The "VariableSet" tab will display contents and allow you to modify them. When "Apply" is pressed, the synthesis plan file associated with the Synthesis element is modified accordingly. When the workflow is executed, the modified synthesis plan is used. [BIT-110]

* If synthesis method value is set to be all fixed the associated error is displayed [BITP-570]

***

**Wednesday July 21, 2021; FE 0.4.42; BE 0.6.42**
* implements the third step of the new "Synthesis Plan" dialog as discussed in our meeting on July 13, 2021. If you upload a Synthesis Plan file, the "VariableSet" tab will display contents and allow you to modify them. When "Apply" is pressed, the synthesis plan file associated with the Synthesis element is modified accordingly. When the workflow is executed, the modified synthesis plan is used. [BITP-551] [BIT-110, 111]
* modified the checkbox label in the "Synthesis Plan > Sources" tab, to now read "send synthesis plan". [BITP-559]
* allow adjusting the size of the "Simulator" workflow element dialog by clicking on the lower right hand corner and dragging. [BITP-560] Enlarging the dialog makes long simulator names easier to read.
* implemented a command line tool to create Bitnobi users in bulk. [BITP-561] Created a new wiki page describing how to use it: https://github.com/BitnobiInc/RA-BitnobiPilotJuly2020/wiki/Command-Line-Tools . To upgrade an existing Bitnobi deployment, pull in new docker images then 
 copy over script files from the new "tools" directory:
```
cd ~/ra-bitnobi
./stop.sh
docker run --name temp-container-name ra-bitnobi-backend /bin/true
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts/tools .
docker rm temp-container-name
```  

***

**Friday July 16, 2021; FE 0.4.41.dev2; BE 0.6.41.dev2**
* implements the second step of the new "Synthesis Plan" dialog as discussed in our meeting on July 13, 2021. This dialog has the simplified "Source" tab and if you upload a Synthesis Plan file, the "VariableSet" tab will display contents. Changes to "VariableSet" tab are not saved yet (next step).

***

**Monday July 12, 2021; FE 0.4.41.dev1; BE 0.6.41.dev1**
* contains first pass implementation of new dialog layout for Simulator Plan Editor features. The Synthesis workflow element now has 2 dialogs - “Select Operation” and “Synthesis Plan”. The existing Synthesis operations continue to work as before. The “Synthesis Plan” dialog features, are display-only at this point and are provided to RA to review the UI layout. [BITP-547]

***

**Friday June 25, 2021; FE 0.4.41; BE 0.6.41**
* enable/disable linux rules for username based on env variable. [follow-up to BITP-536] Now need to add environment variable `BITNOBI_USE_LINUX_USERNAME_RULES=true` to ~/ra-bitnobi/config/bitnobi_env.list to activate linux rules for username verification. Some Bitnobi partners are using email format for user names, but do not need JupyterHub functionality.

***

**Wednesday June 23, 2021; FE 0.4.40; BE 0.6.40**
* WARNING - this build has been tested with replica-synthesis-api:1.9.dev10 only. Authentication may not be compatible with earlier versions due to scope changes.
* added read:info scope in Replica login request [BITP-531][BIT-131]
* externalize Script Sample Templates as files in External/templates directory [BITP-525]. Also added a wiki page describing how to customize the templates: https://github.com/BitnobiInc/RA-BitnobiPilotJuly2020/wiki/Customizing-Script-Sample-Templates. To upgrade an existing Bitnobi deployment, these files need to be copied:
```
cd ~/ra-bitnobi
./stop.sh
docker run --name temp-container-name ra-bitnobi-backend /bin/true
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts/External/templates ./External
docker rm temp-container-name
```
* fixed closing "About App" window messes up Workflow name in editor. [BITP-534]
* enforces linux rules for Bitnobi usernames [BITP-536]. Our JupyterHub deployment (TLJH) depends on linux user authentication for JupyterHub users, so when new Bitnobi user is created, the username must follow linux rules to create a JupyterHub user.
* fixed error message for failing to download Simulator Attachment [BITP-532][BIT-132]
* now includes originating user's email in the FROM header for replica API requests [BITP-504] [BIT-92]. We did not know how to access the Replica audit log, so this needs testing by Replica team to confirm.

***

**Friday June 11, 2021; FE 0.4.39; BE 0.6.39**
* WARNING - this build will work with replica-synthesis-api:1.9.x and later. Does not support older versions of replica-synthesis-api
* support new authentication method for replica-synthesis-api:1.9.x. [BITP-503][BIT-104]
* deployment scripts updated to prompt for Replica Client ID and Client Secret and removed prompt for Replica Access Token. [BITP-517]
* new "Admin > Preloaded Simulators" page for discovering pre-loaded Simulators [BITP-506][BIT-91]
* new feature to create a "placeholder workflow" for a discovered Simulator [BITP-507]. A placeholder workflow appears in the Workflows page and can be used to set Access Control for a discovered Simulator. A placeholder workflow cannot be edited or do Data Transfer.
* create new Wiki page in the Administration section for "Preloaded Simulators".
* fixed Synthesis dialog to allow uploaded docx and tar.gz attachments to a Simulator. [BITP-495][BIT-127]
* fail user signup if email already in use [BITP-442][BIT-93]
* disable "Allow workflow rerun" checkbox for workflows generating a simulator [BITP-494][BIT-125]
* when About App is closed, it should restore proper page title [BITP-492][BIT-123]
* hide Remote and Source columns for Local and Data Transfer[BITP-491][BIT-119][BIT-122]
* RA email templates to show host URL [BITP-493][BIT-115]
* fixed Dialogs with long lists to use paging but not display vertical scroll bar [BITP-497]
* Simulator datasource should ignore data transfer permissions [BITP-496][BIT-126]
* health check for load balancer [BITP-500][BIT-129]. Doing an HTTPS GET on `/gateway/health/` will return 200 and the message "{"message":"Gateway Server is running"}" 
* Silent install for automated deployment. [BITP-336]

***

**Monday May 10, 2021; FE 0.4.37; BE 0.6.37**
* expand preview not working for Upload datasource [BITP-490][BIT-117]
* update hover message for Simulator data source [BITP-489][BIT-116]

***

**Thursday May 6, 2021; FE 0.4.36; BE 0.6.36**
* fixed "Select should not allow two outputs" [BITP-483]
* now fetches column names and generates fake preview data from Simulator after timeout [BITP-485]

***

**Thursday May 6, 2021; FE 0.4.35; BE 0.6.35**
* fixed Simulator data source access not captured in the Audit Log [BITP-476]
* fixed exceeding maxBodyLength limit in call to Synthesis engine [BITP-463][BIT-112]
* fixed missing vertical scrollbar in Local datasource list. [BITP-478][BIT-114]
* allow data owner to disable rerun workflow. [BITP-475]. Newly created workflows will have this property disabled by default.
* hide data source in Local list if simulator attached. [BITP-477][BIT-113]. Note that if doing an update on an existing installation, any existing workflows will have to be run again to register a new property that indicates they have a simulator attached.

***

**Tuesday April 20, 2021; FE 0.4.34; BE 0.6.34**
* fixed the 404 error page to display the Replica Synthesis icon. [BITP-460]
* provide a way to update the properties of an existing Simulator. [BITP-452]. When editing a Synthesis element in the Workflow canvas, if a simulator has already been created for the current workflow, editing the Simulator name, description and license text and Applying it will change these Simulator properties. The "Simulator" datasource will then display the new properties. Attachments cannot be edited at this time because the replica synthesis API does not currently support this operation. When Replica Synthesis v1.9 provides this new API then we will update Bitnobi to use it.
* extra warning prior to deleting shared workflow. [BITP-319]


***

**Friday April 9, 2021; FE 0.4.32; BE 0.6.32**
* fixed migrate-bitnobi-be.sh generates redis errors [BITP-454][BIT-102]. The latest version of Bitnobi backend requires a redis service to be started and the migration script was missing this step. To upgrade an existing Bitnobi deployment, two script files need to be updated:
```
cd ~/ra-bitnobi
./stop.sh
docker run --name temp-container-name ra-bitnobi-backend /bin/true
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts/migrate-bitnobi-be.sh .
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts/common.sh .
docker rm temp-container-name
```
* limited Simulator preview to maximum of 50 rows [BITP-449][BIT-98]
* fixed wording for Data Transfer options [BITP-445][BIT-94]
* by default hide the owner and source fields for the Simulator dialog [BITP-450]
* fixed user signup email not using Replica template [BITP-451][BIT-101]
* fixed autocomplete is generating bogus values for Simulator dialog [BITP-453][BIT-99]
* fixed issue User without Policy resource cannot use global policies [BITP-436]
* fixed issue where Policy created time was captured incorrectly [BITP-434]
* fixed Data Transfer Type allows adding restricted type [BITP-447][BIT-96]
* prevent multiple user attributes with same name [BITP-446][BIT-95]

***

**Wednesday March 31, 2021; FE 0.4.31; BE 0.6.31**
* set user to "disabled" state automatically after signup [BITP-443]. A new user attempting to login will get the message "Account is disabled. Please contact admin." until the admin user enables the new user account.
* clear any existing session after password reset [BITP-444]. Previously Bitnobi would clear any existing session after the next login, but now will clear this user's sessions immediately after the password is changed using the "Reset Password" link. Session is not terminated when using the "Account Settings > Change Password" function.

***

**Friday March 26, 2021; FE 0.4.30; BE 0.6.30**
* fix for Field selector in Simulator Dialog has bogus entries [BITP-435]
* additional fixes for Simulator attachment should only allow specific file types [BITP-428]
* added ability to remove a Simulator attachment [BITP-431] [BIT-89]
* added new environment variable APP_MAX_FILE_UPLOAD_SIZE_MBYTES to allow setting the maximum file upload size [BITP-440]
* bitnobi-frontend uplifted to use Angular 11, node 14 and the latest npm modules. [BITP-410, 411]

***

**Monday March 21, 2021; FE 0.4.29; BE 0.6.29**
* added option to limit CPU and Memory for Script container [BITP-416]. Also added wiki page describing how to configure this:
https://github.com/BitnobiInc/RA-BitnobiPilotJuly2020/wiki/Configuring-Script-Element-Resources
* Restrict policy attributes to the current user's attributes BITP-417.
* allow Admin user to globally share a policy [BITP-418]. This allows the admin to "pre-populate" a bunch of policies that normal Bitnobi users can then use for Workflow access control.
* each time that a new user is created, automatically add user attribute "public=true" [BITP-419].
* fixed Simulator upload attachments list truncated [BITP-427]
* fixed Simulator attachment should only allow specific file types [BITP-428]
* fixed problem with Script element editor cursor [BITP-430]
* fixed problem with Edit button greyed out after linking two elements [BITP-432]
* Disable simulator selection until its in ready state [BITP-433]

***

**Monday March 15, 2021; FE 0.4.28; BE 0.6.28**
* fixed bug in terms of service link causing signup failure [BITP-415].

***
**Wednesday March 10, 2021; FE 0.4.27; BE 0.6.27**
* added terms of service link for RA signin page [BIT-79], [BITP-320]. If you are upgrading from a previous version and you want to activate this link, you will need to edit the `~/ra-bitnobi/config/bitnobi_env.list` file to add the line, substituting your link to a URL that presents your terms and conditions, then restart Bitnobi:
```
REPLICA_TERM_CONDITION_LINK=<<term_condition_url>>
```
* fixed a bug in Union element Preview. [BITP-400]
* added a “Stop” button to Script element that lets the user recover from running an infinite loop or other script coding error [BITP-391]. This also stops the docker container launched by running a script.
* fixed stop workflow to also stop any script docker container launched by workflow [BITP-392]

***


**Tuesday March 2, 2021; FE 0.4.26; BE 0.6.26**
* Synthesis multi-step dialog should have Next button [BITP-397]
* change order of steps in Synthesis element dialog [BITP-398][BIT-87]
* fixed button text alignment problems on Synthesis dialog [BITP-396][BIT-86]
* fixed issues with autocomplete in text input fields [BITP-394][BIT-85]
* added a button in “Data Transfer” section labelled “Open JupyterHub”. Pressing this button opens a new browser tab to the JupyterHub configured in the environment variable BITNOBI_JUPYTER_HUB_HOST . [BITP-120]. This required changes to the ~/bitnobi/nginx directory and the  ~/bitnobi/docker-compose-bitnobi.yml so if you are upgrading an existing installation you should stop Bitnobi, replace the directory and file as described below, then restart Bitnobi. If you had customized the nginx/conf.d/default.conf, or the docker-compose-bitnobi.yml file please save a backup copy so that you can add your customizations to the new files.
```
cd ~/bitnobi
./stop.sh
docker run --name temp-container-name ra-bitnobi-backend /bin/true
rm -rf nginx
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts/nginx .
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts/docker-compose-bitnobi.yml  ./docker-compose-bitnobi.yml
docker rm temp-container-name
```


***

**Thursday February 25, 2021; FE 0.4.25; BE 0.6.25**
* made numerous adjustments to the UI to improve accessibility. For example removing "draggable" behaviour from Script and SQL text edit panes.
* at user login now checking for older existing sessions and invalidating them instead of waiting for JWT expiry [BITP-383] [BIT-50]. Bitnobi now uses redis for caching each user's session create time. 
* There have been changes to the Bitnobi docker-compose file and other scripts, so if you are upgrading an existing installation you should stop Bitnobi, replace the files as described below, run the `init-redis.sh` command, then restart Bitnobi. If you had customized the docker-compose, please save a backup copy so that you can add your customizations after replacing it.
```
cd ~/ra-bitnobi
./stop.sh
docker run --name temp-container-name ra-bitnobi-backend /bin/true
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts/docker-compose-bitnobi.yml  ./docker-compose-bitnobi.yml
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts/init-redis.sh ./init-redis.sh
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts/init.sh ./init.sh
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts/start.sh ./start.sh
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts/stop.sh ./stop.sh
docker rm temp-container-name
echo "" >> config/bitnobi_env.list
./init-redis.sh
```
Running the init-redis.sh command will prompt you for a password to be used for redis. Please type in some characters for a password.
After restarting Bitnobi, it is a good idea to check the file `logs/server-out.log` to make sure there are no errors.

***

**Friday February 19, 2021; FE 0.4.24; BE 0.6.24**
* the previous build was making un-necessary calls to replica-synthesis prior to workflow execution. This prevented Bitnobi from running even simple workflows if the replica-synthesis engine was not running or returned an error. These calls have been removed in this build. 
* added support for new Utility Assessment report [BITP-384]. The Simulator datasource element now has an action in the "options" pulldown to retrieve this report.
* added support for attachments for Simulator [BITP-354]. When editing a Synthesis element in the Workflow editor and the "save simulator action" checkbox is selected, then it presents a button "Upload Attachment". When this button is pressed, the user is presented with a file browser and selects a file to upload. This is sent the replica-synthesis service. When the user selects a "Simulator" datasource, the "options" section has an action to download the associated attachment.

***

**Thursday February 18, 2021; FE 0.4.23; BE 0.6.23**
* Bitnobi now runs a new docker container for each python or R Script element execution. Also protects Script element files from other Script elements [BITP-373][BIT-42]. There have been changes to the Bitnobi docker-compose file and start and stop scripts, so if you are upgrading an existing installation you should stop Bitnobi, replace this file as described below then restart Bitnobi. If you had customized the docker-compose, please save a backup copy so that you can add your customizations after replacing it.
```
cd ~/ra-bitnobi
./stop.sh
docker run --name temp-container-name ra-bitnobi-backend /bin/true
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts/docker-compose-bitnobi.yml  ./docker-compose-bitnobi.yml
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts/start.sh ./start.sh
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts/stop.sh ./stop.sh
docker rm temp-container-name
```
* Please note that this deployment no longer uses the `bitnobi-jupyter` docker image but instead uses the `jupyter/datascience-notebook` image. You should remove the old image and pull a copy of the new image:
```
docker rmi bitnobi-jupyter
docker pull jupyter/datascience-notebook
```

***

**Wednesday February 10, 2021; FE 0.4.22; BE 0.6.22**
* added Simulator model creation option to Synthesis element [BITP-347, 348][BIT-37]. 
* updated migrate-bitnobi script to have option to delete Bitnobi contents (e.g. workflows, reports) but preserve user accounts. [BITP-339]
This fix requires an update to the `migrate-bitnobi-be.sh` command. After you stop Bitnobi and update your images, you need to replace this file as described below. 
```
cd ~/ra-bitnobi
docker run --name temp-container-name ra-bitnobi-backend /bin/true
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts/migrate-bitnobi-be.sh  ./migrate-bitnobi-be.sh
docker rm temp-container-name
```
Bitnobi must be stopped before running `migrate-bitnobi-be.sh`.
 when you run the `migrate-bitnobi-be.sh` command it will present you with two options:
1. clean-up-collections-and-external-folder
2. update-policy-resources

Running option 1 will delete all Bitnobi contents except for user accounts and policies. Running option 2 will reset the Policy attributes to their default values, which is required to pick up the new Workflow elements. 

* added new Simulator datasource workflow element [BITP-349, 350, 351, 352]

***

**Wednesday January 27, 2021; FE 0.4.21; BE 0.6.21**
* block use of TLS 1.0, 1.1 for security [BITP-261]. This fix require an update to the nginx configuration file. If you are updating an existing Bitnobi deployment you need to replace this file as described below then restart Bitnobi. If you had customized this file, please save a backup copy so that you can add your customizations after replacing these files.
```
cd ~/bitnobi
docker run --name temp-container-name bitnobi-backend /bin/true
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts/nginx/conf.d/default.conf  ./nginx/conf.d
docker rm temp-container-name
```
* fix for VM restart leaves vault as "sealed" [BITP-355].
* fix for Select operator >= not working [BITP-337]
* at Tehama’s request added new API call to get details for a single username  [BITP-367]

*** 

**Thursday January 14, 2021; FE 0.4.20; BE 0.6.20**
* make User Attributes Management read-only for Tehama build [BITP-334]
* hide the Bitnobi "Account Setting" menu item for Tehama build [BITP-333]
* Set Organization name and description from env variable [BITP-328]
* remove service acccount enable/disable option [BITP-327]
* Send email to Remote Bitnobi admin when a new service account is created. [BITP-295]
* service account info now has fields for the organization name and description of the Local Bitnobi. [BITP-324]
* service account info for the organization name and description of the Local Bitnobi now being displayed in the Incoming Service Account page of a Remote Bitnobi. [BITP-281]
* display shared Remote Bitnobi dataset names and descriptions. [BITP-299]

***

**Wednesday January 6, 2021; FE 0.4.18; BE 0.6.18**
* Update names of Workflow Datasources [BITP-308]
* Updated the terminology from "Signout" to "Logout" all one word.
* added env variable to disable email notifications [BITP-325]. Adding the following line to file ~/bitnobi/bitnobi_env.list will prevent Bitnobi from sending any email notifications. 
```
DISABLE_EMAIL=true
```
***

**Wednesday December 16, 2020; FE 0.4.17**
* fixed issue in UI where Jupyter directory and filename were limited to 10 characters. Now supports up to 64.

***

**Monday December 14, 2020; FE 0.4.17; BE 0.6.17**
* added ability for admin to notify the user when their account has be set up. [BITP-273] [BIT-71] The "User Attributes Management" screen now has an option for each user to "Send Notification"
* fixed issue where Create Policy fails to update the Policy Agent. [BITP-321] [BIT-80]

***

**Wednesday December 02, 2020; FE 0.4.16; BE 0.6.16**
* fixed MongoDB connection timed out running alter.js with very large dataset [BITP-135]
* cleaned up css and button rendering.
* merged the Create/Rename policy with Add Attributes dialog to make it more consistent with Workflows and Reports section [BITP-277]
* fixed issue: Login button sometimes takes a few presses to trigger signin action [BITP-292]
* customizable link for documentation [BIT-75][BITP-274]. Added new "Help" item in system menu. 
This fix requires an update to the nginx configuration file. If you are updating an existing Bitnobi deployment you need to replace this file as described below then restart Bitnobi. If you had customized this file, please save a backup copy so that you can add your customizations after replacing these files.
```
cd ~/ra-bitnobi
docker run --name temp-container-name ra-bitnobi-backend /bin/true
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts/nginx/conf.d/default.conf  ./nginx/conf.d
docker rm temp-container-name
```
By default the Help link points to the RA-Bitnobi wiki page, but you can customize the URL used for the documentation by editing the `~/ra-bitnobi/nginx/config.d/default.conf` file and then restarting Bitnobi.


***

**Thursday November 26, 2020**
* added more examples of how Bitnobi data sharing works to the page:
https://github.com/BitnobiInc/RA-BitnobiPilotJuly2020/wiki/Data-sharing-and-Policy-matching

***

**Wednesday November 25, 2020; FE 0.4.15; BE 0.6.15**
* fixed vulnerability allowing old password to be reused [BITP-223]. By default keep a history of the last 12 passwords. Number of passwords kept can be configured with a new environment variable APP_PASSWORD_HISTORY_THRESHOLD.
* hide Federated Bitnobi UI pages for RA build. [BITP-269]
* updated format of text line input to use an outline style [BITP- ]
* fixed Vulnerability - Multiple Simultaneous User Sessions [BITP-211] [BIT-50]
* fixed vulnerability that allows autocomplete in sensitive fields. [BITP-265]
* automatically signin when user opens new Bitnobi tab in browser.  [BITP-267]
* fixed reset password request corrupting user password [BITP-218]
* accessibility improvements for navigation with keyboard, css improvements.
* made unlocking an account a self-service action [BITP-222]
* fixed issue where Users match policy gives incorrect count [BITP-272] [BIT-73]
* fixed issue to prevent two or more sessions to edit the same workflow [BITP-268]

***

**Tuesday November 17, 2020; FE 0.4.13; BE 0.6.14**
* fixed issue to retain original capitalization of Preview column names [BIT-66] 
* fixed issue where selecting Workflow datasource causes signout. [BIT-69] 
* fixed issue where clicking Apply for SQL element without selecting connection gives misleading error message 
* fixed issue Owner of a datasource should be able to export derived workflow.[BIT-63] 
* updated Data Transfer description in wiki page [[Data sharing and Policy matching]]

***

**Friday November 13, 2020**
* added a 'Backend Configuration' wiki page under 'Bitnobi Administration' section. This describes the purpose of configuration variables.

***

**Thursday November 12, 2020; FE 0.4.12; BE 0.6.13**
* fixed defect allowing Importer to link back to itself [BIT-65]
* fixed intermittent error messages in the workflow canvas when creating or editing a workflow
* fixed defect where clicking SQL Edit button (and buttons for some other dialogs) keeps opening more dialogs.

***

**Monday November 9, 2020; FE 0.4.11; BE 0.6.12**
* fixed issue with dashboard workflow statistics are intermittent. [BIT-62]
* fixed issue with clicking outside a dialog box (e.g. Script dialog) closes it. [BIT-64]

***

**Friday November 6, 2020; FE 0.4.10; BE 0.6.11**
* fixed ordering of columns for Preview data to be consistent. Columns are now displayed in lexicographic order of column names. [BIT-59]
* now generates one row of fake data if Synthesis preview is timing out. This allow workflow editing to continue. Once the real data is available, clicking on the Synthesis element with display it in the Preview. Will need to press "Apply" for subsequent elements. [BIT-55]

***

**Thursday November 5, 2020; FE 0.4.9; BE 0.6.10**
* fixed websocket notification defects for Data Transfer and workflow creation, execution, deletion.
* fixed data transfer authorization. [BIT-58]
* fixed RA logo for reset-password function [BIT-61]
* fixed session timeout vulnerability [BIT-47] - JWT timeout is set to 5 minutes but renews automatically.

***

**Tuesday November 3, 2020; FE 0.4.8; BE 0.6.9**
* fixed tab icon and text [BIT-56]
* fixed security vulnerabilties for Remote code execution [BIT-43], Secure flag not set [BIT-51], Strict transport security not enforces [BIT-52]
* partial fix for vulnerability Technical information disclosed [BIT-53]. Still displays server type (nginx) but blocks version number and other info.
* fix for Users match policy test is hard to read [BIT-57]
* security fixes require updates to the nginx configuration and docker-compose file. If you are updating an existing Bitnobi deployment you need to replace these files as described below then restart Bitnobi. If you had customized these, please save a backup copy so that you can add your customizations after replacing these files.
```
cd ~/ra-bitnobi
docker run --name temp-container-name ra-bitnobi-backend /bin/true
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts/nginx/conf.d/default.conf  ./nginx/conf.d
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts/docker-compose-bitnobi.yml  ./docker-compose-bitnobi.yml
docker rm temp-container-name
```

***

**Wednesday October 28, 2020; FE 0.4.7; BE 0.6.8**
* fixed a defect in the Data Transfer .csv upload function accidentally introduced while merging JWT code. [BIT-54]
* fixed Brute Force attack vulnerability [BIT-49]. Now when user attempts to log in 4 times in a row with an incorrect password, the account becomes locked out. An email is sent to the user. The admin must then enable this user again to allow login.
* nginx configuration in the bitnobi-frontend container has strengthened security. If updating an existing deployment you will need to update the default.conf file with the following steps then restart ra-bitnobi:
```
cd ~/ra-bitnobi
docker run --name temp-container-name ra-bitnobi-backend /bin/true
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts/nginx/conf.d/default.conf  ./nginx/conf.d
docker rm temp-container-name
```
***

**Tuesday October 27, 2020; FE 0.4.6; BE 0.6.7**
* fixed a defect in the Importer workflow element accidentally introduced while merging JWT code.

***

**Monday October 26, 2020; FE 0.4.6; BE 0.6.6**
* Bitnobi now uses JSON Web Tokens (JWT) instead of session cookies for authentication. A new JWT is issued for each user signin. This fixes the vulnerability for "Session Fixation" [BIT-46]
* fixed the vulnerability in reset password function [BIT-44]. Bitnobi now uses a new environment variable (APP_BASE_URL) to obtain the public Bitnobi base address (e.g. https://dell.bitnobi.com:3000). It is no longer sent in the UI during the 'forgot password' API call to prevent a nefarious user from tampering with it. A new Bitnobi deployment will now prompt for APP_BASE_URL, but if upgrading an existing deployment you will need to edit `~/ra-bitnobi/config/bitnobi_env.list` to add in a line for APP_BASE_URL. 
* fixed the vulnerability for enumerating users via reset password [BIT-48]
* some UI accessibility fixes

***

**Wednesday October 21, 2020; FE 0.4.5; BE 0.6.5**
* The “Power BI” option is now disabled and greyed out for “Data Transfer > Edit Data Transfer > Select Data Transfer Type” dialog as well as for "Workflows > Data Transfer Type". [BIT-42]
* fixed Vulnerability - Disclosed Information Leads to Account Take Over [BIT-45]

***

**Friday October 16, 2020; FE 0.4.4; BE 0.6.4**
* this build has been tested with and requires `replicasynthesis/synthesis-dev:1.7.0.dev41` and `replicasynthesis/synthesis-api-dev:1.7.0.dev26` or a later version that uses an API token.
* fixed missing vertical scroll bars on Report Chart, DataTransfer and Workflow Data Source dialogs [BIT-11]
* added file size limit of 25 MB for Importer upload 
* extended about box to display Synthesis Version [BIT-40] 
* fixed flaw in API verification that missed data injection in request body to allow a user to gain root=true attribute. [BIT-41]
* added authentication token for replica-synthesis API calls [BIT-38]. 
For a new deployment, the `init.sh` script now prompts for a replica-synthesis API token. If upgrading an existing deployment you will need to edit the `~/ra-bitnobi/config/bitnobi_env.list` file to add a new line: `REPLICA_ANALYTICS_API_TOKEN=` followed by the token text and then restart Bitnobi processes.

***

**Friday October 9, 2020; FE 0.4.3; BE 0.6.3**
* reworked the Join workflow element to add more options for controlling behaviour - choosing which columns to output, choosing type of join (left outer, right outer or inner join operation). Added wiki page [[Join Element]] with Join examples
[BIT-34]. Please note that if you have existing workflows with a Join element, the old Join element needs to be deleted and replaced with the new version.
* elements placed on the workflow canvas automatically get a unique name (Importer, Importer - 01, Importer - 02) to reduce confusion. User can customize the name if desired.
* fixed signup to display error message then go to signin screen if Bitnobi unable to access email

***

**Friday October 2, 2020; FE 0.4.2; BE 0.6.2**
* fixed issue for creating Data Transfer when a "Transfer Type" is not selected. "Create" button is now greyed out if no transfer type selected [BIT-36]
* fixed issue with data Preview hanging when data set has 720 columns. Now partition columns into pages of 50 columns each and the user can step through these. The user can also supply a filter pattern to display only those columns whose name matches the pattern. [BIT-30]
* fixed issue with Synthesis preview timing out. [BIT-31]
* previously the Importer used the first 1000 rows in the data set for Preview data. This caused problems if the rows of interest did not happen to be in the first 1000 rows. For the fix we modified the Importer workflow element to randomly sample 1000 rows of the data set. If the user is still missing some values, he/she can press the "Randomize Sample" button to generate a different random sample. [BIT-35]
* added more detail when an error occurs during workflow execution. This lists which element failed and the nature of the problem. [BIT-28]

***

**Friday September 25, 2020; FE 0.4.1; BE 0.6.1**
* RA features have been merged into the latest Bitnobi code. There was major structural rework of the Bibnobi backend code and API to improve security and maintainability. The new MongoDB database structure is not compatible with previous versions of Bitnobi-RA (i.e. clean deployment only -- cannot upgrade an existing installation). We expect the database structure to remain stable for the subsequent releases this year.
* Fixed issue of reporting of errors during Synthesis preview. Error detail is now displayed in the Preview pane instead of data. [BIT-20]
* Fixed issue of large dialogs in workflow editor. The middle of dialogs are now scrollable. [BIT-29]
* Fixed issue of workflow palette items truncated for smaller screen sizes. [BIT-17]

***

**Tuesday August 04, 2020; FE 0.3.13; BE 0.5.13**
* Fixed issue with Importer not indicating end-user to reapply all subsequent cells after importer file or properties are updated. Bitnobi-Front#918
* Fixed Issue related to inconsistent regular expression for a password which was rejecting valid password. Bitnobi-V1#660
* Added static error and success messages for the Reset password page. 

***

**Thursday July 30, 2020; FE 0.3.12; BE 0.5.12**
* fixed migration module that creates JupyterHub accounts for Bitnobi users to properly support connecting to JupyterHub with Self-signed certificate. Bitnobi-V1#652
* fixed axis Y label overlapping row labels when generating a bar chart in Report-Canvas. Bitnobi-Front#914
* Fixed alignment of icons in Admin Edit Attribute Component Bitnobi-Front#916

***

**Tuesday July 28, 2020; FE 0.3.11; BE 0.5.11**
* Enable scroll bar for lists inside a dialog (e.g. source list in Data Transfer > Create New). Bitnobi-Front#913
* For Synthesis element dialog changed the label Univariate Distributions to Side-By-Side, and changed the order of assessment options as requested. * Bitnobi-Front#912
* During CSV import, if a header contains a period ('.') this get replaced with an underscore ('_') to support import into MongoDB. (Bitnobi-V1#606
* Fixed for script element not reporting backend error. Now it correctly logs all error from stderr. Bitnobi-V1#553
* Fixed nginx security configuration: Set header X-Content-Type-Options to 'nosniff' Bitnobi-V1#647; Set X-Frame-Options Header Bitnobi-V1#645. To update nginx configuration these steps are needed after upgrading images:
```
cd ~/ra-bitnobi
./start.sh # start Bitnobi if not running
cd nginx/conf.d
docker cp ra-bitnobi-backend:/home/Bitnobi-V1/hostScripts/nginx/conf.d/default.conf .
cd ~/ra-bitnobi   # restart Bitnobi
./stop.sh
./start.sh
```

***

**Friday July 24, 2020; FE 0.3.10; BE 0.5.10**
* error messages from Synthesis API calls relayed to Bitnobi UI. Bitnobi-Front#888
* added parameter to specify number of rows for Synthesis workflow element
* added new distinguishability_score parameter for Synthesis element
* updated label "Number of Records ..." as per Replica request
* added the Static snack bar component for error and success message within dialogs and components.
* updated Forgot password component error handling and added debounce. Bitnobi-Front#901
* replaced use of single-user Jupyter notebooks with JupyterHub. Bitnobi-V1#629. If upgrading from previous Bitnobi build:
  * Follow instructions in [[Deploy JupyterHub]], 
  * edit the `~ra-bitnobi/config/bitnobi_env.list` file to add environment variables:
    * BITNOBI_JUPYTER_HUB_HOST=url to your JupyterHub server (e.g. https://10.29.78.17)
    * BITNOBI_JUPYTER_HUB_TOKEN=as generated during JupyterHub config
  * restart Bitnobi and then create JupyterHub accounts for existing Bitnobi users by running `./migrate-bitnobi-be.sh`

***

**Tuesday July 21, 2020; FE 0.3.9; BE 0.5.9**
* fixed password reset link in email to use hyperlink. Bitnobi-V1#626
* fixed typo in Select workflow element dialog 2nd step. Bitnobi-Front#894
* error messages from Synthesis API calls relayed to Bitnobi UI. Bitnobi-Front#888
* support AWS SES for sending email. Bitnobi-V1#590. Refer to the new [[Changing Email Configuration] page if changing email config for an existing deployment.

***

**Thursday July 16, 2020; FE 0.3.8; BE 0.5.8**
* hide datatype in preview window, display datatype in Select dialog instead. Bitnobi-Front#878
* For Preview pane in Workflow Editor, fixed up scrolling issues and adjusted full screen/minimize actions. Bitnobi-Front#874, 879

***

**Wednesday July 15, 2020; FE 0.3.7; BE 0.5.8**
* Data Transfer (download) of .CSV was modified to create a file with the name `<data transfer name>.csv` in your browser downloads directory. Bitnobi-V1#613
* email is sent to admin user when a new user is created. Bitnobi-V1#612
* fixed a defects in Workflow canvas editor that were causing preview data to not be generated (elements Alter, Datasource, Synthesis). Bitnobi-Front#884, 885, 886

***

**Tuesday July 14, 2020; FE 0.3.6; BE 0.5.7**
* improved the Select workflow element query build and fixed some bugs in the previous implementation

***

**Friday July 10, 2020; FE 0.3.5; BE 0.5.6**
* workflow canvas Select element extended with a new query builder. Added logic for AND and OR grouping as well an IN and NOT IN operations.
* Hid enterprise Bitnobi features not needed for Replica Analytics to simplify the user experience. Bitnobi-Front#869
* Improved horizontal scrolling in Preview pane and set minimum column width to 15 characters.

***

**Wednesday July 8, 2020; FE 0.3.4; BE 0.5.5**
* the workflow canvas Importer element was rewritten to allow selecting column datatypes. If user has existing workflows using previous Importer implementation, at edit time the user will be prompted to re-import the .CSV file. This is due to restructuring of `External` directory layout. Bitnobi-Front#704
* Data Transfer (download) of .CSV was modified to create a file with the name `<export name><export description>.csv` in your browser downloads directory. Bitnobi-V1#583
* customized "forgot password" email templates to replace all references of "Bitnobi" with "Replica".
* fixed and streamlined deployment scripts. Prior to migration you must delete old `.sh` scripts and replace with new versions:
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
* `External` directory restructured. migration required when moving from previous version by running `./migrate-bitnobi-be.sh`. Bitnobi-V1#585

***

**Friday June 22, 2020; FE 0.3.2; BE 0.5.4**
* Initial build customized for Replica Analytics for live demo on June 24, 2020.


