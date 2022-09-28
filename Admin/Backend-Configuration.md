During Bitnobi deployment, the `init.sh` script prompts the operator for information and then creates the file
`config/bitnobi_env.list`.
 
These configuration settings are passed to the Bitnobi backend process at start time as environment variables. 

Should you need to change the settings at some later date, you should manually edit the `config/bitnobi_env.list` file and then restart Bitnobi. Each line of the `config/bitnobi_env.list` file defines one environment variable and a value using the format:
```
ENVIRONMENT_VARIABLE=value
```

Below is a description of these environment variables, grouped by category.


***

### Email settings
See the page [[Changing Email Configuration]] for more detail on configuring Bitnobi Email settings.

| Variable name | Description | Default value |
|---|---|---|
|DISABLE_EMAIL| Switch to prevent Bitnobi from trying to send email notifications.| Email is enabled if set to false or not defined, disabled if set to true.|
| MAILER_FROM | "from" value used when Bitnobi sends an email | |
| MAILER_HOST | host name for email server | |
| MAILER_PORT | port number for email server | |
| SENDGRID_API_KEY | key for accessing SendGrid email service | |
| SMTP_PASSWORD | password when using secure SMTP | |
| SMTP_USER | userid when using secure SMTP |


***

### Replica Synthesis settings

| Variable name | Description | Default value |
|---|---|---|
| REPLICA | Enables replica-synthesis features and labelling in UI | Disabled if set to false or not defined, enabled if set to true. |
| REPLICA_ANALYTICS_API_CLIENT_ID| client ID and secret needed to authenticate with replica-synthesis API calls (v1.9.x and later)| |
| REPLICA_ANALYTICS_API_CLIENT_SECRET | client ID and secret needed to authenticate with replica-synthesis API calls (v1.9.x and later)| |
| REPLICA_ANALYTICS_BASE_URL | base URL for making API calls to replica-synthesis processes. If the replica-synthesis process is moved to a different VM this value may need to be updated. | |
| REPLICA_TERM_CONDITION_LINK | URL for "Terms and Conditions" link displayed on signup screen | if not defined, link will open a browser tab to the Bitnobi login screen |
| TIME_BETWEEN_STATUS_CHECKS | how often backend polls replica-synthesis for job status | 3000 seconds |
| REPLICA_MAX_SIMULATOR_ATTACHMENT | Maximum number of files that can be attached to a Simulator model | 5 |
| REPLICA_API_SCOPES | string of scopes to be used when Bitnobi authenticates with replica-synthesis-api. e.g. "read:job write:job delete:job read:simulator write:simulator delete:simulator read:usage_license read:info" | none |

***

### JupyterHub settings

Identifies where and how Bitnobi can access a JupyterHub.

| Variable name | Description | Default value |
|---|---|---|
| BITNOBI_JUPYTER_HUB_HOST | URL used by backend to connect to a JupyterHub | can leave blank if not using a JupyterHub |
| BITNOBI_JUPYTER_HUB_TOKEN | token used by backend to authenticate with JupyterHub |  |
| BITNOBI_JUPYTER_HOST | Obsolete. Will be deleted in a future release. | |


***

### MongoDB settings
These let the Bitnobi backend know how to connect to MongoDB.

| Variable name | Description | Default value |
|---|---|---|
| BITNOBI_MONGODB_HOSTNAME | hostname used by backend to access MongoDB. Normally the name of the MongoDB container.  |  |
| BITNOBI_MONGODB_PORT | port number used by backend to access MongoDB. Normally 27017. |  |
| BITNOBI_MONGODB_USERNAME | Credential used by backend to access MongoDB |  |
| BITNOBI_MONGODB_PASSWORD | Credential used by backend to access MongoDB |  |
| BITNOBI_MONGODB_TLS | Backend will use TLS to access MongoDB if this is set |  |


***

### Miscellaneous Backend settings

| Variable name | Description | Default value |
|---|---|---|
| APP_ACCESS_TOKEN_EXPIRY | JSON web token expiry time in seconds.  | (60 * 5)  i.e. 5 minutes |
| APP_BASE_URL | The URL used in a browser to access the Bitnobi UI. Used by Bitnobi when composing password reset link. |  |
| APP_MAX_FILE_UPLOAD_SIZE_MBYTES | Maximum file size in Mbytes for uploading | 25 |
| APP_PASSWORD_HISTORY_THRESHOLD | Number of old password to be kept in history for NO-PASSWORD-REUSE policy | 12 |
| APP_REFRESH_TOKEN_EXPIRY | JSON web token is auto-refreshed until refresh token expires. Value is in seconds. | (60 * 60 * 24) i.e. 24 Hours |
| BITNOBI_CONSOLE_LEVEL | Controls the logging level for backend processes. Normally set to 'info' but other values are 'debug', 'error', 'warning' |  |
| BITNOBI_LOG_REPORT_LAST_NUM_LINES | Number of lines from the end of each logfile to include in "Download Logs" report | 100 |
| BITNOBI_UPLOAD_PATH | path in backend container for holding uploaded files for Importer element. | /External/uploads |
| BITNOBI_USE_LINUX_USERNAME_RULES | when defined Bitnobi will enforce linux username rules when a new user is created. This means that usernames must start with a lowercase or underscore, followed by zero to thirty alphanumeric characters | undefined |
| DATA_MANAGEMENT_SERVER_POLLING_INTERVAL_MSEC| sets how often that Bitnobi polls the workflow result set expiry date. Value is specified in milliseconds| 9000 mSec|
|EXPIRE_USER_POLLING_INTERVAL_SEC |sets how often that Bitnobi polls the user expiry date. Value is specified in seconds | |
| FAILED_LOGON_LOCKDOWN_THRESHOLD | User account will be disabled after a number of failed signin attempts | 4 |
| NODE_ENV | Sets the operating mode of the backend. Must be set to 'production' in a normal deployment. Other modes are used during development and testing. |  10 seconds|
| MEMORY_USE_LOGGING| Set to true to log memory use during workflow execution. | false |
| MEMORY_USE_LOGGING_PERIOD_MSEC| sets the period in MSec for memory use logging. | 30000 |
| SCRIPT_IMAGE| docker image name used by backend to execute python and R code for Script workflow element. |  |
| SOCKET_PATH | path to docker socket in backend container. | /var/run/docker.sock |


***

### Hashicorp Vault settings
These should never be changed.

| Variable name | Description | Default value |
|---|---|---|
| VAULT_FIRST_KEY |  |  |
| VAULT_SECOND_KEY |  |  |
| VAULT_ADDR | URL used by backend to connect to vault process |  |
| VAULT_SKIP_VERIFY |  |  |
| VAULT_TOKEN | token used by backend to authenticate with vault |  |



