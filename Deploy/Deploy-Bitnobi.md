By default, Bitnobi is bundled with a self-signed certificate to support HTTPS and this page describes the deployment steps with the bundled certificate. Self-signed certificates will generate browser warnings the first time that a user connects to your Bitnobi site. If you have a CA signed certificate and wish to use it instead, please see [[this section|Deploy Bitnobi (w CA signed cert)]] after completing the deployment steps below.

Log into the server and open a terminal window for the following steps. 

### 0. Verify that Docker is installed

Bitnobi is distributed as docker images and so docker community edition must be installed on your target server. To test if docker is installed type the command `docker -v` and it should return something like:
```
Docker version 19.03.5, build 633a0ea838
```
If you need to install docker, Here is the condensed sequence of commands. Note that you need to type `y` after some of them. :
```
sudo apt update

sudo apt install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common
    
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
   
sudo apt update

sudo apt install docker-ce

sudo groupadd docker

sudo usermod -aG docker $USER
```

After executing the above commands, you need to logout and login again for the `usermod` change to take effect.

These were extracted from the following links:
* https://docs.docker.com/install/linux/docker-ce/ubuntu/ 
* https://docs.docker.com/install/linux/linux-postinstall/#manage-docker-as-a-non-root-user


### 1. Remove Old Bitnobi Deployment
If you have a previously installed Bitnobi containers and images you need to remove them prior to installing a new ones.
The docker command `docker ps -a` will list which containers are present and `docker images` will list the images loaded on the server.

The following commands will remove the existing bitnobi containers and images:
```
...tbd
```

### 2. Obtain Bitnobi Docker Images
Login to the Bitnobi docker repository using your assigned userid/password and then pull the following images to your server.
```
docker login demo.bitnobi.com:5043
docker pull demo.bitnobi.com:5043/bitnobi-be-dec-2019-pilot
docker pull demo.bitnobi.com:5043/bitnobi-fe-dec-2019-pilot
docker pull demo.bitnobi.com:5043/bitnobi-jupyter-dec-2019-pilot
docker pull demo.bitnobi.com:5043/bitnobi-mongodb-dec-2019-pilot
```
The pull requests can take a few minutes to complete. Once they are available use the following docker commands to give them an alternative set of tags:
```
docker image tag demo.bitnobi.com:5043/bitnobi-be-dec-2019-pilot bitnobi-backend
docker image tag demo.bitnobi.com:5043/bitnobi-fe-dec-2019-pilot bitnobi-front-nginx
docker image tag demo.bitnobi.com:5043/bitnobi-jupyter-dec-2019-pilot bitnobi-jupyter
docker image tag demo.bitnobi.com:5043/bitnobi-mongodb-dec-2019-pilot bitnobi-mongodb
```

### 3. Deploy and Initialize Bitnobi

Change to directory that is mounted on a drive >= 60GB. In our Azure VM creation example, we mounted a 60 GB drive on directory `/datadrive`:
```
cd /datadrive
```
Alternatively if your primary partition has adequate space you could just do this in your home directory:
```
cd ~
```

You can now extract the Bitnobi scripts from the bitnobi-backend  docker image by temporarily mounting a container:
```
docker run --name temp-container-name bitnobi-backend /bin/true
docker cp temp-container-name:/home/Bitnobi-V1/hostScripts bitnobi
docker rm temp-container-name
```
If you run into permission problems in the /datadrive directory, you may need to change its ownership to the current user:
```
sudo chown -R $USER /datadrive
```

These extracted scripts externalize the storage of MongoDB data, Jupyter notebooks, log files and backup directory. There is one-time initialization phase during deployment after which the `start-all.sh` and `stop-all.sh` scripts can be used to start and stop Bitnobi.

The initialization is done by the following sequence of commands
```
cd bitnobi
docker network create --driver bridge bitnobi_nw
./setup-host.sh
./email-init-env.sh
./init-mongodb.sh
./init-bitnobi-be.sh
```
The initialization will create files in the `config` subdirectory. The `bitnobi_env.list` file is used to set the environment variables for the bitnobi backend container during startup.

Bitnobi's "forgot password" function needs to email a reset link to a user, and so Bitnobi needs access to an email host.
Note that if you plan to install Bitnobi into a cloud environments like Azure, it will likely block the anonymous SMTP port 25 and you may be required to use an authenticated email service such as SendGrid.

If you are using a `postfix` mail server on your host, you will need to
modify its configuration to accept SMTP relay from docker containers.
To do this edit the `/etc/postfix/main.cf` file to modify the `mynetworks` line to contain:
```
      mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128 172.16.0.0/12
```
and then restart postfix:
```
    sudo service postfix restart
```

### 6. Start Bitnobi Processes
Once you have started Bitnobi (`./start-all.sh`), you can use the `docker stats` command to verify that all the
containers are running.

### 7. Open Bitnobi UI
Now open a Chrome browser and navigate to `https://<server name>:3000`. This should open the Bitnobi main page. Please note that because you are using a self-signed certificate the browser will generate warnings the first time that you access the Bitnobi site.

### 9. Create Admin User
The first user to sign up to Bitnobi will become the `admin` user. Please sign up now and define a username and password for the admin user.
