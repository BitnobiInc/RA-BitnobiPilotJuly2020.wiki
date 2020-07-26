A copy JupyterHub is deployed with Bitnobi to allow multi-user access
to Jupyter Notebooks and Jupyter Labs. 
Each user has a private workspace for their Jupyter notebooks.
 
### Accessing the Jupyter UI
JupyterHub is currently deployed on a separate VM from Bitnobi and so 
will have a different hostname from Bitnobi.

Please contact your administrator to get the Jupyter URL for your organization.

### Sign In
Each time that a new user is created in Bitnobi, a corresponding user with the same username is automatically created in JupyterHub.

The new user created in Jupyter does not yet have a password. Jupyter will accept any password the first time that a new user logs in and this becomes the new password. It is recommended that as soone as you create new account in Bitnobi, to go to the Jupyter page and set the same password there.

### Changing Password

### Using JupyterLabs

When a user logs into the JupyterHub, by default they are directed to a Jupyter notebooks UI. The URL is something like:
```
http://jupyterhost/user/pvytas/tree
```
If desired, the user can switch to a JupyterLabs IDE by replacing the 'tree' suffix with 'lab' in the browser address bar:
```
http://jupyterhost/user/pvytas/lab
```


