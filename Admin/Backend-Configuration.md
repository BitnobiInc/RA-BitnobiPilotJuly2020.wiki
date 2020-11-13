During Bitnobi deployment, the `init.sh` script prompts the operator for information and then creates the file
`config/bitnobi_env.list`.
 
These configuration settings are passed to the Bitnobi backend process at start time as environment variables. 

Should you need to change the settings at some later date, you should manually edit the `config/bitnobi_env.list` file and then restart Bitnobi. Each line of the `config/bitnobi_env.list` file defines one environment variable and a value using the format:
```
ENVIRONMENT_VARIABLE=value
```

Below is a description of these environment variables, grouped by category.


### Email settings
See the page [[Changing Email Configuration]] for more detail on configuring Bitnobi Email settings.

| variable name | description | default value |
|---|---|---|
| MAILER_FROM | "from" value used when Bitnobi sends an email | |
| MAILER_HOST | host name for email server | |
| MAILER_PORT | port number for email server | |
| SENDGRID_API_KEY | key for accessing SendGrid email service | |
| SMTP_PASSWORD | password when using secure SMTP | |
| SMTP_USER | userid when using secure SMTP |

