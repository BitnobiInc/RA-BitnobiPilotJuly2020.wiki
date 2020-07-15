### Sharing your Workflow Result Set
* when you create a new workflow and run it, initially no one will have access to its result set except for the owner. 
* to share a workflow result set with other users, you must attach a policy to it. Any users matching the policy will be able to use it as a data source in their workflows or reports.

### Policy Definition and Matching
* for a policy to match a user, the user must have attribute/value pairs that exactly match every attribute/value in the policy. For example if the policy only has one attribute (e.g. `organization = Bitnobi`) then this will match all users that have an attribute `organization = Bitnobi`. If a policy has two attributes (e.g. `organization = Bitnobi`, `department=IT`) then all users that belong to the Bitnobi organization and are in the IT department will match.
* each policy must have at least 1 attribute.
* policies created by one user are visible only to the owner. For example every user that wishes to share workflow results with all users of the Bitnobi organization must create their own policy with `organization = Bitnobi`.

### Data Transfer
* the `Data Transfer` properties of a workflow sets the data transfer permissions for other users with which you have shared the workflow result set. The workflow owner will always have permission for data transfer of the result set. For example if you use a datasource created by another user that has restricted Data Transfer to `Jupyter` only, then you will not be able to download your workflow results as a `.csv` file.
* the admin user can control which users are enabled for Data Transfer by through the "Export" Policy Resource associated with a Policy.