##  How To Setup Ionomy Masternode with the ionomy QT client

To setup an [ionomy masternode](http://ionomy.wiki/index.php?title=Masternode) follow the instructions as below:

**Start ionomy wallet**

Send exactly 20000 ion to an address in the wallet, it is worth creating a new address for this so there are no conflict with existing transactions.

Open the console from Help>**Debug Window**' tab to **Console** 

Open a text editor and make a new file to copy the data next for usage.

Do `walletpassphrase YourWalletPassHere 600` (this unlocks the wallet for 600 seconds / ten minutes)

Do `masternode genkey` (copy the resulting Masternode PrivKey to the text file)<br>

Do `masternode outputs` (the long hash characters) - (TxHash)  AND the last number (Output Index) Copy these two seperate outputs to the text file.

## Select the **Masternodes** button, tab to **My Ion nodes** then click **Create**

![](http://ionomy.wiki/images/thumb/a/a2/Ion_windows_qt_setup_masternode_1.png/600px-Ion_windows_qt_setup_masternode_1.png)

1. Setup a friendly name for easier reference in your local node

2. Add your public IP and port (xxx.xxx.xxx.xxx:PORT)

3. Copy the masterndode genkey

4. Copy the TxHash

5. Copy the Output index to the last box

![ION qt masternode](http://ionomy.wiki/images/3/3a/Ion_windows_qt_setup_masternode_2.png)

## Click OK and close the window.<br>
<br>
Now we must edit the configuration file that the wallet uses for extra start and environmental commands: <br>
#Click on the search bar in Windows and type <code>%appdata%</code><br>
#Open the ion.conf file

Copy the following and change the 'rpcuser' and 'rpcpassword' details

server=1<br>
listen=1<br>
maxconnections=110<br>
rpcallowip=127.0.0.1<br>
rpcuser=xxxxxx<br>
rpcpassword=xxxxxx<br>
rpcport=port<br>
port=port2<br>
<br>
Save the file and close.<br>
'''Shut down and restart wallet (unlock for staking), goto the masternode tab''':<br>
<br>
**Click start all**

![Start ION masternode](http://ionomy.wiki/images/3/30/Ion_windows_qt_setup_masternode_3.png)

**Wait for Masternode network rewards**

![IONOMY masternode started](http://ionomy.wiki/images/3/38/Ion_windows_qt_setup_masternode_4.png)