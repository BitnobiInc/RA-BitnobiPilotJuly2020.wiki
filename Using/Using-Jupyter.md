A copy JupyterHub is deployed with Bitnobi to allow multi-user access
to Jupyter Notebooks and Jupyter Labs. 
Each Bitnobi user has a private workspace for their Jupyter notebooks.
 
### Accessing the Jupyter UI
JupyterHub is currently deployed on a separate VM from Bitnobi and so 
will have a different hostname from Bitnobi.
Please contact your administrator to get the Jupyter URL for your organization. 
We recommend that you create a bookmarks in your browser for your main Bitnobi URL and the Jupyter URL.

### Sign In
Each time that a new user is created in Bitnobi, a corresponding user with the same username is automatically created in JupyterHub.

The new user created in Jupyter does not yet have a password. Jupyter will accept any password the first time that a new user logs in and this becomes the new password. It is recommended that as soon as you create new account in Bitnobi, to go to the Jupyter page and set the same password there.

### Changing Password
If you change your password in Bitnobi (or use the "forgot password" feature) this will only affect the Bitnobi password. To change your Jupyter password you will need to contact the administrator to reset the password. The next time that you sign in to Jupyter it will accept any password and this then becomes the new password.

### Using JupyterLabs

When a user logs into the JupyterHub, by default they are directed to a Jupyter notebooks UI. For username 'pvytas' the URL is something like:
```
https://jupyterhost/user/pvytas/tree
```
If desired, the user can switch to a JupyterLabs IDE by replacing the 'tree' suffix with 'lab' in the browser address bar:
```
https://jupyterhost/user/pvytas/lab
```

### Data Transfer from Bitnobi to Jupyter

While logged into Bitnobi, you can transfer a workflow result set to your Jupyter workspace in the form of a CSV file. The steps are:
* Navigate to the `Data Transfer` section,
* Press the `Create New` button. This pops up a `Create Data Transfer` dialog,
* in the dialog select a Data Source, enter a name and description and select the Data Transfer type as `Jupyter`, 
* enter the destination directory name (or enter period '.' for the top directory) and file name for your data in the Jupyter workspace, then press the `Create` button.
* this will create a new entry. To execute the data transfer press the options '...' and click on `Upload`.

Now go to your Jupyter UI and you should find the files in the specified directory. 
Should you re-run the workflow and get an new result set, you can use the existing Data Transfer entry to push a fresh copy to Jupyter.




