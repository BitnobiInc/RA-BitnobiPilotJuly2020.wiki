An AWS VM can be used to run Bitnobi.

AWS does offer a free tier for 12 months, but currently this is restricted to an EC2 instance (Linux t2.micro) that does not have enough RAM to run Bitnobi. At a very minimum 4 GB is required to run Bitnobi (t2.medium instance). Fortunately this is quite reasonably priced (around $1 USD/day).

Here is an example of the steps needed to create an AWS VM suitable for running the pilot version of Bitnobi. Please substitute your values for VM name, username etc.

### 1. Start:
* log into https://aws.amazon.com/console/ with your AWS account. In my case this took me to the US East (Ohio) Region.
* navigate to: `Services > Compute > EC2` and press the `Launch instance` button. 

### 2. Basics
in the **EC2** section:
* Select the Ubuntu Server 18.04 LTS / 64-bit (x86) VM
* Select the t2.medium instance (4 GiB RAM, 2 vCPU)
* press `Configure Instance Details` and enter:
```
Auto-assign Public IP - enable
```

### 3. Storage
Press the `Add Storage` button to go to the next step. default storage is 8 GiB, Free tier eligible for up to 30 GiB so enter 30 GiB for storage.

### 4. Add tags
Press the `Add tags` button to go to the next step. Nothing to add here.

### 5. Networking:
Press the `Configure Security Group` button. By default it enables SSH to access the VM.
Press the `Add rules` button to create Inbound Port rules for the following ports:
* port 3000 (Bitnobi Web UI)
* port 8888 (Jupyter notebooks)
* port 80 (HTTP port) for getting letencrypt certificate.
* port 443 (HTTPS port) for getting letencrypt certificate.

### 6. Launching VM
* Press the `Create new key pair` button and enter a name (e.g. bitnobi_aws_demo) for the key pair.
* Press the `Download (*.pem)` button to down load the file to your local laptop. This will be needed to establish an SSH session with your VM.
* Launch the VM.

### 7. Configuring PuTTY on your laptop
use PuTTYgen to transfrom *.pem file into a *.ppk file using the instructions at:
https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html

### 8. Connecting to your new VM

click "View Instances" in the AWS EC2 console to see status of VMs. Once your VM is deployed, make note of the public IP address and instance name. Something like:
```
public DNS: ec2-3-131-190-75.us-east-2.compute.amazonaws.com
public IP: 3.135.190.65
```
Here are instructions launch PuTTY on your Windows laptop and set up an entry for `bitnobi_aws_demo`:
* enter IP address into "Host Name" field, port 22
* select SSH for connection type, 
* Go to Category > Connection > Data, enter "ubuntu" for username
* Go to Category > Connection > SSH > Auth, click browser and select .ppk file for VM.
* Go to Category > Session and save settings.
* click `Open` to connect to your new AWS VM

Now you can continue with the Bitnobi deployment instructions in the [[Deploy Bitnobi (default)]] page and then the [[Deploy Bitnobi (w CA signed cert)]] page.

