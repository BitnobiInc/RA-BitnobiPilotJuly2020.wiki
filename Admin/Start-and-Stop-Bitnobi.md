
# Stopping Bitnobi
1. Open a terminal session on the server and run the `docker ps -a` command to verify that the Bitnobi containers are still running. This should display something like:
```
$ docker ps -a
CONTAINER ID        IMAGE                 COMMAND                  CREATED             STATUS              PORTS                    NAMES
79f6966450b6        ra-bitnobi-frontend   "/docker-entrypoint.…"   16 hours ago        Up 16 hours         0.0.0.0:3001->80/tcp     ra-bitnobi-frontend
7835dac51ae6        ra-bitnobi-backend    "docker-entrypoint.s…"   16 hours ago        Up 16 hours         0.0.0.0:8001->8000/tcp   ra-bitnobi-backend
363af28c5646        bitnobi-mongodb       "docker-entrypoint.s…"   16 hours ago        Up 16 hours         27017/tcp                ra-bitnobi-mongodb
fa6c5f736c45        bitnobi-jupyter       "/bin/bash -c 'nohup…"   16 hours ago        Up 16 hours         0.0.0.0:8889->8888/tcp   ra-bitnobi-jupyter

```

2. In the terminal session on your Bitnobi server navigate to the main bitnobi directory (e.g. ~/ra-bitnobi).
3. run the `./stop-compose.sh` command
4. After a few seconds type `docker ps -a` to list the docker containers. This should no longer show any bitnobi containers.

# Starting Bitnobi
1. Open a terminal session on the server and run the `docker ps -a` command to verify that none of the Bitnobi containers are running.
2. In the terminal session on your Bitnobi server navigate to the main bitnobi directory (e.g. ~/ra-bitnobi).
3. run the `./start-compose.sh` command
4. After a few seconds type `docker ps -a` to list the docker containers. This should display something like:
```
$ docker ps -a
CONTAINER ID        IMAGE                  COMMAND                  CREATED             STATUS              PORTS                    NAMES
39e8f8f07692        tpl-bitnobi-frontend   "nginx -g 'daemon of…"   45 minutes ago      Up 45 minutes       0.0.0.0:3000->80/tcp     bitnobi-frontend
fd6688d74b2d        tpl-bitnobi-backend    "/home/Bitnobi-V1/st…"   49 minutes ago      Up 49 minutes       8000/tcp                 bitnobi-backend
aba3a18d83d1        tpl-bitnobi-mongodb    "docker-entrypoint.s…"   49 minutes ago      Up 49 minutes       27017/tcp                bitnobi-mongodb
2e628c3c7c99        tpl-bitnobi-jupyter    "/bin/bash -c 'nohup…"   50 minutes ago      Up 49 minutes       0.0.0.0:8888->8888/tcp   bitnobi-jupyter
```
5. Go to the logs directory and examine the server-out.log file. The start of this file should show a successful connection to MongoDB, and a vault status of "sealed":false. There should be no error messages.

