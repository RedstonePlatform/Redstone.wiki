# How to updating to the new Redstone Core Wallet

WIN = Windows Instructions, MAC = Macintosh Instructions, LUX = Linux Instructions

**_PLEASE READ ALL INSTRUCTIONS BEFORE UPDATING_**

1. [Download the latest Redstone Core Wallet.](https://github.com/RedstonePlatform/Redstone-Wallet/releases)
2. Backup your wallet.json in a secure location. This file can be used to recover your wallet, and should be kept offline.

- {WIN} Run (Win+R) %appdata%\redstonenode\redstone\RedstoneMain\
- {MAC} Search within the top right magnifying option for ~/.redstonenode/redstone/RedstoneMain/
- {LUX} Located in your home directory ~/.redstonenode/redstone/RedstoneMain/

3. Stop your wallet
4. End Redstone.RedstoneFullNodeD in the Task Manager
5. Uninstall the old wallet
6. {WIN} Make sure that all of the files in C:\Program Files\Redstone Core are deleted (also check C:\Program Files (x86))
7. Delete everything in: \RedstoneMain\
8. Install new wallet.
9. Restore from wallet.json or secret words.