*How to updating to the new Redstone Core Wallet*

WIN = Windows Instructions, MAC = Macintosh Instructions, LUX = Linux Instructions, ALL = All OS's Instructions

PLEASE READ ALL INSTRUCTIONS BEFORE UPDATING

[1 ALL] [Download the latest Redstone Wallet at](https://github.com/RedstonePlatform/Redstone-Wallet/releases)

[2 ALL] Backup your wallet.json in a secure location. This file can be used to recover your wallet, and should be kept offline.

{WIN} Run (Win+R) %appdata%\redstonenode\redstone\RedstoneMain\

{MAC} Search within the top right magnifying option for ~/.redstonenode/redstone/RedstoneMain/

{LUX} Located in your home directory ~/.redstonenode/redstone/RedstoneMain/

[3 ALL] Stop your wallet

[4 WIN] End Redstone.RedstoneFullNodeD in the Task Manager

[5 ALL] Uninstall the old wallet

[6 WIN] Make sure that all of the files in C:\Program Files\Redstone Core are deleted (also check C:\Program Files (x86))

[7 ALL] Delete everything in: \RedstoneMain\

[8 ALL] Install new wallet.

[9 ALL] Restore from wallet.json or secret words.

To Recover A Wallet From Secret words

Put your Old Password(used in wallet versions 0.1.11 and lower) in the RECOVERY PHRASE field

Put the password you want to use (could be the old or a new password) in the PASSWORD field

Wait for your wallet to sync the blockchain, that might take anywhere from a few minutes to a few hours depending on your connection.

Also make sure that your operating system is up to date and that your clock is synced to a server.

This will require a re-download of the database and blockchain

This can be done, be deleting the folders in the Redstone folder (see step 2 above for help finding this folder) Restart your wallet, and allow it to re-sync. 