The configuration of how Bitnobi sends email notifications is controlled through environment variables.
During Bitnobi deployment, the init script will prompt the operator for email configuration and set the environment variables in the `config/bitnobi_env.list` file.

Should you need to change the email settings at some later date, this can by done by manually editing the `config/bitnobi_env.list` file and then restarting Bitnobi. Each line of the `config/bitnobi_env.list` file defines one environment variable and a value using the format:
```
ENVIRONMENT_VARIABLE=value
```

There are currently 3 main types of email services supported:
* SendGrid service
* secure SMTP such as that used by AWS Simple Email Service (SES)
* basic SMTP such as the linux postfix service.


The environment variables for each email service type as well as example values are described below. 
Please substitute the specific values for your configuration to the right of the equals sign.

## SendGrid Service

Adding the lines:
```
MAILER_FROM=bitnobi@demo.bitnobi.com
SENDGRID_API_KEY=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
```
to the `config/bitnobi_env.list` file tells Bitnobi to use the SendGrid email service with the specified key. 
The MAILER_FROM value will be used to set in the From line of the email.

When configuring for SendGrid, you should delete the lines for other email env variables:
```
MAILER_HOST=
MAILER_PORT=
SMTP_USER=
SMTP_PASSWORD=
```

## Secure SMTP

Enabling a secure SMTP configuration requires adding the following lines to the `config/bitnobi_env.list` file:
```
MAILER_FROM=bitnobi@demo.bitnobi.com
MAILER_HOST=email-smtp.us-east-2.amazonaws.com
MAILER_PORT=465
SMTP_USER=AKIAYT4TYTCIS4CHXXXX
SMTP_PASSWORD=BGYGNs8gZJKDBJt8Hv9QDFVZJl/x7rjLcv5uPDHXXXXX
```
The above example is for AWS SES. The MAILER_HOST must be obtained from your AWS SES Management Console. 
The SMTP_USER and SMTP_PASSWORD should contain the credentials created by the AWS SES SMTP Settings > "Create My SMTP Credentials" button.
Another constraint of AWS SES is that the MAILER_FROM value must correspond to a "Verified Email Address" in AWS. This verification must be done through the AWS SES Console, go to "Email Addresses" link and Click the “Verify a New Email Address” link.

When configuring for Secured SMTP, you should delete the lines for other email env variables:
```
SENDGRID_API_KEY=
```

## Basic SMTP
Enabling a basic SMTP configuration requires adding the following lines to the `config/bitnobi_env.list` file:
```
MAILER_FROM=bitnobi@demo.bitnobi.com
MAILER_HOST=130.63.83.33
MAILER_PORT=25
```
The MAILER_FROM value will be used to set in the From line of the email.

When configuring for basic SMTP, you should delete the lines containing other email env variables:
```
SMTP_USER=
SMTP_PASSWORD=
SENDGRID_API_KEY=
```

## Disabling Email Notifications
Normally email notifications should be enabled, but if you do not want Bitnobi to attempt to send any email notifications the you can add this line:
```
DISABLE_EMAIL=true
```
To re-enable email, simply delete the line and restart Bitnobi.
