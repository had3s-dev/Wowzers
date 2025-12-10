
## Prerequisites

### 1. Create the Required Directory
Run the following command to create the necessary directory:
```sh
mkdir -p /home/o11
cd /home/o11
```
### 2. Install Nodejs/NPM
Run the following command to install the necessary software:
```sh
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install -y nodejs
```
## Setting Up & Starting the License Server Proxy

Run the following commands to set up and start the license server:

```sh
npm install -g pm2
npm install express

open server.js and add in your servers ip address to the ipAddress veriable then save

pm2 start server.js --name licserver --silent
pm2 startup
pm2 save

nohup ./run.sh > /dev/null 2>&1 &
```
