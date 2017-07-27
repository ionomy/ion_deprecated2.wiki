# Installing iond-masternode on VPS - version : v2.1.6.0-61402  -  Good for Mainnet or Testnet

**Tested on Vultr VPS – Ubuntu 16.04**

****Log in to your VPS****

	Check your OS   

        `lsb_release -a`

**Recommend change password** to a new secure one that only you know instead of default one supplied
	
`passwd root`

**Ensure that your system is up to date and fully patched**

	`apt-get update -y && apt-get upgrade -y && apt-get autoremove -y`

**Install Dependencies**

	`apt-get install git build-essential libtool autotools-dev autoconf pkg-config libssl-dev libcrypto++-dev libevent-dev automake libminiupnpc-dev libgmp-dev libboost-all-dev`

`add-apt-repository ppa:silknetwork/silknetwork`
	
`apt-get update`

`apt-get install libdb4.8-dev libdb4.8++-dev`

**NOTE:** If you get an error message like "sudo: add-apt: command not found" then you will need to perform the commands at end of this document to get the latest version of GIT installed'

**Expand Your Swap File** (Optional if you have 2GB or more of RAM) see instructions at end

Clone the ionomy github repository

	``git clone https://github.com/cevap/ion  ion``

**Compile the ION Daemon (Server)**

`cd ion`

`./autogen.sh;./configure;make`

**note:** there will be warnings when compiling, this is normal 

**Create an empty configuration file** (ioncoin.conf) for the ion Daemon Client

**Move back to root folder**

`cd`  

**Create the wallet directory** .ioncoin. **The ion daemon client will look for the ioncoin.conf file in this directory.**

		`mkdir .ioncoin`

		`cd .ionomy`


**Setting up a single masternode on daemon (iond)**

	`nano ioncoin.conf`

	copy/paste or type the end of document example in to ioncoin.conf and make changes to fit your masternode

**ctrl+o #to save**
**enter #to confirm**
**ctrl+x #to exit**

**Get masternode private key from daemon then edit ion.conf file.** 

Open blank document to copy/paste key to/from

`cd /root/ion/src`
`./iond`
`./iond masternode genkey`

**copy/paste generated key in to blank document (verify they are the same)**

            `nano /root/.ioncoin/ioncoin.conf`

**copy/paste generated key in to ioncoin.conf and change masternodeaddr to VPS IP also remove #’s from bottom 4 then save (_verify they are the same_)**

**ctrl+o #to save**<br>
**enter #to confirm**<br>
**ctrl+x #to exit**<br>

**Restart iond to read new ioncoin.conf**

`killall -9 iond`
`./iond`

**Get default address or create a new wallet address or import a private key**

	**Get default wallet address**

		`./iond listreceivedbyaddress 0 true`

	**Create a new wallet address**

		`./iond getnewaddress <optional account name>`

	**Import a wallet private key**

		`./iond importprivkey <key> <optional account name>`

**Get your wallet private key and store somewhere safe and secure, ONLY way to recover if wallet.dat or VPS is lost**

	`./iond dumpprivkey <wallet address>`

**Encrypt your wallet (optional but recommended) don’t forget password, no way to recover**

	`./iond encryptwallet "yourwalletpassword"`

**Start masternode**

	Before blockchain is synched, masternode cannot be started

	Use  `/root/ion/src/iond -datadir=.ioncoin masternode debug`  to check status of blockchain sync (can take around an hour to sync)
		**Message :** Masternode Sync in progress. Must wait until sync is complete to start masternode.

	After blockchain is synched, masternode can be started
	
	Use same above command to check status

		**Message :** Masternode not capable to be started (Could not find suitable coins!)
		**Note :** if you see the following message, then port= and masternodeaddr= don’t have matching ports.
			Masternode not capable to be started (Could not connect to xxx.xxx.xxx.xxx:xxxxx)  	

Send **EXACTLY** 20,000 ION to your wallet address

**Notes:**

__ioncoin.conf example for an iond masternode:__

rpcuser= ionrpc(example)<br>
rpcpassword=2qiSSvZWWYAKSW8px4ADM7E5zzLe8x9ie1gt1jLfhZEv(example)<br>
rpcport=51111<br>
rpcallowip=127.0.0.1<br>
port=12701(port should be the same as masternodeaddr=)<br>
daemon=1<br>
server=1<br>
listen=1<br>
maxconnections=200<br>
#mnconflock=0<br>
#masternode=1<br>
#masternodeaddr=your Internet ISP IP:12701(port should be the same as port=)<br>
#masternodeprivkey=your masternode private key (paste or type from document)<br>

**note:** If you get an error message like "sudo: add-apt: command not found" then you will need to perform the following commands to get the latest version of GIT installed'. Once you have done this try the command above again

  `apt-get install software-properties-common python-software-properties`<br> 
  `add-apt-repository ppa:git-core/ppa`<br> 
  `apt-get update`<br>
  `apt-get install git`<br>

**Expand Your Swap File**

	**Create a swapfile that is 2GB:**

`fallocate -l 2G /swapfile`

	**Verify the swapfile size:**

`ls -lh /swapfile`

**We need to adjust the permissions on our file so that it isn't readable by anyone besides root.** Allowing other users to read or write to this file would be a huge security risk. We can lock down the permissions by typing:

`chmod 600 /swapfile`

**Verify the swapfile permissions:**

`ls -lh /swapfile`

The result should look like:

-rw------- 1 root root 2.0G Apr 28 17:19 /swapfile

Now that our file is more secure, we can tell our system to set up the swap space by typing:

`mkswap /swapfile`

Our file is now ready to be used as a swap space. We can enable this by typing:

`swapon /swapfile`

We can verify that the procedure was successful:

`swapon -s`

We have a new swap file here. We can use the free utility to corroborate our findings:

`free -m`

We have our swap file enabled, but when we reboot, the server will not automatically enable the file. We can change that though by modifying the fstab file:

`nano /etc/fstab`

  	**note:** if you get a response like "sudo: nano: command not found", you may not have nano installed. To install nano please run the following command: `sudo apt-get install nano`

At the bottom of the file, you need to add a line that will tell the operating system to automatically use the file you created:
	    `/swapfile   none    swap    sw    0   0`

**Save and close the file when you are finished**

**ctrl+o #to save**<br>
**enter #to confirm**<br>
**ctrl+x #to exit**<br>
<br>
**Commands to manage iond and masternode**

	**iond**
	give list of available commands from root folder

		`/root/ion/src/iond -datadir=.ioncoin help`

	**Masternode**
	give list of available commands from root folder
		`/root/ion/src/iond -datadir=.ioncoin masternode help`
****-end****

****Many thanks goto Psionic for this guide.****