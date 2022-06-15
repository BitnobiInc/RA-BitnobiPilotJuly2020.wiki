There are some command line tools to help with Bitnobi administration.
To access these tools you need to SSH and log into the server hosting Bitnobi, open a terminal window and change to the directory where Bitnobi is installed (e.g. `~/ra-bitnobi`), then go to the `tools` subdirectory.

These tools require that Bitnobi containers be up and running.

### Summary of Command Line Tools

| Name | Description | usage |
|----|----|----|
|`bulk-user-create.sh`| bulk creation of Bitnobi users from a .csv file. Prompts user for the Bitnobi root password. | `./bulk-user-create.sh input_file.csv` |
|`list-attributes.sh`| lists all unique combinations of username, attribute, value in a .csv format. | `./list-attributes.sh` |
|`list-users.sh`| lists all defined Bitnobi users along with parameters and attributes in a .csv format | ./list-users.sh |
|`list-workflows.sh`| generates a summary of all workflows in .csv format | ./list-workflows.sh |
|`workflow-exec-time.sh`| lists the last execution date/time for a workflow along with elapsed time for the total workflow as well as each cell. Requires a workflow-id value from list-workflows.sh command. | `./workflow-exec-time.sh <workflow-id>`|
|`workflow-payloads.sh` | lists the cells along with their properties for a specific workflow.  Requires a workflow-id value from list-workflows.sh command. | `./workflow-payloads.sh <workflow-id>`|


### Bulk User Create command

The `bulk-user-create.sh` command will prompt you to enter the Bitnobi root user password 
(i.e. the first user created during Bitnobi deployment). 
No action will be taken if this password is incorrect.

The `bulk-user-create.sh` command takes a .csv file defining the users to created.
The first line of the .csv file consists of a header naming the fields to be read. These consist of the user profile properties and up to 4 attribute name/value pairs:

```
firstName,
lastName,
email,
username,
password,
expiryDate,
attr_1,
value_1,
attr_2,
value_2,
attr_3,
value_3,
attr_4,
value_4,
```

Each row in the .csv file after the header defines the details for one user.

The order of the columns does not matter. The `bulk-user-create.sh` command identifies the columns by the listed names above. If you make a typo or create some other header name, that column will be ignored.

Bitnobi will not allow creating duplicate usernames. If one of the rows in the .csv file has a username already in use, it will skip this row.

Here are the contents of a sample .csv file:
```
firstName,lastName,email,username,password,expiryDate,attr_1,value_1,attr_2,value_2
Fred,Flintsone,fred.flintstone@bedrock.com,fflintstone,test1234,2022/06/14,organization,Slate quarry,department,rocks
First, Last,
Barney,Rubble,barney.rubble@bedrock.com,barney,test1234,,organization,Slate quarry,,
```

Note that the 3rd line in this case is missing the username. This line will be ignored.
This example contains only two of the four possible attribute name/value pairs. If you leave an attribute name blank, it will be ignored.
The expiryDate field can contain a date (YYYY/MM/DD) after which the user account will be automatically changed to "inactive" state.
Leaving the expiryDate blank will allow that user to remain active until the admin changes its state via the UI.

The `list-users.sh` command is useful for checking which users already exist, and then verifying which users were created during a bulk create.

You will likely be using Excel to create the .csv file for your bulk user creation. Just create a .csv file with the sample contents above, edit in Excel and then use SCP to transfer the file to your Bitnobi VM then SSH to the server and run the `bulk-user-create.sh` command.

