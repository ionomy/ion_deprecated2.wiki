## Standard iond QT5 Build (Ubuntu 16.04) - VM 2GB RAM 20GB HDD   

**This can be used for Mainnet or Testnet**


**Check your OS**

lsb_release -a

From Desktop, open System Settings

Make sure Time Zone and Time are correct

Open Details and make sure OS is up to date

**Ensure that your system is up to date and fully patched**

	sudo apt-get update -y && sudo apt-get upgrade -y && sudo apt-get autoremove -y

**Install Dependencies**

	sudo apt-get install git build-essential libtool autotools-dev autoconf pkg-config libssl-dev libcrypto++-dev libevent-dev automake libminiupnpc-dev libgmp-dev libboost-all-dev

	sudo apt-get install libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler

	sudo apt-get install libqrencode-dev

`sudo add-apt-repository ppa:silknetwork/silknetwork`

`sudo apt-get update`

`sudo apt-get install libdb4.8-dev libdb4.8++-dev`

**NOTE:** If you get an error message like "sudo: add-apt: command not found" then you will need to perform the commands at end of this document to get the latest version of GIT installed'

Expand Your Swap File (Optional if you have 2GB or more of RAM) see instructions at end

**Compiling the QT**

**Clone the ionomy github repository**

		git clone https://github.com/cevap/ion ion

**Compile the ION QT (Desktop)**

`cd ion`<br>
`./autogen.sh`<br>
`./configure`<br>
`make`<br>

**Note:** “ion-qt” should be in  ion/src/qt  if build was successful

find . | grep ion-qt

`sudo make install`   **#run if build was successful**

ion-qt  #To start iond QT, then you can pin ion icon to launcher





**Creating ioncoin.conf (example)**

**NOTES:**

_To find ioncoin.conf open “Files” from Launcher, go to “View” in top toolbar and select “Show Hidden Files”. ioncoin.conf will be in the .ioncoin folder._
Bottom 4 hash tagged items are only used for Masternode operation.

rpcuser= ionrpc(example)<br>
rpcpassword=2qiSSvZWWYAKSW8px4ADM7E5zzLe8x9ie1gt1jLfhZEv(example)<br>
rpcallowip=127.0.0.1<br>
rpcport=52000      #unique between 30000 - 65535<br>
port=51000         #unique between 30000 - 65535<br>
daemon=1<br>
server=1<br>
listen=1<br>
#testnet=1        #this is used if you want to be on testnet instead of mainnet<br>
maxconnections=200      #this is optional and is personal preference<br>

**For operating a masternode**<br>

#mnconflock=0<br>
#masternode=1<br>
#masternodeaddr=your Internet ISP IP:12701        #port should be the same as “port=” when masternode is local or the port:IP of your VPS if not local MN<br>
#masternodeprivkey= your iond generated masternode key       #paste or type from document where you saved<br>


**note:** If you get an error message like "**sudo: add-apt: command not found**", then you will need to perform the following commands to get the latest version of GIT installed'. Once you have done this try the command above again.

  `sudo apt-get install software-properties-common python-software-properties `

  `sudo add-apt-repository ppa:git-core/ppa `

  `sudo apt-get update `

  `sudo apt-get install git `


**Expand Your Swap File (Optional if you have 2GB or more of RAM)**

**Create a swapfile that is 2GB:**

`sudo fallocate -l 2G /swapfile`

	**Verify the swapfile size:**

`sudo ls -lh /swapfile`

**We need to adjust the permissions on our file so that it isn't readable by anyone besides root. Allowing other users to read or write to this file would be a huge security risk. We can lock down the permissions by typing:**

`sudo chmod 600 /swapfile`

**Verify the swapfile permissions:**

`sudo ls -lh /swapfile`

**The result should look like:**

-rw------- 1 root root 2.0G Apr 28 17:19 /swapfile

**Now that our file is more secure, we can tell our system to set up the swap space by typing:**

`sudo mkswap /swapfile`

**Our file is now ready to be used as a swap space. We can enable this by typing:**

`sudo swapon /swapfile`

**We can verify that the procedure was successful:**

`sudo swapon -s`

**We have a new swap file here. We can use the free utility to corroborate our findings:**

`free -m`

**We have our swap file enabled, but when we reboot, the server will not automatically enable the file. We can change that though by modifying the fstab file:**

`sudo nano /etc/fstab`

  	**Note:** if you get a response like "**sudo: nano: command not found**", you may not have nano installed. To install nano please run the following command: `sudo apt-get install nano`

At the bottom of the file, you need to add a line that will tell the operating system to automatically use the file you created:
	    `/swapfile   none    swap    sw    0   0`

**Save and close the file when you are finished:**

ctrl+o #to save<br>
enter #to confirm<br>
ctrl+x #to exit<br>

Massive Appreciation to Psionic for this guide.