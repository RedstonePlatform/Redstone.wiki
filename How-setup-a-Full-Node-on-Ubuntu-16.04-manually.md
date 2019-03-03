**Make sure everything is up to date**

`sudo apt update && sudo apt -y upgrade && sudo apt -y autoremove`

**Install .Net**

[Link to Microsoft download page.](https://dotnet.microsoft.com/download/linux-package-manager/ubuntu16-04/sdk-current)

`wget -q https://packages.microsoft.com/config/ubuntu/16.04/packages-microsoft-prod.deb`
`sudo dpkg -i packages-microsoft-prod.deb`
`sudo apt-get install apt-transport-https`
`sudo apt-get update`
`sudo apt-get install dotnet-sdk-2.2`

**Clone the repo**

`git clone https://github.com/RedstonePlatform/Redstone.git`
`cd Redstone`\
`git submodule update --init --recursive`


**You can test in by running this command**

`cd ~/Redstone/src/Redstone/Redstone.RedstoneD`\
`dotnet run -testnet -mine -mineaddress="wallet address"`

**Setup the config file**

`sudo nano ~/.stratisnode/redstone/RedstoneTest/redstone.conf`

`#----`\
`rpcuser=redstoneuser`\
`rpcpassword=longpassword`\
`#rpcallowip=127.0.0.1`\
`#----`\
`listen=1`\
`server=1`\
`daemon=1`\
`maxconnections=64`\
`#----`\
`#addnode=35.176.127.127`

**Make startup file**

`sudo nano ~/redstoned`

`#!/bin/bash`\
`export DOTNET_CLI_TELEMETRY_OPTOUT=1`\
`cd /home/ubuntu/Redstone/src/Redstone/Redstone.RedstoneD`\
`dotnet run -testnet -mine -mineaddress="walletaddress"`\


**#Setup as a service#**

`sudo nano /etc/systemd/system/redstoned@root.service`\

`[Unit]`\
`Description=redstoned`\
`After=network.target`\
\
`[Service]`\
`Type=simple`\
`User=%i`\
`ExecStart=/home/ubuntu/redstoned`\
\
`[Install]`\
`WantedBy=multi-user.target`

**#Nearly there#**

`sudo chmod 777 ~/redstoned`\
`sudo systemctl --system daemon-reload`\
`sudo systemctl enable redstoned@root`\
`sudo systemctl start redstoned@root`

**#Check its working then ctrl-c#**

`sudo journalctl -f -u redstoned@root`

**#If you need to restart the service#**

`sudo service redstoned@root restart`

**#Here's an upgrade script#**

`sudo nano ~/upgrade`

`#!/bin/bash`\
`sudo service redstoned@root stop`\
`sudo apt update -y && sudo apt upgrade -y &&`\
`cd ~/redstone &&`\
`git pull &&`\
`sudo service redstoned@root start`

`sudo chmod 777 ~/upgrade`