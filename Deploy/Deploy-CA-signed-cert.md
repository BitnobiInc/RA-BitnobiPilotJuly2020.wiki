If you have a signed SSL certificate from a Certificate Authority that you wish to use with Bitnobi, you need take some extra steps after deploying Bitnobi. 

The example below uses certificates obtained from letsencrypt. Instructions for obtaining letsencrypt for an Azure VM are [[here|Create letsencrypt cert on Azure VM]]. If you are using a certificate from a different CA, you should update the paths for the location of your certificate and key.

Please use `SSH` (`PuTTY` command in Windows) to log into your Bitnobi server.

### 1. Stop the Bitnobi frontend
Use the `docker ps -a` command to see if the Bitnobi processes are running. If so, you will need to halt the `bitnobi-frontend` process with the command:
```
docker stop bitnobi-frontend
```

### 2. Modify Bitnobi frontend start script.

Go to the directory in which you installed bitnobi and use a text editor edit the file `start-bitnobi-fe.sh`. Add two lines to mount the certificates as follows. Substitute your FQDN for `test-bitnobi-1.centralus.cloudapp.azure.com`. If your certificate and key are not from letsencrypt, then use your certificate and key path for the `source=` value:

```
#!/bin/bash
. ./common.sh

docker run -d --rm -p $FRONTEND_PORT:80 \
--name $FRONTEND_CONTAINER_NAME \
--mount type=bind,source="$(pwd)"/nginx/logs,target=/var/log/nginx \
--mount type=bind,source="$(pwd)"/nginx/conf.d,target=/etc/nginx/conf.d \
--mount type=bind,source=/etc/localtime,target=/etc/localtime,readonly \
--mount type=bind,source=/etc/letsencrypt/live/test-bitnobi-1.centralus.cloudapp.azure.com/fullchain.pem,target=/etc/ssl/certs/cert.pem,readonly \
--mount type=bind,source=/etc/letsencrypt/live/test-bitnobi-1.centralus.cloudapp.azure.com/privkey.pem,target=/etc/ssl/private/key.pem,readonly \
--network=$NETWORK_NAME \
$FRONTEND_IMAGE

```

### 3. Start the Bitnobi frontend
If all the other Bitnobi processes are already running, use the `./start-bitnobi-fe.sh` command to start the frontend. If all the Bitnobi processes were stopped, use the `./start-all.sh` command.

Next use the `docker ps -a` command to verify that the `bitnobi-frontend` container was started successfully, then use Chrome to open the Bitnobi URL (e.g. https://test-bitnobi-1.centralus.cloudapp.azure.com:3000/). The Chrome browser should display the "lock" icon to the left of the address bar.
