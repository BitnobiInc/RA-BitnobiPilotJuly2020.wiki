### Sharing your Workflow Result Set
* when you create a new workflow and run it, initially no one will have access to its result set except for the owner. 
* to share a workflow result set with other users, you must attach a policy to it. Any users matching the policy will be able to use it as a data source in their workflows or reports.

### Policy Definition and Matching
* for a policy to match a user, the user must have attribute/value pairs that exactly match every attribute/value in the policy. For example if the policy only has one attribute (e.g. `organization = Bitnobi`) then this will match all users that have an attribute `organization = Bitnobi`. If a policy has two attributes (e.g. `organization = Bitnobi`, `department=IT`) then all users that belong to the Bitnobi organization and are in the IT department will match.
* each policy must have at least 1 attribute.
* policies created by one user are visible only to the owner. For example every user that wishes to share workflow results with all users of the Bitnobi organization must create their own policy with `organization = Bitnobi`.

### Data Transfer
*  By default, other users cannot download or transfer data that you have shared with them out of Bitnobi. Data Transfer access control allows you to  selectively enable specific Data Transfer methods if necessary.
* A Bitnobi user must have Data Transfer permission to use Data Transfer to download as .csv or upload to JupyterHub. The admin user controls this through policies and policy resources. If the Policy Resource for Data Transfer is disabled then the users that match the policy will not see the Data Transfer page in the Bitnobi UI.
* If you create a workflow that uses only datasources created by you, then all Data Transfer types are allowed for you. The Data Transfer Type settings for a workflow do not apply to the owner.
* If you share a workflow with another user, the Data Transfer Type settings on that workflow will control which Data Transfer operations are allowed for other users. For example if I restrict Data Transfer to `Jupyter` only, then other users will not be able to download my workflow results as a `.csv` file, nor download the results of any derived workflow.
* If you create a workflow using multiple shared datasources, then the most restrictive Data Transfer settings of any datasource will apply to your workflow.
