**Make Sure everything is up to date**

`sudo apt update && sudo apt -y upgrade && sudo apt -y autoremove`

**Install .Net**

`curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg`
`sudo mv microsoft.gpg /etc/apt/trusted.gpg.d/microsoft.gpg`
`sudo sh -c 'echo "deb [arch=amd64] https://packages.microsoft.com/repos/microsoft-ubuntu-xenial-prod xenial main" > /etc/apt/sources.list.d/dotnetdev.list'`
`sudo apt-get install apt-transport-https`
`sudo apt-get update`
`sudo apt-get install dotnet-sdk-2.1.103`

**Clone the repo**

`git clone https://github.com/spartacrypt/Redstone.git  `
`#git clone https://github.com/thecrypt0hunter/Redstone.git`
`cd Redstone`
`git submodule update --init --recursive`

**You can test in by running this command**

`cd ~/Redstone/src/Redstone/Redstone.RedstoneD`
`dotnet run -testnet -mine -mineaddress="wallet address"`

**Setup the config file**
`sudo nano ~/.stratisnode/redstone/RedstoneTest/redstone.conf`

`#----`
`rpcuser=redstone`
`rpcpassword=gTYH8ienovuDwzIKE75`
`#rpcallowip=127.0.0.1`
`#----`
`listen=1`
`server=1`
`daemon=1`
`maxconnections=64`
`#----`
`#addnode=35.176.127.127`

**Make startup file**

`sudo nano ~/redstoned`

`#!/bin/bash`
`export DOTNET_CLI_TELEMETRY_OPTOUT=1`
`cd /home/ubuntu/Redstone/src/Redstone/Redstone.RedstoneD`
`dotnet run -testnet -mine -mineaddress="TNd62DUQEHztwgScvkPvbE2uWdkvCYcsw7"`


**#Setup as a service#**

`sudo nano /etc/systemd/system/redstoned@root.service`

`[Unit]`
`Description=redstoned`
`After=network.target`

`[Service]`
`Type=simple`
`User=%i`
`ExecStart=/home/ubuntu/redstoned`

`[Install]`
`WantedBy=multi-user.target`

**#Nearly there#**

`sudo chmod 777 ~/redstoned`
`sudo systemctl --system daemon-reload`
`sudo systemctl enable redstoned@root`
`sudo systemctl start redstoned@root`

**#Check its working then ctrl-c#**

`sudo journalctl -f -u redstoned@root`

**#If you need to restart the service#**

`sudo service redstoned@root restart`

**#Here's an upgrade script#**

`sudo nano ~/upgrade`

`#!/bin/bash`
`sudo service redstoned@root stop`
`sudo apt update -y && sudo apt upgrade -y &&`
`cd ~/redstone &&`
`git pull &&`
`sudo service redstoned@root start`

`sudo chmod 777 ~/upgrade`